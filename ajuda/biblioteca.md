# 🎞️ Biblioteca

[← Índice](README.md)

Mostra **quantos filmes, séries e episódios** a app encontrou, por exemplo «120 filmes · 15 séries · 860
episódios».

## «Atualizar biblioteca»

É o mesmo que o botão **🔄** do ecrã inicial. A app:

1. percorre todas as [pastas](pastas.md);
2. junta os vídeos novos e retira os que já não existem (exceto os de discos externos desligados);
3. gera o **fotograma** de pré-visualização dos vídeos novos;
4. pede ao **TMDB** a informação do que ainda não a tem, incluindo o que falhou antes (precisa de chave e de
   internet).

Durante a atualização há uma barra de progresso e uma mensagem com o que está a fazer, e no fim um resumo.

Quando atualizar:

* depois de copiar vídeos por cabo;
* depois de mudar o nome de ficheiros ou pastas;
* depois de pôr a chave do TMDB.

Por Wi-Fi e por torrent a atualização é automática.

## «Limpar dados do TMDB e pedir tudo outra vez»

Apaga os títulos, sinopses e imagens de **todos** os filmes, séries e episódios, e volta a pedi-los ao TMDB.
Pede confirmação.

Usa-o:

* depois de **mudar a língua** do TMDB, para mudar também o que já tinha informação;
* se as capas ou os nomes estiverem errados em muitos conteúdos.

Precisa de internet e pode demorar (vários minutos com bibliotecas grandes). **Os vídeos e o progresso de
cada perfil não são apagados.**
