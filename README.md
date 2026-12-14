## Olá, eu sou o Lucas 👋

Graduando em **Ciência da Computação** na **UFAM**, com foco em desenvolvimento **back end**, **APIs REST** e **bancos de dados**.

Gosto de projetos que unem teoria e prática — do escalonamento de threads e armazenamento em disco a microsserviços e agentes baseados em LLMs locais.

---

### Projetos principais

**[smart-notes-gc](https://github.com/L-200/smart-notes-gc)** · `TypeScript` `Express` `Prisma` `MySQL` `Docker`<br>
API REST para gerenciamento de notas pessoais construída com foco em Gerência de Configuração. Inclui persistência com Prisma ORM e migrations em MySQL, Dockerfile _multi-stage_ e orquestração via Docker Compose com _healthchecks_, pipelines de CI/CD no GitHub Actions, testes automatizados com Vitest e padronização com ESLint e Prettier.

**[nota-secreta](https://github.com/L-200/nota-secreta)** · `Python` `Phi-3.5` `GGUF`<br>
Agente autônomo para o jogo _Nota Secreta_ (variação de Dixit com músicas brasileiras), combinando um modelo de linguagem local (Phi-3.5-mini-instruct) a camadas de _fallback_ heurístico para garantir resiliência em ambiente multiagente. Usa _few-shot_ e saída em JSON estrito com índices posicionais para reduzir alucinações, além de logs por `run_id` para analisar o desempenho da LLM frente aos fallbacks.

**[free-code-camp-5APIs](https://github.com/L-200/free-code-camp-5APIs)** · `Node.js` `Express` `MongoDB` `Mongoose`<br>
Cinco microsserviços REST autônomos desenvolvidos na certificação _Back End Development and APIs_ do freeCodeCamp: Timestamp, Request Header Parser, URL Shortener, Exercise Tracker e File Metadata. Cobre persistência com MongoDB e Mongoose, filtros por intervalo de datas e limite, validação de URLs via consulta DNS (`dns.lookup`), redirecionamentos `302` e upload de arquivos com Multer.

**[ryusei_cafe](https://github.com/L-200/ryusei_cafe)** · `Java` `PostgreSQL` `Maven`<br>
Sistema de gestão de um Manga Café com interface gráfica em Swing e modo CLI, evoluindo de persistência em memória para PostgreSQL. Aplica o padrão DAO com JDBC e _Prepared Statements_, modelagem orientada a objetos refletida no esquema relacional, controle transacional de vendas e estoque e inicialização automática do banco via `init.sql`.

**[Banco_de_Dados_tp1](https://github.com/L-200/Banco_de_Dados_tp1)** · `Python` `PostgreSQL` `Docker`<br>
Pipeline ETL que processa o dataset de produtos da Amazon (SNAP) e carrega os dados em PostgreSQL sobre um esquema projetado _bottom-up_ e normalizado até a 4FN, acompanhado de um dashboard de consultas.

**[Banco_de_Dados_tp2](https://github.com/L-200/Banco_de_Dados_tp2)** · `C++17` `GNU Make` `Docker`<br>
Armazenamento e consulta de artigos científicos em memória secundária, com arquivo de dados organizado em hashing de endereçamento aberto e índices em Árvore B+ (primário por ID e secundário por título).

**[trabalhos_praticos_SO](https://github.com/L-200/trabalhos_praticos_SO)** · `C` `Python`<br>
Trabalhos práticos de Sistemas Operacionais I: resolução de _race conditions_ (leitores × escritores, produtores × consumidores) com semáforos e análise de ganho de desempenho com threads em multiplicação matricial, produto escalar e simulação de servidor web, com gráficos gerados em Python.

---

### Tecnologias

**Linguagens** — C, C++17, Python, Java, JavaScript, TypeScript<br>
**Back end** — Node.js, Express, Prisma, APIs REST, JDBC, Multer<br>
**Bancos de dados** — PostgreSQL, MySQL, MongoDB, Mongoose, ETL, modelagem relacional, hashing, Árvore B+<br>
**IA e sistemas** — LLMs locais (GGUF), engenharia de prompts, concorrência (threads e semáforos)<br>
**Ferramentas** — Docker, Docker Compose, Git, GitHub Actions, Vitest, ESLint, Maven, npm, GNU Make

---

> _"Aprender é a única coisa que a mente nunca se cansa, nunca tem medo e nunca se arrepende"_ — Leonardo da Vinci

<sub><a href="https://www.linkedin.com/in/lucas-pereira-5629bb318/">LinkedIn</a> · <a href="mailto:lucasscpereira14@gmail.com">lucasscpereira14@gmail.com</a></sub>
