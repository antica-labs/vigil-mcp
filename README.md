# Vigil Compliance — Official B2A & Enterprise MCP Connector (`v1.0.0`)

European regulatory compliance engine for Vigil Compliance (vigil-compliance.com): EU AI Act Annex III classification, GDPR Art. 30 RoPA & Art. 12(3) statutory deadlines, Schrems II transfers, CSRD ESRS iXBRL validation, and NIS2/DORA incident readiness.

## Sovereign Endpoints & Discovery
| Surface | URL |
| :--- | :--- |
| **MCP Streamable HTTP** | `https://vigil-compliance.com/api/mcp` |
| **MCP Discovery & SLA Beacon** | `https://vigil-compliance.com/.well-known/mcp.json` |
| **Perplexity Connector Manifest** | `https://vigil-compliance.com/.well-known/mcp-connector.json` |
| **A2A Agent Card** | `https://vigil-compliance.com/.well-known/agent-card.json` |
| **OAuth 2.1 Protected Resource (RFC 9728)** | `https://vigil-compliance.com/.well-known/oauth-protected-resource` |
| **OAuth 2.1 Authorization Server (RFC 8414)** | `https://vigil-compliance.com/.well-known/oauth-authorization-server` |
| **OpenAPI 3.1.0 Spec** | `https://vigil-compliance.com/openapi.json` |
| **Agent Index (`llms.txt`)** | `https://vigil-compliance.com/llms.txt` |

## Primary `Output-First` Tools
- `classify_ai_act_system_risk`: Classifies an AI system under Regulation (EU) 2024/1689 (prohibited, high-risk Annex III, transparency, minimal).
- `audit_cross_border_transfer_schrems`: Audits extra-EEA data transfers against GDPR Chapter V, adequacy decisions, SCCs, and Schrems II TIAs.
- `validate_csrd_esrs_ixbrl_taxonomy`: Validates CSRD sustainability disclosures and double-materiality metrics against EFRAG ESRS iXBRL taxonomy.
- `certify_nis2_dora_incident_readiness`: Certifies 24h/72h cyber-incident notification readiness under NIS2 Directive and DORA Regulation.
- `audit_ropa_and_dpia_posture_rls`: Audits tenant-isolated GDPR Art. 30 RoPA records, Art. 35 DPIAs, and Art. 12(3) DSR statutory deadlines.
- `stage_dpo_counsel_human_escalation`: Zero-cost (0 EUR) B2A2H escalation to a certified Data Protection Officer / privacy counsel.
- `subscribe_regulatory_enforcement_drift`: Subscribes to signed JWS state-drift webhooks on EDPB/CNIL/CNPD enforcement and statutory deadline alerts.
- `search`: Canonical search across EU regulatory obligations, RoPA treatments, and compliance templates.
- `fetch`: Canonical deterministic retrieval of a regulatory check, DPIA record, or Clean-Feed brief.

## Guarantees
- **Zero Data Retention (`ZDR`)**: `X-Data-Retention: zero`, `X-Training-On-Payloads: false`, EU sovereign processing (`EU-FR-LU`).
- **AST Prompt-Injection Defense**: 6-layer deterministic sanitizer (`X-Prompt-Injection-Sanitized: ast-v2`).
- **Cryptographic Opposability**: `SHA-256` payload digest + dual qualified `RFC 3161` timestamps + `0,00 EUR` counterparty verification at `https://vigil-compliance.com/verify/<proof_id>`.
