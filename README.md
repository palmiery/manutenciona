<div align="center">

<!-- Badges centralizadas e limpas -->
<p>
  <img src="https://img.shields.io/badge/Angular-22-red?style=flat-square&logo=angular&logoColor=white" alt="Angular" height="28">
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" height="28">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" height="28">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" height="28">
</p>

# Projeto Manutenciona

[![CI](https://github.com/palmiery/manutenciona/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/palmiery/manutenciona/actions/workflows/ci.yml)
[![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue.svg)](LICENSE)

> Sistema centralizado para acompanhamento, priorização e gestão de solicitações de manutenção em salas e equipamentos.

</div>

---

## Visão do Produto

- **Para** gestores operacionais e equipes de manutenção predial/acadêmica
- **Que** enfrentam desorganização, lentidão e falta de rastreabilidade no atendimento de falhas em infraestruturas e equipamentos
- **O Manutenciona** é um sistema web de gestão e acompanhamento de chamados de manutenção
- **Que** centraliza solicitações, prioriza atendimentos e oferece acompanhamento de status em tempo real
- **Diferente de** controles manuais por planilhas, e-mails ou mensagens informais
- **Nosso produto** oferece um dashboard intuitivo categorizado por status, integrado ao cadastro de salas/equipamentos e abertura simplificada de chamados.

---

## Equipe & Processo

- **Disciplina:** DIM0510 — Processos de Software
- **Coorte:** 2026.2
- **Integração:** Projeto independente (sem integração com Web II ou Sistemas Móveis)
- **Quadro de Tarefas (Kanban):** [GitHub Projects #10](https://github.com/users/palmiery/projects/10)
- **Documentação Completa da Proposta:** [docs/proposta.md](docs/proposta.md)
- **Vídeos das sprints:** [Sprint 0](https://drive.google.com/file/d/1xyWuTEPhsBFx8A9Q8vdMAbQfeu0ffisO/view?usp=sharing) · [Sprint 1](https://drive.google.com/file/d/1PpU1KvrZdvxzb_to7XDu38sT94b7hbza/view?usp=drive_link) · **[Sprint 2 (final)](https://drive.google.com/file/d/1jSUdhsi8Zq2yp75klsKtgAdV9Bj3cVb8/view?usp=drivesdk)**

### Sprint 2 (entrega final) — onde está cada coisa

| Critério | Evidência |
| :--- | :--- |
| Pipeline de CI | [`.github/workflows/ci.yml`](.github/workflows/ci.yml) — lint, build e testes em todo push e PR · [execuções](https://github.com/palmiery/manutenciona/actions) |
| Proteção da `master` | [`docs/protecao-de-branch.md`](docs/protecao-de-branch.md) — regras e o PR bloqueado por teste quebrado |
| Containerização | [`docker-compose.yml`](docker-compose.yml) + `backend/Dockerfile` + `frontend/Dockerfile` |
| Métricas DORA | [`docs/metricas-02.md`](docs/metricas-02.md) |
| Mapeamento de Fluxo de Valor | [`docs/fluxo-de-valor.md`](docs/fluxo-de-valor.md) |
| Retrospectiva final | [`docs/retrospectiva-02.md`](docs/retrospectiva-02.md) · uso de IA em [`docs/uso-de-ia.md`](docs/uso-de-ia.md) |
| Licença | [MIT](LICENSE) |

### Integrantes da Equipe

| Nome do Integrante | Matrícula | Usuário GitHub | Papel no Scrum |
| :--- | :---: | :---: | :--- |
| **Allyson Carmo** | 20260001535 | [@AllysonGustavo1](https://github.com/AllysonGustavo1) | Product Owner / Developer |
| **Allane Emanoelle** | 20230046474 | [@AllaneE](https://github.com/AllaneE) | Scrum Master / Developer |
| **Renato Campos** | 20250050779 | [@palmiery](https://github.com/palmiery) | Tech Lead / Developer |

---

## Estrutura do Projeto

<details>
<summary><strong>Clique para expandir a árvore de diretórios do projeto</strong></summary>

```text
palmiery-manutenciona/
├── README.md
├── docker-compose.yml
├── LICENSE
├── backend/
│   ├── mvnw
│   ├── mvnw.cmd
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/
│       │   │   └── com/
│       │   │       └── manutenciona/
│       │   │           └── api/
│       │   │               ├── ManutencionaApiApplication.java
│       │   │               ├── config/
│       │   │               │   └── CorsConfig.java
│       │   │               ├── controller/
│       │   │               │   ├── EquipamentoController.java
│       │   │               │   ├── SalaController.java
│       │   │               │   └── SolicitacaoController.java
│       │   │               ├── dto/
│       │   │               │   ├── DashboardStatsDTO.java
│       │   │               │   ├── EquipamentoCreateDTO.java
│       │   │               │   ├── EquipamentoDTO.java
│       │   │               │   ├── SalaCreateDTO.java
│       │   │               │   ├── SalaDTO.java
│       │   │               │   ├── SolicitacaoCreateDTO.java
│       │   │               │   ├── SolicitacaoDTO.java
│       │   │               │   └── SolicitacaoStatusDTO.java
│       │   │               ├── enums/
│       │   │               │   ├── PrioridadeSolicitacao.java
│       │   │               │   └── StatusSolicitacao.java
│       │   │               ├── model/
│       │   │               │   ├── Equipamento.java
│       │   │               │   ├── Sala.java
│       │   │               │   └── Solicitacao.java
│       │   │               ├── repository/
│       │   │               │   ├── EquipamentoRepository.java
│       │   │               │   ├── SalaRepository.java
│       │   │               │   └── SolicitacaoRepository.java
│       │   │               └── service/
│       │   │                   ├── EquipamentoService.java
│       │   │                   ├── SalaService.java
│       │   │                   └── SolicitacaoService.java
│       │   └── resources/
│       │       └── application.properties
│       └── test/
│           └── java/
│               └── com/
│                   └── manutenciona/
│                       └── api/
│                           └── ManutencionaApiApplicationTests.java
├── docs/
│   ├── proposta.md
│   └── retrospectiva-01.md
└── frontend/
    ├── angular.json
    ├── package.json
    ├── tsconfig.app.json
    ├── tsconfig.json
    ├── tsconfig.spec.json
    ├── .editorconfig
    ├── .postcssrc.json
    ├── .prettierrc
    └── src/
        ├── index.html
        ├── main.ts
        ├── styles.css
        └── app/
            ├── app.config.ts
            ├── app.css
            ├── app.html
            ├── app.routes.ts
            ├── app.spec.ts
            ├── app.ts
            ├── configuracoes/
            │   ├── configuracoes.routes.ts
            │   ├── configuracoes-layout/
            │   │   ├── configuracoes-layout.component.html
            │   │   └── configuracoes-layout.component.ts
            │   ├── equipamentos/
            │   │   ├── equipamentos.component.html
            │   │   └── equipamentos.component.ts
            │   └── salas/
            │       ├── salas.component.html
            │       └── salas.component.ts
            ├── core/
            │   ├── models/
            │   │   ├── equipamento.model.ts
            │   │   ├── sala.model.ts
            │   │   └── solicitacao.model.ts
            │   └── services/
            │       ├── equipamento.service.ts
            │       ├── sala.service.ts
            │       └── solicitacao.service.ts
            ├── dashboard/
            │   ├── dashboard.routes.ts
            │   ├── dashboard-layout/
            │   │   ├── dashboard-layout.component.html
            │   │   └── dashboard-layout.component.ts
            │   └── home/
            │       ├── home.component.html
            │       └── home.component.ts
            ├── public/
            │   └── nova-solicitacao/
            │       ├── nova-solicitacao.component.html
            │       └── nova-solicitacao.component.ts
            └── shared/
                └── components/
                    ├── badge-status/
                    │   └── badge-status.component.ts
                    └── sidebar/
                        ├── sidebar.component.css
                        ├── sidebar.component.html
                        └── sidebar.component.ts
```

</details>

---

## Como Executar

### Opção recomendada: Docker (≈ 5 minutos)

#### 1. Pré-requisitos
- [Docker](https://docs.docker.com/get-docker/) e **Docker Compose** instalados (Docker Desktop no Windows/macOS; Docker Engine + plugin `docker compose` no Linux). Não é necessário instalar Java, Node ou PostgreSQL localmente.
- Portas **`4200`**, **`8080`** e **`5432`** livres na máquina.

> **Atenção:** Se você tiver um PostgreSQL rodando localmente na porta `5432`, pare-o antes (`sudo systemctl stop postgresql` no Linux) para evitar conflito de porta com o container `manutenciona-db`.

#### 2. Clone e acesse o diretório do projeto
```bash
git clone https://github.com/palmiery/manutenciona.git
cd manutenciona
```

#### 3. Construa as imagens e suba os containers
```bash
# Modo interativo (exibe os logs no terminal)
docker compose up --build

# Ou em segundo plano (recomendado)
docker compose up -d --build
```

O Docker Compose inicia os 3 serviços na ordem correta, aguardando cada *healthcheck*:
1. **`postgres` (`manutenciona-db`)**: imagem `postgres:16-alpine` na porta `5432`, com base `manutenciona` e volume persistente `postgres_data`.
2. **`backend` (`manutenciona-api`)**: build Maven/Java 21 na porta `8080`, aguardando o `postgres` ficar `healthy`.
3. **`frontend` (`manutenciona-web`)**: build Angular + Nginx na porta `4200`, aguardando o `backend` ficar `healthy`.

*(O primeiro build pode levar alguns minutos para baixar as imagens e dependências Maven/npm.)*

#### 4. Verifique o status e os logs
```bash
# Conferir se os 3 containers estão ativos e saudáveis
docker compose ps

# Acompanhar logs em tempo real (ou filtre por serviço: backend, frontend, postgres)
docker compose logs -f
```

#### 5. Acesse a aplicação

Quando os serviços estiverem saudáveis:

| Serviço | Endereço / Acesso |
| :--- | :--- |
| **Frontend (Sistema Web)** | http://localhost:4200 |
| **Backend (API REST)** | http://localhost:8080/api/salas |
| **Healthcheck da API** | http://localhost:8080/actuator/health |
| **PostgreSQL** | `localhost:5432` · usuário `postgres` · senha `postgres` · base `manutenciona` |

**O que esperar:** o sistema abre no **Dashboard** com os contadores zerados. Para testar o fluxo completo do MVP:
1. Em **Configurações → Salas**, cadastre uma sala; em **Configurações → Equipamentos**, cadastre um equipamento nessa sala.
2. Em **Nova Solicitação**, abra um chamado (descrição com no mínimo 10 caracteres).
3. Volte ao **Dashboard**: o chamado aparece como *Pendente*; altere status e prioridade direto na lista e filtre por status e sala.

4. Para parar: `Ctrl+C` e `docker compose down` (acrescente `-v` para apagar também os dados do banco).

> As portas 4200, 8080 e 5432 precisam estar livres. Se você já tem um PostgreSQL local na 5432, pare-o antes.

### Rodando os testes e o lint (como no CI)

```bash
# backend (JDK 21 + Maven; os testes de integração precisam do Postgres: docker compose up -d postgres)
cd backend && mvn checkstyle:check && mvn verify

# frontend (Node 22)
cd frontend && npm ci && npm run lint && npm run test:ci && npm run build
```


---

## Desenvolvimento local sem Docker


### 1. Pré-requisitos
- **Node.js** (v20+) e **npm**
- **Java JDK** (v21+) e **Maven**
- **PostgreSQL** rodando na porta 5432 com banco criado:

#### 1.1. Configuração do Banco de Dados PostgreSQL (Recomendação inicial)

A aplicação está configurada no arquivo `application.properties` com os seguintes dados:

- **Usuário**: postgres 

- **Senha**: postgres 

- **Banco de Dados**: manutenciona 

**1.2. Instale e inicie o serviço do PostgreSQL Nativo**: 

```bash
sudo apt install postgresql postgresql-contrib
```

```bash
sudo systemctl start postgresql
```

**1.3. Acesse o console do PostgreSQL**: 

```bash
sudo -u postgres psql
```


**1.4. Defina a senha do usuário postgres e crie a base de dados do projeto**: 

```sql
ALTER USER postgres WITH PASSWORD 'postgres';
 ```

  ```sql
  CREATE DATABASE manutenciona;
  ```

**1.5 Outra opção é usar PostgreSQL via Docker Compose**

```bash
docker compose up -d 
```

---

### 2. Backend (Spring Boot)

Entre na pasta `backend/` e execute:

```bash
cd backend
./mvnw spring-boot:run
```
ou

```bash
mvn spring-boot:run
```

> A API estará disponível em: `http://localhost:8080`

---

### 3. Frontend (Angular)

Em outro terminal, entre na pasta `frontend/` e execute:
```bash
cd frontend
npm install
npm start
```
> O sistema estará acessível em: `http://localhost:4200`
