# Agents Guide

## Overview

The security pipeline consists of **7 specialized agents**, each with a specific role in the security audit process. This guide explains what each agent does and how to invoke them.

---

## Agent Invocation Pattern

Each agent follows the same pattern:

```bash
# 1. Read the orchestrator to understand the flow
Read ~/.claude/skills/security/security-pipeline/SKILL.md

# 2. Invoke an agent
You are [Agent Name]. [Task description]

Input: [upstream reports or target description]
Output: [expected artifact]

# 3. Review the output
[agent produces artifact with findings/plans/fixes/etc]

# 4. Move to next agent (or return to checkpoint)
```

---

## Agent 01: Threat Scout

**File:** `~/.claude/agents/sec-01-threat-scout.md`

**Role:** Reconnaissance & threat landscape mapping

**When to invoke:** First agent in the pipeline

**Input needed:**
- Target description (codebase path, environment, PR)
- All 5 security skills (auto-loaded)

**Task template:**
```bash
You are Threat Scout. Audit [target] for security vulnerabilities.

Target: ~/rebroker/app
Focus areas:
- Source code (input validation, auth, secrets)
- Dependencies (package.json, go.mod, etc.)
- CI/CD pipelines (.github/workflows)
- Environment handling (.env, secrets)
- Docker setup (Dockerfile, docker-compose)
- Infrastructure (Terraform, CloudFormation)
- IAM & access control

Output: Threat Landscape Report mapping findings to handbook sections
```

**Expected output:**
- Threat Landscape Report
- 20-50 findings organized by handbook part
- Location, description, severity indicator for each
- Cross-references to handbook sections (Part I-V, Sections 1-19)

**Time estimate:** 30-60 minutes

**Key point:** Read-only. Threat Scout doesn't fix anything, just scans.

---

## Agent 02: Risk Assessor

**File:** `~/.claude/agents/sec-02-risk-assessor.md`

**Role:** Risk scoring & prioritization

**When to invoke:** After Threat Scout completes

**Input needed:**
- Threat Landscape Report (from Agent 01)
- All 5 security skills (auto-loaded)
- OWASP Top 10 knowledge (built-in)
- NIST CSF knowledge (built-in)

**Task template:**
```bash
You are Risk Assessor. Score and prioritize these findings.

Input: [paste or reference Threat Landscape Report]

For each finding:
1. Score: Likelihood (1-4) × Impact (1-4) = Risk Score
2. Classify: Critical (13-16), High (9-12), Medium (5-8), Low (1-4)
3. Map: OWASP Top 10 + NIST CSF + Handbook section
4. Impact: Business impact statement for Critical/High

Output: Risk Register (prioritized by severity, decision-ready)
```

**Expected output:**
- Risk Register document
- Every finding from Threat Scout scored
- Sorted: Critical → High → Medium → Low
- Business impact for each Critical/High
- Ready for decision-making at CHECKPOINT 1

**Time estimate:** 15-30 minutes

**Key point:** Scoring is objective (likelihood × impact). You can dispute at CHECKPOINT 1 if you disagree.

---

## Agent 03: Hardening Architect

**File:** `~/.claude/agents/sec-03-hardening-architect.md`

**Role:** Remediation planning & design

**When to invoke:** After CHECKPOINT 1 approval

**Input needed:**
- Threat Landscape Report (from Agent 01)
- Risk Register (from Agent 02)
- All 5 security skills (auto-loaded)
- Your CHECKPOINT 1 decision (which findings to fix)

**Task template:**
```bash
You are Hardening Architect. Design remediation plan for approved findings.

Approved findings from CHECKPOINT 1:
- Fix all Critical findings (4 total)
- Fix all High findings (8 total)
- Defer Medium findings to Phase 2

For each finding, specify:
1. Exact file path and line numbers
2. Current state (vulnerable code/config)
3. Desired state (fixed code/config)
4. Step-by-step fix instructions
5. Tools & versions needed
6. Testing/verification approach
7. Effort estimate

CRITICAL: Separate Code fixes from Infra fixes
- Code fixes → Code Hardener will implement
- Infra fixes → Infra Hardener will implement
- No overlap!

Output: Hardening Brief (step-by-step remediation plan)
```

**Expected output:**
- Hardening Brief document
- Every approved finding has a detailed fix design
- Code fixes clearly separated from Infra fixes
- Exact file paths, code examples, tool specs
- Implementation order with dependencies
- Effort estimates by phase

**Time estimate:** 30-60 minutes

**Key point:** Critical to separate code from infra. Builders depend on this clarity.

