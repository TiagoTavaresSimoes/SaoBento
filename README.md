# São Bento — Simulador de Governo de Portugal

Jogo educativo de gestão do Estado português (OE, IRS, IRC, IVA, função pública, imigração, parlamento, eleições).
É uma web app instalável (PWA): funciona no navegador, instala-se no ecrã principal e joga-se sem internet.

## Publicar no GitHub Pages (grátis)

1. Cria um repositório novo no GitHub (por exemplo `sao-bento`). Pode ser público.
2. Carrega **todos os ficheiros desta pasta** para a raiz do repositório:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`.
3. No repositório: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, escolhe `main` e a pasta `/ (root)`, e guarda.
4. Ao fim de 1–2 minutos o jogo fica em `https://O-TEU-UTILIZADOR.github.io/sao-bento/`.

## Instalar no iPhone / iPad

1. Abre o endereço acima no **Safari**.
2. Toca em **Partilhar** (quadrado com seta) → **Adicionar ao ecrã principal** → **Adicionar**.
3. O jogo abre em ecrã inteiro, com ícone próprio, e funciona offline.

Em Android: abre no Chrome → menu ⋮ → **Instalar app**.

## Atualizar o jogo

Substitui o `index.html` no repositório e muda `CACHE = 'sao-bento-v2'` para `v3` (e assim por diante) no `sw.js`.
O jogo guardado fica no próprio telemóvel (localStorage) e mantém-se entre versões.

## App nativa na App Store (opcional)

Para uma app nativa é preciso um Mac com Xcode e uma conta Apple Developer (99 USD/ano para TestFlight e App Store;
com conta gratuita a app instalada pelo Xcode expira ao fim de 7 dias).

```bash
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/ios
npx cap init "São Bento" pt.saobento.app --web-dir www
mkdir www && cp index.html manifest.webmanifest *.png www/
npx cap add ios
npx cap open ios   # abre no Xcode → escolher equipa → Run
```

Nota: a Apple costuma rejeitar apps que são «só um site embrulhado». Para a App Store convém acrescentar algo nativo
(por exemplo notificações locais, guardar na iCloud, ou partilha nativa).
