# Suelene Amaral · UX Designer

Portfólio pessoal em português e inglês. Site estático: um `index.html`, as imagens em `img/` e o e-book GUTU em PDF. Não precisa instalar nada nem rodar build.

## Publicar no GitHub Pages

1. Crie um repositório público chamado `SEU-USUARIO.github.io` (troque pelo seu usuário do GitHub).
2. Envie todos os arquivos desta pasta para a raiz do repositório, incluindo o arquivo oculto `.nojekyll`.
3. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`.
4. Em alguns minutos o site abre em `https://SEU-USUARIO.github.io`.

## Estrutura

- `index.html`: página inicial e páginas de case (abrem pelo endereço `#nome-do-case`).
- `img/`: imagens do site, em WebP.
- `gutu-guia-de-teste-de-usabilidade.pdf`: e-book gratuito.

## Como editar

- **Textos:** cada texto aparece duas vezes, em `<span lang="pt-BR">` e `<span lang="en">`. Altere os dois.
- **Novo projeto:** copie um bloco `<article class="case">` da seção Projetos e um `<article class="casepg">` com um `id` novo. O link do card deve apontar para `#id-novo`.
- **Nova aula, vídeo ou mentoria:** copie um bloco `<article class="card">` da seção Ensino e mentoria.
- **E-book:** substitua o PDF mantendo o mesmo nome de arquivo.

© 2026 Suelene Amaral
