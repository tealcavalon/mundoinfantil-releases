# Organizar as pastas e os ficheiros

[← Índice](README.md)

A app descobre sozinha o que é um filme, uma série, uma temporada e um episódio, a partir das **pastas** e dos
**nomes dos ficheiros**. Esta página diz como organizar tudo para a app acertar sempre.

## Estrutura recomendada

```
.MundoInfantil/                         ← a pasta escolhida em «Pastas» (o ponto esconde-a da galeria)
├── .nomedia                            ← criado pela app
├── Filmes/
│   ├── Toy Story (1995).mp4
│   ├── O Rei Leão (1994).mkv
│   └── Frozen/                         ← subpastas são permitidas
│       └── Frozen.2013.1080p.mkv
├── Series/
│   ├── Bluey/
│   │   ├── Temporada 1/
│   │   │   ├── Bluey S01E01.mkv
│   │   │   └── Bluey S01E02.mkv
│   │   └── Temporada 2/
│   │       └── …
│   └── Patrulha Pata/                  ← sem pasta de temporada = temporada 1
│       ├── ep1.mp4
│       └── ep2.mp4
└── Pais/                               ← opcional: só para adultos, com PIN
    ├── Filmes/
    └── Series/
```

## Filmes

* Ficam em **`Filmes`**, soltos ou cada um na sua subpasta.
* **Um ficheiro = um filme.**
* O melhor nome é **`Título (Ano).ext`**, por exemplo `Frozen (2013).mkv`. O ano ajuda o TMDB a escolher o
  filme certo quando há vários com o mesmo título.
* A app limpa sozinha os restos habituais dos nomes de ficheiros: qualidade (`1080p`, `720p`, `4K`), origem
  (`BluRay`, `WEB-DL`, `DVDRip`), codecs (`x264`, `HEVC`, `XviD`, `AAC`, `AC3`), línguas (`PT-PT`, `PT-BR`,
  `Dublado`, `PORTUGUESE`…), texto entre `[ ]`, e pontos ou sublinhados em vez de espaços.
  Exemplo: `A.Fuga.das.Galinhas.2000.PORTUGUESE.DVDRip.XviD.avi` passa a «A Fuga das Galinhas», de 2000.

## Séries

* Cada série tem uma **subpasta dentro de `Series`**, com o nome da série (`Series/Bluey`). O nome da pasta é
  o nome usado para procurar a série no TMDB. Marcas como `S01-S03`, `Temporada 1-3`, `Completa` ou
  `1080p` no nome da pasta são ignoradas.
* **Temporadas**: uma subpasta por temporada. São aceites os nomes `Temporada 2`, `Season 02`, `T2`, `S02` ou
  só `2`. Pastas com outros nomes contam pela ordem alfabética (a 1.ª é a temporada 1, a 2.ª a
  temporada 2…). Pode haver subpastas dentro da temporada. Se a série não tiver subpastas de temporada, a temporada vem do nome do ficheiro
  (`S02E05`) ou, se não houver, é a temporada 1. Episódios da temporada 0 (`S00E01`) aparecem como «Especiais».
* **Episódios**: o número vem do nome do ficheiro. Formatos reconhecidos:
  * `S01E02`;
  * `1x02`;
  * `Ep 2`, `Ep. 2`, `E02`;
  * `Episódio 2`, `Episode 2`, `Capítulo 2`.

  Se o nome não tiver número, a app usa a **ordem natural** dos ficheiros (`ep2` vem antes de `ep10`).
* O nome do episódio (e a sinopse e a imagem) vem do TMDB. Sem TMDB, mostra-se «Episódio N».

## Nomes de pastas aceites

| Para | Nomes aceites (maiúsculas, minúsculas e acentos são indiferentes) |
|---|---|
| Filmes | `Filmes`, `Movies` |
| Séries | `Series`, `Séries`, `TV` |
| Secção Pais | `Pais` (com `Filmes` e `Series` lá dentro) |

Também podes escolher **diretamente** em [Pastas](pastas.md) uma pasta chamada `Filmes` (só filmes), `Series`
(só séries) ou `Pais` (só a secção Pais).

## Formatos de vídeo

**mp4, mkv, avi, webm, mov, m4v.** O leitor (VLC) lê praticamente todos os codecs: H.264, H.265/HEVC, XviD,
DivX, MPEG-2, VP9, AV1; áudio AAC, AC3, E-AC3, DTS, MP3, Opus… Os outros ficheiros (legendas `.srt`, imagens,
`.nfo`, `.txt`) são ignorados na lista.

* Ficheiros com a terminação `.part` (downloads a meio) não aparecem.
* Ficheiros e pastas que começam por ponto são ignorados (exceto a pasta escolhida).

## Pré-visualizações (fotogramas)

Quando um vídeo aparece pela primeira vez, a app tira um **fotograma** a cerca de 10% do vídeo. Se sair
escuro, tenta noutros pontos. O fotograma serve de imagem enquanto não há capa do TMDB, e aparece no painel de
baixo do leitor. Fica guardado na memória da app, **nunca** no cartão SD ou na pen.

## Várias pastas

Podes ter várias pastas ao mesmo tempo, por exemplo uma na memória interna e outra num cartão SD. Os filmes e
as séries de todas aparecem juntos.

## Depois de copiar ficheiros

Carrega em **🔄** no ecrã inicial, ou em **Biblioteca → «Atualizar biblioteca»**. A app:

1. procura vídeos novos e retira os que deixaram de existir;
2. gera os fotogramas dos novos;
3. pede ao TMDB a informação dos que ainda não a têm, se houver chave e internet.

## Dicas para o TMDB acertar

* Filmes: `Título (Ano)`, no título original ou no título português.
* Séries: o nome da pasta igual ao nome da série no TMDB (`Bluey`, `Patrulha Pata`, `Peppa Pig`).
* Se falhar, vê [TMDB → Os que falharam](tmdb.md#os-que-falharam).
