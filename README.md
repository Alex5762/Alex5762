<div align="center">

[![Joseph Alexsander — Desenvolvedor Full-stack](assets/hero-v2.svg)](assets/hero-v2.svg)

[![Aberto a oportunidades de estágio](assets/status-bar.svg)](assets/status-bar.svg)

[📦 Projetos](#-projetos-em-destaque) · [🔒 Privados](#-engenharia-privada) · [🛠️ Tecnologias](#️-tecnologias) · [🧪 Exploração](#-exploração-e-experimentação) · [⚙️ Processo](#️-como-eu-trabalho) · [📫 Contato](#-contato)

</div>

---

## 👋 Sobre

Estudante de **Análise e Desenvolvimento de Sistemas**, com o 3º semestre concluído, construindo sistemas web completos — da modelagem de banco ao deploy com CI.

Meu foco não é só fazer funcionar: cada projeto passa por **construir → testar → validar → refinar → documentar**, com segurança levada a sério desde o primeiro commit.

É assim no **Bravura Militar**, meu SaaS de preparação para concursos militares em Next.js + TypeScript + Supabase, e nos produtos que construo para clientes por trás dos panos.

---

## 📦 Projetos em destaque

| Projeto | Stack | O que demonstra |
| --- | --- | --- |
| [**Bravura Militar**](https://github.com/Alex5762/bravura-militar-app) · [🌐 Demo](https://bravura-militar-app.vercel.app) | Next.js 14 · TypeScript · Tailwind · Supabase | SaaS de concursos militares: engine de questões/simulados, caderno de erros, flashcards, TAF e RLS no Postgres |
| [**Academia Alunos CRUD**](https://github.com/Alex5762/academia-alunos-crud) | PHP · MySQL · PDO | Auth + RBAC, CSRF, auditoria append-only SHA-256, rate limit e CI em MySQL e MariaDB |
| [**Análise de Dados — 2ª Guerra**](https://github.com/Alex5762/analise-dados-sgm) | Python · pandas · scikit-learn | ETL de 178 mil registros (dataset THOR), outliers via IQR e regressão logística |
| [**Escola Vaga-Lume**](https://github.com/Alex5762/escola-vaga-lume) | Astro · HTML · CSS | Site institucional fictício, projeto pessoal de estudos em interfaces, responsividade e acessibilidade |

<details>
<summary><b>🔍 Bravura Militar — produto próprio, stack moderna</b></summary>

<br>

Plataforma SaaS de preparação para concursos militares e de segurança pública (ESA, EsPCEx, EEAr, PM, CBM), com **demo pública**: [bravura-militar-app.vercel.app](https://bravura-militar-app.vercel.app).

O produto segue em desenvolvimento; o estado de cada funcionalidade é acompanhado pelo roadmap e pelas validações do repositório.

- **Next.js 14 (App Router) + TypeScript + Tailwind**, com autenticação e banco em **Supabase**.
- **PostgreSQL com Row Level Security (RLS)** e migrations versionadas para evolução do schema e hardening de policies, funções \`SECURITY DEFINER\` e RPCs.
- Domínios em diferentes estágios: trilhas por edital, questões e simulados, caderno de erros, flashcards, redação com IA e Centro TAF. O roadmap diferencia o que está implementado, validado e planejado.
- Desenvolvimento por blocos, com **governança e validações documentadas** (\`ARCHITECTURE.md\`, \`GOVERNANCA.md\`, \`docs/VALIDACOES/\`).

</details>

<details>
<summary><b>🔍 Academia Alunos CRUD — back-end com segurança aplicada</b></summary>

<br>

Sistema de gestão de academia com foco em **segurança de verdade**, não só teoria:

- **Autenticação:** sessões protegidas, token CSRF, expiração e revogação persistente por versão da conta.
- **Autorização (RBAC):** perfis Administrador, Gestor e Operador verificados no servidor, com troca obrigatória de senha no primeiro acesso.
- **Auditoria append-only** com encadeamento SHA-256 protegido por triggers: não dá para alterar o histórico sem romper a cadeia.
- **Rate limit persistente**, com tentativas armazenadas como hash (sem expor dado sensível).
- **Migrations numeradas** e CI no GitHub Actions validando sintaxe, RBAC, migrations e integridade transacional em **MySQL 8.0 e MariaDB 10.11**.

</details>

<details>
<summary><b>🔍 Análise de Dados — 2ª Guerra (TCC) — o lado dados</b></summary>

<br>

Pipeline completo de ciência de dados sobre o dataset oficial **THOR** (178 mil+ missões aéreas da Segunda Guerra):

1. **ETL:** extração, limpeza, tradução de colunas e normalização de datas.
2. **Anomalias:** detecção e remoção de outliers via intervalo interquartil (IQR).
3. **AED:** estatística descritiva, agrupamentos e SQL embarcado (\`pandasql\`).
4. **Visualização:** evolução temporal e recortes por setor/região em matplotlib.
5. **Machine Learning:** regressão logística (scikit-learn) prevendo a origem das operações, 100% offline.

</details>

---

## 🔒 Engenharia privada

Trabalhos comerciais, sob contrato ou com vantagem competitiva própria. O código é fechado, mas as decisões técnicas estão abertas para conversa em entrevista.

- **Argus Black** — SaaS multi-tenant de atendimento por WhatsApp + CRM + IA (Next.js · TypeScript · Firebase). O \`package.json\` também declara Sentry e o SDK do Mercado Pago. A engenharia inclui lint, typecheck, build, SAST, testes de regras do Firebase, auditorias de configuração e smoke tests.
- **Fábrica SCK Spark** — infraestrutura reutilizável para sites profissionais: fundação compartilhada, geração isolada por cliente e QA técnico + visual governado. A regra da casa: reutilizar infraestrutura sem reutilizar identidade. Cada site nasce com direção própria, nada de visual genérico.

> A [Escola Vaga-Lume](https://github.com/Alex5762/escola-vaga-lume) é um projeto pessoal de estudos em Astro, HTML, CSS e interfaces. Não a apresento como entrega comercial da fábrica.

---

## 🛠️ Tecnologias

> Organizado por **onde a tecnologia foi aplicada**, não por percentual de domínio.

| Frente | Stack | Onde aparece |
| --- | --- | --- |
| **Front-end** | Next.js · React · TypeScript · Tailwind · Astro · HTML/CSS | Bravura Militar · Escola Vaga-Lume |
| **Back-end e bancos** | Supabase · PostgreSQL (RLS) · PHP · MySQL/MariaDB · Firebase | Bravura Militar · Academia CRUD · Argus Black |
| **Dados** | Python · pandas · scikit-learn · matplotlib · Jupyter | Análise de Dados — 2ª Guerra |
| **Qualidade** | GitHub Actions · testes automatizados · SAST · migrations versionadas | Academia CRUD · Argus Black |
| **Deploy e infra** | Vercel · Cloudflare (Wrangler) · Docker Compose | Bravura Militar · Sites Base Profissionais |
| **Serviços** | Mercado Pago · Sentry | Argus Black |

<p>
  <img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,astro,supabase,postgres,php,mysql,firebase,python,jupyter,githubactions,vercel,docker" alt="Stack principal" />
</p>

**🧪 Em exploração:** NestJS · Redis · MinIO · Neon · pgvector · Stripe *(planejado, ainda não implementado)*

**🤖 IA no meu fluxo:** Claude Code · OpenAI Codex · Google Antigravity · ElevenLabs · Higgsfield

---

## 🧪 Exploração e experimentação

Tenho curiosidade em conhecer tecnologias novas e entender como elas podem resolver problemas reais. Gosto de experimentar ferramentas, comparar abordagens e conectar serviços, especialmente na criação de **agentes de IA**, automações e fluxos que integram modelos, APIs e aplicações.

Mais do que testar novidade por testar, procuro entender como cada peça funciona, quais limites ela tem e como integrá-la de forma útil, segura e sustentável em um produto.

---

## ⚙️ Como eu trabalho

[![Pipeline: construir, testar, validar, refinar, documentar](assets/pipeline-v2.svg)](assets/pipeline-v2.svg)

Gosto de deixar cada projeto pronto para outra pessoa entender e dar continuidade:

- **README** com contexto e decisões técnicas
- **Migrations** organizadas, com runbook
- **Testes automatizados** e **CI no GitHub Actions** rodando antes de qualquer merge

---

## 🎓 Formação

- **Análise e Desenvolvimento de Sistemas** — 3º semestre concluído
- Autoestudo contínuo de arquitetura, segurança de aplicações e ecossistema TypeScript

---

## 📫 Contato

[![Email](https://img.shields.io/badge/EMAIL-josephkrescher@gmail.com-090909?style=for-the-badge&logo=gmail&logoColor=FFD23F)](mailto:josephkrescher@gmail.com)
[![GitHub](https://img.shields.io/badge/GITHUB-ver_todos_os_projetos-090909?style=for-the-badge&logo=github&logoColor=FFD23F)](https://github.com/Alex5762?tab=repositories)

<div align="center">

[![BUILD → TEST → REFINE → SHIP](assets/footer-v2.svg)](assets/footer-v2.svg)

</div>