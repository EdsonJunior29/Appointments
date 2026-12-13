# Plataforma de Agendamentos

**Versão:** 0.1  
**Status:** Descoberta e levantamento do domínio

## 1. Visão do produto

Desenvolver uma plataforma de gerenciamento de agendamentos para diferentes segmentos de prestação de serviços.

O primeiro cenário de utilização será um salão de beleza, mas o produto não deverá ficar limitado a esse segmento.

A proposta é construir uma solução capaz de atender diferentes tipos de negócios, respeitando suas particularidades e permitindo evolução contínua.

Além de ser um produto, este projeto será utilizado como laboratório de aprendizado em engenharia de software, arquitetura, modelagem de domínio, boas práticas, qualidade e escalabilidade.

O objetivo não é apenas implementar funcionalidades, mas compreender os problemas, avaliar alternativas e justificar as decisões tomadas.

## 2. Objetivos do produto

- Atender diferentes empresas e segmentos.
- Permitir que cada empresa gerencie suas unidades, profissionais, serviços e clientes.
- Oferecer uma experiência simples e consistente para clientes e colaboradores.
- Permitir o gerenciamento de agendamentos e disponibilidades.
- Preservar o histórico das operações.
- Garantir isolamento entre empresas.
- Permitir evolução do produto sem acoplamento desnecessário a um segmento específico.
- Construir uma base sustentável para crescimento e manutenção.

## 3. Conceitos de negócio identificados

### 3.1. Empresa

Representa o negócio que utiliza a plataforma.

Uma empresa poderá possuir uma ou mais unidades e seus próprios colaboradores, profissionais, serviços e clientes.

### 3.2. Grupo empresarial

Foi discutida a possibilidade de atender grupos empresariais, redes e franquias.

Uma questão importante é que empresas pertencentes ao mesmo grupo podem possuir autonomia administrativa.

Não devemos assumir que todas as unidades de um grupo compartilham necessariamente a mesma estrutura jurídica ou administrativa.

### 3.3. Unidade

Representa um estabelecimento ou local de atendimento.

Uma empresa poderá possuir várias unidades, com configurações próprias de funcionamento, serviços, preços e profissionais.

### 3.4. Profissional

Representa a pessoa responsável pela execução de um serviço.

Um profissional poderá trabalhar em mais de uma unidade.

Sua disponibilidade precisa ser considerada de forma consistente entre as unidades, evitando conflitos de agendamento.

A consulta à disponibilidade não deve expor informações de outros locais sem autorização.

### 3.5. Serviço

Representa aquilo que a empresa oferece aos seus clientes.

Foram identificadas características como:

- Nome e descrição.
- Duração.
- Preço.
- Profissionais habilitados.
- Unidades nas quais está disponível.

Discutimos como possibilidade manter uma definição geral do serviço na empresa, permitindo que cada unidade configure seu preço, disponibilidade e profissionais habilitados.

Essa proposta ainda precisa ser aprofundada.

### 3.6. Cliente

Representa a pessoa que contrata os serviços.

Os registros de clientes deverão respeitar o isolamento entre empresas.

Não devemos presumir que dois cadastros com o mesmo e-mail representam automaticamente a mesma pessoa.

Um eventual compartilhamento ou vínculo de identidade entre empresas deverá considerar comprovação de identidade e consentimento.

## 4. Agendamentos

### 4.1. Formas de criação

Um agendamento poderá ser solicitado por diferentes atores:

- Pelo próprio cliente.
- Pela recepção.
- Pelo gerente ou administrador.
- Pelo profissional.

É importante distinguir:

- Quem solicitou o agendamento.
- Quem receberá o atendimento.
- Qual profissional realizará o serviço.
- Quem registrou a operação.

Essas responsabilidades podem pertencer a pessoas diferentes.

### 4.2. Disponibilidade

A disponibilidade deverá considerar:

- Jornada de trabalho do profissional.
- Unidade de atendimento.
- Duração do serviço.
- Agendamentos existentes.
- Pausas e indisponibilidades.
- Atuação do profissional em outras unidades.

O sistema deverá considerar a disponibilidade global do profissional para evitar conflitos entre unidades.

### 4.3. Concorrência de agendamentos

Já discutimos o cenário em que duas pessoas tentam reservar simultaneamente o mesmo horário.

Direcionamentos levantados:

- Deve existir uma reserva temporária do horário.
- A concorrência precisa ser tratada para impedir confirmações conflitantes.
- A expiração da reserva não pode depender exclusivamente de timers em memória.
- O banco de dados deverá ser considerado a fonte oficial do estado da reserva.
- Precisamos considerar condições de corrida entre expiração, confirmação e novas solicitações.

