# Plano Alimentar 1.400

App pessoal (PWA) com o cardápio de Dia A e Dia B, marmitas, lista de compras, trocas e registro de peso com meta de água.

Endereço: https://gabriellebgr.github.io/plano-alimentar/

Para instalar no iPhone: abra o endereço no Safari, toque em Compartilhar e depois em **Adicionar à Tela de Início**. Depois da primeira abertura, funciona sem internet.

## Lista da casa

Com o Firebase configurado, o app pede login com e-mail e senha uma única vez em cada aparelho. A lista de compras é compartilhada: o que alguém marcar ou incluir aparece para todo mundo. O resto do app (cardápio, Hoje, peso) aparece só para a dona.

- `firebase-config.js`: configuração do app da Web do Firebase (pode ficar pública; quem protege os dados são as regras).
- `firestore.rules.exemplo`: modelo das regras do Firestore, com os e-mails de quem pode usar a lista.

Peso, água e refeições marcadas ficam salvos só no aparelho.

## Meu Paladar

Outro app no mesmo endereço, na pasta `paladar/`: https://gabriellebgr.github.io/plano-alimentar/paladar/

Diário de provas para descobrir do que você gosta. Cada pessoa avalia o prato (notas de 1 a 5, gostos, texturas, o que faltou ou passou do ponto, melhor e pior parte, se pediria de novo), as notas ficam escondidas até a revelação e a aba Paladar mostra os padrões de cada pessoa. Também tem duelos entre duas provas.

- Usa o mesmo Firebase e o mesmo login da lista da casa. Os dados ficam em `lista/paladar/...`, então a regra `match /lista/{doc=**}` já cobre o app: quem pode usar a lista de compras também pode usar o Meu Paladar.
- Para alguém de fora da casa usar no próprio celular, coloque o e-mail dessa pessoa em `daCasa()` nas regras. A pessoa cria a senha pelo "Primeiro acesso" do app, ou você cria o acesso em Authentication → Usuários.
- Tem service worker próprio (`paladar/sw.js`), com caches de prefixo `paladar-`. O `sw.js` do plano ignora a pasta `paladar/` e só apaga caches com o prefixo `plano1400-`.
