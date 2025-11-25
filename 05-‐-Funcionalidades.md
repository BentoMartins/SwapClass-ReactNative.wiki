# 📱 Funcionalidades do App — SwapClass

## 🎯 Visão Geral

O **SwapClass** é uma plataforma mobile desenvolvida para facilitar a troca, venda e compra de produtos entre estudantes universitários, proporcionando uma experiência simples, rápida e segura dentro do ambiente acadêmico.

---

# 🔐 Autenticação

## Welcome Screen

* Tela inicial de apresentação
* Opções para acessar Login ou Registro

## Login

* Autenticação do usuário
* Campos: **e-mail** e **senha**
* Validação de credenciais

## Registro

* Criação de nova conta
* Formulário completo de cadastro
* Verificação e validação de dados inseridos

## Tela de Sucesso

* Exibida após ações importantes (cadastro, publicação etc.)
* Feedback visual e informativo para o usuário

---

# 🏠 Navegação Principal

## Home Screen

* Listagem inicial de produtos
* Grid responsivo
* Campo de busca
* Navegação para categorias
* Acesso rápido aos favoritos

**Funcionalidades:**

* Carregamento dos produtos via API
* Tratamento de loading e erro
* Exibição otimizada para diferentes tamanhos de tela

## Category Screen

* Exibição de produtos filtrados por categoria
* Filtros específicos
* Navegação simples e intuitiva

## Product Detail Screen

* Exibição completa do produto
* Imagem do produto
* Informações: preço, categoria, condição e descrição
* Opção de favoritar
* Botão para contato com o vendedor

---

# ❤️ Favoritos

## Favorites Screen

* Lista de produtos favoritados
* Interface em grid
* Remoção de favoritos
* Exibição de preços e detalhes essenciais

**Componente:** `FavoriteProductCard`

* Layout otimizado
* Remoção rápida de favoritos
* Exibição clara do preço e imagem

---

# 💰 Vendas

## Sell Screen

* Publicação de novos anúncios
* Formulário claro e validado

**Campos disponíveis:**

* Título
* Descrição
* Preço
* Categoria
* Condição
* Upload de imagens

## My Ads Screen

* Listagem de anúncios do usuário

---

# 👤 Perfil do Usuário

## User Profile Screen

* Foto e informações básicas do usuário
* Menu centralizado de opções

**Acessos disponíveis:**

* Meus Favoritos
* Meus Anúncios
* Perguntas Frequentes
* Contato com Suporte

---

# 🔍 Busca e Navegação

## Sistema de Busca

* Barra de busca na Home
* Filtro por texto
* Resultados em tempo real

## Navegação

* Bottom Navigation Bar
* Acesso rápido às telas principais:
  **Home, Busca, Publicar, Favoritos e Perfil**
* Ícones com estados ativo/inativo

---

# 📞 Suporte

## FAQ Screen

* Perguntas frequentes
* Seções bem organizadas

## Support Screen

* Formulário de contato
* Envio de mensagens para suporte
* Outros canais de comunicação

## Info Screen

* Informações sobre o projeto
* Detalhes da equipe
* Propósito do SwapClass

---

# 🎨 Componentes Principais

### AppHeader

* Cabeçalho padrão
* Título centralizado
* Botão de voltar
* Ações adicionais opcionais

### BottomNavigationBar

* Navegação inferior persistente
* Cinco abas principais
* Indicador visual de item ativo

### ProductCard

* Card geral para listagem de produtos
* Título, preço e imagem
* Botão de favoritar
* Navegação para detalhes

### FavoriteProductCard

* Layout focado em favoritos
* Badge de preço
* Remoção rápida

### MyAdsProductCard

* Gerenciamento de anúncios
* Opções de edição e exclusão
* Exibição de status

---

# 📱 Recursos Técnicos

## Design Responsivo

* Comportamento adaptado a múltiplas telas
* Breakpoints para mobile e tablet
* Escalas proporcionais

## Integração com API

* Requisições via Axios
* Endpoints configuráveis
* Tratamento e retorno de erros

## Navegação

* Stack Navigation
* Transições entre telas
* Passagem de parâmetros

---

# 🎯 Principais Fluxos

## Fluxo de Compra

1. Home → Buscar produto
2. Category → Filtrar por categoria
3. ProductDetail → Visualizar informações
4. Favoritar (opcional)
5. Contatar vendedor

## Fluxo de Venda

1. Home → Botão **Publicar**
2. Sell → Preenchimento do formulário
3. Upload de imagens
4. Publicar anúncio
5. My Ads → Gerenciar anúncios

## Fluxo de Perfil

1. Home → Perfil
2. UserProfile → Opções
3. Acesso a favoritos e anúncios