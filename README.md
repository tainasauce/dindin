# DinDin

App de gastos do casal, publicado pelo GitHub Pages e sincronizado entre os
dois celulares pelo Firebase (projeto separado, só do DinDin).

## Como funciona

- O GitHub Pages entrega os arquivos do app (`index.html`, `manifest.json` e ícones).
- Os dados vivem num documento único do Firestore, `casais/principal`, com o
  mesmo formato de sempre, e numa cópia no aparelho (`localStorage`, chave
  `dindin-state`) para funcionar sem internet.
- Login único do casal (email/senha, Firebase Auth): o mesmo email e a mesma
  senha nos dois celulares. A sessão fica gravada no aparelho; dá para sair em
  **Perfil → Sair da conta**.
- O que um lança ou configura aparece no outro em tempo real. Sem internet,
  continua lançando normalmente e sincroniza quando a conexão voltar.
- Em **Perfil → Backup dos dados** dá para exportar/importar uma cópia JSON.
  Importar substitui os dados e sincroniza a troca para o outro aparelho.

## Ligar a sincronização (uma vez)

1. Criar um projeto Firebase separado para o DinDin.
2. Ativar **Authentication → Email/senha** e criar o **Firestore**.
3. Colar a `firebaseConfig` do app Web no lugar do placeholder
   `FIREBASE_CONFIG` dentro do `index.html` (procurar por `COLE_AQUI`).
   Enquanto estiver com o placeholder, o app funciona só neste celular,
   sem tela de login.
4. Publicar as regras de `REGRAS-FIRESTORE.txt`: primeiro a versão inicial
   temporária, criar a conta do casal pelo app, copiar o UID em
   Authentication → Users e trocar pelas regras finais trancadas nesse UID.

## Arquivos

- `index.html` - o app inteiro (inclui a sincronização Firebase)
- `manifest.json` - nome e ícones do app na tela inicial
- `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` - ícones
- `REGRAS-FIRESTORE.txt` - regras do Firestore (inicial e final)

## Publicar e atualizar

1. Repositório `dindin` no GitHub, com os arquivos na raiz da branch `main`.
2. Em **Settings → Pages**, publicar a partir da branch `main`, pasta `/ (root)`.
3. Depois disso, cada alteração enviada para a `main` publica sozinha no GitHub Pages.

## Segurança

A `firebaseConfig` no código não é segredo: quem protege os dados são as
regras do Firestore, trancadas no UID da conta do casal, e a senha do casal.
Guarda o arquivo de backup com cuidado, porque ele contém todos os lançamentos.
