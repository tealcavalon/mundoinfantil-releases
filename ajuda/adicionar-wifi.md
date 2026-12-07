# Adicionar vídeos por Wi-Fi (a partir do computador)

[← Índice](README.md)

Envia vídeos do computador para o telemóvel ou tablet **sem cabo**, pelo browser, na mesma rede Wi-Fi. Os
ficheiros vão **diretamente para a pasta certa** (Filmes, ou Series / série / temporada).

## Antes de começar

* A pasta da biblioteca tem de ter sido escolhida com **«Escolher ou criar pasta»** em [Pastas](pastas.md). Com
  pastas escolhidas pelo «seletor do Android», o envio por Wi-Fi não funciona.
* O computador e o telemóvel têm de estar **na mesma rede Wi-Fi** (o computador pode estar ligado por cabo ao
  mesmo router).

## Passo a passo

1. Na área dos pais → **⬇️ Adicionar vídeos → «Receber por Wi-Fi»**.
2. O telemóvel mostra:
   * o **endereço**, por exemplo `http://192.168.1.50:8080`;
   * o **código** de 4 dígitos.
3. No computador, abre esse endereço no browser (Chrome, Edge, Firefox, Safari).
4. Escreve o **código** e carrega em «Entrar».
5. Em **«1. Onde guardar?»**:
   * **Pasta da biblioteca**: só aparece se tiveres várias pastas.
   * **Tipo**: **🎬 Filme** ou **📺 Episódios de uma série**.
   * **🔒 Para a secção Pais**: marca para enviar para `Pais/Filmes` ou `Pais/Series` (ver
     [Secção Pais](seccao-pais.md)). Com ela marcada, a lista de séries passa a ser a da secção Pais. Se a pasta
     escolhida for a própria `Pais`, fica marcada e não se pode desmarcar. Nas pastas `Filmes` ou `Series`
     escolhidas diretamente, não aparece.
   * Nos episódios:
     * **Série**: escolhe uma que já existe, ou **«➕ Nova série…»** e escreve o nome;
     * **Temporada**: o número. **0** quer dizer «sem pasta de temporada».
   * A linha **«Destino»** mostra exatamente para onde vão os ficheiros e o espaço livre, por exemplo
     «Destino: .MundoInfantil › Series › Bluey › Temporada 2 · Espaço livre: 25.3 GB».
6. Em **«2. Escolher os vídeos»**, arrasta os vídeos para a caixa ou clica nela para os escolher. Podes
   escolher vários de uma vez.
7. Cada ficheiro mostra a percentagem e, no fim, **«✔ enviado»** ou o erro. Os ficheiros são enviados um de
   cada vez, pela ordem em que foram escolhidos.
8. Quando acabar, no telemóvel carrega em **«Terminar»**. A biblioteca é atualizada sozinha.

> Podes mudar o tipo, a série ou a temporada entre envios. Cada ficheiro vai para o destino que estava
> escolhido no momento em que foi adicionado.

## Regras e limites

* Só são aceites vídeos: **mp4, mkv, avi, webm, mov, m4v**.
* Se já existir um ficheiro com o mesmo nome no destino, esse envio é recusado («Já existe um ficheiro com
  esse nome»).
* É preciso haver espaço livre para o ficheiro mais 50 MB de margem («Sem espaço livre no telemóvel»).
* Durante o envio o ficheiro chama-se `nome.part` e não aparece na app. Se o envio falhar, é apagado.
* O servidor **só está ligado enquanto o ecrã «Receber ficheiros por Wi-Fi» está aberto**. Mantém-no aberto
  até acabar; enquanto ele está aberto, o ecrã do telemóvel não se apaga sozinho.
* O código muda cada vez que abres o ecrã, para ninguém na mesma rede enviar ficheiros sem ele.

## Problemas

| Problema | Solução |
|---|---|
| O browser não abre o endereço | Confirma que estão na mesma rede Wi-Fi (não na rede de convidados), que escreveste `http://` e não `https://`, e que o ecrã está aberto no telemóvel. Alguns routers isolam os aparelhos («isolamento AP» / «client isolation»): desliga essa opção. |
| «Código errado» | Escreve o código que aparece agora no telemóvel. |
| Aparece «Sem pasta» | Escolhe a pasta em Pastas com «Escolher ou criar pasta». |
| O envio para a meio | O Wi-Fi caiu, ou o telemóvel saiu do ecrã. Volta a enviar o ficheiro. |
