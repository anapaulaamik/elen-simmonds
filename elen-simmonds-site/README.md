# Site · Elen Simmonds, Psicóloga (CRP 18/06580-MT)

Site estático (HTML + CSS, sem build). Pronto para GitHub + Vercel.

## Estrutura
- `index.html`: página completa
- `assets/`: fotos (WebP), logo (PNG transparente), favicon e imagem de compartilhamento (`og-image.jpg`)
- `vercel.json`: cache das imagens e URLs limpas
- `robots.txt`

## Publicar
1. No GitHub, crie um repositório (ex.: `elen-simmonds`) e envie todos os arquivos desta pasta (Add file > Upload files, arrastando o conteúdo da pasta, não a pasta em si).
2. Na Vercel: Add New > Project > Import o repositório.
   Framework Preset: **Other**. Build Command e Output Directory: deixe em branco. Clique em Deploy.
3. Confira o endereço gerado (ex.: `elen-simmonds.vercel.app`).
   Se for diferente, troque `https://elen-simmonds.vercel.app` pelo endereço real nas linhas `canonical` e `og:image` do `index.html` (é o que faz a prévia com foto aparecer no WhatsApp).
4. Domínio próprio (opcional): Vercel > Project > Settings > Domains.

## Editar
- WhatsApp: busque por `5566999884355` no `index.html`.
- Textos: direto no `index.html`; cada seção está marcada por `id` (inicio, atendimentos, sobre, como-funciona, contato).
- Toda alteração enviada ao GitHub publica sozinha na Vercel.
