
# 🛠️ Guia de Instalação e Execução — SwapClass

## 📋 Pré-requisitos

Antes de iniciar, certifique-se de ter instalado:

### 🔹 Backend (Java + Spring Boot + Microservices)

* **Docker**
* **Docker Compose**
* **Git**
* (Opcional) **Java 17+**

### 🔹 Frontend (React Native + Expo)

* **Node.js (LTS)**
* **NPM** ou **Yarn**
* **Expo CLI / Expo Go**
* **Git**
* (Opcional) **Android Studio** / **Xcode**

---

# ⚙️ Backend — Executando os Microserviços

1. **Clone o repositório do backend**

```
git clone <URL-do-repositório-backend>
```

2. **Acesse o diretório onde está o Docker Compose**

```
cd backend/
```

3. **Suba todos os microsserviços e o banco de dados**

```
docker-compose up --build -d
```

4. **Verifique se está tudo rodando**

```
docker ps
```

O **API Gateway** ficará disponível na porta:

```
8765
```

---

# 🌐 Encontrando o seu IPv4 (necessário para o app)

O aplicativo precisa acessar o backend pela rede local usando seu **IPv4**.

### Como obter:

1. Abra o **CMD**
2. Execute:

```
ipconfig
```

3. Procure por:

```
Endereço IPv4 . . . . . . : 192.168.x.x
```

Esse será o IP usado para acessar:

```
http://SEU-IPV4:8765
```

Exemplo:

```
http://192.168.0.15:8765
```

---

# 📱 Frontend — Executando o Aplicativo

1. **Clone o repositório do frontend**

```
git clone <URL-do-repositório-frontend>
```

2. **Acesse o diretório**

```
cd frontend/
```

3. **Instale as dependências**

```
npm install
```

ou

```
yarn install
```

---

# 🔧 Configurando o acesso ao Backend (API)

No frontend, a URL do backend fica em:

```
src/services/api.js
```

Exemplo de configuração:

```javascript
import axios from "axios";

export const API_BASE_URL = "http://192.168.0.15:8765"; // seu IPv4 aqui

export const api = axios.create({
  baseURL: API_BASE_URL,
  timeout: 5000,
});
```

🔸 **Sempre usar o IPv4 + porta 8765**
🔸 O celular (Expo Go) deve estar **na mesma rede Wi-Fi** que o backend

---

# ▶️ Iniciando o App com Expo

Execute:

```
npx expo start
```

ou:

```
npm start
```

O **Metro Bundler** será aberto.

Agora você pode:

### 📱 No celular físico (Expo Go)

* Abra o app **Expo Go**
* Escaneie o QR Code exibido

### 🤖 Android emulador

Pressione:

```
a
```

### 🍎 Simulador iOS

Pressione:

```
i
```

*(Apenas macOS)*
