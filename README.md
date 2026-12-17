# Plataforma de Agendamentos

Versão: 0.1  
Status: Descoberta e levantamento do domínio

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

Entretanto, quando existir um catálogo central de serviços administrado pelo grupo, as decisões do grupo sobre esse catálogo deverão prevalecer sobre as decisões individuais das unidades.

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

Foi estabelecido o direcionamento de que o grupo empresarial manterá um catálogo central de serviços, enquanto cada unidade terá autonomia para decidir quais serviços oferecer e configurar suas condições comerciais, respeitando as decisões do grupo.

A existência de um serviço no catálogo central não significa que todas as unidades deverão oferecê-lo.

Os detalhes dessa relação estão descritos na seção 4. Catálogo de Serviços e Autonomia das Unidades.

### 3.6. Cliente

Representa a pessoa que contrata os serviços.

Os registros de clientes deverão respeitar o isolamento entre empresas.

Não devemos presumir que dois cadastros com o mesmo e-mail representam automaticamente a mesma pessoa.

Um eventual compartilhamento ou vínculo de identidade entre empresas deverá considerar comprovação de identidade e consentimento.

## 4. Catálogo de Serviços e Autonomia das Unidades

Status: Direcionamento discutido.

### 4.1. Catálogo central de serviços e autoridade do grupo

O grupo empresarial será responsável por manter um catálogo central de serviços.

Esse catálogo representa os serviços que podem ser disponibilizados pelas unidades pertencentes ao grupo.

O grupo possui autoridade final sobre a permanência dos serviços nesse catálogo.

Isso significa que:

- O grupo pode incluir novos serviços no catálogo central.
- O grupo pode alterar informações e diretrizes dos serviços.
- O grupo pode decidir pela descontinuação de um serviço do catálogo.
- As unidades não poderão continuar oferecendo um serviço que tenha sido descontinuado pelo grupo.

A autonomia das unidades existe dentro dos limites estabelecidos pelo grupo.

A existência de um serviço no catálogo central não significa que todas as unidades sejam obrigadas a oferecê-lo.

Cada unidade possui autonomia para decidir quais serviços disponibilizar, considerando sua estrutura, capacidade operacional e estratégia comercial.

Entretanto, essa autonomia não permite contrariar uma decisão do grupo sobre a permanência de determinado serviço no catálogo central.

### 4.2. Configuração comercial por unidade

Cada unidade poderá configurar individualmente as condições comerciais e operacionais dos serviços que oferece.

Entre as configurações previstas estão:

- Preço praticado pela unidade.
- Duração de referência sugerida pelo grupo.
- Duração específica configurada para cada profissional.
- Profissionais capacitados para executar o serviço.
- Disponibilidade comercial do serviço.

Uma mesma empresa pode possuir unidades com estruturas e custos operacionais diferentes. Por esse motivo, não devemos presumir que um serviço terá o mesmo preço em todas as unidades.

**Configuração de duração**

O grupo poderá sugerir uma duração de referência para cada serviço no catálogo central. Essa sugestão não deverá ser aplicada automaticamente às unidades.

Cada unidade poderá avaliar a sugestão e decidir se deseja adotá-la ou configurar outro tempo.

Além disso, a duração poderá variar de acordo com o profissional, considerando suas características e sua forma de executar o serviço.

Exemplo:

O grupo sugere uma duração de 40 minutos para o serviço Corte Premium.

Uma unidade poderá adotar essa sugestão como referência, mas configurar tempos diferentes para seus profissionais:

- Profissional A: 40 minutos.
- Profissional B: 50 minutos.
- Profissional C: 60 minutos.

O sistema deverá considerar a duração configurada para o profissional selecionado ao calcular a disponibilidade dos horários.

**Configuração de preço**

Uma unidade localizada em um bairro pode praticar preços diferentes de outra unidade localizada em um shopping de alto padrão, mesmo oferecendo o mesmo serviço.

O preço acordado no momento do agendamento deverá ser preservado no registro daquele compromisso, evitando alterações retroativas decorrentes de mudanças posteriores no catálogo ou nas configurações comerciais da unidade.

