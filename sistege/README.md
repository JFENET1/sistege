# Sistema de Gestao de Chamados/OS

Sistema web completo de gestao empresarial e agendamento de chamados/servicos.
PWA (Progressive Web App) com bot de IA integrado ao WhatsApp Web.

## Arquitetura (Separada)

```
RENDER.COM (Nuvem)                    SEU PC LINUX (Local)
┌─────────────────────────┐           ┌─────────────────────────┐
│  Backend Node.js        │◄────────►│  Bot WhatsApp           │
│  + Express + Prisma     │   API    │  whatsapp-web.js        │
│  + PostgreSQL           │  REST    │  + OpenAI GPT-4o-mini   │
│  + PWA React            │          │  + Sessao persistente   │
│  + Socket.io            │          │  + Notificacoes         │
└─────────────────────────┘           └─────────────────────────┘
         ▲                                      ▲
         │                                      │
    Navegador (Web/PWA)                  WhatsApp (Celular)
```

## Funcionalidades

- Sistema web completo com login e niveis de acesso (Admin, Tecnico, Operador)
- PWA instalavel no celular com notificacoes push
- Cadastro de clientes e historico
- Chamados/OS com numeracao automatica e status
- Agendamento com calendario visual
- Calculo automatico de KM (ida e volta) com valor
- Bot WhatsApp com IA (OpenAI GPT-4o-mini) para atendimento automatico
- Agendamento via conversa no WhatsApp
- Notificacoes automaticas para admin (33988833198)
- Exportacao de chamados para WhatsApp
- Painel administrativo com controle total
- Deploy no Render + bot local no PC Linux
- Relatorios e exportacao de dados
- Funciona offline (PWA cache)

## Deploy no Render (Backend + Frontend + Banco)

1. Crie uma conta em [render.com](https://render.com)
2. Fork este repositorio no GitHub
3. No Render, clique em **New > Blueprint**
4. Conecte seu repositorio GitHub
5. O Render vai ler o `render.yaml` e criar automaticamente:
   - Web Service (Node.js)
   - PostgreSQL (banco de dados)
6. Configure as variaveis de ambiente no painel:
   - `OPENAI_API_KEY` - Sua chave da OpenAI (para o backend usar IA tambem)
   - `NOTIFICATION_NUMBER` - Numero do admin (33988833198)
   - `EMPLOYEE_ADDRESS` - Endereco da empresa
   - `KM_VALUE` - Valor por KM
7. Clique em **Deploy**

**IMPORTANTE:** O `BOT_ENABLED=false` no Render. O bot roda no seu PC Linux!

## Bot WhatsApp no Linux (PC Local)

### 1. Instale (automatico)
```bash
cd bot-local
chmod +x setup.sh
./setup.sh
```

### 2. Configure o .env
```bash
cp .env.example .env
nano .env
```

Preencha:
```env
BACKEND_URL=https://sistema-gestao-os.onrender.com
OPENAI_API_KEY=sk-sua-chave-aqui
ADMIN_TOKEN=token-jwt-do-admin
NOTIFICATION_NUMBER=33988833198
```

**Como pegar o ADMIN_TOKEN:**
1. Acesse o sistema web no Render
2. Faca login com usuario admin
3. F12 > Application > Local Storage > copie o `token`
4. Cole no .env

### 3. Rode
```bash
npm start
```

Escaneie o QR Code com seu WhatsApp. A sessao fica salva em `./bot_session`.

### 4. Mantenha sempre rodando (PM2)
```bash
sudo npm install -g pm2
npm run pm2
pm2 save
pm2 startup
```

## Rodar Tudo Localmente (Desenvolvimento)

### Requisitos
- Node.js 18+
- PostgreSQL (ou SQLite para testes)

### Backend
```bash
cd backend
cp .env.example .env
npm install
npx prisma generate
npx prisma migrate dev
npm run dev
```

### Frontend
```bash
cd frontend
npm install
npm start
```

### Bot (outro terminal)
```bash
cd bot-local
npm install
npm start
```

Acesse: http://localhost:3000

## Primeiro Acesso

Crie o primeiro usuario admin:
```bash
cd backend
node -e "
const bcrypt = require('bcryptjs');
const { PrismaClient } = require('@prisma/client');
const prisma = new PrismaClient();
async function init() {
  const hash = await bcrypt.hash('admin123', 10);
  await prisma.user.create({
    data: { name: 'Admin', email: 'admin@os.com', password: hash, role: 'admin' }
  });
  console.log('Admin criado: admin@os.com / admin123');
}
init();
"
```

## Variaveis de Ambiente

### Backend (Render)
| Variavel | Descricao |
|----------|-----------|
| DATABASE_URL | URL do PostgreSQL |
| JWT_SECRET | Chave secreta JWT |
| OPENAI_API_KEY | Chave API OpenAI |
| BOT_ENABLED | `false` (bot roda no PC) |
| NOTIFICATION_NUMBER | Numero WhatsApp admin |
| EMPLOYEE_ADDRESS | Endereco da empresa |
| KM_VALUE | Valor por KM |

### Bot Local (PC Linux)
| Variavel | Descricao |
|----------|-----------|
| BACKEND_URL | URL do backend no Render |
| OPENAI_API_KEY | Chave API OpenAI |
| ADMIN_TOKEN | Token JWT valido do admin |
| NOTIFICATION_NUMBER | Numero WhatsApp admin |

## Estrutura

```
/
├── backend/          # API + Banco (Render)
│   ├── src/
│   │   ├── server.js
│   │   ├── controllers/
│   │   ├── routes/
│   │   ├── bot/      # Bot integrado (desativado no Render)
│   │   └── ...
│   └── prisma/
│
├── frontend/         # PWA React (Render)
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   └── ...
│   └── public/
│       ├── manifest.json
│       └── sw.js
│
├── bot-local/        # Bot standalone (SEU PC LINUX)
│   ├── bot.js
│   ├── package.json
│   ├── setup.sh
│   ├── start-bot.sh
│   ├── bot-whatsapp.service
│   └── README.md
│
└── render.yaml       # Configuracao do Render
```

## Comandos do Bot (WhatsApp)

Envie para o bot:
- `/status` - Ver status
- `/relatorio` - Resumo do dia
- `/bloquear [numero]` - Bloquear contato
- `/desbloquear` - Limpar bloqueios

## Licenca

MIT
