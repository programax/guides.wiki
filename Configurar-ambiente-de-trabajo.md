# Instalar y configurar VS Code

- Instala [VS Code](https://code.visualstudio.com/download) como editor de código.
- Instala la [extensión de ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) en VS Code.
- Instala la [extensión de Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) en VS Code.
- Configura VS Code con estas opciones:

```json
{
  // otras configuracion... (elimina esta linea)
  // ... (elimina esta linea)

  // nuevas configuraciones (elimina esta linea)
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.tabSize": 2,
  "editor.detectIndentation": false,
  "editor.formatOnSave": true,
  "editor.formatOnPaste": false,
  "editor.formatOnType": false,
  "eslint.onIgnoredFiles": "warn",
  "prettier.requireConfig": true
}
```

<img width="1440" alt="1" src="https://user-images.githubusercontent.com/45517455/179418578-084dfde0-17e5-4c96-ab6e-e44d48414b6a.png">
<img width="1552" alt="2" src="https://user-images.githubusercontent.com/45517455/179418579-84cf6389-d72f-4827-8077-881a822d53d9.png">

# Instalar nvm y Node.js

- Instala [nvm](https://github.com/nvm-sh/nvm#installing-and-updating) para administrar versiones de Node.
- [Instala Node v16](https://github.com/nvm-sh/nvm#usage) por medio de _nvm_.

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
nvm install 16
```

### Alternativa
Si por alguna razon no puedes utilizar nvm, puedes instalar la versión de node 16 https://nodejs.org/en/download/.
