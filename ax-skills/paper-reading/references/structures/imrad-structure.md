# Cấu trúc bài báo theo mô hình IMRaD

Dùng file này như **checklist** khi cần: (1) định vị thông tin nằm ở section nào, (2) đánh giá một bài báo/bản thảo có đầy đủ thành phần chưa, (3) phản biện (review) bài báo.

## ASTRACT

Bản tóm tắt phải trả lời đủ 4 câu hỏi:  
1. **Bài toán gì** - Vấn đề cần giải quyết. 
2. **Giải bằng cách nào** - Phương pháp tiếp cận. 
3. **Kết quả ra sao** - Con số cụ thể (không nói chung chung)  
4. **Ý nghĩa cuối cùng là gì** - đóng góp/tác động. 

Thiếu bất kỳ mục nào -> điểm yếu của Abstract khi review. 

## INTRODUCTION - THE "WHY"  

Mục đích: Thuyết phục người đọc rằng nghiên cứu là cần thiết và lấp một khoảng trống tri thức. Thành phần chuẩn:  
| # | Thành phần | Nội dung cần có |
|---|-----------|------------------|
| 1 | Background/Context | **Big Pictute**: tầm quan trọng của bài toán với thế giới. **Theoretical framework**: định nghĩa khái niệm, tóm tắt lý thuyết nền của lĩnh vực |
| 2 | Related work | Review xu hướng: thế giới đã đi tới đâu - list trends[1][2][3] và sub-trends[1][2][3] |
| 3 | The gaps | Cái gì còn chưa biết/chưa giải quyết: nhược điểm của các phương pháp hiện có, vấn đề còn đọng |
| 4 | Question/Hypothesis | Vấn đề cụ thể bài báo sẽ giải quyết |
| 5 | Brief method | Giải quyết bằng cách nào, tóm gọn bằng một câu: "In this study, we test hypothesis A by doing method B" |

Logic phải thực hiện: Background -> Related work -> Gap -> Question -> Method. Nếu Gap không kết nối logic với Related Work, lập luận về tính mới (Novelty) là yếu.

## METHOD - THE "HOW"

Chuỗi: Proposed approach (architecture, algorithms/models, implementation) -> Experiments & Evaluation.

| # | Thành phần | Nội dung cần có |
|---|-----------|------------------|
| 1 | System/General Architecture | Phương pháp đề xuất nằm ở đâu trong bài toán |
| 2 | Algorithms/Models | Dẫn dắt từ theoretical framework đến công thức/models cụ thể; **mọi symbol/notation phải được giải thích** |
| 3 | Implementation details       | Dataset, công cụ, hyperparameters, môi trường triển khai — đủ chi tiết để tái lập (reproducibility) |
| 4 | Experimental          | Baseline so sánh, metrics đo lường, thiết kế thí nghiệm (công bố dataset, môi trường/qui trình test, cross-validation...) |
| 5 | Assumptions/Justification    | Giả định của phương pháp; vì sao chọn cách này thay vì phương án khác |

## RESULT - THE "WHAT"

Mục đích: trình bày kết quả **khách quan, không diễn giải, không thiên viện** - chỉ nói kết quả đã xảy ra.
| # | Thành phần | Nội dung cần có |
|---|-----------|------------------|
| 1 | Primary results             | Kết quả chính trả lời trực tiếp câu hỏi/hypothesis ở Introduction — số liệu cụ thể, bảng/biểu đồ |
| 2 | Statistical significance    | p-value, confidence interval, độ lệch chuẩn — chứng minh kết quả không phải ngẫu nhiên |
| 3 | Comparison with baseline    | Số liệu so sánh trực tiếp với baseline/SOTA, cùng điều kiện đo |
| 4 | Ablation/Secondary results  | Kết quả phụ, ablation study — cô lập đóng góp của từng thành phần |
| 5 | Unexpected/negative results | Kết quả không như kỳ vọng vẫn phải báo cáo đầy đủ, không cherry-pick |

Cờ đỏ khi review: kết quả kèm diễn giải chủ quan ("impressively", "clearly superior") nằm trong Results thay vì Discussion.

## DISCUSSION - THE "SO WHAT"

| # | Thành phần | Nội dung cần có |
|---|-----------|------------------|
| 1 | Interpretation              | Kết quả có ý nghĩa gì, trả lời câu hỏi/hypothesis ở Introduction ra sao |
| 2 | Comparison with related work| Kết quả khớp/mâu thuẫn với nghiên cứu trước — nối lại với Related Work ở Introduction |
| 3 | Limitations                 | Giới hạn phương pháp/thực nghiệm — phạm vi áp dụng, điều kiện chưa kiểm chứng |
| 4 | Implications                | Ý nghĩa thực tiễn/lý thuyết — tác động tới lĩnh vực |
| 5 | Future work                 | Hướng nghiên cứu tiếp theo, thường xuất phát trực tiếp từ Limitations |

**Limitations là mỏ vàng cho mode D (tìm ý tưởng mới).**

## REFERENCES

Các bài báo liên quan [1][2][3]... -> nền móng (foundation) của nghiên cứu. References trong introduction là điểm khởi đầu để truy vết kiến thức nền (mode A)