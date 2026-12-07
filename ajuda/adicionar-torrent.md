# Adicionar vídeos por torrent

[← Índice](README.md)

Descarrega filmes e séries **diretamente no telemóvel ou tablet**. A app mostra o que vem no torrent, propõe
onde fica cada vídeo e só descarrega depois de confirmares.

> Descarrega apenas conteúdos que tens o direito de descarregar.

## Antes de começar

* A pasta da biblioteca tem de ter sido escolhida com **«Escolher ou criar pasta»** em [Pastas](pastas.md).
* Os downloads **só usam Wi-Fi**. Sem Wi-Fi ficam em pausa e continuam sozinhos quando o Wi-Fi voltar.

## 1. Abrir o torrent

Na área dos pais → **⬇️ Adicionar vídeos → «Descarregar torrent»**. Em **«➕ Novo download»** há três formas:

| Opção | Como |
|---|---|
| **📄 Abrir ficheiro .torrent** | Escolhe um ficheiro `.torrent` que já esteja no telemóvel (por exemplo, em Transferências). Máximo de 20 MB. |
| **🔗 Descarregar ficheiro .torrent** | Cola o link `https://…/ficheiro.torrent` de um ficheiro `.torrent`, ou um link do **MEGA** (`https://mega.nz/file/…#chave`, o link completo com a chave depois do `#`). A app descarrega o `.torrent` e abre-o. |
| **🧲 Abrir link magnet** | Cola o link `magnet:?xt=urn:btih:…`. A app procura a lista de ficheiros na rede; pode demorar **até 2 minutos** («A obter a lista de ficheiros…»). |

## 2. Rever o que vai ser descarregado

A app mostra o nome do torrent e organiza os vídeos em **🎬 Filmes** e **📺 Séries**.

* **Descarregar para**: só aparece se tiveres várias pastas. Toca na pasta de destino.
* **🔒 Para a secção Pais**: liga para mandar **o torrent inteiro** para `Pais/Filmes` e `Pais/Series` (ver
  [Secção Pais](seccao-pais.md)). Ao ligar ou desligar, a proposta é refeita com as séries da secção Pais.
  Se a pasta escolhida for a própria `Pais`, fica ligado e não se pode desligar.
* Cada vídeo mostra o nome, o tamanho e **o caminho onde vai ficar**, por exemplo
  `Series/Bluey/Temporada 1/Bluey S01E01.mkv`.

### O que fica desmarcado à partida

* **«extra (sample/trailer)»**: amostras, trailers, extras e making-of.
* **«já está na biblioteca»**:
  * filmes com o mesmo título (e ano) que um que já tens;
  * episódios da mesma série, temporada e número que um que já tens, **mesmo que o ficheiro tenha outro
    nome**;
  * ou um ficheiro que já existe no destino.

  No topo aparece «ℹ️ N vídeo(s) deste torrent já estão na biblioteca».
* Os ficheiros que não são vídeo (legendas, imagens, `.nfo`, `.txt`) são ignorados.

### Como a app decide filme ou série

* Nomes com `S01E02`, `1x02` ou uma pasta de temporada são **episódios**. O nome da série vem do nome do
  torrent ou da pasta. Se já tiveres uma série com o mesmo nome (ou parecido), usa o nome que já tens, para os
  episódios irem para a mesma pasta.
* Os outros vídeos são **filmes**.

### Corrigir

* **Marcar / desmarcar** cada vídeo, ou usar **«☑ Selecionar tudo»** / **«☐ Desselecionar tudo»** para os
  filmes e para cada série.
* **«Alterar destino»** num vídeo abre uma janela para escolher:
  * **🎬 Filme**, com a pasta do filme dentro de `Filmes` (opcional);
  * **📺 Episódio de série**, com:
    * o **nome da série**, com botões para as séries que já tens;
    * a **temporada** (vazio = sem pasta de temporada);
    * a opção **«Usar este nome nos outros N episódios de …»**, para corrigir a série inteira de uma vez.

### Resumo e avisos

No início e no fim da lista: **«Selecionados: N · tamanho · Livre: espaço»**, e os avisos:

* **«⚠️ Não há espaço livre suficiente…»**: desmarca vídeos até caberem (a app deixa 200 MB de margem);
* **«⚠️ Há vídeos marcados que esta pasta não aceita»**: por exemplo um filme numa pasta `Series` escolhida
  diretamente. Altera-o ou desmarca-o.

## 3. Descarregar

Carrega em **«⬇️ Descarregar (N)»**. No Android 13 ou mais recente, na primeira vez, a app pede autorização para
mostrar notificações. Aceita, para veres o progresso; os downloads funcionam na mesma sem ela.

* O download continua **com a app em segundo plano**, com uma notificação de progresso.
* Se a app for fechada ou o aparelho reiniciar, **retoma sozinho** quando a app voltar a abrir.
* Se um ficheiro com o mesmo nome já existir no destino, o novo fica com um número no fim.

## 4. Acompanhar (⬇️ Downloads)

Cada download mostra:

* o nome e a barra de progresso;
* «2.1 GB de 4.3 GB · estado»;
* a velocidade e o número de **fontes** (peers);
* os estados: «À procura de fontes…», «A verificar…», «Em pausa: à espera de Wi-Fi», «A guardar na
  biblioteca…», **«✅ Concluído: N vídeo(s) na biblioteca»** ou «⚠️ erro».

Botões:

* **«Cancelar download»**: pede confirmação. O que já foi descarregado é apagado.
* **«Remover da lista»**: tira da lista um download já concluído ou com erro.

## No fim

* Os vídeos passam para a biblioteca e a lista é atualizada sozinha.
* **Sem seeding**: o torrent sai da sessão e deixa de ser partilhado.
* Durante o download, os ficheiros têm a terminação `.part` e não aparecem na app.

## Problemas

| Problema | Solução |
|---|---|
| «À procura de fontes…» durante muito tempo | O torrent tem poucas ou nenhumas fontes. Experimenta outro. |
| O magnet não abre ao fim de 2 minutos | Sem fontes para obter a lista de ficheiros. Usa o ficheiro .torrent, se houver. |
| «Este torrent não tem vídeos» | O torrent só tem ficheiros que não são mp4, mkv, avi, webm, mov ou m4v (por exemplo `.iso` ou `.rar`). |
| «Em pausa: à espera de Wi-Fi» | Liga o Wi-Fi. Os dados móveis nunca são usados. |
| O link do MEGA não funciona | Copia o link completo, com a chave depois do `#`. Pastas do MEGA (`/folder/`) não são aceites, só ficheiros. |
