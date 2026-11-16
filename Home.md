# Vezzo

> Plataforma web de agendamento para profissionais autônomos da área da saúde.

## Visão geral

O Vezzo propõe centralizar a busca por profissionais, a organização de agendas e o agendamento de consultas em uma única plataforma. O sistema considera dois perfis principais de usuário: **Paciente** e **Profissional**.

A proposta contempla profissionais autônomos da saúde, como psicólogos, fisioterapeutas, nutricionistas e fonoaudiólogos. O profissional pode organizar sua disponibilidade e suas agendas particulares ou vinculadas a convênios; o paciente pode localizar profissionais, consultar horários e gerenciar seus agendamentos.

## Objetivos da plataforma

- Facilitar a busca por profissionais e a visualização de horários disponíveis.
- Organizar a agenda e os atendimentos do profissional.
- Permitir agendamentos, cancelamentos e remarcações.
- Oferecer lista de espera quando não houver horário adequado.
- Permitir solicitações de antecipação de consultas por encaixe.
- Apoiar a comunicação por meio de notificações e lembretes.

## Perfis de acesso

### Paciente
Pode criar conta, acessar a plataforma, gerenciar seu perfil, buscar profissionais, consultar horários, agendar, cancelar e remarcar consultas, acompanhar a lista de espera e solicitar antecipação por encaixe.

### Profissional
Pode criar conta, gerenciar perfil e informações profissionais, configurar agendas e horários, visualizar agendamentos, bloquear períodos, acompanhar a lista de espera e registrar atendimentos.

## Documentação

- [Diagramas de casos de uso](Casos-de-Uso)
- [Fluxo de eventos e diagramas de atividades](Fluxo-de-Eventos)
- [Banco de dados e MER](Banco-de-Dados-MER)
- [Diagrama de classes](Diagrama-de-Classes)
- [Tecnologias e arquitetura](Tecnologias-e-Arquitetura)

## Escopo e observações

O Vezzo é apresentado como uma aplicação web acessada pelo navegador, com interface adaptável a computadores e dispositivos móveis. O modelo de dados utiliza PostgreSQL por meio do Supabase, incluindo o serviço de autenticação.


---

