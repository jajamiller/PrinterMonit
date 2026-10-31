# PrinterMonit — Sistema Web de Monitoramento de Impressoras

Sistema web profissional para gerenciamento, monitoramento e controle de impressoras em rede, construído com:

- **Backend**: FastAPI (Python), PostgreSQL, SQLAlchemy (async), Pydantic, pysnmp, JWT + passlib
- **Frontend**: React 18 + TypeScript + Vite
- **Container**: Docker Compose (PostgreSQL + Backend)

## Estrutura

```
savepage/
├── backend/
│   ├── app/
│   │   ├── main.py             # App FastAPI + lifespan (scheduler)
│   │   ├── config.py           # Settings (pydantic-settings)
│   │   ├── database.py         # Async engine/session + Base
│   │   ├── models.py           # ORM: User, Printer, PrinterReading, Alert
│   │   ├── schemas.py          # Pydantic schemas
│   │   ├── deps.py             # Dep: get_db, get_current_user
│   │   ├── security.py         # hash_password, create_access_token
│   │   ├── services/
│   │   │   ├── snmp_service.py # Ler contadores/testar conexão SNMP
│   │   │   └── monitor_service.py # Monitor periódico de impressoras
│   │   ├── tasks/
│   │   │   └── scheduler.py    # Tarefa periódica de polling SNMP
│   │   └── routers/
│   │       ├── auth.py         # Register, Login, Me
│   │       ├── printers.py     # CRUD, Test, Readings, Dashboard summary
│   │       ├── reports.py      # Consumo + export CSV
│   │       └── users.py        # Listagem de usuários
│   ├── alembic.ini             # Alembic config
│   ├── alembic/env.py          # Alembic migrations
│   ├── requirements.txt
│   ├── .env
│   ├── .env.example
│   ├── Dockerfile
│   └── docker-compose.yml
└── frontend/
    ├── package.json
    ├── vite.config.ts
    ├── tsconfig.json
    └── src/
        ├── main.tsx            # App entry + AuthProvider
        ├── router.tsx          # Rotas do app
        ├── types/index.ts      # Interfaces TypeScript
        ├── services/api.ts     # Axios instance + auth helpers
        ├── services/auth.tsx   # Auth context (login/logout/user)
        ├── components/Layout.tsx
        ├── pages/Login.tsx
        └── pages/Dashboard.tsx
```

## Começando rapidamente

### 1. Backend (Docker)

```bash
cd backend

# Copie as variáveis de ambiente
cp .env.example .env
# (opcional) edite .env com seus dados

# Suba PostgreSQL + Backend
docker-compose up --build -d

# A API fica em: http://localhost:8002
# Documentação automática: http://localhost:8000/docs
# Swagger UI: http://localhost:8000/redoc
```

### 2. Executar migrations (Alembic)

```bash
cd backend
pip install -r requirements.txt
alembic upgrade head
```

### 3. Frontend

```bash
cd frontend
npm install
npm run dev   # http://localhost:5173
```

O Vite proxy encaminha `/api` para `http://localhost:8000`.

## SNMP — Validação com impressoras reais

O backend possui um serviço SNMP em `backend/app/services/snmp_service.py` que:

1. **`test_printer_connection(ip, community, port)`** — testa conectividade e lê o contador de páginas.
2. **`read_printer_counters(...)`** — tenta OIDs padrão de contadores (MIB genérico, IEEE, Xerox).

Endpoint de teste na API:

```
POST /api/printers/{id}/test
```

Retorna se a impressora está online e o total de páginas impressas.

### Exemplo com curl

```bash
# Login para obter token
curl -X POST http://localhost:8000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@exemplo.com","password":"senha123"}'

# Cadastrar impressora
curl -X POST http://localhost:8000/api/printers \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <TOKEN>" \
  -d '{
    "name": "Impressora Setor 1",
    "ip_address": "192.168.1.50",
    "snmp_community": "public",
    "sector": "Administrativo"
  }'

# Testar conexão SNMP
curl -X POST http://localhost:8000/api/printers/<ID>/test \
  -H "Authorization: Bearer <TOKEN>"
```

> **Importante**: as impressoras alvo devem ter SNMP habilitado e permitir queries na comunidade configurada (porta UDP 161). O firewall da rede deve permitir conexões entre o servidor e as impressoras.

## Endpoints principais

### Autenticação
- `POST /api/auth/register` — cadastro de usuário
- `POST /api/auth/login` — login, retorna JWT
- `GET /api/auth/me` — usuário autenticado

### Impressoras
- `GET /api/printers` — listar (filtros `sector`, `status`, `page`, `size`)
- `POST /api/printers` — cadastrar impressora
- `GET /api/printers/{id}` — detalhes
- `PUT /api/printers/{id}` — atualizar
- `DELETE /api/printers/{id}` — excluir
- `POST /api/printers/{id}/test` — testar conectividade SNMP
- `GET /api/printers/{id}/readings` — histórico de leituras
- `GET /api/printers/dashboard/summary` — resumo do dashboard

### Relatórios
- `POST /api/reports/consumption` — consumo por período/impressora/setor
- `GET /api/reports/export/csv` — exportar leituras em CSV

## Próximas etapas (conforme o Prompt Mestre)

O prompt original define 3 etapas:

1. **MVP** (implementado acima): login, cadastro de impressoras, comunicação SNMP, leitura manual + automática, histórico, dashboard, relatórios CSV e tratamento de erros.
2. **Monitoramento avançado**: estado online/offline, alertas de indisponibilidade, níveis de toner/tinta, erros operacionais, painel de incidentes.
3. **Gestão patrimonial**: departamentos, setores, responsáveis, fabricantes/modelos, situação patrimonial.

## Requisitos de rede para impressoras reais

- Porta **UDP 161** aberta entre o servidor e cada impressora
- Comunidade SNMP configurada (padrão: `public`, alterável por impressora)
- Suporte SNMP na impressora e contador de páginas exposto via MIB

## Licença

Uso interno / corporativo.