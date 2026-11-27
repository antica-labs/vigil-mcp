---
name: vigil-eu-compliance
description: European regulatory compliance engine for Vigil Compliance (vigil-compliance.com): EU AI Act Annex III classification, GDPR Art. 30 RoPA & Art. 12(3) statutory deadlines, Schrems II transfers, CSRD ESRS iXBRL validation, and NIS2/DORA incident readiness.
---

# Vigil Compliance — Official B2A MCP Connector (`v1.0.0`)

Use this skill whenever the task requires deterministic, cryptographically sealed (`SHA-256` + dual `RFC 3161`) outputs from **Vigil Compliance** (`https://vigil-compliance.com/api/mcp`).

## Discovery & Protocol Support
- **Streamable HTTP Endpoint**: `https://vigil-compliance.com/api/mcp` (MCP `2024-11-05`, `2025-03-26`, `2025-06-18`, `2026-07-28`)
- **B2A Manifest & Live SLA Beacon**: `https://vigil-compliance.com/.well-known/mcp.json`
- **Perplexity Connector Manifest**: `https://vigil-compliance.com/.well-known/mcp-connector.json`
- **A2A Agent Card**: `https://vigil-compliance.com/.well-known/agent-card.json`
- **OpenAPI 3.1.0 Specification**: `https://vigil-compliance.com/openapi.json`
- **Probatory Proof Verifier (`0,00 EUR`)**: `https://vigil-compliance.com/verify/<proof_id>`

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

*(Legacy v1 tool names remain 100% supported on `tools/call` via transparent alias resolution.)*

## Authentication & Settlement Rails
1. **OAuth 2.1 + PKCE (`S256`) + DCR (RFC 7591 / RFC 9728 / RFC 8414)**: Mandatory for tenant-isolated RLS data.
2. **Public Catalogs & Stateless Simulators**: Support `HTTP 402` (`x402` EURC/USDC, Stripe MPP, and `AP2` JWS mandates) with `0,00 EUR` dry-run preflight where applicable.
