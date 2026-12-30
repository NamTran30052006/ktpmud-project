# Checklist Tự Kiểm Hồ Sơ Dự Án (Mức Đạt) — Nhóm 18 (`173820_n18`)

> Nộp kèm bản cuối trên MS Teams & Google Drive (hạn `23:59` thứ Ba `05/01/2027`). Mọi hạng mục đã kiểm tra thực tế trên phiên bản nộp cuối.

| STT | Hạng mục kiểm tra (Mức Đạt) | Trạng thái | Ghi chú kiểm chứng thực tế |
|:---:|---|:---:|---|
| 1 | **Đủ 5 loại tài liệu đúng tên & định dạng** (`173820_N18_<loại>.<đuôi>`) và **cùng một phiên bản** trên MS Teams & Google Drive | ✅ Đạt | Đã nộp đủ đồng bộ trên Drive & Teams: `bao_cao_danh_gia_cuoi_ky.pdf`, `HDSD.docx/.pdf`, `Poster.pdf` (A4), `report.docx/.pdf`, `slide.pptx/.pdf` và `videodemo.mp4`. |
| 2 | **`PHAN_BIEN.md` (3 câu), `AI_USAGE.md`, `submission.json`** đúng vị trí gốc thư mục submission trên GitHub | ✅ Đạt | Đã đủ ở `submissions/ghep_san_cau_long_173820_n18/`, dùng mã `173820_n18_tv1`, `173820_n18_tv2` và đạt `validate_submission.py`. |
| 3 | **Không lộ secret / PII** trên repo công khai (không MSSV, email SIS, mật khẩu thật, API key/token) | ✅ Đạt | Đã loại bỏ toàn bộ MSSV/email thật; dữ liệu khảo sát dùng 2 file CSV ẩn danh; `.gitignore` loại `.env` và `badminton.db`. |
| 4 | **Demo kiểm chứng được & Tài khoản demo từng vai trò** (`thao`/`123456`, `host_hung`/`123456`, `admin`/`admin123`) | ✅ Đạt | Đã mở thử Netlify & Render (`HTTP 200 OK`), đăng nhập thử thành công; có hướng dẫn chạy local 1 lệnh và video demo dự phòng. |
| 5 | **README có lệnh cài, chạy, test một lệnh** và **ghi rõ tag `v1.0` / commit hash** trong báo cáo đánh giá cuối kỳ | ✅ Đạt | `README.md` đã đủ lệnh cài/chạy/test; báo cáo đánh giá cuối kỳ ghi rõ link PR #64 và commit hash dùng để chấm (gắn tag `v1.0` ở commit cuối). |
| 6 | **Link `draw.io` chứa toàn bộ sơ đồ** (tab đánh số `1.`, `2.`, ..., quyền xem công khai), đặt ở cuối Tài liệu tham khảo & `README.md` | ✅ Đạt | Đã tạo `report/so_do_he_thong.drawio` (7 tab `1.`–`7.` khớp báo cáo), kiểm tra mở ở cửa sổ ẩn danh và gắn link trong Report & `README.md`. |
| 7 | **Bảng truy vết rút gọn** trong Report (`Mã yêu cầu → Màn hình/API → Kiểm thử → Trạng thái thật`) | ✅ Đạt | Đã bổ sung đầy đủ trong `173820_N18_report.docx/.pdf` (trang 23–26) và chi tiết 6 chuỗi trong `report/RTM.md`. |
| 8 | **Ảnh chụp minh chứng khớp bản demo thật**; số liệu kiểm thử & khảo sát (`n=15`, `n=18`) **khớp nhau** giữa Report, Slide, Poster | ✅ Đạt | Khớp thống nhất giữa Report, Slide, Poster: `58/58` test PASS (`26` unit + `32` integration, `29/12/2026`), khảo sát `n=15`, `n=18`, điểm `4,28/5`. |
| 9 | **Mục Giới hạn và lỗi đã biết** (mức ảnh hưởng, cách tránh tạm thời & Out of scope) | ✅ Đạt | Đã trình bày rõ ở `README.md` (Mục 2), `src/README.md` (Mục 8) và Report (Chương V.2). |
| 10 | **`AI_USAGE.md` cập nhật đầy đủ** (công cụ, nhiệm vụ, cách kiểm chứng & 2–3 lỗi AI đã xử lý) | ✅ Đạt | Đã khai báo chi tiết 3 dòng công cụ (Claude, Gemini, Antigravity) và 3 lỗi AI thực tế đã phát hiện, chỉnh sửa. |
