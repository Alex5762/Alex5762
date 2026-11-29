<p align="center">
  <img src="./assets/hero-v2.svg" width="100%" alt="Joseph Alexsander — Desenvolvedor Full-stack" />
</p>

<p align="center">
  <img src="./assets/status-bar.svg" width="100%" alt="Aberto a oportunidades de estágio" />
</p>

<p align="center">
  <a href="#-projetos-em-destaque">📦 PROJETOS</a> ·
  <a href="#-stack">🛠️ STACK</a> ·
  <a href="#-como-eu-trabalho">⚙️ PROCESSO</a> ·
  <a href="#-contato">📫 CONTATO</a>
</p>

---

## 👋 Sobre

Estudante de **Análise e Desenvolvimento de Sistemas** (3º semestre) construindo sistemas web completos — do modelagem de banco ao deploy com CI. Meu foco não é só fazer funcionar: cada projeto público aqui passa por **construir → testar → validar → refinar → documentar**, com segurança levada a sério desde o primeiro commit.

Hoje aprofundando em **TypeScript, React/Next.js, Tailwind e Prisma** para levar o mesmo padrão dos meus projetos em PHP para o ecossistema JavaScript.

## 📦 Projetos em destaque

| Projeto | Stack | O que demonstra | Status |
| --- | --- | --- | --- |
| [**Academia Alunos CRUD**](https://github.com/Alex5762/academia-alunos-crud) | PHP · MySQL · PDO | Auth + RBAC, CSRF, auditoria append-only SHA-256, rate limit | ![top language](https://img.shields.io/github/languages/top/Alex5762/academia-alunos-crud?style=flat-square&color=FFD23F) ![last commit](https://img.shields.io/github/last-commit/Alex5762/academia-alunos-crud?style=flat-square&color=3fb950) |
| [**Análise de Dados — 2ª Guerra**](https://github.com/Alex5762/meu-tcc) | Python · pandas · scikit-learn | ETL de 178 mil registros (THOR), outliers via IQR, regressão logística | ![top language](https://img.shields.io/github/languages/top/Alex5762/meu-tcc?style=flat-square&color=FFD23F) ![last commit](https://img.shields.io/github/last-commit/Alex5762/meu-tcc?style=flat-square&color=3fb950) |
| [**Análise de Dados IBGE**](https://github.com/Alex5762/trabalho-de-analise-de-dados-em-python) | Python · Jupyter · Colab | Indicadores do IBGE (setores G, I e Q) com pandas e matplotlib | ![top language](https://img.shields.io/github/languages/top/Alex5762/trabalho-de-analise-de-dados-em-python?style=flat-square&color=FFD23F) |
| [**Login 3D Animado**](https://github.com/Alex5762/Pagina-de-login-3D-animado) | TypeScript · CSS | Microinterações, responsividade e acabamento de interface | ![top language](https://img.shields.io/github/languages/top/Alex5762/Pagina-de-login-3D-animado?style=flat-square&color=FFD23F) |
| [**Escola Vaga-Lume**](https://github.com/Alex5762/Escola-vaga-lume-) | Astro | Site institucional leve, responsivo e otimizado para SEO | ![top language](https://img.shields.io/github/languages/top/Alex5762/Escola-vaga-lume-?style=flat-square&color=FFD23F) |

> Trabalhos comerciais para clientes permanecem privados por contrato — arquitetura e decisões técnicas posso apresentar em entrevista.

<details>
<summary><b>🔍 Aprofundar: Academia Alunos CRUD</b> — o projeto mais completo em back-end</summary>

<br/>

Sistema de gestão de academia com foco em **segurança aplicada de verdade**, não só teoria:

- **Autenticação**: sessões protegidas, token CSRF, expiração e revogação persistente por versão da conta — sessões antigas não voltam a funcionar após troca de senha.
- **Autorização (RBAC)**: perfis Administrador, Gestor e Operador verificados no servidor, primeiro acesso com troca obrigatória de senha.
- **Auditoria append-only** com encadeamento SHA-256 protegido por triggers — impossível alterar histórico sem romper a cadeia.
- **Rate limit persistente** por e-mail + origem, com tentativas armazenadas como hash (sem expor dado sensível).
- **Migrations numeradas e versionadas** + CI no GitHub Actions validando sintaxe, RBAC, migrations e integridade transacional em **MySQL 8.0 e MariaDB 10.11**.
- CRUD de alunos, catálogo de planos com snapshots contratados e matrículas com cálculo temporal e detecção de sobreposição.

</details>

<details>
<summary><b>🔍 Aprofundar: Análise de Dados — 2ª Guerra (TCC)</b> — o lado dados/ciência</summary>

<br/>

Pipeline completo de ciência de dados sobre o dataset oficial **THOR** (Theater History of Operations Reports, 178 mil+ missões aéreas da WWII):

1. **ETL**: extração, limpeza, tradução de colunas e normalização de datas.
2. **Anomalias**: detecção e remoção de outliers via intervalo interquartil (IQR).
3. **AED**: estatística descritiva, agrupamentos e consultas SQL embarcadas (`pandasql`).
4. **Visualização**: evolução temporal e recortes por setor/região em matplotlib.
5. **Machine Learning**: regressão logística (scikit-learn) prevendo a origem das operações aéreas — 100% offline, sem dependência de serviços externos.

</details>

## 🛠️ Stack

<p align="center">
  <img src="./assets/stack-panel.svg" width="100%" alt="Barras de proficiência por tecnologia" />
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,php,postgres,mysql,html,css,js,ts,astro,git,githubactions" alt="Python, PHP, PostgreSQL, MySQL, HTML, CSS, JS, TS, Astro, Git e GitHub Actions" />
</p>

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
