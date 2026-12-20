# 📋 Raw Spec Skills — Product Specification Framework

> Transform raw requirements into structured, actionable product specifications through a 5-phase orchestrated workflow.

---

## 🎯 Mục đích

**Raw Spec Skills** là một framework toàn diện giúp bạn:
- Phân tích và xác thực yêu cầu sơ bộ trước khi code
- Cấu trúc hóa các ý tưởng mơ hồ thành spec chi tiết
- Xác định feasibility, root causes, và metrics thành công
- Tạo document spec chính thức sẵn sàng cho team implementation

---

## 🚀 Khi nào dùng skill này?

✅ Bạn có yêu cầu thô sơ hoặc feature idea mới  
✅ Bạn cần viết PRD (Product Requirement Document)  
✅ Bạn muốn phân tích vấn đề trước khi giải quyết  
✅ Bạn cần xác thực feasibility của một ý tưởng  
✅ Bạn muốn định nghĩa rõ "Done" trước khi bắt đầu  

---

## 📊 Quy trình 5 Phase

```
Raw Requirement (Yêu cầu thô)
       ↓
[01 DISCOVERY]  ──► 5W1H + Feasibility check → GO / NO GO / NEED INFO
       ↓
[02 UNDERSTAND] ──► System boundary + I/O Contract + Integration points
       ↓
[03 DIAGNOSE]   ──► 5 Whys → Root Causes → Sub-problems → Assumptions
       ↓
[04 DOD]        ──► Metrics + KPIs + Acceptance Criteria + DoD Checklist
       ↓
[05 WRITE SPECS]──► Complete spec.md file saved to repo
```

---

## 📁 Cấu trúc thư mục

```
raw-spec-skills/
├── README.md                    ← Bạn đang đọc file này
├── SKILL.md                     ← Định nghĩa skill & orchestrator
└── references/                  ← Reference guides cho mỗi phase
    ├── 01-discovery.md          ← 5W1H framework + Feasibility checklist
    ├── 02-understand.md         ← System boundary + I/O contract
    ├── 03-diagnose.md           ← 5 Whys + Root cause analysis
    ├── 04-dod.md                ← Metrics + KPI table + DoD template
    └── 05-write-specs.md        ← Spec file generation guide
```

---

## 🎬 Cách sử dụng

### **Option 1: Full Run (Chạy đầy đủ 5 phase)**

Khi bạn có yêu cầu thô và muốn đi từ đầu đến cuối:

```
Yêu cầu: "Chúng tôi cần một feature để user có thể 
         share task với team member. Hãy viết spec cho tôi."
```

**Quá trình:**
1. Agent chạy **Phase 01 (Discovery)** → phân tích 5W1H, check feasibility
2. Hiển thị kết quả ngắn (3-5 bullet points)
3. Tự động chuyển sang **Phase 02 (Understand)** → định nghĩa system boundary
4. Tiếp tục qua **Phase 03, 04, 05** cho đến khi có file spec hoàn chỉnh

### **Option 2: Partial Run (Chỉ chạy phase cụ thể)**

```
"Just do discovery and diagnose for me"
→ Agent chạy Phase 01 + Phase 03, skip 02, 04, 05
```

hoặc

```
"Skip to write specs with this context: [context]"
→ Agent chuyển thẳng tới Phase 05 với context từ user
```

### **Option 3: Interactive Mode (Hỏi đáp tương tác)**

```
"Do this interactively, please"
```

**Quá trình:**
- Agent sẽ hỏi từng câu hỏi chính từ mỗi phase
- Bạn trả lời từng câu
- Agent tổng hợp thành spec dựa trên answers của bạn

---

## 📚 Chi tiết từng Phase

### **Phase 01: Discovery** 📍
**Mục đích:** Xác thực và hiểu rõ requirement ban đầu

**Đầu vào:** Raw requirement / feature idea / problem statement  
**Đầu ra:** 
- 5W1H analysis (Who, What, When, Where, Why, How)
- Feasibility checklist
- Quyết định: **GO** / **NO GO** / **NEED INFO**

**Tham khảo:** [`references/01-discovery.md`](./references/01-discovery.md)

---

### **Phase 02: Understand** 🔍
**Mục đích:** Định nghĩa system scope, I/O contract, integration points

**Đầu vào:** Output từ Phase 01  
**Đầu ra:**
- System boundary (các component liên quan)
- I/O Contract (input → process → output)
- Integration points (phụ thuộc vào các system khác)

**Tham khảo:** [`references/02-understand.md`](./references/02-understand.md)

---

### **Phase 03: Diagnose** 🔬
**Mục đích:** Phân tích root causes, không chỉ triệu chứng

**Đầu vào:** Output từ Phase 01 + 02  
**Đầu ra:**
- Root cause analysis (5 Whys)
- Sub-problem list (các vấn đề con)
- Assumption mapping (giả định cần verify)

**⚠️ Critical:** *Never skip this phase* — phải xác định nguyên nhân trước khi design solution

**Tham khảo:** [`references/03-diagnose.md`](./references/03-diagnose.md)

---

### **Phase 04: Definition of Done (DoD)** ✅
**Mục đích:** Định nghĩa metrics, KPIs, acceptance criteria rõ ràng

**Đầu vào:** Output từ Phase 01-03  
**Đầu ra:**
- Metrics definition (cách đo lường success)
- KPI table (các chỉ số chính)
- Acceptance criteria (tiêu chí chấp nhận)
- DoD checklist (danh sách kiểm tra hoàn thành)

**Tham khảo:** [`references/04-dod.md`](./references/04-dod.md)

