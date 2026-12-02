<h2>Backend e automação de processos</h2>

Construo APIs, integrações e agentes de IA que rodam em infraestrutura que eu mesmo mantenho. Estudante de Análise e Desenvolvimento de Sistemas em São Paulo, procurando estágio ou vaga júnior em backend e automação.

Vim da engenharia industrial (usinagem CNC, desenho técnico, controle de qualidade). Isso aparece no jeito de trabalhar: tolerância definida antes da peça, verificação em vez de suposição, e processo escrito antes do código.

<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" width="32" height="32" alt="TypeScript" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" width="32" height="32" alt="Python" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nodejs/nodejs-original.svg" width="32" height="32" alt="Node.js" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original.svg" width="32" height="32" alt="PostgreSQL" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg" width="32" height="32" alt="Docker" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/redis/redis-original.svg" width="32" height="32" alt="Redis" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/traefikproxy/traefikproxy-original.svg" width="32" height="32" alt="Traefik" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg" width="32" height="32" alt="Linux" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/bash/bash-original.svg" width="32" height="32" alt="Shell" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/java/java-original.svg" width="32" height="32" alt="Java" />
</p>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyBmaWxsPSIjRkZGRkZGIiByb2xlPSJpbWciIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48dGl0bGU%2BTGlua2VkSW48L3RpdGxlPjxwYXRoIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2MtMS4xNDQgMC0yLjA2My0uOTI2LTIuMDYzLTIuMDY1IDAtMS4xMzguOTItMi4wNjMgMi4wNjMtMi4wNjMgMS4xNCAwIDIuMDY0LjkyNSAyLjA2NCAyLjA2MyAwIDEuMTM5LS45MjUgMi4wNjUtMi4wNjQgMi4wNjV6bTEuNzgyIDEzLjAxOUgzLjU1NVY5aDMuNTY0djExLjQ1MnpNMjIuMjI1IDBIMS43NzFDLjc5MiAwIDAgLjc3NCAwIDEuNzI5djIwLjU0MkMwIDIzLjIyNy43OTIgMjQgMS43NzEgMjRoMjAuNDUxQzIzLjIgMjQgMjQgMjMuMjI3IDI0IDIyLjI3MVYxLjcyOUMyNCAuNzc0IDIzLjIgMCAyMi4yMjIgMGguMDAzeiIvPjwvc3ZnPg%3D%3D)](https://www.linkedin.com/in/felipe54330/)
[![Repositórios](https://img.shields.io/badge/Repositorios-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Fer1pe?tab=repositories)

---

## O que eu construí

> [!NOTE]
> Três dos quatro projetos abaixo têm código fechado: há sócios envolvidos, cliente em operação e código de empresa. Em entrevista eu percorro arquitetura, decisões, trade-offs e limitações de cada um.

### Hi Scoot

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Código fechado](https://img.shields.io/badge/codigo-fechado-6E7781?style=flat-square)

Marketplace peer-to-peer de aluguel de patinetes elétricos, e-bikes e jetboards, onde sou o engenheiro de software. Construí o backend e o site: ciclo completo de locação em 16 telas (reserva, retirada, devolução com foto obrigatória, avaliação mútua), chat em tempo real que esconde telefone e e-mail até a reserva ser aceita, busca por proximidade em 5 km, lista de espera e verificação de identidade com aprovação por administrador.

A decisão central foi mover a autorização para o banco: Row Level Security valida a posse de cada reserva e de cada anúncio, em vez de confiar na aplicação. O MVP anterior, feito em no-code antes da minha entrada, permitia que qualquer usuário autenticado alcançasse o painel administrativo de outra pessoa. O backend novo elimina essa classe de falha por desenho, não por correção. Revisado contra o OWASP API Security Top 10, com inventário de dados (ROPA) e plano de resposta a incidente. Testes de banco com pgTAP e varredura de vulnerabilidade com Trivy rodando em integração contínua. Ainda não foi para produção.

### Orbia

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Docker Swarm](https://img.shields.io/badge/Docker%20Swarm-2496ED?style=flat-square&logo=docker&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Piloto](https://img.shields.io/badge/piloto-em%20operacao-1F883D?style=flat-square)

Atendimento ao cliente com agentes de IA para bares, restaurantes e casas de evento, feito sozinho. Um roteador classifica cada mensagem em 8 categorias de intenção e encaminha para 1 de 4 agentes especializados, cada um com memória própria e escalada para humano quando necessário. Aceita cinco tipos de entrada: texto, voz, imagem, PDF e planilha.

São 13 workflows e 2 painéis administrativos, sobre infraestrutura que eu provisiono e mantenho em Oracle Cloud com Docker Swarm, Traefik, Redis e Baserow. White-label por construção: nenhum nome de cliente no código, então o mesmo sistema se configura para outro estabelecimento.

```mermaid
flowchart LR
  A["Mensagem do cliente<br/>texto, voz, imagem, PDF, planilha"] --> B["Roteador<br/>8 intencoes"]
  B --> C["Agente 1"]
  B --> D["Agente 2"]
  B --> E["Agente 3"]
  B --> F["Agente 4"]
  C --> G["Memoria por agente"]
  D --> G
  E --> G
  F --> G
  G --> H["Escalada para humano"]
```

### jobbot

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Testes](https://img.shields.io/badge/testes-automatizados-1F883D?style=flat-square)
![Privado](https://img.shields.io/badge/repositorio-privado-6E7781?style=flat-square)

Automação de candidatura a vagas, em Python, com testes automatizados, templates de workflow e uma base de 36.696 vagas coletadas. Passou por auditoria de segurança do histórico inteiro: nenhuma chave de API em nenhum commit e nenhum dado pessoal versionado.

### Incomagri, estágio

![Código da empresa](https://img.shields.io/badge/codigo-da%20empresa-6E7781?style=flat-square)

Sistemas internos para diferentes departamentos. Fiz auditoria de segurança do portal de RH e corrigi as falhas encontradas, automatizei a leitura de custos de produto do ERP e construí um protótipo de sistema de gestão de garantias.

---

## Código público para ler

**[db-integration-node](https://github.com/Fer1pe/db-integration-node)** API REST em Node.js com autenticação JWT para controle de ferramentas.

**[Manipulacao-Dados-Pandas](https://github.com/Fer1pe/Manipulacao-Dados-Pandas)** Tratamento e análise exploratória de dados com pandas.

**[cafe_web](https://github.com/Fer1pe/cafe_web)** Site responsivo publicado na Vercel, feito com HTML, CSS e Bootstrap.

<details>
<summary><b>Da engenharia industrial, o que ainda uso</b></summary>

<br>

Leitura e elaboração de desenho técnico, metrologia e controle dimensional, programação de usinagem CNC e documentação de processo. Serve quando a automação encosta em chão de fábrica, em ERP de produção ou em controle de qualidade.

</details>

---

Procurando estágio ou vaga júnior em backend e automação, em São Paulo ou remoto no Brasil. Contato pelo LinkedIn.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Fer1pe/Fer1pe/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Fer1pe/Fer1pe/output/github-contribution-grid-snake.svg">
  <img alt="Grafico de contribuicoes animado em formato de cobrinha." src="https://raw.githubusercontent.com/Fer1pe/Fer1pe/output/github-contribution-grid-snake.svg">
</picture>
