# meu-bot-derivado-modelo

Modelo de um **app derivado do [meu-bot](https://github.com/diegofornalha/meu-bot)**: um meu-bot com nome, ícone, dados
e portas próprios, feito para uma pessoa ou um nicho.

O derivado **consome** o meu-bot (o core), não o copia. Este repositório guarda só o que é do derivado: a ficha e o
ícone. O código do app é o do core; quando o core melhora, o derivado recebe a melhoria na release seguinte.

## A regra

- O derivado não altera o core. Se ele precisar de algo que o core não oferece, a melhoria entra no core, para todos.
- O que nascer num derivado e servir a todos sobe para o core, e o derivado passa a usar o do core.
- Nada do derivado entra no repositório do core: nem linha na tabela de produtos, nem ícone.

## O que tem aqui

```
produto.json        a ficha do app
assets/icon.svg     o ícone, de origem
assets/icon.icns    o ícone que vai no app (gerado do .svg)
```

Com `"windows": true` entra o `assets/icon.ico`; com o bloco `estavel`, o `assets/icon-estavel.icns` (e o `.svg` dele).

## Criar um derivado novo

1. **Crie o repositório a partir deste modelo** (público, para o app conseguir ler as próprias atualizações):

   ```bash
   gh repo create <dono>/meu-bot-<nome>-app --public --template diegofornalha/meu-bot-derivado-modelo --clone
   ```

2. **Preencha a ficha** (`produto.json`):

   | campo | o que pôr |
   |---|---|
   | `nome` | `meu-bot-<nome>-staging`: minúsculas, dígitos e hífen. É o nome do app, da pasta de dados e do link de login |
   | `bundleId` | `local.meu-bot-<nome>.staging`. Não muda depois que alguém instalar |
   | `canal` | `"staging"`: a ficha é sempre a do app de teste. O app estável sai dela, pelo bloco `estavel` |
   | `portaLocal`, `portaWsl`, `portaMcp` | três números de 1024 a 65535 que nenhum outro app do meu-bot use no mesmo Mac |
   | `herdaDe` | `null`, ou `"meu-bot-staging"` para a primeira abertura copiar as configurações e conversas de lá |
   | `abreEm` | `null` (as conversas) ou `"modulos"` (a página Módulos na frente) |
   | `paginaUnica` | opcional. `"modulos"`: o app é só a página Módulos, sem lateral, conversas nem paleta (é o que o meu-bot-video usa) |
   | `soEsteMac` | opcional. `true`: sem lista de máquinas; o app abre direto na janela deste Mac |
   | `modulos` | `null`, ou o nome do produto de módulos do app (`meu-bot-<nome>`) |
   | `addon` | `null`, ou o add-on do catálogo do meu-bot que é a razão do app |
   | `releases` | `"<dono>/<este repositório>"`: onde saem as releases, e onde o app procura as atualizações |
   | `windows` | opcional. `true`: o app também sai para Windows (instalador x64 na mesma release). Exige `assets/icon.ico` |
   | `estavel` | opcional. `{ "portaLocal": …, "portaWsl": …, "portaMcp": … }`: o produto também tem o app estável, `meu-bot-<nome>`, com essas portas, publicado junto com cada versão estável do meu-bot. Exige `assets/icon-estavel.icns` |
   | `descricao` | uma frase sobre o app |

   Campo fora desta lista é recusado. O contrato completo está no guia do core:
   [docs/guia/derivados.md](https://github.com/diegofornalha/meu-bot/blob/main/docs/guia/derivados.md).

3. **Troque o ícone**: edite `assets/icon.svg` (1024 × 1024) e gere o `.icns`, de dentro de um checkout do core:
   `node scripts/icon.mjs <svg> <icns> [<ico>]` (o terceiro argumento gera o `.ico` do Windows). Com o bloco `estavel`,
   são dois ícones: `icon-estavel` é a arte limpa, e `icon` (o app de teste) leva algo que o diferencie no Dock, como
   a faixa STAGING do meu-bot-staging.

4. **Confira a ficha**, de dentro de um checkout do core:

   ```bash
   npm run dist -- --produto <pasta deste repositório>
   ```

   Ficha recusada sai com o motivo. Aceita, o app é empacotado, assinado e instalado em `~/Applications`.

5. **Ligue a release automática**: no Mac que publica o meu-bot, acrescente o derivado à lista
   `~/Library/Application Support/meu-bot-release/derivados.json`:

   ```json
   [ { "repo": "<dono>/meu-bot-<nome>-app", "pasta": "/caminho/de/um/clone/só/do/agente" } ]
   ```

   Depois de cada release de teste do meu-bot, o derivado sai com a mesma versão nas releases deste repositório, e os
   apps instalados se atualizam sozinhos. Com o bloco `estavel`, o app estável sai junto com cada versão estável do
   meu-bot.

Para um produto de módulos completo (repositório de módulos, este app, catálogo e páginas no site), a ordem inteira
está na skill `novo-modulo` do meu-bot; o modelo do repositório de módulos é o
[meu-bot-modulos-modelo](https://github.com/diegofornalha/meu-bot-modulos-modelo).

## O que um derivado não tem

- **Código próprio.** A ficha escolhe nome, portas e a página que abre na frente. Uma funcionalidade nova é proposta
  ao core.
- **Chave de assinatura própria.** O app só aceita atualização assinada com a chave e o certificado do meu-bot, então
  publicar um arquivo neste repositório não basta para um app instalado aceitá-lo.

## Este repositório

É só um modelo: o `meu-bot-exemplo-staging` da ficha não é publicado nem instalado por ninguém.
