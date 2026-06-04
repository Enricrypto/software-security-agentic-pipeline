# Architecture & Design

## System Overview

The Software Security Agentic Pipeline is a **7-stage security assessment and remediation framework** designed to discover, prioritize, fix, and verify security vulnerabilities in software systems.

```
┌──────────────────────────────────────────────────────────────────┐
│                     SECURITY AUDIT TARGET                         │
│              (Codebase / Environment / Pull Request)              │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                    ┌────────▼────────┐
                    │  THREAT SCOUT   │  ← Agent 01
                    │  (Recon, 8 KB)  │
                    └────────┬────────┘
                             │
                    ┌────────▼─────────────┐
                    │  RISK ASSESSOR       │  ← Agent 02
                    │  (Scoring, 7 KB)    │
                    └────────┬─────────────┘
                             │
                    ⏸ CHECKPOINT 1 ⏸
                    Approve Risk Register
                             │
                    ┌────────▼─────────────────────┐
                    │  HARDENING ARCHITECT         │  ← Agent 03
                    │  (Design, 11 KB)            │
                    └────────┬─────────────────────┘
                             │
                    ⏸ CHECKPOINT 2 ⏸
                    Approve Hardening Brief
                             │
          ┌──────────────────┴──────────────────┐
          │                                      │
   ┌──────▼──────┐                       ┌──────▼──────┐
   │  CODE       │                       │  INFRA      │
   │  HARDENER   │  ◄──── PARALLEL ────► │  HARDENER   │  ← Agents 04 & 05
   │  (Fix code, │                       │  (Fix infra,│
   │  9 KB)      │                       │  15 KB)     │
   └──────┬──────┘                       └──────┬──────┘
          │                                      │
          └──────────────────┬───────────────────┘
                             │
                    ┌────────▼──────────────┐
                    │  SECURITY VERIFIER    │  ← Agent 06
                    │  (Tools, 14 KB)      │
                    └────────┬──────────────┘
                             │
                    ┌────────▼────────────────────┐
                    │  COMPLIANCE VALIDATOR       │  ← Agent 07
                    │  (Sign-off, 17 KB)        │
                    └────────┬───────────────────┘
                             │
                    ⏸ CHECKPOINT 3 ⏸
                    Approve Final Report
                             │
              ┌──────────────▼──────────────┐
              │   READY FOR DEPLOYMENT      │
              │  (with residual risk noted) │
              └─────────────────────────────┘
```

---

## Agent Responsibilities

### Stage 1: Threat Scout (Agent 01)

**Role:** Reconnaissance & threat landscape mapping

**Input:**
- Target description (codebase path, environment, PR)
- All 5 security skills

**Process:**
1. Scan all areas systematically:
   - Source code (input validation, auth, crypto, errors)
   - Dependencies (package.json, go.mod, requirements.txt, etc.)
   - CI/CD configuration (GitHub Actions, GitLab CI, Jenkins, etc.)
   - Environment handling (.env, secrets, credentials)
   - Infrastructure (Docker, IaC, cloud configs)
   - IAM & access control policies
   - Logging & monitoring setup

2. Map each finding to handbook sections:
   - Part I: Identity & Workstation (SSH, GPG, passwords, vault, firewall, EDR)
   - Part II: Supply Chain (packages, Docker, URLs, files)
   - Part III: DevSecOps (CI/CD, code, testing)
   - Part IV: Access & Infra (VPN, JIT, IAM, encryption)
   - Part V: Detect & Respond (logging, IR)

3. Organize findings with context and severity indicators

**Output:** Threat Landscape Report
- 20-50 findings (typical)
- Each finding: location, description, severity indicator
- Handbook section cross-references
- No scoring yet (that's Risk Assessor's job)

**Constraint:** Read-only. No decisions, no fixes.

---

### Stage 2: Risk Assessor (Agent 02)

**Role:** Risk scoring & prioritization

**Input:**
- Threat Landscape Report (from Agent 01)
- All 5 security skills
- Knowledge of OWASP Top 10, NIST CSF

**Process:**
1. Score each finding:
   ```
   Risk Score = Likelihood × Impact
   
   Likelihood (1-4):
     1 = Remote (requires multiple conditions)
     2 = Possible (requires some access/skill)
     3 = Probable (common attack vector)
     4 = Certain (actively exploited)
   
   Impact (1-4):
     1 = Low (minor data loss, < 1 hour downtime)
     2 = Medium (moderate data loss, 1-4 hours downtime)
     3 = High (significant data loss, 4-24 hours downtime)
     4 = Critical (complete breach, extended downtime, legal impact)
   
   Score = L × I (range 1-16)
     13-16 = CRITICAL
      9-12 = HIGH
      5-8  = MEDIUM
      1-4  = LOW
   ```