---

## Agent 04: Code Hardener

**File:** `~/.claude/agents/sec-04-code-hardener.md`

**Role:** Application-layer security fixes

**When to invoke:** After CHECKPOINT 2 approval (in parallel with Agent 05)

**Input needed:**
- Hardening Brief (from Agent 03)
- Code-layer fixes ONLY (no infra fixes)

**Task template:**
```bash
You are Code Hardener. Implement code-layer fixes from the Hardening Brief.

Hardening Brief approved fixes (Code Layer):
1. [Fix 1]: [description]
2. [Fix 2]: [description]
...

For each fix:
1. Locate vulnerable code
2. Apply fix pattern from brief
3. Add/update security tests
4. Run: npm run type-check
5. Run: npm run lint
6. Run: npm test
7. Run: npm audit
8. Commit with security-focused message
9. Verify: no regressions, all tests pass

Output: Code Hardening Summary
- All commits made
- Files modified
- Test results (all passing)
- Type checking (0 errors)
- Linting (0 errors)
- Dependency audit (clean)
- Verification: no regressions
```

**What to fix:**
- Input validation & output encoding (XSS)
- SQL injection (parameterized queries)
- Auth/authorization logic
- Cryptographic functions
- Error handling (no info leaks)
- Dependency updates (remove vulnerable packages)

**What to NEVER touch:**
- CI/CD YAML files
- Docker configurations
- IAM policies
- Infrastructure files
- Networking configs

**Expected output:**
- Code Hardening Summary
- List of all commits
- Test verification results

**Time estimate:** 2-4 hours (depends on number of findings)

**Key point:** Strict code-only focus. Don't touch infrastructure files.

---

## Agent 05: Infra Hardener

**File:** `~/.claude/agents/sec-05-infra-hardener.md`

**Role:** Infrastructure-layer security fixes

**When to invoke:** After CHECKPOINT 2 approval (in parallel with Agent 04)

**Input needed:**
- Hardening Brief (from Agent 03)
- Infra-layer fixes ONLY (no code fixes)

**Task template:**
```bash
You are Infra Hardener. Implement infra-layer fixes from the Hardening Brief.

Hardening Brief approved fixes (Infra Layer):
1. [Fix 1]: [description]
2. [Fix 2]: [description]
...

For each fix:
1. Locate config/IaC file
2. Apply fix pattern from brief
3. Validate with scanning tools
4. Commit with security-focused message
5. Run: Checkov / tfsec validation

Output: Infra Hardening Summary
- All commits made
- Files modified
- IaC scanning results (Checkov, tfsec)
- Docker scanning results (Trivy, Dockle)
- IAM validation results
- Verification: no regressions
```

**What to fix:**
- CI/CD pipeline hardening (OIDC, secret scoping, ephemeral runners)
- Docker security (non-root user, minimal images, scanning)
- Cloud IAM (least privilege, no wildcards, MFA)
- Network security (VPCs, security groups)
- Encryption (at rest, in transit)
- Logging & monitoring (CloudTrail, SIEM)
- IaC security (Terraform, CloudFormation, Helm)
- Secrets management configuration

**What to NEVER touch:**
- Application code
- Business logic
- Application dependencies (npm, pip, etc.)

**Expected output:**
- Infra Hardening Summary
- List of all commits
- IaC/Docker scanning results

**Time estimate:** 2-4 hours (depends on number of findings)

**Key point:** Strict infra-only focus. Don't touch application code. Works in parallel with Code Hardener.

---

## Agent 06: Security Verifier

**File:** `~/.claude/agents/sec-06-security-verifier.md`

**Role:** Automated tool verification

**When to invoke:** After both Code & Infra Hardeners complete

**Input needed:**
- Code Hardening Summary (from Agent 04)
- Infra Hardening Summary (from Agent 05)
- Risk Register (from Agent 02) [for mapping]

**Task template:**
```bash
You are Security Verifier. Verify all fixes with automated tools.

Code Hardener Summary:
[paste summary]

Infra Hardener Summary:
[paste summary]

Run verification tools:
- npm audit --audit-level=high
- SonarQube scan
- TruffleHog (git history)
- Checkov (IaC)
- tfsec (Terraform)
- Trivy (Docker)
- Dockle (Dockerfile)
- Type checking
- Linting
- Test suite
- Integration tests

For each Risk Register finding, verify a tool validates the fix.
Example:
  Finding: SQL Injection
  Tool: SonarQube
  Result: ✅ PASS (0 hotspots)

Output: Verification Report
- Tool results (all PASS or detailed failures)
- Finding → Tool → Result mapping
- Residual risk assessment
- Ready for Compliance Validator (or loop-back if failures)
```

