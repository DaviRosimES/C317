# Observatório do Turismo de Santa Rita do Sapucaí

Plataforma que reúne em um só lugar os indicadores de Santa Rita do Sapucaí (MG), antes espalhados em
planilhas e relatórios. Tem um **portal público** para consultar os dados e uma **área administrativa** para
a equipe da Prefeitura cadastrar, revisar e publicar indicadores, dados e relatórios.

Projeto da disciplina C317 (Inatel).

## Funcionalidades

**Portal público**

- **Início:** apresentação do Observatório, origem dos dados e os seis setores (Dados gerais, Turismo,
  Economia criativa, Eventos, Pesquisa e inovação e Vale da Eletrônica).
- **Indicadores:** filtros gerais por Setor e Ano/Período; cada indicador abre com gráfico, tabela
  equivalente, unidade, fonte, referência e notas, além de recortes por fonte, classificação e categoria.
  Os filtros ficam na URL, então o link pode ser compartilhado.
- **Relatórios:** relatórios publicados do Observatório, com download do PDF ou link externo.
- **Contribua** e **Sobre:** canais de envio de dados e explicação de como ler as informações.

**Área administrativa** (`/admin`, com login)

- **Indicadores:** definição de cada indicador (unidade, setores, tipos de referência, classificações) e
  cadastro de fontes, classificações e categorias.
- **Dados do indicador:** cadastro em rascunho, publicação, correção, bloqueio de divulgação com motivo,
  arquivamento e restauração. Publicar ou corrigir atualiza o portal na hora.
- **Relatórios:** envio de PDF, publicação, troca de arquivo, arquivamento e restauração.

## Tecnologias

| Parte | Tecnologias |
| --- | --- |
| Portal (`frontend/`) | React 19, TypeScript, Vite, TanStack Router e Query, Tailwind CSS, Radix UI, Recharts |
| API (`backend/`) | Python, FastAPI, Pydantic, SQLAlchemy Core, Alembic, autenticação JWT |
| Banco | PostgreSQL 17 em Docker |

## Estrutura do repositório

```text
C317/
├── backend/            API FastAPI
│   ├── app/            rotas, regras de negócio, acesso ao banco e schemas
│   ├── alembic/        migrações do banco
│   ├── dados/m7/       pacote de dados: 61 indicadores e 303 dados municipais
│   └── scripts/        carga dos dados, relatórios e criação do administrador
├── frontend/           portal público e área administrativa (React)
├── docs/               requisitos, modelo de dados e contratos da API
├── compose.yaml        banco PostgreSQL para desenvolvimento
└── .env.example        modelo das variáveis de ambiente
```

## Como executar

### Ferramentas necessárias

| Ferramenta | Versão | Para quê |
| --- | --- | --- |
| [Git](https://git-scm.com/) | recente | Clonar o repositório |
| [Docker Desktop](https://www.docker.com/products/docker-desktop/) | com Docker Compose | Rodar o PostgreSQL |
| [Python](https://www.python.org/downloads/) | 3.12 ou mais recente (o CI usa 3.14) | Rodar a API |
| [Node.js](https://nodejs.org/) | 24 | Rodar o portal |
| [pnpm](https://pnpm.io/installation) | 11 (`npm install -g pnpm`) | Instalar as dependências do portal |

Os comandos abaixo são para Linux/macOS (bash). No Windows, use as alternativas em
[Comandos no Windows](#comandos-no-windows).

### 1. Clonar e configurar

```bash
git clone https://github.com/DaviRosimES/C317.git
cd C317
cp .env.example .env
cp frontend/.env.example frontend/.env
```

Antes de seguir, edite os dois arquivos:

- No `.env`, troque `AUTH_SECRET_KEY` por um segredo próprio. Para gerar um:
  `python -c "import secrets; print(secrets.token_urlsafe(48))"`.
- No `frontend/.env`, use `VITE_API_MOCKS=false` para o portal usar a API real.

### 2. Subir o banco

Com o Docker Desktop aberto:

```bash
docker compose up -d db
```

### 3. Preparar e iniciar a API

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt

cd backend
alembic upgrade head                                  # cria as tabelas
python -m scripts.carregar_m7 --aplicar               # carrega indicadores e dados
python -m scripts.carregar_relatorios --aplicar       # carrega os relatórios do Observatório
python -m scripts.criar_admin --email admin@c317.local --nome "Administrador"   # pede a senha
python -m uvicorn app.main:app --reload
```

A API fica em <http://localhost:8000> e a documentação interativa em <http://localhost:8000/docs>.

### 4. Iniciar o portal

Em outro terminal, na raiz do repositório:

```bash
pnpm --dir frontend install
pnpm --dir frontend dev
```

O portal abre em <http://localhost:5173> e a área administrativa em <http://localhost:5173/admin/login>.

### 5. Publicar os dados

A carga entra em **rascunho**: nada aparece no portal até ser publicado. Entre na área administrativa com
o e-mail e a senha criados no passo 3, abra **Dados do indicador** e publique os dados que devem aparecer
na consulta. Um indicador surge no portal quando tem ao menos um dado publicado.

### Comandos no Windows

No PowerShell, os passos que mudam são estes:

```powershell
Copy-Item .env.example .env
Copy-Item frontend\.env.example frontend\.env
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r backend\requirements.txt
```

Se o PowerShell bloquear a ativação do ambiente, rode antes
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`. Os demais comandos são iguais.

### Problemas comuns

| Sintoma | Solução |
| --- | --- |
| Porta 5432 já em uso | Troque `POSTGRES_PORT` no `.env` (por exemplo, `5433`) e suba o banco de novo |
| Portal não carrega dados da API | Confira se a API está rodando e se `CORS_ORIGINS` no `.env` inclui `http://localhost:5173` |
| Portal mostra dados que não estão no banco | `VITE_API_MOCKS` está `true` no `frontend/.env`; troque para `false` e reinicie o `pnpm dev` |
| Consulta pública vazia | Os dados ainda estão em rascunho; publique-os pela área administrativa |

Para parar o banco sem apagar os dados, use `docker compose down`. O comando `docker compose down -v`
também apaga o volume com os dados.

## Testes

```bash
cd backend && python -m pytest -q    # API (com o banco rodando e migrado)
pnpm --dir frontend build            # portal: verificação de tipos e build
```

## Documentação

- [Visão geral da documentação](docs/m7/README.md): estrutura e dicionário, dados e integração, fluxos de uso.
- [Backend](backend/README.md): rotas, migrações, cargas e regras da API.
- Contratos da API: [definições](docs/m7/contrato-api-definicoes.md),
  [dados e consulta](docs/m7/contrato-api-dados-e-consulta.md) e
  [relatórios](docs/m7/contrato-api-relatorios.md).
- [Requisitos originais](docs/requisitos-entrega.md) e [modelo de dados](docs/modelo-dados.md).
- Histórico da Milestone 6: [requisitos](docs/m6/requisitos-e-contrato.md) e
  [carga dos dados](docs/m6/carga-dos-dados.md).

## Equipe

Davi Rosim · Gustavo Gago · João Gabriel Costa · Vitor Gonzaga
