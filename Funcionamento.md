# Funcionamento

## Fluxo de um pedido até a impressora

```mermaid
sequenceDiagram
    participant C as Cliente / Atendente
    participant API as API (NestJS)
    participant AG as Agente de impressão
    participant IMP as Impressora térmica

    AG->>API: POST /agent/printers/register (impressoras detectadas)
    AG->>API: conecta no Socket.IO /printing
    C->>API: cria pedido
    API->>API: gera trabalhos de impressão por impressora/categoria
    API-->>AG: evento print.job.created
    AG->>API: GET /agent/print-jobs/:id
    AG->>AG: monta comandos ESC/POS a partir do modelo
    AG->>IMP: envio bruto (raw)
    AG->>API: PATCH /agent/print-jobs/:id (COMPLETED ou FAILED)
```

## Rotas da API usadas pelo agente

| Rota | Uso |
| --- | --- |
| `POST /agent/printers/register` | Registra as impressoras detectadas |
| `POST /agent/printers/status` | Informa o estado das impressoras (monitor de saúde) |
| `GET /agent/print-jobs/:id` | Busca o conteúdo de um trabalho |
| `GET /agent/print-jobs?status=PENDING&printerId=...` | Busca trabalhos pendentes (reconexão e *polling*) |
| `PATCH /agent/print-jobs/:id` | Marca o trabalho como `COMPLETED` ou `FAILED` |
| `POST /agent/disconnect` | Avisa o desligamento do agente |

Mais sobre o lado servidor: [Tempo real na wiki da API](https://github.com/GabrielKayran/restaurant-management-api/wiki/Tempo-Real).

## Componentes do código

| Arquivo | Responsabilidade |
| --- | --- |
| `src/printer-discovery.ts` | Descobre as impressoras instaladas no Windows |
| `src/socket-client.ts` | Conexão Socket.IO e *polling* de reserva |
| `src/api-client.ts` | Chamadas REST à API |
| `src/job-processor.ts` | Processa cada trabalho, com novas tentativas |
| `src/escpos/builder.ts` | Gera os comandos ESC/POS |
| `src/templates/` | Modelos de comanda, expedição, recibo e página de teste |
| `src/printer-health-monitor.ts` | Verifica as impressoras a cada 30 s |
| `src/config.ts` | Configuração e leitura da chave no cofre de credenciais |
| `src/version-check.ts` | Verifica se há versão nova publicada |
| `electron/` | Processo principal, bandeja, janela e atualização automática |
| `renderer/` | Interface da janela de status |
