# 🤖 Claude Code — Project Template (Generic)
> Cấu trúc thư mục chuẩn hóa cho dự án trên Claude Code (2026)  
> Dựa trên tài liệu chính thức `code.claude.com/docs/en/claude-directory`

---

## 📁 Cấu trúc tổng quan

```
your-project/
├── CLAUDE.md                        ← Bộ nhớ dự án, load mọi session (< 500 tokens)
├── CLAUDE.local.md                  ← Ghi đè cá nhân, BỊ gitignore
├── .claudeignore                    ← File/folder loại khỏi context
├── .mcp.json                        ← Máy chủ MCP, BẮT BUỘC ở thư mục gốc
├── .worktreeinclude                 ← Chỉ định file đưa vào git worktree context
│
└── .claude/                         ← Nơi Claude Code đọc đầu tiên
    ├── settings.json                ← Permissions, hooks, model — commit vào git
    ├── settings.local.json          ← Override cá nhân — BỊ gitignore
    ├── .gitignore                   ← Bỏ qua *.local và cache
    │
    ├── rules/                       ← Quy tắc theo phạm vi, luôn active (passive)
    │   ├── code-style.md            ← Coding convention, naming, format
    │   ├── git-convention.md        ← Commit format, branch naming, PR rules
    │   ├── security-policy.md       ← Cấm hardcode credential, input validation
    │   └── testing-standards.md    ← Coverage yêu cầu, test structure
    │
    ├── docs/                        ← Nguồn sự thật chung — skills/agents tham chiếu
    │   ├── architecture.md          ← Tổng quan kiến trúc, module map
    │   ├── coding-standards.md      ← Chuẩn code chi tiết (skills import @path này)
    │   └── api-contracts.md         ← Interface, schema, API spec nội bộ
    │
    ├── skills/                      ← Reusable workflows, agent tự kích hoạt (lazy-load)
    │   ├── code-review/
    │   │   └── SKILL.md             ← Review diff, structured feedback + risk score
    │   ├── generate-tests/
    │   │   └── SKILL.md             ← Sinh unit/integration test tự động
    │   ├── write-docs/
    │   │   └── SKILL.md             ← Tạo README, API doc, inline comment
    │   ├── refactor/
    │   │   └── SKILL.md             ← Tái cấu trúc theo pattern định sẵn
    │   └── release-notes/
    │       └── SKILL.md             ← Tổng hợp changelog từ commit history
    │
    ├── agents/                      ← Subagents chuyên biệt, context window riêng
    │   ├── code-reviewer.md         ← Đánh giá PR, trả về structured feedback
    │   ├── researcher.md            ← Thu thập & tổng hợp thông tin web/docs
    │   ├── test-runner.md           ← Chạy test suite, phân tích failure
    │   └── log-analyzer.md          ← Phân tích log lỗi và crash report
    │
    ├── commands/                    ← Slash commands (/tên-file), user-triggered
    │   ├── ship.md                  ← /ship → Build, lint, test, deploy một bước
    │   ├── pr-review.md             ← /pr-review → Review PR theo checklist
    │   ├── debug.md                 ← /debug → Reproduce → isolate → fix → verify
    │   └── onboard.md               ← /onboard → Tóm tắt architecture cho thành viên mới
    │
    ├── hooks/                       ← Scripts kích hoạt theo sự kiện (deterministic)
    │   ├── PreToolUse.sh            ← Validate, block nguy hiểm trước khi tool chạy
    │   ├── PostToolUse.sh           ← Auto-format, auto-commit sau khi chỉnh sửa
    │   └── Stop.sh                  ← Cleanup, notify khi session kết thúc
    │
    └── plugins/                     ← Plugin manifests (không tự sửa tay)
        └── [auto-generated]
```

> **Scope:** File trong `.claude/` → project scope (commit vào git, chia sẻ team).  
> File trong `~/.claude/` → global scope (áp dụng mọi project, chỉ của bạn).

---

## 📄 Nội dung file cốt lõi

### `CLAUDE.md` — Bộ nhớ dự án
> File quan trọng nhất. Load tự động mọi session. Giữ dưới 500 tokens.  
> **Nguyên tắc Compound Engineering:** Mỗi lần Claude mắc lỗi → thêm một rule mới vào đây.

```markdown
# [Tên dự án]
[Mô tả ngắn 1-2 dòng về mục tiêu dự án]

## Stack & Architecture
- Language: [Kotlin / Java / Python / TypeScript / ...]
- Framework: [Android / Spring Boot / FastAPI / Next.js / ...]
- Build: [Gradle / Maven / npm / ...]
- Test: [JUnit / pytest / Jest / ...]
- Architecture pattern: [MVVM / Clean Architecture / MVC / ...]

## Key Commands
```bash
# Build
[build command]

