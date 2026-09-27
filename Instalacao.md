# Instalação

## 1. Gerar a chave do agente

No painel web ([front](https://github.com/GabrielKayran/restaurant-management-front/wiki)): **Configurações › Impressoras › Chave do Agente › Gerar Nova Chave**. A chave tem o formato `pk_xxxxxxxx-xxxx-...`.

## 2. Baixar e instalar

Baixe o `print-agent-setup.exe` da versão mais recente na aba [Releases](https://github.com/GabrielKayran/restaurant-print-agent/releases) e execute. A instalação é de um clique, apenas para o usuário atual, e cria um atalho no menu Iniciar.

## 3. Informar a chave

Na primeira execução, cole a chave gerada no painel. Ela é guardada no **cofre de credenciais do Windows** (via `keytar`), e não em arquivo de texto — só é preciso informar uma vez.

## 4. Pronto

O agente então:

1. detecta as impressoras instaladas no computador;
2. registra essas impressoras na API;
3. fica aguardando pedidos em tempo real;
4. imprime automaticamente cada item na impressora configurada para a sua categoria.

No painel, em **Configurações › Impressoras**, defina qual categoria de produto sai em cada impressora (por exemplo, bebidas no bar e pratos na cozinha).

O agente fica minimizado na **bandeja do sistema**; clique no ícone para abrir a janela de status.
