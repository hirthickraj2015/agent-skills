# Pre-Push Checklist and PR Templates

## 1. Pre-Commit and Pre-Push Audit Commands

Run before every OSS commit and push:

```bash
# 1. Verify repo-local personal Git identity (NEVER corporate email)
git config --local user.name
git config --local user.email
# Expected:
# Hirthick Raj
# 95635270+hirthickraj2015@users.noreply.github.com

# 2. Check diff hygiene and untracked files
git status --short
git diff --check

# 3. After committing (add `-s` if repo uses DCO):
git log -1 --format=fuller
# Verify:
# - Author & Committer email == 95635270+hirthickraj2015@users.noreply.github.com
# - Signed-off-by present (when DCO is required)
# - ZERO Co-Authored-By trailers or AI watermarks

# 4. Windows push with isolated personal credentials (do not touch global corporate auth):
git -c credential.useHttpPath=true push -u origin <branch>
```

---

## 2. Issue Claim Comment Template

Keep it concise, concrete, and non-spammy:

```text
Hi! I traced this to `<module/function>` where `<1-sentence root cause>`. I am working on a focused fix with unit regression tests and will open a PR shortly.
```

---

## 3. Clean Fallback PR Description Template
*(Use only if the target repo does not provide `.github/PULL_REQUEST_TEMPLATE*`. Remember: plain prose, Oxford commas, zero emojis, zero em-dashes, zero arrows, zero AI attribution.)*

```markdown
## Summary

<2-3 plain sentences explaining the bug or gap, root cause, and behavior change.>

Fixes #<issue_number>

## Changes

- `<file_path_1>`: <what changed and why>
- `<file_path_2>`: <unit tests covering happy path, error cases, and backward compatibility>

## Verification

- `<exact lint / typecheck command>` (passed)
- `<exact targeted pytest / test command>` (`<exact pass/skip count>`)
```

---

## 4. Polite Maintainer Review Bump
*(Wait 4-5 business days after CI is 100% green before posting once.)*

```text
Hi maintainers, all required CI checks and automated reviews are green on this PR. Ready for a review whenever someone has a moment. Thank you!
```

---

## 5. Post-Merge CV Bullet and 30-Second Interview Pitch Template

### Format
- **CV Bullet (2 lines max):**
  `**<owner>/<repo>** (PR #<id>): <verb> <technical component> to <concrete failure eliminated>, while preserving <compatibility/invariant>; added regression tests across <scenarios>.`
- **30-Second Interview Pitch:**
  1. **Bug:** What broke in production and why users hit it.
  2. **Fix:** The minimal, clean architectural change and complexity/safety guard.
  3. **Engineering Care:** Backward compatibility, safe logging, and regression tests verified in CI.

### Example 1 (Completed): `BerriAI/litellm` PR `#58123`
- **CV Bullet:**
  `**BerriAI/litellm** ([PR #58123](https://github.com/BerriAI/litellm/pull/58123)): Fixed MCP OAuth /callback state-handle validation to reject 43-character random handles early (HTTP 400) when session cookies or Redis state entries are missing or unreadable, eliminating misleading decryption errors while preserving legacy encrypted state flows; added unit regression tests across cookie, Redis, and IdP-error paths.`
- **30-Second Pitch:**
  1. **Bug:** When an MCP OAuth `/callback` arrived without a matching session cookie (dropped, expired, or cross-site), LiteLLM fell back to treating the 43-char random handle as a legacy encrypted state blob, failing base64 decryption with misleading salt-key warnings and returning a generic `200` page.
  2. **Fix:** Detected 43-char random handles early and treated missing cookies or missing/unreadable Redis state entries as terminal failures, returning HTTP `400 invalid_state` with a safe `state[:8]` diagnostic log.
  3. **Engineering Care:** Kept legacy encrypted state flows intact for backward compatibility, ensured zero token/state secret leakage in logs, satisfied strict `Final`/typing/security lint gates, and added parametrized tests for cookie, IdP-error, Redis, and legacy cases.
