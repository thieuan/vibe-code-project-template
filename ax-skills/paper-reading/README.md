# Paper Reading Skill

Skill hỗ trợ Claude đọc hiểu, phân tích, và tóm tắt bài báo khoa học/kỹ thuật. Tự động nhận diện cấu trúc bài báo, sau đó áp dụng đúng 1 trong 4 chiến lược đọc (Mode A–D) theo mục tiêu người dùng, và xuất kết quả theo template chuẩn.

## Cấu trúc thư mục

```
paper-reading/
├── SKILL.md                              # Entry point: quy trình 4 bước (nhận diện → chọn mode → thực thi → xuất)
└── references/
    ├── reading-strategies.md             # 4 chiến lược đọc (Mode A-D) + bảng ánh xạ theo từng cấu trúc bài báo
    ├── output-template.md                # Template markdown cho output của mỗi mode
    └── structures/
        ├── imrad-structure.md            # Introduction-Method-Result-Discussion
        └── pme-structure.md              # Problem-Method-Evaluation
```

## Cấu trúc bài báo được hỗ trợ

| Cấu trúc | Đặc điểm nhận diện | Thường dùng cho |
|---|---|---|
| **IMRaD** | Introduction/Method/Results/Discussion tách riêng, có hypothesis/câu hỏi nghiên cứu | Khoa học thực nghiệm, nghiên cứu có thí nghiệm |
| **PME** (Problem-Method-Evaluation) | Có Problem, Method, Evaluation với RQ1/RQ2..., có mục Threats to Validity | Khoa học máy tính, kỹ thuật phần mềm, bài báo hệ thống/thuật toán |

> Repo có sẵn thư mục cho các cấu trúc khác (survey/SLR, experience report) nhưng chưa được đưa vào phạm vi hỗ trợ chính thức của skill này.

## 4 chiến lược đọc (Mode A–D)

| Mode | Mục tiêu | Đầu ra chính |
|---|---|---|
| A — Background | Nắm kiến thức nền của lĩnh vực | Bảng thuật ngữ + cây phân loại hướng nghiên cứu + reference nền móng |
| B — Trends | Nắm xu hướng, đóng góp mới của bài báo | Tóm tắt đóng góp + vị trí trên bản đồ nghiên cứu |
| C — Replicate | Tái hiện/áp dụng phương pháp | Bản đặc tả tái hiện + số liệu đối chiếu + checklist thông tin thiếu |
| D — New ideas | Tìm hướng nghiên cứu tiếp theo | Bảng Hạn chế → Ý tưởng khắc phục → Độ khả thi |

Chi tiết quy trình từng mode: xem `references/reading-strategies.md`.

## Cách dùng

1. Cung cấp bài báo (PDF, link, hoặc text) cho Claude.
2. Nêu mục tiêu đọc nếu có (ví dụ: "tôi muốn tái hiện lại phương pháp này"). Nếu không nêu, Claude sẽ hỏi để xác định mode phù hợp.
3. Claude tự nhận diện cấu trúc bài báo, áp dụng quy trình mode tương ứng, và trả kết quả theo template trong `references/output-template.md`.

## Nguyên tắc

- Không bịa nội dung không có trong bài báo được cung cấp.
- Nếu bài báo thiếu thành phần so với structure chuẩn, nêu rõ đây là điểm yếu khi review thay vì tự suy diễn.
- Nhiều bài báo cùng lúc → luôn tổng hợp bảng so sánh, không liệt kê tuần tự.
