# Modelos de impressão

Os modelos ficam em `src/templates/` e geram comandos ESC/POS por meio de `src/escpos/builder.ts`.

| Modelo | Arquivo | Para quê |
| --- | --- | --- |
| Comanda de cozinha | `kitchen-ticket.ts` | Itens a preparar, com variações e observações, separados pela impressora da categoria |
| Ticket de expedição | `expedition-ticket.ts` | Conferência e saída do pedido (retirada/entrega) |
| Recibo | `receipt.ts` | Comprovante para o cliente, com valores |
| Página de teste | `test-page.ts` | Teste de impressora disparado pelo painel |
| Utilitários | `format-utils.ts` | Alinhamento, quebra de linha e formatação de valores |

Cada modelo tem testes em `tests/templates/`, e o gerador ESC/POS em `tests/escpos/`.
