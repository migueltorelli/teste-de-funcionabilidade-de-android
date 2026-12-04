# CNX Emoji Encoder — Projeto Pronto para VS Code e Android

Este pacote contém o seu código já adaptado para telas móveis (com áreas seguras, bloqueio de zoom acidental, validação amigável de erros e botão de limpar campos) e configurado com o **Capacitor** para gerar um aplicativo Android (`.apk`).

## Estrutura de Pastas
- `www/index.html` — Código principal do aplicativo.
- `www/manifest.json` e `www/sw.js` — Suporte para rodar offline e como PWA.
- `package.json` — Dependências do Capacitor para Android.
- `capacitor.config.json` — Configurações do pacote Android (`com.cnx.emojiencoder`).

## Como rodar no VS Code (Passo a Passo)

1. **Abra a pasta no VS Code:**
   - Extraia este arquivo `.zip`.
   - No VS Code, vá em **Arquivo > Abrir Pasta...** (`File > Open Folder...`) e selecione a pasta `cnx-emoji-encoder`.

2. **Testar no navegador (Live Server):**
   - Instale a extensão **Live Server** no VS Code (se ainda não tiver).
   - Clique com o botão direito em `www/index.html` e selecione **Open with Live Server**.

3. **Gerar o projeto Android (.apk):**
   - Certifique-se de ter o **Node.js** e o **Android Studio** instalados no computador.
   - Abra o terminal integrado do VS Code (`Ctrl + '` ou `Terminal > Novo Terminal`) e execute:
   ```bash
   npm install
   npx cap add android
   npx cap open android
   ```
   - Sempre que você editar o arquivo `www/index.html`, rode `npx cap sync` no terminal antes de gerar o APK novamente no Android Studio (**Build > Build Bundle(s) / APK(s) > Build APK(s)**).
