<p align="center">
  <img src="./assets/header.svg" width="100%" alt="Felipe Costa, Desenvolvedor Backend & Dados Jr." />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/felipe-augusto-gon%C3%A7alves-da-costa-236462183/"><img src="https://img.shields.io/badge/LinkedIn-Felipe%20Costa-0A66C2?style=for-the-badge&labelColor=0b1220" alt="LinkedIn" /></a>
  <a href="mailto:felipeagcosta@hotmail.com"><img src="https://img.shields.io/badge/E--mail-Enviar%20mensagem-2dd4bf?style=for-the-badge&labelColor=0b1220" alt="E-mail" /></a>
</p>

## Sobre mim

Sou formado em Ciência da Computação pela Universidade Positivo e trabalho com **desenvolvimento backend e dados**: modelo o banco, construo a API, escrevo os testes e coloco em produção.

O que mais gosto é da parte que fica por trás da tela: regras de negócio e de acesso no próprio banco, integrações com APIs externas, concorrência e pipelines de CI no GitHub Actions. Há mais de 3 anos também atuo em suporte técnico e operações de produtos digitais na NH Distribuição, o que me deu prática em entender o problema do usuário antes de escrever código.

```python
class FelipeCosta:
    cargo = "Desenvolvedor Backend & Dados Jr."
    formacao = "Ciência da Computação · Universidade Positivo (2026)"
    local = "Araucária/PR · região de Curitiba"
    backend = ["Python", "FastAPI", "SQLAlchemy", "Node.js", "TypeScript"]
    dados = ["SQL", "PostgreSQL", "PL/pgSQL", "Supabase", "Power BI", "DAX"]
    qualidade = ["pytest", "pgTAP", "Playwright", "GitHub Actions", "Docker"]
    idiomas = {"inglês": "avançado (leitura técnica)", "espanhol": "intermediário"}
```

## Stack

<table>
  <tr>
    <th align="center">Backend</th>
    <th align="center">Bancos de dados</th>
    <th align="center">Front, DevOps e testes</th>
  </tr>
  <tr>
    <td align="center"><img src="https://skillicons.dev/icons?i=py,fastapi,nodejs,ts,java&perline=5" alt="Python, FastAPI, Node.js, TypeScript, Java" /></td>
    <td align="center"><img src="https://skillicons.dev/icons?i=postgres,supabase,mysql,sqlite&perline=4" alt="PostgreSQL, Supabase, MySQL, SQLite" /></td>
    <td align="center"><img src="https://skillicons.dev/icons?i=nextjs,react,docker,githubactions,vitest,git&perline=6" alt="Next.js, React, Docker, GitHub Actions, Vitest, Git" /></td>
  </tr>
</table>

<p align="center">
  <img src="https://img.shields.io/badge/SQLAlchemy-0b1220?style=flat-square" alt="SQLAlchemy" />
  <img src="https://img.shields.io/badge/Alembic-0b1220?style=flat-square" alt="Alembic" />
  <img src="https://img.shields.io/badge/Pydantic-0b1220?style=flat-square" alt="Pydantic" />
  <img src="https://img.shields.io/badge/pytest-0b1220?style=flat-square" alt="pytest" />
  <img src="https://img.shields.io/badge/PL%2FpgSQL-0b1220?style=flat-square" alt="PL/pgSQL" />
  <img src="https://img.shields.io/badge/RLS-0b1220?style=flat-square" alt="RLS" />
  <img src="https://img.shields.io/badge/pgTAP-0b1220?style=flat-square" alt="pgTAP" />
  <img src="https://img.shields.io/badge/Playwright-0b1220?style=flat-square" alt="Playwright" />
  <img src="https://img.shields.io/badge/Power%20BI-0b1220?style=flat-square" alt="Power BI" />
  <img src="https://img.shields.io/badge/DAX-0b1220?style=flat-square" alt="DAX" />
  <img src="https://img.shields.io/badge/Pandas-0b1220?style=flat-square" alt="Pandas" />
</p>

## Projetos em destaque

### Open Finance Dashboard · [repositório](https://github.com/FelipeAGCosta/open-finance-dashboard)

<a href="https://github.com/FelipeAGCosta/open-finance-dashboard">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FelipeAGCosta/open-finance-dashboard/main/docs/images/visao-geral-escuro.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/FelipeAGCosta/open-finance-dashboard/main/docs/images/visao-geral-claro.png" />
    <img src="https://raw.githubusercontent.com/FelipeAGCosta/open-finance-dashboard/main/docs/images/visao-geral-escuro.png" width="100%" alt="Open Finance Dashboard, tela de visão geral com dados fictícios do modo demonstração" />
  </picture>
</a>