2. Map to standards:
   - OWASP Top 10 (A01 Broken Access Control, A02 Cryptographic Failures, etc.)
   - NIST CSF (Identify, Protect, Detect, Respond, Recover)
   - Handbook sections (Part I-V, Section 1-19)

3. Prioritize by score (highest first)

4. Add business impact statement (why this matters)

**Output:** Risk Register
- Every finding from Threat Scout scored
- Sorted by severity (Critical → High → Medium → Low)
- Business impact for each Critical/High
- Decision-ready (clear priority order)

**Constraint:** No fixing, just analysis.

---

### Stage 3: Hardening Architect (Agent 03)

**Role:** Remediation planning & design

**Input:**
- Threat Landscape Report (from Agent 01)
- Risk Register (from Agent 02)
- All 5 security skills

**Process:**
1. For each finding, design a concrete fix:
   - Exact file path and line numbers
   - Code examples or configuration patterns
   - Step-by-step implementation instructions
   - Tools & versions needed
   - Testing approach

2. **Critical:** Separate code fixes from infrastructure fixes
   - Code Hardener will only see code-layer fixes
   - Infra Hardener will only see infra-layer fixes
   - This prevents overlap and allows parallelization

3. Estimate effort for each fix

4. Define implementation order & dependencies
   - Some fixes depend on others
   - Some are independent (can parallelize)

5. Group by priority (Critical → Phase 1, High → Phase 2, etc.)

**Output:** Hardening Brief
- Every finding has a detailed fix design
- Code vs. Infra clearly separated
- Exact file paths, code examples, tool specifications
- Implementation plan with dependencies
- Effort estimates

**Constraint:** Design only, no implementation.

---

### Stage 4: Code Hardener (Agent 04)

**Role:** Application-layer security fixes

**Input:**
- Hardening Brief (from Agent 03)
- Only code-layer fixes (never infra fixes)

**Process:**
1. Extract all Code Layer fixes from the brief
2. For each fix:
   - Locate the vulnerable code
   - Apply the fix pattern from the brief
   - Add/update tests
   - Run: type checking, linting, tests
   - Commit with clear message
3. Ensure:
   - No secrets committed
   - Type checking passes (0 errors)
   - Linting passes (0 errors)
   - Test suite passes (all tests)
   - Dependency audit clean
   - No regressions

**What it fixes:**
- Input validation & output encoding
- SQL injection prevention (parameterized queries)
- XSS prevention
- Authentication/authorization logic
- Cryptographic function usage
- Error handling (no info leaks)
- Dependency vulnerabilities

**What it NEVER touches:**
- CI/CD YAML files
- Docker configurations
- IAM policies
- IaC (Terraform, CloudFormation)
- Network configurations
- Logging setup
- Infrastructure scripts

**Output:** Code Hardening Summary
- List of all commits made
- Files modified with change counts
- Test results (all passing)
- Type checking, linting, audit results
- No regressions detected

---

### Stage 5: Infra Hardener (Agent 05)

**Role:** Infrastructure-layer security fixes (parallel with Code Hardener)

**Input:**
- Hardening Brief (from Agent 03)
- Only infra-layer fixes (never code fixes)

**Process:**
1. Extract all Infra Layer fixes from the brief
2. For each fix:
   - Locate the configuration file
   - Apply the fix pattern from the brief
   - Validate with IaC scanning tools
   - Commit with clear message
3. Ensure:
   - IaC scanning passes (Checkov, tfsec)
   - Docker scanning passes (Trivy, Dockle)
   - IAM policies validated
   - No regressions (existing systems still work)

**What it fixes:**
- CI/CD pipeline hardening (OIDC, secret scoping, ephemeral runners)
- Docker security (non-root user, minimal images, scanning)
- Cloud IAM (least privilege, no wildcards, MFA)
- Network security (VPCs, security groups, firewalls)
- Encryption (at rest, in transit)
- Logging & monitoring setup (CloudTrail, SIEM)
- IaC security (Terraform, CloudFormation, Helm)
- Secrets management (Vault, Secrets Manager)

**What it NEVER touches:**
- Application code
- Business logic
- Application dependencies (npm, pip, etc.)

**Output:** Infra Hardening Summary
- List of all commits made
- Files modified with change counts
- IaC scanning results (Checkov, tfsec)
- Docker scanning results (Trivy, Dockle)
- IAM policy validation results
- No regressions detected

---

### Stage 6: Security Verifier (Agent 06)

**Role:** Automated tool verification

**Input:**
- Code Hardening Summary (from Agent 04)
- Infra Hardening Summary (from Agent 05)
- Risk Register (from Agent 02)

