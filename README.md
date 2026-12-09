# diretorio-oracoes

Página de atalhos para os lugares de oração: Leitor Multilíngue, Google Drive e Notion.

- `public/index.html`: a página.
- `src/index.js`: protege o site com senha. A senha fica no Cloudflare como segredo `SENHA`; sem ele, o site abre sem senha.
- Para acrescentar um atalho, copie um bloco `<a class="card">` em `public/index.html` e troque o link, o ícone e os textos.
- Publicado no Cloudflare: https://diretorio-oracoes.oracaobomdiajesus.workers.dev/
