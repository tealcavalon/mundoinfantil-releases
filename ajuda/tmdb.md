# 🌐 TMDB (informação e capas)

[← Índice](README.md)

O [TMDB](https://www.themoviedb.org) (The Movie Database) é uma base de dados gratuita de filmes e séries. A app
usa-o para ir buscar:

* nos filmes: **título**, **sinopse**, **póster** e **imagem de fundo**;
* nas séries: **título**, **sinopse**, **póster** e, em cada episódio, o **nome**, a **sinopse** e a **imagem**.

É **opcional**. Sem TMDB, a app mostra o nome limpo do ficheiro ou da pasta e o fotograma do vídeo.

A internet só é usada **na primeira vez** de cada conteúdo; depois fica tudo guardado no aparelho.

## Obter a chave (grátis)

1. Cria uma conta em [themoviedb.org](https://www.themoviedb.org/signup) e confirma o email.
2. Vai a **Definições → API** ([themoviedb.org/settings/api](https://www.themoviedb.org/settings/api)) e pede
   uma chave do tipo **«Developer»**. Preenche o formulário: uso pessoal, nome da app «MundoInfantil».
3. Copia a **«API Key»** (32 letras e números) ou o **«API Read Access Token»** (começa por `eyJ…`). Qualquer
   uma serve.

## Configurar na app

1. Área dos pais → **🌐 TMDB**.
2. Cola a chave em **«Chave TMDB»**. O 👁️ mostra ou esconde a chave.
3. Escolhe a **língua principal**: Português (Portugal) (por defeito), Português (Brasil), Inglês, Espanhol,
   Francês, Alemão ou Italiano.
4. Escolhe a **língua alternativa**, usada quando falta a tradução na principal: por defeito Português
   (Brasil), ou «Nenhuma».
5. Se não existir em nenhuma das duas, usa-se o **inglês**.
6. Carrega em **«Guardar»**. A biblioteca é atualizada logo e vai buscar o que falta.

> Mudar a língua aplica-se ao que ainda não tem informação. Para mudar também o que já tem, usa
> [Biblioteca → «Limpar dados do TMDB e pedir tudo outra vez»](biblioteca.md).

## Resultado

Por baixo aparece o estado da identificação:

* **🎬 Filmes**: ✅ N encontrados · ❌ N sem correspondência · Total;
* **📺 Séries**: o mesmo;
* **Episódios**: quantos têm nome e quantos têm sinopse;
* «N ainda por consultar (carrega em Atualizar com internet)».

### Os que falharam

Carrega em **«Ver os que falharam»** para ver os nomes de ficheiros e pastas sem correspondência. Para os
corrigir:

1. Muda o nome para o **título e o ano**: `Frozen (2013).mkv`, ou a pasta da série para `Bluey`.
2. Usa o título **original** ou o título **português** tal como aparece no TMDB. Procura-o em
   [themoviedb.org](https://www.themoviedb.org) para confirmar.
3. Carrega em **Atualizar**. Os que não têm informação são **sempre tentados outra vez**.

Se o filme não existir no TMDB, não há nada a fazer: fica com o nome do ficheiro e o fotograma.

## Como os episódios são associados

A associação é decidida **para a série inteira**:

* se as temporadas e os números dos teus ficheiros existem no TMDB, usa-os diretamente;
* se não (por exemplo, a série está dividida em temporadas diferentes no TMDB), usa a **posição do episódio na
  série**. Exemplo: o *Bing* da Disney+ tem 3 temporadas de 26 episódios, mas no TMDB é uma temporada de 78;
  por isso o T2 E11 dos ficheiros é o T1 E37 do TMDB.

## Nota

Esta app usa a API do TMDB, mas não é aprovada nem certificada pelo TMDB.
