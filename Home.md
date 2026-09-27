# Restaurant Print Agent

Bem-vindo à wiki do **agente de impressão do GKFood**, a plataforma de gestão de restaurantes desenvolvida como Trabalho de Conclusão de Curso em Sistemas de Informação (FACOM/UFU). No texto do TCC a plataforma é chamada de **RestaurantOS**, nome anterior do produto.

O agente é um aplicativo para Windows instalado no computador do restaurante. Ele se conecta à API, recebe em tempo real os pedidos que precisam ser impressos e os envia às **impressoras térmicas** (comandas da cozinha, tickets de expedição e recibos), sem ação manual da equipe.

| Projeto | Papel | Wiki |
| --- | --- | --- |
| restaurant-management-api | API REST + WebSocket em NestJS | [Wiki da API](https://github.com/GabrielKayran/restaurant-management-api/wiki) |
| restaurant-management-front | Painel e loja pública em Angular | [Wiki do Front](https://github.com/GabrielKayran/restaurant-management-front/wiki) |
| **restaurant-print-agent** (este) | Agente desktop de impressão | você está aqui |

## Por que um agente local?

Um navegador não consegue enviar comandos diretamente para uma impressora USB ou de rede sem abrir a janela de impressão. O agente resolve isso rodando no próprio computador do restaurante: ele enxerga as impressoras instaladas no Windows e envia comandos **ESC/POS** em modo bruto (*raw*), com corte de papel e formatação própria de comanda.

## Stack principal

| Categoria | Tecnologia |
| --- | --- |
| Linguagem | TypeScript (Node.js 20) |
| Aplicativo desktop | Electron (ícone na bandeja do sistema + janela de status) |
| Tempo real | `socket.io-client` |
| Impressão | Comandos ESC/POS próprios + `node-thermal-printer` |
| Credenciais | `keytar` (cofre de credenciais do Windows) |
| Instalador | `electron-builder` (NSIS) |
| Atualização automática | `electron-updater` via GitHub Releases |
| Testes | Vitest |

## Páginas desta wiki

1. [Instalação](Instalacao)
2. [Funcionamento](Funcionamento)
3. [Resiliência](Resiliencia)
4. [Modelos de impressão](Modelos-de-Impressao)
5. [Desenvolvimento](Desenvolvimento)
6. [Releases e atualização](Releases-e-Atualizacao)
