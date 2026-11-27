# Certificadora de Competência Identitária
# CyberAcademy

Plataforma web de aprendizagem colaborativa voltada para o ensino e a capacitação técnica em **Segurança da Informação**, desenvolvida em parceria com o projeto de extensão **CyberGuard** da Universidade Tecnológica Federal do Paraná (UTFPR — Campus Cornélio Procópio).

O sistema estrutura-se em dois ecossistemas complementares para equilibrar a disseminação do conhecimento técnico com a segurança operacional:

* **Ambiente de Ensino:** Repositório estruturado de módulos, vídeos, slides, documentos e estudos de caso, gerido exclusivamente por administradores para assegurar a qualidade metodológica do conteúdo.

* **Ambiente de Discussão:** Fórum colaborativo auditado por regras locais, análise opcional por inteligência artificial (Google Gemini) e fila de moderação humana.

---

## Sumário

1. [Funcionalidades](#funcionalidades)

2. [Arquitetura e Tecnologias](#arquitetura-e-tecnologias)

3. [Pré-requisitos](#pr%C3%A9-requisitos)

4. [Instruções de Execução](#instru%C3%A7%C3%B5es-de-execu%C3%A7%C3%A3o)

   * [Banco de Dados](#1-banco-de-dados)

   * [Back-end (API REST)](#2-back-end-api-rest)

   * [Front-end (Cliente Web)](#3-front-end-cliente-web)

   * [Configuração da Moderação por IA (Opcional)](#4-configura%C3%A7%C3%A3o-da-modera%C3%A7%C3%A3o-por-ia-opcional)

5. [Credenciais de Acesso Padrão](#credenciais-de-acesso-padr%C3%A3o)

6. [Integrantes](#integrantes)

---

## Funcionalidades

### Contas e Controle de Acesso

* **Cadastro e Autenticação:** Criação de contas de estudantes com validação de e-mail e exigência de senha com no mínimo 8 caracteres. Autenticação de sessão e requisições via JSON Web Token (JWT).

* **Autorização por Perfil:** Segregação de permissões entre **Estudante** e **Administrador**, restringindo o acesso às rotas administrativas.

### Ensino e Materiais

* **Módulos de Aprendizagem:** Exibição das trilhas disponíveis para usuários autenticados, apresentando título, descrição e quantitativo de materiais associados.

* **Biblioteca de Materiais:** Acesso direto por URL a conteúdos classificados nos formatos de vídeo, slides e documentos.

* **Gestão de Conteúdo:** Criação, edição e exclusão de módulos e materiais por administradores através da API REST.

### Fórum de Discussões

* **Tópicos e Respostas:** Listagem de discussões com identificação de autor, data e contagem de respostas, permitindo a criação de novos tópicos e interações por usuários autenticados.

* **Controle de Visibilidade:** Publicações pendentes de revisão recebem o rótulo *"Em análise"* e permanecem visíveis apenas para o respectivo autor e para administradores.

### Moderação de Conteúdo em Etapas

Antes da publicação definitiva, tópicos e respostas são submetidos a um fluxo sequencial de verificação:

1. **Regras Locais (`moderationRules.js`):** Detecção automatizada de spam, credenciais expostas, links suspeitos, dados pessoais (CPF, números de cartão, telefones) e comandos potencialmente perigosos.

2. **Análise por Inteligência Artificial (`aiModerationService.js`):** Integração opcional com a API do Google Gemini configurada para o contexto educacional de cibersegurança. Caso a chave não esteja definida, o sistema opera exclusivamente com as regras locais.

3. **Revisão Manual:** Conteúdos sinalizados como suspeitos ou sem parecer conclusivo são encaminhados para a fila de análise administrativa, sendo classificados posteriormente como `Aprovados`, `Pendentes` ou `Bloqueados`.

### Submissões da Comunidade (API)

* Disponibilização de endpoints para submissão de links de materiais vinculados a tópicos, consulta de registros próprios ou aprovados e edição de itens enquanto permanecerem no estado `PENDING`. A aprovação ou rejeição (`APPROVED` / `REJECTED`) é realizada por administradores via API.

---

## Arquitetura e Tecnologias

O sistema adota uma arquitetura cliente-servidor desacoplada:

### Front-end (`/frontend`)

* **Next.js (App Router) e React:** Estruturação das páginas, roteamento e construção de interfaces.

* **TypeScript:** Tipagem estática com o modo `strict` habilitado.

* **Tailwind CSS e PostCSS:** Estilização utilitária e compilação de estilos.

* **ESLint:** Análise estática de código conforme as diretrizes do Next.js.

### Back-end (`/backend`)

* **Node.js e Express:** API REST estruturada em camadas (*Routes*, *Middlewares*, *Controllers*, *Services* e *Repositories*).

* **Prisma ORM:** Modelagem de dados, geração do cliente e gerenciamento de *migrations*.

* **Swagger:** Documentação interativa dos endpoints da API.

* **Google Gemini API:** Serviço opcional de moderação contextual.

### Banco de Dados e Infraestrutura

* **MySQL:** Sistema gerenciador de banco de dados relacional.

* **Docker e Docker Compose:** Orquestração do contêiner MySQL com persistência de dados por meio do volume `db_data`.

---

## Pré-requisitos

Para executar o ambiente localmente, é necessário possuir instalado:

* [Node.js](https://nodejs.org/) (versão 20 ou superior)

* [Docker](https://www.docker.com/) e Docker Compose *(opcional caso opte por utilizar uma instalação local do MySQL)*

---

## Instruções de Execução

Clone o repositório e acesse o diretório raiz do projeto:

```
git clone https://github.com/tkaoribruna/Certificadora-Identitaria.git
cd Certificadora-Identitaria

```

### 1. Banco de Dados

Na raiz do projeto, inicialize o contêiner do MySQL:

```
docker compose up -d

```

O comando disponibilizará uma instância do MySQL na porta `3306` com o banco de dados `cyberacademy` (usuário `cyber`, senha `cyber123`). Caso não utilize Docker, configure o banco manualmente e ajuste a variável `DATABASE_URL` no arquivo `backend/.env`.

### 2. Back-end (API REST)

Acesse o diretório `backend/`, instale as dependências, execute as *migrations*, popule os dados iniciais e inicie o servidor:

```
cd backend
npm install
npm run prisma:generate   # Gera o Prisma Client
npm run prisma:migrate    # Cria e atualiza as tabelas no banco de dados
npm run seed              # Popula usuários iniciais e registros de exemplo
npm run dev               # Inicia o servidor em ambiente de desenvolvimento

```

* **Endpoint base da API:** `http://localhost:3001`

* **Documentação Swagger:** `http://localhost:3001/api-docs`

* **Configuração de ambiente:** O arquivo `backend/.env` encontra-se pré-configurado para execução local (consulte `backend/.env.example` como referência).

### 3. Front-end (Cliente Web)

Em um novo terminal, acesse o diretório `frontend/` e inicie a aplicação web:

```
cd frontend
npm install
npm run dev

```

* **Aplicação Web:** `http://localhost:3000`

* **Configuração de ambiente:** O endereço da API é definido em `frontend/.env.local` através da variável `NEXT_PUBLIC_API_URL`.

### 4. Configuração da Moderação por IA (Opcional)

Na ausência de uma chave de API, a moderação opera integralmente com base nas regras locais. Para habilitar a verificação complementar via Google Gemini:

1. Gere uma chave de acesso no [Google AI Studio](https://aistudio.google.com/apikey).

2. Insira a chave no arquivo `backend/.env`:

   ```
   GEMINI_API_KEY=sua_chave_de_api
   
   ```

3. Reinicie o servidor back-end. O log de inicialização confirmará a ativação com a mensagem: `Moderação de conteúdo: regras locais + IA (Gemini)`.

**Considerações operacionais e de privacidade:**

* Antes do envio de textos para a API externa, o sistema substitui automaticamente e-mails, CPFs, telefones e números de cartões por marcadores genéricos. Para ambientes com dados estritamente sensíveis, recomenda-se o uso de chaves vinculadas a planos corporativos/pagos.

* Caso a cota gratuita da API seja excedida, o fluxo não é interrompido: as publicações são direcionadas automaticamente para a fila de revisão manual.

* O sistema aplica um limite de taxa (*rate limit*) de **6 publicações por minuto** por usuário (`POST_RATE_LIMIT_PER_MIN`).

* Customizações nas regras locais e nas diretrizes da IA podem ser realizadas, respectivamente, na lista `RULES` em `moderationRules.js` e na constante `SYSTEM_PROMPT` em `aiModerationService.js`.

---

## Credenciais de Acesso Padrão

Após a execução do script `npm run seed`, os seguintes usuários estarão disponíveis para autenticação:

| Perfil | E-mail | Senha | 
| :--- | :--- | :--- | 
| Administrador | `admin@cyberlearn.com` | `Admin@123456` | 
| Estudante | `aluno@cyberlearn.com` | `Aluno@123456` | 

---
### Integrantes

| Nome                              | Foto                                                                 | GitHub                                      |
|-----------------------------------|----------------------------------------------------------------------|---------------------------------------------|
| Bruna Kaori Takuti                | <img src="https://github.com/tkaoribruna.png" width="100"/>          | https://github.com/tkaoribruna              |
| Daniel Durante Francisco Dias     | <img src="https://github.com/Dandurant.png" width="100"/>            | https://github.com/Dandurant                |
| Giovanna Furlan Fernandes         | <img src="https://github.com/GiovannaFutf.png" width="100"/>         | https://github.com/GiovannaFutf             |
| Igor Rocha Cantieri               | <img src="https://github.com/IgorRochaCantieri.png" width="100"/>    | https://github.com/IgorRochaCantieri        |
| Lucas Gabriel Pinheiro dos Santos | <img src="https://github.com/lucasppinheiro.png" width="100"/>       | https://github.com/lucasppinheiro           |
| Rafael Moreira Rosa               | <img src="https://github.com/FaelMoreiraRosa.png" width="100"/>      | https://github.com/FaelMoreiraRosa          |

