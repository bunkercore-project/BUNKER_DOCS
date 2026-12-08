# BUNKER_CORE™ — AUDITORIA ARQUITETURAL MESTRA (CONSOLIDAÇÃO INTEGRAL DOS NÚCLEOS AUDITADOS)
*Fonte original no caderno:* `BUNKER_CORE_AUDITORIA_ARQUITETURAL_MESTRA.md` (atualizado em 2026-10-17)

- **Identificador:** `BUNKER-AUDIT-ARCH-001` (com Adendos R1, R2 e R3)
- **Data de corte original:** 2026-09-06 | **Revisão de evolução:** 2026-09-18 | **Adendo operacional R3:** 2026-09-20
- **Responsável estratégico:** Operador humano / z4ck3r
- **Estado:** AUDITORIA DOCUMENTAL CONCLUÍDA — IMPLEMENTAÇÃO ATIVA, DISTRIBUÍDA E PARCIAL

## 0. Declaração Executiva
O BUNKER_CORE™ é uma arquitetura modular, *offline-first* e orientada à preservação de conhecimento, autonomia tecnológica, inteligência local, automação controlada e continuidade operacional. O projeto já possui uma base constitucional consistente e várias implementações reais, mas ainda não constitui um único sistema totalmente integrado e comprovado de ponta a ponta.

**ECOSSISTEMA ATIVO, ARQUITETURA CONSOLIDADA, IMPLEMENTAÇÃO DISTRIBUÍDA E PARCIAL, INTEGRAÇÃO GERAL AINDA NÃO HOMOLOGADA.**

## 1. Domínios Permanentes (000–1200) e Núcleos Constitucionais
| Faixa | Domínio | Função |
| :--- | :--- | :--- |
| 000 | Constitution | Identidade, missão e princípios |
| 100 | Survival | Continuidade humana e recursos essenciais |
| 200 | Production | Produção e capacidade material |
| 300 | Energy | Geração, armazenamento e distribuição |
| 400 | Infrastructure | Instalações, rede e equipamentos |
| 500 | Manufacturing | Fabricação, reparo e manutenção |
| 600 | Computing | Hardware, sistemas e redes computacionais |
| 700 | Knowledge | Documentação, biblioteca, indexação e memória |
| 800 | Intelligence | Modelos, RAG, ISAak e raciocínio assistido |
| 900 | Automation | Agentes, scripts, ferramentas e atuadores |
| 1000 | Preservation | Backups, snapshots e reconstrução |
| 1100 | Lab | Hipóteses, protótipos e experimentos |
| 1200 | Governance | Decisões, padrões, auditorias e roadmap |

### Princípio de Separação (Seção 5.1)
- Modelo não é agente; agente não é orquestrador; orquestrador não é interface.
- Código não é evidência de operação; sincronização não é backup; conversa não é fonte canônica; protótipo funcional não é produção.

## 2. Armazenamento Persistente (Kingston XS2000) e NODE Windows
- **Dispositivo confirmado (2026-09-03):** Kingston XS2000, volume persistente (`<BUNKER_ROOT>`) no NODE auditado, rótulo `BUNKER_CORE`, NTFS, 953,87 GiB, estado Healthy / Online.
- **Contrato de diretórios:** `AI`, `CORE`, `DATA`, `PROJECTS`, `LOGS`, `BACKUPS`, `RUNTIME`, `TEMP`.
- **Zonas:** `HERITAGE_READ_ONLY`, `OPERATIONAL_WRITABLE`, `RECOVERY/VALIDATION`, `TEMP/CACHE`.
- **Raízes observadas no NODE:** `<HERITAGE_ZONE>/AI_HUB`, `<NODE_RUNTIME>`, `<NODE_RUNTIME>/PROMETHEUS_INTERACTIVE_P001`, `<NODE_SYSTEM>/BUNKER_CORE/PROMETHEUS`, `<HERITAGE_ZONE>/prometheus`, `<BUNKER_ROOT>/CORE`.

