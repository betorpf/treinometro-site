# Site do Treinômetro

Site estático, em HTML e CSS puros e sem etapa de build, para `https://treinometro.betorpf.com.br`.

- `index.html`: página inicial
- `privacidade/index.html`: política de privacidade, termos de uso, licenças e contato
- `assets/`: estilos, logo e fonte Inter, com a licença
- `CNAME`: domínio usado pelo GitHub Pages

## Ver localmente

Na pasta do site, rode `python -m http.server 8000` e abra `http://localhost:8000`.

## Publicar

O GitHub Pages publica a branch `main`, pasta `/ (root)`. Cada push atualiza o site.

Ao mudar o texto da política ou dos termos, atualize também a data no topo da página.
