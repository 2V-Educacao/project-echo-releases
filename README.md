# PROJECT ECHO — Desktop (Electron)

Casca nativa em torno do client web. **Não** embute o servidor: carrega o mesmo
client e conecta no **Colyseus hospedado** (`wss://echo-api.2veducacao.com.br`),
então jogadores desktop entram nas **mesmas salas** que o pessoal no navegador.

## Rodar em desenvolvimento (hot reload)

Dois terminais:

```bash
# 1) sobe o client Vite (porta 3000)
pnpm dev:client

# 2) abre o Electron apontando pro Vite
pnpm --filter @craftgaming/desktop dev
```

> O `dev` carrega `http://localhost:3000/echo.html`. Nesse modo o client usa o
> servidor local (`:2567`) — rode `pnpm dev:server` se quiser testar multiplayer
> local, ou ajuste `VITE_SERVER_URL`.

## Rodar o build de produção sem empacotar

```bash
pnpm --filter @craftgaming/desktop build:client   # builda o client com a URL de prod embutida
pnpm --filter @craftgaming/desktop start          # abre o Electron servindo o dist via app://
```

## Gerar o instalador do Windows (.exe)

```bash
pnpm --filter @craftgaming/desktop dist:win
```

Saída em `packages/desktop/release/` (instalador NSIS + `win-unpacked/`).
Para um teste rápido sem instalador: `dist:dir` (só a pasta `win-unpacked`).

## Configuração

| Env | Default | Efeito |
|---|---|---|
| `ELECTRON_DEV=1` | — | carrega o Vite dev (`ELECTRON_DEV_URL`) em vez do bundle |
| `ELECTRON_ENTRY` | `echo.html` | troca o jogo (`fps.html` = Dust Arena) |
| `VITE_SERVER_URL` | `wss://echo-api.2veducacao.com.br` | servidor Colyseus (embutido no build do client) |

## Detalhes técnicos

- O bundle é servido por um **protocolo custom `app://`** (origem segura), o que
  faz **ES modules**, **fetch()** e **getUserMedia** (voz por proximidade)
  funcionarem — `file://` quebraria os três.
- `contextIsolation: on`, `nodeIntegration: off` — o renderer é só o jogo.
- Mic, pointer lock e fullscreen são liberados sem prompt (mecânicas do jogo).
- **F11** alterna tela cheia. Links externos abrem no navegador do SO.
- Ícone: adicione `build/icon.ico` (256×256) e o electron-builder usa automático;
  sem ele, sai com o ícone padrão do Electron.