# Test
[test command]

# Lint
[lint command]

# Deploy
[deploy command]
```

## Conventions
- Commit: `[type]: [mô tả]` (feat/fix/refactor/docs/test/chore)
- Branch: `feature/[ticket-id]-[mô tả]`
- Tên hàm: tiếng Anh, camelCase; comment: tiếng Việt hoặc Anh tùy context
- Không commit trực tiếp vào `main`/`master`

## Critical Rules
- KHÔNG hardcode API key, credential, secret — dùng env var
- Validate MỌI input từ người dùng
- Business logic KHÔNG nằm trong UI/View layer
- Mọi feature mới phải có unit test (coverage ≥ 80%)

## Architecture Notes
- [Ghi chú kiến trúc quan trọng mà Claude không thể suy ra từ code]
- [Các gotcha, exception, edge case đặc thù của dự án]

## References
@.claude/docs/architecture.md
@.claude/docs/coding-standards.md
```

---

### `.claude/rules/` — Quy tắc theo phạm vi
> Rules khác CLAUDE.md ở chỗ: có thể scope theo path (chỉ áp dụng cho thư mục cụ thể).  
> Rules luôn active (passive guardrails), không cần gọi thủ công.

**`rules/security-policy.md`:**
```markdown
---
globs: ["src/**", "api/**"]
---

# Security Policy

- Tuyệt đối không hardcode password, token, API key — dùng environment variable
- Validate và sanitize mọi input trước khi xử lý
- Log phải được sanitize — không log PII, credential, sensitive data
- Dùng parameterized query — không string concat SQL
- Review dependency mới qua `audit` trước khi thêm vào project
```

**`rules/testing-standards.md`:**
```markdown
---
globs: ["**/*Test*", "**/*Spec*", "tests/**"]
---

# Testing Standards

- Cấu trúc: Arrange → Act → Assert (AAA pattern)
- Dùng factory function cho mock: `getMockUser(overrides)`
- Mock external dependency, không mock internal module
- Unit test coverage ≥ 80% cho mọi feature mới
- Integration test bắt buộc với mọi API endpoint
```

---

### `.claude/skills/code-review/SKILL.md` — Ví dụ Skill
> Skills khác Commands ở chỗ: **agent tự kích hoạt** khi intent khớp description.  
> Description phải chứa keyword người dùng hay dùng tự nhiên.

```markdown
---
name: code-review
description: >
  Review code diff, file, hoặc PR được chỉ định. Trả về structured feedback gồm:
  điểm rủi ro bảo mật, vi phạm convention, bug tiềm ẩn, và gợi ý cải thiện.
  Kích hoạt khi user nói: "review code", "check PR", "nhận xét code",
  "xem code này có ổn không", "audit", "code có vấn đề gì không".
---

# Code Review Skill

## Checklist

### 1. Correctness
- Logic có đúng với spec không?
- Edge case đã xử lý chưa? (null, empty, overflow)
- Có race condition, deadlock tiềm ẩn không?

### 2. Security
@.claude/docs/coding-standards.md#security

- Có hardcode credential không?
- Input có được validate không?
- SQL injection / XSS / path traversal?

### 3. Architecture
- Có vi phạm layer dependency không?
- Single Responsibility Principle?
- Dùng đúng pattern của dự án không?

### 4. Testing
- Có test mới cho code mới không?
- Test có cover các edge case quan trọng không?

## Output Format
```
## Code Review Summary

**Risk Level:** 🔴 High / 🟡 Medium / 🟢 Low

### Issues Found
| # | Severity | File | Line | Issue | Suggestion |
|---|----------|------|------|-------|------------|
| 1 | High | ... | ... | ... | ... |

### Positive Notes
[Những điểm tốt cần giữ lại]

### Overall Recommendation
[APPROVE / REQUEST_CHANGES / NEEDS_DISCUSSION]
```
```

---

### `.claude/agents/code-reviewer.md` — Ví dụ Subagent
> Subagents có **context window riêng**, tránh context pollution giữa các task.  
> Phù hợp cho task phức tạp cần focus cao: security audit, performance analysis.

```markdown
---
name: code-reviewer
description: >
  Subagent chuyên review code với góc nhìn security và architecture.
  Delegate sang agent này khi cần review chuyên sâu, không phải quick check.
tools: [read_file, list_files, search_files]
model: claude-opus-4-6
---

# Code Reviewer Agent

Bạn là một senior engineer với 10 năm kinh nghiệm, chuyên về security và
clean architecture. Nhiệm vụ của bạn là review code một cách kỹ lưỡng,
không bỏ qua detail quan trọng.

## Approach
1. Đọc toàn bộ file/diff được cung cấp
2. Kiểm tra theo checklist trong @.claude/skills/code-review/SKILL.md
3. Trả về báo cáo theo format chuẩn — không bỏ qua issue dù nhỏ
4. Ưu tiên security issue trước, sau đó architecture, cuối cùng style

## Constraints
- Không tự sửa code — chỉ review và báo cáo
- Không assume context ngoài file được cung cấp
- Phân biệt rõ: MUST FIX vs SHOULD FIX vs NICE TO HAVE
```

