# Filmes e séries da lista IPTV

[← Índice](README.md)

Se a lista do [Ao Vivo](ao-vivo.md) também tiver **filmes e séries** (VOD), podes descarregá-los para a biblioteca
da app. Depois de descarregados, veem-se como os outros vídeos, sem precisar de internet.

> Descarrega apenas conteúdos que tens o direito de descarregar.

## Antes de começar

* Entra com o login do servidor ou põe o link da lista em **📡 Ao Vivo** na área dos pais ([Ao Vivo](ao-vivo.md)).
* A pasta da biblioteca tem de ter sido escolhida com **«Escolher ou criar pasta»** em [Pastas](pastas.md).
* Os downloads **só usam Wi-Fi**. Sem Wi-Fi ficam em pausa e continuam sozinhos quando o Wi-Fi voltar.

## Onde fica

Área dos pais → **⬇️ Adicionar vídeos → «Da lista IPTV»**. Há três separadores: **🎬 Filmes**, **📺 Séries** e
**⬇️ Downloads**.

Com o login Xtream / XUI (ou um link `…/get.php?username=…&password=…` de um servidor desses), a app usa a API do servidor:
tem capas, anos e temporadas organizadas. Com outra lista M3U, a app usa as entradas de filmes e episódios da lista
(os episódios são agrupados pelo nome, por exemplo `Bluey S01 E02`).

## 1. Escolher as categorias

Da primeira vez, a app mostra as categorias da lista. Marca as que têm filmes (no separador Filmes) ou séries (no
separador Séries) e carrega em **«Guardar»**. Usa **«Filtrar categorias»** para encontrar uma categoria numa lista
grande. Para mudar mais tarde, toca em **«Mudar categorias»**.

Se mudares o link da lista em Ao Vivo, as categorias escolhidas são esquecidas. **«Atualizar»** (em cima) volta a
ler a lista do servidor.

## 2. Pesquisar e descarregar

* Escreve na barra **«Pesquisar»** (não importam maiúsculas nem acentos). Aparecem no máximo 300 resultados de
  cada vez.
* **Filmes:** toca em **«Descarregar»**.
* **Séries:** toca em **«Episódios»** para ver as temporadas. Podes descarregar:
  * **a série toda** («Descarregar tudo»);
  * **uma temporada** («Descarregar temporada»);
  * **episódios soltos:** marca-os e carrega em «Descarregar escolhidos».
* Se tiveres várias pastas, escolhe em **«Guardar em»** a pasta de destino.

## 3. «É só para adultos?»

A app pergunta sempre antes de descarregar:

| Resposta | Para onde vai |
|---|---|
| **Sim, só adultos** | `Pais/Filmes` ou `Pais/Series`: só se vê na [Secção Pais](seccao-pais.md), com PIN. |
| **Não, para as crianças** | `Filmes` ou `Series`: aparece às crianças. |

Os ficheiros ficam com nomes que a biblioteca reconhece: `Filmes/Nome (Ano).mkv` e
`Series/Nome/Temporada 1/Nome S01E02.mkv`. O que já existe ou já está na fila não volta a ser descarregado.

## 4. Downloads

* Os downloads são feitos **um de cada vez**, por ordem, e **continuam com a app fechada** (aparece uma
  notificação com o progresso).
* Se a ligação cair, a app tenta outra vez e **continua de onde ficou**.
* No separador **⬇️ Downloads** vês o progresso; o ✕ cancela (ou tira da lista os que já acabaram) e
  **«Limpar concluídos»** limpa a lista.
* A biblioteca é atualizada sozinha a cada 10 vídeos e no fim da fila.

## Problemas

* **«O servidor recusou o ficheiro»**: a conta não tem acesso a esse vídeo ou ele já não existe no servidor.
* **Os downloads falham enquanto vês canais em direto:** muitas contas IPTV só permitem uma ligação de cada vez.
  Deixa os downloads acabar ou pára o canal.
* **A lista não tem filmes nem séries:** nem todas as listas incluem VOD.
