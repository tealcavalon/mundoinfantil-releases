# Leitor de filmes e séries

[← Índice](README.md)

O leitor usa o **VLC** (libVLC), por isso lê praticamente todos os formatos, mesmo os que o Android sozinho não
consegue: AVI com XviD/DivX, mkv com várias faixas, áudio AC3/DTS… Usa a aceleração por hardware quando o
aparelho a tem.

* Funciona sempre em **horizontal** e em ecrã inteiro.
* **Retoma onde ficou**: cada perfil guarda o ponto de cada vídeo.
* Um vídeo visto até 95% (ou até faltarem menos de 20 segundos) conta como visto e sai do «Continuar a ver».
  Se voltares a abri-lo, começa do início. Um vídeo parado nos primeiros 5 segundos também começa do início.

## Gestos

| Gesto | O que faz |
|---|---|
| **Um toque** | Mostra ou esconde os botões. |
| **Dois toques** à esquerda / à direita | Recua / avança **10 segundos**. |
| **Deslizar de baixo para cima** | Abre o painel de baixo, sem parar o vídeo: num filme, **mais filmes**; num episódio, **os episódios da mesma série**, com o atual destacado. |
| **Tocar na zona de baixo do ecrã** | O mesmo que deslizar para cima. Útil porque em muitos telemóveis o gesto a partir do fundo do ecrã é apanhado pelo Android («voltar» ou «início»). |
| **Deslizar da esquerda para a direita** | Mostra a **sinopse** num painel à esquerda, sem parar o vídeo. Num episódio, a do episódio; se não houver, a da série. Só aparece se houver sinopse. |
| **Deslizar da direita para a esquerda** | Fecha a sinopse ou, se ela não estiver aberta, **volta ao menu**. |
| **Botão Voltar do Android** | Fecha o que estiver aberto (painel, sinopse, diálogo) ou volta ao menu. |

> **Dica:** o gesto para cima deve começar um pouco acima do fundo do ecrã. Se começar mesmo na borda, o
> Android pode interpretá-lo como o gesto de sistema. Tocar na zona de baixo faz o mesmo.

### Tutorial

Na **primeira vez que cada perfil vê um vídeo** aparece «Como usar o leitor», com os gestos. Carrega em
«Percebi, ver o vídeo» e o vídeo começa. Não volta a aparecer nesse perfil.

## Botões (aparecem com um toque)

**Em cima:**

* **← Voltar**: volta ao menu;
* o **título** (num episódio, o nome da série seguido do episódio);
* **☀️ Luminosidade**;
* **Áudio e legendas** (ícone de legendas).

Por baixo do título fica a **barra de progresso**, com o tempo atual e a duração. Arrasta-se para saltar para
outro ponto.

**Ao centro:**

* **⏪ Recuar 10 s**;
* **▶/⏸ Reproduzir/Pausa**;
* **⏩ Avançar 10 s**.

Os botões escondem-se sozinhos 4 segundos depois do último toque (6 com a barra da luminosidade aberta),
enquanto o vídeo está a dar.

## Painel de baixo (mais filmes / mais episódios)

* Mostra cartões com a capa ou o fotograma. Toca num para mudar logo de vídeo.
* **Fecha-se sozinho ao fim de 3 segundos sem toques** enquanto o vídeo está a dar. Mexer no painel (deslizar
  a lista) conta como toque.
* No fim de um filme fica aberto, com as sugestões.

## Áudio e legendas

O botão **Áudio e legendas** abre uma janela com duas colunas:

* **🔊 Áudio**: todas as faixas de áudio do ficheiro, por exemplo «Português», «Inglês», «Português (Brasil)
  · 5.1». Toca numa para mudar logo. Usa-a quando o filme tem mais de um áudio.
* **💬 Legendas**: «Desligadas» ou uma das legendas do ficheiro.

**O áudio em português é escolhido por defeito.** Quando um ficheiro tem várias faixas, a app escolhe:

1. a faixa em **português** (de Portugal), pela língua marcada no ficheiro (`pt`/`por`) ou pelo nome da faixa
   («Português», «Portuguese»);
2. senão, a de **português do Brasil** (`PT-BR`, «Brazilian», «Brasil»);
3. senão, a faixa principal do ficheiro.

Se mudares a faixa à mão, a app respeita essa escolha até ao fim desse vídeo.

> As legendas têm de estar **dentro** do ficheiro (por exemplo num mkv). Ficheiros `.srt` à parte não são
> carregados.

## ☀️ Luminosidade

* O botão ☀️ abre uma **barra vertical** para escolher a luminosidade e o botão **«Automático»**, que usa a
  luminosidade do sistema (é o que vem por defeito).
* **Cada perfil guarda a sua.** Fora do leitor, a app usa sempre a luminosidade do sistema.

## Fim do vídeo

* **Episódio**: passa sozinho ao episódio seguinte (da mesma temporada e depois da seguinte).
* **Filme**: para e abre o painel com outros filmes.

## Mensagens

| Mensagem | Significado |
|---|---|
| «Não foi possível reproduzir este vídeo.» | O ficheiro está estragado, incompleto ou foi apagado. Tenta outra vez, ou substitui o ficheiro. |
| «🔌 Este vídeo está num disco externo que não está ligado.» | Liga o cartão SD ou a pen USB onde está o vídeo. |
| Ecrã «Acabou o tempo por hoje!» | O limite diário do perfil acabou. Ver [Tempo diário](tempo-diario.md). |

## Leitor dos canais ao vivo

É parecido, mas com o guia de programação. Ver [Ao Vivo → Leitor de canais](ao-vivo.md#leitor-de-canais).