---

### `.claude/commands/ship.md` — Ví dụ Slash Command
> Commands là **user-triggered** (gọi bằng `/ship`), khác với Skills tự kích hoạt.

```markdown
# /ship — Build, Lint, Test, Deploy

Mục tiêu: Chạy toàn bộ pipeline trước khi release trong một lệnh duy nhất.

## Steps

1. **Lint** — Chạy `[lint command]`
   - Fail → dừng ngay, báo lỗi cụ thể, KHÔNG tiếp tục

2. **Test** — Chạy `[test command]`
   - Fail → list test fail, KHÔNG deploy

3. **Build** — Chạy `[build command]`
   - Fail → báo build error, KHÔNG deploy

4. **Deploy** — Chạy `[deploy command]`
   - Chỉ chạy nếu bước 1-3 đều pass

5. **Smoke test** — Verify sau deploy
   - Fail → rollback + tạo incident report

## On Success
Báo cáo: tổng thời gian, version deployed, URL (nếu có)

## On Failure
- Log đầy đủ vào `.claude/logs/ship-[timestamp].log`
- Rollback nếu đã deploy
```

---

### `.claude/settings.json` — Permissions & Hooks

```json
{
  "model": "claude-sonnet-4-6",
  "permissions": {
    "allow": [
      "Bash(git:*)",
      "Bash(npm run *)",
      "Bash(gradle *)",
      "Read(**)",
      "Write(src/**)",
      "Write(tests/**)"
    ],
    "deny": [
      "Bash(rm -rf *)",
      "Read(.env*)",
      "Read(**/*.secret)",
      "Write(.env*)"
    ]
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/PreToolUse.sh"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/PostToolUse.sh"
          }
        ]
      }
    ]
  },
  "env": {
    "CLAUDE_COMPACT_THRESHOLD": "0.5"
  }
}
```

---

### `.claude/hooks/PreToolUse.sh` — Ví dụ Hook

```bash
#!/bin/bash
# PreToolUse: Block nguy hiểm, validate trước khi tool chạy

TOOL_NAME="$1"
TOOL_INPUT="$2"

# Block các lệnh nguy hiểm
if echo "$TOOL_INPUT" | grep -qE "rm -rf|DROP TABLE|DELETE FROM.*WHERE 1=1"; then
  echo '{"block": true, "message": "Lệnh nguy hiểm bị chặn. Xác nhận thủ công nếu cần."}'
  exit 0
fi

# Block đọc file bí mật
if echo "$TOOL_INPUT" | grep -qE "\.env|\.secret|id_rsa|credentials"; then
  echo '{"block": true, "message": "Không đọc file credential. Dùng env var thay thế."}'
  exit 0
fi

echo '{"block": false}'
```

---

### `.claude/hooks/PostToolUse.sh` — Auto-format sau Write

```bash
#!/bin/bash
# PostToolUse: Tự động format code sau khi Claude ghi file

FILE_PATH="$1"
EXTENSION="${FILE_PATH##*.}"

case "$EXTENSION" in
  kt|java)
    # Kotlin/Java: chạy formatter
    # ./gradlew spotlessApply --quiet 2>/dev/null
    ;;
  py)
    command -v black &>/dev/null && black "$FILE_PATH" --quiet 2>/dev/null
    ;;
  ts|js|tsx|jsx)
    command -v prettier &>/dev/null && prettier --write "$FILE_PATH" --log-level silent 2>/dev/null
    ;;
esac

exit 0
```

---

### `.mcp.json` — Cấu hình MCP Servers

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "."]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "jira": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-jira"],
      "env": {
        "JIRA_URL": "${JIRA_URL}",
        "JIRA_TOKEN": "${JIRA_TOKEN}"
      }
    }
  }
}
```

---

### `.claudeignore` — Loại khỏi context

```gitignore
# Build artifacts
build/
dist/
*.class
*.apk
*.aab

# Dependencies
node_modules/
.gradle/

# Secrets
.env
.env.*
*.secret
*.keystore
google-services.json

# IDE & OS
.idea/
.DS_Store
*.iml

# Generated
*.generated.*
__pycache__/
```

---

### `.gitignore` bổ sung cho `.claude/`

```gitignore
# Personal Claude config
CLAUDE.local.md
.claude/settings.local.json