**Process:**
1. Run automated security tools:

   **Dependency Security:**
   - `npm audit --audit-level=high` (Node.js)
   - `pip audit` (Python)
   - `go mod tidy && go mod verify` (Go)

   **Code Security:**
   - SonarQube (SAST)
   - Bandit (Python SAST)
   - ESLint + security plugins (JavaScript)

   **Secrets:**
   - TruffleHog (git history scanning)
   - git-secrets (pre-commit hook)
   - GitGuardian (platform scanning)

   **Infrastructure:**
   - Checkov (IaC scanning)
   - tfsec (Terraform)
   - Trivy (container images)
   - Dockle (Dockerfile best practices)

   **Quality:**
   - Type checking (TypeScript, mypy, etc.)
   - Linting (ESLint, pylint, etc.)
   - Test suite (Jest, pytest, etc.)

2. For each Risk Register finding, verify a tool validates the fix:
   - SQL Injection → SonarQube hotspot (0 found)
   - Hardcoded Secret → TruffleHog (0 secrets in history)
   - S3 Public Access → Checkov CKV_AWS_224 (PASS)
   - etc.

3. Document tool versions and commands

4. If any tool fails, report which finding failed (builders loop back)

**Output:** Verification Report
- Tool results (all PASS or detailed failures)
- Cross-reference: finding → verification tool → result
- Residual risk assessment
- Ready for final validation or loop-back

**Constraint:** Run tools, don't fix. Report failures as loop-back instructions.

---

### Stage 7: Compliance Validator (Agent 07)

**Role:** Final quality gate & sign-off

**Input:**
- Threat Landscape Report (from Agent 01)
- Risk Register (from Agent 02)
- Code Hardening Summary (from Agent 04)
- Infra Hardening Summary (from Agent 05)
- Verification Report (from Agent 06)

**Process:**
1. Verify completeness:
   - Every CRITICAL finding has a fix ✓
   - Every HIGH finding has a fix ✓
   - Every MEDIUM finding is either fixed or deferred with plan ✓
   - No findings were missed ✓

2. Verify quality:
   - Code Hardener's fixes are appropriate ✓
   - Infra Hardener's fixes are appropriate ✓
   - Verification Report shows all PASS ✓
   - Handbook alignment strong ✓

3. Assess regressions:
   - All existing tests still pass ✓
   - Application still starts ✓
   - Health checks pass ✓
   - Performance unchanged ✓

4. Assess residual risk:
   - What risk remains after all fixes?
   - Are deferred items planned? ✓
   - Is residual risk acceptable? ✓

5. Produce final report:
   - Executive summary
   - Detailed fix inventory
   - Verification results
   - Handbook coverage
   - Sign-off recommendation

**Output:** Final Security Report
- Comprehensive audit document
- Sign-off recommendation (APPROVED / REQUIRES REWORK)
- Residual risk clearly documented
- Next steps (deployment, Phase 2 plan, etc.)
- Ready for stakeholder review

---

## Data Flow

```
Threat Landscape Report
    ↓ (consumed by)
Risk Register
    ↓ (consumed by)
Hardening Brief
    ↓ (consumed by) → Code Hardening Summary
    ↓ (consumed by) → Infra Hardening Summary
                          ↓
                    Verification Report
                          ↓
                    Final Security Report
```

Each downstream document includes references to upstream documents for traceability.

---

## Checkpoint Pattern

Three human decision points ensure you stay in control:

### CHECKPOINT 1: Approve Risk Register
**Who reviews:** You (the user)
**What you see:** Risk Register with 20-50 findings, scored by severity
**Your decision:**
- Fix all Critical/High findings? ✓
- Defer Medium/Low to later phases? ✓
- Adjust scope? ✓
**Next:** Hardening Architect designs remediation

### CHECKPOINT 2: Approve Hardening Brief
**Who reviews:** You (the user)
**What you see:** Detailed remediation plan for each finding
**Your decision:**
- Proceed with Phase 1 fixes? ✓
- Adjust implementation order? ✓
- Defer some fixes? ✓
**Next:** Code & Infra Hardeners implement in parallel

### CHECKPOINT 3: Approve Final Report
**Who reviews:** You (the user) + stakeholders
**What you see:** Final Security Report with all fixes verified
**Your decision:**
- Deploy to production? ✓
- Document as internal audit? ✓
- Request rework of specific items? ✓
**Next:** Deployment, Phase 2 planning, or rework

---

## Parallel Work Strategy

Code Hardener and Infra Hardener work **in parallel** because their concerns are isolated:

```
Hardening Brief
    ↓
    ├──────────────────────────────────────┐
    │                                       │
Code Hardener                        Infra Hardener
├─ Input validation                  ├─ CI/CD hardening
├─ SQL injection fixes               ├─ Docker security
├─ XSS prevention                    ├─ IAM policies
├─ Auth logic                        ├─ Network security
├─ Dependency updates                ├─ Encryption setup
│                                    ├─ Logging & monitoring
│                                    │
│ (code files only)                  │ (infra files only)
│                                    │
└──────────────────────────────────────┘
                ↓
        (when both done)
                ↓
        Security Verifier
        (verify all fixes)
```