Painel financeiro pessoal que roda só no computador do usuário. Sincroniza conta, cartão e investimentos pela API da **Pluggy** (Open Finance) de forma incremental e idempotente, classifica cada transação com regras em camadas e calcula a rentabilidade da carteira por **TWR e XIRR** comparada ao CDI e ao IPCA.

- **Backend:** Python 3.12, FastAPI, SQLAlchemy 2 e Alembic, com SQLite local; a sincronização grava tudo numa única transação.
- **Frontend:** React 19 e TypeScript strict, com tema claro/escuro e modo privacidade.
- **Qualidade:** mais de 270 testes (pytest e Vitest) só com dados sintéticos, ruff, ESLint e CI no GitHub Actions.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="./assets/minerecom.svg" width="100%" alt="MinerEcom: coletores, API Node.js e PostgreSQL" />
      <h3>MinerEcom</h3>
      <p>SaaS em produção, desenvolvido em dupla, que reúne produtos da <b>Amazon US</b> e do <b>eBay US</b> num catálogo único em PostgreSQL, com busca, comparação de ofertas e histórico de preço.</p>
      <ul>
        <li>Jobs de coleta distribuídos com <code>FOR UPDATE SKIP LOCKED</code>, lease e heartbeat.</li>
        <li>UPSERT idempotente, índices únicos parciais e 119 migrações versionadas.</li>
        <li>Node.js/Express, React, TypeScript, extensão Chrome, Docker e +2.500 testes no CI.</li>
      </ul>
      <sub>Código privado. Sucessor da <a href="https://github.com/FelipeAGCosta/Miner-Ecom">v1 em Python + Streamlit</a>.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="./assets/agenda.svg" width="100%" alt="Agenda: Next.js, PostgreSQL com RLS e API de prescrição" />
      <h3>Agenda e prescrições digitais</h3>
      <p>Sistema em uso por um consultório odontológico (cliente real): agenda pessoal e compartilhada com permissões, recados e prescrições digitais integradas a uma API externa.</p>
      <ul>
        <li>Autorização no próprio banco: controle de acesso por linha (<b>RLS</b>) e funções <b>PL/pgSQL</b>.</li>
        <li>Gravação transacional com controle de concorrência otimista.</li>
        <li>Testes de banco com <b>pgTAP</b>, E2E com <b>Playwright</b> e CI no GitHub Actions.</li>
      </ul>
      <sub>Next.js, TypeScript e Supabase. Código privado do cliente.</sub>
    </td>
  </tr>
</table>

### Mais projetos

| Projeto | O que é | Stack |
|---|---|---|
| [API de Pedidos com CI/CD](https://github.com/FelipeAGCosta/CI-CD-Fastapi-Demo) | API REST de pedidos com testes, lint como quality gate, migrações e deploy no Render | FastAPI · PostgreSQL · SQLAlchemy · Alembic · pytest · Docker · GitHub Actions |
| [Dashboard de Vendas](https://github.com/FelipeAGCosta/Dashboard-Vendas-Powerbi-Postgres) | Dataset do Kaggle carregado no PostgreSQL, modelado em views SQL e analisado no Power BI | PostgreSQL · SQL · Docker Compose · Power BI · DAX |
| [Catálogo de Mídias](https://github.com/FelipeAGCosta/Catalogo-Midias) | Projeto acadêmico: CRUD com filtros e paginação no padrão MVC | Java · Servlets/JSP · JDBC · MySQL · Maven · Tomcat |
| [Miner-Ecom v1](https://github.com/FelipeAGCosta/Miner-Ecom) | Primeira versão do MinerEcom: mineração de produtos Amazon ↔ eBay | Python · Streamlit · MySQL · Redis · eBay Browse API · Amazon SP-API |

Também desenvolvi o site e uma ficha de anamnese digital para o mesmo consultório (Astro e TypeScript): o PDF assinado é gerado no navegador, sem enviar dados de saúde a um servidor.

## Atividade no GitHub

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FelipeAGCosta/FelipeAGCosta/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/FelipeAGCosta/FelipeAGCosta/output/github-snake.svg" />
    <img src="https://raw.githubusercontent.com/FelipeAGCosta/FelipeAGCosta/output/github-snake-dark.svg" width="100%" alt="Animação da cobrinha percorrendo o gráfico de contribuições" />
  </picture>
</p>

## Contato

E-mail: **felipeagcosta@hotmail.com** · LinkedIn: [Felipe Augusto Gonçalves da Costa](https://www.linkedin.com/in/felipe-augusto-gon%C3%A7alves-da-costa-236462183/)

<p align="center">
  <img src="./assets/footer.svg" width="100%" alt="" />
</p>
