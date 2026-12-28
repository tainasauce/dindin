# DinDin

App de gastos do casal, publicado só pelo GitHub Pages. Sem Netlify, sem servidor e sem senha.

## Como funciona

- O GitHub Pages entrega só os arquivos do app (`index.html`, `manifest.json` e ícones).
- **Os dados ficam só no aparelho** onde o app é usado, guardados no navegador (`localStorage`, chave `dindin-state`).
- **Não sincroniza entre celulares**: o que é lançado num aparelho não aparece no outro automaticamente.
- Para levar os dados para outro aparelho (ou guardar uma cópia), usa **Perfil → Backup dos dados → Exportar backup** num celular e **Importar backup** no outro. O arquivo é um JSON (`dindin-backup-AAAA-MM-DD.json`); importar substitui os dados do aparelho, com confirmação antes.
- Trocar de endereço (por exemplo, sair do endereço antigo para o do GitHub Pages) começa com os dados vazios naquele endereço, porque o navegador separa os dados por site. Nesse caso, exporta o backup no endereço antigo e importa no novo.

## Arquivos

- `index.html` - o app inteiro
- `manifest.json` - nome e ícones do app na tela inicial
- `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` - ícones

## Publicar e atualizar

1. Repositório `dindin` no GitHub, com os arquivos na raiz da branch `main`.
2. Em **Settings → Pages**, publicar a partir da branch `main`, pasta `/ (root)`.
3. Depois disso, cada alteração enviada para a `main` publica sozinha no GitHub Pages — é só abrir o endereço do Pages no celular e, se quiser, adicionar à tela inicial.

## Segurança

Não há senha nem dados no servidor: os lançamentos existem só no aparelho e nos backups JSON que forem exportados. Guarda o arquivo de backup com cuidado, porque ele contém todos os lançamentos.
