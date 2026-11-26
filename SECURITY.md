# Política de Segurança - PathPilot

## Versões Suportadas

| Versão | Suportada |
|--------|:---------:|
| 5.1.x  | ✅        |
| 5.0.x  | ❌        |
| 4.0.x  | ✅        |
| < 4.0  | ❌        |

> **Nota**: PathPilot atualmente está na versão `v1.0.0`. A tabela acima refere-se à versão do **Python** utilizada. Recomendamos Python **3.11+** (série 3.x). Versões Python 3.10 e anteriores podem funcionar mas não recebem correções de segurança.

---

## Reportando Vulnerabilidades

**NÃO** abra issues públicas para vulnerabilidades de segurança.

### Como Reportar

Envie e-mail para: **enzovieira.trabalho@outlook.com**

Assunto: `[SECURITY] PathPilot - <breve descrição>`

Inclua no corpo:
- Descrição da vulnerabilidade
- Passos para reproduzir (PoC se possível)
- Impacto estimado
- Versão do PathPilot / Python / OS afetados
- Seu nome/handle para créditos (opcional)

### Tempo de Resposta

| Etapa | Prazo |
|-------|-------|
| Confirmação de recebimento | ≤ 48h |
| Avaliação inicial | ≤ 5 dias úteis |
| Correção (se confirmada) | ≤ 30 dias |
| Divulgação coordenada | Após patch liberado |

---

## Escopo de Segurança

### ✅ In Scope
- Criptografia Fernet (variáveis sensíveis)
- HMAC-SHA256 (integridade logs auditoria)
- Validação de input (path traversal, null bytes, injection)
- Backup/restore com checksum SHA-256
- Gerenciamento de chaves (`.env`, `crypto-keygen`)
- Operações destrutivas com confirmação interativa
- Sanitização de paths (`sanitize_path`, `safe_join`)
- Scope `system` requer Administrador

### ❌ Out of Scope
- Vulnerabilidades no Python/stdlib
- Vulnerabilidades em dependências (typer, rich, cryptography, pydantic, etc.) — reporte *upstream*
- Configuração incorreta do `.env` pelo usuário
- Uso indevido da CLI (ex: rodar como admin sem necessidade)
- Engenharia social / phishing

---

## Modelo de Ameaças (Resumo)

| Ativo | Ameaça | Mitigação |
|-------|--------|-----------|
| Variáveis sensíveis (API tokens, senhas) | Leitura não autorizada | Fernet (AES-128-CBC + HMAC) em repouso; chave só em `.env` |
| Logs de operação (auditoria) | Adulteração | HMAC-SHA256 por entrada; `log-verify` detecta |
| Backups PATH | Corrupção/tampering | Checksum SHA-256; `backup-verify` valida |
| PATH do sistema | Modificação acidental/maliciosa | Confirmação interativa; scope `system` = admin; `--dry-run` |
| Input do usuário (paths, vars) | Injection, traversal | `sanitize_path`, `safe_join`, validação Pydantic |

---

## Boas Práticas para Usuários

1. **Gere chaves fortes**:
   ```bash
   pathpilot crypto-keygen
   # Copie saída para PATHPILOT_FERNET_KEY no .env
   # Use PATHPILOT_HMAC_KEY com 32+ chars aleatórios
   ```

2. **Proteja o `.env`**:
   - Nunca commite `.env` (já no `.gitignore`)
   - Permissões restritas: `chmod 600 .env` (Linux/WSL) ou ACL Windows

3. **Use `--dry-run`** antes de operações destrutivas (`restore --full`, `remove`, `sync`)

4. **Verifique backups periodicamente**:
   ```bash
   pathpilot backup-verify <id>
   pathpilot log-verify
   ```

5. **Mantenha dependências atualizadas**:
   ```bash
   pip install --upgrade pathpilot
   # ou
   pipx upgrade pathpilot
   ```

6. **Monitore Dependabot alerts** no GitHub (Settings → Security → Dependabot alerts)

---

## Divulgação Responsável

Seguimos **Coordinated Vulnerability Disclosure (CVD)**:

1. Reporte privado → 2. Confirmação → 3. Desenvolvimento fix → 4. Release patch → 5. Divulgação pública (advisory + changelog)

Créditos dados no advisory (se desejado). Não pagamos bounties.

---

## Histórico de Advisories

| Data | Versão | CVE | Descrição |
|------|--------|-----|-----------|
| — | — | — | Nenhum advisory publicado até o momento |

---

## Contato Segurança

- **E-mail**: enzovieira.trabalho@outlook.com
- **GPG/PGP**: Não disponível no momento (use e-mail)
- **GitHub Security Advisories**: [PathPilot Security](https://github.com/EnzoVieira3012/PathPilot/security/advisories)

---

## Atualizações desta Política

Esta política pode ser atualizada. Verifique a data no topo do arquivo ou o [histórico](https://github.com/EnzoVieira3012/PathPilot/blob/main/SECURITY.md).

**Última atualização**: 2026-11-26 (v1.0.0)
