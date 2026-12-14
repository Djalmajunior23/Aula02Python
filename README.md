# Python para Cibersegurança

Apresentação de 20 slides e laboratório interativo (exemplos simulados + quiz) para alunos de formação profissional em cibersegurança.

Site estático: não precisa de build nem de dependências.

## Publicar no GitHub Pages

### Opção A: pelo branch (mais simples)
1. Crie um repositório no GitHub e envie estes arquivos:
   ```bash
   git init
   git add .
   git commit -m "Primeira versão"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
   git push -u origin main
   ```
2. No repositório, vá em **Settings → Pages**.
3. Em **Build and deployment → Source**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Em 1 a 2 minutos o site estará em `https://SEU-USUARIO.github.io/SEU-REPOSITORIO/`.

### Opção B: GitHub Actions
O arquivo `.github/workflows/pages.yml` já está pronto. Em **Settings → Pages → Source**, escolha **GitHub Actions**. A cada push na `main` o site é publicado.

## Uso
- Setas do teclado ← → navegam pelos slides.
- O endereço termina em `#s5`, `#s12` etc. para abrir direto em um slide.
- Para editar o conteúdo, altere os vetores `S` (slides), `X` (exemplos) e `Q` (quiz) no `index.html`.
