# Security Skills Reference

## Overview

The security pipeline is powered by **5 domain knowledge files** (skills) that cover the entire developer security lifecycle, based on the [developer-security-handbook](https://github.com/Enricrypto/developer-security-handbook).

Total: **41 KB** of security expertise

---

## Part I: Identity & Workstation Hardening (6 KB)

**File:** `~/.claude/skills/security/identity-workstation-hardening.md`

**Focus:** Threat vectors originating at the developer endpoint

**Sections:**

### 1. SSH Key Hygiene
- Generate with strong passphrase (16+ chars, mixed case, numbers, symbols)
- Rotate monthly
- YubiKey FIDO2 as gold standard (resident keys, touch-to-authenticate)
- No unencrypted keys on disk

### 2. GPG Commit Signing
- Generate GPG key with 3-month expiry
- Sign every commit (`git config --global commit.gpgSign true`)
- Verify "Verified" badges on GitHub
- Require signed commits in CI/CD

### 3. Password & Credential Management
- Use password manager (Bitwarden, 1Password, LastPass, KeePassXC)
- 16-24 character unique passwords
- Rotate every 3-6 months for critical accounts
- 2FA mandatory (prefer hardware keys over TOTP, never SMS)

### 4. Secrets Management
- Never share secrets (not even within teams)
- Use secure vault (HashiCorp Vault, AWS Secrets Manager)
- Never store in .env files
- Dynamic injection at runtime
- Automatic rotation policies

### 5. Firewall Policy
- Deny all by default, allow only necessary
- Block all inbound except SSH
- Monitor & restrict outbound (detect data exfiltration)
- Tools: UFW, OpenSnitch, Little Snitch

### 6. Endpoint Detection & Response (EDR)
- Deploy EDR agent (Wazuh, CrowdStrike, SentinelOne, Defender)
- Monitor: process spawning, SSH access, file changes, network connections
- Disable token caching in CLI tools
- Limit SSH agent forwarding

### 7. Incident Triggers
- Failed SSH/GPG passphrases (brute force)
- Unexpected commits (key compromise)
- Tokens in logs (exposure)
- Suspicious processes (malware)
- Unusual VPN/SSH IPs (account takeover)

---

## Part II: Supply Chain & Dependencies (8 KB)

**File:** `~/.claude/skills/security/supply-chain-security.md`

**Focus:** Everything entering development from outside

**Sections:**

### 8. No Blind Installs: Package Audit Checklist
- `npm audit` / `pip audit` / `go mod graph`
- Socket.dev for SCA (typosquats, malware, unusual permissions)
- Red flags: single maintainer, recent upload, suspicious permissions, obfuscated code
- Commit lockfiles (`package-lock.json`, `go.sum`, `requirements.txt`)
- Pin exact versions (no `^` or `~`)

### 9. Docker Security
**Dockerfile best practices:**
- Never run as root (add `USER` directive)
- Use minimal base images (alpine, distroless, not ubuntu)
- No secrets in layers (use `--build-arg`, not `COPY .env`)
- Scanning: Trivy (vulnerabilities), Dockle (best practices)
- Signing: Docker Content Trust (DCT) or Cosign

**Runtime hardening:**
- `--cap-drop=ALL` (drop all capabilities)
- `--read-only` (read-only filesystem)
- `--security-opt no-new-privs` (prevent privilege escalation)
- Resource limits: `--memory=256m`, `--cpus=0.5`
- Network isolation: `127.0.0.1:8080` (not `0.0.0.0`)

### 10. URL Verification Protocol
- Never trust search results (use official documentation)
- Go directly to official sources (GitHub, official websites)
- Domain forensics: verify certificate via padlock
- HTTPS mandatory (never HTTP)
- Prefer package managers (brew, apt, npm) over manual downloads
- VirusTotal check for suspicious files

### 11. PDF & File Traps
- Preview in browser, never download & open locally
- Warning signs: unexpected sender, urgent language, credential requests
- Sandboxing if local: Windows Sandbox, Firejail (Linux), App Sandbox (macOS)
- Incident response: disconnect network, scan with EDR, rotate credentials

---

## Part III: DevSecOps & Shift-Left (8 KB)

**File:** `~/.claude/skills/security/devsecops-shift-left.md`

**Focus:** Security baked into build pipeline and code

**Sections:**

### 12. Secure CI/CD Pipelines
**Ephemeral environments:**
- Fresh VM/container for every job
- No persistent state between runs
- Malware cannot persist

**OIDC instead of long-lived keys:**
- GitHub → AWS OIDC → 1-hour session tokens
- No API keys in .env or secrets
- Automatic expiration

**Secret scoping:**
- Only pass secrets to jobs that need them
- Not every job gets all secrets
- Environment-specific secrets (prod requires approval)

**Signed commits required:**
- Merge protection: require commit signatures
- GitHub Settings → Branches → Require signed commits

### 13. Secure Coding (OWASP Top 10)
1. **Input Validation:** Validate & sanitize all user input
2. **Output Encoding:** Prevent XSS (escape HTML, use DOMPurify)
3. **Parameterized Queries:** Prevent SQL injection (`?` placeholders, not string concat)
4. **Authentication:** Hash passwords (bcrypt/Argon2), HttpOnly cookies, CSRF tokens
5. **Error Handling:** Don't leak system info, log securely
6. **Least Privilege:** Run services as non-root, minimal permissions

**Example fixes:**
```typescript
// ❌ BAD: SQL injection
const query = `SELECT * FROM users WHERE email = '${email}'`;

// ✅ GOOD: Parameterized
const query = 'SELECT * FROM users WHERE email = ?';
db.query(query, [email]);

// ❌ BAD: XSS
res.send(`Results for: ${userInput}`);

// ✅ GOOD: Encoded
res.send(`Results for: ${escape(userInput)}`);
```

### 14. Security Testing: Shift Left
**SAST (Static Analysis):**
- SonarQube, Bandit (Python), ESLint + security plugins
- Run on every PR, fail if high/critical issues

**DAST (Dynamic Analysis):**
- OWASP ZAP, Burp Suite
- Test running applications
- Run on staging

**Dependency scanning:**
- Dependabot, Snyk, Renovate
- Detect vulnerable dependencies
- Automated update PRs

**Secret scanning:**
- GitGuardian, TruffleHog, git-secrets
- Block commits with exposed secrets
- Pre-commit hooks

---

## Part IV: Access & Infrastructure (9 KB)

**File:** `~/.claude/skills/security/access-infrastructure-security.md`

**Focus:** Who can reach what, and for how long

**Sections:**

### 15. VPN + 2FA Mandatory
- Access to production requires VPN
- 2FA mandatory: hardware keys > TOTP > never SMS
- Enable on: VPN, cloud accounts, GitHub, internal dashboards

### 16. Just-In-Time (JIT) Privileges
**Problem:** Developers have standing access to production

**Solution:** Temporary, on-demand, with approval

**Tools:**
- AWS IAM Identity Center (with SSO + approval)
- Azure PIM (Privileged Identity Management)
- Teleport (for SSH, Kubernetes, databases)
- HashiCorp Boundary

**Flow:** Request → MFA + approval → 1-hour session → automatic revocation

### 17. Cloud IAM: Least Privilege
**No wildcards:**
```json
// ❌ BAD
"Principal": "*",
"Action": "s3:*",
"Resource": "*"

// ✅ GOOD
"Principal": { "AWS": "arn:aws:iam::123:role/app-role" },
"Action": ["s3:GetObject"],
"Resource": "arn:aws:s3:::bucket/uploads/*"
```

**Encryption at rest:** KMS, Key Vault (not default keys)
**Encryption in transit:** TLS 1.3, mTLS for service-to-service
**MFA on admin:** Non-negotiable
**IaC scanning:** Checkov, tfsec (catch misconfigurations before deployment)

---

## Part V: Detect & Respond (10 KB)

**File:** `~/.claude/skills/security/detect-respond.md`

**Focus:** Detection when something slips through, response when it happens

**Sections:**

### 18. Security Logging & Alerting (SIEM)
**Centralized aggregation:**
- Wazuh (open-source, NIST/CIS rules)
- Elastic SIEM (ELK stack)
- Graylog (lightweight)
- Splunk (enterprise)

**What to log:**
- Developer machine: SSH access, sudo usage, network connections
- CI/CD: all job executions, secret access attempts
- Cloud: CloudTrail, Azure Monitor, GCP Audit Logs

**Alert rules:**
- > 5 SSH failures in 5 minutes → block, notify
- Secret accessed in non-deploy job → revoke, audit
- Code pushed from unknown IP → verify with user
- Unusual outbound connection → isolate host

### 19. Incident Response (NIST SP 800-61r2)
**Detection:** Alerts from SIEM, EDR findings, team reports

**Containment:** Isolate affected systems, revoke credentials, block attacker IP

**Eradication:** Remove malware, close entry points, delete backdoors

**Recovery:** Restore from clean backups, verify clean state, monitor for re-infection

**Post-mortem:** Analyze what happened, improve detection, update playbooks

**Tools:**
- GRR (remote forensics)
- TheHive + Cortex (case management)
- Zeek (network analysis)

---

## How Skills Are Used

### By Threat Scout
- Reads **all 5 skills** to understand the full threat landscape
- Uses handbook sections to categorize findings
- Maps each finding: "This is Part II §8 (package security)"

### By Risk Assessor
- Reads **all 5 skills** to understand business context
- Uses handbook guidance to score severity
- Maps to OWASP + NIST using handbook cross-references

### By Hardening Architect
- Reads **all 5 skills** to design remediations
- Uses handbook best practices for tool selection
- References handbook patterns for code/config examples

### By Code Hardener
- Reads **Part III** (DevSecOps & Secure Coding)
- Reads **Part II** (for dependency handling)
- Uses OWASP + parameterized queries patterns

### By Infra Hardener
- Reads **Part IV** (Access & Infrastructure)
- Reads **Part V** (for logging setup)
- Reads **Part III** (for CI/CD hardening)

### By Security Verifier
- Reads **all 5 skills** to understand what tools to run
- Maps findings to verification tools
- Cross-checks tools against handbook recommendations

### By Compliance Validator
- Reads **all 5 skills** to assess handbook alignment
- Verifies coverage across all 5 parts
- Assesses residual risk against handbook threat models

---

## Customization

### Adding Company-Specific Rules

Edit any skill file to add your organization's requirements:

```bash
# Example: Add company-specific SSO requirement
nano ~/.claude/skills/security/identity-workstation-hardening.md
# Add section: "MyCompany-Specific: All SSH Keys on YubiKey"
```

Agents will read these custom sections when assessing your systems.

### Extending with New Tools

Add new security tools to the skills:

```bash
# Example: Add custom YAML validator
nano ~/.claude/skills/security/devsecops-shift-left.md
# Add section: "MyCompany: Custom YAML Validation"
```

Agents will incorporate these when designing remediations.

### Creating Stack-Specific Skills

If your stack has unique security concerns, create a custom skill:

```bash
cp ~/.claude/skills/security/devsecops-shift-left.md \
   ~/.claude/skills/security/my-golang-security.md

# Edit to focus on Go-specific patterns
nano ~/.claude/skills/security/my-golang-security.md
```

---

## Tool Recommendations from Skills

Organized by handbook section:

### Part I: Identity & Workstation
- **SSH:** YubiKey (FIDO2), NitroKey
- **GPG:** GnuPG (built-in), GPG Suite (macOS)
- **Password Manager:** Bitwarden, 1Password, LastPass, KeePassXC
- **Secrets Vault:** HashiCorp Vault, AWS Secrets Manager, Azure Key Vault
- **Firewall:** UFW (Linux), Little Snitch (macOS), Windows Firewall
- **EDR:** Wazuh, CrowdStrike, SentinelOne, Microsoft Defender

### Part II: Supply Chain
- **Audit:** `npm audit`, `pip audit`, Socket.dev
- **Docker Scanning:** Trivy, Dockle
- **Image Signing:** Docker Content Trust (DCT), Cosign
- **Secret Scanning:** TruffleHog, git-secrets

### Part III: DevSecOps
- **SAST:** SonarQube, Bandit, ESLint + plugins
- **DAST:** OWASP ZAP, Burp Suite
- **Dependency Scan:** Dependabot, Snyk, Renovate
- **Secret Scan:** GitGuardian, TruffleHog, git-secrets

### Part IV: Access & Infrastructure
- **Cloud IAM:** AWS IAM Identity Center, Azure PIM, Teleport, Boundary
- **IaC Scanning:** Checkov, tfsec
- **Encryption:** KMS (AWS), Key Vault (Azure), Cloud KMS (GCP)

### Part V: Detect & Respond
- **SIEM:** Wazuh, Elastic, Graylog, Splunk
- **Anomaly Detection:** Falco, Osquery
- **Incident Response:** TheHive, Cortex, GRR, Zeek

---

## Quick Lookup

Find guidance for specific security concerns:

| Concern | Skill | Section |
|---|---|---|
| SSH key compromise | Part I | Section 1 |
| Forged commits | Part I | Section 2 |
| Weak passwords | Part I | Section 3 |
| Leaked credentials | Part I | Sections 4, 5 |
| Malware on dev machine | Part I | Section 7 |
| Malicious package | Part II | Section 8 |
| Container vulnerability | Part II | Section 9 |
| Phishing download | Part II | Section 10 |
| PDF exploit | Part II | Section 11 |
| CI/CD compromise | Part III | Section 12 |
| Code injection | Part III | Section 13 |
| Missing security tests | Part III | Section 14 |
| Unauthorized access | Part IV | Sections 15, 16 |
| Cloud misconfiguration | Part IV | Section 17 |
| Undetected breach | Part V | Section 18 |
| Security incident | Part V | Section 19 |

---

## File Sizes & Metrics

| Skill | File | Size | Sections | Content |
|---|---|---|---|---|
| Part I | identity-workstation-hardening.md | 6 KB | 1-7 | SSH, GPG, passwords, vault, firewall, EDR |
| Part II | supply-chain-security.md | 8 KB | 8-11 | Packages, Docker, URLs, PDFs |
| Part III | devsecops-shift-left.md | 8 KB | 12-14 | CI/CD, coding, testing |
| Part IV | access-infrastructure-security.md | 9 KB | 15-17 | VPN, JIT, IAM, encryption, IaC |
| Part V | detect-respond.md | 10 KB | 18-19 | SIEM, anomaly detection, IR |
| **Total** | | **41 KB** | **19 sections** | Full lifecycle |

---

## Integration with Agents

Skills are **automatically loaded** by agents as needed. You don't need to manually load them—the agents will read them during their analysis.

If you want to reference a skill directly in your audit:

```bash
# Read a skill to understand handbook guidance
Read ~/.claude/skills/security/devsecops-shift-left.md

# Then ask Threat Scout to focus on specific section
# "Pay special attention to Part III §12 (CI/CD pipelines)"
```

---

## Updates & Maintenance

The skills are based on the [developer-security-handbook](https://github.com/Enricrypto/developer-security-handbook), which is actively maintained.

To update your local skills with handbook changes:

```bash
# 1. Check handbook for updates
# https://github.com/Enricrypto/developer-security-handbook

# 2. Update relevant skill file
nano ~/.claude/skills/security/[skill-name].md

# 3. Test with Threat Scout to verify changes are effective
```

---

## Summary

The 5 security skills provide comprehensive coverage of the entire developer security lifecycle:

- **Part I:** Identity & Workstation (endpoint security)
- **Part II:** Supply Chain (dependency & download security)
- **Part III:** DevSecOps (code & pipeline security)
- **Part IV:** Access & Infrastructure (network & cloud security)
- **Part V:** Detect & Respond (monitoring & incident response)

Together: **41 KB of security expertise** powering all 7 agents.
