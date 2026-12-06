# meu-bot-compartilhado-app

O app **meu-bot-compartilhado**, o **Claude Code Compartilhado (CCC)**: o [meu-bot](https://github.com/diegofornalha/meu-bot)
numa página só, a de Módulos, ligado ao produto de módulos `meu-bot-compartilhado`. É um **app derivado**: este
repositório guarda só a ficha e os ícones; o código é o do meu-bot, e cada release daqui é o meu-bot da mesma versão
empacotado com esta ficha.

**Em construção, ainda de uso interno.** Esta é a primeira parte (o app). Os módulos e a entrada direta na máquina
compartilhada, sem a lista de máquinas, vêm nas próximas.

São dois apps, como o meu-bot, e os dois ficam instalados lado a lado:

| | meu-bot-compartilhado-staging (teste) | meu-bot-compartilhado (estável) |
|---|---|---|
| recebe | cada mudança, antes | o que passou pelo teste, junto com cada versão estável do meu-bot |
| baixar | [agentesgrok.com/meu-bot-compartilhado-staging](https://agentesgrok.com/meu-bot-compartilhado-staging) | [agentesgrok.com/meu-bot-compartilhado](https://agentesgrok.com/meu-bot-compartilhado) |
| sai para | Mac com chip Apple e Windows de 64 bits | Mac com chip Apple |
| ícone | CCC com a faixa laranja STAGING | CCC sem a faixa |

Todas as versões ficam em [Releases](https://github.com/diegofornalha/meu-bot-compartilhado-app/releases). Depois de
instalado, cada app se atualiza sozinho a partir daqui, no canal dele.

## O que tem aqui

```
produto.json              a ficha do app de teste (portas 8870/2370/7870, só a página Módulos, produto
                          meu-bot-compartilhado); "windows": true liga o instalador do Windows, e o bloco "estavel"
                          (portas 8871/2371/7871) faz o meu-bot gerar dela a ficha do app estável
assets/icon.svg           o ícone do app de teste, de origem (CCC + faixa STAGING)
assets/icon.icns          o ícone do app de teste no Mac
assets/icon.ico           o ícone do app de teste no Windows
assets/icon-estavel.svg   o ícone do app estável, de origem (a mesma arte, sem a faixa)
assets/icon-estavel.icns  o ícone do app estável
```

Os ícones saem do SVG com `node scripts/icon.mjs <svg> <icns> [<ico>]`, num checkout do meu-bot.

Como um derivado funciona e como criar outro: [meu-bot-derivado-modelo](https://github.com/diegofornalha/meu-bot-derivado-modelo)
e o guia [docs/guia/derivados.md](https://github.com/diegofornalha/meu-bot/blob/main/docs/guia/derivados.md) do meu-bot.

Sugestão ou defeito do app em si vai para o [meu-bot](https://github.com/diegofornalha/meu-bot/issues): o código é de lá.