Ainda não escolhemos o mecanismo técnico que garantirá essas condições.

### 4.4. Reagendamento e substituição de profissional

Discutimos o cenário em que um profissional não poderá realizar um atendimento previamente agendado.

Uma possível substituição deverá considerar:

1. Disponibilidade de outro profissional.
2. Concordância do profissional substituto com as condições financeiras.
3. Concordância do cliente com a alteração.
4. Preservação do valor originalmente acordado.
5. Registro do histórico da alteração.

Caso alguma das partes não concorde, ou o cliente não responda dentro do prazo estabelecido, o horário poderá ser liberado.

O processo deverá preservar o histórico da operação, sem apagar as informações anteriores.

### 4.5. Histórico

As alterações realizadas em um agendamento deverão ser rastreáveis.

Precisamos conseguir identificar o que aconteceu, quando aconteceu e quem realizou ou solicitou a alteração.

## 5. Identidade, autenticação e autorização

Já discutimos a importância de separar três conceitos:

- **Identidade:** quem é o usuário.
- **Papel:** qual função ele exerce no negócio.
- **Permissão e escopo:** quais operações pode executar e sobre quais recursos.

Exemplo: um gerente poderá visualizar os agendamentos da unidade sob sua responsabilidade, sem necessariamente possuir acesso aos dados de todas as unidades da empresa.

Também discutimos:

- Clientes pertencem ao contexto da empresa em que foram cadastrados.
- Não devemos unificar clientes automaticamente apenas por coincidência de e-mail.
- Um eventual vínculo de identidade entre empresas deverá exigir comprovação e consentimento.
- MFA poderá ser uma política adicional por empresa, sem eliminar os requisitos mínimos de segurança da plataforma.

Ainda precisamos detalhar os papéis, permissões e fluxos de identidade.

## 6. Comunicação com os clientes

A comunicação deverá respeitar as preferências do cliente.

Foram identificados os seguintes cenários:

- Confirmação de agendamento.
- Lembrete de atendimento.
- Cancelamento.
- Reagendamento.
- Alteração de profissional.
- Outras comunicações operacionais.

Também discutimos a possibilidade de utilizar vários canais de comunicação, como e-mail, WhatsApp, SMS e integrações com ferramentas corporativas.

Quando o cliente escolher mais de um canal, a intenção é tentar a comunicação pelos canais selecionados, e não utilizar necessariamente um como simples substituto do outro.

Uma falha em um canal não deve ser interpretada automaticamente como motivo para desabilitá-lo.

As preferências do cliente devem prevalecer. Alterações realizadas por colaboradores precisam respeitar solicitações, justificativas e registros adequados.

### 6.1. Estados de comunicação

É importante distinguir:

- Solicitação de envio.
- Processamento.
- Aceitação pelo provedor.
- Envio.
- Entrega confirmada, quando disponível.
- Leitura, quando o canal oferecer essa informação.
- Falha.

A aceitação pelo provedor não significa necessariamente que o destinatário recebeu a mensagem.

### 6.2. Comunicação operacional e comercial

Precisamos distinguir mensagens necessárias à operação do serviço de mensagens promocionais e comerciais.

Consentimento, preferências e requisitos legais deverão ser considerados.

### 6.3. Templates

A comunicação deverá utilizar mensagens claras e adequadas ao contexto.

Exemplos de templates:

- Confirmação de agendamento.
- Lembrete de atendimento.
- Cancelamento.
- Reagendamento.
- Alteração de profissional.
- Pesquisa de satisfação.

Os templates deverão considerar o canal utilizado e a experiência de quem recebe a mensagem.

## 7. Integrações externas

Discutimos algumas possibilidades de integração:

- Microsoft Teams.
- Slack.
- WhatsApp.
- Telegram.
- Agendas externas.

As integrações com Teams e Slack poderão envolver bots, permissões, instalação por empresa e gerenciamento de credenciais.

WhatsApp e Telegram exigirão estudos específicos sobre suas APIs, modelos de autenticação e políticas de utilização.

Não escolhemos fornecedores nem definimos a implementação dessas integrações.

### 7.1. Agenda externa

Como primeira possibilidade, discutimos a disponibilização de arquivos no formato `.ics`.

A plataforma continuará sendo a fonte oficial dos agendamentos.

Quando houver alterações ou cancelamentos, o cliente deverá receber a informação necessária para atualizar sua agenda externa.

Uma integração direta com a API do Google Calendar não foi definida como requisito inicial.

## 8. Experiência e relacionamento com clientes

Foram levantadas ideias para melhorar o relacionamento com as empresas que utilizam a plataforma:

