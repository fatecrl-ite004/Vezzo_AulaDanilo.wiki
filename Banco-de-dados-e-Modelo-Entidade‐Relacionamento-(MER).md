# Banco de dados e Modelo Entidade-Relacionamento (MER)

## Tecnologias e organização

O banco de dados do Vezzo utiliza **PostgreSQL** por meio do **Supabase**, que também fornece o serviço de autenticação de usuários (`auth.users`). A estrutura descrita no documento é composta por 17 tabelas no esquema `public`.

As tabelas estão agrupadas por responsabilidade:

| Grupo | Tabelas |
|---|---|
| Identificação e acesso | `profiles`, `pacientes`, `profissionais` |
| Disponibilidade de atendimento | `agendas`, `horarios`, `bloqueios`, `recorrencias`, `configuracoes_profissional` |
| Acompanhamento das consultas | `consultas`, `confirmacoes`, `anotacoes_privadas`, `reagendamentos`, `avaliacoes` |
| Lista de espera e antecipação | `fila_espera`, `preferencias_encaixe`, `ofertas_encaixe` |
| Comunicação | `notificacoes` |

## Modelo Entidade-Relacionamento

![Figura 29 – Modelo Entidade-Relacionamento do banco de dados do Vezzo](https://github.com/fatecrl-ite004/Vezzo_AulaDanilo/blob/main/imagens/Figura-29.png)

O MER representa as tabelas existentes no banco de dados e seus relacionamentos, considerando chaves primárias e estrangeiras.

### Principais relacionamentos descritos

- `profiles` mantém a ligação com a autenticação do Supabase e se relaciona com `pacientes` e `profissionais`. Os dados comuns de identificação e acesso ficam separados das informações específicas de cada perfil.
- Um profissional pode possuir várias agendas. Cada agenda pode conter diversos horários, bloqueios e regras de recorrência.
- Cada horário está associado a um profissional e a uma agenda.
- Um paciente pode possuir várias consultas; cada consulta está vinculada a um paciente e a um horário.
- Uma consulta pode possuir registro de confirmação, preferência de encaixe e avaliação, além de poder se relacionar com fila de espera, notificações, anotações privadas, ofertas de encaixe e histórico de reagendamentos.
- A fila de espera relaciona paciente, horário pretendido e consulta correspondente, permitindo também o registro opcional da agenda de origem.
- As ofertas de encaixe relacionam a consulta original a um horário livre sugerido.
- Os reagendamentos mantêm referências ao horário anterior e ao novo horário.

### Agendas particulares e por convênio

Cada agenda de um profissional representa um convênio ou o atendimento particular. Um mesmo dia e horário pode ser lançado em mais de uma agenda. Quando um paciente ocupa a vaga em uma delas, pacientes das demais agendas podem entrar na fila de espera dessa vaga.

O campo de prioridade define qual agenda tem preferência. A janela de exclusividade, configurada em `configuracoes_profissional`, determina por quanto tempo apenas a agenda prioritária fica visível para agendamento. Essa regra explica a presença da agenda de origem nos registros da fila de espera.

### Tipos de dados e integridade

O documento descreve o uso dos seguintes tipos:
- `UUID` para identificadores;
- `TEXT` para textos;
- `DATE` e `TIME` para datas e horários;
- `TIMESTAMP WITH TIME ZONE` para registros temporais;
- `BOOLEAN` para valores lógicos;
- `INTEGER` para números inteiros;
- `JSONB` para dados estruturados, como dias e faixas de disponibilidade do encaixe.

A consistência é apoiada por chaves primárias e estrangeiras e por restrições `NOT NULL`, `UNIQUE` e `CHECK`. A prioridade de uma agenda, por exemplo, deve ser maior que zero, e os status de horários e consultas aceitam apenas os valores previstos.

### Prevenção de conflitos e controle de acesso

A prevenção de agendamentos conflitantes (RNF06) é descrita por meio de restrições de unicidade no PostgreSQL, considerando profissional, data e hora do atendimento. Também é previsto um índice único parcial na tabela `consultas`, para impedir que mais de uma consulta confirmada ocupe o mesmo horário.

O controle de acesso é realizado por meio do **Row Level Security (RLS)** do Supabase, com políticas específicas para limitar a visualização e a manipulação das informações conforme o perfil e as permissões de cada usuário, atendendo aos requisitos RNF07 e RNF09.

### Referência externa

A entidade `auth.users` aparece no MER como referência externa, pois pertence ao sistema de autenticação do Supabase e não às tabelas criadas no esquema `public` do Vezzo.

## Dicionário de dados

O documento principal informa que a descrição completa dos campos, tipos e restrições está no Apêndice D do TCC. Esta página resume a organização e os relacionamentos apresentados na seção 2.3.