This reduces total audit time significantly.

---

## Loop-Back Mechanism

If Security Verifier finds failures:

```
Security Verifier reports: ❌ FAIL
    ↓
Identify which agent's work failed:
    ├─ Code Hardener issue? (e.g., SQL injection still detected)
    │   └→ Loop back to Code Hardener to re-check & fix
    └─ Infra Hardener issue? (e.g., S3 bucket still public)
        └→ Loop back to Infra Hardener to re-check & fix
    ↓
Builders fix the issue
    ↓
Re-run Security Verifier
    ↓
If all PASS → proceed to Compliance Validator
If FAIL again → loop back again
```

This ensures **all fixes are actually verified** before sign-off.

---

## Handbook Foundation

The pipeline is grounded in the **developer-security-handbook**, which provides:

- **Threat models** for each section (Part I-V)
- **Best practices** with concrete examples
- **Tool recommendations** (Wazuh, Vault, Terraform, etc.)
- **Real-world incident** context (SolarWinds, Tesla, Docker Hub, etc.)

Each agent loads the relevant handbook sections before working.

---

## Error Handling

### What if Threat Scout finds nothing?
- Return empty Threat Landscape Report
- Risk Assessor marks "No findings" and recommends post-audit documentation
- Pipeline completes with "No changes needed" conclusion

### What if Risk Assessor has a scoring disagreement?
- Threat Scout's assessment is read-only (Assessor scores based on it)
- You can dispute at CHECKPOINT 1 and ask Assessor to re-score
- Reassessment resets the Risk Register

### What if Code Hardener can't implement a fix?
- Document the blocker in Code Hardening Summary
- Flag for Compliance Validator
- Mark fix as "deferred" in Final Report

### What if Security Verifier shows failures?
- Loop back to responsible builder (Code or Infra Hardener)
- Builder re-checks the fix
- Re-run Verifier
- Repeat until all PASS

### What if Compliance Validator finds regressions?
- Builders investigate (test suite broken?)
- Fix the regression
- Re-run Security Verifier
- Return to Compliance Validator

---

## Extensibility

### Adding Project-Specific Rules

Edit the skill files to add company-specific security requirements:

```bash
~/.claude/skills/security/devsecops-shift-left.md
# Add section: "MyCompany-Specific Rules"
# Example: "All Node.js services must use helmet.js for HTTP headers"
```

Agents will read these custom rules and apply them in assessments & recommendations.

### Custom Tool Integration

Edit agent instructions to add custom scanning tools:

```bash
~/.claude/agents/sec-06-security-verifier.md
# Add section: "Custom Tools"
# Example: "Run custom YAML validator for our internal standards"
```

### Handbook Customization

You can fork/modify the handbook to match your security posture:
```bash
cp ~/.claude/skills/security/devsecops-shift-left.md \
   ~/.claude/skills/security/mycompany-devsecops.md

# Edit to add company-specific requirements
nano ~/.claude/skills/security/mycompany-devsecops.md
```

---

## Performance & Scaling

### Time Estimates

| Component | Time | Parallelizable |
|-----------|------|---|
| Threat Scout | 30-60 min | No (sequential recon) |
| Risk Assessor | 15-30 min | No (depends on Threat Scout) |
| Hardening Architect | 30-60 min | No (depends on Risk Assessor) |
| Code Hardener | 2-4 hours | Yes (parallel with Infra) |
| Infra Hardener | 2-4 hours | Yes (parallel with Code) |
| Security Verifier | 30-60 min | No (runs after builders) |
| Compliance Validator | 30-60 min | No (runs after Verifier) |

**Total per full audit:** 2-4 days (with parallel work saving ~50%)

### Scaling to Multiple Projects

Run audits in sequence:
```bash
# Project 1: Week 1
Threat Scout + Risk Assessor + Hardening Architect (in series)
Code & Infra Hardeners (in parallel)
Security Verifier + Compliance Validator

# Project 2: Week 2
(same process)
```

Or run Threat Scout on multiple projects sequentially, then batch the Risk Assessor work.

---

## Summary

The architecture achieves:

✅ **Separation of concerns** — Each agent has one responsibility
✅ **Parallel work** — Code & Infra Hardeners work simultaneously
✅ **Traceability** — Every finding → fix → verification → sign-off
✅ **Quality gates** — 3 checkpoints + automated verification
✅ **Handbook alignment** — Grounded in developer-security-handbook
✅ **Extensibility** — Add custom rules, tools, handbook sections
✅ **Scalability** — Works on codebases of any size
