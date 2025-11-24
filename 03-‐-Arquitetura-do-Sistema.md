# Arquitetura do Sistema

O projeto foi desenvolvido com base em uma **arquitetura de microserviços**, separando os principais módulos da aplicação para garantir escalabilidade e facilidade de manutenção.

### 🔧 Estrutura dos Microserviços
- **User Service** — responsável pelo cadastro e autenticação de usuários.
- **Product Service** — gerencia o cadastro, edição e listagem de produtos.
- **Config Service** - Configuração centralizada (Spring Cloud Config).
- **Gateway Service**: roteamento dos microserviços.
- **Discovery Service**: registro e descoberta de serviços.

Cada microserviço possui sua própria base de dados e se comunica via **REST APIs**.

### 🔄 Comunicação
Os serviços se comunicam por meio de requisições HTTP, garantindo independência entre os módulos.

### 🗃️ Banco de Dados
O **PostgreSQL** é utilizado em todos os microserviços, com tabelas específicas para cada contexto de negócio.

### 📱 Integração com o App Mobile
O front-end desenvolvido em **React Native** consome as APIs REST do back-end, exibindo os dados e permitindo a interação com os serviços.
