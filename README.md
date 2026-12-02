# Site da Teacher Yasha

Site da Teacher Yasha ([@teacher_yasha](https://www.instagram.com/teacher_yasha/)), aulas de inglês online, 1 a 1.

No ar em https://teacheryasha.agenciaalpi.com.br (GitHub Pages, arquivo `CNAME`).

Layout: opção 10, "Retrato central" (Lexend, azul e vermelho, foto redonda com anel de listras e arco de estrelas da bandeira dos EUA). Mesmo conteúdo do site anterior (teacheryasha.github.io), com visual novo, acessibilidade e SEO revisados.

## Arquivos

- `index.html`: a página inteira, com o CSS embutido.
- `assets/img/`: fotos em WebP (480, 720 e 900 px) e JPG, imagem de compartilhamento (`og-image.jpg`) e ícone do iPhone.
- `assets/fonts/lexend-latin.woff2`: fonte hospedada no próprio site.
- `favicon.svg`, `favicon.ico`, `robots.txt`, `sitemap.xml` e `CNAME`.

Não tem build. Para ver localmente, abra o `index.html` no navegador.

## O que tem

- **Acessibilidade:** link para pular o menu, títulos em ordem, contraste AA, foco visível, menu do celular com teclado (Esc fecha), textos alternativos que descrevem as fotos e aviso de "abre em nova aba".
- **SEO:** canonical, Open Graph com imagem 1200×630, dados estruturados (Person, Service, WebSite), sitemap e robots.
- **Velocidade:** fonte e CSS sem depender de terceiros e fotos no tamanho certo para cada tela.

Se o domínio mudar, trocar o endereço no `CNAME`, no `index.html` (canonical, og:url, og:image e dados estruturados), no `robots.txt` e no `sitemap.xml`.
