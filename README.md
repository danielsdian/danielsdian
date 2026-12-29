# Olá, eu sou o Daniel 👋

Sócio e Administrador de Negócios Imobiliários em Vinhedo/SP e cientista da computação. Desde 2016 cuido da administração patrimonial e das locações na **Sterzeck Imóveis**, e uso tecnologia para tirar o trabalho repetitivo do caminho: automação, integrações e, mais recentemente, conectores de IA para o dia a dia de uma imobiliária.

- 🏢 Administração de locações, finanças e TI corporativa na Sterzeck Imóveis
- 🧪 Antes: Qualidade de Software na IBM (2011–2014) e implantação de WMS na SSI Schäfer
- 🎓 Bacharel em Ciência da Computação (Universidade Paulista), Tecnólogo em Gestão de Negócios Imobiliários (Universidade Anhembi Morumbi), especialização em Direito Imobiliário (Universidade Paulista) e MBA Executivo em Gestão de Projetos (FGV)
- 📜 Certificações: Discovering Bank Account Administration e Overview of Financials in SAP S/4HANA (Record of Achievement), Power BI: Formação Básica, Fing IT Professional e Duolingo English Fluency: Expert (Estimated)
- 🌎 Português e inglês
- 🔗 [LinkedIn](https://www.linkedin.com/in/danielsdian)

## 🚀 Projetos em destaque

### 🏢 Conectores MCP para imobiliárias

Conectores [MCP](https://modelcontextprotocol.io) que dão ao Claude acesso aos sistemas de uma imobiliária. Cada um vive no próprio repositório, com releases, imagens Docker e extensão `.mcpb` próprias. A leitura mascara dados pessoais (LGPD) antes de chegarem ao modelo, e a escrita, onde existe, vem desligada por padrão, sempre com prévia, confirmação e auditoria.

| Repositório | O que faz | Selos |
| :---- | :---- | :---- |
| [mcp-superlogica-imobiliarias](https://github.com/danielsdian/mcp-superlogica-imobiliarias) | **ERP Superlógica**: contratos, imóveis, cobranças, repasses e financeiro, com escrita opcional. Também publica o núcleo comum [`@danielsdian/mcp-core`](https://www.npmjs.com/package/@danielsdian/mcp-core) | [![OpenSSF Best Practices](https://www.bestpractices.dev/projects/18159/badge)](https://www.bestpractices.dev/projects/18159) [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/danielsdian/mcp-superlogica-imobiliarias/badge)](https://scorecard.dev/viewer/?uri=github.com/danielsdian/mcp-superlogica-imobiliarias) [![Glama](https://glama.ai/mcp/servers/danielsdian/mcp-superlogica-imobiliarias/badges/score.svg)](https://glama.ai/mcp/servers/danielsdian/mcp-superlogica-imobiliarias) |
| [mcp-whatsapp](https://github.com/danielsdian/mcp-whatsapp) | **WhatsApp**, somente leitura: conversas, buscas, pendências e rascunhos de resposta | [![OpenSSF Best Practices](https://www.bestpractices.dev/projects/18575/badge)](https://www.bestpractices.dev/projects/18575) [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/danielsdian/mcp-whatsapp/badge)](https://scorecard.dev/viewer/?uri=github.com/danielsdian/mcp-whatsapp) [![Glama](https://glama.ai/mcp/servers/danielsdian/mcp-whatsapp/badges/score.svg)](https://glama.ai/mcp/servers/danielsdian/mcp-whatsapp) |
| [mcp-google-contatos](https://github.com/danielsdian/mcp-google-contatos) | **Google Contatos**: busca na agenda, compara com o cadastro do ERP e, com a escrita ligada, cria e corrige contatos | [![OpenSSF Best Practices](https://www.bestpractices.dev/projects/18576/badge)](https://www.bestpractices.dev/projects/18576) [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/danielsdian/mcp-google-contatos/badge)](https://scorecard.dev/viewer/?uri=github.com/danielsdian/mcp-google-contatos) [![Glama](https://glama.ai/mcp/servers/danielsdian/mcp-google-contatos/badges/score.svg)](https://glama.ai/mcp/servers/danielsdian/mcp-google-contatos) |
| [mcp-scaza](https://github.com/danielsdian/mcp-scaza) | **Scaza**: débitos e contas de consumo dos imóveis (água, energia, IPTU, condomínio) | [![OpenSSF Best Practices](https://www.bestpractices.dev/projects/18577/badge)](https://www.bestpractices.dev/projects/18577) [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/danielsdian/mcp-scaza/badge)](https://scorecard.dev/viewer/?uri=github.com/danielsdian/mcp-scaza) [![Glama](https://glama.ai/mcp/servers/danielsdian/mcp-scaza/badges/score.svg)](https://glama.ai/mcp/servers/danielsdian/mcp-scaza) |

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

### [🚗 mcp-obd2](https://github.com/danielsdian/mcp-obd2)

Telemetria do carro, somente leitura, por um adaptador OBD-II Bluetooth LE: um app Android coleta e um servidor MCP transforma as viagens em insights. Em desenvolvimento inicial, ainda sem falar com um carro.

[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/18806/badge)](https://www.bestpractices.dev/projects/18806) [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/danielsdian/mcp-obd2/badge)](https://scorecard.dev/viewer/?uri=github.com/danielsdian/mcp-obd2) [![Glama](https://glama.ai/mcp/servers/danielsdian/mcp-obd2/badges/score.svg)](https://glama.ai/mcp/servers/danielsdian/mcp-obd2) ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)

### [🌈 ColorfulAndConcise](https://github.com/danielsdian/ColorfulAndConcise)

Suíte de personalização para [AIOStreams](https://github.com/Viren070/AIOStreams) e mpv: formatadores de streams em inglês e PT-BR, ranking de releases em português (grupos, dublado, dual áudio e legendas), lista de regex PT-BR, filtros rápidos, sete skins CSS e configurações de mpv com shaders e perfis HDR. Os formatadores, as skins Netflix e Apple TV e o ranking PT-BR estão no [AIOStreams Community](https://community.aiostreams.org/u/sterzeck).

[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/18074/badge)](https://www.bestpractices.dev/projects/18074) [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/danielsdian/ColorfulAndConcise/badge)](https://scorecard.dev/viewer/?uri=github.com/danielsdian/ColorfulAndConcise) ![JSON](https://img.shields.io/badge/JSON-000000?logo=json&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-663399?logo=css&logoColor=white) ![Lua](https://img.shields.io/badge/Lua-2C2D72?logo=lua&logoColor=white) ![mpv](https://img.shields.io/badge/mpv-691F69?logo=mpv&logoColor=white)

## 📊 Contribuições em 3D

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile-3d-contrib/profile-night-green.svg">
  <img alt="Gráfico 3D das contribuições de danielsdian no GitHub" src="./profile-3d-contrib/profile-green-animate.svg">
</picture>

## 🛠️ Ferramentas do dia a dia

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white) ![Microsoft 365](https://img.shields.io/badge/Microsoft_365-0078D4) ![Power BI](https://img.shields.io/badge/Power_BI-F2C811) ![VS Code](https://img.shields.io/badge/VS_Code-007ACC)

---

<details>
<summary>🇺🇸 In English</summary>

Partner and Real Estate Business Manager in Vinhedo, Brazil, and computer scientist. Since 2016 I have run property and rental management at **Sterzeck Imóveis**, using technology to take repetitive work off the table: automation, integrations and, more recently, AI connectors for the daily work of a real-estate agency.

- Rental management, finance and corporate IT at Sterzeck Imóveis
- Before: Software Quality at IBM (2011–2014) and WMS implementation at SSI Schäfer
- B.Sc. in Computer Science (Universidade Paulista), Technology degree in Real Estate Business Management (Universidade Anhembi Morumbi), specialization in Real Estate Law (Universidade Paulista) and Executive MBA in Project Management (FGV)
- Certifications: Discovering Bank Account Administration and Overview of Financials in SAP S/4HANA (Record of Achievement), Power BI: Formação Básica, Fing IT Professional and Duolingo English Fluency: Expert (Estimated)
- Portuguese and English
- [LinkedIn](https://www.linkedin.com/in/danielsdian)

**MCP connectors for real-estate agencies**, each in its own repository with its own releases, Docker images and `.mcpb` extension. Reads mask personal data (LGPD) before it reaches the model; writes, where they exist, are off by default and always go through preview, confirmation and audit.

- [mcp-superlogica-imobiliarias](https://github.com/danielsdian/mcp-superlogica-imobiliarias): **Superlógica ERP** (contracts, properties, charges, owner payouts and finance), with optional writes. Also publishes the shared core [`@danielsdian/mcp-core`](https://www.npmjs.com/package/@danielsdian/mcp-core). [![Glama](https://glama.ai/mcp/servers/danielsdian/mcp-superlogica-imobiliarias/badges/score.svg)](https://glama.ai/mcp/servers/danielsdian/mcp-superlogica-imobiliarias)
- [mcp-whatsapp](https://github.com/danielsdian/mcp-whatsapp): **WhatsApp**, read-only (conversations, search, unanswered chats and reply drafts). [![Glama](https://glama.ai/mcp/servers/danielsdian/mcp-whatsapp/badges/score.svg)](https://glama.ai/mcp/servers/danielsdian/mcp-whatsapp)
- [mcp-google-contatos](https://github.com/danielsdian/mcp-google-contatos): **Google Contacts** (search, comparison with the ERP records and, with writes on, contact creation and fixes). [![Glama](https://glama.ai/mcp/servers/danielsdian/mcp-google-contatos/badges/score.svg)](https://glama.ai/mcp/servers/danielsdian/mcp-google-contatos)
- [mcp-scaza](https://github.com/danielsdian/mcp-scaza): **Scaza** (debts and utility bills of rental properties: water, power, property tax, condo fees). [![Glama](https://glama.ai/mcp/servers/danielsdian/mcp-scaza/badges/score.svg)](https://glama.ai/mcp/servers/danielsdian/mcp-scaza)

**[mcp-obd2](https://github.com/danielsdian/mcp-obd2):** read-only car telemetry over a Bluetooth LE OBD-II adapter: an Android app collects and an MCP server turns trips into insights. Early development, nothing talks to a car yet. [![Glama](https://glama.ai/mcp/servers/danielsdian/mcp-obd2/badges/score.svg)](https://glama.ai/mcp/servers/danielsdian/mcp-obd2)

**[ColorfulAndConcise](https://github.com/danielsdian/ColorfulAndConcise):** customization suite for AIOStreams and mpv: stream formatters in English and PT-BR, Portuguese release rankings (groups, dubs, dual audio and subtitles), a PT-BR regex list, quick filters, seven CSS skins and mpv configs with shaders and HDR profiles. The formatters, the Netflix and Apple TV skins and the PT-BR ranking are on the [AIOStreams Community](https://community.aiostreams.org/u/sterzeck).

</details>