## 3. Matriz Geral de Estado Auditado (Seção 20)
| Componente | Estado Auditado | Confiança | Observação Principal |
| :--- | :--- | :--- | :--- |
| Constituição / Arquitetura Permanente | ATIVO / DOCUMENTADO | Alta | Base coerente e consolidada |
| Governança / Evolution Law | ATIVO / DOCUMENTADO | Alta | Precisa ser aplicada uniformemente |
| Storage Fabric XS2000 | ATIVO / PARCIAL | Alta | Layout e discovery prontos; migração incompleta |
| Servidor Arch + Ollama + WebUI | HISTÓRICO | Média | Foi operacional; falta revalidação atual |
| AI_HUB / llama.cpp | ATIVO | Alta | Modelos e backend utilizados recentemente |
| BUNKER_STUDIO | EM DESENVOLVIMENTO | Média | Código/testes históricos (19 / 20–22 / 70 testes); estado atual não provado |
| CODEX_OFFLINE | ATIVO / PARCIAL | Alta | Função clara; integração completa pendente |
| PROMETHEUS histórico (Engineering) | RECUPERADO / PARCIAL | Alta | Testes e serviços passaram; Planner/autonomia não homologados |
| PROMETHEUS_INTERACTIVE_P001 | ATIVO / EM VALIDAÇÃO | Alta | Texto/TTS ok; entrada física (~0,257 dB) e wake loop pendentes |
| ISAak | DOCUMENTADO / PLANEJADO | Média | Entidade e núcleos definidos |
| Knowledge / RAG integrado | PLANEJADO / PARCIAL | Média | Diretórios e conceitos existem; integração pendente |
| AGRO_AI / FARM OPS | PLANEJADO / PARCIAL | Média | Domínio real ativo (kits solares/câmeras); plataforma integrada pendente |
| BUNKER_MOBILE | EXPERIMENTAL | Média | Modelos Android/Termux testados (POCO C75); app unificado ausente |
| BUNKER_QUANTUM | PESQUISA ATIVA | Alta | Simulação local comprovada (Qiskit Aer); fora do caminho crítico |
| Control Center | PLANEJADO | Alta | Módulos SYSTEM, MODEL CONTROL, LOG CENTER, FARM OPS definidos |
| Backup 3-2-1+ | DOCUMENTADO / PENDENTE | Média | Política definida; testes globais não evidenciados |
| Segurança operacional | PARCIAL | Média | Boas regras; implementação desigual |
| Lançamento GitHub / Hugging Face | EM PREPARAÇÃO | Média | Requer pacote canônico e licenças fechadas |

## 4. Inconsistências e Achados (A-001 a A-012)
- **A-001:** “Operacional” usado de forma ampla — corrigir declarando estado por componente e evidência.
- **A-002:** Múltiplas raízes concorrentes — adotar manifesto de identidade e *promotion pipeline*.
- **A-003:** Duas identidades PROMETHEUS — separar formalmente `PROMETHEUS_ENGINEERING` e `PROMETHEUS_INTERACTIVE`.
- **A-004:** Sobreposição `BUNKER_STUDIO` / `CODEX_OFFLINE` / `PROMETHEUS` — definir ownership único.
- **A-005:** RAG declarado, não homologado — criar missão própria com corpus, proveniência e avaliação.
- **A-006:** Dependências incompletas (`websockets` ausente dos manifests) — criar lockfiles/wheelhouse.
- **A-007:** Doctor e configuração discordam quanto ao caminho do banco — contrato único via discovery/env.
- **A-008:** Pressão de memória (Qwen 9B ocupou ~6,7–6,9 GiB; mínimo de 0,71 GiB livre em NODE de 16 GiB).
- **A-009:** Segurança desigual (`shell=True`, APIs sem auth) — impor níveis L0–L4, allowlists, sandbox e Human Gate.
- **A-010:** Duplicatas documentais com sufixo `(1)` — manter como evidência até hash e índice de supersessão.
- **A-011:** Evidências com escopos distintos (19, 20, 22, 70, 80, 118, 122, 126 testes) — nunca somar contagens de projetos diferentes.
- **A-012:** Offline não é binário — classificar fluxos em `OFFLINE_PROVEN`, `OFFLINE_CONDITIONAL`, `ONLINE_OPTIONAL`, `ONLINE_REQUIRED`.

