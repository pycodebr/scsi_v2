# SCSI — Sistema de Gestão para Corretora de Seguros Inteligente

Plataforma SaaS multi-tenant para corretoras de seguros, com CRM, propostas,
apólices, sinistros, renovações, comissões, dashboard, relatórios e agentes
de IA (LangChain/LangGraph).

## Stack

- Python > 3.13 · Django > 6.0 · PostgreSQL
- Celery · RabbitMQ (broker) · Redis (result backend + cache)
- LangChain > 1.0 · LangGraph · OpenAI GPT-5.5-mini
- ReportLab + PyPDF (relatórios) · WhiteNoise (static)
- Docker Compose (local) · Docker Swarm + Traefik (produção)
- TLS wildcard Let's Encrypt via DNS-01 (Cloudflare)

## Configuração local

1. Criar e ativar `.venv` (Python 3.13+).
2. `pip install -r requirements.txt`
3. Preencher `.env` (ver `.env` na raiz — gitignored).
4. `python manage.py migrate`
5. `python manage.py runserver`

> Documentação completa: `PRD.md` e `docs/` (MKDocs na Sprint 29).
