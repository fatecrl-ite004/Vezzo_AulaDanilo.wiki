# Diagramas de casos de uso

## Objetivo

O diagrama de casos de uso representa as funcionalidades do Vezzo sob a perspectiva de seus atores. Foram identificados dois atores: **Paciente** e **Profissional**. Os casos de uso foram distribuídos em seis diagramas, três para cada ator, para manter a legibilidade.

Nos diagramas:
- **Azul:** funcionalidades do Paciente.
- **Verde:** funcionalidades do Profissional.
- **Laranja:** operações automáticas do sistema, sem ator associado.
- `«include»`: comportamento obrigatório incorporado a outro caso de uso.
- `«extend»`: comportamento opcional ou alternativo.

## Diagramas do paciente

### Figura 7 — Conta, busca e agendamento

![Figura 7 – Diagrama de casos de uso do paciente: conta, busca e agendamento](https://raw.githubusercontent.com/fatecrl-ite004/Vezzo_AulaDanilo/main/Figura-07.png)

O paciente realiza cadastro e login, recupera a senha e gerencia o perfil. Também busca profissionais, podendo filtrar os resultados, e visualiza o perfil profissional. O agendamento inclui a consulta de horários disponíveis e o registro do agendamento pelo sistema. A reserva deve ser confirmada pelo paciente dentro do prazo estabelecido. O diagrama também contempla remarcação, cancelamento, visualização de agendamentos, notificações, lembretes e histórico de consultas.

### Figura 8 — Lista de espera

![Figura 8 – Diagrama de casos de uso do paciente: lista de espera](https://github.com/fatecrl-ite004/Vezzo_AulaDanilo/blob/main/Figura-08.png)

O paciente solicita entrada na lista quando não encontra horário adequado, consulta sua situação e recebe ofertas de horário. Ao aceitar uma oferta, o sistema valida a disponibilidade e confirma o agendamento. Em caso de recusa ou expiração, a vaga pode ser oferecida ao próximo paciente elegível.

### Figura 9 — Antecipação de consulta por encaixe

![Figura 9 – Diagrama de casos de uso do paciente: antecipação por encaixe](https://github.com/fatecrl-ite004/Vezzo_AulaDanilo/blob/main/Figura-09.png)

A antecipação tem como pré-condição a existência de uma consulta confirmada. O paciente solicita a antecipação, seleciona a consulta e informa suas preferências de disponibilidade. O sistema procura uma vaga anterior com o mesmo profissional e na mesma agenda. Se a oferta for aceita, o novo horário é confirmado e o original é liberado. Se houver recusa ou expiração, a consulta original é mantida.

## Diagramas do profissional

### Figura 10 — Conta, perfil e agenda

![Figura 10 – Diagrama de casos de uso do profissional: conta, perfil e agenda](https://github.com/fatecrl-ite004/Vezzo_AulaDanilo/blob/main/Figura-10.png)

Contempla cadastro, login e recuperação de senha; gerenciamento do perfil, especialidades, modalidades, dias e horários; visualização da agenda e dos agendamentos; bloqueio de horários; acompanhamento de cancelamentos e remarcações; registro do atendimento, incluindo comparecimento, falta e anotações privadas; e consulta ao histórico de atendimentos.

### Figura 11 — Lista de espera e antecipação

![Figura 11 – Diagrama de casos de uso do profissional: lista de espera e antecipação](https://github.com/fatecrl-ite004/Vezzo_AulaDanilo/blob/main/Figura-11.png)

O profissional visualiza a fila de espera e as solicitações de antecipação, além de acompanhar as ofertas e o preenchimento das vagas.

### Figura 12 — Agendas, prazos e lembretes

![Figura 12 – Diagrama de casos de uso do profissional: agendas, prazos e lembretes](https://github.com/fatecrl-ite004/Vezzo_AulaDanilo/blob/main/Figura-12.png)

Apresenta a gestão de agendas particulares e por convênio, prioridades, janela de exclusividade, prazos de confirmação e cancelamento, prazo de aceite das ofertas e configuração de lembretes. Os parâmetros padrão descritos são: exclusividade de 48 horas, confirmação até 24 horas antes, cancelamento até 4 horas antes e aceite de ofertas em 120 minutos.

## Correspondência com os requisitos

| Figura | Ator | Tema | Requisitos funcionais |
|---|---|---|---|
| 7 | Paciente | Conta, busca e agendamento | RF01 a RF03, RF05 a RF08, RF11 a RF13, RF15, RF26, RF27, RF29 |
| 8 | Paciente | Lista de espera | RF16 a RF18 |
| 9 | Paciente | Antecipação por encaixe | RF20 a RF24 |
| 10 | Profissional | Conta, perfil e agenda | RF01 a RF04, RF09, RF10, RF14, RF28, RF29 |
| 11 | Profissional | Lista de espera e antecipação | RF19, RF25 |
| 12 | Profissional | Agendas, prazos e lembretes | RF30 a RF33 |


