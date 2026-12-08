<!-- ============ HEADER ============ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:7dd3fc&height=230&section=header&text=Erick%20Santos&fontSize=64&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Agentes%20de%20IA%20%E2%80%A2%20Automa%C3%A7%C3%A3o%20%E2%80%A2%20Backend&descSize=20&descAlignY=58" alt="Erick Santos" />
</p>

<p align="center">
  <a href="https://github.com/ercksantos">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=900&color=7DD3FC&center=true&vCenter=true&width=640&lines=Construo+agentes+de+IA+que+vendem+no+WhatsApp;Arquiteturas+multiagente+com+n8n+%2B+LLMs;CRM%2C+APIs+e+integra%C3%A7%C3%B5es+de+ponta+a+ponta;Java+%2B+Spring+%7C+Node.js+%7C+Docker;Programar+%C3%A9+resolver+problemas." alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/erickps-dev"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://erickai.vercel.app"><img src="https://img.shields.io/badge/Erick.AI-0f172a?style=for-the-badge&logo=vercel&logoColor=7dd3fc" /></a>
  <a href="https://www.instagram.com/ericksantos.ai"><img src="https://img.shields.io/badge/@ericksantos.ai-E4405F?style=for-the-badge&logo=instagram&logoColor=white" /></a>
  <img src="https://komarev.com/ghpvc/?username=ercksantos&color=7dd3fc&style=for-the-badge&label=VISITAS" />
</p>

---

## 🧠 Sobre mim

```js
const erick = {
  papel:      "Desenvolvedor de IA & Automação · Full Stack",
  hoje:       "Agentes de IA para WhatsApp na Agência Yadah (desde abr/2025) + Erick.AI, minha empresa",
  base:       "Pelotas, RS 🇧🇷",
  formacao:   "Análise e Desenvolvimento de Sistemas",
  estudando:  ["Java avançado", "Spring Boot", "Microsserviços", "DevOps"],
  mentalidade:"Penso no resultado do negócio primeiro, no código depois.",
};
```

Sou programador de **processos e produtos**. Eu entro no problema do cliente, desenho o fluxo, escolho a ferramenta certa e entrego funcionando em produção: agentes de IA que atendem e vendem, CRMs que se organizam sozinhos, integrações que eliminam trabalho manual.

> *"Código limpo, integração adequada e automação não são detalhes, são padrões."*

---

## 🏆 Destaques

<table>
  <tr>
    <td align="center" width="33%">
      <h3>🥇</h3>
      <b>1º lugar · Crazy AI Talents</b><br/>
      <sub>Competição nacional de agentes de IA do DataCrazy (1ª edição, 2026). Construí todos os agentes e automações do case vencedor.</sub>
    </td>
    <td align="center" width="33%">
      <h3>✅</h3>
      <b>Homologado DataCrazy</b><br/>
      <sub>Certificação oficial na plataforma de CRM, aprovado com 92%.</sub>
    </td>
    <td align="center" width="33%">
      <h3>🤖</h3>
      <b>Dezenas de agentes em produção</b><br/>
      <sub>Atendimento, vendas, agendamento, cobrança e pós-venda para clínicas, escritórios, faculdades, varejo e infoprodutores.</sub>
    </td>
  </tr>
</table>

---

## ⚙️ O que eu entrego

<details open>
<summary><b>🤖 Agentes de IA para WhatsApp (multiagente)</b></summary>
<br/>

Arquitetura com **Roteador** (classifica a intenção, não conversa) e **Agentes Especialistas** de escopo fechado, cada um com roteiro de passos, tools e blindagens contra alucinação, perda de contexto e loop entre bots.

```mermaid
flowchart LR
    A[📱 Lead no WhatsApp] --> B{🧭 Roteador}
    B -->|vendas| C[💼 Especialista Comercial]
    B -->|suporte| D[🛟 Especialista Suporte]
    B -->|agenda| E[📅 Especialista Agenda]
    C & D & E --> F[(🗂️ CRM)]
    C & D & E --> G[🔧 Tools: APIs, ERP, Pix, agenda]
    C & D & E -.->|caso sensível| H[👤 Humano]
```

- Áudio (transcrição e respostas em voz), imagem e documentos
- Follow-up automático, transferência para humano, horário de atendimento
- Prompts no padrão próprio: identidade, tom, escopo (faz / não faz), regras de negócio, formatação para WhatsApp
</details>

