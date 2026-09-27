# Releases e atualização

## Publicação automática (GitHub Actions)

O fluxo `.github/workflows/release.yml` roda a cada *push* na branch `main`:

1. **Versão**: calcula a próxima versão a partir das mensagens de *commit* (padrão *Conventional Commits*: `feat:` sobe a versão menor, `fix:` a correção) e cria a *tag*. Sem *commit* relevante, nada é publicado.
2. **Build no Windows**: instala dependências, injeta a versão, **roda os testes**, compila o Electron e gera o instalador NSIS.
3. **Release**: publica `print-agent-setup.exe` e `latest.yml` em [Releases](https://github.com/GabrielKayran/restaurant-print-agent/releases).

## Atualização no restaurante

O aplicativo usa `electron-updater`: ao iniciar, consulta a última *release* do GitHub, baixa a nova versão em segundo plano e a instala quando o aplicativo é fechado. O restaurante não precisa reinstalar manualmente.
