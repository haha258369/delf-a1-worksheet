# DELF A1 Tout Public (Sujet Démo) · Interactive Worksheet Project

Bộ tài liệu và website worksheet tương tác cho đề thi **DELF A1 Tout Public (Sujet Démo)** của *France Éducation International*, thiết kế thân thiện cho người biết tiếng Anh, nhúng sẵn 4 file MP3 chính thức và kèm chế độ giáo viên song ngữ **EN / VI**.

---

## 🔗 Live Published Links (GitHub Pages)

| Phiên bản | Đối tượng | Link truy cập |
| :--- | :--- | :--- |
| **1. Student (No Key)** | Học viên làm bài & gửi link `#r=...` cho giáo viên | https://haha258369.github.io/delf-a1-worksheet/ |
| **2. Self-Study (With Key)** | Người tự học (có sẵn đáp án, gợi ý & transcript) | https://haha258369.github.io/delf-a1-worksheet/co-dap-an/ |
| **3. Teacher Edition (Unlocked)** | Giáo viên (đáp án, ghi chú **EN / VI / Both**, chấm & thu bài CSV) | https://haha258369.github.io/delf-a1-worksheet/gv/#gv=delf-a1-gv |

> **Teacher Key (nhập trực tiếp trên thanh đỏ ở `/gv/`):** `delf-a1-gv`

---

## 🎧 Audio Chính Thức (Đã nhúng trực tiếp)
Tất cả 4 file MP3 chính thức từ [France Éducation International](https://www.france-education-international.fr/diplome/delf-tout-public/niveau-a1/exemples-sujets) đã được tải về và nhúng trực tiếp vào trình phát `<audio controls>` trong từng bài nghe:
- `audio/ex1.mp3` — Exercice 1 (Message de Solange)
- `audio/ex2.mp3` — Exercice 2 (Annonce à l'aéroport · Vol AF335)
- `audio/ex3.mp3` — Exercice 3 (Programme de la journée · Nysol)
- `audio/ex4.mp3` — Exercice 4 (5 situations · Images A–F)

---

## 📁 Cấu trúc thư mục
- `index.html` — Bản **Student** (đã mã hóa đáp án, có nút *Send to Teacher* tạo link `#r=...` + QR Code).
- `co-dap-an/index.html` — Bản **Self-Study** (mở sẵn đáp án & transcript để tự đối chiếu).
- `gv/index.html` — Bản **Teacher** (mở khóa bằng `delf-a1-gv`, nút chọn ngôn ngữ hướng dẫn **🌐 Guide: EN+VI / EN / VI**, dán hàng loạt link `#r=...` để chấm tự động và xuất file **CSV**).
- `audio/` — 4 file MP3 chính thức của đề thi.
- `DELF-A1-Teaching-Guide-VI.md` — Tài liệu giải thích từng câu, từ vựng và ngữ pháp bằng tiếng Việt phục vụ quay video dạy học.
- `editorial-poster-delf-a1.jpg` — Poster nghệ thuật tỷ lệ 3:4.
- `INSTRUCTION.md` & `1-input/` — Hướng dẫn & thư mục đầu vào chuẩn để dùng lại với skill `french-exam-worksheet`.
