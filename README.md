# DELF A1 Tout Public (Sujet Démo) · Interactive Worksheet Project

Bộ tài liệu, video dạy học và website worksheet tương tác cho đề thi **DELF A1 Tout Public (Sujet Démo)** của *France Éducation International*, thiết kế thân thiện cho người biết tiếng Anh & tiếng Việt, nhúng sẵn 4 file MP3 chính thức và gắn kết 2 chiều với 2 bộ Quizlet.

---

## 🔗 Live Published Links (GitHub Pages & Quizlet)

| Tài nguyên | Đối tượng | Link truy cập |
| :--- | :--- | :--- |
| **1. Student Worksheet (No Key)** | Học viên làm bài & gửi link `#r=...` cho giáo viên | https://haha258369.github.io/delf-a1-worksheet/ |
| **2. Self-Study Worksheet (With Key)** | Người tự học (đáp án, dịch chi tiết FR–EN/FR–VI & transcript) | https://haha258369.github.io/delf-a1-worksheet/co-dap-an/ |
| **3. Teacher Edition (Unlocked)** | Giáo viên (đáp án, ghi chú **EN / VI / Both**, chấm & thu bài CSV) | https://haha258369.github.io/delf-a1-worksheet/gv/#gv=delf-a1-gv |
| **4. Quizlet · Pháp – Anh (76 thẻ)** | Từ lẻ (Pinhok), chia động từ & Back-Drilling (FR–EN) | https://quizlet.com/vn/1241216617/delf-a1-tout-public-sujet-demo-fren-vocab-verbs-back-drilling-flash-cards/ |
| **5. Quizlet · Pháp – Việt (76 thẻ)** | Từ lẻ (Pinhok), chia động từ & Back-Drilling (FR–VI) | https://quizlet.com/vn/1241217730/delf-a1-tout-public-sujet-demo-frvi-tu-vung-chia-dong-tu-back-drilling-flash-cards/ |

> **Teacher Key (nhập trực tiếp trên thanh đỏ ở `/gv/`):** `delf-a1-gv`

---

## 🎧 Audio Chính Thức (Đã nhúng trực tiếp)
Tất cả 4 file MP3 chính thức từ [France Éducation International](https://www.france-education-international.fr/diplome/delf-tout-public/niveau-a1/exemples-sujets) đã được tải về và nhúng trực tiếp vào trình phát `<audio controls>` trong từng bài nghe (`audio/ex1.mp3` → `audio/ex4.mp3`).

---

## 📁 Cấu trúc thư mục
- `index.html` — Bản **Student** (đã mã hóa đáp án, có nút *Send to Teacher* tạo link `#r=...` + QR Code).
- `co-dap-an/index.html` — Bản **Self-Study** (mở sẵn đáp án, dịch chi tiết & transcript).
- `gv/index.html` — Bản **Teacher** (mở khóa bằng `delf-a1-gv`, nút chọn ngôn ngữ **🌐 FR+EN+VI / FR+EN / FR+VI**, thu bài `#r=` và xuất **CSV**).
- `audio/` — 4 file MP3 chính thức của đề thi.
- `video/` — Video dạy học YouTube + phụ đề `.srt` (`subtitles_en_fr.srt`, `subtitles_vi_fr.srt`) + `YOUTUBE-DESCRIPTION.md`.
- `DELF-A1-Teaching-Guide-VI.md` — Tài liệu giải thích từng câu, từ vựng và ngữ pháp bằng tiếng Việt.
- `editorial-poster-delf-a1.jpg` — Poster nghệ thuật tỷ lệ 3:4.
- `INSTRUCTION.md` & `1-input/` — Hướng dẫn & thư mục đầu vào chuẩn để dùng lại với skill `french-exam-worksheet`.
