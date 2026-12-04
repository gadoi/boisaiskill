# Hiến Pháp Chuẩn Hóa Tri Thức (`SCHEMA.md` — `swim-book`)

> Quy chuẩn ngắn gọn giúp **Antigravity** duy trì chất lượng đồng nhất trên toàn bộ 88+ file Markdown của `swim-book` cho cả **Obsidian** và **MkDocs Material**.

---

## 1. Quy Ước Đặt Tên File (Naming Conventions)
- Chữ thường không dấu, nối bằng dấu gạch ngang (`kebab-case`): `ten-chuong-chuyen-sau.md`.
- Ảnh minh họa trong `images/`: `<ma-chuong>-<slug>.png` (tỷ lệ `16:9`, chuẩn đồ họa cơ sinh học MIT).

## 2. Khung YAML Frontmatter Chuẩn
Mọi chương và tài liệu tri thức đều có tối thiểu `title` và `aliases` bằng tiếng Việt để tìm kiếm tức thì trên Obsidian (`Ctrl + O`) và hiển thị đẹp trên MkDocs:

```yaml
---
title: "Tên Chương Tiếng Việt (English Title)"
aliases:
  - "Tên gọi ngắn tiếng Việt"
  - "English Alias"
tags:
  - freestyle # freestyle | breathing | breaststroke | drills | dryland | ai-analysis
---
```

## 3. Quy Tắc Liên Kết & Sơ Đồ
- **Liên kết nội bộ:** Dùng liên kết Markdown tương đối (`[Tên hiển thị](../thu-muc/ten-file.md)`) để chạy mượt trên cả **Obsidian Graph View** lẫn **MkDocs Material**.
- **Sơ đồ Mermaid:** Luôn đặt nhãn chứa dấu ngoặc/ký tự đặc biệt trong dấu `"..."` và dùng `<br/>` để xuống dòng (tuyệt đối không dùng `\n`).
- **Hình ảnh minh họa:** Mỗi vị trí ảnh đi kèm chú thích `<!-- IMAGE_PROMPT: ... -->` ngay phía dưới nếu ảnh chưa được sinh.

## 4. Quy Tắc Đồng Bộ Mục Lục (Index Sync)
Khi thêm bất kỳ file `.md` mới nào vào `swim-book`, bắt buộc đồng bộ cùng lúc 3 nơi:
1. [SUMMARY.md](SUMMARY.md) (Mục lục tổng)
2. [mkdocs.yml](mkdocs.yml) (Thanh điều hướng Web Material)
3. [Home.md](Home.md) (Nếu là chương lớn mới)
