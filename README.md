# Pitanga · Landing Page

Página de apresentação do **Pitanga**, um player de música para Windows que junta as músicas do celular e do computador numa biblioteca só.

![Início da página](docs/site-inicio.png)

## Para que serve esta página

O código do Pitanga fica num repositório privado. Esta página é a **porta de entrada pública** do app: é por aqui que as pessoas conhecem o Pitanga e baixam o instalador.

Ela existe para:

- **Apresentar o app** em poucos segundos: o que ele é, para quem serve e por que vale a pena instalar.
- **Mostrar as funções principais**: importar do celular, pastas monitoradas, letra sincronizada, miniplayer, modo karaokê e atalhos de teclado.
- **Mostrar o app de verdade**, com capturas das telas reais em vez de ilustrações.
- **Levar direto ao download**: os botões baixam o instalador mais recente publicado nas [Releases](https://github.com/Luanreli/Pitanga-Landing-Page/releases/latest) deste repositório, sem precisar de conta.
- **Ajudar na instalação**, explicando o aviso do Windows que aparece em apps sem assinatura digital.

## Como a página é organizada

| Seção | O que mostra |
|---|---|
| Destaque | Frase de apresentação, botão **Baixar para Windows** e a biblioteca do app |
| O que o Pitanga faz | Seis cartões com as funções principais |
| Feito para ficar bonito na sua tela | Letra sincronizada, Tocando agora, tema Pitanga e miniplayer |
| Como instalar | Três passos e um segundo botão de download |

![Página completa](docs/site-completo.png)

## No celular

A página se adapta a telas pequenas: as colunas viram uma lista e o menu fica só com o botão **Baixar**.

<p align="center">
  <img src="docs/site-celular.png" width="300" alt="Página no celular" />
</p>

## Arquivos

```
index.html        página
privacidade.html  como o app e o site tratam dados
404.html          página de endereço inexistente (responde 404)
styles.css        estilos (mesmas cores e fontes do app)
img/              logo, ícone, capturas do app (WebP, com versão de 760 px) e imagem de compartilhamento (og-pitanga.png, 1200×630)
robots.txt        regras para buscadores
sitemap.xml       páginas do site
_headers          cabeçalhos de segurança e cache no Cloudflare Pages
docs/             imagens deste README e o guia de indexação (docs/indexacao.md)
```

É uma página estática, sem dependências nem etapa de build: para publicar, basta hospedar os arquivos como estão.

## Nova versão do app

Os botões apontam para `releases/latest/download/Pitanga-Setup.exe`, então não precisam mudar.

1. Crie a Release com dois arquivos iguais: `Pitanga-Setup-X.Y.Z.exe` e uma cópia chamada `Pitanga-Setup.exe`.
2. No `index.html`, atualize o número da versão, o tamanho, o SHA-256 (`Get-FileHash`) e o `softwareVersion` do JSON-LD.
3. Atualize a data em `sitemap.xml` e em `privacidade.html`, se ela mudar.
