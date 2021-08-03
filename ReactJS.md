## Configuration
- [Options de configuration Babbel](https://babeljs.io/docs/en/babel-preset-react)
```sh
# Installation des paquets de base de React
`yarn add react react-dom prop-types`

# Permet de compiler less éléments JSX de React
`yarn add @babel/preset-react --dev
```

#### webpack.config.js
```js
  Encore
      // ...
+     .enableReactPreset()
```

