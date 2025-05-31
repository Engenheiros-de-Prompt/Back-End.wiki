# 📘 Bloop API — Documentação do Back-end

Bem-vindo à documentação da **Bloop API**, o motor por trás da plataforma de feedback **Bloop**.

Bloop permite que usuários forneçam **feedbacks rápidos e intuitivos**, escolhendo entre **positivo ou negativo**, e ajustando **sliders de características** que influenciam sua avaliação (como empatia, proatividade, comunicação, etc.).

---

## ⚙️ Visão Geral da API

A API foi construída com foco em simplicidade, segurança e desempenho. Ela é responsável por:

- 🔐 Gerenciar autenticação e permissões
- 📨 Receber, armazenar e categorizar feedbacks
- 📊 Fornecer dados para visualizações no front-end
- 🧩 Lidar com usuários, times e características avaliáveis

---

## 🚦 Fluxo de Feedback

1. **Selecionar usuário para avaliar**
2. **Escolher tipo de feedback**: `positivo` 👍 ou `negativo` 👎
3. **Ajustar sliders** com base em características específicas
4. **Enviar feedback**

---

## 📚 Páginas da Wiki

Use o menu lateral ou os links abaixo para navegar pela documentação detalhada:

- 📌 [Instalação e Setup Local](./Instalacao)
- 🔑 [Autenticação e Segurança](./Autenticacao)
- 📩 [Endpoints de Feedback](./Endpoints-Feedback)
- 👥 [Gerenciamento de Usuários e Times](./Usuarios-Times)
- ⚙️ [Estrutura do Banco de Dados](./Banco-de-Dados)
- 🧪 [Testes e Ambiente de Desenvolvimento](./Testes)
- 🛠️ [Guia de Contribuição](./Contribuindo)

---

## 🛠️ Tecnologias Utilizadas

- **Node.js** com **Express**
- **PostgreSQL** com **Prisma ORM**
- **JWT** para autenticação segura
- **Docker** para ambiente isolado
- **Jest** para testes unitários (em andamento)

---

## 🗂️ Estrutura Geral do Projeto

```bash
bloop-backend/
├── src/
│   ├── controllers/
│   ├── routes/
│   ├── services/
│   ├── middlewares/
│   └── prisma/
├── tests/
├── .env
├── docker-compose.yml
└── README.md
