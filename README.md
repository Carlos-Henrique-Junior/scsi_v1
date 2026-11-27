# SCSI — Sistema de Gestão para Corretora de Seguros

Sistema de gestão para corretora de seguros, escrito em Django. O repositório contém a
aplicação completa, o documento de produto que serve de fonte única de verdade
(`PRD.md`) e a documentação técnica em `docs/`.

## Stack

- Python 3.13 e Django 6
- PostgreSQL
- Celery com RabbitMQ
- LangChain e LangGraph para os agentes de IA
- Docker e Docker Compose

A stack está declarada no `PRD.md`; este README não acrescenta nada a ela.

## Estrutura

```
scsi_v1/
├── PRD.md                 # fonte única de verdade do produto
├── docs/                  # arquitetura, modelo de domínio, deploy, env vars, backup
├── manage.py
├── Dockerfile
├── docker-compose.yml
├── accounts/              # usuários, papéis e corretoras
├── ai_agents/             # agentes de IA
├── base/                  # modelos e utilitários compartilhados
├── claims/                # sinistros
├── clients/               # clientes
├── commissions/           # comissões
├── core/                  # regras centrais
├── crm/                   # relacionamento
├── dashboard/             # painéis
├── design_system/         # componentes de interface
├── documents/             # documentos e anexos
├── insurance/             # apólices
├── insurers/              # seguradoras
├── monitoring/            # observabilidade de aplicação
├── notifications/         # avisos e mensageria
├── partners/              # parceiros
├── reports/               # relatórios
└── scripts/               # rotinas auxiliares
```

Cada pasta de aplicação segue o padrão do Django: `models.py`, `views.py`, `forms.py`,
`admin.py`, `urls.py`, `migrations/` e `tests.py`.

## Como rodar

Com Docker Compose:

```bash
cp .env.example .env      # preencha as variáveis
docker compose up --build
```

Sem Docker:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Documentação

| Arquivo | Conteúdo |
|---|---|
| `PRD.md` | produto, escopo, personas, jornadas, arquitetura e critérios de aceite |
| `docs/architecture.md` | arquitetura da aplicação |
| `docs/domain-model.md` | modelo de domínio |
| `docs/ai-agents.md` | agentes de IA |
| `docs/celery-tasks.md` | tarefas assíncronas |
| `docs/env-vars.md` | variáveis de ambiente |
| `docs/deploy.md` | deploy |
| `docs/backup.md` | backup |

## Testes

Os testes ficam em `tests.py` dentro de cada aplicação, com 15 arquivos de teste no
repositório. Execute com:

```bash
python manage.py test
```
