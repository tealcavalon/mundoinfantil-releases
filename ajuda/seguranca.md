# 🔒 Segurança

[← Índice](README.md)

## PIN

O PIN de 4 dígitos protege:

* a área dos pais;
* a saída da app;
* a mudança de perfil;
* a secção Pais;
* a instalação de atualizações;
* o tempo extra quando o tempo diário acaba.

**«Alterar PIN»**: escreve o novo PIN e confirma-o.

> Se te esqueceres do PIN, a única solução é limpar os dados da app nas definições do Android (Definições →
> Apps → MundoInfantil → Armazenamento → Limpar dados). Isto apaga os perfis, o progresso e as definições; os
> vídeos ficam. Com o bloqueio total ativo, primeiro é preciso desligá-lo, o que sem o PIN só se consegue
> repondo o aparelho de fábrica. Guarda bem o PIN.

## Modo quiosque (impedir a criança de sair da app)

Liga **«Bloquear a app (modo quiosque)»**. Com ele ligado, a criança não consegue sair da app: para sair é
preciso o PIN (botão Voltar no ecrã inicial, ou «Sair da app» na área dos pais).

Há dois níveis.

### Nível 1: bloqueio parcial (sem configuração extra)

O Android usa a **fixação de ecrã** («fixar app»). Os botões Início e Recentes ficam bloqueados, mas um adulto,
ou uma criança esperta, consegue desafixar com o gesto do sistema (manter Voltar + Recentes, ou deslizar e
manter).

Para que desafixar peça o código do telemóvel:

1. Definições do Android → **Segurança** (ou «Segurança e privacidade → Mais definições»).
2. **«Fixação de apps»** / «Fixar janelas»: liga.
3. Liga **«Pedir PIN antes de soltar»** («Bloquear o dispositivo ao soltar»).

Os nomes variam com a marca do aparelho.

### Nível 2: bloqueio total (recomendado)

A app passa a ser **administradora do dispositivo** (device owner):

* os botões **Início** e **Recentes** deixam de funcionar;
* a barra de notificações não abre (o menu do botão de ligar continua a funcionar, para desligar o aparelho);
* **a única saída é o PIN da app**.

Configura-se **uma vez**, com um computador:

1. No telemóvel, ativa as **Opções de programador**: Definições → Acerca do telemóvel → toca 7 vezes em
   «Número de compilação».
2. Em Opções de programador, liga a **Depuração USB**.
3. No computador, instala as **Android Platform Tools** (o `adb`):
   [developer.android.com/tools/releases/platform-tools](https://developer.android.com/tools/releases/platform-tools).
4. **Remove temporariamente todas as contas** do aparelho (Google, Samsung, Xiaomi…), em Definições →
   Contas. O Android só aceita o comando sem contas. Em alguns aparelhos também é preciso não haver outros
   utilizadores ou perfis de trabalho.
5. Liga o telemóvel ao computador por USB, aceita a pergunta «Permitir depuração USB?» e corre:

   ```bash
   adb shell dpm set-device-owner com.tealcavalon.mundoinfantil/.kiosk.AdminReceiver
   ```

   Deve responder `Success: Device owner set to package …`. O comando também aparece na app, para copiar.
6. Volta a adicionar as contas e desliga a Depuração USB, se quiseres.
7. Na app, em Segurança, aparece **«✅ Bloqueio total ativo»**. Liga o modo quiosque.

Erros comuns do comando:

| Mensagem | Solução |
|---|---|
| `Not allowed to set the device owner because there are already some accounts on the device` | Remove todas as contas (passo 4). |
| `Not allowed to set the device owner because there are already several users on the device` | Remove os outros utilizadores, o espaço seguro ou o perfil de trabalho. |
| `device owner is already set` | Já está configurado, ou outra app (de gestão da empresa) já é administradora. |
| `adb: no devices/emulators found` | Cabo, Depuração USB desligada, ou a pergunta no telemóvel não foi aceite. |

### Desinstalar a app com o bloqueio total

O Android não deixa desinstalar uma app administradora. Primeiro, na área dos pais → Segurança, carrega em
**«Remover administrador (necessário para desinstalar)»** e confirma. Para voltar a ativar o bloqueio total, é
preciso repetir o comando ADB.

### Enquanto a área dos pais está aberta

O bloqueio fica suspenso, para poderes usar o seletor de pastas e as definições do Android. Volta ao sair da
área dos pais.
