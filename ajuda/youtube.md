# YouTube: vídeos em português de Portugal

[← Índice](README.md)

O separador **▶️ YouTube** mostra vídeos do YouTube **só em português de Portugal**, escolhidos por adultos.
Vem **ligado por defeito** (com a Lista TealcAvalon); some do ecrã inicial se desligares a lista e não houver canais acrescentados por ti.

Os vídeos **não são descarregados**: veem-se no **leitor oficial do YouTube**, dentro da app. Por isso:

* precisam de **internet**;
* podem ter os **anúncios** que o YouTube mostra nos vídeos para crianças (a app não os consegue tirar);
* os toques no leitor (logótipo do YouTube, «Ver no YouTube», título) **não saem da app** e nunca abrem as sugestões do YouTube.

## De onde vêm os vídeos

Há duas fontes, e podem usar-se as duas ao mesmo tempo:

| Fonte | O que é | Precisa de chave? |
|---|---|---|
| **Lista TealcAvalon** (ligada por defeito) | Milhares de desenhos animados e canções em português de Portugal, de centenas de canais, escolhidos à mão. Não entram dobragens do Brasil, Shorts nem diretos. | Não |
| **Canais e playlists acrescentados por ti** | Os canais ou playlists do YouTube que tu escolheres. Entram os **200 vídeos mais recentes** de cada um, sem Shorts (vídeos com 1 minuto ou menos), sem diretos e sem os vídeos que o autor não deixa ver fora do YouTube. | Sim, a [chave da API do YouTube](#chave-da-api-do-youtube) |

Da Lista TealcAvalon entram só os vídeos **já verificados por uma pessoa**; os que ainda estão em avaliação ou que
foram retirados ficam de fora. A lista é atualizada regularmente: os vídeos novos entram e os
retirados saem na atualização seguinte (ver [Atualizar](#atualizar)).

> ⚠️ Nos canais que acrescentas, a app **não consegue confirmar a língua**. Antes de acrescentar um canal, vê se
> é mesmo em português de Portugal.

## Configurar na área dos pais

Tudo se configura na área dos pais → menu **▶️ YouTube**.

### Lista TealcAvalon

O interruptor **«Lista TealcAvalon»** vem **ligado**. Na primeira abertura a app descarrega a lista (são alguns MB).
Se o desligares (e não houver canais acrescentados por ti), o separador **▶️ YouTube** deixa de aparecer.

### Acrescentar canais e playlists

1. No YouTube (no browser ou na app), abre a página do canal ou da playlist e copia o endereço.
2. Na área dos pais → ▶️ YouTube, cola-o em **«Link do canal ou da playlist»** e carrega em **«Adicionar»**.
3. Formatos aceites:
   * canal pelo nome: `https://www.youtube.com/@NomeDoCanal` (ou só `@NomeDoCanal`);
   * canal pelo identificador: `https://www.youtube.com/channel/UC…` (ou só `UC…`);
   * playlist: `https://www.youtube.com/playlist?list=PL…` (ou um link de um vídeo com `&list=…`).
4. Para tirar um canal ou playlist, carrega no 🗑️ ao lado dele.

Sem a chave da API, os canais acrescentados não carregam (a mensagem de estado diz «falta a chave da API do YouTube»).

### Chave da API do YouTube

É gratuita e só é precisa para os canais e playlists acrescentados por ti.

1. Abre [console.cloud.google.com](https://console.cloud.google.com/) com uma conta Google.
2. Cria um projeto (por exemplo «MundoInfantil»).
3. Em **«APIs e serviços» → «Biblioteca»**, procura **«YouTube Data API v3»** e carrega em **«Ativar»**.
4. Em **«APIs e serviços» → «Credenciais»**, carrega em **«Criar credenciais» → «Chave de API»** e copia a chave.
5. (Recomendado) Em «Restringir chave», limita-a à «YouTube Data API v3».
6. Na área dos pais → ▶️ YouTube, cola a chave em **«Chave da API do YouTube»** e carrega em **«Guardar chave»**.

O limite gratuito da Google (10 000 unidades por dia) chega bem: atualizar um canal gasta cerca de 10.

### Atualizar

* A lista é atualizada **ao abrir a app**, no máximo **de 6 em 6 horas**.
* **«Atualizar vídeos agora»** atualiza logo.
* Por baixo aparece o estado: quantos vídeos e canais há, ou o erro (sem internet, chave recusada, link não
  encontrado). Sem internet, fica a **última lista guardada**.

## O que as crianças veem

### Separador ▶️ YouTube

* Primeiro aparecem os **canais**: cada cartão tem a imagem de um vídeo do canal, o nome e quantos vídeos tem.
* Ao tocar num canal, aparecem **os vídeos desse canal**, com a duração. **«← Canais»** (ou o botão Voltar do
  aparelho) volta à lista de canais. Tocar outra vez no separador ▶️ YouTube também volta aos canais.
* A **🔍 pesquisa** procura pelo título do vídeo e pelo nome do canal (dentro do canal aberto, se houver um).

### Leitor

* Abre em ecrã inteiro e o vídeo começa logo. Os botões do leitor (pausa, avançar, legendas) são os do YouTube.
* **←** (canto de cima, à esquerda) ou o botão Voltar do aparelho: volta à lista.
* **Gestos**, como nos filmes e séries:

  | Gesto | O que faz |
  |---|---|
  | **Deslizar de baixo para cima** | Abre o painel «Mais vídeos» (ver abaixo). |
  | **Deslizar de cima para baixo** (com o painel aberto) | Fecha o painel. |
  | **Deslizar da esquerda para a direita** | Mostra, à esquerda, o **título, o canal e a duração** do vídeo, sem o parar. |
  | **Deslizar da direita para a esquerda** | Fecha essa informação ou, se ela não estiver aberta, **volta à lista**. |

  Os deslizes para os lados não contam na faixa de baixo do vídeo, onde fica a barra de tempo do YouTube (para se
  poder arrastá-la). Os toques simples e duplos são os do próprio leitor do YouTube.
* **Deslizar o dedo para cima** sobre o vídeo, ou o botão **︿ Mais vídeos** (canto de cima, à direita): abre em baixo o painel com **os vídeos do mesmo canal**, numa fila
  que desliza para o lado, com o vídeo atual destacado («▶ A ver agora»), como nos filmes e séries. Toca num vídeo para
  o ver. O painel fecha a deslizar para baixo, com um toque fora dele, com o botão Voltar ou sozinho ao fim de 3 segundos sem toques.
* **🔍 Procurar** (canto de cima, à direita, ao lado de «Mais vídeos»): abre o painel de baixo com a caixa de pesquisa
  pronta a escrever. A pesquisa procura **em todos os vídeos da lista** (pelo título e pelo nome do canal) e os
  resultados aparecem na fila, com o nome do canal por baixo. Toca num para o ver. A caixa de pesquisa também está no
  painel «Mais vídeos». Enquanto se escreve ou há texto na pesquisa, o painel não fecha sozinho; ao fechá-lo, a
  pesquisa é limpa.
* Se a criança tocar numa sugestão do próprio YouTube que **não está na lista**, a app volta ao vídeo que estava a dar.
* **Quando um vídeo acaba**, passa ao **vídeo seguinte do mesmo canal**, com **5 segundos** para cancelar
  («Cancelar»; «▶ Ver já» passa logo). No último vídeo do canal aparece «Acabaram os vídeos deste canal».
* Se a app for para segundo plano, o vídeo pausa.

### Vídeos que não abrem

* Se um vídeo foi **apagado, ficou privado**, **não está disponível no país** ou o autor **não deixa vê-lo fora do YouTube**, aparece «Este vídeo não
  está disponível» e a app passa ao seguinte ao fim de 3 segundos. Esse vídeo **deixa de aparecer** neste aparelho.
* Sem internet aparece «Não foi possível abrir este vídeo. Verifica a ligação à internet.» com o botão
  **«Tentar outra vez»**.

## Tempo diário

O tempo a ver vídeos do YouTube **conta para o temporizador diário** do perfil, como os filmes e as séries. Quando
acaba, o vídeo pausa e aparece o ecrã de tempo esgotado ([Tempo diário](tempo-diario.md)).

## Mensagens no separador

| Mensagem | Porquê |
|---|---|
| «A carregar os vídeos…» | Primeira descarga da lista |
| «Não foi possível carregar os vídeos. Verifica a ligação à internet.» | Sem internet e sem lista guardada |
| «Ainda não há vídeos do YouTube. Pede a um adulto para os escolher 🔒» | Fonte ligada, mas sem vídeos (por exemplo, só canais acrescentados e sem chave) |
