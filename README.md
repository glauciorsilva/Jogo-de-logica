# Labirinto das Contas

> A tela inicial do site (`index.html`) leva aos três jogos. O Labirinto das Contas fica na pasta [`logica/`](logica/).

Jogo de lógica e matemática para o 3º ano do Ensino Fundamental. A criança anda por um labirinto até a bandeira e, no caminho, precisa resolver uma conta para abrir a porta trancada.

## Como jogar

1. Escreva seu nome (e a turma, se quiser) na tela de entrada.
2. Escolha uma trilha do labirinto ou o Desafio de Matemática.
3. No labirinto, toque no lugar para onde quer ir ou arraste o dedo pelo caminho (no computador, as setas do teclado também funcionam).
4. Na porta, escolha a resposta certa. Errou? Aparece uma dica.

## Conteúdo

| Nível | Trilha do labirinto (60 fases) | Desafio de Matemática (10 perguntas) |
|---|---|---|
| Iniciante | Soma e subtração até 10, sequências | Contas até 10, maior número, sequência |
| Intermediário | Contas até 50, tabuada do 2, 3 e 5, número que falta | Contas até 20, dobro, metade, tabuada do 2 e 3 |
| Avançado | Contas até 100, tabuada até 5, duas operações | Contas até 50, tabuada até 5, dezenas e unidades |
| Hard | Multiplicação com soma, parênteses, problemas | Contas até 100, tabuada até 10, repartir igualmente |

Cada trilha tem duas partes: as fases 1 a 30 e as fases 31 a 60, um pouco mais desafiadoras e com tipos novos de pergunta (número que falta, maior e menor, dobro e metade, dezenas e unidades, repartir igualmente, sequência que dobra). O labirinto também cresce ao longo da trilha.

Cada trilha tem um **Gabarito do professor** com os 60 exercícios e as respostas.

## Pontos e ranking

- Cada estrela do labirinto vale 10 pontos (3 estrelas sem erro, 2 com um erro, 1 com mais).
- No Desafio, cada acerto vale 10, 20, 30 ou 40 pontos, conforme o nível. Conta o melhor resultado de cada nível.
- O ranking é online, no Firebase (Firestore, projeto `jogologico-fc23d`): todos os aparelhos da turma veem o mesmo placar, ao vivo.
- Se o Firebase estiver fora do ar, o jogo continua funcionando e mostra o ranking salvo no próprio aparelho.
- Ao abrir o jogo, todos os jogadores já salvos naquele aparelho são enviados para o ranking online, juntando com o que já estiver lá (vale sempre o melhor resultado de cada fase e de cada Desafio).
- O ranking mostra **todos** os jogadores que já entraram, inclusive quem ainda está com 0 ponto, e aparece no topo da tela inicial com a posição de quem está jogando.

### Recomeçar do zero (nova temporada)

No código, a constante `SEASON` marca a temporada atual (hoje é a **2**). Quando um aparelho abre uma temporada nova, ele zera as fases, estrelas e recordes de todos os jogadores salvos nele, mas mantém os nomes. Para recomeçar de novo no futuro: aumente o número de `SEASON` e apague os documentos da coleção `ranking` no console do Firebase.

## Configurar o Firebase (uma vez só)

1. Abra o [console do Firebase](https://console.firebase.google.com/) → projeto **jogologico-fc23d** → **Firestore Database**.
2. Na aba **Regras**, apague o que estiver lá, cole o conteúdo do arquivo [`firestore.rules`](firestore.rules) e clique em **Publicar**.

O que a regra faz:

- Qualquer pessoa pode **ver** o ranking.
- Cada jogador pode **criar e atualizar** o próprio registro, só com dados válidos: nome de 2 a 24 letras, turma até 10, no máximo 720 estrelas e 1000 pontos de Desafio, e os pontos têm que bater com a conta (estrelas × 10 + Desafio).
- Ninguém **apaga** pelo jogo. Para zerar o ranking, apague os documentos da coleção `ranking` pelo console.
- Qualquer outra coleção fica bloqueada.

## Onde o jogo está publicado

O site está na **Vercel**: [joglog.vercel.app](https://joglog.vercel.app). A tela inicial leva aos três jogos: o Labirinto das Contas em [/logica](https://joglog.vercel.app/logica/), o Xadrez em [/xadrez](https://joglog.vercel.app/xadrez/) e o Impostor em [/impostor](https://joglog.vercel.app/impostor/). O projeto `joglog` está ligado a este repositório, então cada commit na branch `main` é publicado sozinho em cerca de um minuto.

## Xadrez

Na pasta [`xadrez/`](xadrez/) fica um jogo de xadrez completo, em um arquivo HTML só (as imagens das peças estão dentro dele). Publicado em [joglog.vercel.app/xadrez](https://joglog.vercel.app/xadrez).

- Contra o computador (Fácil, Médio, Difícil) ou 2 jogadores no mesmo aparelho.
- Todas as regras oficiais: roque, en passant, promoção, xeque-mate, afogamento e empates (50 lances, repetição tripla, material insuficiente).
- Desfazer, dica, girar tabuleiro, lista de lances em notação algébrica e peças capturadas.
- A partida fica salva no navegador.

### Abas

O site tem duas abas no topo: **Jogo de Lógica** (`/`) e **Xadrez** (`/xadrez/`).

### Xadrez online (cada um no seu aparelho)

1. Cada jogador abre o Xadrez e entra com o nome no quadro **Partidas online** (bolinha verde = online agora).
2. Um deles toca em **Desafiar jogador**, escolhe o adversário e a cor.
3. A partida fica salva no Firebase (coleção `xadrez_partidas`): a jogada espera lá até o outro jogador mexer.
4. Se o adversário estiver offline na hora do lance, a jogada recebe a marca **offline** na lista de lances. Quando ele voltar, a partida aparece com **Nova jogada**, um aviso diz o que foi jogado e as casas do lance ficam piscando no tabuleiro.
5. Dá para desistir pelo botão **Desistir**. Desfazer e Dica ficam desligados no online.

Para funcionar, as regras do arquivo [`firestore.rules`](firestore.rules) (com as partes `xadrez_jogadores` e `xadrez_partidas`) precisam estar publicadas no console do Firebase, como explicado acima.

## Impostor

Na pasta [`impostor/`](impostor/) fica o Impostor, um jogo de palavras em grupo: todos recebem a mesma palavra secreta, menos um jogador, o impostor. Publicado em [joglog.vercel.app/impostor](https://joglog.vercel.app/impostor/).

- **Online:** uma pessoa cria a sala e passa o código de 4 letras; cada um joga no próprio celular, sem conta. Pistas na vez de cada um, votação, palpite do impostor e placar.
- **Num celular só:** o aparelho passa de mão em mão para cada um ver a palavra, e as pistas são faladas.
- As salas ficam no Firestore (coleção `impostor_salas`). Para o modo online funcionar, publique o [`firestore.rules`](firestore.rules) atualizado no console do Firebase, como explicado acima.
- Os 4 personagens são as imagens `p1.webp` a `p4.webp` da pasta (lista `CH` no código).
