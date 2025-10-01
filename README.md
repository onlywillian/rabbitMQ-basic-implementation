RabbitMQ com JavaScript – Work Queues

Este projeto implementa um exemplo básico do RabbitMQ
 em JavaScript utilizando o padrão Work Queues.
A ideia é demonstrar como produtores e consumidores se comunicam através de filas, permitindo distribuir tarefas de forma balanceada.

📦 Pré-requisitos

Node.js
 (>= 18.x)

npm

Docker
 (para rodar o RabbitMQ localmente)

🚀 Instalação e Execução
1. Instalar dependências
npm install

2. Subir o RabbitMQ com Docker
docker run -it --rm --name rabbitmq \
  -p 5672:5672 -p 15672:15672 \
  rabbitmq:4-management


5672 → Porta para aplicações se conectarem ao RabbitMQ

15672 → Porta do painel de administração (UI)

Acesse o painel em:
👉 http://localhost:15672

Usuário/Senha padrão: guest / guest

📂 Estrutura do Projeto
.
├── producer.js   # Produz mensagens e envia para a fila
├── worker.js     # Consome mensagens da fila (pode rodar múltiplos)
├── package.json
└── README.md

▶️ Executando
1. Enviar mensagens para a fila
node producer.js "Tarefa 1"
node producer.js "Tarefa 2"

2. Iniciar um consumidor (worker)
node worker.js

3. Escalar consumidores

Abra múltiplos terminais e rode:

node worker.js


O RabbitMQ distribui as mensagens entre os workers disponíveis (round-robin).

📖 Referência

Baseado na documentação oficial:
👉 RabbitMQ Tutorials – Work Queues
