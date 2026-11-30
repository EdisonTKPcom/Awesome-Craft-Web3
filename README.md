<div align="center">

# Awesome Craft Web3 [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open-source DEX protocol code, self-custody software, indexers, frameworks and Blockchain infrastructure.

![Tools](https://img.shields.io/badge/tools-17-6366f1?style=for-the-badge)
[![Categories](https://img.shields.io/badge/categories-6-0ea5e9?style=for-the-badge)](#contents)
[![Combined stars](https://img.shields.io/badge/combined_stars-92.1k-f59e0b?style=for-the-badge&logo=github)](#-leaderboard)
[![Stars](https://img.shields.io/github/stars/EdisonTKPcom/Awesome-Craft-Web3?style=for-the-badge&color=22c55e)](https://github.com/EdisonTKPcom/Awesome-Craft-Web3/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/EdisonTKPcom/Awesome-Craft-Web3?style=for-the-badge&color=ec4899)](https://github.com/EdisonTKPcom/Awesome-Craft-Web3/commits/main)

</div>

Deploying forked DeFi code needs independent audits and carries real financial risk. This list is not investment, trading or yield advice.

Deploying or forking DeFi and trading protocol code carries real financial risk. Bugs, economic design failures, oracle issues, key compromise and chain reorganizations can cause irreversible loss of funds. Code being public is not an audit. If you deploy contracts that will hold or route value, get an independent security audit, write tests and incident procedures, and do not treat this list as investment, trading or yield advice. Some repositories use BUSL or grant no copyright licence at all; those are not freely forkable for commercial or production use until a change date, grant or conversion applies. Execution clients, chain-specific SDKs and security tools are covered in more depth in the Ethereum, BSC, Solana and Hyperliquid lists.

## Contents

- [Dashboard](#dashboard)
- [DEX and AMM protocol code](#dex-and-amm-protocol-code)
- [Perpetual and order-book style protocol code](#perpetual-and-order-book-style-protocol-code)
- [Self-custody accounts](#self-custody-accounts)
- [Indexers and explorers](#indexers-and-explorers)
- [Development frameworks and languages](#development-frameworks-and-languages)
- [Self-hostable infrastructure](#self-hostable-infrastructure)
- [Related lists](#related-lists)
- [Star history](#star-history)


## Dashboard

<table>
<tr>
<td align="center"><h2>17</h2>listed projects</td>
<td align="center"><h2>6</h2>categories</td>
<td align="center"><h2>92.1k</h2>combined GitHub stars</td>
<td align="center"><h2>29.4k</h2>combined forks</td>
<td align="center"><h2>14/17</h2>pushed in the last 30 days</td>
<td align="center"><h2>7</h2>languages</td>
</tr>
</table>

**FACT** (snapshot taken 2026-11-15, GitHub API): 17 listed projects, 17 of them on GitHub with public repository statistics. Official documentation and other non-GitHub entries are listed but have no stars, forks or push dates.

**ESTIMATE**: 92.1k combined GitHub stars and 29.4k combined forks, summed from those API counts on the snapshot date. Live star badges next to GitHub entries may differ.

### 🏆 Leaderboard

<table>
<tr><th>Rank</th><th>Project</th><th>Kind</th><th align="right">Stars</th><th></th></tr>
<tr><td align="center">🥇</td><td><b>Solidity</b></td><td>Contract language</td><td align="right">25.8k</td><td><code>████████████████████</code></td></tr>
<tr><td align="center">🥈</td><td><b>Kubo</b></td><td>IPFS node</td><td align="right">17.2k</td><td><code>█████████████</code></td></tr>
<tr><td align="center">🥉</td><td><b>Foundry</b></td><td>EVM toolchain</td><td align="right">10.8k</td><td><code>████████</code></td></tr>
<tr><td align="center">4</td><td><b>Hardhat</b></td><td>EVM toolchain</td><td align="right">8.5k</td><td><code>███████</code></td></tr>
<tr><td align="center">5</td><td><b>Vyper</b></td><td>Contract language</td><td align="right">5.2k</td><td><code>████</code></td></tr>
<tr><td align="center">6</td><td><b>Uniswap v3 core</b></td><td>AMM contracts</td><td align="right">5.1k</td><td><code>████</code></td></tr>
<tr><td align="center">7</td><td><b>Blockscout</b></td><td>Block explorer</td><td align="right">4.8k</td><td><code>████</code></td></tr>
<tr><td align="center">8</td><td><b>Uniswap v2 core</b></td><td>AMM contracts</td><td align="right">3.4k</td><td><code>███</code></td></tr>
<tr><td align="center">9</td><td><b>The Graph Node</b></td><td>Indexer</td><td align="right">3.2k</td><td><code>██</code></td></tr>
<tr><td align="center">10</td><td><b>Uniswap v4 core</b></td><td>AMM contracts</td><td align="right">2.6k</td><td><code>██</code></td></tr>
</table>


### Stars by category

```mermaid
pie showData
    title Combined GitHub stars by category
    "DEX and AMM protocol code" : 12629
    "Perpetual and order-book style protocol code" : 449
    "Self-custody accounts" : 2192
    "Indexers and explorers" : 9378
    "Development frameworks and languages" : 50241
    "Self-hostable infrastructure" : 17185
```

### Licences

![Custom](https://img.shields.io/badge/Custom-8-64748b?style=flat-square) ![GPL-3.0](https://img.shields.io/badge/GPL--3.0-4-64748b?style=flat-square) ![Apache-2.0](https://img.shields.io/badge/Apache--2.0-2-64748b?style=flat-square) ![None](https://img.shields.io/badge/None-1-64748b?style=flat-square) ![LGPL-3.0](https://img.shields.io/badge/LGPL--3.0-1-64748b?style=flat-square) ![MIT](https://img.shields.io/badge/MIT-1-64748b?style=flat-square)

"Custom" or "None" means GitHub could not match a standard SPDX licence, often because of extra terms or an undeclared licence. Read the project licence before you use it commercially.

## DEX and AMM protocol code

- [Balancer v2](https://github.com/balancer/balancer-v2-monorepo) - Smart contracts and related packages for Balancer v2. Check sub-packages for any licence exceptions. Newly flagged: the GitHub repository is archived (checked 2026-11-30). ![Stars](https://img.shields.io/github/stars/balancer/balancer-v2-monorepo?style=flat-square&label=%E2%AD%90)
- [Balancer v3](https://github.com/balancer/balancer-v3-monorepo) - Smart contracts and related packages for Balancer v3. Confirm package-level licence files before redistribution. Newly flagged: the GitHub repository is archived (checked 2026-11-30). ![Stars](https://img.shields.io/github/stars/balancer/balancer-v3-monorepo?style=flat-square&label=%E2%AD%90)
- [Curve contracts](https://github.com/curvefi/curve-contract) - Historical Curve pool contract source. The repository licence states that, except where a specific file header says otherwise, the material is published for informational purposes only and no licence is granted. Do not treat this repository as freely forkable open-source protocol code. ![Stars](https://img.shields.io/github/stars/curvefi/curve-contract?style=flat-square&label=%E2%AD%90)
- [Uniswap v2 core](https://github.com/Uniswap/v2-core) - Core smart contracts for the Uniswap v2 constant-product AMM. ![Stars](https://img.shields.io/github/stars/Uniswap/v2-core?style=flat-square&label=%E2%AD%90)
- [Uniswap v3 core](https://github.com/Uniswap/v3-core) - Core contracts for the Uniswap v3 concentrated-liquidity AMM. Uniswap Labs states that v3 has converted to a GNU GPL after launching under BUSL 1.1. The repository LICENSE file may still show the original BUSL text; re-read the repo and Labs documentation before a commercial fork. ![Stars](https://img.shields.io/github/stars/Uniswap/v3-core?style=flat-square&label=%E2%AD%90)
- [Uniswap v4 core](https://github.com/Uniswap/v4-core) - Core contracts for Uniswap v4. Licence is a mix of BUSL-1.1 and MIT, stated per file. Uniswap Labs documents that BUSL limits commercial or production use until 15 June 2027, after which it converts to MIT, unless an Additional Use Grant applies. v4 is not freely forkable for production use under BUSL until then. ![Stars](https://img.shields.io/github/stars/Uniswap/v4-core?style=flat-square&label=%E2%AD%90)

## Perpetual and order-book style protocol code

- [dYdX v4 chain](https://github.com/dydxprotocol/v4-chain) - The v4 Cosmos-based protocol stack for dYdX. The licence grants AGPL-3.0 subject to applicable law and the v4 Terms of Use at dydx.exchange/legal, and states that rights terminate if those laws are violated in your use. ![Stars](https://img.shields.io/github/stars/dydxprotocol/v4-chain?style=flat-square&label=%E2%AD%90)
- [GMX Synthetics](https://github.com/gmx-io/gmx-synthetics) - Contracts for GMX synthetics. The LICENSE file fetched during research was still BUSL 1.1, with a stated Change Date of 31 August 2026 or an ENS record and a Change License of GPL-2.0-or-later. Confirm the current LICENSE and ENS records before treating a version as GPL or using it in production. ![Stars](https://img.shields.io/github/stars/gmx-io/gmx-synthetics?style=flat-square&label=%E2%AD%90)

## Self-custody accounts

- [Safe Smart Account](https://github.com/safe-fndn/safe-smart-account) - Smart-contract account formerly known as Gnosis Safe, used for multi-signature and programmable self-custody. This is account contract source, not a custodial service. Deployment, modules and UI products may have additional terms. ![Stars](https://img.shields.io/github/stars/safe-fndn/safe-smart-account?style=flat-square&label=%E2%AD%90)

## Indexers and explorers

- [Blockscout](https://github.com/blockscout/blockscout) - A full-featured block explorer you can self-host. Licence depends on version: official docs say backend v11.0 and frontend v2.8 onward use a source-available licence that requires a commercial licence for paid hosting, RaaS bundling or distributing derivatives for a fee, plus attribution. Older tags up to backend v10.2.0 were GPL-3.0. Do not describe current Blockscout as plain GPL-3.0. ![Stars](https://img.shields.io/github/stars/blockscout/blockscout?style=flat-square&label=%E2%AD%90)
- [Otterscan](https://github.com/otterscan/otterscan) - A lightweight, self-hostable Ethereum explorer UI, typically pointed at an Erigon or compatible node. ![Stars](https://img.shields.io/github/stars/otterscan/otterscan?style=flat-square&label=%E2%AD%90)
- [The Graph Node](https://github.com/graphprotocol/graph-node) - The node that indexes chain data into subgraphs you can query. Hosted Graph network services are separate products with their own terms. ![Stars](https://img.shields.io/github/stars/graphprotocol/graph-node?style=flat-square&label=%E2%AD%90)

## Development frameworks and languages

- [Foundry](https://github.com/foundry-rs/foundry) - A Rust-based Ethereum development toolkit including forge, cast, anvil and chisel, dual-licensed MIT or Apache-2.0. Deeper Ethereum tooling is listed in Awesome Craft Ethereum. ![Stars](https://img.shields.io/github/stars/foundry-rs/foundry?style=flat-square&label=%E2%AD%90)
- [Hardhat](https://github.com/NomicFoundation/hardhat) - A JavaScript and TypeScript contract development environment. Confirm the licence of any plugin you use; the monorepo says to see each package licence file. ![Stars](https://img.shields.io/github/stars/NomicFoundation/hardhat?style=flat-square&label=%E2%AD%90)
- [Solidity](https://github.com/argotorg/solidity) - The Solidity compiler, solc. This is a compiler, not a full framework. ![Stars](https://img.shields.io/github/stars/argotorg/solidity?style=flat-square&label=%E2%AD%90)
- [Vyper](https://github.com/vyperlang/vyper) - A Python-like contract language and compiler. ![Stars](https://img.shields.io/github/stars/vyperlang/vyper?style=flat-square&label=%E2%AD%90)

## Self-hostable infrastructure

- [Kubo](https://github.com/ipfs/kubo) - The Go IPFS implementation, used to run an IPFS node. Some older contributions are MIT-only; later contributions are dual MIT and Apache-2.0. Read the repository licence file for the path you ship. ![Stars](https://img.shields.io/github/stars/ipfs/kubo?style=flat-square&label=%E2%AD%90)

## Related lists

Other lists in the Awesome Craft series:

- [Awesome Craft](https://github.com/EdisonTKPcom/Awesome-Craft) - A curated list of open-source, self-hostable alternatives to popular SaaS tools.
- [Awesome Craft 3DPrinting](https://github.com/EdisonTKPcom/Awesome-Craft-3DPrinting) - A curated list of open-source 3D printing tools, including slicers, firmware, printer hosts, CAD and model tools, mesh repair, printer designs, resin tools and AI print-failure detection.
- [Awesome Craft Agents](https://github.com/EdisonTKPcom/Awesome-Craft-Agents) - A curated list of open-source chat apps, coding agents, self-hosted agent bots, workflow automation and image-generation UIs.
- [Awesome Craft AI](https://github.com/EdisonTKPcom/Awesome-Craft-AI) - A curated list of open-source, self-hostable AI runtimes, servers, Hugging Face libraries and related infrastructure.
- [Awesome Craft AWS](https://github.com/EdisonTKPcom/Awesome-Craft-AWS) - A curated list of open-source tools for Amazon Web Services, including official SDKs and CLIs, infrastructure as code, local emulators, EKS and container tools, serverless frameworks, AI tooling, cost and FinOps utilities, security posture tools and learning material.
- [Awesome Craft Azure](https://github.com/EdisonTKPcom/Awesome-Craft-Azure) - A curated list of open-source Azure tools, including official SDKs and CLIs, Bicep and other infrastructure as code, Functions and Container Apps tooling, local emulators, AKS and cloud-native tools, Azure AI samples, cost and governance, and security posture tools.
- [Awesome Craft Bitcoin](https://github.com/EdisonTKPcom/Awesome-Craft-Bitcoin) - A curated list of open-source Bitcoin full nodes, Lightning implementations, wallets, libraries, explorers, hardware-wallet firmware and self-hosted node operating systems.
- [Awesome Craft BSC](https://github.com/EdisonTKPcom/Awesome-Craft-BSC) - A curated list of verified open-source clients, SDKs, dev tools and protocol code for BNB Smart Chain and opBNB.
- [Awesome Craft Canva](https://github.com/EdisonTKPcom/Awesome-Craft-Canva) - A curated list of open-source tools in the Canva ecosystem, including official Apps SDK and Connect API starter kits, Canva CLI and n8n tooling, agent skills and MCP clients, community Connect API integrations, and open-source design editors, canvas libraries and programmatic graphics tools.
- [Awesome Craft ClickUp](https://github.com/EdisonTKPcom/Awesome-Craft-ClickUp) - A curated list of open-source ClickUp tools, including API clients, CLIs, MCP servers and self-hosted project-management alternatives.
- [Awesome Craft CodeGen](https://github.com/EdisonTKPcom/Awesome-Craft-CodeGen) - A curated list of open-source code-generation tools, including open code models, DeepSeek models and tooling, coding harnesses, app and UI generators, IDE assistants, review and test generators, local serving, benchmarks and prompt collections.
- [Awesome Craft Copilot](https://github.com/EdisonTKPcom/Awesome-Craft-Copilot) - A curated list of open-source tools for Microsoft 365 Copilot, including the Agents Toolkit, declarative agents, Copilot Studio, Graph connectors, the Agents SDK, samples and prompt libraries.
- [Awesome Craft Creative](https://github.com/EdisonTKPcom/Awesome-Craft-Creative) - A curated list of open-source creative apps, including the storytold Craft App Suite and tools for photo, video, animation, 3D, audio and design.
- [Awesome Craft CUDA](https://github.com/EdisonTKPcom/Awesome-Craft-CUDA) - A curated list of open-source CUDA learning material, kernel libraries, tooling and portability projects.
- [Awesome Craft Cybersecurity](https://github.com/EdisonTKPcom/Awesome-Craft-Cybersecurity) - A curated list of open-source cybersecurity tools, including recon and scanning, web app testing, vulnerability and secrets scanning, SIEM and detection, network monitoring and IDS, cloud and container security, forensics, threat intelligence and AI security.
- [Awesome Craft Databricks](https://github.com/EdisonTKPcom/Awesome-Craft-Databricks) - A curated list of open-source tools in the Databricks ecosystem, including Apache Spark and Delta Lake, Unity Catalog, MLflow, Mosaic training libraries, official SDKs and CLIs, SQL connectors, Terraform and dbt tooling, Databricks Labs utilities, and lakehouse interop projects.
- [Awesome Craft DeepSeek](https://github.com/EdisonTKPcom/Awesome-Craft-DeepSeek) - A curated list of official DeepSeek repositories and open-source harnesses, serving engines, eval tools and fine-tuning stacks that work with DeepSeek models.
- [Awesome Craft DesignSystem](https://github.com/EdisonTKPcom/Awesome-Craft-DesignSystem) - A curated list of open-source design-system tools, including design editors and Figma alternatives, component libraries, company design systems, design tokens, documentation workshops, Figma API and MCP tools, AI design-to-code agents and accessibility linters.
- [Awesome Craft DevOps](https://github.com/EdisonTKPcom/Awesome-Craft-DevOps) - A curated list of open-source, self-hostable alternatives to popular DevOps and hosting SaaS tools.
- [Awesome Craft DNA](https://github.com/EdisonTKPcom/Awesome-Craft-DNA) - A curated list of open-source tools for DNA, genomics and synthetic biology.
- [Awesome Craft Dynamics365](https://github.com/EdisonTKPcom/Awesome-Craft-Dynamics365) - A curated list of open-source tools for Microsoft Dynamics 365, Dataverse and Power Platform, including admin toolboxes, PCF controls, CLI and ALM, SDKs, testing, starter kits and data migration.
- [Awesome Craft Ethereum](https://github.com/EdisonTKPcom/Awesome-Craft-Ethereum) - A curated list of verified open-source Ethereum clients, SDKs, dev frameworks, wallets and security tools.
- [Awesome Craft EV](https://github.com/EdisonTKPcom/Awesome-Craft-EV) - A curated list of open-source software and hardware for electric vehicles and charging.
- [Awesome Craft GCP](https://github.com/EdisonTKPcom/Awesome-Craft-GCP) - A curated list of open-source tools for Google Cloud, including official client libraries, Terraform and Pulumi providers, the Cloud Foundation Toolkit, GKE and container tools, local emulators, Functions Framework and Cloud Run samples, data and BigQuery tools, Vertex AI and MCP tooling, security and FinOps utilities and learning material.
- [Awesome Craft Gemini](https://github.com/EdisonTKPcom/Awesome-Craft-Gemini) - A curated list of open-source tools around Google Gemini and NotebookLM, including official CLIs and SDKs, cookbooks, the Agent Development Kit, NotebookLM alternatives, podcast generators and unofficial NotebookLM tooling.
- [Awesome Craft GitHub](https://github.com/EdisonTKPcom/Awesome-Craft-GitHub) - A curated list of open-source tools for GitHub and GitHub Copilot, including the gh CLI and extensions, GitHub Actions, Octokit SDKs, the GitHub MCP server, Copilot SDK and CLI, prompt collections, Copilot alternatives, Probot apps, self-hosted runners and GitHub Pages tooling.
- [Awesome Craft GTA6](https://github.com/EdisonTKPcom/Awesome-Craft-GTA6) - A curated list of open-source tools around Grand Theft Auto, centred on the GTA V and RAGE-engine ecosystem that later GTA VI PC tooling may build on, including script hooks and SDKs, FiveM and roleplay frameworks, RAGE asset tools, map and data projects, loaders and learning material.
- [Awesome Craft Hardware](https://github.com/EdisonTKPcom/Awesome-Craft-Hardware) - A curated list of open-source tools for PCB, FPGA, ASIC and chip design.
- [Awesome Craft HomeRobot](https://github.com/EdisonTKPcom/Awesome-Craft-HomeRobot) - A curated list of open-source home robots, centred on robot vacuums, including open vacuum builds, cloud-free firmware and local control for vacuums you own, Home Assistant integrations and map cards, ROS 2 home navigation, mobile manipulators and lawn-mower robots.
- [Awesome Craft Hyperliquid](https://github.com/EdisonTKPcom/Awesome-Craft-Hyperliquid) - A curated list of verified open-source SDKs, node tools, analytics and community libraries for the Hyperliquid ecosystem.
- [Awesome Craft Hyperloop](https://github.com/EdisonTKPcom/Awesome-Craft-Hyperloop) - A curated list of open-source hyperloop student-pod software, control and BMS firmware, levitation and propulsion models, and related simulation tools.
- [Awesome Craft ImageGen](https://github.com/EdisonTKPcom/Awesome-Craft-ImageGen) - A curated list of open-source image generation tools, including open models, local UIs, libraries, LoRA trainers, ControlNet and editing, upscaling, ComfyUI node packs, and serving and acceleration.
- [Awesome Craft Jarvis](https://github.com/EdisonTKPcom/Awesome-Craft-Jarvis) - A curated list of open-source tools to run a personal JARVIS-style AI assistant locally, including dashboards, agent runtimes, voice, MCP connections and memory.
- [Awesome Craft macOS](https://github.com/EdisonTKPcom/Awesome-Craft-macOS) - A curated list of open-source macOS apps and tools, including window managers, menu bar utilities, launchers, package managers, terminals, system utilities, media tools, virtualization, Swift development and privacy tools.
- [Awesome Craft Malaysia](https://github.com/EdisonTKPcom/Awesome-Craft-Malaysia) - A curated list of open-source tools useful to Malaysian SMEs, with verified MyInvois support called out separately.
- [Awesome Craft Mars](https://github.com/EdisonTKPcom/Awesome-Craft-Mars) - A curated list of open-source tools and open data for Mars missions and settlement planning.
- [Awesome Craft Microsoft365](https://github.com/EdisonTKPcom/Awesome-Craft-Microsoft365) - A curated list of open-source tools for Microsoft 365, including Microsoft Graph SDKs and CLIs, PnP libraries, SharePoint Framework samples and tools, Teams and Office add-in tooling, Entra and Exchange admin and security-assessment tools, and learning resources.
- [Awesome Craft Monday](https://github.com/EdisonTKPcom/Awesome-Craft-Monday) - A curated list of open-source monday.com tools, including official SDKs and CLIs, the apps framework and examples, MCP servers, integrations, and self-hosted board and project-management alternatives.
- [Awesome Craft Neuralink](https://github.com/EdisonTKPcom/Awesome-Craft-Neuralink) - A curated list of open-source tools adjacent to intracortical brain-computer interfaces, including spike sorting, neural decoding, data standards and open recording hardware.
- [Awesome Craft Neuro](https://github.com/EdisonTKPcom/Awesome-Craft-Neuro) - A curated list of open-source tools for brain-computer interfaces, electrophysiology and neurotechnology.
- [Awesome Craft Notion](https://github.com/EdisonTKPcom/Awesome-Craft-Notion) - A curated list of open-source Notion tools, including official SDKs, MCP servers, exporters, renderers and self-hosted wiki and workspace alternatives.
- [Awesome Craft PersonalFinance](https://github.com/EdisonTKPcom/Awesome-Craft-PersonalFinance) - A curated list of open-source personal-finance tools, including budgeting and money trackers, plain-text and double-entry bookkeeping, investment and portfolio trackers, mortgage and housing calculators, shared expenses, tax helpers and rental management.
- [Awesome Craft QuantumComputing](https://github.com/EdisonTKPcom/Awesome-Craft-QuantumComputing) - A curated list of open-source quantum computing tools, including SDKs, simulators, compilers, error-correction libraries, quantum chemistry packages and learning repositories.
- [Awesome Craft Robotics](https://github.com/EdisonTKPcom/Awesome-Craft-Robotics) - A curated list of open-source robotics software and hardware, including Microduck, Unitree SDKs, open humanoids, arms, simulation and middleware.
- [Awesome Craft Salesforce](https://github.com/EdisonTKPcom/Awesome-Craft-Salesforce) - A curated list of open-source tools for Salesforce development, including CLI and DX tools, Lightning Web Components, Apex frameworks, DevOps and CI, data tools, client libraries and AI integrations.
- [Awesome Craft SAP](https://github.com/EdisonTKPcom/Awesome-Craft-SAP) - A curated list of open-source tools for SAP landscapes, including ABAP tooling, CAP plugins, OpenUI5 and Fiori tools, BTP SDKs, connectors, testing, CI/CD and community samples.
- [Awesome Craft SecondBrain](https://github.com/EdisonTKPcom/Awesome-Craft-SecondBrain) - A curated list of open-source tools for a personal second brain, including knowledge apps, LLM memory layers, RAG over notes, capture tools, MCP servers and knowledge graphs.
- [Awesome Craft Solana](https://github.com/EdisonTKPcom/Awesome-Craft-Solana) - A curated list of verified open-source Solana clients, SDKs, frameworks, explorers and program libraries.
- [Awesome Craft Space](https://github.com/EdisonTKPcom/Awesome-Craft-Space) - A curated list of open-source tools for spaceflight and rockets, covering orbit simulation, telemetry, launch data and more.
- [Awesome Craft Spark](https://github.com/EdisonTKPcom/Awesome-Craft-Spark) - A curated list of open-source natural-language prompt-to-app builders in the spirit of the retired GitHub Spark, including local and in-browser builders, self-hosted builder platforms, artifact and UI generators, archived legacy generators, and the sandboxes and runtimes they run on.
- [Awesome Craft Starlink](https://github.com/EdisonTKPcom/Awesome-Craft-Starlink) - A curated list of open-source tools for Starlink and other LEO satellite internet systems.
- [Awesome Craft Steam](https://github.com/EdisonTKPcom/Awesome-Craft-Steam) - A curated list of open-source tools around the Steam platform and PC gaming, including Proton and Wine compatibility, Steam Deck and SteamOS, library tools, Steamworks wrappers, the Steam Web API, dedicated servers, workshop modding and overlays.
- [Awesome Craft UFO](https://github.com/EdisonTKPcom/Awesome-Craft-UFO) - A curated list of open-source tools for sky observation and UAP-related data work, including all-sky cameras, meteor and fireball detection, aircraft and satellite identification, and planetarium software.
- [Awesome Craft Video](https://github.com/EdisonTKPcom/Awesome-Craft-Video) - A curated list of open-source video-making tools, including programmatic video, short-video automation, captions, FFmpeg tooling, cutting and assembly, screen recording and motion-graphics runtimes.
- [Awesome Craft VideoGen](https://github.com/EdisonTKPcom/Awesome-Craft-VideoGen) - A curated list of open-source video generation tools, including open text-to-video and image-to-video models, portrait animation, ComfyUI video workflows, video LoRA training, interpolation and upscaling, acceleration and evaluation.

## Star history

[![Star History Chart](https://api.star-history.com/chart?repos=EdisonTKPcom/Awesome-Craft-Web3&amp;type=Date)](https://www.star-history.com/#EdisonTKPcom/Awesome-Craft-Web3&Date)

## Contributing

Contributions welcome! Read the [contribution guidelines](contributing.md) first.

<div align="center">

If this list is useful, give it a ⭐ so others can find it.

</div>
