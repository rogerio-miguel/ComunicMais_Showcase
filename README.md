<p align="center">
  <img src="./assets/logo-Comunic+.gif" alt="Comunic+" width="220">
</p>

<!-- <h1 align="center">Comunic+</h1> -->

<p align="center">
  <strong>Plataforma web de jogos terapêuticos para fonoaudiólogos conduzirem sessões clínicas mais dinâmicas com pacientes infantis.</strong>
</p>

<p align="center">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-Express%205-3c873a?style=flat-square&logo=nodedotjs&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-19-149eca?style=flat-square&logo=react&logoColor=white">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-8-6a5acd?style=flat-square&logo=vite&logoColor=white">
  <img alt="TailwindCSS" src="https://img.shields.io/badge/Tailwind-v4-06b6d4?style=flat-square&logo=tailwindcss&logoColor=white">
  <img alt="Prisma" src="https://img.shields.io/badge/Prisma-PostgreSQL-2d3748?style=flat-square&logo=prisma&logoColor=white">
  <img alt="Stripe" src="https://img.shields.io/badge/Stripe-Checkout%20%2B%20Portal-635bff?style=flat-square&logo=stripe&logoColor=white">
</p>

<p align="center">
  <em>Repositório privado — este README serve como vitrine técnica do projeto.</em>
</p>

<p align="center">
  <img src="./assets/banner-invertido-Comunic+.png" alt="Comunic+ banner" width="100%">
</p>

<br>

## 📖 Sumário

- [Sobre o projeto](#-sobre-o-projeto)
- [Trilhas e jogos](#-trilhas-e-jogos)
- [Screenshots](#️-screenshots)
- [Principais funcionalidades](#-principais-funcionalidades)
- [Arquitetura](#️-arquitetura)
- [Segurança](#-segurança)
- [Nota sobre este repositório](#-nota-sobre-este-repositório)

---

## 💡 Sobre o projeto

Comunic+ é um SaaS full stack voltado à fonoaudiologia clínica: profissionais usam a plataforma **durante a sessão**, escolhendo entre dezenas de jogos organizados por trilha terapêutica e faixa de dificuldade. Não é uma ferramenta de autoatendimento do paciente — o design assume mediação profissional em todas as etapas, e conscientemente **não** modela pacientes como entidade (sem cadastro, sem histórico por paciente), mantendo o escopo estritamente em jogos + conta + assinatura + suporte.

O produto cobre o ciclo completo de um SaaS real: landing page, cadastro/login (senha e Google OAuth), assinatura paga via Stripe, catálogo de jogos com controle de acesso por plano, central de suporte com bot de FAQ e painel administrativo.

---

## 🎮 Trilhas e jogos

| Trilha | Jogos | Habilidades trabalhadas |
|---|---|---|
| **Processamento Auditivo Central (PAC)** | 5 jogos · 166 atividades | Escuta dicótica, fala no ruído, processamento temporal, discriminação auditiva, localização sonora |
| **Linguagem** | 6 jogos · 149 atividades | Vocabulário, compreensão, consciência fonológica, estrutura de frases, narrativa, pragmática |
| **Funções Executivas** | *em desenvolvimento* | Memória de trabalho, atenção, controle inibitório |

Cada jogo é composto por uma tela de UI e um hook dedicado que isola toda a lógica de estado (`useGameLogic.js`), com telas e fluxo de navegação compartilhados entre os mais de 300 exercícios do catálogo — apresentação, regras, resposta, progresso e controle de volume/áudio, incluindo síntese de fala (text-to-speech) para atividades auditivas.

---

## 🖼️ Screenshots

<p align="center">
  <img src="./assets/home.png" alt="Tela Home" width="49%">
  <img src="./assets/vocabulario-page.png" alt="Tela do jogo de Vocabulário" width="49%">
</p>

<p align="center">
  <img src="./assets/suporte.png" alt="Central de Suporte" width="100%">
</p>


---

## 🔑 Principais funcionalidades

- **Autenticação completa** — email/senha e Google OAuth, JWT de acesso + refresh token, recuperação de senha via OTP por email, e confirmação por OTP para qualquer alteração sensível de conta.
- **Assinaturas com Stripe** — Checkout + Elements, planos mensal/anual, portal do cliente para autogerenciamento e webhook dedicado para ativação automática de plano.
- **Modelo de acesso freemium** — controle de FREE vs. PREMIUM aplicado tanto no backend (filtro na API) quanto no frontend (modal de upsell), com papéis diferenciados (`USER`, `ADMIN`, `SUPORTE`, `BOT`).
- **Central de suporte com bot de FAQ** — sistema de tickets com conversas, e um fluxo de **ticket de convidado**: usuário consegue abrir chamado de segurança (ex: conta invadida) sem estar logado, autenticado por OTP e um JWT escopado à sessão do ticket.
- **Painel administrativo** — gestão de usuários e pagamentos, estatísticas de receita/assinantes, e recuperação de contas soft-deletadas.

---

## 🏗️ Arquitetura

Monorepo dividido em duas aplicações independentes, comunicando-se exclusivamente via API HTTP stateless (sem sessão de servidor, sem cookies):

```
Comunic+/
├── backend/     API REST — Node.js + Express 5 + Prisma + PostgreSQL
└── frontend/    SPA — React 19 + Vite + React Router
```

**Backend** — arquitetura em camadas rígidas (`routes/` → `middlewares/` → `controllers/`), com Prisma como ORM sobre PostgreSQL, rate limiting, Helmet e CORS configurados, e integração com Stripe, Google OAuth e envio de email transacional.

**Frontend** — componentes funcionais puros na camada de UI, com toda a lógica de estado complexa (jogos, autenticação, chat de suporte) isolada em custom hooks (`src/hooks/`), mantendo os componentes JSX enxutos e testáveis.

<details>
<summary><strong>Ver stack completa</strong></summary>
<br>

| | |
|---|---|
| **Backend** | Node.js, Express 5, Prisma, PostgreSQL, JWT, bcrypt, Stripe, Nodemailer, Google Auth Library, Helmet |
| **Frontend** | React 19, Vite, React Router DOM 7, TailwindCSS v4, Axios, Framer Motion, Stripe Elements, react-icons |

</details>

---

## 🔐 Segurança

- Tokens de acesso de curta duração (15 min) + refresh token de 30 dias, com revogação no logout.
- Autenticação de dois fatores (TOTP) obrigatória para contas `ADMIN` e `SUPORTE`.
- Nenhum dado de cartão de crédito passa pelo backend — processamento delegado inteiramente ao Stripe.
- Ações sensíveis de conta (troca de senha, exclusão de conta) exigem confirmação por OTP.
- Suporte a bloqueio remoto de conta e invalidação forçada de sessão (útil em casos de conta comprometida, via central de suporte).
- Trilha de auditoria dedicada para ações sensíveis de `ADMIN`/`SUPORTE` (bloqueio de conta, forçar logout).

---

## 📌 Nota sobre este repositório

Este projeto está hospedado em repositório privado por conter lógica de negócio e credenciais de produção. Este README foi elaborado como vitrine técnica para portfólio — screenshots, demo ou acesso ao código-fonte podem ser fornecidos mediante solicitação.
