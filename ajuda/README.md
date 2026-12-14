# Ajuda do MundoInfantil

O **MundoInfantil** é uma app Android para crianças, ao estilo do YouTube Kids. Os filmes e as séries vêm de
pastas no próprio telemóvel, tablet, cartão SD ou pen USB, e não de serviços de streaming. Tem também canais ao
vivo, se quiseres. A internet só é precisa para:

* ir buscar títulos, sinopses e capas ao TMDB (opcional);
* os canais ao vivo;
* descarregar torrents;
* procurar atualizações da app.

Esta ajuda explica **cada menu da app**, pela ordem em que aparecem, e como deixar tudo configurado. Se é a
primeira vez, começa pelos **Primeiros passos**.

> Na app, esta ajuda abre-se na **área dos pais → ❓ Ajuda**.

## Índice

### Começar
1. [Primeiros passos](primeiros-passos.md): instalar, criar o PIN e o primeiro perfil, escolher a pasta dos vídeos.
2. [Organizar as pastas e os ficheiros](organizar-pastas.md): onde pôr os filmes e as séries, e que nomes usar.

### O que as crianças veem
3. [Ecrã inicial](ecra-inicial.md): separadores, «Continuar a ver», pesquisa, botões do topo.
4. [Leitor de filmes e séries](leitor.md): gestos, botões, áudio e legendas, luminosidade.
5. [Ao Vivo: canais](ao-vivo.md): login Xtream/XUI ou lista M3U, as categorias, o EPG e o leitor de canais.
6. [YouTube](youtube.md): vídeos do YouTube em português de Portugal (Lista TealcAvalon e canais escolhidos por ti).
7. [Secção Pais](seccao-pais.md): filmes e séries só para adultos, protegidos com PIN.
8. [Tempo diário](tempo-diario.md): o que acontece quando o tempo acaba e como dar mais.

### Área dos pais (menu lateral)
9. [Visão geral da área dos pais](area-dos-pais.md)
10. [⬇️ Adicionar vídeos: Wi-Fi](adicionar-wifi.md): enviar vídeos do computador pelo browser.
11. [⬇️ Adicionar vídeos: torrent](adicionar-torrent.md): ficheiros .torrent, links, MEGA e magnet.
12. [⬇️ Adicionar vídeos: lista IPTV](adicionar-iptv.md): descarregar filmes e séries da lista do Ao Vivo.
13. [📁 Pastas](pastas.md): escolher, criar e remover pastas, cartão SD e pen USB.
14. [🎞️ Biblioteca](biblioteca.md): atualizar e voltar a pedir a informação.
15. [📡 Ao Vivo (definições)](ao-vivo.md#definições-área-dos-pais---ao-vivo)
16. [▶️ YouTube (definições)](youtube.md#configurar-na-área-dos-pais): Lista TealcAvalon, canais, chave da API.
17. [🌐 TMDB](tmdb.md): chave, línguas e o que fazer quando um filme não é reconhecido.
18. [👧 Perfis](perfis.md): perfis, avatares, limite diário, limpar o que já viu.
19. [🎨 Aparência](aparencia.md): tema claro, escuro ou automático.
20. [🔒 Segurança](seguranca.md): PIN e modo quiosque (bloqueio total por ADB).
21. [⬆️ Atualizações](atualizacoes.md): como a app se atualiza.
22. [ℹ️ Sobre](sobre.md)

### Problemas
23. [Perguntas frequentes e resolução de problemas](problemas.md)

## Resumo rápido da configuração

| Passo | Onde | Obrigatório? |
|---|---|---|
| Criar o PIN e o primeiro perfil | Primeira abertura da app | Sim |
| Escolher ou criar a pasta dos vídeos | Área dos pais → 📁 Pastas → «Escolher ou criar pasta» | Sim |
| Pôr lá os vídeos (cabo, Wi-Fi ou torrent) | Área dos pais → ⬇️ Adicionar vídeos | Sim |
| Chave do TMDB (capas e sinopses) | Área dos pais → 🌐 TMDB | Não, mas recomendado |
| Outros perfis e limite diário | Área dos pais → 👧 Perfis | Não |
| Canais ao vivo | Área dos pais → 📡 Ao Vivo | Não |
| Vídeos do YouTube em português de Portugal | Área dos pais → ▶️ YouTube | Não |
| Filmes e séries só para adultos | Pasta `Pais` (ver Secção Pais) | Não |
| Impedir a criança de sair da app | Área dos pais → 🔒 Segurança | Não, mas recomendado |
| Autorizar a instalação de atualizações | Área dos pais → ⬆️ Atualizações | Só na primeira atualização |

## Descarregar a app

A versão mais recente está sempre nas [Releases deste repositório](https://github.com/tealcavalon/mundoinfantil-releases/releases/latest).
Descarrega o ficheiro `MundoInfantil-X.Y.Z.apk` no telemóvel ou tablet e abre-o para instalar.
