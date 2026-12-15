# Landing page — Proposta para a Lamon Celulares

Página em tema claro (fundo branco) com 4 seções roláveis: apresentação, serviços que a loja resolve no celular, como o atendimento funciona e a proposta final com WhatsApp. Feita para apresentar ao dono da Lamon uma proposta de **site profissional + agente de IA no WhatsApp**.

## Como publicar no GitHub Pages

1. Crie um repositório novo no GitHub (pode ser público).
2. Envie todos os arquivos desta pasta para ele (`index.html` e a pasta `assets/`):

   ```bash
   git init
   git add .
   git commit -m "Landing page Lamon Celulares"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/SEU-REPO.git
   git push -u origin main
   ```

3. No repositório, vá em **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha o branch `main` e a pasta `/ (root)`, e clique em **Save**.
6. Em alguns minutos a página estará em `https://SEU-USUARIO.github.io/SEU-REPO/`.

## O que trocar antes de enviar

- **Número do WhatsApp:** hoje está usando `(38) 99970-6712`, o número que aparece no perfil da loja. Se quiser que o contato vá para você, troque o número no link `wa.me/5538999706712` dentro de `index.html` (está no final do arquivo) e também no texto "Ou fale pelo WhatsApp".
- **Fotos:** estão em `assets/`. Substitua pelos arquivos desejados mantendo os mesmos nomes.
- **Textos e cores:** tudo está dentro de `index.html` (CSS no `<style>` e conteúdo no `<body>`). As cores principais são as variáveis `--gold` e `--orange`.
