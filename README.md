<p align="center">
  <img src="./assets/hero-v2.svg" width="100%" alt="Joseph Alexsander — Desenvolvedor Full-stack" />
</p>

<p align="center">
  <img src="./assets/status-bar.svg" width="100%" alt="Aberto a oportunidades de estágio" />
</p>

<p align="center">
  <a href="#-projetos-em-destaque">📦 PROJETOS</a> ·
  <a href="#-engenharia-privada">🔒 PRIVADOS</a> ·
  <a href="#-tecnologias">🛠️ TECNOLOGIAS</a> ·
  <a href="#-exploração-e-experimentação">🧪 EXPLORAÇÃO</a> ·
  <a href="#-como-eu-trabalho">⚙️ PROCESSO</a> ·
  <a href="#-contato">📫 CONTATO</a>
</p>

---

## 👋 Sobre

Estudante de **Análise e Desenvolvimento de Sistemas** (3º semestre) construindo sistemas web completos — da modelagem de banco ao deploy com CI. Meu foco não é só fazer funcionar: cada projeto passa por **construir → testar → validar → refinar → documentar**, com segurança levada a sério desde o primeiro commit.

É assim no **Bravura Militar**, meu SaaS de preparação para concursos militares em Next.js + TypeScript + Supabase, e nos produtos que construo para clientes por trás dos panos.

## 📦 Projetos em destaque

