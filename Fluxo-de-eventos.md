# Fluxo de eventos e diagramas de atividades

## Objetivo e convenções

O fluxo de eventos descreve a sequência de ações entre os atores e o sistema em cada funcionalidade. Os processos são representados por diagramas de atividades UML com raias (*swimlanes*).

Convenções utilizadas:
- **Azul:** ações do paciente ou do usuário.
- **Verde:** ações do profissional.
- **Laranja:** ações do sistema.
- **Losangos:** pontos de decisão.
- **Círculo preenchido:** início do fluxo.
- **Círculo duplo:** fim do fluxo.

Os casos de uso foram consolidados em doze fluxos principais (UC01 a UC12). Há ainda cinco diagramas complementares sobre configurações do profissional e processos automáticos. Ao todo, o documento apresenta 16 diagramas de atividades, numerados da Figura 13 à Figura 28.

## Relação dos fluxos principais

| Fluxo | Funcionalidade | Requisitos | Figura |
|---|---|---|---:|
| UC01 | Realizar cadastro | RF01 | 13 |
| UC02 | Realizar login | RF02 | 14 |
| UC03 | Recuperar senha | RF03 | 15 |
| UC04 | Buscar profissionais | RF06 a RF08 | 16 |
| UC05 | Agendar consulta | RF11 | 16 |
| UC06 | Cancelar consulta | RF12 | 17 |
| UC07 | Remarcar consulta | RF13 | 18 |
| UC08 | Lista de espera | RF16 a RF19 | 19 |
| UC09 | Antecipar consulta por encaixe | RF20 a RF25 | 20 |
| UC10 | Gerenciar a agenda profissional | RF09, RF10, RF14 | 21 |
| UC11 | Confirmar reserva | RF11, RF17 | 22 |
| UC12 | Registrar atendimento | RF28 | 23 |

## Diagramas de atividades

### Figuras 13 a 15 — Acesso à plataforma

#### Figura 13 — Cadastro de usuários

