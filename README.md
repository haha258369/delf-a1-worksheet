# DELF A1 Tout Public (Sujet Démo) · Interactive Worksheet Project

Bộ tài liệu và website worksheet tương tác cho đề thi **DELF A1 Tout Public (Sujet Démo)** của *France Éducation International*, thiết kế thân thiện cho người biết tiếng Anh và kèm tài liệu giải thích chi tiết bằng tiếng Việt để quay video dạy học.

---

## 🔗 Live Published Links (GitHub Pages)

| Phiên bản | Đối tượng | Link truy cập |
| :--- | :--- | :--- |
| **1. Student (No Key)** | Học viên làm bài & gửi link `#r=...` cho giáo viên | https://haha258369.github.io/delf-a1-worksheet/ |
| **2. Self-Study (With Key)** | Người tự học (có sẵn đáp án, gợi ý & transcript) | https://haha258369.github.io/delf-a1-worksheet/co-dap-an/ |
| **3. Teacher Edition (Unlocked)** | Giáo viên (đáp án, ghi chú dạy học EN/VI, chấm & thu bài CSV) | https://haha258369.github.io/delf-a1-worksheet/gv/#gv=cmWzK0YKR46SSBg0Htmn_iCFlvXLNtin1CeLL7hcpck |

> **Teacher Key (nếu mở `gv/` chưa có `#gv=`):** `cmWzK0YKR46SSBg0Htmn_iCFlvXLNtin1CeLL7hcpck`

---

## 🎧 Nguồn Audio Chính Thức
Website không dùng giọng đọc máy của trình duyệt, mà dẫn trực tiếp tới trang tài liệu chính thức của **France Éducation International**:
- **Trang tải Audio MP3 & Đề gốc:** https://www.france-education-international.fr/diplome/delf-tout-public/niveau-a1/exemples-sujets
- *(Tùy chọn offline)*: Nếu bạn tải các file MP3 chính thức về và đặt vào thư mục `audio/` với tên `ex1.mp3`, `ex2.mp3`, `ex3.mp3`, `ex4.mp3`, trình phát `<audio>` trên worksheet sẽ tự động nhận và phát trực tiếp.

---

## 📁 Cấu trúc thư mục
- `index.html` — Bản **Student** (đã mã hóa đáp án, có nút *Send to Teacher* tạo link `#r=...` + QR Code).
- `co-dap-an/index.html` — Bản **Self-Study** (mở sẵn đáp án & transcript để tự đối chiếu).
- `gv/index.html` — Bản **Teacher** (mở khóa bằng `#gv=...`, xem ghi chú giảng dạy tiếng Việt, dán hàng loạt link `#r=...` của học viên để chấm tự động và xuất file **CSV**).
- `DELF-A1-Teaching-Guide-VI.md` — Tài liệu giải thích từng câu, từ vựng và ngữ pháp bằng tiếng Việt phục vụ quay video dạy học.
- `editorial-poster-delf-a1.jpg` — Poster nghệ thuật tỷ lệ 3:4 (ảnh chụp giờ vàng Paris phía trên + minh họa hình học risograph phía dưới).
- `delf-dalf-a1-tp-candidat-coll-sujet-demo.pdf` — Đề thi gốc PDF từ France Éducation International.
- `fonts.css` & `img/` — Font chữ và hình ảnh minh họa của worksheet.