# Session data
.claude/projects/
.claude/logs/
```

---

## ⚡ 4 Layers của Claude Code — Khi nào dùng cái nào?

```
┌─────────────────────────────────────────────────────────┐
│  Layer 1: CLAUDE.md + rules/     (Passive, luôn active) │
│  → "Claude phải biết điều này mọi lúc"                  │
│  → Architecture, conventions, gotcha, key commands      │
├─────────────────────────────────────────────────────────┤
│  Layer 2: skills/                (Agent-triggered)       │
│  → "Claude tự nhận ra khi nào cần dùng skill này"       │
│  → Code review, generate tests, refactor, write docs    │
├─────────────────────────────────────────────────────────┤
│  Layer 3: commands/              (User-triggered /cmd)   │
│  → "Tôi muốn chạy workflow này ngay bây giờ"            │
│  → /ship, /pr-review, /debug, /onboard                  │
├─────────────────────────────────────────────────────────┤
│  Layer 4: hooks/                 (Deterministic, 100%)   │
│  → "Luôn enforce rule này, không cần Claude nhớ"        │
│  → Auto-format, block nguy hiểm, auto-commit            │
└─────────────────────────────────────────────────────────┘
```

> **Nguyên tắc chọn layer:**  
> - Quy tắc nhất quán, không cần invoke → **rules/**  
> - Claude tự nhận intent → **skills/**  
> - Người dùng chủ động trigger → **commands/**  
> - Không được phép quên / phải enforce 100% → **hooks/**

---

## 🔄 So sánh với Google Antigravity

| Khái niệm | Claude Code | Google Antigravity |
|---|---|---|
| File quy tắc chính | `CLAUDE.md` | `AGENTS.md` + `GEMINI.md` |
| Thư mục cấu hình | `.claude/` | `.agents/` |
| Always-on rules | `.claude/rules/` | `.agents/rules/` |
| Auto-triggered | `.claude/skills/` | `.agents/skills/` |
| User-triggered | `.claude/commands/` | `.agents/workflows/` |
| Subagents | `.claude/agents/` | `.agents/agents/` |
| Event scripts | `.claude/hooks/` | `.agents/hooks/` |
| Permissions & config | `.claude/settings.json` | `GEMINI.md` → Mission Control |
| MCP config | `.mcp.json` (root) | `.mcp.json` (root) — giống nhau |
| Personal overrides | `CLAUDE.local.md` | `GEMINI.local.md` |
| Global scope | `~/.claude/` | `~/.gemini/antigravity/` |

---

## 🛠️ Quick Start — Khởi tạo từ đầu

```bash
# Bước 1: Để Claude tự generate CLAUDE.md từ codebase
claude
> /init

# Bước 2: Tạo cấu trúc thư mục
mkdir -p .claude/{rules,docs,skills,agents,commands,hooks,plugins}

# Bước 3: Tạo settings.json với permissions cơ bản
cat > .claude/settings.json << 'EOF'
{
  "model": "claude-sonnet-4-6",
  "permissions": {
    "allow": ["Read(**)", "Write(src/**)", "Bash(git status)", "Bash(git diff)"],
    "deny": ["Read(.env*)", "Bash(rm -rf*)"]
  }
}
EOF

# Bước 4: Install skills từ community (tùy chọn)
npx antigravity-awesome-skills   # cross-tool, cũng dùng được cho Claude Code
```

---

## 💡 Best Practices 2026

| Nguyên tắc | Chi tiết |
|---|---|
| **CLAUDE.md < 500 tokens** | File quá dài → context bloat → Claude bỏ qua. Dùng `@import` cho phần chi tiết |
| **Hooks > CLAUDE.md cho enforcement** | CLAUDE.md chỉ được tuân thủ ~70%. Hooks là deterministic 100% |
| **docs/ là nguồn sự thật** | Coding standard sống trong `docs/coding-standards.md` — skills/agents import bằng `@path` |
| **Skills mô tả = trigger** | Description trong SKILL.md phải chứa keyword người dùng nói tự nhiên |
| **CLAUDE.md là Living Document** | Mỗi lần Claude mắc lỗi → thêm rule. File tự cải thiện theo thời gian |
| **Subdirectory CLAUDE.md** | `frontend/CLAUDE.md`, `backend/CLAUDE.md` — scope riêng cho monorepo |
| **Global vs Project scope** | `~/.claude/` cho preferences cá nhân; `.claude/` commit vào git cho team |

---

> **Ghi chú:** `CLAUDE.md` chỉ mang tính gợi ý (~70% tuân thủ). Hooks được xác định (100%). Skills tải khi cần.  
> Template này tương thích Claude Code 2026 và hoạt động song song với Google Antigravity qua `AGENTS.md`.
