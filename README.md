# project-echo-releases

> Canal público de distribuição e auto-atualização do jogo PROJECT ECHO para Windows.

## O que é

Repositório de distribuição, não de código. Ele existe para hospedar os
instaladores do PROJECT ECHO (um terror cooperativo da 2V Educação) em GitHub
Releases e para servir o feed `latest.yml` que o próprio jogo consulta para se
atualizar sozinho. O código-fonte do jogo e do wrapper desktop vive em outro
lugar — este repositório contém apenas o `README.md` e as tags de versão.
Quem usa: jogadores que baixam o `.exe` pela primeira vez e, depois disso, a
própria cópia instalada do jogo, que lê o feed sozinha.

## Stack

O repositório em si não tem stack: o único arquivo versionado é `README.md`
(`git ls-files` retorna 1 arquivo). Não há `package.json`, lockfile ou
manifesto de dependências.

O artefato distribuído, segundo o README do commit inicial (`b1059c9`) e o
formato dos assets publicados:

- Electron como casca nativa em torno do client web (commit `b1059c9`)
- Empacotamento com electron-builder, alvo NSIS para Windows
  (assets `PROJECT-ECHO-Setup-X.Y.Z.exe` + `.blockmap`)
- Auto-update no padrão electron-updater (asset `latest.yml` com `version`,
  `sha512`, `size`, `releaseDate`)
- Backend multiplayer Colyseus hospedado em `wss://echo-api.2veducacao.com.br`
  (commit `b1059c9`)
- Client web com Vite; monorepo pnpm, pacote `@craftgaming/desktop`
  (commit `b1059c9`)
- Versões exatas de runtime: não identificado (nenhum manifesto neste repo)

## Arquitetura

O desenho real é simples e inteiramente apoiado na API de Releases do GitHub. O
branch `main` tem dois commits e um único arquivo, o `README.md`, que funciona
como página de download para quem chega pelo navegador. Todo o conteúdo útil
está fora da árvore de código: 37 releases, uma por tag `vX.Y.Z`, e as 37
carregam exatamente três assets cada (verificado release a release) — o
instalador NSIS, seu `.blockmap` (download diferencial, no padrão
electron-updater) e o `latest.yml`. As tags apontam todas para o mesmo
commit `7f5577a` (as 37, sem exceção), o que indica que são criadas pelo
processo de publicação e não por mudanças de código aqui. O cliente instalado consulta o release mais
recente, compara a `version` do `latest.yml` com a sua e baixa o instalador em
segundo plano. Não há pastas `src/`, `app/`, `convex/` ou equivalentes.

## Entidades principais

Não se aplica. Não há banco de dados nem modelo de dados neste repositório; a
única "entidade" é a release do GitHub, identificada pela tag `vX.Y.Z`.

## Integrações externas

| Serviço | Para que | Onde se configura |
|---|---|---|
| GitHub Releases | Hospeda o instalador e o feed `latest.yml` consumido pelo auto-update | Assets da própria release (`latest.yml`) |
| Servidor Colyseus (`wss://echo-api.2veducacao.com.br`) | Multiplayer/salas do jogo; desktop e web entram nas mesmas salas | `VITE_SERVER_URL`, no projeto-fonte (não identificado qual repositório); documentada no README do commit `b1059c9` |
| Client web (`https://jogar.2veducacao.com.br`) | Versão jogável no navegador, citada nas notas de release | Não configurável aqui (release `v0.3.24`) |

Nenhuma dessas variáveis é definida neste repositório — não existe
`.env.example` aqui.

## Fluxos principais

1. Jogador novo abre Releases, baixa `PROJECT-ECHO-Setup-X.Y.Z.exe` e instala, dispensando o aviso "O Windows protegeu o seu PC" (o binário não é assinado).
2. Jogo instalado consulta o `latest.yml` da release mais recente, baixa a nova versão em segundo plano e instala ao ser fechado.
3. Menu do jogo avisa quando há atualização disponível.
4. Equipe publica uma nova versão criando a tag `vX.Y.Z` e subindo os três assets gerados pelo electron-builder.
5. Jogador que não quer instalar nada acessa a versão web em `jogar.2veducacao.com.br`.

## Rodando local

Não há nada para executar: o repositório só tem o `README.md`. O que se faz
localmente é inspecionar ou baixar releases.

```bash
git clone https://github.com/2V-Educacao/project-echo-releases.git

# listar as versões publicadas
gh release list --repo 2V-Educacao/project-echo-releases

# baixar o instalador mais recente
gh release download --repo 2V-Educacao/project-echo-releases \
  --pattern 'PROJECT-ECHO-Setup-*.exe'
```

Variáveis de ambiente obrigatórias: nenhuma.

Para referência histórica, o commit inicial (`b1059c9`) documentava os comandos
do repositório-fonte do desktop — `pnpm dev:client`, `pnpm dev:server` e, no
pacote `@craftgaming/desktop` (via `pnpm --filter`), `dev`, `build:client`,
`start`, `dist:win` e `dist:dir` — além das variáveis `ELECTRON_DEV`,
`ELECTRON_DEV_URL`, `ELECTRON_ENTRY` e `VITE_SERVER_URL`. Esse código não está
aqui, e nenhum desses comandos roda neste repositório.

## Deploy

Não há deploy automatizado neste repositório: a API de Actions retorna
`total_count: 0` workflows e não existe diretório `.github/`. As 37 releases têm
como autor uma conta de usuário (`victorviccente`), nenhuma foi criada por
`github-actions[bot]` — ou seja, a publicação é manual. De onde sai o build
(qual repositório ou máquina roda o `electron-builder`): não identificado. O que
se vê aqui é o resultado: os assets padrão do electron-builder (`.exe`,
`.exe.blockmap`, `latest.yml`) anexados a uma tag `vX.Y.Z`. O "deploy" para o
usuário final é o próprio auto-update: publicar a release já é o gatilho.

## Estado atual

Parado desde julho de 2026. Último commit em `main`: `7f5577a`, 2026-07-04.
Última release: `v0.5.7`, 2026-07-06T23:37:45Z — o `pushedAt` do repositório
tem essa mesma data, ou seja, nada foi publicado depois. Foram 37 releases em
três dias (v0.3.12 em 2026-07-04 até v0.5.7 em 2026-07-06).

Débitos técnicos visíveis:

- O instalador não é assinado: o Windows exibe o aviso "O Windows protegeu o seu PC", e o próprio README de download precisa ensinar a dispensá-lo.
- Só Windows 64-bit: não há build para macOS ou Linux entre os assets de nenhuma release.
- Changelog abandonado: as 27 releases de `v0.3.25` a `v0.5.7` têm nota vazia (as 10 primeiras, até `v0.3.24`, tinham texto) — some justamente nas versões mais recentes.
- Buracos na sequência de tags (não existem `v0.3.18`, `v0.3.19`, `v0.3.20`).
- Nenhuma automação: sem workflows, sem verificação de que o `latest.yml` publicado bate com o `.exe`.
- Sem licença declarada (`licenseInfo: null`).
