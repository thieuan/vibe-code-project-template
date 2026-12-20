# Cấu trúc bài báo theo mô hình Problem–Method–Evaluation (PME)

Dùng cho bài báo khoa học máy tính / kỹ thuật phần mềm tập trung vào **giải pháp kỹ thuật** (thuật toán, hệ thống, công cụ) hơn là nghiên cứu thực nghiệm kiểu khoa học tự nhiên. Phổ biến ở các hội nghị SE/AI (ICSE, FSE, ASE, và nhiều venue ML dạng system/method paper).

Dùng file này như **checklist** tương tự `imrad-structure.md`: (1) định vị thông tin nằm ở section nào, (2) đánh giá bài báo/bản thảo đủ thành phần chưa, (3) phản biện (review).

## ABSTRACT

Trả lời đủ 4 câu hỏi giống IMRaD: Bài toán gì – Giải bằng cách nào – Kết quả ra sao (số liệu cụ thể) – Ý nghĩa cuối cùng là gì.

## PROBLEM — THE "WHY" (tương đương Introduction của IMRaD)

| # | Thành phần | Nội dung cần có |
|---|-----------|------------------|
| 1 | Background/Motivation | Bối cảnh thực tế hoặc kỹ thuật khiến bài toán trở nên quan trọng |
| 2 | Existing approaches & gap | Các giải pháp hiện có và hạn chế cụ thể của chúng (không phải review lý thuyết chung như IMRaD) |
| 3 | Problem statement | Phát biểu vấn đề rõ ràng, có thể hình thức hóa (định nghĩa input/output nếu là bài toán kỹ thuật) |
| 4 | Contributions | Liệt kê dạng bullet, mỗi contribution tương ứng với một phần của Method/Evaluation: "We propose X", "We implement Y", "We evaluate on Z" |

## RELATED WORK

Có thể là section riêng hoặc gộp vào Problem tùy venue.

| # | Thành phần | Nội dung cần có |
|---|-----------|------------------|
| 1 | Existing approaches | Nhóm các công trình liên quan theo hướng tiếp cận |
| 2 | Limitations | Hạn chế cụ thể của từng nhóm — là cơ sở cho Gap |
| 3 | Positioning | Bài báo này khác/hơn các công trình trên ở điểm nào |

## METHOD — THE "HOW"

| # | Thành phần | Nội dung cần có |
|---|-----------|------------------|
| 1 | Overview/Architecture | Bức tranh tổng thể của giải pháp, thường có hình minh họa |
| 2 | Algorithm/Technique | Chi tiết kỹ thuật, mọi ký hiệu/notation phải được giải thích |
| 3 | Design rationale | Vì sao thiết kế theo cách này, đánh đổi (trade-off) đã cân nhắc |

## EVALUATION — THE "HOW WELL" (tương đương Result + một phần Discussion của IMRaD)

| # | Thành phần | Nội dung cần có |
|---|-----------|------------------|
| 1 | Research Questions (RQ) | Câu hỏi nghiên cứu cụ thể (RQ1, RQ2...) thay cho hypothesis khoa học tự nhiên |
| 2 | Experimental setup | Dataset, baseline, metric, môi trường đo — đủ chi tiết để đối chiếu |
| 3 | Results per RQ | Kết quả trình bày theo từng RQ, không lẫn diễn giải chủ quan |
| 4 | Threats to Validity | Internal (sai số nội tại), External (khả năng tổng quát hóa), Construct (đo đúng cái cần đo không) — **mục bắt buộc, đặc trưng của SE, thường không có trong IMRaD thuần** |

## DISCUSSION & CONCLUSION

| # | Thành phần | Nội dung cần có |
|---|-----------|------------------|
| 1 | Summary of contribution | Tóm lại đóng góp, đối chiếu với Contributions ở Problem |
| 2 | Limitations | Có thể trùng một phần với Threats to Validity nhưng ở mức khái quát hơn |
| 3 | Future work | Hướng phát triển tiếp theo |

## Khác biệt chính so với IMRaD

- **Threats to Validity** là mục bắt buộc, tách riêng — nơi tác giả tự đánh giá hạn chế một cách có cấu trúc (rất hữu ích cho Mode D).
- **Evaluation tổ chức theo RQ** thay vì theo giả thuyết thống kê (không nhất thiết có p-value/confidence interval).
- **Contributions** ở Problem thường liệt kê tường minh, có thể map 1-1 sang các section sau — dùng để kiểm tra bài báo có "trả nợ" đủ các contribution đã hứa hay không.
