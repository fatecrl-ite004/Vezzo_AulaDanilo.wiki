# Tecnologias e arquitetura

## Visão da solução

O Vezzo é descrito como uma aplicação web para organização de agendamentos entre pacientes e profissionais autônomos da saúde. A plataforma é acessada pelo navegador e contempla uso em computadores e dispositivos móveis.

## Tecnologias

| Tecnologia/ferramenta | Utilização no projeto |
|---|---|
| HTML5 | Estruturação das páginas da aplicação. |
| CSS3 | Estilização e apresentação da interface. |
| JavaScript | Implementação dos comportamentos e interações da aplicação. |
| PostgreSQL | Banco de dados relacional. |
| Supabase | Plataforma utilizada para disponibilizar o PostgreSQL e a autenticação de usuários. |
| Figma | Elaboração de interfaces, fluxos e protótipos. |
| Git e GitHub | Controle de versão e hospedagem do código-fonte. |

## Organização dos dados

A estrutura de dados utiliza tabelas relacionadas por identificadores e chaves estrangeiras. As informações de autenticação são vinculadas ao Supabase Auth (`auth.users`), enquanto os dados de pacientes e profissionais são mantidos em estruturas próprias.

## Segurança e integridade

O documento descreve:
- Chaves primárias e estrangeiras para relacionar os registros.
- Restrições `NOT NULL`, `UNIQUE` e `CHECK` para manter a consistência.
- Regras de unicidade para evitar consultas confirmadas conflitantes no mesmo horário.
- Row Level Security (RLS) do Supabase para restringir acesso e manipulação de dados conforme perfil e permissões.

## Recursos funcionais relacionados à arquitetura

A solução contempla cadastro e autenticação por perfil, busca de profissionais, agendamento, cancelamento, remarcação, gerenciamento de agendas, lista de espera, antecipação por encaixe, notificações, lembretes e registro do atendimento.


