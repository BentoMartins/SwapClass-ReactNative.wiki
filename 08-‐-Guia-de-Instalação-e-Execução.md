# Guia de Instalação e Execução

### 🔹 Pré-requisitos
Antes de iniciar, garanta que as seguintes ferramentas estejam instaladas no seu ambiente:
- **Node.js** e **npm**
- **Java 17** ou superior
- **PostgreSQL**
- **Expo CLI**
- **Git**

---

## 🧠 Clonando o projeto

Abra o terminal e execute:

```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
cd seu-repositorio
````

---

## ⚙️ Back-end

1. Acesse a pasta do serviço desejado, por exemplo:

```bash
cd backend/user-service
```

2. Configure o arquivo `application.properties` com suas credenciais do banco de dados PostgreSQL, como no exemplo abaixo:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/nome_do_banco
spring.datasource.username=seu_usuario
spring.datasource.password=sua_senha
spring.jpa.hibernate.ddl-auto=update
```

3. Execute o microserviço com o comando:

```bash
mvn spring-boot:run
```

4. O serviço estará disponível em:

```
http://localhost:8080
```

(ou na porta definida em `application.properties`)

---

## 📱 Front-end

1. Acesse a pasta do front-end:

```bash
cd frontend
```

2. Instale as dependências:

```bash
npm install
```

3. Execute o app:

```bash
npx expo start
```

4. Com o **Expo Go** instalado no seu celular (Android/iOS), escaneie o QR Code gerado no terminal para abrir o app.

---

## 🧩 Banco de Dados

1. Inicie o PostgreSQL no seu ambiente local.
2. Crie o banco de dados utilizado pelos microserviços:

```sql
createdb -U postgres db_product
createdb -U postgres db_currency
createdb -U postgres db_user
```

---

✅ **Após tudo configurado**, basta:

1. Iniciar todos os microserviços do back-end.
2. Executar o app no Expo.
3. Testar as rotas e funcionalidades conectadas.