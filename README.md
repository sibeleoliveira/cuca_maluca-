<div align="center">

<img src="game-stem-womans/public/logo-dm-3.svg" alt="Logo Cuca" width="80"/>

# 🎲 Cuca: Jogo Educativo STEM

**Jogo de tabuleiro digital e quiz interativo focado em celebrar e ensinar sobre mulheres históricas brasileiras nas áreas de STEM (Ciência, Tecnologia, Engenharia e Matemática).**

<p>
  <img src="https://img.shields.io/badge/Next.js-15.0-000000?logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/React-19.0-61DAFB?logo=react&logoColor=black" alt="React"/>
  <img src="https://img.shields.io/badge/TailwindCSS-4.0-38B2AC?logo=tailwind-css&logoColor=white" alt="Tailwind CSS"/>
  <img src="https://img.shields.io/badge/Node.js-API-339933?logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/Licen%C3%A7a-MIT-green" alt="MIT License"/>
</p>

</div>

---

> [!NOTE]
> O projeto **Cuca** (inspirado na dinâmica do "Cuca Legal") é uma iniciativa acadêmica em formato de quiz e tabuleiro digital.
>
> Desenvolvido no contexto de iniciativas tecnológicas e educacionais da Universidade Federal de Sergipe (UFS), como o projeto **DCOMP MULHERES**, o sistema busca ensinar e valorizar a contribuição de mulheres brasileiras para a Ciência, Tecnologia, Engenharia e Matemática (STEM) através de uma experiência lúdica e interativa.

---

# 📑 Sumário

- [✨ Funcionalidades](#-funcionalidades)
- [🏗️ Arquitetura do Sistema](#️-arquitetura-do-sistema-visão-geral)
- [🛠 Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [📁 Estrutura do Projeto](#-estrutura-do-projeto)
- [📄 Licença](#-licença)
- [👨‍💻 Autor](#-autor)

---

# ✨ Funcionalidades

O sistema disponibiliza os seguintes recursos interativos:

- 🎲 Sistema de tabuleiro digital com movimentação baseada em dados.
- 🎲 Lançamento de dados digitais utilizando componente dedicado.
- 📝 Questionário dinâmico organizado por níveis de dificuldade.
- 🎓 Perguntas sobre mulheres brasileiras que contribuíram para as áreas de STEM.
- ⚙️ Tela de configuração da partida antes do início do jogo.
- 🏆 Modal de vitória ao finalizar o percurso.
- 🔄 Seleção dinâmica e aleatória das questões.
- 🔌 API interna para fornecimento das perguntas.
- 📱 Interface totalmente responsiva utilizando Tailwind CSS.

---

# 🏗️ Arquitetura do Sistema (Visão Geral)

O sistema foi desenvolvido seguindo uma arquitetura **Full Stack Serverless** utilizando o **App Router do Next.js**, mantendo o frontend e a API integrados no mesmo projeto.

```mermaid
graph TD

    subgraph Camada_Apresentacao [Camada de Apresentação / Client-Side]

        A[Jogador / Navegador]

        A -->|Interage com a Interface| B[Next.js App Router]

        subgraph Core_Frontend [Estrutura do Jogo]

            B --> C[Setup / Tela Inicial]

            B --> D[Tabuleiro & Dado]

            B --> E[Questionário & Modal de Vitória]

        end

    end

    subgraph Camada_Backend [Camada de API / Server-Side]

        E -->|GET /api/questoes| F[Route Handlers]

        F --> G[Banco de Perguntas JSON]

        G -->|Questões Aleatórias| E

    end

    classDef frontend fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1;
    classDef backend fill:#efebe9,stroke:#4e342e,stroke-width:2px,color:#3e2723;

    class A,B,C,D,E frontend;
    class F,G backend;
```

---

# 🛠 Tecnologias Utilizadas

## Frontend

| Categoria | Tecnologia |
|-----------|------------|
| Framework | Next.js 15 (App Router) |
| Biblioteca | React 19 |
| Estilização | Tailwind CSS 4 |
| Pós-processamento CSS | PostCSS |
| Fontes | Tipografia customizada (Bouncy-Black) |

---

## Backend / API

| Categoria | Tecnologia |
|-----------|------------|
| Runtime | Node.js |
| API | Next.js Route Handlers |
| Estrutura | App Router |
| Linter | ESLint |

---

## Arquitetura

| Camada | Tecnologia |
|---------|------------|
| Frontend | Next.js |
| Backend | API Routes |
| Comunicação | Route Handlers |
| Dados | Banco de Perguntas JSON |

---

# 📁 Estrutura do Projeto

```text
cuca/
└── game-stem-womans/
    ├── public/
    │   ├── Bouncy-Black-PERSONAL_USE_ONLY.otf
    │   ├── logo-dm-3.svg
    │   └── pattern.png
    │
    ├── src/
    │   ├── app/
    │   │   ├── api/
    │   │   │   └── questoes/
    │   │   │       └── route.js
    │   │   │
    │   │   ├── game/
    │   │   │   └── page.jsx
    │   │   │
    │   │   ├── setup/
    │   │   │   └── page.jsx
    │   │   │
    │   │   ├── globals.css
    │   │   ├── layout.jsx
    │   │   └── page.jsx
    │   │
    │   └── components/
    │       ├── Board.jsx
    │       ├── Dado.jsx
    │       ├── Questionario.jsx
    │       └── WinModal.jsx
    │
    ├── eslint.config.mjs
    ├── next.config.mjs
    ├── package.json
    ├── postcss.config.mjs
    └── README.md
```

---

# 📄 Licença

Este projeto está licenciado sob a licença **MIT**.

Consulte o arquivo **LICENSE** para mais informações.

---

# 👨‍💻 Autor

**Silas Santos e Sibele Oliveira**

Projeto desenvolvido como parte das atividades acadêmicas e iniciativas tecnológicas da **Universidade Federal de Sergipe (UFS)**.

---
