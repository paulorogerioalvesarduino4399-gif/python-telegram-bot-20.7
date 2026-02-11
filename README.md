# python-telegram-bot-27# Mini-Bot de Automação Leve

Este bot de Telegram **simula fluxo de automação leve** de forma segura e auditável.

## Funcionalidades
- Comandos básicos:
  - `/start` - iniciar bot
  - `/status` - verificar status do sistema
  - `/tarefa` - executar tarefa automatizada simulada
  - `/ajuda` - listar comandos
- Log de ações do usuário em `logs/bot_log.txt`
- Fluxo seguro: token do bot não versionado

## Como executar
1. Criar um bot no Telegram e pegar o token.
2. Exportar token no ambiente:
   ```bash
   export TELEGRAM_BOT_TOKEN="SEU_TOKEN_AQUI"
