---
name: swim-book-ingest
description: >-
  Ingest new swimming books, articles, or raw training notes from raw/ or
  D:\2026\HOCTAP\Swiming into swim-book chapters, preserving bilingual
  Tiếng Việt (Tiếng Anh) style and syncing SUMMARY.md, mkdocs.yml, and Home.md.
---

# Quy Trình Nạp & Biên Dịch Tri Thức Bơi Lội (`swim-book-ingest`)

1. **Đọc bản đồ trước (`Index-First`):** Đọc `SCHEMA.md` và `SUMMARY.md` để biết chính xác vị trí chương phù hợp, tránh trùng lặp.
2. **Đọc nguồn thô bất biến:** Đọc tài liệu trong `raw/` (hoặc đường dẫn sách trên ổ `D:\2026\HOCTAP\Swiming`) — tuyệt đối không sửa/xóa file gốc.
3. **Biên dịch theo chuẩn `swim-book`:**
   - Viết theo văn phong dễ hiểu, chuẩn song ngữ **Tiếng Việt (Tiếng Anh)**, hạn chế công thức toán phức tạp.
   - Đủ YAML `title` + `aliases`, có sơ đồ Mermaid (`<br/>`), có hướng dẫn thực hành dưới nước và vị trí `<!-- IMAGE_PROMPT: ... -->` nếu cần minh họa.
4. **Đồng bộ 3 đầu mối:** Cập nhật `SUMMARY.md`, `mkdocs.yml` (mục `nav:`), và `Home.md` / `books/swimming-and-breathing-library.md` (nếu là sách mới).
5. **Kiểm toán & Push GitHub:** Chạy kiểm tra 0 broken links rồi commit & push lên `origin/main` để tự động cập nhật web `https://gadoi.github.io/boisaiskill/`.
