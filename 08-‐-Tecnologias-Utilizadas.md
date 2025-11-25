# 🛠️ Tecnologias Utilizadas — SwapClass

## 📋 Visão Geral

O **SwapClass** utiliza um conjunto de tecnologias modernas para desenvolvimento mobile multiplataforma, garantindo desempenho, escalabilidade e uma evolução contínua do projeto.

---

# 🎯 Tecnologias Centrais

## **React Native**

* **Versão:** 0.81.4
* **Descrição:** Framework para desenvolvimento mobile multiplataforma.
* **Uso:** Base da aplicação e criação de componentes nativos.

## **React**

* **Versão:** 19.1.0
* **Descrição:** Biblioteca JavaScript para interfaces de usuário.
* **Uso:** Hooks, gerenciamento de estado e composição de componentes.

## **Expo**

* **Versão:** ~54.0.10
* **Descrição:** SDK e ferramenta de build voltada ao ecossistema React Native.
* **Uso:** Execução, desenvolvimento, build e acesso a APIs nativas sem necessidade de configuração manual.

---

# 🧭 Navegação

## **React Navigation**

* **Versão:** ^7.1.17
* **Descrição:** Solução completa de navegação para React Native.
* **Uso:** Estruturação da navegação entre telas.

## **React Navigation Native Stack**

* **Versão:** ^7.3.26
* **Descrição:** Navegação em pilha com componentes nativos otimizados.
* **Uso:** Fluxo principal de navegação do aplicativo.

---

# 🌐 Comunicação

## **Axios**

* **Versão:** ^1.12.2
* **Descrição:** Cliente HTTP para realização de requisições.
* **Uso:** Comunicação com o backend via API Gateway.

---

# 🎨 UI e Design

## **Expo Linear Gradient**

* **Versão:** ^15.0.7
* **Descrição:** Implementação de gradientes lineares nativos.
* **Uso:** Composição visual e efeitos nas telas.

## **React Native Safe Area Context**

* **Versão:** ~5.6.0
* **Descrição:** Gerenciamento das áreas seguras (notch, bordas, status bar).
* **Uso:** Layout responsivo e seguro.

## **React Native Screens**

* **Versão:** ~4.16.0
* **Descrição:** Otimização da navegação e do gerenciamento de telas.
* **Uso:** Melhor performance e transições mais suaves.

---

# 📝 Tipografia

## **Expo Google Fonts — Montserrat**

* **Versão:** ^0.4.2
* **Descrição:** Integração da fonte Montserrat ao Expo.
* **Uso:** Fonte primária utilizada no design do aplicativo.

---

# 🔧 Utilitários

## **Expo Status Bar**

* **Versão:** ~3.0.8
* **Descrição:** Controle sobre comportamento e aparência da barra de status.
* **Uso:** Personalização visual da barra superior do dispositivo.

---

# 📦 Gerenciamento de Dependências e Ambiente

## **npm / Yarn**

* Utilizados para instalação e gerenciamento de dependências declaradas no `package.json`.
* Garantem a consistência entre ambientes de desenvolvimento.

## **Node.js**

* **Versão mínima recomendada:** **17 ou superior**
* **Uso no projeto:** Execução do ambiente JavaScript, gerenciamento de pacotes e suporte ao Expo, React Native e scripts de desenvolvimento.

---

# 🚀 Scripts Disponíveis

```bash
npm start         # Inicia o servidor Expo (Metro Bundler)
npm run android   # Abre o app no emulador Android
npm run ios       # Abre o app no simulador iOS
```

---

# 📱 Plataformas Suportadas

* **Android** (via Expo)
* **iOS** (via Expo)

---

# 🔄 Controle de Versões

As versões das dependências são mantidas e controladas pelos arquivos:

* `package.json`
* `package-lock.json`

Assegurando reprodutibilidade do ambiente.