# 🏐 Bot CT LK Futevôlei

Bot de atendimento automático via WhatsApp e Telegram para o CT LK Futevôlei.

## 🚀 Instalação Rápida

```bash
# Clonar repositório
git clone [seu-repo]
cd bot-futevolei

# Instalar dependências
npm install

# Configurar variáveis de ambiente
cp .env.example .env
# Edite o arquivo .env com seus tokens

# Iniciar o bot
npm start
```

## 📋 Funcionalidades

- ✅ Atendimento automático WhatsApp
- ✅ Agendamento de aulas experimentais
- ✅ Enquetes automáticas nos grupos
- ✅ Integração com Telegram para notificações
- ✅ Controle de vagas em tempo real
- ✅ Backup automático de agendamentos

## 🔧 Configuração

1. Configure os tokens no arquivo `.env`
2. Adicione o bot aos grupos do WhatsApp
3. Configure os IDs dos grupos no `.env`
4. Execute `npm start`

## 📱 Comandos

### WhatsApp (Chat Privado)
- `menu` - Menu principal
- `1-9` - Opções do menu

### WhatsApp (Grupos)
- `@bot ajuda` - Lista de comandos
- `@bot enquete recreio` - Criar enquete

### Telegram
- `/add DD/MM HH:mm Nome` - Adicionar agendamento
- `/cancel DD/MM HH:mm Nome` - Cancelar agendamento
- `/status DD/MM` - Ver status do dia

## 📊 Monitoramento

Logs são salvos em:
- `logs/error.log` - Apenas erros
- `logs/combined.log` - Todas as operações

## 🔐 Segurança

- Tokens armazenados em variáveis de ambiente
- Rate limiting para prevenir spam
- Validação de entrada de dados
- Backup automático diário

## 📞 Suporte

CT LK Futevôlei - [contato]