- E-mails de boas-vindas para empresas e usuários.
- Pesquisas de satisfação.
- Coleta de sugestões.
- Pesquisas para entender motivos de cancelamento de contratos.
- Análise das informações coletadas para identificar oportunidades de melhoria.

Essas ideias são possibilidades para evolução do produto, não requisitos definidos para a primeira versão.

A implementação deverá considerar valor comercial, necessidade real e requisitos de privacidade e LGPD.

## 9. Observabilidade e capacidade

A evolução do produto deverá considerar não apenas o funcionamento das funcionalidades, mas também o comportamento operacional da plataforma.

Temas já identificados para estudo:

- Tempo de resposta das operações.
- Percentis de latência, como p50, p95 e p99.
- Tempo gasto na aplicação e no banco de dados.
- Crescimento do volume de dados.
- Concorrência de leitura e escrita.
- Contenção e bloqueios.
- Planos de execução e eficiência das consultas.
- Crescimento do histórico de agendamentos.
- Impacto dos processamentos assíncronos.
- Capacidade dos recursos de infraestrutura.

As decisões de otimização deverão ser fundamentadas em observações e medições, evitando complexidade prematura.

## 10. Direcionamentos já discutidos

Os pontos abaixo representam entendimentos e direcionamentos de negócio, não decisões de implementação:

1. A plataforma deverá atender múltiplas empresas.
2. O isolamento entre empresas é um requisito fundamental.
3. Uma empresa poderá possuir múltiplas unidades.
4. Profissionais poderão atuar em diferentes unidades.
5. A disponibilidade deverá considerar conflitos entre unidades.
6. O histórico de alterações deverá ser preservado.
7. A preferência de comunicação do cliente deverá ser respeitada.
8. A plataforma será a fonte oficial dos agendamentos.
9. A agenda externa será complementar.
10. O produto deverá considerar diferentes segmentos de negócio.
11. As funcionalidades deverão ser justificadas por necessidades reais.
12. Tecnologias e padrões não serão adotados apenas por popularidade.

## 11. Pontos que precisam de aprofundamento

Esta seção não representa uma lista de assuntos ainda não discutidos. Ela reúne temas que já possuem contexto e direcionamentos, mas precisam ser detalhados ou validados.

### Modelo de negócio

- Relação entre empresa, grupo empresarial e unidade.
- Autonomia administrativa de franquias e redes.
- Regras comuns e específicas de cada segmento.
- Definição do primeiro segmento comercial atendido.

### Serviços e profissionais

- Regras de compartilhamento e configuração de serviços entre unidades.
- Profissionais habilitados para cada serviço.
- Serviços que exigem mais de um profissional.
- Duração variável e intervalos.
- Jornadas, pausas, feriados e exceções.

### Agendamentos

- Estados e transições possíveis.
- Regras de reserva temporária e expiração.
- Mecanismo de garantia de consistência sob concorrência.
- Cancelamentos, atrasos e ausência do cliente.
- Prazos de resposta para alterações.
- Pagamentos, sinal e reembolsos.

### Clientes e usuários

- Fluxos de cadastro e autenticação.
- Recuperação de acesso.
- Gestão de papéis, permissões e escopos.
- Vínculo de identidade entre empresas, quando aplicável.

### Comunicação

- Canais disponíveis na primeira versão.
- Preferências e consentimentos.
- Templates e personalização.
- Tratamento de falhas e reprocessamentos.
- Histórico e auditoria.

### Gestão e indicadores

- Relatórios necessários aos gestores.
- Indicadores de ocupação e utilização.
- Cancelamentos e ausência de clientes.
- Satisfação e retenção de empresas.

## 12. Arquitetura e decisões técnicas

**Nenhuma arquitetura definitiva foi escolhida até o momento.**

Ainda não foram definidos:

- Estilo arquitetural.
- Organização de módulos.
- Estratégia de multi-tenancy.
- Banco de dados.
- Estratégia de persistência.
- Mensageria.
- Cache.
- Infraestrutura de implantação.
- Estratégia de escalabilidade.

Essas decisões deverão ser tomadas após o entendimento dos requisitos e a avaliação das alternativas.

## 13. Método de evolução

O projeto será desenvolvido de forma incremental.

Para cada problema:

1. Entender o contexto.
2. Identificar as regras de negócio.
3. Levantar cenários e exceções.
4. Pesquisar alternativas.
5. Avaliar vantagens, desvantagens e riscos.
6. Justificar a decisão.
7. Registrar as consequências.

O README será um documento vivo, atualizado conforme o conhecimento do produto evoluir.

Ideias não serão automaticamente transformadas em requisitos, e solicitações de clientes não serão automaticamente implementadas sem avaliação de valor e viabilidade.
