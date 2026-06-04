# Software Security Agentic Pipeline

A **7-agent security audit pipeline** that mirrors the feature-factory chain, designed to systematically discover, assess, remediate, and verify security vulnerabilities across codebases and infrastructure. Built on the [developer-security-handbook](https://github.com/Enricrypto/developer-security-handbook) framework (19 security sections across 5 domains).

---

## What This Is

This is **not** another static security checklist. This is a **repeatable, agentic workflow** that:

- **Discovers** security threats systematically (Threat Scout)
- **Prioritizes** findings by real business risk (Risk Assessor)
- **Designs** actionable remediation plans (Hardening Architect)
- **Fixes** both code and infrastructure in parallel (Code + Infra Hardeners)
- **Verifies** all fixes with automated tools (Security Verifier)
- **Sign-offs** with comprehensive final reports (Compliance Validator)

All with **3 human checkpoints** to keep you in control.

---

## The 7-Agent Pipeline

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                           │
│  TARGET (codebase / environment / PR)                                    │
│  ↓                                                                        │
│  [01] THREAT SCOUT ──────→ Threat Landscape Report                       │
│  ↓                          (20-50 findings, mapped to handbook)          │
│  [02] RISK ASSESSOR ──────→ Risk Register                                │
│  ↓                          (Critical/High/Medium/Low, scored)            │
│  ⏸  CHECKPOINT 1: Approve Risk Register                                  │
│  ↓                                                                        │
│  [03] HARDENING ARCHITECT → Hardening Brief                              │
│  ↓                          (step-by-step remediation plan)              │
│  ⏸  CHECKPOINT 2: Approve Hardening Brief                                │
│  ↓                                                                        │
│  [04] CODE HARDENER ─┐                                                   │
│        (in parallel)  ├──→ Code Hardening Summary + Infra Summary        │
│  [05] INFRA HARDENER ┘     (all fixes committed with tests)             │
│  ↓                                                                        │
│  [06] SECURITY VERIFIER ──→ Verification Report                          │
│  ↓                          (npm audit, trivy, checkov, etc. results)    │
│  [07] COMPLIANCE VALIDATOR → Final Security Report                       │
│  ↓                          (sign-off ready, residual risk assessed)     │
│  ⏸  CHECKPOINT 3: Deploy / Document / Open PR                            │
│                                                                           │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## The 5 Security Skills (Domain Knowledge)

Each skill covers a part of the developer-security-handbook:

### 🔐 Part I: Identity & Workstation (6 KB)
SSH key hygiene, GPG commit signing, password managers, secrets vaults, firewall policies, EDR monitoring.

**Sections:** 1-7 (SSH Keys → Compromised Device Monitoring)

### 📦 Part II: Supply Chain & Dependencies (8 KB)
Package auditing, lockfile policies, Docker hardening, URL verification, PDF/file traps.

**Sections:** 8-11 (No Blind Installs → Weaponized PDFs)

### 🛡️ Part III: DevSecOps & Shift-Left (8 KB)
CI/CD security, secure coding (OWASP Top 10), SAST/DAST tools, secret scanning, dependency scanning.

**Sections:** 12-14 (Secure Pipelines → Security Testing)

### 🔑 Part IV: Access & Infrastructure (9 KB)
VPN + 2FA, JIT privileges, IAM least privilege, encryption at rest/in transit, IaC security scanning.

**Sections:** 15-17 (VPN Access → Cloud Security Shared Responsibility)

### 🚨 Part V: Detect & Respond (10 KB)
SIEM setup, anomaly detection, cloud logging, incident response playbooks, forensics.

**Sections:** 18-19 (Security Logging & Alerting → Incident Response)

---

## The 7 Agents (Specialized Roles)

| Agent | Role | Input | Output | Lines |
|---|---|---|---|---|
| **01: Threat Scout** | Read-only recon of attack surface across all 5 handbook parts | Target description | Threat Landscape Report | 8 KB |
| **02: Risk Assessor** | Score findings (Critical/High/Medium/Low) by likelihood × impact | Threat Report | Risk Register | 7 KB |
| **03: Hardening Architect** | Design concrete, actionable remediation plan | Risk Register | Hardening Brief | 11 KB |
| **04: Code Hardener** | Implement application-layer fixes (never touches infra) | Hardening Brief | Code Hardening Summary | 9 KB |
| **05: Infra Hardener** | Implement infrastructure fixes (never touches code) | Hardening Brief | Infra Hardening Summary | 15 KB |
| **06: Security Verifier** | Run automated tools (npm audit, trivy, checkov, etc.) | All summaries | Verification Report | 14 KB |
| **07: Compliance Validator** | Final quality gate: verify completeness, no regressions, residual risk | All reports | Final Security Report | 17 KB |

**Total agent content:** 81 KB of specialized instructions

---

## Installation & Setup

### Prerequisites

- **Claude Code** (or this can be used via the Anthropic API)
- **~/.claude/** directory structure already in place (you have it)
- Git & GitHub CLI (`gh`) for pushing

### Step 1: Verify Files Are in Place

All files are created locally at:

```bash
# Skills (domain knowledge)
~/.claude/skills/security/
  ├── identity-workstation-hardening.md
  ├── supply-chain-security.md
  ├── devsecops-shift-left.md
  ├── access-infrastructure-security.md
  ├── detect-respond.md
  └── security-pipeline/
      └── SKILL.md (orchestrator)

# Agents (specialized roles)
~/.claude/agents/
  ├── sec-01-threat-scout.md
  ├── sec-02-risk-assessor.md
  ├── sec-03-hardening-architect.md
  ├── sec-04-code-hardener.md
  ├── sec-05-infra-hardener.md
  ├── sec-06-security-verifier.md
  └── sec-07-compliance-validator.md
```

Verify installation:
```bash
ls -la ~/.claude/skills/security/
ls -la ~/.claude/agents/sec-*.md
```

### Step 2: Activate the Pipeline

```bash
Read ~/.claude/skills/security/security-pipeline/SKILL.md
```

This loads the orchestrator. Follow its instructions to invoke Threat Scout on any target.

---

## How to Use

### Basic Flow (3 Human Checkpoints)

```bash
# 1. Read the orchestrator
Read ~/.claude/skills/security/security-pipeline/SKILL.md

# 2. Describe your target
"Audit the rebroker codebase for security vulnerabilities"

# 3. Invoke Agent 1 (Threat Scout)
# Use the Agent tool: subagent_type=general-purpose
# Point to: ~/.claude/agents/sec-01-threat-scout.md
# Input: your target description

# 4. Review Agent 1's output
# → Threat Landscape Report (~20-50 findings)

# 5. Invoke Agent 2 (Risk Assessor)
# → Risk Register (Critical/High/Medium/Low, scored)

# ⏸  CHECKPOINT 1: Approve the Risk Register
# Decision: Fix in priority order? Defer some findings?

# 6. Invoke Agent 3 (Hardening Architect)
# → Hardening Brief (step-by-step remediation)

# ⏸  CHECKPOINT 2: Approve the Hardening Brief
# Decision: Proceed with fixes? Adjust scope?

# 7. Invoke Agents 4 & 5 in parallel
# Code Hardener (code-layer fixes only)
# Infra Hardener (infra-layer fixes only)

# 8. Invoke Agent 6 (Security Verifier)
# Runs: npm audit, trivy, checkov, tfsec, SonarQube, etc.
# → Verification Report (pass/fail for each fix)

# 9. Invoke Agent 7 (Compliance Validator)
# → Final Security Report (sign-off ready)

# ⏸  CHECKPOINT 3: Deploy / Document / Open PR
# Decision: Ready for production?
```

**Estimated time:** 2-4 hours per full audit (depending on codebase size)

---

### Example: Auditing a Node.js Web App

```bash
# Step 1: Read the orchestrator
Read ~/.claude/skills/security/security-pipeline/SKILL.md

# Step 2: Invoke Threat Scout
You are Threat Scout. Audit the following Node.js web app for security vulnerabilities:

Target: ~/rebroker/app
Focus areas:
- Source code (input validation, auth, secrets)
- package.json dependencies
- .env files (secrets exposure)
- Docker setup (base image, non-root user)
- CI/CD pipelines (.github/workflows)
- IaC files (Terraform, CloudFormation)

Output: Threat Landscape Report mapping all findings to handbook sections.

# Step 3: Review the Threat Landscape Report
# Threat Scout outputs: ~30 findings across all 5 handbook parts
# Example findings:
#   - CRITICAL: SQL injection in /api/users/search
#   - CRITICAL: Hardcoded AWS secret in .env
#   - HIGH: XSS in user comments
#   - HIGH: Long-lived API keys in CI/CD
#   - MEDIUM: No EDR monitoring
#   etc.

# Step 4: Invoke Risk Assessor
You are Risk Assessor. Score and prioritize these findings:

Input: [Threat Landscape Report from Agent 1]

Output: Risk Register with:
- Each finding scored Critical/High/Medium/Low
- Likelihood × Impact calculation
- OWASP Top 10 mapping
- NIST CSF mapping
- Handbook section cross-reference

# Step 5: CHECKPOINT 1 - Review Risk Register
# You review the Risk Register and decide:
# "Proceed with all Critical/High fixes. Defer Medium items to Phase 2."

# Step 6: Invoke Hardening Architect
You are Hardening Architect. Design remediation plan:

Input: [Risk Register from Agent 2]

Output: Hardening Brief with:
- Step-by-step fix instructions for each finding
- Exact file paths and line numbers
- Code/config examples
- Tool specifications (versions, commands)
- Implementation order and dependencies
- Effort estimates

Example fixes:
  Fix 1: SQL Injection
    Location: src/routes.ts:145
    Current: const query = `SELECT * FROM users WHERE email = '${email}'`
    Fixed: const query = 'SELECT * FROM users WHERE email = ?'
    
  Fix 2: Hardcoded Secret
    Location: .env file, .env.example, src/config.ts
    Move: AWS_SECRET_ACCESS_KEY → AWS Secrets Manager
    Refactor: Code reads from process.env or AWS SDK

# Step 7: CHECKPOINT 2 - Review Hardening Brief
# You review and approve: "Start Phase 1 fixes (Code + Infra in parallel)"

# Step 8: Code Hardener
You are Code Hardener. Implement code-layer fixes:

Input: [Hardening Brief from Agent 3]

- Fix SQL injection: parameterized queries
- Fix hardcoded secret: refactor to env vars
- Fix XSS: add output encoding
- Update vulnerable dependencies
- Add security-focused tests
- Run: npm run type-check, npm run lint, npm test

Output: Code Hardening Summary with:
- All commits made (with security explanations)
- Test results (all passing)
- Type checking (0 errors)
- Linting (0 errors)

# Step 9: Infra Hardener (in parallel with Code Hardener)
You are Infra Hardener. Implement infra-layer fixes:

Input: [Hardening Brief from Agent 3]

- Update CI/CD YAML: use OIDC instead of long-lived API keys
- Harden Dockerfile: non-root user, minimal base image
- Update Terraform: enable S3 encryption, RDS KMS, security groups
- Add IaC scanning (Checkov, tfsec) to CI/CD
- Enable CloudTrail and SIEM integration

Output: Infra Hardening Summary with:
- All commits made
- IaC scanning results (Checkov, tfsec passed)
- Docker scanning results (Trivy, Dockle passed)

# Step 10: Security Verifier
You are Security Verifier. Run automated tools:

Input: [Code Summary + Infra Summary]

Run:
- npm audit → 0 HIGH/CRITICAL vulnerabilities
- SonarQube → 0 security hotspots
- TruffleHog → 0 secrets in git history
- Checkov → 487 checks passed, 0 failed
- tfsec → 0 HIGH/CRITICAL issues
- Trivy → Docker image: 0 vulnerabilities
- Dockle → Dockerfile: 0 critical issues
- Integration tests → all pass
- Smoke tests → health check OK

Output: Verification Report with:
- Tool results (all PASS)
- Cross-reference: each Risk Register finding → verification tool
- Residual risk assessment

# Step 11: Compliance Validator
You are Compliance Validator. Final quality gate:

Input: [All upstream reports]

Verify:
- Completeness: every Risk Register finding addressed ✅
- Quality: fixes actually remediate vulnerabilities ✅
- No regressions: existing tests still pass ✅
- Residual risk: clearly documented ✅
- Handbook alignment: strong coverage ✅

Output: Final Security Report with:
- Executive summary
- Detailed fix inventory
- Verification results
- Handbook coverage assessment
- Sign-off recommendation: ✅ APPROVED FOR PRODUCTION

# Step 12: CHECKPOINT 3 - Deploy / Document / Open PR
# You review the Final Report and decide:
# "All Critical/High findings fixed and verified. Ready to merge and deploy."
```

---

## Key Concepts

### The Checkpoint Pattern

Like feature-factory, the security pipeline has **3 human decision points**:

| Checkpoint | What You Review | Your Decision | Next Step |
|---|---|---|---|
| **1: Risk Register** | Prioritized findings with scores | Fix all? Defer some? | Proceed to Hardening Architect |
| **2: Hardening Brief** | Concrete remediation plans | Approve scope? Adjust? | Code + Infra Hardeners start |
| **3: Final Report** | All fixes verified, residual risk assessed | Ready to deploy? | Merge PR / Deploy |

### Code vs. Infra Separation

The pipeline **strictly separates** code and infrastructure fixes:

- **Code Hardener:** Input validation, parameterized queries, secrets removal, dependency updates
  - Never touches: CI/CD YAML, Docker, IAM, IaC, networking
  
- **Infra Hardener:** CI/CD pipelines, Docker security, IAM policies, networking, encryption, logging, IaC
  - Never touches: Application code, business logic

This separation prevents conflicts and allows **parallel work**.

### Verification-First Approach

Security Verifier runs **automated tools**, not manual spot-checks:

- **npm audit** — Dependency vulnerabilities
- **SonarQube / Bandit** — Code security hotspots
- **TruffleHog / git-secrets** — Exposed secrets
- **Checkov / tfsec** — IaC misconfigurations
- **Trivy / Dockle** — Container vulnerabilities
- **Type checking, linting, tests** — Code quality

All verifications are **pass/fail and traceable**.

---

## Architecture & Design

### Why 7 Agents?

Each agent has **one responsibility**:

1. **Threat Scout** — See the landscape (no decisions, no fixes)
2. **Risk Assessor** — Prioritize (scoring, not implementation)
3. **Hardening Architect** — Design (specific plans, not execution)
4. **Code Hardener** — Fix code (isolated concern)
5. **Infra Hardener** — Fix infra (isolated concern)
6. **Security Verifier** — Verify (tools, not judgment)
7. **Compliance Validator** — Sign off (final check)

This separation of concerns means:
- **Expertise is concentrated** — each agent is an expert in one domain
- **Work scales** — you can parallelize Code + Infra Hardeners
- **Quality improves** — fewer handoffs, fewer mistakes
- **Decisions are clear** — 3 checkpoints, not 7

### Why 5 Skills?

The pipeline covers the **entire developer security lifecycle**:

- **Part I: Identity** — Compromises start at the developer endpoint
- **Part II: Supply Chain** — Vulnerabilities enter via dependencies
- **Part III: DevSecOps** — Issues are caught in the build pipeline
- **Part IV: Access & Infra** — Control over who can do what
- **Part V: Detect & Respond** — Detection when something slips through

Together, they provide **360° security coverage**.

---

## Integration with Claude Code

This pipeline is designed for **Claude Code**. You activate it by reading the orchestrator skill:

```bash
Read ~/.claude/skills/security/security-pipeline/SKILL.md
```

Then invoke agents using the Agent tool (or manually point to agent files).

### Works Alongside Feature Factory

The security pipeline is **independent** of feature-factory but follows the same patterns:

**Feature Factory** (build features correctly):
- Researcher → Story Writer → Spec Writer → Backend/Frontend Builders → Test Verifier → Validator

**Security Pipeline** (harden codebases correctly):
- Threat Scout → Risk Assessor → Hardening Architect → Code/Infra Hardeners → Security Verifier → Compliance Validator

You can run security audits **before, during, or after** feature development.

---

## Handbook Foundation

This entire pipeline is built on the [developer-security-handbook](https://github.com/Enricrypto/developer-security-handbook), which covers:

### Part I: Developer Identity & Workstation
1. SSH Keys: Hackers' Easiest Target
2. Lock Down Commits with GPG
3. Strong Password Practices & Credential Management
4. Secrets Aren't for Sharing
5. Don't Store Secrets in .env Files
6. Secure Firewall Policy
7. Monitor for Compromised Devices

### Part II: Supply Chain & Dependencies
8. No Blind Installs: Treat Each Package Like a Trojan
9. Don't Let Docker Be Your Trojan Horse
10. Verify Website URLs Carefully
11. Weaponized PDFs & File Traps

### Part III: DevSecOps & Shift-Left
12. Secure Your CI/CD Pipelines
13. Secure Coding: Write Code That Resists Attacks
14. Security Testing: Shift Left and Catch Issues Early

### Part IV: Access & Infrastructure
15. VPN Connection Required for Critical Resources
16. Implement Just-In-Time (JIT) Privileges
17. Cloud Security: Shared Responsibility Model

### Part V: Detect & Respond
18. Security Logging & Alerting
19. Incident Response: Be Prepared for the Worst

---

## Features

✅ **7-agent chain** — Each agent specializes in one security domain
✅ **5 security skills** — 41 KB of handbook-based domain knowledge
✅ **3 human checkpoints** — You stay in control (like feature-factory)
✅ **Code ↔ Infra separation** — Parallel work, no conflicts
✅ **Automated verification** — npm audit, trivy, checkov, SonarQube, etc.
✅ **Comprehensive reporting** — Risk registers, hardening briefs, final reports
✅ **OWASP + NIST alignment** — Industry-standard frameworks
✅ **Loop-back mechanism** — If verification fails, builders fix & re-verify

---

## Quick Reference

### Files by Location

**Skills (domain knowledge):**
- `~/.claude/skills/security/identity-workstation-hardening.md` (Part I)
- `~/.claude/skills/security/supply-chain-security.md` (Part II)
- `~/.claude/skills/security/devsecops-shift-left.md` (Part III)
- `~/.claude/skills/security/access-infrastructure-security.md` (Part IV)
- `~/.claude/skills/security/detect-respond.md` (Part V)
- `~/.claude/skills/security/security-pipeline/SKILL.md` (Orchestrator)

**Agents (specialized roles):**
- `~/.claude/agents/sec-01-threat-scout.md`
- `~/.claude/agents/sec-02-risk-assessor.md`
- `~/.claude/agents/sec-03-hardening-architect.md`
- `~/.claude/agents/sec-04-code-hardener.md`
- `~/.claude/agents/sec-05-infra-hardener.md`
- `~/.claude/agents/sec-06-security-verifier.md`
- `~/.claude/agents/sec-07-compliance-validator.md`

### Total Content

- **Skills:** 41 KB (5 domain knowledge files)
- **Agents:** 81 KB (7 specialized role files)
- **Orchestrator:** 9.5 KB
- **Total:** ~131.5 KB of security expertise

---

## Advanced Usage

### Running on a Specific Codebase

```bash
Read ~/.claude/skills/security/security-pipeline/SKILL.md

# Then invoke Threat Scout with your target:
You are Threat Scout. Audit [project path] for security vulnerabilities.
Focus: code, dependencies, CI/CD, secrets, Docker, IaC, IAM configs.
Output: Threat Landscape Report.
```

### Customizing for Your Stack

Edit the skills files to add project-specific rules:

```bash
# Example: Add company-specific security requirements
nano ~/.claude/skills/security/devsecops-shift-left.md
# Add section: "MyCompany-Specific Rules"
```

### Integrating into CI/CD

Run Threat Scout on every PR:

```yaml
# .github/workflows/security-audit.yml
name: Security Audit
on: [pull_request]
jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "Threat Scout audit needed"
        # Trigger Threat Scout on PR diff
```

---

## What's NOT Included

❌ Vulnerability database (use Snyk, CVE feeds instead)
❌ Penetration testing (this is assessment + hardening, not pentesting)
❌ Real-time threat intelligence (integrate with security platforms)
❌ Automated fixes without human approval (all 3 checkpoints require you)

---

## License

This pipeline is built on the **developer-security-handbook** framework. Use it freely to audit and harden your projects.

---

## Next Steps

1. **Verify installation:**
   ```bash
   ls -la ~/.claude/skills/security/
   ls -la ~/.claude/agents/sec-*.md
   ```

2. **Read the orchestrator:**
   ```bash
   Read ~/.claude/skills/security/security-pipeline/SKILL.md
   ```

3. **Audit your first codebase:**
   ```bash
   You are Threat Scout. Audit [project] for security vulnerabilities...
   ```

4. **Follow the 3 checkpoints** and watch the pipeline work

---

**Built with:** Claude Code + Agentic Architecture + Developer Security Handbook

**Questions?** Check the supporting docs:
- `ARCHITECTURE.md` — Deep dive into agent roles and responsibilities
- `SKILLS_REFERENCE.md` — Full breakdown of the 5 security skills
- `AGENTS_GUIDE.md` — Step-by-step guide to each agent
