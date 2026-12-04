---
name: obsidian-markdown-craft
description: >-
  Preserve dual Obsidian + MkDocs Material Markdown syntax in swim-book
  (YAML title/aliases, relative Markdown links, Obsidian callouts, Mermaid <br/>,
  and bilingual Vietnamese (English) headings).
---

# Obsidian + MkDocs Markdown Craft (`swim-book`)

Khi tạo hoặc chỉnh sửa bất kỳ file `.md` nào trong `swim-book`, tuân thủ nghiêm các quy tắc kép cho cả **Obsidian** và **MkDocs Material**:

1. **YAML Frontmatter:** Luôn giữ/thêm `title: "Tiếng Việt (English)"` và `aliases:` để Obsidian hiển thị đẹp trên Quick Switcher & Graph View.
2. **Liên kết tương đối (Dual Compatibility):** Ưu tiên `[Tên hiển thị](../thu-muc/file.md)` thay vì `[[wikilink]]` thuần để đảm bảo `mkdocs build` trên GitHub Actions không bao giờ gãy link.
3. **Mermaid Diagrams:** Dùng `<br/>` cho mọi dấu xuống dòng trong nhãn node (cấm dùng `\n`), luôn bọc nhãn có ngoặc `()` hoặc ký tự đặc biệt trong dấu ngoặc kép `"..."`.
4. **Ngôn ngữ & Trực quan:** Chuẩn song ngữ **Tiếng Việt (kèm thuật ngữ Tiếng Anh trong ngoặc)**, giảm tối đa công thức toán rườm rà, ưu tiên trực quan hóa và hướng dẫn thực chiến.