| Projeto | Stack | O que demonstra | Status |
| --- | --- | --- | --- |
| [**Bravura Militar**](https://github.com/Alex5762/bravura-militar-app) · [🌐 DEMO](https://bravura-militar-app.vercel.app) | Next.js 14 · TypeScript · Tailwind · Supabase | SaaS de concursos militares: engine de questões/simulados, caderno de erros, flashcards, TAF, RLS no Postgres | [![live](https://img.shields.io/website?style=flat-square&up_color=3fb950&down_color=cf222e&url=https://bravura-militar-app.vercel.app)](https://bravura-militar-app.vercel.app) ![top language](https://img.shields.io/github/languages/top/Alex5762/bravura-militar-app?style=flat-square&color=FFD23F) |
| [**Academia Alunos CRUD**](https://github.com/Alex5762/academia-alunos-crud) | PHP · MySQL · PDO | Auth + RBAC, CSRF, auditoria append-only SHA-256, rate limit, CI em MySQL e MariaDB | ![top language](https://img.shields.io/github/languages/top/Alex5762/academia-alunos-crud?style=flat-square&color=FFD23F) ![last commit](https://img.shields.io/github/last-commit/Alex5762/academia-alunos-crud?style=flat-square&color=3fb950) |
| [**Análise de Dados — 2ª Guerra**](https://github.com/Alex5762/analise-dados-sgm) | Python · pandas · scikit-learn | ETL de 178 mil registros (dataset THOR), outliers via IQR, regressão logística | ![top language](https://img.shields.io/github/languages/top/Alex5762/analise-dados-sgm?style=flat-square&color=FFD23F) ![last commit](https://img.shields.io/github/last-commit/Alex5762/analise-dados-sgm?style=flat-square&color=3fb950) |
| [**Escola Vaga-Lume**](https://github.com/Alex5762/escola-vaga-lume) | Astro | Site institucional leve, responsivo e otimizado para SEO — prova pública da base SCK Spark | ![top language](https://img.shields.io/github/languages/top/Alex5762/escola-vaga-lume?style=flat-square&color=FFD23F) |

<details>
<summary><b>🔍 Aprofundar: Bravura Militar</b> — produto próprio, stack moderna</summary>

<br/>

Plataforma SaaS de preparação para concursos militares e de segurança pública (ESA, EsPCEx, EEAr, PM, CBM), com **demo pública**: [bravura-militar-app.vercel.app](https://bravura-militar-app.vercel.app). O produto segue em desenvolvimento; o estado de cada funcionalidade é acompanhado pelo roadmap e pelas validações do repositório.

- **Next.js 14 App Router + TypeScript + Tailwind**, autenticação e banco em **Supabase**.
- **29 tabelas** com **Row Level Security**; 18 migrations numeradas, sendo metade dedicada a hardening de policies, `security definer` e RPCs fechadas para cliente.
- Domínios: trilhas por edital, questões e simulados com engine própria, caderno de erros com evidência de aprendizagem append-only, flashcards, redação com IA, Centro TAF com contrato canônico, planos e assinatura.
- Desenvolvimento por blocos com **governança e validações documentadas** (`ARCHITECTURE.md`, `GOVERNANCA.md`, `docs/VALIDACOES/`).

</details>

<details>
<summary><b>🔍 Aprofundar: Academia Alunos CRUD</b> — back-end com segurança aplicada</summary>

<br/>

Sistema de gestão de academia com foco em **segurança de verdade**, não só teoria:

- **Autenticação**: sessões protegidas, token CSRF, expiração e revogação persistente por versão da conta.
- **Autorização (RBAC)**: perfis Administrador, Gestor e Operador verificados no servidor; primeiro acesso com troca obrigatória de senha.
- **Auditoria append-only** com encadeamento SHA-256 protegido por triggers — impossível alterar o histórico sem romper a cadeia.
- **Rate limit persistente** com tentativas armazenadas como hash (sem expor dado sensível).
- **Migrations numeradas** + CI no GitHub Actions validando sintaxe, RBAC, migrations e integridade transacional em **MySQL 8.0 e MariaDB 10.11**.

</details>

<details>
<summary><b>🔍 Aprofundar: Análise de Dados — 2ª Guerra (TCC)</b> — o lado dados/ciência</summary>

<br/>

Pipeline completo de ciência de dados sobre o dataset oficial **THOR** (178 mil+ missões aéreas da WWII):

1. **ETL**: extração, limpeza, tradução de colunas e normalização de datas.
2. **Anomalias**: detecção e remoção de outliers via intervalo interquartil (IQR).
3. **AED**: estatística descritiva, agrupamentos e SQL embarcado (`pandasql`).
4. **Visualização**: evolução temporal e recortes por setor/região em matplotlib.
5. **Machine Learning**: regressão logística (scikit-learn) prevendo origem das operações — 100% offline.

</details>

## 🔒 Engenharia privada

Trabalhos comerciais em desenvolvimento sob contrato ou vantagem competitiva própria. Código fechado, mas as decisões técnicas estão abertas para conversa em entrevista:

- **Argus Black** — SaaS multi-tenant de atendimento por WhatsApp + CRM + IA (Next.js/TypeScript/Firebase). O repositório inclui Sentry para observabilidade e o SDK do Mercado Pago. A engenharia inclui lint, typecheck, build, SAST, testes de regras do Firebase, auditorias de configuração e smoke tests.
- **Fábrica SCK Spark** — infraestrutura reutilizável para sites profissionais: fundação compartilhada, geração isolada por cliente e QA técnico + visual governado. A regra da casa: reutilizar infraestrutura sem reutilizar identidade — cada site nasce com direção própria, nada de visual genérico. Um resultado público é o [Escola Vaga-Lume](https://github.com/Alex5762/escola-vaga-lume), desenvolvido com Astro.

## 🛠️ Tecnologias

Organizo as tecnologias por contexto de uso, em vez de atribuir percentuais de domínio. Os projetos destacados mostram onde cada ferramenta foi aplicada.

### Desenvolvimento web

<p>
  <img src="https://skillicons.dev/icons?i=nextjs,react,ts,js,astro,html,css,tailwind" alt="Next.js, React, TypeScript, JavaScript, Astro, HTML, CSS e Tailwind CSS" />
</p>

### Back-end, bancos de dados e serviços

<p>
  <img src="https://skillicons.dev/icons?i=nodejs,nestjs,php,python,postgres,mysql,sqlite,firebase,supabase,redis,docker" alt="Node.js, NestJS, PHP, Python, PostgreSQL, MySQL, SQLite, Firebase, Supabase, Redis e Docker" />
</p>

**Também utilizados em projetos e ambientes específicos:** Firestore · Firebase Storage · PostgreSQL · MySQL · MariaDB · SQLite · Redis · MinIO · Supabase.

### Infraestrutura, deploy e observabilidade

**Cloudflare:** Wrangler e integração com o ecossistema Cloudflare no Sites Base Profissionais.

**Vercel:** deploy do Bravura Militar e uso de previews/validações de implantação nos fluxos de desenvolvimento.

**Sentry:** dependência de monitoramento/observabilidade no Argus Black.

**Outros serviços:** Docker Compose · Neon · pgvector · MinIO.

### Pagamentos

**Mercado Pago:** integração presente no Argus Black.

**Stripe:** previsto no planejamento do Digital Product Platform; ainda não deve ser apresentado como integração implementada.

### Dados e análise

<p>
  <img src="https://skillicons.dev/icons?i=python,jupyter" alt="Python e Jupyter" />
</p>

**Bibliotecas e práticas:** pandas · scikit-learn · matplotlib · SQL · ETL · análise exploratória de dados.

### Ferramentas de desenvolvimento

<p>
  <img src="https://skillicons.dev/icons?i=git,github,githubactions,vscode,cursor,androidstudio" alt="Git, GitHub, GitHub Actions, VS Code, Cursor e Android Studio" />
</p>

**Editores e IDEs:** Visual Studio Code · Cursor · Android Studio.

**Engenharia:** Git · GitHub · GitHub Actions · Docker · testes automatizados · CI · migrations · documentação técnica · segurança de aplicações.

### Criação multimídia e conteúdo

**Higgsfield:** criação e experimentação visual com IA.

**ElevenLabs:** ferramentas de voz, áudio e agentes de IA.

### Inteligência Artificial

<p>
  <img src="https://img.shields.io/badge/IA_Generativa-OpenAI-111111?style=flat-square&logo=openai&logoColor=white" alt="OpenAI" />
  <img src="https://img.shields.io/badge/IA_Generativa-Gemini-111111?style=flat-square&logo=googlegemini&logoColor=white" alt="Google Gemini" />
  <img src="https://img.shields.io/badge/IA_Generativa-Claude-111111?style=flat-square&logo=anthropic&logoColor=white" alt="Anthropic Claude" />
</p>

**Assistentes de desenvolvimento:** OpenAI Codex · Claude Code · Google Antigravity.

**Plataformas e modelos explorados:** ChatGPT / OpenAI · Google Gemini · Groq · Qwen.

Uso essas ferramentas para apoiar estudos, pesquisa, desenvolvimento, automação e experimentação de soluções. Também exploro integração de IA em aplicações, sempre avaliando o papel da ferramenta no problema.

## 🧪 Exploração e experimentação

Tenho curiosidade em conhecer tecnologias novas e entender como elas podem resolver problemas reais. Gosto de experimentar ferramentas, comparar abordagens e conectar diferentes serviços — especialmente na criação de **agentes de IA**, automações e fluxos que integram modelos, APIs e aplicações.

Mais do que testar novidades por testar, procuro entender como cada peça funciona, quais limites apresenta e como integrá-la de forma útil, segura e sustentável em um produto.

## ⚙️ Como eu trabalho

<p align="center">
  <img src="./assets/pipeline-v2.svg" width="100%" alt="Pipeline: construir, testar, validar, refinar, documentar" />
</p>

Gosto de deixar cada projeto pronto para outra pessoa entender e dar continuidade: README com contexto e decisões técnicas, migrations organizadas com runbook, testes automatizados e integração contínua rodando no GitHub Actions antes de qualquer merge.

## 📊 Atividade

<p align="center">
  <img src="./assets/activity-graph-v2.svg" width="100%" alt="Gráfico de atividade das últimas semanas" />
</p>

## 🎓 Formação

- **Análise e Desenvolvimento de Sistemas** — 3º semestre em andamento
- Autoestudo contínuo de arquitetura, segurança de aplicações e ecossistema TypeScript

## 📫 Contato

<p align="center">
  <a href="mailto:josephkrescher@gmail.com"><img src="https://img.shields.io/badge/EMAIL-josephkrescher@gmail.com-090909?style=for-the-badge&logo=gmail&logoColor=FFD23F" alt="Email" /></a>
  <a href="https://github.com/Alex5762?tab=repositories"><img src="https://img.shields.io/badge/GITHUB-ver_todos_os_projetos-090909?style=for-the-badge&logo=github&logoColor=FFD23F" alt="GitHub" /></a>
</p>

<p align="center">
  <img src="./assets/footer-v2.svg" width="100%" alt="BUILD → TEST → REFINE → SHIP" />
</p>
