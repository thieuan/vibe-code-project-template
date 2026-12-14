# Vibe-Code-Project-Template

Bộ template cấu hình, rules và AI agent skills dùng chung cho **Google Antigravity**, **Claude Code**, và **Codex**.

## Cấu trúc thư mục

| Thư mục | Mô tả |
|---|---|
| [`antigravity/`](antigravity/README.md) | Template cấu trúc dự án `.agents/` và rule [`GEMINI.md`](antigravity/GEMINI.md) cho Google Antigravity. |
| [`claude/`](claude/README.md) | Template cấu trúc `.claude/` và rule [`CLAUDE.md`](claude/CLAUDE.md) cho Claude Code. |
| [`swe-agents/`](swe-agents/README.md) | Bộ 26 Software Engineer Agent skills đa nền tảng theo quy trình 8 giai đoạn (Triage → Worktree → TDD/Architect → Probe/Escalate → Real Test → Two-Axis Review & Security → Ship). |
| [`raw-spec-skills/`](raw-spec-skills/README.md) | Bộ skill phân tích yêu cầu và viết đặc tả kỹ thuật (Discovery → Understand → Diagnose → DoD → Specs). |
| [`foundation-agents/`](foundation-agents/) | Mã nguồn tham khảo gốc từ cộng đồng open-source (`pstack`, `mattpocock/skills`). |

## Sử dụng nhanh

1. **Áp dụng rule hành vi cơ bản:** Copy [`antigravity/GEMINI.md`](antigravity/GEMINI.md) (cho Antigravity) hoặc [`claude/CLAUDE.md`](claude/CLAUDE.md) (cho Claude Code) vào thư mục gốc dự án của bạn.
2. **Cài đặt bộ SWE Agents:** Copy các thư mục skill trong [`swe-agents/`](swe-agents/README.md) vào `.agents/skills/` (Antigravity / Codex) hoặc `.claude/skills/` (Claude Code).
3. **Cài đặt Spec Skills (tùy chọn):** Copy [`raw-spec-skills/`](raw-spec-skills/README.md) vào thư mục `skills/` khi cần chuẩn hóa quy trình viết spec trước khi code.
