# Contratos das APIs para a Realtime Chat Platform

## Objetivos das APIs/Serviços & Gateways (Service Contract):

auth-service

	1. Permitir ao usuário iniciar sessão 
	2. Permitir ao usuário a criação conta;

user-service

	1. Consultar informações públicas de usuários;
	
messaging-service

	1. Enviar mensagens;
	2. Listar mensagens;
	3. Emitir eventos em tempo real.

conversation-service:
	
	1. Criar conversas privadas;
	
websocket-service ou gateway

	1. Gerenciar conexões websocket;
	2. Autenticar conexões;
	3. Distribuir eventos em tempo real;
	4. Gerenciar salas;
	5. Encaminhar eventos aos serviços corretos;
	6. Aplicar rate limits. 
	
## Eventos do Sistema (Events Contract)

Esses eventos normalmente viram contratos WebSocket, filas (RabbitMQ) ou eventos internos entre microserviços.

### user events

- user.created
- user.session_created

### message events

- message.created
- message.received

### conversation events

- conversation.created

### segurança events (muito útil para auditoria)

- auth.login_succeeded
- auth.login_failed
