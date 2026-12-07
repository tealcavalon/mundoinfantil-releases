# 📁 Pastas

[← Índice](README.md)

Aqui escolhes **onde estão os vídeos**. Podes ter várias pastas: memória interna, cartão SD e pen USB.

## Lista de pastas

Cada pasta escolhida aparece com o caminho, por exemplo «Memória interna › .MundoInfantil» ou «Cartão SD /
USB (1234-ABCD) › Desenhos», e um botão **🗑️ Remover pasta**.

**Remover uma pasta** tira-a da app e retira da lista os vídeos dela. **Os ficheiros não são apagados.**

## «Escolher ou criar pasta» (recomendado)

Abre o explorador da própria app:

1. **Autorização**: na primeira vez pede **«Acesso a todos os ficheiros»** (Android 11+) ou acesso ao
   armazenamento (Android 8–10). Carrega em **«Dar acesso»**, liga a opção da MundoInfantil e volta atrás.
2. **«Escolhe a memória»**: Memória interna, Cartão SD ou pen USB (se estiverem ligados).
3. Navega pelas pastas. Podes:
   * **«Usar esta pasta»**: usa a pasta onde estás;
   * **«Criar pasta aqui»**: cria uma pasta nova e usa-a logo («Criar e usar»).
4. Ao criar, o nome deve **começar por um ponto** (`.MundoInfantil`), para os vídeos **não aparecerem na
   galeria** do telemóvel. Sem o ponto, a app avisa; cria na mesma um ficheiro `.nomedia`, que normalmente
   também os esconde.
5. A app cria lá dentro **`Filmes`** e **`Series`** (se ainda não existirem) e mostra «Pasta pronta ✅» com:
   * onde ficam os filmes: `pasta › Filmes`;
   * onde ficam as séries: `pasta › Series › nome da série › Temporada 1…`.
6. A biblioteca é atualizada logo.

Só as pastas escolhidas desta forma permitem **receber por Wi-Fi** e **descarregar torrents**.

### Que pasta escolher

| Escolhes uma pasta… | A app usa |
|---|---|
| com qualquer nome (ex.: `.MundoInfantil`) | `Filmes`, `Series` e `Pais/Filmes`, `Pais/Series` lá dentro |
| chamada `Filmes` (ou `Movies`) | só filmes, diretamente nela |
| chamada `Series` (ou `Séries`, `TV`) | só séries, uma subpasta por série |
| chamada `Pais` | só a [secção Pais](seccao-pais.md), com `Filmes` e `Series` lá dentro |

## «Usar o seletor do Android»

Usa o seletor de pastas do sistema. Serve para pastas a que a app não chega de outra forma, mas tem limites:

* não permite receber por Wi-Fi nem descarregar torrents para essa pasta;
* é mais lento a ler pastas grandes.

Usa-o só se o explorador da app não funcionar no teu aparelho.

## Discos externos (cartão SD e pen USB)

* As **pré-visualizações e a informação do TMDB** (capas, sinopses) ficam sempre **na memória do aparelho**. No
  disco externo só ficam os vídeos.
* Se **retirares o disco**:
  * os filmes e as séries **continuam na lista**, com o selo **«🔌 Disco externo desligado»**;
  * ao tocar num deles aparece o aviso «Este vídeo está num disco externo (cartão SD ou pen USB) que não está
    ligado. Liga-o ao aparelho para o poderes ver.»;
  * **nada é apagado** ao atualizar: os vídeos de uma pasta que não se consegue ler, ou que de repente não tem
    nenhum vídeo, ficam como estavam.
* Quando **voltas a ligar** o disco, o aviso desaparece sozinho.
* Para tirar mesmo esses vídeos da app, **remove a pasta** aqui.

> Em pens USB, usa formatação **exFAT** ou **FAT32**; o NTFS não é lido por muitos aparelhos Android. Em
> FAT32 cada ficheiro tem no máximo 4 GB.
