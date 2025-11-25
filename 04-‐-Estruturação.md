# 📁 Estruturação do Projeto — SwapClass

## 📂 Estrutura de Diretórios

```
SwapClass-ReactNative/
├── App.js                    # Ponto de entrada
├── index.js                  # Registro Expo
├── package.json              # Dependências
│
├── assets/                   # Recursos estáticos (ícones e imagens)
│   ├── *.png                
│
└── src/
    ├── components/           # Componentes reutilizáveis
    ├── pages/                # Telas da aplicação
    ├── routes/               # Navegação
    └── utils/                # Utilitários
```

---

## 📝 Convenções de Nomenclatura

### Arquivos

* **Componentes e Páginas:** `PascalCase.js`

  * ✅ `AppHeader.js`, `HomeScreen.js`
  * ❌ `appHeader.js`, `home-screen.js`

* **Utilitários:** `camelCase.js`

  * ✅ `navigationHelpers.js`, `responsive.js`
  * ❌ `NavigationHelpers.js`

* **Assets:** `kebab-case.png`

  * ✅ `icon-senha.png`, `imagem-capa.png`
  * ❌ `iconSenha.png`, `icon_senha.png`

### Código

* **Variáveis e funções:** `camelCase`

  ```javascript
  const productList = [];
  const fetchProducts = () => {};
  ```

* **Constantes:** `UPPER_SNAKE_CASE`

  ```javascript
  const API_BASE_URL = 'https://api.example.com';
  ```

* **Componentes:** `PascalCase`

  ```javascript
  const ProductCard = ({ product, onPress }) => {};
  ```

---

## 🧩 Organização de Componentes

### Estrutura Padrão

```javascript
// 1. Imports
import React from "react";
import { View, Text, StyleSheet } from "react-native";

// 2. Componente
const ComponentName = ({ prop1, onPress }) => {
  return <View style={styles.container}>...</View>;
};

// 3. Estilos
const styles = StyleSheet.create({
  container: { flex: 1 }
});

// 4. Export
export default ComponentName;
```

### Ordem de Imports

1. React / React Native
2. Bibliotecas de terceiros
3. Componentes locais
4. Utilitários
5. Assets

```javascript
import React from "react";
import { View } from "react-native";
import axios from "axios";
import AppHeader from "../components/AppHeader";
import { RESPONSIVE } from "../utils/responsive";
```

---

## 📄 Estrutura de Páginas

### Template Padrão

```javascript
import React, { useState, useEffect } from "react";
import { View, ScrollView, StyleSheet } from "react-native";
import AppHeader from "../components/AppHeader";

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: "#FFFFFF" }
});

export default function ScreenName({ navigation }) {
  const [data, setData] = useState([]);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    fetchData();
  }, []);

  return (
    <View style={styles.container}>
      <AppHeader title="Título" />
      <ScrollView>
        {/* Conteúdo */}
      </ScrollView>
    </View>
  );
}
```

### Ordem Recomendada

1. Imports
2. Estilos
3. Componente principal

   * Estados
   * Efeitos
   * Funções internas
   * Renderização

---

## 🎨 Estrutura de Estilos

### StyleSheet

```javascript
const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: "#FFFFFF",
  },
  title: {
    fontSize: 24,
    fontWeight: "bold",
  },
});
```

### Responsividade

```javascript
import { RESPONSIVE } from "../utils/responsive";

const styles = StyleSheet.create({
  container: {
    padding: RESPONSIVE.PADDING_MEDIUM,
    borderRadius: RESPONSIVE.BORDER_RADIUS_LARGE,
  },
  title: {
    fontSize: RESPONSIVE.TITLE_MEDIUM,
  },
});
```

---

## 🧭 Organização de Rotas

### Exemplo de um Navigator

```javascript
// src/routes/index.js
import { createNativeStackNavigator } from "@react-navigation/native-stack";

const Stack = createNativeStackNavigator();

export default function MainNavigator() {
  return (
    <NavigationContainer>
      <Stack.Navigator initialRouteName="Welcome">
        <Stack.Screen name="Home" component={HomeScreen} />
        <Stack.Screen name="Favorites" component={FavoritesScreen} />
        {/* outras rotas */}
      </Stack.Navigator>
    </NavigationContainer>
  );
}
```

---

## 📦 Organização de Assets

### Estrutura

```
assets/
├── icon.png                  # Ícone principal
├── icon-*.png                # Ícones funcionais
├── *-icon.png                # Ícones de UI
└── imagem-*.png              # Imagens gerais
```

### Uso

```javascript
// Import direto
import logo from "../../assets/icon.png";

// Require inline
<Image source={require("../../assets/icon-senha.png")} />
```

---

## 🔧 Utilitários

### Estrutura

```
src/utils/
├── navigationHelpers.js
└── responsive.js
```

### Exemplo

```javascript
export const navigateToFavorites = (navigation) => {
  const currentRoute = navigation.getState()?.routes[navigation.getState()?.index]?.name;
  if (currentRoute !== "Favorites") {
    navigation.navigate("Favorites");
  }
};
```