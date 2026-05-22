# 🚀 Google Antigravity — Project Template (Generic)
> Cấu trúc thư mục chuẩn hóa cho dự án trên Google Antigravity 2.0  
> Tham khảo: Claude Code `.claude/` convention — ánh xạ sang hệ thống `.agents/` của Antigravity

---

## 📁 Cấu trúc tổng quan

```
your-project/
├── AGENTS.md                        ← Quy tắc dùng chung (mọi AI tool đều đọc)
├── GEMINI.md                        ← Override riêng cho Antigravity
├── CLAUDE.md                        ← Symlink → AGENTS.md (nếu dùng song song Claude Code)
├── .gitignore                       ← Bỏ qua *.local và file bí mật
├── .mcp.json                        ← Máy chủ MCP, BẮT BUỘC ở thư mục gốc
│
└── .agents/                         ← Nơi Antigravity đọc đầu tiên
    ├── rules/                       ← Quy tắc theo phạm vi, khớp toàn cục
    │   ├── code-style.md            ← Coding standards, format, naming convention
    │   ├── security-policy.md       ← Cấm hardcode credential, input validation
    │   └── review-checklist.md      ← Gate checklist trước khi merge/deploy
    │
    ├── skills/                      ← Trang chủ chuẩn, gọi theo mô hình (lazy-load)
    │   ├── code-review/             ← Review diff, trả về tóm tắt + điểm rủi ro
    │   ├── generate-tests/          ← Sinh unit/integration test tự động
    │   ├── write-docs/              ← Tạo README, API doc, comment chuẩn
    │   ├── refactor/                ← Tái cấu trúc code theo pattern định sẵn
    │   └── release-notes/           ← Tổng hợp changelog từ commit history
    │
    ├── agents/                      ← Subagent chuyên biệt, cửa sổ ngữ cảnh riêng
    │   ├── researcher.md            ← Thu thập & tổng hợp thông tin web/docs
    │   ├── code-reviewer.md         ← Đánh giá PR, trả về structured feedback
    │   ├── test-runner.md           ← Chạy test suite, phân tích failure
    │   └── log-analyzer.md          ← Phân tích log lỗi và crash report
    │
    ├── workflows/                   ← Saved prompts, gọi bằng lệnh /command
    │   ├── ship.md                  ← Build → lint → test → deploy một bước
    │   ├── pr-review.md             ← Review toàn bộ PR theo checklist
    │   ├── debug-issue.md           ← Reproduce → isolate → fix → verify
    │   └── onboard-codebase.md      ← Tóm tắt architecture cho thành viên mới
    │
    ├── output-styles/               ← Định dạng phản hồi tùy chỉnh
    │   ├── terse.md                 ← Chỉ code, không giải thích
    │   ├── detailed.md              ← Giải thích từng bước, có ví dụ
    │   └── review-format.md         ← Format structured cho code review
    │
    └── hooks/                       ← Tự động kích hoạt theo sự kiện
        ├── PostToolUse.sh           ← Tự động commit/format sau khi chỉnh sửa
        ├── SessionStart.sh          ← Load context dự án khi khởi động session
        └── PreTask.sh               ← Validate môi trường trước khi agent chạy
```

---

## 📄 Nội dung file cốt lõi

### `AGENTS.md` — Quy tắc dùng chung
> Đây là file quan trọng nhất. Antigravity, Cursor, và các tool khác đều đọc file này.

```markdown
# Project Rules

## Project Context
- [Mô tả ngắn về dự án, mục tiêu, tech stack]
- Language: [Kotlin/Java/Python/TypeScript/...]
- Framework: [Android/Spring Boot/FastAPI/Next.js/...]

## Coding Standards
- Dùng [language convention: PEP8 / Google Java Style / Kotlin Coding Conventions]
- Thêm type hint/annotation bắt buộc với mọi hàm public
- Tên biến/hàm bằng tiếng Anh, comment có thể bằng tiếng Việt

## Architecture Constraints
- Tuân theo [Clean Architecture / MVVM / MVC / ...]
- Không import trực tiếp giữa các module — dùng interface
- Business logic KHÔNG được nằm trong UI layer

## Testing Requirements
- Mọi feature mới phải có unit test (coverage ≥ 80%)
- Integration test bắt buộc với API endpoint
- Chạy `[test command]` trước khi commit

## Security Policy
- Tuyệt đối không hardcode API key, credential, secret
- Validate mọi input từ người dùng
- Log phải được sanitize trước khi ghi

## Git Convention
- Commit message: `[type]: [mô tả ngắn]` (feat/fix/refactor/docs/test/chore)
- Branch: `feature/[ticket-id]-[mô tả]`
- Không commit trực tiếp vào main/master
```

---

### `GEMINI.md` — Override riêng cho Antigravity
> Chỉ áp dụng khi chạy trong Antigravity IDE. Kế thừa toàn bộ AGENTS.md, chỉ ghi đè phần khác biệt.

