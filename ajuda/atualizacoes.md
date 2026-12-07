# ⬆️ Atualizações

[← Índice](README.md)

A app procura versões novas neste repositório público
([mundoinfantil-releases](https://github.com/tealcavalon/mundoinfantil-releases/releases)).
**Nunca se atualiza sozinha**: um adulto tem sempre de confirmar, com o PIN.

## Como funciona

1. **Ao abrir a app** (uma vez por abertura), com internet, a app verifica se há uma versão nova.
2. Se houver, aparece **«Há uma versão nova da app — Versão X. Um adulto pode instalá-la agora.»**:
   * **«🔒 Atualizar»**: pede o PIN, começa a descarregar e abre a área dos pais em **⬆️ Atualizações**;
   * **«Agora não»**: fecha o aviso. A app volta a perguntar da próxima vez que for aberta.
3. Durante o download aparece «⬇️ A atualizar a app…» e, em Atualizações, a barra de progresso.
4. No fim, o Android pede para confirmar a instalação. A app fecha e volta a abrir já atualizada.

**Nada se perde** ao atualizar: perfis, progresso, definições, pastas, capas e canais ficam.

## Primeira atualização: autorizar a instalação

O Android só deixa uma app instalar atualizações se for autorizada uma vez:

1. Em **⬆️ Atualizações**, quando há uma versão nova, aparece **«Autorizar»**.
2. Carrega, liga **«Permitir desta fonte»** («Instalar apps desconhecidas») para a MundoInfantil e volta atrás.
3. Aparece **«Instalar a versão X»**. Carrega.

## O ecrã ⬆️ Atualizações

* **Versão instalada**.
* O estado: «A procurar…», «✅ A app está atualizada.», «🎉 Há uma versão nova: X», «A descarregar a versão
  X…», «A instalar a versão X…» ou o erro.
* **«Procurar atualizações»**: verifica agora.
* No menu lateral aparece **«Nova»** ao lado de Atualizações quando há uma versão para instalar.

## Instalar à mão

Também podes descarregar o APK da [última Release](https://github.com/tealcavalon/mundoinfantil-releases/releases/latest)
e abri-lo. Instala-se por cima, sem perder nada.

## Problemas

| Problema | Solução |
|---|---|
| «Sem ligação à internet», «Não foi possível procurar atualizações» ou «Erro ao procurar atualizações (HTTP …)» | Sem internet ou o GitHub não respondeu. Tenta mais tarde com «Procurar atualizações». |
| A instalação diz «App não instalada» | Há pouco espaço livre, ou a app instalada foi assinada com outra chave (instalada de outro sítio). Neste caso tens de a desinstalar primeiro, e perdes os dados. |
| Não aparece a confirmação de instalação | Volta a autorizar «Permitir desta fonte» e carrega outra vez em «Instalar». |
