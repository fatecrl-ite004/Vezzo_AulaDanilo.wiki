# Diagrama de Classes — Vezzo

## 1. Visão geral

O **Vezzo** é uma plataforma web de agendamento e gerenciamento de consultas voltada a **pacientes** e **profissionais autônomos da área da saúde**. Esta página documenta o **modelo de classes de domínio** utilizado para compreender os dados, os vínculos entre entidades e as funcionalidades de agendamento, acompanhamento e disponibilidade.

A modelagem foi dividida em dois diagramas para preservar a legibilidade: **classes centrais** e **classes complementares**. Ambos foram elaborados com base na estrutura apresentada na seção 2.3 e no Apêndice D do documento `Vezzo_cap2.pdf` e confrontados com as estruturas e rotinas existentes no `index.html`.

> **Escopo:** somente os perfis **Paciente** e **Profissional**. Não há uma classe *Clínica* no modelo adotado nesta documentação. Os nomes `profiles`, `pacientes` e similares identificam as tabelas/entidades do modelo de dados. O código JavaScript atual utiliza objetos de estado e funções; os retângulos não devem ser confundidos com declarações `class` presentes no arquivo.

## 2. Diagrama de classes centrais

![Diagrama de classes centrais do Vezzo, com Perfil, Paciente, Profissional, Agenda, Horário, Consulta e Configuração Profissional](https://github.com/fatecrl-ite004/Vezzo_AulaDanilo/blob/main/imagens/classes-centrais.png)

*Figura 1 — Modelo das classes centrais do Vezzo. Fonte: elaborado para a documentação do projeto, a partir da modelagem do TCC.*

[Visualizar a versão vetorial (SVG)](images/classes-centrais.svg)

### 2.1. Classes e responsabilidades

| Classe | Responsabilidade | Atributos principais |
| --- | --- | --- |
| **Perfil** (`profiles`) | Identificação geral e associação com a autenticação do Supabase. | `id`, `nome`, `email`, `tipo`, `criado_em` |
| **Paciente** (`pacientes`) | Dados específicos da pessoa que solicita consultas. | `id`, `profile_id`, `telefone`, `criado_em` |
| **Profissional** (`profissionais`) | Cadastro e informações de atendimento do profissional de saúde. | `id`, `profile_id`, `profissao`, `especialidade`, `descricao`, `modalidade_atendimento`, `local_atendimento` |
| **Agenda** (`agendas`) | Organização das agendas de atendimento particular ou por convênio e da ordem de prioridade. | `id`, `profissional_id`, `nome`, `prioridade` |
| **Horário** (`horarios`) | Disponibilidade de uma data e hora, associada a um profissional e a uma agenda. | `id`, `profissional_id`, `agenda_id`, `data`, `hora`, `modalidade`, `status` |
| **Consulta** (`consultas`) | Registro do vínculo entre paciente e horário, incluindo a situação do atendimento. | `id`, `paciente_id`, `horario_id`, `status`, `alerta_faltas` |
| **Configuração Profissional** (`configuracoes_profissional`) | Parâmetros de cancelamento, confirmação, aceites, exclusividade e lembretes. | `profissional_id`, `cancelamento_horas`, `confirmacao_horas`, `janela_exclusividade_horas`, `aceite_fila_min`, `lembrete_24h`, `lembrete_2h` |

### 2.2. Relacionamentos

- Um **Perfil** pode corresponder a **zero ou um Paciente** ou a **zero ou um Profissional**; cada Paciente ou Profissional possui um perfil associado.
- Um **Profissional** administra **várias Agendas** (relação `1` para `0..*` no modelo de dados), e cada Agenda pertence a um Profissional.
- Uma **Agenda** contém **vários Horários**; cada Horário pertence a uma Agenda e está associado a um Profissional.
- Um **Paciente** pode possuir **várias Consultas**; cada Consulta referencia exatamente um Paciente.
- Um **Horário** pode ser referenciado por registros de **Consulta** com diferentes situações. A regra de negócio impede que duas consultas confirmadas ocupem simultaneamente a mesma vaga.
- Um **Profissional** possui **no máximo um registro** de Configuração Profissional, conforme o vínculo único definido no modelo do banco.

### 2.3. Exemplo de funcionamento

O profissional disponibiliza horários em uma agenda. O paciente consulta as opções e solicita um agendamento. A consulta registra a associação com o paciente e com o horário selecionado, enquanto a disponibilidade é atualizada conforme a situação da reserva. As regras de confirmação, cancelamento e prioridade das agendas são estabelecidas pelas configurações profissionais.

## 3. Diagrama de classes complementares

![Diagrama de classes complementares do Vezzo, incluindo bloqueios, recorrências, confirmação, fila de espera, encaixe, notificações e histórico de consultas](https://github.com/fatecrl-ite004/Vezzo_AulaDanilo/blob/main/imagens/classes-complementares.png)

*Figura 2 — Modelo das classes complementares do Vezzo. Fonte: elaborado para a documentação do projeto, a partir da modelagem do TCC.*

[Visualizar a versão vetorial (SVG)](images/classes-complementares.svg)

### 3.1. Classes e responsabilidades

| Classe | Responsabilidade |
| --- | --- |
| **Bloqueio** (`bloqueios`) | Registrar datas indisponíveis de uma agenda. |
| **Recorrência** (`recorrencias`) | Definir padrões de horários por período e dias da semana. |
| **Confirmação** (`confirmacoes`) | Acompanhar a situação e o prazo de confirmação de uma consulta. |
| **Reagendamento** (`reagendamentos`) | Registrar referências aos horários anterior e novo de uma consulta. |
| **Anotação Privada** (`anotacoes_privadas`) | Guardar observações do profissional vinculadas a um atendimento. |
| **Avaliação** (`avaliacoes`) | Associar nota e comentário do paciente a uma consulta. |
| **Notificação** (`notificacoes`) | Registrar mensagens dirigidas ao paciente ou ao profissional, eventualmente vinculadas a uma consulta. |
| **Fila de Espera** (`fila_espera`) | Relacionar paciente, consulta, horário pretendido, posição e situação na fila. |
| **Preferência de Encaixe** (`preferencias_encaixe`) | Registrar dias, faixas de horários e prazo limite em que o paciente aceita antecipar uma consulta. |
| **Oferta de Encaixe** (`ofertas_encaixe`) | Registrar uma proposta de horário anterior, seu prazo e o resultado do aceite ou recusa. |

### 3.2. Relacionamentos e regras

**Gerenciamento da disponibilidade.** Bloqueios e recorrências estão associados à agenda e ao profissional. Os bloqueios impedem a oferta de datas indisponíveis, enquanto a recorrência auxilia na geração de horários.

**Acompanhamento das consultas.** Uma Consulta pode possuir no máximo uma Confirmação e uma Avaliação, conforme as restrições de unicidade descritas no TCC. Uma Consulta pode ter múltiplos registros de Reagendamento e de Anotação Privada.

**Fila de espera.** O paciente pode registrar interesse em um horário ocupado. Quando uma vaga é liberada, a lógica de fila avalia a elegibilidade e a ordem dos interessados. O registro da fila também permite identificar a agenda de origem quando aplicável.

**Antecipação por encaixe.** A Preferência de Encaixe está vinculada a uma consulta existente. Uma Oferta de Encaixe associa a consulta original a um horário mais cedo, considerando o mesmo profissional, a mesma agenda e a disponibilidade informada pelo paciente.

**Comunicação.** As notificações comunicam eventos como agendamento, confirmação, cancelamento, promoção na fila, remarcação e oferta de antecipação.

## 4. Notação utilizada

| Notação | Significado |
| --- | --- |
| `1` | Exatamente uma ocorrência. |
| `0..1` | Nenhuma ou uma ocorrência. |
| `0..*` | Nenhuma ou várias ocorrências. |
| `PK` | Chave primária. |
| `FK` | Chave estrangeira. |
| `UQ` | Valor sujeito a restrição de unicidade. |
| `UUID` | Identificador único universal. |
| `TEXT` | Texto. |
| `DATE` / `TIME` | Data / hora. |
| `TIMESTAMPTZ` | Data e hora com informação de fuso horário. |
| `BOOLEAN` | Valor lógico verdadeiro/falso. |
| `JSONB` | Dados estruturados em formato JSON binário no PostgreSQL. |

## 5. Relação entre a modelagem e a implementação

O banco de dados descrito no TCC utiliza **PostgreSQL no Supabase**, com autenticação de usuários vinculada a `auth.users`. No `index.html`, há operações de cadastro/login, carregamento de agendas e horários, agendamento e recursos complementares implementados em JavaScript.

É importante distinguir:

1. **Modelo documentado:** os diagramas descrevem entidades, campos e cardinalidades definidos no projeto.
2. **Código atual:** a aplicação contém funções e estruturas de estado que manipulam esses conceitos, sem que cada entidade corresponda necessariamente a uma classe JavaScript declarada.
3. **Persistência:** nem todas as operações complementares estão integralmente persistidas no Supabase. Parte da lógica utiliza estado local e `localStorage`; portanto, os diagramas não são prova de implantação completa de todas as regras no banco.

## 6. Referências internas

- **Vezzo — Trabalho de Conclusão de Curso**, capítulo 2.3 (*Banco de Dados*) e Apêndices D (*Estrutura do Banco de Dados*) e E (*Modelo Entidade-Relacionamento*).
- **Código-fonte do projeto:** [`index.html`](https://github.com/Brennoo05/Vezzo/blob/main/index.html).
- **Repositório do projeto:** [Brennoo05/Vezzo](https://github.com/Brennoo05/Vezzo).