```markdown
# Antigravity-Specific Overrides

## Model Assignment Strategy
- Flash model: task tạo boilerplate, viết doc, format code (nhanh, rẻ)
- Pro model: implement feature phức tạp, refactor cross-file
- Opus/Claude: debug phức tạp, multi-step reasoning, security audit

## Agent Behavior
- Luôn chạy trong terminal sandbox (không thao tác file ngoài workspace)
- Yêu cầu xác nhận trước khi: xóa file, push code, deploy
- Sau mỗi task lớn: tự động lưu summary vào knowledge base

## Mission Control
- Agent A (Builder): implement feature theo spec
- Agent B (Reviewer): review output của Agent A
- Agent C (Tester): viết và chạy test cho feature mới

## Workflow Triggers
- `/ship` → chạy workflow ship.md
- `/review` → chạy workflow pr-review.md
- `/debug` → chạy workflow debug-issue.md
```

---

### `.agents/skills/code-review/` — Ví dụ cấu trúc một Skill

```
code-review/
├── skill.md          ← Mô tả skill (Antigravity đọc để quyết định có load không)
└── prompt.md         ← Nội dung chi tiết hướng dẫn agent thực hiện review
```

**`skill.md`:**
```markdown
---
name: code-review
description: >
  Review code diff hoặc file được chỉ định. Trả về structured feedback gồm:
  điểm rủi ro, vi phạm convention, gợi ý cải thiện, và rating tổng thể.
  Dùng khi user yêu cầu review, check PR, hoặc audit code quality.
triggers:
  - "review code"
  - "check PR"
  - "audit"
  - "nhận xét code"
---
```

---

### `.agents/workflows/ship.md` — Ví dụ Workflow

```markdown
# Workflow: Ship

Mục tiêu: Build → Lint → Test → Deploy trong một lệnh duy nhất.

## Steps
1. Chạy linter: `[lint command]`
   - Nếu fail → dừng lại, báo lỗi cụ thể, KHÔNG tiếp tục
2. Chạy test suite: `[test command]`
   - Nếu có test fail → list các test fail, KHÔNG deploy
3. Build production artifact: `[build command]`
4. Deploy lên staging: `[deploy command]`
5. Chạy smoke test sau deploy
6. Báo cáo kết quả: pass/fail + thời gian thực thi

## On Failure
- Log đầy đủ error vào `.agents/logs/ship-[timestamp].log`
- Rollback nếu đã deploy
- Tạo ticket debug tự động nếu cần
```

---

## 🔄 So sánh với Claude Code

| Khái niệm | Claude Code | Google Antigravity |
|-----------|-------------|-------------------|
| File quy tắc chính | `CLAUDE.md` | `AGENTS.md` (cross-tool) + `GEMINI.md` (override) |
| Thư mục cấu hình | `.claude/` | `.agents/` |
| Hooks | `.claude/hooks/` | `.agents/hooks/` |
| Slash commands | `.claude/commands/` | `.agents/workflows/` |
| Skills/Prompts | `.claude/skills/` | `.agents/skills/` (lazy-load) |
| Subagents | `.claude/agents/` | `.agents/agents/` |
| Output format | `.claude/output-styles/` | `.agents/output-styles/` |
| MCP config | `.mcp.json` (root) | `.mcp.json` (root) — giống nhau |
| Model config | `settings.json` | `GEMINI.md` → Mission Control |

---

## ⚙️ `.mcp.json` — Ví dụ cấu hình MCP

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

## 📝 `.gitignore` — Phần liên quan đến Antigravity

```gitignore
# Antigravity local overrides
GEMINI.local.md
.agents/logs/
.agents/cache/

# Secrets (KHÔNG bao giờ commit)
.env
.env.local
*.secret

# MCP credentials
.mcp.local.json
```

---

## 💡 Nguyên tắc thiết kế

| Nguyên tắc | Mô tả |
|-----------|-------|
| **AGENTS.md là nguồn sự thật** | Mọi tool đều đọc file này. Không duplicate logic sang GEMINI.md nếu không cần |
| **Skills lazy-load** | Không nhồi mọi thứ vào context — chỉ load skill khi task match description |
| **Workflows = SOP số hóa** | Mỗi quy trình lặp lại (ship, review, debug) đều có workflow chuẩn |
| **Subagents có context riêng** | Tách biệt researcher / reviewer / tester để tránh context pollution |
| **Hooks tự động hóa kỷ luật** | Đừng nhờ người nhớ — để hook tự chạy lint, commit format, etc. |
| **Secrets không bao giờ vào repo** | `.mcp.json` chứa env var reference, không chứa giá trị thật |

---

> **Ghi chú:** `AGENTS.md` chỉ mang tính hướng dẫn. Hooks được xác định. Skills tải khi cần.  
> Template này tương thích Antigravity 2.0 (Google I/O 2026) và hoạt động song song với Claude Code.