### 4.3. Capacidade operacional e profissionais

A disponibilidade de um serviço depende da existência de profissionais capacitados para executá-lo na unidade.

Direcionamentos discutidos:

- Um único profissional capacitado é suficiente para manter o serviço disponível.
- A unidade não deve oferecer um serviço para novos agendamentos quando não possuir profissionais capacitados.
- A disponibilidade do serviço e a disponibilidade dos profissionais são conceitos distintos.
- A saída de um profissional não implica necessariamente a suspensão do serviço, desde que exista outro profissional capacitado.

### 4.4. Suspensão e descontinuação de serviços

A decisão sobre a continuidade comercial dos serviços pode partir da unidade ou do grupo, respeitando a autoridade do grupo sobre o catálogo central.

Foram identificadas situações distintas:

**Suspensão temporária pela unidade**

A unidade poderá suspender temporariamente um serviço quando não possuir capacidade operacional para executá-lo ou por outros motivos internos.

Características:

- O serviço deixa de aceitar novos agendamentos naquela unidade.
- A suspensão não implica sua exclusão definitiva do catálogo central.
- A unidade poderá reativá-lo quando considerar adequado, desde que o serviço permaneça disponível no catálogo central e as condições necessárias sejam atendidas.

**Descontinuação pela unidade**

A unidade poderá decidir que não deseja mais oferecer determinado serviço em sua operação.

Essa decisão pode decorrer de critérios comerciais, financeiros, operacionais ou estratégicos.

Exemplo:

Uma unidade pode decidir descontinuar um serviço de tranças por entender que sua oferta deixou de ser comercialmente interessante diante da concorrência de profissionais autônomos.

Essa decisão afeta a oferta do serviço naquela unidade, mas não determina sua remoção do catálogo central.

**Descontinuação pelo grupo**

O grupo poderá decidir pela descontinuação de um serviço no catálogo central.

Nesse cenário, a decisão deverá ser respeitada por todas as unidades vinculadas ao catálogo, mesmo que alguma delas ainda tenha interesse em oferecer o serviço.

O sistema não deverá avaliar se uma decisão comercial é vantajosa. Essa responsabilidade pertence à empresa ou ao grupo, conforme o nível da decisão.

### 4.5. Impactos sobre agendamentos existentes

A suspensão ou descontinuação de um serviço não deverá apagar seu histórico nem cancelar automaticamente os compromissos existentes.

Quando uma unidade perder a capacidade de executar um serviço que possui agendamentos futuros, deverá tratar os clientes afetados.

O mesmo cuidado deverá existir quando uma decisão do grupo tornar indisponível um serviço que já possui agendamentos futuros nas unidades.

Alternativas discutidas:

- Verificar a possibilidade de atendimento em outra unidade.
- Verificar a possibilidade de deslocamento de um profissional de outra unidade até a unidade original.
- Apresentar serviços alternativos que possam atender à necessidade do cliente.

O cliente deverá ser informado sobre as alternativas e concordar com a solução proposta.

Condições importantes:

- O cliente deve ser informado sobre eventuais diferenças de preço entre unidades.
- O valor originalmente acordado deve ser preservado como referência para o agendamento.
- Qualquer alteração comercial deverá ser apresentada e aceita pelo cliente.
- A empresa deverá comunicar quando um serviço deixar de ser oferecido naquela unidade.
- O histórico do agendamento e das alterações deverá ser preservado.

### 4.6. Histórico e rastreabilidade

Alterações na disponibilidade comercial dos serviços deverão permitir rastreabilidade.

Informações relevantes:

- Serviço afetado.
- Unidade ou grupo responsável.
- Tipo de alteração: suspensão, reativação ou descontinuação.
- Nível da decisão: unidade ou grupo.
- Motivo informado pela empresa, quando aplicável.
- Responsável pela alteração.
- Data e horário da alteração.

Também deverá ser possível relacionar essas alterações aos agendamentos e clientes impactados.

