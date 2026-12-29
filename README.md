# meu-bot-compartilhado-app

O app **meu-bot-compartilhado**, o **Claude Code Compartilhado (CCC)**: o [meu-bot](https://github.com/diegofornalha/meu-bot)
enxuto, que abre direto na máquina compartilhada e traz só o que o produto de módulos `meu-bot-compartilhado` usa. É um
**app derivado**: este repositório guarda só a ficha e os ícones; o código é o do meu-bot, e cada release daqui é o
meu-bot da mesma versão empacotado com esta ficha.

Tudo o que este app tem de diferente do meu-bot está dito na ficha (`produto.json`). Deixar o app mais enxuto, ou
devolver algo a ele, é mudar a ficha aqui, sem mexer no código do meu-bot.

São dois apps, como o meu-bot, e os dois ficam instalados lado a lado:

| | meu-bot-compartilhado-staging (teste) | meu-bot-compartilhado (estável) |
|---|---|---|
| recebe | cada mudança, antes | o que passou pelo teste, junto com cada versão estável do meu-bot |
| baixar | [agentesgrok.com/meu-bot-compartilhado-staging](https://agentesgrok.com/meu-bot-compartilhado-staging) | [agentesgrok.com/meu-bot-compartilhado](https://agentesgrok.com/meu-bot-compartilhado) |
| sai para | Mac com chip Apple e Windows de 64 bits | Mac com chip Apple e Windows de 64 bits |
| ícone | CCC com a faixa laranja STAGING | CCC sem a faixa |

Todas as versões ficam em [Releases](https://github.com/diegofornalha/meu-bot-compartilhado-app/releases). Depois de
instalado, cada app se atualiza sozinho a partir daqui, no canal dele.

## O que tem aqui

```
produto.json              a ficha do app de teste (portas 8870/2370/7870, a máquina fixa, as páginas que o app não
                          tem, os tutoriais, o produto meu-bot-compartilhado); "windows": true liga o instalador do
                          Windows, e o bloco "estavel" (portas 8871/2371/7871) faz o meu-bot gerar dela a ficha do
                          app estável
assets/icon.svg           o ícone do app de teste, de origem (CCC + faixa STAGING)
assets/icon.icns          o ícone do app de teste no Mac
assets/icon.ico           o ícone do app de teste no Windows
assets/icon-estavel.svg   o ícone do app estável, de origem (a mesma arte, sem a faixa)
assets/icon-estavel.icns  o ícone do app estável
assets/icon-estavel.ico   o ícone do app estável no Windows
```

## O que o app tem, pela ficha

| Campo da ficha | O que faz neste app |
|---|---|
| `maquinaFixa` | o app abre direto na máquina compartilhada, sem a lista de máquinas |
| `modulos`, `addon` | a página Módulos mostra só os módulos do produto `meu-bot-compartilhado`, que é pago: a janela só abre depois de liberado |
| `tutoriais` | a página Tutoriais mostra só estes quatro: entrar no Claude Code, as contas do Claude, Este computador e Acesso completo |
| `ponteLocal` | o "Este computador": a máquina alcança uma pasta (ou o computador) de quem usa o app |
| `semPaginas` | o que o app **não tem**: Computador, E-mail, Conta Google, Acervo, WhatsApp do agente, Navegador e modo grátis |

Ficam sempre: a conversa, o Terminal e as Configurações.

## Controle externo (MCP)

O controle externo (Configurações › Controle externo) deixa o Claude Code ou o Cursor do próprio computador ver e usar
o app. As ferramentas que ele oferece **seguem esta ficha** (a partir do meu-bot 1.11.0): o meu-bot tem um catálogo só,
e cada app anuncia o que tem. Com a ficha de hoje:

- não há ferramentas do Navegador (`nav_*`), porque `"navegador"` está em `semPaginas`;
- `janela_abrir` não pede o nome da máquina e `app` lista só a máquina compartilhada, por causa da `maquinaFixa`;
- `pagina_abrir` oferece `tutoriais` e `modulos`; a tela dividida, `tutoriais`;
- `ponte_estado` existe, por causa da `ponteLocal`;
- `estado` não traz WhatsApp, modo grátis nem Conta Google;
- `tela_print` (a tela inteira) só existe durante o "Permitir suporte".

Para mudar o que o controle externo oferece neste app, muda-se a ficha aqui. A regra que lê a ficha fica no meu-bot
(`src/main/controle-remoto/controle-remoto-core.ts`, `motivoDaFalta`) e vale para qualquer app derivado.

Os ícones saem do SVG com `node scripts/icon.mjs <svg> <icns> [<ico>]`, num checkout do meu-bot.

Como um derivado funciona e como criar outro: [meu-bot-derivado-modelo](https://github.com/diegofornalha/meu-bot-derivado-modelo)
e o guia [docs/guia/derivados.md](https://github.com/diegofornalha/meu-bot/blob/main/docs/guia/derivados.md) do meu-bot.

Sugestão ou defeito do app em si vai para o [meu-bot](https://github.com/diegofornalha/meu-bot/issues): o código é de lá.
