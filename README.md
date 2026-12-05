<div align="center">

<img src="public/assets/logo_branco.png" alt="Logo da Cultura Automotiva" width="220">

# 🚗 Cultura Automotiva

**Projeto Individual — Cultura Automotiva**

Site e plataforma digital dedicados à cultura automotiva, com conteúdo sobre carros, eventos, encontros e comunidades — além de autenticação de usuários, favoritos e um dashboard com gráficos.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)](https://expressjs.com/)
[![MySQL](https://img.shields.io/badge/MySQL-00758F?style=flat&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat&logo=chart.js&logoColor=white)](https://www.chartjs.org/)
[![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-orange)](https://github.com/Kaiky-Clementino/Projeto-Individual---Cultura-Automotiva)

</div>

---

## Sumário

- [Sobre o Projeto](#sobre-o-projeto)
- [Funcionalidades](#funcionalidades)
- [Tecnologias](#tecnologias)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Como Executar](#como-executar)
- [Rotas da API](#rotas-da-api)
- [Banco de Dados](#banco-de-dados)
- [Telas da Aplicação](#telas-da-aplicação)
- [Autores](#autores)
- [Licença](#licença)

---

## Sobre o Projeto

O **Cultura Automotiva** é uma aplicação web desenvolvida como **Projeto Individual** da disciplina de **Pesquisa e Inovação** (1º semestre), no ambiente da **São Paulo Tech School** (antiga Bandtec Digital School).

O repositório foi criado com o objetivo de explorar e apresentar a cultura automotiva por meio de:

- 📰 Conteúdo informativo sobre a cultura automotiva (o que é, variedades, comunidade, eventos, museus, kartódromos, filmes, jogos e muito mais);
- 🔐 Sistema de cadastro e autenticação de usuários;
- ❤️ Sistema de favoritos de carros;
- 📊 Dashboard com indicadores (KPIs) e gráficos sobre os favoritos.

---

## Funcionalidades

| ✅ | Funcionalidade | Descrição |
|---|---|---|
| 🏠 | **Home** | Seções informativas sobre a cultura automotiva: "O Que É", "Variantes", "Comunidade", eventos e conteúdos. |
| 👤 | **Cadastro** | Cadastro de usuários (nome, e-mail e senha). |
| 🔑 | **Login** | Autenticação de usuários por e-mail e senha. |
| ❤️ | **Favoritos** | Usuários podem favoritar e desfavoritar carros. |
| 🗂️ | **Lista de Favoritos** | Visualização dos carros favoritados com detalhes (montadora, ano, categoria, tração, performance). |
| 📈 | **Dashboard** | KPIs (carro mais favoritado, total de favoritações, catálogo geral) e gráficos (Top 5 carros favoritados e estilos mais escolhidos). |

---

## Tecnologias

| Camada | Tecnologias |
|---|---|
| **API / Backend** | Node.js, Express, CORS, dotenv, mysql2 |
| **Banco de Dados** | MySQL |
| **Front-end** | HTML5, CSS3, JavaScript (Vanilla), Chart.js |
| **Ferramentas** | Git, GitHub, Nodemon |

---

## Estrutura do Projeto

```text
Projeto-Individual---Cultura-Automotiva/
├── app.js                        # Configuração do servidor Express
├── package.json
├── src/
│   ├── controllers/              # Lógica das requisições (controllers)
│   ├── database/                  # Configuração e scripts do MySQL
│   ├── models/                    # Consultas SQL (models)
│   └── routes/                    # Rotas da API
└── public/                       # Front-end
    ├── css/
    ├── dashboard/
    ├── js/
    ├── assets/
    └── *.html
```

---

## Como Executar

### Pré-requisitos

- [Node.js](https://nodejs.org/)
- [npm](https://www.npmjs.com/)
- [MySQL Server](https://www.mysql.com/)

### Passo a passo

```bash
# 1. Clone o repositório
git clone https://github.com/Kaiky-Clementino/Projeto-Individual---Cultura-Automotiva.git
cd Projeto-Individual---Cultura-Automotiva

# 2. Instale as dependências
npm install

# 3. Configure as variáveis de ambiente (banco e servidor)

# 4. Importe o script de criação do banco
#    src/database/script-tabelas.sql

# 5. Inicie a aplicação
npm run dev   # ambiente de desenvolvimento
# ou
npm start   # ambiente de produção
```

Após a execução, a aplicação estará disponível em:

```
http://localhost:3333
```

---

## Rotas da API

### Home

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/` | Renderiza a página inicial (`index.html`). |

### Usuários

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/usuarios/cadastrar` | Cadastra um novo usuário. |
| `POST` | `/usuarios/autenticar` | Autentica o usuário (login). |

### Favoritos

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/favoritos/listar` | Lista todos os carros do catálogo. |
| `GET` | `/favoritos/listar/:idUsuario` | Lista os favoritos de um usuário. |
| `POST` | `/favoritos/favoritar` | Favorita um carro (`idUsuarioServer` e `idCarroServer`). |
| `DELETE` | `/favoritos/desfavoritar/:idUsuario/:idCarro` | Remove um favorito. |

### Dashboard

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/dashboard/kpis` | Retorna os KPIs do dashboard. |
| `GET` | `/dashboard/top5Favoritados` | Retorna o Top 5 carros mais favoritados. |
| `GET` | `/dashboard/percentualEstilos` | Retorna o percentual de estilos mais escolhidos. |

---

## Banco de Dados

O banco de dados utilizado é o **`automobilismo`**, composto pelas tabelas:

- **usuario** — dados dos usuários (id, nome, email, senha);
- **carro** — catálogo de carros (modelo, montadora, estilo, ano, tração, classe, desempenho, etc.);
- **favorito** — relacionamento entre usuário e carro (`fk_usuario`, `fk_carro`).

Além disso, existe a **view** `vw_kpis`, utilizada pelo dashboard para consolidar os indicadores.

O script de criação e inserção dos dados está em:

```text
src/database/script-tabelas.sql
```

---

## Telas da Aplicação

| Tela | Arquivo | Descrição |
|---|---|---|
| **Home** | `public/index.html` | Conteúdo sobre a cultura automotiva e chamada final para cadastro. |
| **Login** | `public/login.html` | Formulário de autenticação. |
| **Cadastro** | `public/cadastro.html` | Formulário de criação de conta. |
| **Dashboard** | `public/dashboard/dashboard.html` | KPIs e gráficos (Chart.js) com os dados de favoritos. |
| **Favoritos** | `public/dashboard/favoritos.html` | Detalhamento do carro favoritado com gráfico de radar. |

---

## Autores

- **Kaiky Clementino** — [@Kaiky-Clementino](https://github.com/Kaiky-Clementino)

Desenvolvido por um aluno da **São Paulo Tech School / Bandtec Digital School**.

---

## Licença

Este projeto está licenciado sob a licença [MIT](LICENSE).

---

<div align="center">

**Feito com ❤️ pela cultura automotiva**

</div>