## 5. Agendamentos

### 5.1. Formas de criação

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

### 5.2. Disponibilidade

A disponibilidade deverá considerar:

- Jornada de trabalho do profissional.
- Unidade de atendimento.
- Duração do serviço.
- Agendamentos existentes.
- Pausas e indisponibilidades.
- Atuação do profissional em outras unidades.

O sistema deverá considerar a disponibilidade global do profissional para evitar conflitos entre unidades.

### 5.3. Concorrência de agendamentos

Já discutimos o cenário em que duas pessoas tentam reservar simultaneamente o mesmo horário.

Direcionamentos levantados:

- Deve existir uma reserva temporária do horário.
- A concorrência precisa ser tratada para impedir confirmações conflitantes.
- A expiração da reserva não pode depender exclusivamente de timers em memória.
- O banco de dados deverá ser considerado a fonte oficial do estado da reserva.
- Precisamos considerar condições de corrida entre expiração, confirmação e novas solicitações.

Ainda não escolhemos o mecanismo técnico que garantirá essas condições.

### 5.4. Reagendamento e substituição de profissional

Discutimos o cenário em que um profissional não poderá realizar um atendimento previamente agendado.

Uma possível substituição deverá considerar:

1. Disponibilidade de outro profissional.
2. Concordância do profissional substituto com as condições financeiras.
3. Concordância do cliente com a alteração.
4. Preservação do valor originalmente acordado.
5. Registro do histórico da alteração.

Caso alguma das partes não concorde, ou o cliente não responda dentro do prazo estabelecido, o horário poderá ser liberado.

O processo deverá preservar o histórico da operação, sem apagar as informações anteriores.

### 5.5. Histórico

As alterações realizadas em um agendamento deverão ser rastreáveis.

Precisamos conseguir identificar o que aconteceu, quando aconteceu e quem realizou ou solicitou a alteração.

## 6. Identidade, autenticação e autorização

Já discutimos a importância de separar três conceitos:

- Identidade: quem é o usuário.
- Papel: qual função ele exerce no negócio.
- Permissão e escopo: quais operações pode executar e sobre quais recursos.

Exemplo: um gerente poderá visualizar os agendamentos da unidade sob sua responsabilidade, sem necessariamente possuir acesso aos dados de todas as unidades da empresa.

Também discutimos:

- Clientes pertencem ao contexto da empresa em que foram cadastrados.
- Não devemos unificar clientes automaticamente apenas por coincidência de e-mail.
- Um eventual vínculo de identidade entre empresas deverá exigir comprovação e consentimento.
- MFA poderá ser uma política adicional por empresa, sem eliminar os requisitos mínimos de segurança da plataforma.

Ainda precisamos detalhar os papéis, permissões e fluxos de identidade.

## 7. Comunicação com os clientes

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

### 7.1. Estados de comunicação

É importante distinguir:

- Solicitação de envio.
- Processamento.
- Aceitação pelo provedor.
- Envio.
- Entrega confirmada, quando disponível.
- Leitura, quando o canal oferecer essa informação.
- Falha.

A aceitação pelo provedor não significa necessariamente que o destinatário recebeu a mensagem.

### 7.2. Comunicação operacional e comercial

Precisamos distinguir mensagens necessárias à operação do serviço de mensagens promocionais e comerciais.

Consentimento, preferências e requisitos legais deverão ser considerados.

### 7.3. Templates

A comunicação deverá utilizar mensagens claras e adequadas ao contexto.

Exemplos de templates:

- Confirmação de agendamento.
- Lembrete de atendimento.
- Cancelamento.
- Reagendamento.
- Alteração de profissional.
- Pesquisa de satisfação.

Os templates deverão considerar o canal utilizado e a experiência de quem recebe a mensagem.

## 8. Integrações externas

Discutimos algumas possibilidades de integração:

- Microsoft Teams.
- Slack.
- WhatsApp.
- Telegram.
- Agendas externas.

As integrações com Teams e Slack poderão envolver bots, permissões, instalação por empresa e gerenciamento de credenciais.

