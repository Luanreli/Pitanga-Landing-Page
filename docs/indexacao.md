# Indexação no Google e no Bing

Endereço do site: `https://pitanga-musica.pages.dev/`
Sitemap: `https://pitanga-musica.pages.dev/sitemap.xml`

Como o site está num subdomínio do `pages.dev`, use sempre uma propriedade do tipo **prefixo de URL**.
A propriedade do tipo "Domínio" exige um registro DNS, que não dá para criar no `pages.dev`.

## Google Search Console

1. Abra https://search.google.com/search-console e clique em **Adicionar propriedade**.
2. Escolha **Prefixo do URL** e digite `https://pitanga-musica.pages.dev/`.
3. Em **Outros métodos de verificação**, escolha **Tag HTML** e copie só o valor de `content` (algo como `AbC123...`).
4. No `index.html`, logo abaixo de `<meta name="theme-color" ...>`, cole:

   ```html
   <meta name="google-site-verification" content="VALOR_COPIADO" />
   ```

5. Faça o commit e o push, espere o deploy (cerca de 30 s) e clique em **Verificar**. Não apague a tag depois.
6. No menu **Sitemaps**, envie `sitemap.xml`.
7. Em **Inspeção de URL**, cole o endereço da página inicial e clique em **Solicitar indexação**.

Use a tag HTML em vez do arquivo `googleXXXX.html`. O Cloudflare Pages redireciona endereços terminados em `.html`
para a versão sem a extensão (código 308), e esse redirecionamento pode atrapalhar a verificação por arquivo.

## Bing Webmaster Tools

O jeito mais rápido é importar do Google depois que ele estiver verificado:

1. Abra https://www.bing.com/webmasters e entre com uma conta Microsoft, Google ou Facebook.
2. Escolha **Importar do Google Search Console** e autorize. O site e o sitemap vêm juntos.

Se preferir verificar direto no Bing:

1. Adicione o site `https://pitanga-musica.pages.dev/`.
2. Escolha **Arquivo XML**, baixe o `BingSiteAuth.xml` e coloque-o na raiz do repositório, ao lado do `index.html`.
3. Faça o commit e o push, confirme que `https://pitanga-musica.pages.dev/BingSiteAuth.xml` abre e clique em **Verificar**.
4. Em **Sitemaps**, envie `https://pitanga-musica.pages.dev/sitemap.xml`.

## Ao mudar o site

- Página nova e pública: adicione no `sitemap.xml`.
- Mudou o endereço do site: troque `pitanga-musica.pages.dev` em `index.html`, `privacidade.html`, `robots.txt` e `sitemap.xml`.
- Nova versão do app: siga a seção "Nova versão do app" do README.