<details>
<summary><b>🔄 Automação e integrações</b></summary>
<br/>

- Workflows **n8n** (queue mode, subworkflows, tratamento de erro) e fluxos nativos no **DataCrazy CRM**
- Integrações com **ERPs, gateways de pagamento (Asaas, Pix), e-commerce (Bling, Shopee), agendas (Cal.com)** e APIs REST em geral
- Cobrança automática, lembretes de renovação, relatórios diários, limpeza e organização de CRM em lote
- Servidores **MCP** para dar "braços" aos LLMs dentro do sistema do cliente
</details>

<details>
<summary><b>🧩 Backend, produtos e infraestrutura</b></summary>
<br/>

- APIs e sistemas com **Java/Spring** e **Node.js**
- Conciliação financeira: leitura de XML de NF-e, extratos OFX, rateio e planilhas
- Bots de Telegram, pipelines de IA para vídeo (transcrição, cortes, legendas)
- Infra própria em **VPS Linux com Docker + Dokploy + Traefik**: n8n em modo fila com Postgres e Redis, Evolution API, HTTPS, firewall e hardening
- Workflow de desenvolvimento **AI-first** com Claude Code, skills, subagentes e segundo cérebro em Obsidian
</details>

---

## 🛠️ Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,nodejs,js,ts,python,react,nextjs,html,css,tailwind&perline=11" />
  <br/>
  <img src="https://skillicons.dev/icons?i=docker,linux,ubuntu,postgres,redis,supabase,git,github,githubactions,vercel,cloudflare&perline=11" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" />
  <img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" />
  <img src="https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" />
  <br/>
  <img src="https://img.shields.io/badge/WhatsApp_API-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" />
  <img src="https://img.shields.io/badge/Evolution_API-0f172a?style=for-the-badge&logo=whatsapp&logoColor=25D366" />
  <img src="https://img.shields.io/badge/DataCrazy_CRM-7C3AED?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Telegram_Bots-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" />
  <img src="https://img.shields.io/badge/Dokploy-111827?style=for-the-badge&logo=docker&logoColor=white" />
</p>

---

## 🎯 Foco atual

- [x] Agentes multiagente em produção (n8n + DataCrazy)
- [x] Infra própria self-hosted com Docker e Dokploy
- [ ] Java avançado e ecossistema Spring 🔥
- [ ] Arquitetura de microsserviços e mensageria
- [ ] Pipelines CI/CD e observabilidade
- [ ] Agentes de voz (ligações com IA)
- [ ] Contribuições open source

---

## 📊 GitHub em números

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=ercksantos&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=7dd3fc&icon_color=7dd3fc&include_all_commits=true&count_private=true&locale=pt-br" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ercksantos&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=7dd3fc&langs_count=8&locale=pt-br" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=ercksantos&theme=tokyonight&hide_border=true&background=0d1117&ring=7dd3fc&fire=7dd3fc&currStreakLabel=7dd3fc&locale=pt_BR" />
</p>

<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=ercksantos&bg_color=0d1117&color=7dd3fc&line=1e3a8a&point=ffffff&area=true&hide_border=true" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ercksantos/ercksantos/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ercksantos/ercksantos/output/github-snake.svg" />
    <img alt="snake" src="https://raw.githubusercontent.com/ercksantos/ercksantos/output/github-snake-dark.svg" />
  </picture>
</p>

---

## 💡 O que me move

Acredito em **pensamento sistêmico** e **melhoria contínua**. Gosto de:

- 🧹 Escrever código que outra pessoa entende e mantém sem sofrer
- 📈 Projetar sistemas que escalam sem drama
- ⚡ Automatizar o repetitivo para o time focar no que importa
- 🤝 Aprender com a comunidade e compartilhar o que aprendo

---

## 🌐 Vamos conversar

Sempre aberto a papo sobre IA aplicada, automação, design de sistemas e oportunidades de colaboração.

<p align="center">
  <a href="https://www.linkedin.com/in/erickps-dev"><img src="https://img.shields.io/badge/LinkedIn-Conectar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://erickai.vercel.app"><img src="https://img.shields.io/badge/Site-Erick.AI-0f172a?style=for-the-badge&logo=googlechrome&logoColor=7dd3fc" /></a>
</p>

<p align="center"><b>Construir. Aprender. Melhorar. Repetir.</b></p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7dd3fc,50:1e3a8a,100:0f172a&height=120&section=footer" width="100%" />