WhatsApp e Telegram exigirão estudos específicos sobre suas APIs, modelos de autenticação e políticas de utilização.

Não escolhemos fornecedores nem definimos a implementação dessas integrações.

### 8.1. Agenda externa

Como primeira possibilidade, discutimos a disponibilização de arquivos no formato `.ics`.

A plataforma continuará sendo a fonte oficial dos agendamentos.

Quando houver alterações ou cancelamentos, o cliente deverá receber a informação necessária para atualizar sua agenda externa.

Uma integração direta com a API do Google Calendar não foi definida como requisito inicial.

## 9. Experiência e relacionamento com clientes

Foram levantadas ideias para melhorar o relacionamento com as empresas que utilizam a plataforma:

- E-mails de boas-vindas para empresas e usuários.
- Pesquisas de satisfação.
- Coleta de sugestões.
- Pesquisas para entender motivos de cancelamento de contratos.
- Análise das informações coletadas para identificar oportunidades de melhoria.

Essas ideias são possibilidades para evolução do produto, não requisitos definidos para a primeira versão.

A implementação deverá considerar valor comercial, necessidade real e requisitos de privacidade e LGPD.

## 10. Observabilidade e capacidade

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

## 11. Direcionamentos já discutidos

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
13. O grupo empresarial manterá um catálogo central de serviços.
14. O grupo possui autoridade final sobre a permanência dos serviços no catálogo central.
15. As unidades terão autonomia para aderir aos serviços e configurar suas condições comerciais, respeitando as decisões do grupo.
16. Os preços dos serviços poderão variar entre unidades.
17. A oferta de um serviço dependerá da existência de profissionais capacitados na unidade.
18. A suspensão temporária e a descontinuação definitiva deverão ser tratadas como situações distintas.
19. A decisão comercial de manter ou descontinuar um serviço pertence à empresa ou ao grupo, conforme o nível de decisão.
20. A suspensão ou descontinuação não deverá apagar o histórico nem cancelar automaticamente agendamentos existentes.
21. Clientes afetados deverão ser comunicados e poderão receber alternativas de atendimento.

## 12. Pontos que precisam de aprofundamento

Esta seção não representa uma lista de assuntos ainda não discutidos. Ela reúne temas que já possuem contexto e direcionamentos, mas precisam ser detalhados ou validados.

### Modelo de negócio

- Relação entre empresa, grupo empresarial e unidade.
- Autonomia administrativa de franquias e redes.
- Regras comuns e específicas de cada segmento.
- Definição do primeiro segmento comercial atendido.

### Serviços e profissionais

- Regras de compartilhamento e configuração de serviços entre unidades.
- Impactos operacionais de alterações no catálogo central.
- Profissionais habilitados para cada serviço.
- Serviços que exigem mais de um profissional.
- Duração variável e intervalos.
- Jornadas, pausas, feriados e exceções.
- Regras para deslocamento de profissionais entre unidades.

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

## 13. Arquitetura e decisões técnicas

### 13.1. Direção arquitetural inicial

A direção inicial é desenvolver a plataforma como um **monólito modular**, utilizando conceitos de Domain-Driven Design (DDD) para orientar a modelagem do domínio e Arquitetura Hexagonal para organizar as dependências entre as camadas.

A proposta é iniciar com uma estrutura simples, permitindo evolução conforme as necessidades reais da aplicação.

O objetivo é manter as responsabilidades bem definidas, reduzir acoplamentos desnecessários e preservar a independência das regras de negócio em relação às tecnologias de infraestrutura.

### 13.2. Organização inicial dos projetos

A estrutura inicial será dividida em quatro projetos:

- **API:** responsável pela comunicação externa, recebimento das requisições HTTP, autenticação, autorização e apresentação das respostas.
- **Application:** responsável pela orquestração dos casos de uso, coordenação de comandos e consultas e controle do fluxo das operações.
- **Domain:** responsável pelo modelo de negócio, incluindo entidades, objetos de valor, comportamentos, regras e invariantes.
- **DataAccess:** responsável pelo acesso aos dados, persistência, mapeamentos do Entity Framework Core e implementação dos contratos necessários à Application.

