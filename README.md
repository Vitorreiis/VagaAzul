# 🚙 VagaAzul

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4-green)
![React](https://img.shields.io/badge/React-18-blue)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-336791)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF)

##  Sobre o projeto

O VagaAzul é uma aplicação web desenvolvida no contexto da disciplina de Gestão e Qualidade de Software, com foco no conceito de cidades inteligentes (Smart Cities).

O sistema permite consultar a disponibilidade de vagas de estacionamento em trechos da região de Pituaçu, em Salvador – BA, utilizando um mapa interativo e informações sobre a ocupação de cada local.

O projeto busca aplicar boas práticas de desenvolvimento, organização arquitetural, testes automatizados e integração contínua, garantindo maior confiabilidade e facilidade de manutenção.

> Este projeto possui finalidade acadêmica. Os dados de ocupação são simulados e não representam a disponibilidade real de vagas de estacionamento.
> 

##  Funcionalidades

- Visualização dos trechos em um mapa interativo.
- Listagem dos locais de estacionamento.
- Consulta dos detalhes de cada trecho.
- Exibição da quantidade total de vagas, vagas ocupadas e vagas livres.
- Classificação da disponibilidade por cores.
- Busca por logradouro, bairro ou identificador.
- Filtros por disponibilidade e bairro.
- Simulação de ocupação dos trechos.
- Tratamento de dados inválidos e falhas de comunicação.

##  Tecnologias utilizadas

### Backend

- Java 17
- Spring Boot
- Spring Data JPA
- Hibernate
- PostgreSQL
- Flyway
- Maven

### Frontend

- React
- TypeScript
- Vite
- Tailwind CSS
- Leaflet
- React Leaflet
- OpenStreetMap

### Testes e qualidade

- JUnit
- Mockito
- MockMvc
- H2 Database
- JaCoCo
- Vitest
- React Testing Library
- GitHub Actions

##  Arquitetura

O projeto utiliza uma arquitetura em camadas, separando as responsabilidades da interface, das regras de negócio e do acesso aos dados.

### Backend

- **Controller:** recebe as requisições HTTP e disponibiliza os endpoints da API.
- **Service:** concentra as regras de negócio e o processamento dos dados.
- **Repository:** realiza a comunicação com o banco de dados.
- **Entity:** representa as entidades persistidas no banco.
- **DTO:** define os dados utilizados na comunicação com a API.

### Frontend

- **Components:** componentes visuais e interações com o usuário.
- **Domain:** modelos, validações e regras de negócio.
- **Data:** comunicação com a API e tratamento das respostas.
- **Tests:** validação automatizada dos comportamentos da aplicação.

##  Estrutura do projeto

```text
VagaAzul/
├── .github/
│   └── workflows/
│       ├── backend-tests.yml
│       └── frontend-tests.yml
├── src/
│   ├── main/
│   │   ├── java/br/com/vagaazul/
│   │   └── resources/
│   │       ├── application.properties
│   │       └── db/migration/
│   └── test/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── data/
│   │   ├── domain/
│   │   └── test/
│   ├── .env.example
│   ├── package.json
│   └── vite.config.ts
├── pom.xml
├── mvnw
├── mvnw.cmd
└── README.md
```

##  Banco de dados

O PostgreSQL é utilizado como banco de dados relacional da aplicação.

As principais entidades do sistema são:

- **Bairro:** representa o bairro onde os trechos estão localizados.
- **Trecho:** armazena informações sobre o local, capacidade de estacionamento e coordenadas geográficas.
- **Ocupação simulada:** armazena a quantidade de vagas ocupadas e a data da última atualização.

### Migrações com Flyway

O Flyway é responsável pelo versionamento e pela execução automática das migrações do banco de dados.

| Migração | Responsabilidade |
|----------|------------------|
| V1 | Criação da estrutura das tabelas |
| V2 | Inserção dos dados iniciais |
| V3 | Atualização das coordenadas dos trechos |

Os trechos são cadastrados inicialmente por meio das migrações, pois o cadastro dinâmico de novos locais não faz parte do escopo atual do protótipo.

Não é necessário importar manualmente um banco de dados existente.

##  Como executar o projeto

### Pré-requisitos

Antes de iniciar, é necessário possuir:

- Git
- JDK 17
- Node.js 22 LTS
- npm
- PostgreSQL

### 1. Clonar o repositório

```bash
git clone https://github.com/Vitorreiis/VagaAzul.git
cd VagaAzul
```

### 2. Configurar o banco de dados

Crie um banco de dados PostgreSQL chamado `vagaazul`.

```sql
CREATE DATABASE vagaazul;
```

A configuração padrão utiliza:

| Configuração | Valor |
|--------------|-------|
| Host | localhost |
| Porta | 5432 |
| Banco | vagaazul |
| Usuário padrão | postgres |

As tabelas e os dados iniciais serão criados automaticamente pelo Flyway durante a inicialização do backend.

### 3. Executar o backend

No Windows, utilizando o PowerShell, configure a senha do PostgreSQL:

```powershell
$env:SPRING_DATASOURCE_PASSWORD = [System.Net.NetworkCredential]::new("", (Read-Host "Digite a senha do PostgreSQL" -AsSecureString)).Password
```

Execute a aplicação:

```powershell
.\mvnw.cmd spring-boot:run
```

No Linux ou macOS:

```bash
read -rs -p "Senha do PostgreSQL: " SPRING_DATASOURCE_PASSWORD
export SPRING_DATASOURCE_PASSWORD
./mvnw spring-boot:run
```

O backend estará disponível em:

http://localhost:8080

Para verificar o funcionamento da API:

http://localhost:8080/trechos

### 4. Executar o frontend

Abra outro terminal e acesse a pasta do frontend:

```bash
cd frontend
```

Instale as dependências:

```bash
npm ci
```

Crie o arquivo de configuração de ambiente.

No Windows:

```powershell
Copy-Item .env.example .env
```

No Linux ou macOS:

```bash
cp .env.example .env
```

O arquivo `.env` deverá conter:

```env
VITE_API_URL=http://localhost:8080
```

Inicie o frontend:

```bash
npm run dev
```

Caso o PowerShell bloqueie a execução do npm, utilize `npm.cmd` no lugar de `npm`.

### 5. Acessar a aplicação

Com o backend e o frontend em execução, acesse:

http://localhost:5173

Mantenha os dois terminais abertos durante a utilização do sistema.

## 🔗 Endpoints da API

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/trechos` | Lista todos os trechos |
| GET | `/trechos/{id}` | Consulta um trecho específico |
| POST | `/trechos/simular` | Simula a ocupação de todos os trechos |
| POST | `/trechos/{id}/simular` | Simula a ocupação de um trecho |
| PUT | `/trechos/{id}/ocupacao` | Atualiza a ocupação de um trecho |

## 📋 Regras de negócio

O sistema realiza validações para garantir a consistência das informações apresentadas.

- A capacidade total de um trecho deve ser positiva.
- A quantidade de vagas ocupadas não pode ser negativa.
- A quantidade de vagas ocupadas não pode ultrapassar a capacidade total.
- A quantidade de vagas livres deve corresponder à diferença entre a capacidade total e as vagas ocupadas.
- Os identificadores dos trechos devem ser únicos.
- Coordenadas inválidas ou ausentes impedem a exibição do marcador no mapa.
- Dados de ocupação inválidos são classificados como indisponíveis.
- 

##  Testes automatizados

Os testes automatizados foram desenvolvidos para validar as regras de negócio, o tratamento de exceções, a comunicação com a API e os comportamentos da interface.

### Testes do backend

O backend utiliza JUnit, Mockito e MockMvc para testar os componentes da aplicação.

Os principais cenários incluem:

- Consulta dos trechos cadastrados.
- Validação dos limites de ocupação.
- Simulação individual e coletiva.
- Tratamento de registros inexistentes.
- Tratamento de valores inválidos.
- Validação das respostas dos endpoints.

Para executar os testes no Windows:

```powershell
.\mvnw.cmd clean test "-Dspring.profiles.active=test"
```

No Linux ou macOS:

```bash
./mvnw clean test -Dspring.profiles.active=test
```

O perfil de testes utiliza o banco H2, permitindo a execução dos testes sem depender de uma instância externa do PostgreSQL.

### Testes do frontend

O frontend utiliza Vitest e React Testing Library.

| Arquivo | Responsabilidade |
|---------|------------------|
| `trechos.test.ts` | Validação das regras de negócio |
| `trechosRepository.test.ts` | Comunicação com a API e tratamento de erros |
| `App.test.tsx` | Comportamento da interface e interações |

Para executar os testes:

```bash
cd frontend
npm run test
```

Para executar os testes com relatório de cobertura:

```bash
npm run test:coverage
```

Para verificar a compilação do frontend:

```bash
npm run build
```

## Métricas de qualidade

Os resultados registrados durante o desenvolvimento foram:

| Indicador | Resultado |
|-----------|-----------|
| Testes automatizados do backend | 31 |
| Testes automatizados do frontend | 78 |
| Total de testes automatizados | 109 |
| Cobertura geral de instruções do backend | 84% |
| Cobertura de instruções da camada Service do backend | 92% |
| Cobertura dos arquivos selecionados do frontend | 100% |
| Meta de cobertura das regras críticas | 70% |

A cobertura do backend é calculada pelo JaCoCo, enquanto a cobertura do frontend é calculada pelo Vitest.

Os 100% de cobertura do frontend correspondem aos arquivos selecionados de regras de negócio e comunicação com a API, não à totalidade do código da aplicação.

Os resultados representam uma execução registrada durante o desenvolvimento e podem variar conforme a evolução do código.

### Relatórios de cobertura

Backend:

```text
target/site/jacoco/index.html
```

Frontend:

```text
frontend/coverage/index.html
```

##  Integração contínua (CI)

![Backend](https://github.com/Vitorreiis/VagaAzul/actions/workflows/backend-tests.yml/badge.svg)
![Frontend](https://github.com/Vitorreiis/VagaAzul/actions/workflows/frontend-tests.yml/badge.svg)

O projeto utiliza GitHub Actions para automatizar a execução dos testes do frontend e do backend.

Os workflows são acionados em eventos de push na branch `main` e pull requests direcionados à branch `main`.

### Pipeline do backend

1. Checkout do repositório.
2. Configuração do Java 17.
3. Preparação do ambiente Maven.
4. Execução dos testes automatizados.
5. Verificação da cobertura configurada.

### Pipeline do frontend

1. Checkout do repositório.
2. Configuração do Node.js 22.
3. Instalação das dependências.
4. Execução dos testes automatizados.
5. Geração e verificação da cobertura.
6. Compilação da aplicação.

```mermaid
flowchart TD
    A[Push ou Pull Request] --> B[GitHub Actions]
    B --> C[Pipeline Backend]
    B --> D[Pipeline Frontend]
    C --> E[Testes Maven]
    E --> F[JaCoCo]
    D --> G[Testes Vitest]
    G --> H[Cobertura]
    H --> I[Build]
    F --> J[Resultado do Backend]
    I --> K[Resultado do Frontend]
```

A integração contínua permite identificar falhas durante o desenvolvimento e reduzir o risco de regressões.

##  Qualidade de software

Durante o desenvolvimento, foram aplicadas práticas relacionadas à gestão e à qualidade de software, incluindo:

- Levantamento de requisitos funcionais e não funcionais.
- Planejamento da qualidade.
- Especificação de casos de teste.
- Rastreabilidade entre requisitos e testes.
- Revisão técnica.
- Separação de responsabilidades.
- Injeção de dependências.
- Tratamento de exceções.
- Validação de dados.
- Versionamento com Git.
- Revisão de código por pull requests.
- Integração contínua.
- Monitoramento da cobertura de código.

##  Trabalhos futuros

- Integração com dados reais de estacionamento.
- Autenticação e autorização de administradores.
- Cadastro e gerenciamento de trechos.
- Ampliação da cobertura geográfica.

##  Contexto acadêmico

Projeto desenvolvido para a disciplina de Gestão e Qualidade de Software, aplicando conceitos de cidades inteligentes, engenharia de software, testes automatizados e integração contínua.

---

**VagaAzul — Tecnologia e qualidade de software aplicadas à mobilidade urbana.**