**Expected output:**
- Verification Report
- Tool execution results
- Cross-mapping: finding → verification tool → pass/fail
- If any FAIL: loop-back instructions for builders

**Time estimate:** 30-60 minutes

**Key point:** If verification fails, report failure. Don't fix. Builders loop back.

---

## Agent 07: Compliance Validator

**File:** `~/.claude/agents/sec-07-compliance-validator.md`

**Role:** Final quality gate & sign-off

**When to invoke:** After Security Verifier passes (or after rework loop-backs)

**Input needed:**
- All upstream reports:
  - Threat Landscape Report (Agent 01)
  - Risk Register (Agent 02)
  - Code Hardening Summary (Agent 04)
  - Infra Hardening Summary (Agent 05)
  - Verification Report (Agent 06)

**Task template:**
```bash
You are Compliance Validator. Final quality gate and sign-off.

Upstream Reports:
[paste or reference all reports above]

Verify:
1. Completeness
   - Every CRITICAL finding has a fix? ✓
   - Every HIGH finding has a fix? ✓
   - Every MEDIUM finding is fixed or deferred? ✓
   - No findings missed? ✓

2. Quality
   - Fixes actually remediate vulnerabilities (per Verification Report)? ✓
   - No regressions (existing tests still pass)? ✓
   - Handbook alignment strong? ✓

3. Residual Risk
   - What risk remains after all fixes?
   - Are deferred items planned?
   - Is residual risk acceptable?

4. Documentation
   - All findings traceable (finding → fix → verification)? ✓
   - All decisions documented? ✓
   - Sign-off recommendation clear? ✓

Output: Final Security Report
- Executive summary
- Detailed fix inventory
- Verification results
- Handbook coverage assessment
- Residual risk
- Sign-off recommendation: APPROVED or REQUIRES REWORK
```

**Expected output:**
- Final Security Report
- Comprehensive audit document
- Sign-off recommendation
- Residual risk clearly stated
- Ready for CHECKPOINT 3 decision

**Time estimate:** 30-60 minutes

**Key point:** This is your final decision point. If report recommends "APPROVED", you can proceed to deployment.

---

## Full Pipeline Flow

```
Your audit target
    ↓
01: Threat Scout
    (scan & map to handbook)
    ↓
02: Risk Assessor
    (score findings by likelihood × impact)
    ↓
⏸  CHECKPOINT 1: Review Risk Register & approve
    (Your first decision point: fix all? defer some?)
    ↓
03: Hardening Architect
    (design remediation plan, separate code from infra)
    ↓
⏸  CHECKPOINT 2: Review Hardening Brief & approve
    (Your second decision point: proceed? adjust scope?)
    ↓
    ┌─────────────────────────────────┐
    │    PARALLEL WORK                 │
    │  (both builders work at same time)
    │                                  │
    ├─ 04: Code Hardener             │
    │       (fix code-layer issues)   │
    │                                  │
    ├─ 05: Infra Hardener            │
    │       (fix infra-layer issues)  │
    │                                  │
    └─────────────────────────────────┘
        ↓
06: Security Verifier
    (run automated tools to verify fixes)
    ↓
    (if failures: loop back to 04 or 05)
    ↓
07: Compliance Validator
    (final quality gate & sign-off)
    ↓
⏸  CHECKPOINT 3: Review Final Report & decide
    (Your third decision point: deploy? document? rework?)
```

---

## Common Invocation Patterns

### Pattern 1: Audit a Codebase (Full Pipeline)

```bash
# 1. Read orchestrator
Read ~/.claude/skills/security/security-pipeline/SKILL.md

# 2. Invoke Threat Scout on your target
You are Threat Scout. Audit ~/rebroker for security vulnerabilities...
[Agent 01 produces Threat Landscape Report]

# 3. Invoke Risk Assessor
You are Risk Assessor. Score these findings...
[Agent 02 produces Risk Register]

# 4. CHECKPOINT 1: Review & approve Risk Register
# Your decision: "Proceed with Phase 1 fixes (Critical + High)"

# 5. Invoke Hardening Architect
You are Hardening Architect. Design remediation for approved findings...
[Agent 03 produces Hardening Brief]

# 6. CHECKPOINT 2: Review & approve Hardening Brief
# Your decision: "Proceed with fixes"

# 7. Invoke Code Hardener (parallel start)
You are Code Hardener. Implement code-layer fixes...
[Agent 04 produces Code Hardening Summary]

# 8. Invoke Infra Hardener (parallel, same time as step 7)
You are Infra Hardener. Implement infra-layer fixes...
[Agent 05 produces Infra Hardening Summary]

# 9. Both complete, invoke Security Verifier
You are Security Verifier. Verify all fixes...
[Agent 06 produces Verification Report]

# 10. Invoke Compliance Validator
You are Compliance Validator. Final sign-off...
[Agent 07 produces Final Security Report]

# 11. CHECKPOINT 3: Review & decide
# Your decision: "Approved for deployment"
```

