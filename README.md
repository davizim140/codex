# Caderno

Site estático em HTML, CSS e JavaScript. A publicação está preparada pelo workflow [pages.yml](.github/workflows/pages.yml), que envia apenas a pasta `site/` ao GitHub Pages quando há alterações na branch `main`.

Para ativar a publicação, no GitHub abra **Settings → Pages** e escolha **GitHub Actions** como fonte. Depois do workflow concluir, o site deste repositório ficará em `https://davizim140.github.io/codex/`.

O GitHub Pages não executa código de servidor. Portanto, login seguro, chat com histórico compartilhado e envio de arquivos ao Telegram precisam de um backend hospedado à parte. A interface aceita um endpoint HTTPS em `site/site-config.js`; o campo está vazio até definirmos esse backend. Sem ele, o site mostra a interface, mas bloqueia esses envios.

Não há dependência de Supabase neste projeto. O site estático pode ser publicado pelo Pages Actions; para ativar o restante, escolha um backend compatível.
