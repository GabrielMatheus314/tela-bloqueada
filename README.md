# Tela Bloqueada - 1 Dinâmico

Este projeto tem duas formas de uso:

1. `index.html` (página web)
2. `day.svg` e `night.svg` (imagens diretas para Shortcuts)

## Regras visuais
- Das **07:00 até 19:00**: fundo branco com `1` preto.
- Das **19:01 até 06:59**: fundo preto com `1` branco.

## Tamanho
- **2778x1284 px**.

## URLs diretas para Shortcuts (recomendado)
- Dia: `https://gabrielmatheus314.github.io/tela-bloqueada/day.svg`
- Noite: `https://gabrielmatheus314.github.io/tela-bloqueada/night.svg`

## Fluxo no Shortcuts
A ação `Obter conteúdo de URL` precisa receber uma **imagem**, não HTML.
Por isso, use `day.svg` e `night.svg` com um `Se` por horário:

1. `Obter Data Atual`
2. `Formatar Data` como `HHmm` (número)
3. `Se` número estiver entre `0700` e `1900`
4. URL = `.../day.svg`
5. `Senão` URL = `.../night.svg`
6. `Obter conteúdo de URL` (essa URL)
7. `Definir imagem de fundo` com o conteúdo retornado
