<div align="center">

[![Joseph Alexsander — Desenvolvedor Full-stack](assets/hero-v2.svg)](assets/hero-v2.svg)

[![Aberto a oportunidades de estágio](assets/status-bar.svg)](assets/status-bar.svg)

[📦 Projetos](#-projetos-em-destaque) · [🛠️ Stack técnica](#️-stack-técnica) · [🔒 Engenharia privada](#-engenharia-privada) · [⚙️ Processo](#️-como-eu-trabalho) · [🎓 Formação](#-formação) · [📫 Contato](#-contato)

</div>

---

## 👋 Sobre

Sou estudante de **Análise e Desenvolvimento de Sistemas**, com o 3º semestre concluído, e desenvolvo aplicações web e produtos digitais.

Tenho experiência prática com **TypeScript, Next.js, PHP e bancos de dados relacionais**, além de testes automatizados, CI e segurança de aplicações. Gosto de acompanhar o ciclo completo: entender o problema, modelar a solução, implementar, testar e documentar.

Meu objetivo é construir software que seja **útil, seguro, testável e fácil de manter** — não apenas fazer uma tela funcionar.

---

## 📦 Projetos em destaque

Estes são os projetos públicos que melhor representam minha experiência atual:

| Projeto | Tecnologias | O que demonstra |
| --- | --- | --- |
| [**Bravura Militar**](https://github.com/Alex5762/bravura-militar-app) · [Demo](https://bravura-militar-app.vercel.app) | Next.js · TypeScript · Supabase · PostgreSQL | Desenvolvimento de produto SaaS, modelagem de dados, RLS, migrations e validação de funcionalidades |
| [**FitControl — Academia Alunos CRUD**](https://github.com/Alex5762/academia-alunos-crud) | PHP · PDO · MySQL · MariaDB | Back-end, autenticação, RBAC, CSRF, auditoria com evidência de adulteração e CI |
| [**Análise de Dados — 2ª Guerra**](https://github.com/Alex5762/analise-dados-sgm) | Python · pandas · scikit-learn | ETL, análise exploratória, tratamento de outliers e aplicação de machine learning |

### Detalhes dos projetos

<details>
<summary><b>Bravura Militar — produto SaaS em desenvolvimento</b></summary>

<br>

Plataforma de preparação para concursos militares e de segurança pública. O projeto reúne módulos de estudo e acompanhamento, com funcionalidades em diferentes estágios de implementação e validação.

- **Aplicação:** Next.js 14 (App Router), TypeScript e Tailwind CSS.
- **Dados e autenticação:** Supabase e PostgreSQL, com migrations versionadas e Row Level Security (RLS).
- **Engenharia:** organização por domínios, documentação de arquitetura, testes e validações registradas no repositório.
- **Produto:** questões e simulados, caderno de erros, flashcards e módulos complementares. O roadmap separa o que está implementado, validado e planejado.

[Repositório](https://github.com/Alex5762/bravura-militar-app) · [Demo pública](https://bravura-militar-app.vercel.app)

</details>

<details>
<summary><b>FitControl — gestão de academia com segurança aplicada</b></summary>

<br>

Sistema de gestão desenvolvido com PHP e banco de dados relacional. O trabalho prioriza controles que vão além do CRUD básico:

- Autenticação por sessão e proteção CSRF.
- Autorização baseada em papéis (RBAC), com verificações no servidor.
- Auditoria append-only com encadeamento SHA-256, permitindo detectar alterações no histórico.
- Rate limit persistente e migrations versionadas.
- CI no GitHub Actions com verificações em **MySQL 8.0 e MariaDB 10.11**.

[Repositório](https://github.com/Alex5762/academia-alunos-crud)

</details>

<details>
<summary><b>Análise de Dados — 2ª Guerra</b></summary>

<br>

Projeto acadêmico usando o dataset THOR, com mais de 178 mil registros de missões aéreas da Segunda Guerra Mundial.

1. ETL: extração, limpeza e normalização dos dados.
2. Análise exploratória e estatística descritiva.
3. Identificação de outliers usando o intervalo interquartil (IQR).
4. Visualização de dados e consultas com Python.
5. Experimento de machine learning com regressão logística e scikit-learn.

[Repositório](https://github.com/Alex5762/analise-dados-sgm)

</details>

**Projeto complementar:** [Escola Vaga-Lume](https://github.com/Alex5762/escola-vaga-lume) — site institucional fictício desenvolvido para praticar Astro, HTML, CSS, responsividade e acessibilidade.

---

## 🛠️ Stack técnica

Organizo as tecnologias pelo uso em projetos, para deixar claro o que já apliquei e em qual contexto.

| Área | Tecnologias | Aplicação |
| --- | --- | --- |
| **Front-end** | TypeScript · Next.js · React · Tailwind CSS · Astro | Bravura Militar · Argus Black · projetos de interfaces |
| **Back-end e bancos** | PHP · PDO · Supabase · PostgreSQL · MySQL · MariaDB · Firebase | FitControl · Bravura Militar · Argus Black |
| **Qualidade e segurança** | Git · GitHub Actions · Vitest · testes automatizados · migrations · RLS · RBAC · CSRF · SAST | Testes, controles de acesso e pipelines de validação |
| **Dados** | Python · pandas · NumPy · scikit-learn · Matplotlib · Jupyter | Projeto de análise de dados |
| **Deploy e ambiente** | Vercel · Docker Compose · Cloudflare Wrangler | Publicação e configuração de aplicações |

<p>
  <img src="https://skillicons.dev/icons?i=ts,nextjs,react,tailwind,php,postgres,mysql,supabase,firebase,python,githubactions,vercel,docker,astro" alt="Tecnologias utilizadas nos projetos" />
</p>

### IA e ferramentas de trabalho

- **IA em produtos:** experiência com integração de modelos e recursos assistidos por IA em produtos próprios, incluindo Argus Black e módulos em evolução no Bravura Militar.
- **Assistentes de desenvolvimento:** Claude Code · OpenAI Codex · Google Antigravity.

**Em aprofundamento:** Playwright · NestJS · arquitetura e operação de serviços.

---

## 🔒 Engenharia privada

Também desenvolvo projetos cujo código não pode ser público. Eles complementam os repositórios acima e mostram aplicações em contextos mais próximos de produto e operação.

- **Argus Black** — SaaS multi-tenant de atendimento via WhatsApp, CRM e automações com IA. Trabalho com Next.js, TypeScript, Firebase, integrações, observabilidade e validações automatizadas.
- **Fábrica SCK Spark** — plataforma interna para criação de sites profissionais. A proposta é reutilizar infraestrutura e processos sem repetir a identidade visual de cada cliente, com geração isolada e etapas de QA técnico e visual.

O código é privado, mas posso apresentar as decisões de arquitetura, os desafios e as soluções adotadas em uma conversa técnica.

---

## ⚙️ Como eu trabalho

[![Pipeline: construir, testar, validar, refinar, documentar](assets/pipeline-v2.svg)](assets/pipeline-v2.svg)

Procuro deixar cada projeto compreensível e seguro para quem precisar dar continuidade:

- **Estrutura e documentação:** contexto, arquitetura, decisões e instruções de execução.
- **Qualidade:** testes automatizados, análise estática e verificações de build.
- **Entrega:** mudanças organizadas em branches e pull requests, com CI antes da integração.
- **Manutenção:** migrations versionadas, diagnósticos e registro das validações.

---

## 🎓 Formação

- **Análise e Desenvolvimento de Sistemas** — 3º semestre concluído.
- Estudos contínuos em arquitetura de software, segurança de aplicações e ecossistema TypeScript.

---

## 📫 Contato

[![Email](https://img.shields.io/badge/EMAIL-josephkrescher@gmail.com-090909?style=for-the-badge&logo=gmail&logoColor=FFD23F)](mailto:josephkrescher@gmail.com)
[![GitHub](https://img.shields.io/badge/GITHUB-ver_todos_os_projetos-090909?style=for-the-badge&logo=github&logoColor=FFD23F)](https://github.com/Alex5762?tab=repositories)

<div align="center">

[![BUILD → TEST → REFINE → SHIP](assets/footer-v2.svg)](assets/footer-v2.svg)

</div>
