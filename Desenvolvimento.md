# Desenvolvimento

## Pré-requisitos

- Node.js 20 e npm
- Windows (para testar a impressão real)
- A [API rodando localmente](https://github.com/GabrielKayran/restaurant-management-api/wiki/Execucao-Local)

## Rodando

```bash
git clone https://github.com/GabrielKayran/restaurant-print-agent.git
cd restaurant-print-agent
npm install

# Aplicativo Electron (bandeja + janela), apontando para a API local
AGENT_API_URL=http://localhost:3000 npm run electron:dev

# Ou só o agente em modo terminal
npm run start:dev
```

Sem `AGENT_API_URL`, o agente usa a API de produção (`https://api.kayran.dev.br`).

## Scripts

| Comando | Descrição |
| --- | --- |
| `npm run electron:dev` | Compila e abre o aplicativo Electron |
| `npm run electron:dist` | Gera o instalador `print-agent-setup.exe` em `build/` |
| `npm run start:dev` | Agente em modo terminal contra a API local |
| `npm test` | Testes (Vitest) |
| `npm run lint` | ESLint |
| `npm run format` | Prettier |

## Testes

Os testes em `tests/` cobrem o cliente da API, o cliente Socket.IO, o processador de trabalhos, a configuração, o início automático, o gerador ESC/POS e os modelos de impressão.
