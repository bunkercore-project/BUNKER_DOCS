# MATRIZ RÁPIDA DE GOVERNANÇA — ADRs, RECON, ACHADOS E RISCOS

## Decisões Arquiteturais (ADR-001 a ADR-015)
- **ADR-001:** Offline-first e modular.
- **ADR-002:** Operador humano como autoridade estratégica final.
- **ADR-003:** `CODEX_OFFLINE` é função permanente; `PROMETHEUS` é implementação.
- **ADR-004:** Patrimônio histórico é `HERITAGE_READ_ONLY` até promoção controlada.
- **ADR-005:** Volume persistente descoberto por identidade (`BUNKER_CORE` + `BUNKER_IDENTITY.json`), nunca letra fixa.
- **ADR-006:** Modelos locais acessados via gateway/runtime padronizado.
- **ADR-007:** Ferramentas tipadas e allowlisted; proibido shell Web genérico.
- **ADR-008:** Ações críticas exigem Human Gate explícito.
- **ADR-009:** Componentes técnicos mantêm versionamento, commits, tags e hashes.
- **ADR-010:** Evidência operacional prevalece sobre declaração histórica.
- **ADR-011:** Detector de wake word dedicado sem fallback silencioso.
- **ADR-012:** Áudio real e caminhos/segredos privados nunca integram artefatos públicos.
- **ADR-013:** `BUNKER_QUANTUM` é opcional e fora do caminho crítico.
- **ADR-014:** Sincronização não substitui backup restaurável (Regra 3-2-1+).
- **ADR-015:** Nenhum projeto depende exclusivamente da memória efêmera de conversas.

## Regras de Reconciliação (RECON-001 a RECON-007)
- **RECON-001:** `<BUNKER_ROOT>/CORE` é alvo lógico; descobrir por identidade.
- **RECON-002:** Fontes históricas read-only até snapshot e hash.
- **RECON-003:** COMPROVADO em um fluxo não equivale a homologação global.
- **RECON-004:** Caminho, commit ou hash desconhecido vira `PENDING_VERIFICATION`, nunca inferido.
- **RECON-005:** Ownership explícito de portas TCP (especialmente porta 8080).
- **RECON-006:** Promoção exige snapshot, SHA-256, testes, rollback e Human Gate.
- **RECON-007:** Duplicatas documentais classificadas apenas após comparação de hash SHA-256.
