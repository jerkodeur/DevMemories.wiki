## Configuration
- [Options de configuration Babbel](https://babeljs.io/docs/en/babel-preset-react)
```sh
# Installation des paquets de base de React
`yarn add react react-dom prop-types`

# Permet de transpiler JSX de React
`yarn add @babel/preset-react --dev
```

#### webpack.config.js
```js
  Encore
      // ...
+     .enableReactPreset()
```

## Installation de eslint
ESLint est une bibliothèque qui peut détecter les violations de normes de codage dans votre JavaScript

```sh
yarn add eslint --dev

# Permet d'activer de nouvelles règles ESLint qui donneront toutes sortes d'avis et d'avertissements spécifiques au développement dans React.
yarn add eslint-plugin-react --dev
```
`eslintrc.js` Fichier de configuration de esLint
```js
module.exports = {
    extends: ['eslint:recommended', 'plugin: react/recommended'],
    parserOptions: {
        ecmaVersion: 6,
        sourceType: 'module',
        ecmaFeatures: {
            jsx: true
        }
    },
    env: {
        browser: true,
        es6: true,
        node: true
    },
    rules: {
        "no-console": 0,
        "no-unused-vars": 0
    }
};
```

