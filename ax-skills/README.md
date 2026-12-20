# AX Skills

Bộ AI agent skills hỗ trợ phân tích, đặc tả sản phẩm, đọc hiểu tài liệu khoa học và xây dựng tầm nhìn chiến lược, dùng chung cho **Google Antigravity**, **Claude Code**, và **Codex**.

## Danh sách Skills

| Skill | Mô tả | Tài liệu |
|---|---|---|
| **paper-reading** | Đọc hiểu, phân tích và tóm tắt bài báo khoa học/kỹ thuật (IMRaD, PME) theo 4 chiến lược đọc (Mode A–D) và xuất theo template chuẩn. | [`paper-reading/README.md`](paper-reading/README.md) · [`SKILL.md`](paper-reading/SKILL.md) |
| **raw-spec-skills** (`product-spec`) | Chuyển đổi yêu cầu thô thành tài liệu đặc tả sản phẩm (PRD/Spec) hoàn chỉnh qua 5 phase: Discovery → Understand → Diagnose → DoD → Write Specs. | [`raw-spec-skills/README.md`](raw-spec-skills/README.md) · [`SKILL.md`](raw-spec-skills/SKILL.md) |
| **vision-development** | Xây dựng, rà soát và tinh chỉnh tuyên bố tầm nhìn tổ chức (Vision Statement) và chuyển hóa thành các ưu tiên chiến lược cùng kết quả đo lường được. | [`vision-development/README.md`](vision-development/README.md) · [`SKILL.md`](vision-development/SKILL.md) |

## Cấu trúc thư mục

```
ax-skills/
├── README.md
├── paper-reading/                        # Đọc hiểu & phân tích bài báo khoa học/kỹ thuật
│   ├── README.md
│   ├── SKILL.md
│   └── references/
│       ├── output-template.md
│       ├── reading-strategies.md
│       └── structures/
│           ├── imrad-structure.md
│           └── pme-structure.md
├── raw-spec-skills/                      # Quy trình 5 phase viết Product Specification
│   ├── README.md
│   ├── SKILL.md
│   └── references/
│       ├── 01-discovery.md
│       ├── 02-understand.md
│       ├── 03-diagnose.md
│       ├── 04-dod.md
│       └── 05-write-specs.md
└── vision-development/                   # Xây dựng & đánh giá tầm nhìn tổ chức
    ├── README.md
    └── SKILL.md
```

## Tóm tắt từng Skill

### 1. Paper Reading (`paper-reading`)
- **Khi nào dùng:** Tóm tắt bài báo (PDF, link, text), tìm kiến thức nền, nắm xu hướng mới, tái hiện phương pháp, tìm ý tưởng nghiên cứu tiếp theo, hoặc review/so sánh nhiều bài báo.
- **Cấu trúc hỗ trợ:** `IMRaD` (Introduction–Method–Results–Discussion) và `PME` (Problem–Method–Evaluation).
- **4 chiến lược đọc:**
  - **Mode A (Background):** Bảng thuật ngữ, cây phân loại hướng nghiên cứu, tài liệu nền móng.
  - **Mode B (Trends):** Đóng góp mới và vị trí trên bản đồ nghiên cứu.
  - **Mode C (Replicate):** Bản đặc tả tái hiện, số liệu đối chiếu, checklist thông tin còn thiếu.
  - **Mode D (New ideas):** Bảng Hạn chế → Ý tưởng khắc phục → Độ khả thi.

### 2. Raw Spec Skills (`raw-spec-skills`)
- **Khi nào dùng:** Có ý tưởng/yêu cầu thô sơ, cần viết PRD/Spec, cần đánh giá tính khả thi hoặc phân tích nguyên nhân gốc rễ trước khi bắt đầu code.
- **Quy trình 5 phase:**
  1. **01 Discovery:** Phân tích 5W1H + kiểm tra tính khả thi (`GO` / `NO GO` / `NEED INFO`).
  2. **02 Understand:** Xác định system boundary, I/O contract và điểm tích hợp.
  3. **03 Diagnose:** Phân tích 5 Whys để tìm root causes, sub-problems và assumptions (không được bỏ qua).
  4. **04 DoD:** Định nghĩa metrics, KPIs, acceptance criteria và DoD checklist.
  5. **05 Write Specs:** Xuất file đặc tả hoàn chỉnh vào `specs/<feature-name>.md` cùng các tài liệu trung gian trong `specs/working/`.

### 3. Vision Development (`vision-development`)
- **Khi nào dùng:** Workshop xây dựng hoặc rà soát Purpose, Values, Mission, Vision dài hạn (mặc định 5–10 năm) và chuyển hóa thành ưu tiên chiến lược (không dùng chỉ để viết slogan).
- **Quy trình 6 bước:** Xác lập điểm xuất phát → Làm rõ nền tảng (Purpose/Values/Mission) → Khám phá trạng thái tương lai → Đề xuất 3–5 phương án Vision → Kiểm thử chất lượng theo checklist → Cụ thể hóa thành 3–5 ưu tiên chiến lược và thước đo đầu ra.

## Cài đặt & Sử dụng nhanh

Copy các thư mục skill bạn cần (hoặc toàn bộ các thư mục con trong `ax-skills/`) vào thư mục skills của nền tảng đang dùng:

- **Google Antigravity / Codex:** `.agents/skills/`
- **Claude Code:** `.claude/skills/`

Sau khi cài đặt, agent sẽ tự động kích hoạt skill phù hợp dựa trên mô tả trong `SKILL.md` khi bạn đưa yêu cầu tương ứng.
