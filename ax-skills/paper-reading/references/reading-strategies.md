# 4 chiến lược đọc bài báo theo mục tiêu

Chọn đúng mode  khi đọc. Mỗi mode dưới đây là qui trình thao tác cụ thể cho claude.

---

## Mode A - Đọc để tìm kiến thức nền (background)

**Dành cho**: người muốn hình dung bức tranh lớn về lĩnh vực

**Quy trình**:  
1. Xác nhận tiêu đề bài báo có chứa keywords liên quan đến chủ đề người dùng quan tâm.
2. Đọc **Introductions**: trích xuất (a) background của bài toán, (b) danh sách **terminology** được dùng - lập bảng thuật ngữ: term gốc, định nghĩa theo bài báo, giải thích dễ hiểu.
3. Liệt kê các **reference được nhắc đến trong Introduction** (không phải toàn bộ reference list) - đây là các bài nền móng.
4. Nêua người dùng cung cấp thêm bài reference hoặc xho phép tìm kiếm web: đọc tiếp Introduction của các bài đó và lặp lại bước 2, 3.
5. Xâu chuỗi khái niệm và lập luận từ các Introduction đã đọc -> **xây cây phân loại** (taxonomy) các hướng nghiên cứu/giải pháp trong lĩnh vực.
6. Các phần khác (Methods, Results...) là tùy chọn - chỉ đọc khi người dùng hỏi cụ thể.

**Đầu ra chính**: bảng thuật ngữ + cây phân loại hướng nghiên cứu + danh sách reference nền móng nên đọc tiếp. 

---

## Mode B - Đọc để nắm xu hướng (Trends)

**Dành cho**: người đã có chuyên môn liên quan, muốn cập nhật nhánh hẹp. 

**Qui trình**:
1. Đọc **Abstract** -> nhận diện: chủ đề gì, phương pháp tiếp cận gì.
2. Đọc **Introduction** -> nắm: lý do/động cơ nghiên cứu, gap được nhắm tới, phương hướng giải quyết khái quát. 
3. **Đọc lướt** Methods và Results -> hiểu phạm vi của giải pháp, cách thực hiện ở mức khái quát, kết quả sơ bộ (số liệu chính). Không sa đà vào công thức chi tiết. 
4. **Liên kết với hiểu biết trước đó**: đặt bài báo lên bản đồ nghiên cứu - nó thuộc trend nào, cải tiến gì so với các bài báo trước, đóng góp mới thực sự (delta) là gì. 

**Đầu ra chính**: tóm tắt 1 đoạn về đóng góp mới + vị trí của bài báo trên bản đồ nghiên cứu. với nhiều bài thì cần có bảng so sánh + timeline xu hướng. 

---

## Mode C - Đọc để tái hiện/áp dụng (Replicate)

**Dành cho**: người cần thử nghiệm, áp dụng bài báo

**Qui trình**: 
1. Đọc thật kỹ **Methods**, trích xuất có hệ thống:
  - Lý thuyết và **giả định** (assumption) - cũng chính là phạm vi áp dụng của phương pháp
  - Thuật toán/model từng bước, giải thích rõ mọi ký hiệu trong công thức
  - Chi tiết implementation: framework, hyperparameters, hardware
  - **Phương pháp đo** và cách setup thí nghiệm
2. Đọc kỹ **Results**: ghi lại các con số của tác giả và cách tác giả lập luận về kết quả -> làm **căn cứ đối chiếu** giữa kết quả của tác giả và người dùng tự chạy. 
3. Lập **checklist tái hiện**: liệt kê những gì bài báo đã nêu rõ với những gì **thiếu/mơ hồ** (missing hyperparameters, dataset không public, bước tiến/xử lý không miêu tả...) - cảnh báo rủi ro không reproduce được. 
4. Nếu bài có code/repo công khai: nêu rõ và ưu tiên tham chiếu. 

**Đầu ra chính**: bản đặc tả tái hiện (spec) + bảng số liệu chuẩn của tác giả để đối chiếu + danh sách thông tin còn thiếu. 

---

## Mode D - Đọc để tìm ý tưởng mới (New ideas)

**Dành cho**: người tìm hướng đi hoặc hướng nghiên cứu tiếp theo. 
1. Tập trung đọc **Methods, Results và đặc biệt là Discussion**  
2. Nhận diện toàn bộ **giới hạn/hạn chế**: cả những gì tác giả tự thừa nhận (limitations) lẫn những gì lộ ra từ outliers trong Results và từ giả định trong Methods.  
3. Với mỗi hạn chế, đề xuất hướng giải quyết -> **ý tưởng mới thiên về giải quyết các giới hạn đó**  

**Đầu ra chính**: bảng [Hạn chế -> Ý tưởng khắc phục -> Độ khả thi]

---

## Áp dụng 4 chiến lược khi bài báo KHÔNG theo IMRaD

Mục tiêu của mỗi mode không đổi theo cấu trúc bài báo — chỉ thay đổi **section nào ánh xạ vào bước nào**. Trước khi áp dụng mode, xác định cấu trúc bài báo theo `references/structures/` (xem `SKILL.md`), sau đó dùng bảng ánh xạ dưới đây thay cho tên section IMRaD gốc trong quy trình mỗi mode ở trên.

| Mode | IMRaD | PME |
|---|---|---|
| A (Background) | Introduction | Problem + Related Work |
| B (Trends) | Abstract, Introduction, lướt Method/Result | Abstract, Problem, lướt Method/Evaluation |
| C (Replicate) | Methods, Results | Method, Evaluation (đặc biệt Experimental setup) |
| D (New ideas) | Methods, Results, Discussion | Evaluation (Threats to Validity), Discussion |

**Lưu ý riêng theo cấu trúc**:
- **PME**: Mode D nên ưu tiên đọc "Threats to Validity" trước Discussion — đây là nơi tác giả tự liệt kê hạn chế có cấu trúc, rõ ràng hơn Discussion tự do của IMRaD.
- **Khi tên section thực tế trong bài báo không khớp 100% với template** (ví dụ PME đôi khi gọi "Approach" thay vì "Method", Experience Report đôi khi gọi "Findings" thay vì "Results") — ưu tiên nội dung thực tế của section hơn tên gọi, đối chiếu với bảng "Nội dung cần có" trong file structure tương ứng.