Essa divisão representa uma organização inicial das responsabilidades. A estrutura dos módulos de negócio ainda será definida durante a modelagem.

### 13.3. Direção das dependências

As dependências deverão respeitar a independência do domínio e a separação entre regras de negócio e infraestrutura.

Direcionamentos discutidos:

- A API deverá encaminhar as operações para a Application, sem acessar diretamente o DataAccess para executar consultas ou persistências.
- A Application deverá conhecer os contratos necessários às operações, sem depender das implementações concretas de persistência.
- O DataAccess será responsável por implementar os contratos de acesso aos dados.
- O Domain não deverá depender da API, do Entity Framework Core ou do banco de dados.
- As regras de negócio deverão permanecer independentes dos detalhes técnicos de infraestrutura.

A composição das dependências concretas será responsabilidade da configuração da aplicação.

### 13.4. Responsabilidades nas operações

Em operações como o cancelamento de um agendamento, as responsabilidades deverão ser separadas:

1. A API recebe a solicitação.
2. A Application coordena o caso de uso.
3. O Domain avalia as regras de negócio e realiza a transição de estado permitida.
4. A Application solicita a persistência por meio do contrato definido.
5. O DataAccess executa a operação no banco de dados.
6. A Application coordena o resultado e a API apresenta a resposta adequada.

Uma alteração realizada em memória não significa que a operação foi persistida com sucesso.

A confirmação de uma operação dependerá do resultado da persistência. Falhas durante a gravação deverão ser tratadas sem informar ao usuário que a operação foi concluída.

### 13.5. Consultas e comandos

As consultas e os comandos deverão passar pela Application.

O Domain não será utilizado como uma camada genérica de consultas. Seu papel principal será representar e proteger as regras de negócio.

A Application coordenará a obtenção dos dados necessários, enquanto o DataAccess executará as operações de leitura e escrita.

A adoção de CQRS poderá ser avaliada futuramente, caso exista uma necessidade concreta de separar os modelos ou fluxos de leitura e escrita.

Essa adoção não será considerada um requisito inicial.

### 13.6. Persistência e banco de dados

A direção técnica inicial considera:

- Entity Framework Core como tecnologia de persistência.
- Estratégia Code First para evolução do modelo e do esquema do banco.
- Fluent API e ModelBuilder para configuração dos mapeamentos.
- PostgreSQL como candidato inicial a banco de dados relacional.

Os detalhes de implementação deverão respeitar a separação entre domínio e infraestrutura.

As classes do domínio não deverão depender de configurações específicas do Entity Framework Core.

### 13.7. Evolução arquitetural e observabilidade

A arquitetura deverá evoluir conforme as necessidades reais da aplicação.

A observabilidade será utilizada para identificar gargalos, avaliar o comportamento das operações e orientar decisões de melhoria.

A adoção de novas tecnologias ou padrões deverá considerar:

- O problema que se pretende resolver.
- O benefício esperado.
- A complexidade introduzida.
- O custo operacional e de manutenção.
- A capacidade da equipe de sustentar a solução.

Tecnologias como cache, mecanismos especializados de busca e padrões como CQRS poderão ser avaliados quando houver justificativa concreta.

A evolução não deverá ocorrer apenas por popularidade de tecnologias ou antecipação de necessidades hipotéticas.

### 13.8. Critérios para decisões técnicas

As decisões arquiteturais deverão respeitar três princípios:

1. **Necessidade antes da tecnologia:** primeiro identificar o problema, depois avaliar as soluções.
2. **Simplicidade antes da complexidade:** se uma solução mais simples atender à necessidade, sua utilização deverá ser considerada.
3. **Evolução baseada em evidências:** mudanças arquiteturais deverão ser orientadas por necessidades observadas, medições e avaliação de resultados.

As direções descritas nesta seção serão validadas durante a modelagem e implementação da plataforma.

## 14. Método de evolução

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
