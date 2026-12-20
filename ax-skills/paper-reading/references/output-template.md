# Output templates cho 4 chiến lược đọc

Dùng đúng template tương ứng với mode đã chọn khi xuất kết quả cho người dùng. Không tự sáng tạo bố cục khác khi đã có template ở đây. Thay `[...]` bằng nội dung thực tế; xóa các dòng/cột không áp dụng thay vì để trống.

---

## Template Mode A — Kiến thức nền (Background)

```markdown
# [Chủ đề] — Kiến thức nền

## Bảng thuật ngữ
| Thuật ngữ gốc | Định nghĩa theo bài báo | Giải thích dễ hiểu |
|---|---|---|
| ... | ... | ... |

## Cây phân loại hướng nghiên cứu
- [Hướng 1]
  - [Nhánh 1.1]
  - [Nhánh 1.2]
- [Hướng 2]
  - [Nhánh 2.1]

## Reference nền móng nên đọc tiếp
| Reference | Vì sao nên đọc |
|---|---|
| ... | ... |
```

---

## Template Mode B — Xu hướng (Trends)

```markdown
# [Tên bài báo] — Xu hướng

## Tóm tắt đóng góp (1 đoạn)
[Đóng góp mới thực sự (delta) so với các công trình trước]

## Vị trí trên bản đồ nghiên cứu
| Khía cạnh | Bài báo này | Các bài trước đó |
|---|---|---|
| Phương pháp | ... | ... |
| Phạm vi áp dụng | ... | ... |
| Kết quả chính | ... | ... |

## (Nếu nhiều bài) Timeline xu hướng
| Năm | Bài báo | Đóng góp chính |
|---|---|---|
| ... | ... | ... |
```

---

## Template Mode C — Tái hiện/Áp dụng (Replicate)

```markdown
# [Tên bài báo] — Bản đặc tả tái hiện

## Giả định & phạm vi áp dụng
[Điều kiện để phương pháp hoạt động đúng như mô tả]

## Thuật toán/Model (từng bước)
1. ...
2. ...

## Chi tiết implementation
| Thành phần | Giá trị/Chi tiết theo bài báo |
|---|---|
| Framework/Tool | ... |
| Hyperparameters | ... |
| Dataset | ... |
| Hardware/Môi trường | ... |

## Số liệu chuẩn để đối chiếu
| Metric | Kết quả tác giả báo cáo |
|---|---|
| ... | ... |

## Checklist thông tin còn thiếu/mơ hồ
- [ ] [Chi tiết còn thiếu 1]
- [ ] [Chi tiết còn thiếu 2]

## Code/Repo công khai
[Link nếu có, hoặc "Không có"]
```

---

## Template Mode D — Ý tưởng mới (New ideas)

```markdown
# [Tên bài báo] — Ý tưởng mới

| Hạn chế | Nguồn | Ý tưởng khắc phục | Độ khả thi |
|---|---|---|---|
| ... | Limitations tác giả tự nêu / Outlier trong Results / Assumption trong Method | ... | Cao/Trung bình/Thấp |
```
