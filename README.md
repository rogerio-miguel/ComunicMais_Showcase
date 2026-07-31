<p align="center">
  <img src="https://private-user-images.githubusercontent.com/216338260/629809757-161b0b98-4f90-41eb-b838-9e082622bdae.gif?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3ODU1MTUzNTcsIm5iZiI6MTc4NTUxNTA1NywicGF0aCI6Ii8yMTYzMzgyNjAvNjI5ODA5NzU3LTE2MWIwYjk4LTRmOTAtNDFlYi1iODM4LTllMDgyNjIyYmRhZS5naWY_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwNzMxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDczMVQxNjI0MTdaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1lMzk1OTlkMWU3ZGExMWExNTNiODY1ZmYwMmFkMTM4NzkwY2RiODc3NGUyZTcwYWQxZWM4NmIzZTMwMGIxYThlJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZnaWYifQ.GFIPlsCymb1G53dkaX4f2LKv_jg6Fp_LOjCXmCkdGQ0" alt="Comunic+" width="1080">
</p>

**Plataforma web de jogos terapêuticos para fonoaudiólogos conduzirem sessões clínicas mais dinâmicas com pacientes infantis.**

> Repositório privado — este README serve como vitrine técnica do projeto.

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
  <img src="https://private-user-images.githubusercontent.com/216338260/629753142-ee159641-2c02-4244-98cc-078389e1937c.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3ODU1MDk3MTMsIm5iZiI6MTc4NTUwOTQxMywicGF0aCI6Ii8yMTYzMzgyNjAvNjI5NzUzMTQyLWVlMTU5NjQxLTJjMDItNDI0NC05OGNjLTA3ODM4OWUxOTM3Yy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwNzMxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDczMVQxNDUwMTNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT01OTY4NmQ3ZGU1ZmY4MWYxMDc2M2Y1MThlOTMwODRkMzVkZTJkOTYyMmNmYWI3ZDBlMjIwMGFiNTEwMDVjMjA2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.Rnylau7cQ9HeB3Fyxxjqw7Ivl9Wo1WjvZYiatGJ5cwU" alt="Tela Home" width="49%">
  <img src="https://private-user-images.githubusercontent.com/216338260/629753461-ce7cb1dd-3c7d-44ae-a3df-a3d2bf6ba681.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3ODU1MDk3MzYsIm5iZiI6MTc4NTUwOTQzNiwicGF0aCI6Ii8yMTYzMzgyNjAvNjI5NzUzNDYxLWNlN2NiMWRkLTNjN2QtNDRhZS1hM2RmLWEzZDJiZjZiYTY4MS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwNzMxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDczMVQxNDUwMzZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT01MGJmMDIwY2YwYmZlZjgyZGYzZjIyYTE2MjVkYmU2MGEyYjU4NGY1YjcwMDEyOGZhZTZkYWY3YzcwYjM4YjFiJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.wHq1nF4_S8a_EcY3r2l1RuIkR8PWW1HRIlBYqeTr55g" alt="Tela do jogo de Vocabulário" width="49%">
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

### Stack

| | |
|---|---|
| **Backend** | Node.js, Express 5, Prisma, PostgreSQL, JWT, bcrypt, Stripe, Nodemailer, Google Auth Library, Helmet |
| **Frontend** | React 19, Vite, React Router DOM 7, TailwindCSS v4, Axios, Framer Motion, Stripe Elements, react-icons |

---

## 🔐 Segurança

- Tokens de acesso de curta duração (15 min) + refresh token de 30 dias, com revogação no logout.
- Nenhum dado de cartão de crédito passa pelo backend — processamento delegado inteiramente ao Stripe.
- Ações sensíveis de conta (troca de senha, exclusão de conta) exigem confirmação por OTP.
- Suporte a bloqueio remoto de conta e invalidação forçada de sessão (útil em casos de conta comprometida, via central de suporte).

---

## 📌 Nota sobre este repositório

Este projeto está hospedado em repositório privado por conter lógica de negócio e credenciais de produção. Este README foi elaborado como vitrine técnica para portfólio — screenshots, demo ou acesso ao código-fonte podem ser fornecidos mediante solicitação.
