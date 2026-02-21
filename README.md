# Tela Bloqueada - 1 Dinâmico

Interface estática para uso em Shortcuts do iPhone.

## Regras da tela
- Das **07:00 até 19:00**: fundo branco com `1` preto.
- Das **19:01 até 06:59**: fundo preto com `1` branco.

## Tamanho
- Área principal: **2778x1284 px**.

## Publicar no GitHub Pages
1. Crie um repositório no GitHub (por exemplo: `tela-bloqueada`).
2. No terminal, dentro desta pasta, rode:

```bash
git add index.html README.md
git commit -m "feat: cria interface horaria para tela bloqueada"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/tela-bloqueada.git
git push -u origin main
```

3. No GitHub, abra:
- `Settings` -> `Pages`
- Em `Build and deployment`, selecione:
  - `Source`: `Deploy from a branch`
  - `Branch`: `main` e pasta `/ (root)`

4. Salve. A URL ficará assim:
- `https://SEU_USUARIO.github.io/tela-bloqueada/`

Essa é a URL que você pode usar no Shortcuts do iPhone.
