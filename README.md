# Dados ao Mar

RPG solo de piratas no navegador, baseado no livro de regras *Dados ao Mar* de Lucas A. Machado.

Navegue entre ilhas num mapa de hexágonos, enfrente navios e monstros marinhos, explore as ilhas a pé, saqueie dungeons desenhadas sala por sala e negocie nos portos. Objetivo: juntar 5.000 de ouro e se tornar Capitão da Coroa.

## Jogar

Abra o site publicado pelo GitHub Pages ou, localmente, sirva esta pasta por HTTP (por exemplo `npx serve .`) e abra o `index.html`.

Não há build nem dependências: é HTML, CSS e JavaScript puros.

## Saves

- A partida é salva automaticamente no navegador, em três espaços de salvamento.
- **Salvar em arquivo (.lam)** baixa a partida num arquivo compactado e criptografado (AES-GCM), que pode ser carregado em outro aparelho com **Carregar arquivo (.lam)**.

## Arquivos

| arquivo | o que faz |
|---|---|
| `index.html` | página do jogo |
| `game.js` | regras, estado, mapas e interface |
| `data.js` | tabelas do livro (terrenos, eventos, inimigos, navios) |
| `dungeon.js` | geração e desenho das dungeons |
| `duel.js` | card de duelo do combate |
| `fx.js`, `fx.css` | cards animados dos eventos |
| `sons.js` | efeitos sonoros sintetizados |
| `arquivo.js` | formato de save `.lam` |
| `style.css` | visual do jogo |
