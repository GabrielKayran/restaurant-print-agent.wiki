# Resiliência

Uma comanda que não sai trava a cozinha, então o agente foi desenhado para continuar funcionando diante de falhas de rede e de impressora.

| Mecanismo | Como funciona |
| --- | --- |
| **Reconexão automática** | O Socket.IO reconecta sozinho, com espera crescente de até 30 s entre tentativas |
| ***Polling* de reserva** | Se o socket continuar desconectado após 30 s, o agente passa a consultar trabalhos pendentes a cada 10 s |
| **Exclusão mútua** | Socket e *polling* nunca rodam ao mesmo tempo; ao reconectar, o *polling* para |
| **Recuperação de pendentes** | Ao reconectar, busca os trabalhos acumulados durante a queda |
| **Trava por trabalho** | Um conjunto em memória com os IDs em processamento impede imprimir o mesmo trabalho duas vezes |
| **Novas tentativas** | Até 3 tentativas por trabalho, com 5 s de intervalo; depois disso, marca como `FAILED` com o motivo |
| **Monitor de saúde** | A cada 30 s verifica as impressoras e informa o estado à API |
| **À prova de travamento** | Erros são capturados e registrados em log; o agente não fecha por causa de uma falha |
