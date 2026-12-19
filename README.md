<div align="center">

# Daniel Leite

**Estudante de Análise e Desenvolvimento de Sistemas (IFPI) • Piauí, Brasil**

Desenvolvendo aplicativos leves e offline-first (Rust, Kotlin, Tauri, Slint), arquiteturas limpas em TypeScript/Svelte e pipelines de IA, QA e localização de jogos PT-BR em Python.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Daniel%20Leite-0A66C2?style=flat-square)](https://www.linkedin.com/in/danielnunesleitedev/)
[![Email](https://img.shields.io/badge/Email-danielalvesnl%40gmail.com-1F2937?style=flat-square&logo=gmail&logoColor=white)](mailto:danielalvesnl@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Daniel--Leite--hub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Daniel-Leite-hub)

</div>

---

### Sobre mim

Sou estudante de **Análise e Desenvolvimento de Sistemas no Instituto Federal do Piauí (IFPI)** e foco em construir software prático, leve, testado e bem arquitetado. Meus projetos atuais concentram-se em:

- **Apps Nativos e Offline-First** — aplicativos portáteis e multiplataforma para Windows e Android com núcleos compartilhados em **Rust**, interfaces nativas/leves (**Win32**, **Slint**, **Tauri v2**, **Kotlin + Compose**, **Svelte**) e persistência local em **SQLite**.
- **IA Aplicada, Engenharia de Contexto & Localização (PT-BR)** — pipelines determinísticos em **Python puro + SQLite** com guardrails pré/pós-LLM, revisão cruzada, auditoria **ISO 17100 / MQM**, CI/CD e ferramentas próprias de ROM hacking e modding.
- **Engenharia de Software, Arquitetura & Dados** — aplicação prática de **TypeScript**, arquitetura em camadas, padrões de projeto, ADRs, modelagem **UML/Scrum**, **Sistemas Operacionais** e bancos relacionais (**PostgreSQL** / **SQLite**).

---

### Projetos Públicos em Destaque

| Projeto | Descrição | Principais Tecnologias |
| :--- | :--- | :--- |
| [**Curadoria Editorial — Localização com LLMs**](https://github.com/Daniel-Leite-hub/curadoria-editorial-game-localization) <br><sub>`v7.5.0` · [**Demo ao vivo ↗**](https://daniel-leite-hub.github.io/curadoria-editorial-game-localization/)</sub> | Pipeline de tradução, revisão cruzada por bloco, leitura oral e auditoria MQM em Python puro (`stdlib`) + SQLite, com **149 testes**, CI no GitHub Actions e modo opcional GPT + Gemini em paralelo. | `Python` `SQLite` `LLMs` `CI/CD` `MQM` |
| [**RevisaFácil**](https://github.com/Daniel-Leite-hub/revisafacil) <br><sub>`v0.3.1` · Windows & Android</sub> | Revisor gramatical e de estilo ultra-leve para **Windows** (~1,3 MB) e **Android** (~1,5 MB), com integração à **Google Gemini API** e fallback offline em PT-BR. | `Rust` `Win32` `Kotlin` `Compose` `Gemini API` |
| [**Bolas de Pelo: Guerra dos Becos**](https://github.com/Daniel-Leite-hub/bolas-de-pelo) <br><sub>`v1.0.0` · [**Jogar Web ↗**](https://daniel-leite-hub.github.io/bolas-de-pelo/)</sub> | RPG tático por turnos (**Web + Desktop Windows 11 via Tauri v2**) com arquitetura em camadas, 6 padrões de projeto, 18 ADRs, pixel art 32-bit e áudio 100% procedural. | `TypeScript` `Tauri v2` `Rust` `Clean Arch` `POO` |
| [**Xenoblade Chronicles: DE PT-BR**](https://github.com/Daniel-Leite-hub/XCDE-Traducao-PTBR) <br><sub>`v1.0.1-beta.1` · Switch 1 & 2 (PC)</sub> | Localização PT-BR para os ports de PC de *Xenoblade Chronicles: Definitive Edition*, com catálogo editável de **52.019 entradas**, 217 gráficos, glossário e ferramentas de extração/reconstrução. | `Python` `C` `Modding` `ROM Hacking` |
| [**Ar tonelico: Melody of Elemia PT-BR**](https://github.com/Daniel-Leite-hub/ArTonelico_PTBR) <br><sub>`v0.9.1-beta` · PS2 Undub</sub> | Projeto completo de localização PT-BR e ROM hacking para PlayStation 2, com ferramentas próprias e distribuição em patch `xdelta`. | `Python` `ROM Hacking` `PS2` |
| [**Ys X: Proud Nordics PT-BR**](https://github.com/Daniel-Leite-hub/ysx-ptbr-translation) <br><sub>`v1.0.3` · PC</sub> | Tradução PT-BR independente acompanhada de Studio de localização, instalador e pacote de distribuição. | `Python` `C#` `Modding` |
| [**Elliot Localization Framework**](https://github.com/Daniel-Leite-hub/Elliot-Localization-Framework) <br><sub>`v1.0.1` · Unreal Engine</sub> | Framework de automação, ferramentas de tradução e instalador PT-BR para *The Adventures of Elliot*. | `Python` `Unreal Engine` |

---

### Aplicativos em Portfólio Privado

> *Projetos autorais mantidos em repositórios privados — arquitetura e demonstrações técnicas disponíveis mediante contato.*

| Projeto | Descrição | Principais Tecnologias |
| :--- | :--- | :--- |
| **Conecta** <br><sub>`v1.9.0` · Windows & Android · *Privado*</sub> | Liga PC Windows e celular Android via Bluetooth Classic com aceleração por Wi-Fi/hotspot para troca de arquivos em lote, chat local e integração com Gemini e ChatGPT. | `Rust` `Slint` `Kotlin` `Android` `Bluetooth` `Wi-Fi` |
| **Rota Entregas** <br><sub>`Android 0.18` · `Windows 0.2.14` · *Privado*</sub> | Planejamento de rotas, organização de carga e navegação offline em Teresina com núcleo compartilhado em **Rust** (Android nativo, Desktop **Tauri + Svelte** e CLI), mapa OpenStreetMap/OSRM e histórico local protegido (`SQLite` + `DPAPI`). | `Rust` `Tauri` `Svelte` `TypeScript` `Android` `SQLite` |
| **Estudo Local** <br><sub>`v2.3.0` · Windows · *Privado*</sub> | Aplicativo desktop portátil em **Rust + WebView2 + SQLite** para organizar estudos por edital (leitura de PDF, simulados, caderno de erros e backups com senha), com suporte opcional ao Gemini e Google Drive. | `Rust` `SQLite` `JavaScript` `WebView2` `Gemini API` |
| **Oficina SQL** <br><sub>`v0.10.1` · Windows · *Privado*</sub> | Aplicativo portátil e 100% offline em **Rust** que interpreta enunciados em português e gera consultas **PostgreSQL** (`DDL/DML`, junções, subconsultas e `ILIKE`) para estudo prático sem APIs externas. | `Rust` `PostgreSQL` `SQL` `PL/pgSQL` `NLP` |

---

### Tecnologias e Ferramentas

**Linguagens**  
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**Plataformas, UI & Bancos**  
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=black)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri%20v2-24C8DB?style=flat-square&logo=tauri&logoColor=black)
![Slint](https://img.shields.io/badge/Slint-2379F4?style=flat-square)
![Svelte](https://img.shields.io/badge/Svelte-FF3E00?style=flat-square&logo=svelte&logoColor=white)
![Win32 Native](https://img.shields.io/badge/Windows%20Win32-0078D4?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square)

**IA, Qualidade & Engenharia**  
![Google Gemini API](https://img.shields.io/badge/Gemini%20API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![PlantUML](https://img.shields.io/badge/PlantUML%20%2F%20UML-6366F1?style=flat-square)
![Scrum](https://img.shields.io/badge/Scrum-0F766E?style=flat-square)

---

### Projetos & Base Acadêmica (ADS — IFPI)

- [**Pet Shop — Banho e Tosa**](https://github.com/Daniel-Leite-hub/petshop-banho-tosa) ([Demo Web ↗](https://daniel-leite-hub.github.io/petshop-banho-tosa/)) — Sistema de controle de atendimentos em **Python + Tkinter** (desktop e web), regras de negócio, testes unitários e 6 diagramas PlantUML *(Análise e Projeto de Sistemas)*.
- [**Scrum na Biblioteca**](https://github.com/Daniel-Leite-hub/scrum-atividades-eng-software) ([Demo & Slides ↗](https://daniel-leite-hub.github.io/scrum-atividades-eng-software/)) — 12 atividades práticas em **Scrum**, slides 16:9 interativos com demos ao vivo e 29 testes em Python *(Engenharia de Software)*.
- [**Escalonamento de Tarefas**](https://github.com/Daniel-Leite-hub/escalonamento-tarefas) — Simulador em **Python (`stdlib`)** comparando SRTF, Prioridade Preemptiva e Round Robin com custo de troca de contexto *(Sistemas Operacionais)*.
- [**Hotel SQL**](https://github.com/Daniel-Leite-hub/hotel-sql) — Modelagem relacional (`DDL`, `DML`, `CHECK`) e resolução de 22 consultas em **PostgreSQL** *(Banco de Dados I)*.
- [**POO**](https://github.com/Daniel-Leite-hub/POO) — Exercícios e projetos focados em Programação Orientada a Objetos, TypeScript e arquitetura de software.
- [**Atividades_Ads**](https://github.com/Daniel-Leite-hub/Atividades_Ads) & [**Algoritmos e Programação**](https://github.com/Daniel-Leite-hub/Aula-ALGORITMO-E-PROGRAMA-O) — Fundamentos de programação, estruturas e lógica em C, C++ e Python.

---

<div align="center">
  <sub>Aberto a oportunidades de estágio, projetos colaborativos e desafios em desenvolvimento de software.</sub>
</div>