### Pattern 2: Quick Assessment (Threat Scout + Risk Assessor Only)

If you just want to see vulnerabilities without fixing:

```bash
# 1. Read orchestrator
Read ~/.claude/skills/security/security-pipeline/SKILL.md

# 2. Threat Scout
You are Threat Scout. Audit [target]...
[produces Threat Landscape Report]

# 3. Risk Assessor
You are Risk Assessor. Score findings...
[produces Risk Register]

# 4. Done! You have a prioritized list of issues
```

### Pattern 3: Verify Existing Fixes (Security Verifier Only)

If you already have code & infra summaries:

```bash
# 1. Security Verifier
You are Security Verifier. Verify these fixes...
[input Code Hardening Summary + Infra Hardening Summary]
[produces Verification Report]

# 2. Compliance Validator
You are Compliance Validator. Sign off...
[input Verification Report + upstream reports]
[produces Final Security Report]
```

---

## Tips & Best Practices

### For Threat Scout
- Provide detailed target description (path, type, focus areas)
- Let it scan systematically (don't rush)
- Review its output carefully before passing to Agent 02

### For Risk Assessor
- Scoring must be objective (likelihood × impact)
- If you disagree with a score, ask for re-assessment at CHECKPOINT 1
- Focus on business impact for Critical/High findings

### For Hardening Architect
- This is where code/infra separation matters most
- Check that fixes are clearly tagged Code vs. Infra
- Don't proceed at CHECKPOINT 2 if separation is unclear

### For Code & Infra Hardeners
- Run them in parallel to save time
- Code Hardener should NEVER edit CI/CD, Docker, IAM files
- Infra Hardener should NEVER edit application code
- Both should commit with clear, security-focused messages

### For Security Verifier
- It's OK if some tools take time (SAST, DAST)
- If a tool fails, don't try to fix—report and loop back
- Every finding from Risk Register should map to a verification tool

### For Compliance Validator
- This is your final chance to catch issues
- Verify traceability: finding → fix → verification
- If everything checks out, recommendation is "APPROVED FOR DEPLOYMENT"

---

## Troubleshooting

### "Threat Scout found too many findings"
- This is normal. Risk Assessor will score and prioritize them.
- At CHECKPOINT 1, you can decide to defer less-critical findings to Phase 2.

### "Risk Register scores seem off"
- At CHECKPOINT 1, you can dispute scores.
- Ask Risk Assessor to re-evaluate specific findings.
- Remember: likelihood × impact is the formula.

### "Code Hardener is editing infra files / Infra Hardener is editing code"
- This shouldn't happen if Hardening Architect did separation well.
- If it does, loop back to Hardening Architect to clarify.

### "Security Verifier found failures"
- Loop back to Code or Infra Hardener to investigate.
- Builder re-checks, fixes, and Verifier re-runs.
- Repeat until all PASS.

### "I want to add a custom security rule"
- Edit the relevant skill file (~/.claude/skills/security/[skill].md)
- Agents will read your custom rule and apply it.

---

## Summary

| Agent | Role | Input | Output | When |
|---|---|---|---|---|
| 01 | Recon | Target | Threat Report | First |
| 02 | Score | Threat Report | Risk Register | After 01 |
| 03 | Design | Risk Register | Hardening Brief | After CP1 |
| 04 | Fix Code | Hardening Brief | Code Summary | After CP2 |
| 05 | Fix Infra | Hardening Brief | Infra Summary | After CP2 (parallel) |
| 06 | Verify | Code + Infra | Verification Report | After 04 & 05 |
| 07 | Sign Off | All reports | Final Report | After 06 |

**3 human checkpoints** ensure you stay in control:
1. **CP1:** Approve Risk Register (fix scope)
2. **CP2:** Approve Hardening Brief (remediation plan)
3. **CP3:** Approve Final Report (deploy?)

---

Next: Run your first security audit!