![Figura 12](https://raw.githubusercontent.com/fatecrl-ite004/Vezzo_AulaDanilo/main/imagens/Figura-13.png)

O usuário escolhe o perfil (paciente ou profissional) e preenche o formulário correspondente. O sistema valida os dados e cria a conta ou solicita correções.

#### Figura 14 — Login

![Figura 12](https://raw.githubusercontent.com/fatecrl-ite004/Vezzo_AulaDanilo/main/imagens/Figura-14.png)

As credenciais são validadas e o acesso é liberado conforme o perfil do usuário.

#### Figura 15 — Recuperação de senha

![Figura 12](https://raw.githubusercontent.com/fatecrl-ite004/Vezzo_AulaDanilo/main/imagens/Figura-15.png)

O sistema valida o dado de identificação e inicia o procedimento de recuperação. O usuário redefine a senha e realiza novo login.

### Figura 16 — Busca de profissionais e agendamento

![Figura 12](https://raw.githubusercontent.com/fatecrl-ite004/Vezzo_AulaDanilo/main/imagens/Figura-16.png)

O paciente pesquisa por nome ou especialidade, aplica filtros e seleciona um profissional. Se não houver horário adequado, pode solicitar entrada na lista de espera. Se houver disponibilidade, seleciona o horário e confirma o agendamento. O sistema valida os dados, verifica novamente a disponibilidade, registra a consulta, bloqueia o horário e envia a confirmação da reserva.

### Figura 17 — Cancelamento de consulta

![Figura 12](https://raw.githubusercontent.com/fatecrl-ite004/Vezzo_AulaDanilo/main/imagens/Figura-17.png)

O sistema verifica o prazo permitido (padrão de 4 horas antes) e o paciente confirma a operação. O sistema atualiza a agenda e, havendo pacientes elegíveis, processa a lista de espera. Os envolvidos são notificados.

### Figura 18 — Remarcação de consulta

![Figura 12](https://raw.githubusercontent.com/fatecrl-ite004/Vezzo_AulaDanilo/main/imagens/Figura-18.png)

O sistema verifica o prazo permitido e apresenta horários disponíveis. Após a confirmação do paciente, valida o novo horário, libera o anterior, atualiza o agendamento, processa a fila quando aplicável e notifica os envolvidos.

### Figura 19 — Lista de espera

![Figura 12](https://raw.githubusercontent.com/fatecrl-ite004/Vezzo_AulaDanilo/main/imagens/Figura-19.png)

O paciente solicita entrada na fila quando o horário está ocupado. Quando uma vaga é liberada, o sistema identifica o próximo paciente elegível, verifica a compatibilidade e envia uma oferta com prazo padrão de 120 minutos. Se a oferta for aceita dentro do prazo e a vaga continuar disponível, o agendamento é confirmado e a fila e a agenda são atualizadas. Em caso de recusa, expiração ou indisponibilidade, a oferta segue para o próximo paciente elegível. O profissional acompanha a fila e o status das ofertas.

### Figura 20 — Antecipação por encaixe

![Figura 12](https://raw.githubusercontent.com/fatecrl-ite004/Vezzo_AulaDanilo/main/imagens/Figura-20.png)

O paciente seleciona uma consulta confirmada e informa dias, faixas de horário e data limite. O sistema procura vagas anteriores à consulta original, com o mesmo profissional e na mesma agenda, e envia no máximo uma oferta pendente por consulta. Com o aceite dentro do prazo padrão de 120 minutos e a vaga ainda disponível, o novo horário é confirmado e o original é liberado. Em caso de recusa ou expiração, a consulta original permanece confirmada e a solicitação continua ativa até a data limite.

### Figura 21 — Gerenciamento da agenda profissional

![Figura 12](https://raw.githubusercontent.com/fatecrl-ite004/Vezzo_AulaDanilo/main/imagens/Figura-21.png)

O profissional configura sua disponibilidade, visualiza agendamentos e solicita bloqueios. Se houver consulta confirmada no período solicitado, o sistema informa o conflito e não realiza o bloqueio.

### Figuras 22 e 23 — Confirmação e atendimento

#### Figura 22 — Confirmação da reserva

![Figura 12](https://raw.githubusercontent.com/fatecrl-ite004/Vezzo_AulaDanilo/main/imagens/Figura-22.png)

Representa a confirmação da reserva pelo paciente, após o agendamento registrado pelo sistema.

#### Figura 23 — Registro do atendimento

![Figura 12](https://raw.githubusercontent.com/fatecrl-ite004/Vezzo_AulaDanilo/main/imagens/Figura-23.png)

Representa o registro do atendimento pelo profissional.

### Figuras 24 a 28 — Configurações e processos automáticos

#### Figura 24 — Agendas particulares e por convênio

![Figura 12](https://raw.githubusercontent.com/fatecrl-ite004/Vezzo_AulaDanilo/main/imagens/Figura-24.png)

O profissional organiza agendas particulares e por convênio, com prioridades e janela de exclusividade. A documentação descreve 48 horas como parâmetro padrão para a janela de exclusividade.

#### Figura 25 — Configuração de lembretes

![Figura 12](https://raw.githubusercontent.com/fatecrl-ite004/Vezzo_AulaDanilo/main/imagens/Figura-25.png)

Apresenta a configuração dos lembretes, com possibilidade de envio 24 horas e/ou 2 horas antes da consulta. A imagem desta figura está na mesma página do PDF que a Figura 24.

#### Figura 26 — Configuração de prazos

![Figura 12](https://raw.githubusercontent.com/fatecrl-ite004/Vezzo_AulaDanilo/main/imagens/Figura-26.png)

Apresenta a configuração dos prazos de confirmação (24 horas antes), cancelamento (4 horas antes), aceite das ofertas (120 minutos) e exclusividade.

#### Figura 27 — Lembretes automáticos

![Figura 12](https://raw.githubusercontent.com/fatecrl-ite004/Vezzo_AulaDanilo/main/imagens/Figura-27.png)

Os lembretes são programados para a consulta agendada e, quando ativados, enviados 24 horas e 2 horas antes.

#### Figura 28 — Notificações de eventos

![Figura 12](https://raw.githubusercontent.com/fatecrl-ite004/Vezzo_AulaDanilo/main/imagens/Figura-28.png)

As notificações são enviadas ao paciente e ao profissional em eventos relevantes, como agendamento, cancelamento, remarcação, oferta de lista de espera, oferta de antecipação e alteração de status.

## Observações sobre os prazos

Os valores indicados são parâmetros padrão descritos no documento do projeto: 4 horas para limite de cancelamento, 120 minutos para aceite de ofertas, 24 horas para confirmação e lembretes, e 48 horas para janela de exclusividade. A documentação prevê configuração desses prazos pelo profissional.


