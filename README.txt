
CON_News_v4.1_PRO
=================
Arquivos prontos para subir no GitHub Pages.
Login: adm / adm

Como usar:
1) Extraia o conteúdo do ZIP e coloque na raiz do repositório do GitHub Pages (branch main).
2) Abra a URL do GitHub Pages (aguarde ~1-2 minutos para atualização de cache).
3) NOTA: Atualmente as notícias são carregadas do arquivo data/mock_data.json.
   Para usar feeds reais (G1, R7, Google News, PRF, CCR etc.) you will need a proxy
   (Cloudflare Worker, Netlify function or small server) to avoid browser CORS blocks.
   Edit assets/app_v4.1.js -> fetchFeeds() to call your proxy that retrieves RSS/JSON.

Arquivos incluídos:
- index.html
- map.html
- assets/style.css
- assets/app_v4.1.js
- assets/favicon.svg
- data/rodovias.json
- data/concessionarias.json
- data/mock_data.json