## 5. Riscos Prioritários (R-001 a R-012)
| ID | Risco | Severidade | Ação |
| :--- | :--- | :--- | :--- |
| R-001 | Perda/alteração de patrimônio histórico na migração | Crítica | Snapshot, hash, read-only e teste de restore |
| R-002 | Agente executar ação fora do escopo | Crítica | L0 padrão, sandbox, allowlist e Human Gate |
| R-003 | Confundir documentação com estado real | Alta | Health/evidence registry por componente |
| R-004 | Falta de memória em LLM + STT + agentes | Alta | Orçamento e benchmark combinado |
| R-005 | Caminho absoluto apontar para raiz errada | Alta | Discovery contract e configuração relativa |
| R-006 | Dependência não declarada impedir recuperação offline | Alta | Wheelhouse, lockfile, hashes e teste air-gap |
| R-007 | API/porta local exposta | Alta | Loopback/VPN/firewall/autenticação |
| R-008 | Corrupção/ausência de backup restaurável | Alta | 3-2-1+, RPO/RTO e exercícios de recuperação |
| R-009 | Modelo/dataset sem licença ou proveniência | Alta | Manifests e gates de licença |
| R-010 | Disputa pelo microfone no wake dedicado | Média | Produtor único e máquina de estados |
| R-011 | Duplicação de componentes/orquestradores | Média | Mapa de ownership e ADRs |
| R-012 | Dependência de conversa para reconstrução | Alta | Promover decisões para documentos/repositórios |

## 6. Plano de Consolidação em Fases (P0 a P5)
- **Fase P0 (Preservar e declarar a verdade):** Congelar patrimônio read-only, inventário por hash, supersessão documental.
- **Fase P1 (Consolidar o núcleo):** `BUNKER_IDENTITY`, discovery, contratos `BUNKER_ROOT`, separar Engineering/Interactive, wheelhouse offline, corrigir Doctor.
- **Fase P2 (Homologar runtimes):** Testar NODE Windows e Arch separadamente, benchmarks de RAM/latência, teste air-gap.
- **Fase P3 (Conhecimento e agentes):** RAG técnico reproduzível, Knowledge/Memory/Event Bus, avaliação de precisão e segurança.
- **Fase P4 (Interfaces e campo):** Control Center, stream de áudio único, wake dedicado sem fallback silencioso, `BUNKER_MOBILE`, `FARM OPS` inicial read/log.
- **Fase P5 (Publicação):** Escopo público, licenças, higienização (sem segredos/dados pessoais/caminhos privados), GitHub e Hugging Face (`BUNKER_HF_002_FIRST_CARGO`).

## 7. Decisões Arquiteturais Consolidadas (ADR-001 a ADR-015)
| ID | Decisão |
| :--- | :--- |
| ADR-001 | BUNKER_CORE permanece offline-first e modular |
| ADR-002 | Operador humano é a autoridade estratégica final |
| ADR-003 | CODEX_OFFLINE é função permanente; PROMETHEUS é implementação |
| ADR-004 | Patrimônio histórico é read-only até promoção controlada |
| ADR-005 | Volume persistente é descoberto por identidade, não letra fixa |
| ADR-006 | Modelos são acessados por gateway/runtime local |
| ADR-007 | Ferramentas são tipadas e allowlisted; não existe shell Web genérico |
| ADR-008 | Ações críticas exigem Human Gate |
| ADR-009 | Software e documentos mantêm versionamento técnico |
| ADR-010 | Evidência operacional prevalece sobre declaração histórica |
| ADR-011 | Wake dedicado não usa fallback silencioso |
| ADR-012 | Áudio real é privado e nunca artefato público de auditoria |
| ADR-013 | BUNKER_QUANTUM é opcional e fora do caminho crítico |
| ADR-014 | Sincronização não substitui backup restaurável |
| ADR-015 | Nenhum projeto depende exclusivamente da memória de conversas |

## 8. Adendos R1 (18/09/2026), R2 e R3 (20/09/2026)
- **R1:** Confirma texto/TTS no `PROMETHEUS_INTERACTIVE_P001`, `VOICE-INPUT-002` (~0,257 dB), segunda rota local via LM Studio (porta 1234, CPU-only), experimento `BUNKER_QUANTUM` local e evidências físicas agro (câmeras/kits solares). Abre a missão vinculante `BUNKER-RECON-001`.
- **R2:** Estabelece controles obrigatórios de reconciliação (SHA-256, ownership de portas, supersessão por evidência, Human Gate). Estado: fase documental concluída; inventário físico do NODE/SSD pendente.
- **R3:** Abre `BUNKER-RECON-001.1 — NODE READ-ONLY DISCOVERY` (coleta somente leitura em `<NODE_AUDIT>`). Migração para `<BUNKER_ROOT>/CORE` permanece bloqueada até validação do ZIP de evidências.
