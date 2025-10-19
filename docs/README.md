# Hướng dẫn sử dụng thư mục docs/

## 📁 Cấu trúc thư mục

```
docs/
├── meeting-minutes/    # Biên bản họp nhóm
│   └── meeting-YYYY-MM-DD.md (hoặc .txt, .pdf)
│
└── outputs/           # Kết quả đầu ra, thiết kế, báo cáo
    ├── designs/       # Thiết kế UI/UX, mockup, wireframe
    ├── reports/       # Báo cáo tiến độ, báo cáo tuần
    └── screenshots/   # Screenshots demo, testing
```

## 📝 Meeting Minutes (Biên bản họp)

### Quy tắc đặt tên
- Format: `meeting-YYYY-MM-DD.md` (hoặc .txt, .pdf, .docx)
- Ví dụ: `meeting-2025-10-19.md`

### Nội dung cần có
1. Thông tin cơ bản:
   - Ngày, giờ, địa điểm họp
   - Danh sách thành viên tham dự
   - Người ghi biên bản

2. Nội dung cuộc họp:
   - Mục đích họp
   - Các vấn đề đã thảo luận
   - Quyết định và kết luận
   - Phân công công việc

3. Công việc tiếp theo:
   - Task list với deadline
   - Người phụ trách
   - Buổi họp tiếp theo

## 📊 Outputs (Kết quả đầu ra)

### 1. Designs (Thiết kế)
- File Figma export (.fig, .pdf)
- Wireframes (.png, .jpg)
- Mockups (.png, .jpg, .pdf)
- Style guide, color palette

### 2. Reports (Báo cáo)
- Báo cáo tiến độ tuần
- Báo cáo tổng kết sprint
- Danh sách công việc hoàn thành
- Vấn đề gặp phải và giải pháp

### 3. Screenshots (Ảnh chụp màn hình)
- Demo tính năng
- Testing results
- Bug reports
- UI implementation

## ✅ Checklist khi thêm tài liệu

- [ ] Đặt tên file rõ ràng, có ngày tháng
- [ ] Đưa file vào đúng thư mục
- [ ] Commit với message mô tả rõ ràng
- [ ] Cập nhật danh sách tài liệu nếu cần

## 💡 Mẹo

1. **Sử dụng Markdown (.md)** cho các file text để dễ đọc trên GitLab
2. **Export email thành PDF** nếu có trao đổi qua email quan trọng
3. **Lưu log chat** từ Messenger/Teams nếu có thảo luận quan trọng
4. **Screenshot kết quả họp online** (participant list, recording info)
5. **Đánh version** cho các file thiết kế (v1.0, v1.1, v2.0)

## 📌 Lưu ý quan trọng

- Tất cả minh chứng làm việc nhóm đều lưu trong thư mục này
- Commit thường xuyên để theo dõi lịch sử
- Không upload file quá lớn (>10MB) - nên dùng link thay thế
- Bảo mật thông tin nhạy cảm (password, API key...)
