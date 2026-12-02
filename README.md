# Site da Teacher Yasha

Nova versão do site da Teacher Yasha ([@teacher_yasha](https://www.instagram.com/teacher_yasha/)), aulas de inglês online, 1 a 1.

Usa o mesmo conteúdo do site atual (teacheryasha.github.io), com visual novo, acessibilidade e SEO revisados.

## Arquivos

- `index.html`: a página inteira, com o CSS embutido.
- `assets/img/`: fotos em WebP (480, 720 e 900 px) e JPG, imagem de compartilhamento (`og-image.jpg`) e ícone do iPhone.
- `assets/fonts/`: Schibsted Grotesk e Source Serif 4, hospedadas no próprio site.
- `favicon.svg`, `favicon.ico`, `robots.txt` e `sitemap.xml`.

Não tem build. Para ver, abra o `index.html` no navegador.

## O que mudou

- **Visual:** sai o rosa com gradientes, vidro e itálicos. Fica fundo branco, cinza das fotos e o rosa da marca mais escuro, com contraste AA em todos os textos.
- **Acessibilidade:** link para pular o menu, títulos em ordem, foco visível, menu do celular com teclado (Esc fecha), textos alternativos que descrevem as fotos e aviso de "abre em nova aba".
- **SEO:** canonical, Open Graph com imagem absoluta 1200×630, dados estruturados (Person, Service, WebSite), sitemap, robots e favicon.
- **Velocidade:** página de cerca de 215 KB contra cerca de 790 KB da atual, sem CSS ou fontes de terceiros bloqueando a primeira exibição.

Lighthouse local (celular): desempenho 100, acessibilidade 100, boas práticas 100, SEO 100. O site atual, no mesmo teste, tira 64, 93, 96 e 100.

## Antes de publicar

- O `canonical`, o `og:url`, o `og:image`, os dados estruturados e o `sitemap.xml` apontam para `https://teacheryasha.github.io/`. Se o endereço final for outro, trocar nesses lugares.
