# Sổ Tay Vận Hành AI & Bộ Định Tuyến Vault (`AGENTS.md` — `swim-book`)

> File này kết nối kho sách **Làm Chủ Bơi Sải & Bơi Ếch Hiện Đại (`swim-book`)** với **Antigravity** theo chuẩn **Obsidian AI Orange Book** (Hybrid Wiki + Dual Publishing: **Obsidian Vault + MkDocs Material + GitHub Pages**).

---

## 1. Bản Chất Dự Án & Nguyên Tắc Ngôn Ngữ

- **Mục tiêu:** Bộ sách chuyên khảo và Cơ sở tri thức (*AI-Ready Knowledge Base*) về bơi sải hiện đại (`< 1:30/100m`, tay nhẹ, lực từ thân), sinh lý hô hấp & vận hành Oxy, và bơi ếch hiện đại (*Wave Action*).
- **Ngôn ngữ bắt buộc:** **Song ngữ Tiếng Việt (kèm thuật ngữ Tiếng Anh trong ngoặc đơn)** — giải thích trực quan, ưu tiên hình ảnh và sơ đồ, hạn chế công thức toán phức tạp.
- **Tài liệu quy chuẩn kế thừa:** Tham chiếu thêm [PROJECT.md](PROJECT.md), [STYLE.md](STYLE.md), [AGENT_RULES.md](AGENT_RULES.md) và [QUALITY.md](QUALITY.md) khi viết chương mới.

---

## 2. Phân Tầng Dữ Liệu (Karpathy Wiki Pattern Trong `swim-book`)

| Tầng | Thư mục | Quyền của AI Agent |
| :--- | :--- | :--- |
| **Tầng 1 — Nguồn Thô (*Immutable*)** | `raw/` (và thư viện sách ngoài ổ `D:\2026\HOCTAP\Swiming`) | **BẤT BIẾN (READ-ONLY)** — Tuyệt đối không sửa/xóa tài liệu gốc của người dùng |
| **Tầng 2 — Kho Tri Thức (*Wiki & Chapters*)** | `01-foundation/` → `25-breaststroke/`, `athletes/`, `books/`, `papers/`, `benchmarks/`, `coach-notes/` | **AI biên dịch, cập nhật, liên kết chéo** theo đúng [SCHEMA.md](SCHEMA.md) |
| **Tầng 3 — Mục Lục & Xuất Bản** | `SUMMARY.md`, `Home.md`, `README.md`, `mkdocs.yml`, `images/README.md` | **Luôn đồng bộ ngay** sau mỗi lần thêm chương hoặc hình minh họa mới |

---

## 3. Bộ Định Tuyến Theo Từ Khóa (Keyword Router)

| Ý định / Lệnh của người dùng | Skill / File cần nạp trước | Hành động chuẩn |
| :--- | :--- | :--- |
| "Nạp sách/tài liệu bơi mới", "Biên dịch từ `raw/`", "Mở rộng chương" | `.agents/skills/swim-book-ingest/SKILL.md` + `SCHEMA.md` | Đọc `SUMMARY.md` → biên dịch vào chương → đồng bộ `SUMMARY.md`, `mkdocs.yml`, `Home.md` |
| "Sửa/viết ghi chú Obsidian", "Chỉnh sơ đồ Mermaid" | `.agents/skills/obsidian-markdown-craft/SKILL.md` | Bảo toàn YAML `title`/`aliases`, liên kết tương đối chuẩn cả Obsidian & MkDocs, Mermaid `<br/>` |
| "Kiểm tra link hỏng", "Audit Vault", "Lint" | `.agents/skills/wiki-lint/SKILL.md` | Quét toàn bộ `.md`, kiểm tra 0 broken links, 0 `\n` trong Mermaid, đồng bộ `mkdocs.yml` |
| "Bổ sung hình minh họa PNG" | Đọc `images/README.md` & `<!-- IMAGE_PROMPT: ... -->` | Sinh ảnh 16:9 chuẩn MIT → lưu `.png` vào `images/` → cập nhật `images/README.md` & `README.md` |

---

## 4. Ranh Giới Hành Vi Cứng (Hard Boundaries)

1. **Đọc `SUMMARY.md` trước (`Index-First`):** Luôn đọc [SUMMARY.md](SUMMARY.md) trước khi tìm file để tránh quét thừa và trùng lặp nội dung.
2. **Tương thích kép Obsidian + MkDocs:** Vì `swim-book` xuất bản tự động lên GitHub Pages (`https://gadoi.github.io/boisaiskill/`), các liên kết giữa các chương ưu tiên dùng **liên kết Markdown tương đối** (`[Tên chương](../07-breathing/breathing-mechanics.md)`) để hoạt động hoàn hảo trên cả Obsidian lẫn MkDocs Material.
3. **Mermaid chuẩn `<br/>`:** Mọi xuống dòng trong nhãn node Mermaid bắt buộc dùng `<br/>` (không dùng `\n`).
4. **Git Safety Net & Auto-Deploy:** Sau mỗi đợt cập nhật lớn, commit sạch và push lên `origin/main` (truyền `-c safe.directory="C:/Users/gd/.gemini/antigravity/scratch/swim-book"` trên Windows nếu cần).
