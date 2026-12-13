# FoIS — Fundamentals of Information Security

Web luyện trắc nghiệm môn **Cơ sở An toàn Thông tin**, giao diện terminal xanh lá. Chạy thẳng trên trình duyệt, không cần đăng ký hay cài đặt.

**Made by [icyr4zo](https://github.com/icyr4zo)**

---

## Tính năng

- **5 chương + Tổng hợp:** ôn theo từng chương hoặc trộn cả bộ.
- **Chọn câu từ danh sách:** mở tab **Chọn câu**, bấm một câu để làm từ câu đó đến hết (có ô tìm kiếm theo từ khóa).
  - Trộn câu **TẮT**: làm đúng thứ tự, bắt đầu từ câu đã chọn.
  - Trộn câu **BẬT**: câu đã chọn đứng đầu, các câu còn lại được trộn.
  - Chọn từ danh sách thì bỏ qua giới hạn 20/40/60 câu.
- **Bài đang làm:** lưới số câu tô màu đúng / sai / chưa có đáp án để nhảy nhanh giữa các câu.
- **Câu làm sai:** tự lưu, làm đúng thì tự rời khỏi danh sách (lưu bằng LocalStorage trên trình duyệt, không đồng bộ giữa các thiết bị).
- **Phím tắt:** `1–4` hoặc `A–D` để chọn đáp án, `←` `→` để chuyển câu.
- **Điện thoại:** danh sách câu mở dạng ngăn kéo từ dưới lên.

## Về dữ liệu câu hỏi

Dữ liệu nằm trong `questions.json` (trích từ tài liệu PDF ôn tập AWS301). App xử lý một số điểm đặc biệt của file này:

| Vấn đề trong dữ liệu | Cách app xử lý |
|---|---|
| Có câu `answer = null` (tài liệu gốc không đánh dấu đáp án) | Không đoán đáp án. Câu hiện nhãn **Chưa có đáp án**, bạn vẫn chọn được nhưng không tính đúng/sai và không vào danh sách câu sai. Có công tắc **Ẩn câu chưa có đáp án**. |
| Nhiều câu bị lặp lại | Công tắc **Gộp câu trùng** (mặc định bật) chỉ giữ một bản cho mỗi câu giống hệt về đề và đáp án. |
| Các bản trùng đánh dấu đáp án khác nhau | Lấy đáp án được đánh dấu nhiều nhất; nếu hòa thì không chấm. Cả hai trường hợp đều hiện nhãn **Nguồn không thống nhất**. |
| Đề bắt đầu bằng "Câu 34." hoặc "34." (số thứ tự trong PDF) | Ẩn phần số khi hiển thị. |

Muốn sửa hoặc bổ sung câu hỏi, chỉ cần chỉnh `questions.json` (giữ nguyên cấu trúc `chapters → questions → options`), không phải đụng vào `index.html`.

## Triển khai lên GitHub Pages

1. Tạo repo mới trên GitHub (ví dụ `FoIS`), để **Public**.
2. Bấm **Add file → Upload files**, kéo 3 file vào rồi **Commit changes**:
   - `index.html`
   - `questions.json`
   - `README.md`
3. Vào **Settings → Pages**. Ở mục **Build and deployment**, chọn **Source: Deploy from a branch**, **Branch: `main`**, thư mục **`/ (root)`**, rồi **Save**.
4. Đợi 1–2 phút (xem tiến trình ở tab **Actions**). Trang sẽ có địa chỉ dạng:

   `https://<tên-tài-khoản>.github.io/<tên-repo>/`

Mỗi lần commit mới vào `main`, Pages tự build lại. Nếu vẫn thấy bản cũ, nhấn **Ctrl+F5** để bỏ cache trình duyệt.

### Chạy thử trên máy

Mở `index.html` trực tiếp bằng trình duyệt sẽ **không** đọc được `questions.json`. Hãy chạy một máy chủ cục bộ trong thư mục chứa file:

```bash
python -m http.server 8000
```

rồi mở `http://localhost:8000`.

## Công nghệ

HTML, CSS và JavaScript thuần (không thư viện), dữ liệu bằng JSON, lưu câu sai bằng LocalStorage, triển khai bằng GitHub Pages. Font: Be Vietnam Pro và JetBrains Mono (Google Fonts).
