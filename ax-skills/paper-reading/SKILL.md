---
name: paper-reading
description: Đọc hiểu, phân tích, và tóm tắt bài báo khoa học/kỹ thuật (IMRaD, Problem-Method-Evaluation). Tự động nhận diện cấu trúc bài báo rồi áp dụng đúng 1 trong 4 chiến lược đọc (Mode A-D) theo mục tiêu người dùng, xuất kết quả theo template chuẩn. Dùng khi người dùng gửi/đề cập một bài báo khoa học và muốn tóm tắt, tìm kiến thức nền, nắm xu hướng, tái hiện/áp dụng, tìm ý tưởng nghiên cứu mới, hoặc review/phản biện bài báo.
---

# Paper Reading Skill

## Khi nào dùng skill này

- Người dùng gửi một bài báo khoa học/kỹ thuật (PDF, link, hoặc text dán trực tiếp) và muốn: tóm tắt, tìm kiến thức nền, nắm xu hướng, tái hiện/áp dụng, hoặc tìm ý tưởng nghiên cứu mới.
- Người dùng hỏi kiểu "bài báo này cấu trúc thế nào", "review giúp tôi bài báo này", "bài này có đủ threats to validity không", "so sánh 2-3 bài báo này".

## Quy trình

### Bước 1 — Nhận diện cấu trúc bài báo

Đọc heading các section chính của bài báo, so khớp với tín hiệu nhận diện sau:

| Tín hiệu nhận diện | Cấu trúc | File tham chiếu |
|---|---|---|
| Introduction, Method(s), Results, Discussion tách riêng; có hypothesis/câu hỏi nghiên cứu kiểu khoa học tự nhiên | IMRaD | `references/structures/imrad-structure.md` |
| Có Problem/Motivation, Method, Evaluation với RQ1/RQ2...; có mục "Threats to Validity" | PME | `references/structures/pme-structure.md` |

Nếu tín hiệu không rõ ràng, tự đọc nội dung để đưa ra thông tin cho các section.  

Đọc file structure tương ứng để biết mỗi section chứa loại thông tin gì trước khi sang Bước 3.

### Bước 2 — Xác định mục tiêu đọc (chọn Mode)

- Nếu người dùng đã nêu rõ mục tiêu ("tôi muốn tái hiện lại kết quả", "tôi cần tổng quan lĩnh vực này", "bài này có gì mới so với các bài trước") → map trực tiếp sang Mode A/B/C/D tương ứng.
- Nếu không rõ, hỏi 1 câu với 4 lựa chọn:
  - Nắm kiến thức nền của lĩnh vực (Mode A)
  - Nắm xu hướng/đóng góp mới của bài báo (Mode B)
  - Tái hiện/áp dụng phương pháp (Mode C)
  - Tìm ý tưởng nghiên cứu tiếp theo (Mode D)

### Bước 3 — Thực thi quy trình của Mode đã chọn

Đọc `references/reading-strategies.md`:
- Nếu cấu trúc là IMRaD → áp dụng quy trình mode gốc trực tiếp.
- Nếu cấu trúc khác IMRaD → dùng bảng "Áp dụng 4 chiến lược khi bài báo KHÔNG theo IMRaD" ở cuối file đó để ánh xạ section, cùng các lưu ý riêng theo từng cấu trúc.

Ưu tiên nội dung thực tế của section hơn tên gọi khi tên section trong bài báo không khớp 100% với template.

### Bước 4 — Xuất kết quả theo template

Dùng đúng template tương ứng trong `references/output-template.md`. Không tự sáng tạo bố cục khác khi đã có template.

## Nguyên tắc

- Không tự bịa nội dung bài báo không có trong text/PDF được cung cấp; nếu một trường trong template không có dữ liệu, ghi rõ "không đề cập" thay vì suy đoán.
- Nếu bài báo thiếu section nào so với structure chuẩn (ví dụ không có Threats to Validity) → nêu rõ đây là điểm yếu khi review, không tự suy diễn thay tác giả.
- Với nhiều bài báo cùng lúc (đặc biệt Mode A, B) → luôn tổng hợp thành bảng so sánh, không liệt kê tuần tự từng bài.
- Giữ đúng số liệu/thuật ngữ theo bài báo gốc; paraphrase nội dung, không quote nguyên văn quá 15 từ.

## Tham chiếu

- `references/structures/imrad-structure.md`
- `references/structures/pme-structure.md`
- `references/reading-strategies.md`
- `references/output-template.md`