---

### **Phase 05: Write Specs** 📝
**Mục đích:** Tổng hợp thành document spec hoàn chỉnh

**Đầu vào:** Output từ tất cả 4 phase trước  
**Đầu ra:**
- `specs/<feature-name>.md` (file spec chính thức)
- Format: markdown, sẵn sàng cho team implementation

**Cấu trúc output:**
```
specs/
├── share-task-feature.md         ← Final spec (tên tùy theo feature)
└── working/
    ├── 01-discovery.md           ← Phase 01 working doc
    ├── 02-understand.md          ← Phase 02 working doc
    ├── 03-diagnose.md            ← Phase 03 working doc
    └── 04-dod.md                 ← Phase 04 working doc
```

**Tham khảo:** [`references/05-write-specs.md`](./references/05-write-specs.md)

---

## ⚡ Nguyên tắc quan trọng

| Nguyên tắc | Mô tả |
|-----------|-------|
| **Never skip DIAGNOSE** | Phải xác định root cause trước khi design solution. Không được bỏ qua phase này. |
| **Carry context forward** | Mỗi phase nhận context từ những phase trước. Context không được mất giữa các bước. |
| **Flag unknowns** | Khi không chắc, dùng `⚠️ UNKNOWN:` thay vì đoán mò. Hãy rõ ràng về những điều chưa biết. |
| **Language consistency** | Trả lời bằng cùng ngôn ngữ với requirement (Tiếng Việt hoặc English). |
| **Incremental save** | Lưu working doc sau mỗi phase. Không chờ đến phase 05 mới lưu. |

---

## 💡 Ví dụ sử dụng

### **Ví dụ 1: Full Run**

**User request:**
```
"We need users to be able to export tasks as PDF. 
Can you write a spec for this?"
```

**Agent flow:**
1. ✅ Phase 01: Phân tích 5W1H, check feasibility (GO)
2. ✅ Phase 02: Define system boundary (export module, PDF generator, task manager)
3. ✅ Phase 03: Diagnose root causes (user pain points, export failures)
4. ✅ Phase 04: Define DoD (export success rate > 99%, < 2s load time)
5. ✅ Phase 05: Generate `specs/export-pdf-feature.md`

**Output:** 
- Folder `specs/` với file spec hoàn chỉnh + working docs

---

### **Ví dụ 2: Partial Run**

**User request:**
```
"Just help me with discovery and diagnosis. 
I'll handle the rest."
```

**Agent flow:**
1. ✅ Phase 01: Discovery analysis
2. ❌ Phase 02: Skip
3. ✅ Phase 03: Diagnose
4. ❌ Phase 04: Skip
5. ❌ Phase 05: Skip

**Output:** 
- `specs/working/01-discovery.md` + `03-diagnose.md`

---

### **Ví dụ 3: Interactive Mode**

**User request:**
```
"Guide me through spec writing interactively, 
ask me questions step by step"
```

**Agent flow:**
1. Phase 01 → Agent hỏi từng câu:
   - "Ai là user chính của feature này?"
   - "Problem gì mà feature này giải quyết?"
   - Bạn trả lời từng câu
2. Phase 02 → Tiếp tục hỏi...
3. ... (như vậy cho đến phase 05)

**Output:** 
- Spec file dựa trên Q&A của bạn

---

## 🔗 Reference Files

Mỗi phase có một reference file chứa framework & template:

| File | Nội dung |
|------|---------|
| [`01-discovery.md`](./references/01-discovery.md) | 5W1H template, feasibility checklist |
| [`02-understand.md`](./references/02-understand.md) | System boundary template, I/O contract format |
| [`03-diagnose.md`](./references/03-diagnose.md) | 5 Whys template, root cause framework |
| [`04-dod.md`](./references/04-dod.md) | Metrics template, KPI table, DoD checklist |
| [`05-write-specs.md`](./references/05-write-specs.md) | Spec file template, markdown structure |

---

## ❓ FAQ

**Q: Có thể skip phase nào không?**  
A: **KHÔNG được skip Phase 03 (Diagnose)**. Các phase khác có thể tuỳ chỉnh, nhưng diagnosis luôn bắt buộc để tránh thiết kế sai hướng.

**Q: Nếu requirement rất rõ ràng, có cần chạy hết 5 phase không?**  
A: Nên chạy hết. Ngay cả requirement rõ ràng cũng có thể ẩn chứa root causes hoặc metrics chưa được định nghĩa rõ.

**Q: Output spec ở đâu?**  
A: Tất cả file được lưu trong folder `specs/` tại project root. Nếu không tồn tại, agent sẽ tạo folder này.

**Q: Có thể dùng output này cho multiple language không?**  
A: Có. Agent sẽ trả lời bằng cùng ngôn ngữ với requirement.

**Q: Thế nào nếu Phase 01 result là "NO GO"?**  
A: Agent sẽ báo cáo và hỏi xem có muốn tiếp tục hay không. Bạn có thể điều chỉnh requirement rồi chạy lại.

---

## 📖 Học thêm

- Đọc [`SKILL.md`](./SKILL.md) để hiểu kỹ workflow orchestration
- Mở từng reference file để xem template & framework chi tiết
- Thử chạy một ví dụ đơn giản để quen với quy trình

---

> **Ghi chú:** Framework này tuân theo nguyên tắc "**Diagnose before Design**" — xác định nguyên nhân trước khi thiết kế giải pháp. Điều này giúp tránh việc xây dựng feature sai hướng.

**Bắt đầu ngay:** Chuẩn bị một requirement hoặc feature idea, rồi chạy skill này! 🚀