# Ao Vivo: canais de TV

[← Índice](README.md)

O separador **📡 Ao Vivo** mostra canais de TV a partir de uma **lista M3U**, por exemplo de um servidor IPTV
(Xtream Codes, XUI.one…). Só aparece no ecrã inicial **depois de entrares com o login do servidor ou pores o link** da lista na área dos pais.

## Definições (área dos pais → 📡 Ao Vivo)

### 1. Login ou link da lista

Há duas formas de ligar a app ao serviço IPTV. Escolhe uma nos botões do topo.

#### 🔑 Login Xtream / XUI (recomendado para servidores Xtream Codes, XUI.ONE…)

1. Preenche **Servidor** (por exemplo `http://dominio.pt:8080`; se não escreveres `http://`, a app junta-o),
   **Utilizador** e **Palavra-passe**. «Mostrar» deixa ver a palavra-passe.
2. Carrega em **«Entrar e guardar»**. A app testa o login no servidor e só guarda se o servidor o aceitar.
   Se não aceitar, aparece «Utilizador ou palavra-passe errados» ou o erro de ligação.
3. Com o login guardado, a app mostra o **estado da conta**, sempre que abres esta página:
   * ✅ ativa, ou ⚠️ expirada, bloqueada ou desativada (e «teste», se for uma conta de teste);
   * a **data de expiração** («nunca», se não expirar);
   * as **ligações** em uso e as permitidas. Com só 1 ligação, ver um canal e descarregar
     [filmes e séries da lista IPTV](adicionar-iptv.md) ao mesmo tempo pode falhar.
4. **«Testar ligação»** volta a pedir o estado da conta.

Com o login, a app pede a lista de canais ao servidor (`get.php`); se o servidor não deixar descarregar a lista,
vai buscar os canais pela API (`player_api.php`). O guia vem de `xmltv.php` e os filmes e séries também usam a API.

#### 🔗 Link M3U

1. Cola o link no campo **«Link da lista M3U»** e carrega em **«Guardar»**. A app descarrega logo a lista.
2. Formatos aceites:
   * M3U / M3U8 (incluindo `m3u_plus`), por exemplo
     `http://servidor:porta/get.php?username=UTILIZADOR&password=PALAVRA-PASSE&type=m3u_plus&output=ts`;
   * `http://servidor:porta/playlist/UTILIZADOR/PALAVRA-PASSE/m3u_plus?output=hls`;
   * qualquer outro link que devolva uma lista `#EXTM3U`.
3. Num servidor **Xtream / XUI**, se o link não devolver uma lista M3U (por exemplo, se colares só o link do
   painel com o utilizador e a palavra-passe), a app reconhece o utilizador e a palavra-passe e pede ela a
   lista com `get.php?…&type=m3u_plus&output=hls`, ou os canais pela API.
4. Os links `http://` (sem «s») são aceites, o que é comum nos servidores IPTV.

Outros botões:

* **«Atualizar canais»**: descarrega outra vez a lista e o guia.
* **«Remover link»** (ou **«Terminar sessão»**, com login): apaga o link ou o login, a lista e o guia. O
  separador Ao Vivo desaparece.

Por baixo aparece o resultado, por exemplo «1234 canais · guia de programação de 210 canais», ou o erro.
Sem internet, aparece «Sem ligação; a usar a última lista guardada».

> **Só entram os canais ao vivo.** Os filmes e as séries que vêm na mesma lista (links `/movie/` e
> `/series/`, ou ficheiros `.mp4`/`.mkv`) não aparecem aqui: descarregam-se em
> [Filmes e séries da lista IPTV](adicionar-iptv.md).

### 2. Pré-buffer dos canais

Quanto vídeo o leitor junta antes de começar a mostrar: **3 s** (por defeito), **5 s**, **10 s**, **20 s** ou
**30 s**.

* **Mais buffer** dá menos cortes quando a internet ou o servidor falham, mas o canal demora mais a começar e
  fica mais atrasado em relação ao direto.
* Se os canais **param ou cortam muito**, experimenta 10 s ou 20 s.
* Aplica-se ao canal seguinte que se abrir.

### 3. Categorias que as crianças podem ver

