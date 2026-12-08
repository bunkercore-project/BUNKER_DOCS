# BUNKER_DOCS — Governança Documental, Memória & Especificações (Nível L0)

> **Ecossistema BUNKER_CORE™** · Infraestrutura Cognitiva, Energética e Tecnológica Permanente  
> Portal Constitucional Público: [bunkercore.com.br](https://bunkercore.com.br) · Pacote Canônico: `bunkercore-project/bunker-core`

---

## 1. Identificação Oficial do Módulo

| Campo | Especificação Canônica |
| :--- | :--- |
| **Módulo / Repositório** | `bunkercore-project/BUNKER_DOCS` |
| **Camadas Arquiteturais (`BUNKER-002`)** | **Camada 0 — Existência** e **Camada 5 — Conhecimento** (*Identidade constitucional e memória estruturada*) |
| **Domínio Permanente (`BUNKER-000`)** | `1200 Governance` (em integração com `000 Constitution` e `700 Knowledge`) |
| **Documentos Fundacionais de Referência** | `BUNKER-003 — GOVERNANÇA`, `BUNKER-000 — CONSTITUIÇÃO` e `BUNKER-010 — EVOLUTION LAW` |
| **Nível de Publicação** | `L0_PUBLIC_READONLY` (Sanitizado conforme `ADR-012`) |

---

## 2. Escopo Arquitetural

O **`BUNKER_DOCS`** sustenta a governança documental, o registro formal de decisões arquiteturais (ADRs), a memória institucional e as especificações normativas do ecossistema **BUNKER_CORE™**:

- **Hierarquia Documental Oficial (`BUNKER-003` / Art. III)**:  
  `BUNKER-000 → BUNKER-001 → BUNKER-002 → BUNKER-003 → Frameworks → Procedimentos → Operação`
- **Estrutura de Decisão (`BUNKER-003` / Art. IV)**:  
  `Necessidade → Análise → Proposta → Avaliação → Implementação → Documentação → Memória`
- **Classes de Decisão (`BUNKER-003` / Art. V)**:
  - **Classe A (Constitucional)**: Alteração da missão ou princípios fundamentais;
  - **Classe B (Arquitetural)**: Nova camada, núcleo ou contrato entre módulos;
  - **Classe C (Operacional)**: Mudança em procedimento, serviço ou configuração;
  - **Classe D (Experimental)**: Protótipo ou pesquisa ainda não incorporada (`1100 Lab` / `ADR-013`).
- **Lei da Evolução (`BUNKER-010`)**: Evolução aditiva por capacidades acumuladas, com preservação integral da memória histórica e rejeição de versões fechadas do ecossistema.

---

## 3. Contratos Operacionais e Governança (`ADR-001` a `ADR-015`)

- **Operação Offline-First (`ADR-001`)**: Toda especificação e registro normativo é mantido em formatos abertos (Markdown / JSON), autocontidos e legíveis offline.
- **Autoridade Humana & Human Gate (`ADR-002` / `ADR-008`)**: Alterações de Classe A, B ou C exigem análise formal de impactos, plano de reversão e aprovação explícita do operador humano.
- **Evidência Operacional & Memória Persistente (`ADR-010` / `ADR-015`)**: Declarações de estado seguem evidência auditável (`BUNKER-AUDIT-ARCH-001`), e nenhum projeto depende apenas da memória efêmera de sessões de conversa.
- **Ferramentas Tipadas (`ADR-007`) & Sanitização Pública (`ADR-012`)**: Artefatos destinados à zona pública L0 passam por validação de integridade `SHA-256` e auditoria contra vazamento de caminhos locais, IPs RFC 1918, credenciais ou dados biométricos.

---

## 4. Documentos e Matrizes Integrados

| Artefato | Tipo | Escopo Funcional |
| :--- | :--- | :--- |
| `docs/INDICE_MESTRE_FONTES.md` | Índice Mestre | Catálogo completo dos 12 documentos fundacionais, arquitetura, registros operacionais e módulos |
| `docs/MATRIZ_ADRs_E_RECON.md` | Matriz Rápida de Governança | Consolidação de `ADR-001` a `ADR-015` e regras de reconciliação `RECON-001` a `RECON-007` |
| `docs/ADR-012_SANITIZATION_RULES.md` | Norma de Segurança L0 | Política de privacidade, sanitização e padrões proibidos na zona pública |
| `docs/BUNKER_CORE_AUDITORIA_ARQUITETURAL_MESTRA.md` | Auditoria Mestra (`BUNKER-AUDIT-ARCH-001`) | Matriz de 18 componentes auditados, achados `A-001`–`A-012`, riscos `R-001`–`R-012` e fases `P0`–`P5` |
| `docs/BUNKER_CORE_CRONOLOGIA_ARQUITETURAL.md` | Cronologia Evolutiva | Linha do tempo (Etapas 1 a 10), fluxos arquiteturais e histórico de consolidação |

---

## 5. Referências Cruzadas

- **Portal Constitucional & Explorador L0 (12 Documentos)**: [https://bunkercore.com.br](https://bunkercore.com.br)
- **Documentos Fundacionais (`BUNKER-000` a `BUNKER-011`) e Manifestos SHA-256**: `bunkercore-project/bunker-core`
- **Licença**: Apache-2.0 (alinhada ao pacote canônico L0).