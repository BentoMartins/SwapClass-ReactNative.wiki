## Estrutura do Back-end

**Repositório:** [SwapClass-Microservices](https://github.com/RicardoZanandrea/SwapClass-Microservices)

O back-end é implementado em **Java 17 com Spring Boot**, utilizando uma arquitetura de **microserviços**. Cada serviço é independente e possui sua própria estrutura de pastas.

### 📂 Estrutura Geral do Repositório

```bash
SwapClass-Microservices/
├── auth-service/           # Serviço de autenticação
├── config-service/         # Serviço de configuração centralizada
├── greeting-service/       # Serviço de saudações
├── currency-service/       # Serviço de conversão de moedas
├── discovery-service/      # Serviço de descoberta (Eureka)
├── gateway-service/        # API Gateway
├── product-service/        # Serviço de produtos
└── README.md               # Documentação principal
```

### 🏗️ Estrutura Interna de Cada Microserviço

Cada microserviço segue uma estrutura padrão:

```bash
src/
├── main/
│   ├── java/
│   │   └── com/
│   │       └── swapclass/
│   │           └── [nome-do-serviço]/
│   │               ├── controller/     # Endpoints REST
│   │               ├── service/        # Lógica de negócio
│   │               ├── repository/     # Acesso ao banco de dados (JPA)
│   │               ├── model/          # Entidades de domínio
│   │               └── dto/            # Data Transfer Objects (quando aplicável)
│   └── resources/
│       ├── application.properties       # Configurações do serviço
│       └── [outros-arquivos-de-configuracao]
└── test/
    └── java/
        └── com/
            └── swapclass/
                └── [nome-do-serviço]/
                    └── [testes-unitarios]
```

### 📝 Observações

* **Controller:** Define os endpoints REST que expõem a API do serviço.
* **Service:** Contém a lógica de negócio do serviço.
* **Repository:** Responsável pela comunicação com o banco de dados, geralmente utilizando Spring Data JPA.
* **Model:** Define as entidades de domínio que representam os dados do serviço.
* **DTO (Data Transfer Object):** Utilizado para transferir dados entre camadas ou serviços, quando necessário.

Cada microserviço possui sua própria configuração e pode ser executado de forma independente, facilitando a escalabilidade e manutenção do sistema.