Por baixo aparecem todas as **categorias** da lista (o `group-title` de cada canal), com o número de canais.

* **Por defeito nenhuma está escolhida.** Toca nas que queres permitir, por exemplo «Infantil», «Kids»,
  «Desenhos animados». Toca outra vez para tirar.
* Usa **«Procurar categoria»** para encontrar uma categoria numa lista grande (procura sem acentos e sem
  diferença de maiúsculas).
* As escolhidas aparecem primeiro. Mostram-se no máximo 300 de cada vez; usa a pesquisa para as outras.
* O título diz quantas estão escolhidas.
* As escolhas guardam-se logo. O guia de programação das novas categorias é descarregado sozinho segundos
  depois.

## Guia de programação (EPG)

* Vem do endereço `url-tvg` (ou `x-tvg-url`) que está no início da lista ou, num servidor Xtream/XUI, do
  `xmltv.php` do mesmo servidor.
* Liga-se aos canais pelo `tvg-id` de cada canal.
* Para poupar memória, só se guardam os programas **dos canais das categorias escolhidas**, de **há 2 horas
  até daqui a 36 horas**.
* Aceita guias comprimidos (`.gz`).

## Quando é atualizado

* **Sempre que a app abre**, com internet: a lista e o guia.
* No botão «Atualizar canais».
* Sem internet fica a **última lista e o último guia guardados**.

## O separador 📡 Ao Vivo (crianças)

* Os canais das categorias escolhidas aparecem em **grelha, por categoria**, com o **logótipo** e o **programa
  que está a dar agora**.
* A pesquisa 🔍 procura pelo nome do canal.
* Tocar num canal abre o leitor de canais.

## Leitor de canais

| Gesto / botão | O que faz |
|---|---|
| **Um toque** | Mostra ou esconde os botões e a barra do programa. |
| **Barra em cima** | O nome do canal, «● AO VIVO», o programa atual com a hora de início e de fim, e uma barra com quanto já passou. |
| **Deslizar de baixo para cima** ou **tocar na zona de baixo** | Mostra **os outros canais**, com o canal atual marcado «▶ A ver agora». Toca noutro para mudar. Fecha-se sozinho ao fim de 3 s sem toques. |
| **Deslizar da esquerda para a direita** | Mostra a **sinopse** do programa atual («Agora · 20:00–21:00») e do seguinte («A seguir · 21:00»). |
| **Deslizar da direita para a esquerda** | Fecha a sinopse ou volta ao menu. |
| **⏸/▶** | Pausa e retoma. Ao retomar, volta ao direto. |
| **☀️** | Luminosidade, a mesma do leitor de filmes, guardada por perfil. |
| **Áudio e legendas** | Escolher a faixa de áudio e as legendas do canal, se houver várias. O português é escolhido por defeito. |

### Ligação que cai

* Se a emissão **cair** ou ficar **parada** mais de **15 segundos** (ou mais do que o pré-buffer + 10 s), o
  leitor mostra «A voltar a ligar o canal…» e liga-se outra vez **sozinho**.
* Se o canal não abrir de todo: «Não foi possível abrir este canal.» Escolhe outro canal ou tenta mais tarde.
* Sair de um canal parado funciona sempre (botão ← ou deslizar para a esquerda).

### Tempo diário

O tempo a ver canais **conta** para o limite diário do perfil, tal como os filmes. Ver [Tempo diário](tempo-diario.md).

## Problemas comuns

| Problema | Solução |
|---|---|
| O separador Ao Vivo não aparece | Falta o link: área dos pais → Ao Vivo → cola o link → Guardar. |
| «Ainda não há canais. Pede a um adulto para escolher as categorias» | Escolhe pelo menos uma categoria. |
| «Não foi possível carregar os canais. Verifica a ligação à internet.» | Sem internet, ou o link está errado ou expirou. Abre o link num browser para confirmar. |
| Não aparece o programa que está a dar | A lista não tem guia, ou o `tvg-id` do canal não existe no guia. Carrega em «Atualizar canais». |
| O canal corta muito | Aumenta o pré-buffer para 10–20 s. |
| O servidor diz que há demasiadas ligações | A conta IPTV só permite uma ligação de cada vez. Fecha-a noutros aparelhos. |
