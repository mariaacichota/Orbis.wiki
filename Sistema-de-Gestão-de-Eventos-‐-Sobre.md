# Descrição

O Sistema de Gestão de Eventos é uma plataforma desenvolvida para otimizar o planejamento, organização e administração de eventos de diversos tipos, como conferências, shows, workshops, palestras, entre outros. A plataforma permite que organizadores criem, publiquem e promovam eventos, vendam ingressos e gerenciem o fluxo de inscrições e participantes. Além disso, os participantes podem visualizar os eventos disponíveis, comprar ingressos, se inscrever em atividades e acompanhar informações relevantes, como data, local, palestrantes e programação. O sistema tem como objetivo proporcionar uma gestão eficiente e simplificada, atendendo tanto organizadores quanto participantes, com funcionalidades voltadas para pagamento, comunicação e feedback.

# Objetivo de Aprendizagem

● Implementação de um sistema de criação, promoção e gerenciamento de eventos;

● Integração de funcionalidades de pagamento para venda de ingressos e inscrições;

● Desenvolvimento de uma interface intuitiva para os participantes, com busca e filtros de eventos;

● Gestão de participantes e comunicação entre organizadores e inscritos.

# Funcionalidades Principais

## Cadastro e Autenticação de Usuários
Os usuários podem criar uma conta no sistema, podendo se registrar como participantes ou organizadores de eventos. A plataforma oferece login com autenticação por e-mail, senha e a opção de login social (Google, Facebook, etc.). Além disso, cada usuário possui um perfil onde pode gerenciar seus eventos, inscrições e consultar o histórico de participação.

## Criação e Gerenciamento de Eventos
Os organizadores têm a capacidade de criar eventos com informações detalhadas, como título, descrição, data, horário, local, palestrantes, atividades e imagens. O sistema permitirá a inclusão de categorias e tags para organizar os eventos (ex: Tecnologia, Música, Educação, etc.). Os organizadores também poderão definir tipos de ingressos (inteira, meia-entrada, VIP, etc.), com preços variados, descontos, capacidade máxima do evento e a quantidade de ingressos disponíveis para venda.

## Venda de Ingressos e Inscrição
A plataforma oferece a funcionalidade de venda de ingressos online, com integração a sistemas de pagamento como PayPal, Stripe ou gateways locais (ex: PagSeguro, MercadoPago). Os participantes poderão escolher o tipo de ingresso, efetuar o pagamento e receber a confirmação de compra. O envio de ingressos será feito por e-mail (com QR Code ou código de barras) para facilitar o check-in no evento. Também será possível oferecer ingressos gratuitos ou com diferentes faixas de preços, como ingressos para atividades extras ou workshops dentro do evento principal.

## Agenda e Programação do Evento
O sistema proporciona a visualização da programação completa do evento, incluindo palestras, workshops, sessões de networking, entre outras atividades. A organização do evento será feita em diferentes sessões, com horários definidos para cada atividade. A funcionalidade de "favoritar" permite que os participantes selecionem atividades ou programações específicas para não perder eventos importantes.

## Sistema de Inscrições
Os participantes poderão se inscrever em atividades específicas dentro do evento, como workshops ou sessões temáticas. Quando necessário, haverá limitação de inscrições por atividade, com controle de capacidade e lista de espera. Os organizadores poderão gerenciar as inscrições, com possibilidade de cancelamento ou transferência.

## Gestão de Participantes
Os organizadores terão acesso à lista de participantes inscritos, podendo exportar os dados para relatórios (ex: CSV, PDF). A plataforma oferece funcionalidades para confirmar ou cancelar inscrições de participantes, além de permitir o gerenciamento de participantes VIP ou especiais, garantindo acesso a funcionalidades exclusivas, como entrada prioritária ou áreas restritas.

## Notificações e Comunicação
O sistema enviará notificações automáticas por e-mail ou diretamente na plataforma, informando sobre mudanças de horário, novas atividades ou atualizações do evento. A comunicação direta entre organizadores e participantes estará disponível para enviar informações importantes antes e durante o evento, como mudanças de sala, informações de última hora ou lembretes sobre horários de início do evento e atividades específicas.

## Check-in no Evento
A plataforma oferece um sistema de check-in para registrar a chegada dos participantes, utilizando QR Code, código de barras ou um aplicativo de escaneamento. O check-in permitirá o controle de entrada, evitando fraudes. Os organizadores poderão escolher entre check-in online antecipado ou presencial no evento, conforme sua preferência.

## Feedback e Avaliações
Após o evento, os participantes poderão avaliar palestras, workshops e a experiência geral. O sistema coletará feedbacks sobre a organização do evento, a satisfação dos participantes e a qualidade das atividades realizadas. Esses feedbacks serão transformados em relatórios para os organizadores, permitindo melhorias nas edições futuras.

## Painel de Administração e Relatórios
O painel de administração oferece aos organizadores as ferramentas necessárias para gerenciar os eventos, editar informações, visualizar participantes e monitorar vendas de ingressos. Relatórios detalhados serão gerados, abrangendo vendas de ingressos, número de participantes, feedback recebido e outros dados relevantes. Além disso, as estatísticas do evento serão apresentadas, como tipos de ingressos vendidos, ocupação das atividades e taxas de comparecimento.

## Especificações da Implementação do Sistema
### Backend
O Back-End do projeto utilizou Java como tecnologia principal. Junto a essa linguagem, foram utilizados: Spring Boot, Spring Security, Spring Data JPA
Spring Boot, Hibernate Validator, Maven, H2, PostgreSQL e Lombok. 

### Frontend
O Front-End do projeto utilizou React.js como tecnologia principal. Junto a essa linguagem, foram utilizados: APIs, React Router DOM, CSS Modules, DevOps, Docker e Docker Compose, e Kubernetes.
