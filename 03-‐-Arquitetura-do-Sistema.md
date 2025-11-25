# 🏗️ Arquitetura do Sistema — SwapClass (React Native)

## 📌 Visão Geral

O **SwapClass** é um app mobile feito em **React Native + Expo**, criado para facilitar compra e venda de produtos entre universitários.
A arquitetura prioriza **componentização**, **organização**, **reutilização de código** e **manutenibilidade**.

---

## 🛠️ Stack Tecnológico

* **React Native (0.81)** — base do app
* **Expo (54)** — build e ferramentas
* **React Navigation** — navegação entre telas
* **Axios** — comunicação com o backend
* **Google Fonts (Montserrat)** — tipografia principal

---

## 📂 Estrutura de Diretórios (Simplificada)

```
src/
├── components/      # Componentes reutilizáveis
├── pages/           # Telas da aplicação
├── routes/          # Navegação
└── utils/           # Funções auxiliares (responsividade, helpers)
```

**Principais arquivos:**

* `App.js`: ponto de entrada da aplicação
* `routes/index.js`: configuração da navegação
* `utils/responsive.js`: sistema de design responsivo

---

## 🎨 Componentização

O app usa uma estrutura dividida em:

* **Components**: Botões, cards, inputs, headers, etc.
* **Pages**: Telas completas como Login, Home, Detalhes do Produto, Perfil.
* **Utils**: Funções auxiliares (ex.: responsividade, navegação).

Cada componente possui **uma única responsabilidade** e pode ser facilmente reutilizado.

---

## 🧭 Navegação

O app usa **React Navigation (Stack)**:

```
Welcome → Login/Register → Home
                         ├── Category
                         ├── ProductDetail
                         ├── Sell
                         └── UserProfile
```

---

## 🌐 Comunicação com a API

* Feita via **Axios**
* Cada tela faz suas próprias requisições
* Padrões:

  * Loading → Sucesso → Erro
  * Feedback visual com componentes reutilizáveis

---

## 📱 Responsividade

Gerenciada pelo arquivo `responsive.js`, que inclui:

* Escalas (largura, altura, fonte)
* Breakpoints
* Constantes para tamanhos, paddings e bordas

Uso simples:

```javascript
import { RESPONSIVE } from '../utils/responsive';
```

---

## 👍 Boas Práticas Adotadas

* Componentes pequenos e reutilizáveis
* Organização clara das pastas
* Responsividade
* Navegação centralizada
* Código limpo e fácil de manter