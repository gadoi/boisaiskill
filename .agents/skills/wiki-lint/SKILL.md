---
name: wiki-lint
description: >-
  Audit swim-book for broken internal links, Mermaid \n bugs, missing YAML
  title/aliases, and mkdocs.yml nav mismatches.
---

# Quy Trình Kiểm Toán Vault (`wiki-lint` — `swim-book`)

Kiểm tra nhanh 4 hạng mục bằng script PowerShell/Python:
1. **Broken internal `.md` links:** Quét toàn bộ liên kết `[...](...md)` đảm bảo `BROKEN_LINKS = 0`.
2. **Mermaid `<br/>` check:** Đảm bảo không có ký tự `\n` nằm trong khối ` ```mermaid ... ``` `.
3. **YAML `title` & `aliases`:** Kiểm tra các chương trong `01` → `25` đều có frontmatter tiếng Việt.
4. **MkDocs `nav:` sync:** Đảm bảo mọi đường dẫn file trong `mkdocs.yml` đều tồn tại thực tế trên đĩa.
