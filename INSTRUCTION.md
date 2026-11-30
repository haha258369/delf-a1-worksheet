# Hướng Dẫn Chuẩn Bị Input & Gọi Skill `french-exam-worksheet`

Tài liệu này hướng dẫn bạn cách tổ chức thư mục chuẩn để lần sau chỉ cần **thả đề mới vào `1-input/`** và gọi skill **`french-exam-worksheet`** là hệ thống tự động chia subagent làm trọn gói từ A–Z và đẩy lên GitHub Pages.

---

## 1. Cây thư mục chuẩn của một Project đề thi

```text
<ten-project-moi>/
├── 1-input/                                  ← BẠN CHỈ CẦN ĐƯA FILE VÀO ĐÂY
│   ├── exam.pdf                              ← File PDF đề thi (bắt buộc)
│   ├── audio-links.txt                       ← Link trang web chính thức chứa audio / MP3 (bắt buộc)
│   ├── poster-ref.jpg                        ← (Tùy chọn) Ảnh mẫu Image 2 cho poster 3:4
│   └── audio/                                ← (Tùy chọn) Thả sẵn ex1.mp3, ex2.mp3... nếu muốn nghe offline
│
├── INSTRUCTION.md                            ← File hướng dẫn này
├── README.md                                 ← Tự động tạo: chứa đủ 3 link Student / Self-Study / Teacher
├── <Exam>-Teaching-Guide-VI.md               ← Tự động tạo: kịch bản giải thích từng câu, từ vựng, ngữ pháp
├── editorial-poster.jpg                      ← Tự động tạo: poster nghệ thuật 3:4
├── fonts.css                                 ← Font chữ offline
├── img/                                      ← Ảnh bìa, 3 banner & hình cắt từ PDF
│
├── index.html                                ← Bản 1: STUDENT (không đáp án, có nút gửi bài #r=)
├── co-dap-an/
│   └── index.html                            ← Bản 2: SELF-STUDY (có sẵn đáp án & transcript)
└── gv/
    └── index.html                            ← Bản 3: TEACHER (khóa AES-GCM, thu bài #r=, chấm điểm, xuất CSV)
```

---

## 2. Quy trình 2 bước cho các đề sau

### Bước 1: Chuẩn bị thư mục `1-input/`
1. Tạo thư mục mới (ví dụ `DELF-A2-Demo/`) và tạo thư mục con `1-input/`.
2. Chép vào `1-input/`:
   - File PDF đề thi (ví dụ `delf-a2-sujet-demo.pdf`).
   - File `audio-links.txt` ghi đường link trang nguồn chính thức (ví dụ `https://www.france-education-international.fr/diplome/delf-tout-public/niveau-a2/exemples-sujets`).
   - *(Nếu có)* ảnh tham khảo `poster-ref.jpg` và các file `.mp3` trong `1-input/audio/`.

### Bước 2: Gọi skill
Mở workspace tại thư mục project mới và nhắn cho AI:
> **"Dùng skill `french-exam-worksheet` xử lý `1-input/` và publish lên GitHub repo `<ten-repo>`."**

Hệ thống sẽ tự động chia 4 subagent chạy song song:
1. **Extractor Subagent:** Đọc PDF, trích xuất câu hỏi & cắt hình sơ đồ/tranh vào `img/`.
2. **Illustrator Subagent:** Vẽ ảnh bìa, 3 banner & poster 3:4 riêng biệt.
3. **Teaching Guide Subagent:** Viết file `.md` giải thích từng câu, từ vựng & ngữ pháp bằng tiếng Việt để quay video.
4. **Builder & Publisher Subagent:** Tạo đủ 3 bản `index.html`, `co-dap-an/index.html`, `gv/index.html` (mã hóa AES-GCM, không dùng TTS trình duyệt, dẫn link audio chuẩn), tạo `README.md`, push GitHub và bật GitHub Pages.
