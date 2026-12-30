# Badminton Connect — ghep_san_cau_long_173820_n18

> Nền tảng web kết nối và ghép nhóm người chơi cầu lông vãng lai theo khu vực, trình độ và khung giờ tại Hà Nội, tích hợp bản đồ trực quan và cơ chế chống đặt trùng chỗ (anti-overbooking).

## 1. Giới thiệu sản phẩm

- **Bài toán / người dùng đích:**
  Việc tìm kèo đánh cầu lông vãng lai tại Hà Nội hiện chủ yếu thực hiện thủ công trên các hội nhóm mạng xã hội, dễ trôi bài, thiếu bộ lọc theo khu vực/trình độ/khung giờ và thiếu cơ chế kiểm soát uy tín khi hủy kèo sát giờ. Hệ thống phục vụ 3 nhóm người dùng:
  - **Người chơi vãng lai (`Player`):** Tìm kèo phù hợp khu vực, thời gian, trình độ, chi phí minh bạch và đăng ký giữ chỗ nhanh.
  - **Chủ nhóm / Chủ sân (`Host`):** Đăng ca tuyển người, kiểm tra uy tín người xin ghép, duyệt/từ chối yêu cầu và quản lý chỗ trống.
  - **Quản trị viên (`Admin`):** Xác thực tài khoản chủ sân, xử lý báo cáo vi phạm, khóa/mở khóa tài khoản vi phạm và theo dõi thống kê hệ thống.
- **Tính năng chính của MVP:**
  1. **Tìm kiếm & lọc kèo đa tiêu chí:** Lọc theo quận/huyện Hà Nội, ngày chơi, khung giờ, dải trình độ (`Newbie` đến `Giỏi`), mức giá tối đa và tìm từ khóa không phân biệt dấu.
  2. **Bản đồ tương tác Hà Nội:** Hiển thị vị trí các cụm sân qua Leaflet + OpenStreetMap, hỗ trợ định vị người dùng và chọn ghim sân trực tiếp.
  3. **Ghép sân & chống đặt trùng chỗ (Anti-Overbooking):** Áp dụng câu lệnh `UPDATE ... WHERE slot_trong >= n` nguyên tử ở tầng CSDL kết hợp chỉ mục duy nhất `uq_booking_active` chống gửi trùng.
  4. **Đánh giá chéo & điểm uy tín:** Chỉ mở khóa sau khi trận kết thúc, tự động tính điểm trung bình và gắn nhãn `"Uy tín"` hoặc cảnh báo `"Tài khoản thường xuyên bùng kèo"`.
  5. **Bảo vệ riêng tư liên hệ & quản trị:** Ẩn email/số điện thoại công khai, chỉ hiển thị số điện thoại hai chiều khi yêu cầu ghép sân được duyệt; hỗ trợ báo cáo vi phạm và kiểm duyệt của Admin.
- **Link triển khai trực tuyến & tài khoản demo (Synthetic):**
  - **Frontend Web (Netlify):** [https://eclectic-eclair-a19237.netlify.app/](https://eclectic-eclair-a19237.netlify.app/)
  - **Backend API (Render):** [https://badminton-backend-xlwc.onrender.com](https://badminton-backend-xlwc.onrender.com) (Swagger UI tại `/docs`, kiểm tra trạng thái tại `/api/health`)
  - **Tài khoản demo (dữ liệu mô phỏng trong `src/seed.py`):**
    - **Người chơi (`Player`):** tên đăng nhập `thao` · mật khẩu `123456` (các tài khoản khác: `nam`, `minh`, `linh`, `quang` / `123456`)
    - **Chủ sân / Chủ nhóm (`Host` đã xác thực):** tên đăng nhập `host_hung` · mật khẩu `123456` (ngoài ra có `host_lan` / `123456`)
    - **Quản trị viên (`Admin` — chỉ dùng kiểm thử nội bộ):** tên đăng nhập `admin` · mật khẩu `admin123` (có thể đổi qua biến môi trường `ADMIN_PASSWORD`)
- **Video demo, khảo sát & review chéo:**
  - **Video demo:** https://drive.google.com/file/d/1J8UrcekKstFIWGVTMO7pyw9YkWajr-IR/view?usp=sharing
  - **Khảo sát người dùng:** Form điền khảo sát nhu cầu ([Google Form](https://docs.google.com/forms/d/1eJXDNfF8YoB7Qq-RRGCxwijYEdgu2YAbLdOJmZ13IWQ/viewform)) · Báo cáo tổng hợp & dữ liệu ẩn danh (Khảo sát nhu cầu `n = 15` & Khảo sát trải nghiệm `n = 18`): [`report/SURVEY_REPORT.md`](report/SURVEY_REPORT.md), [`report/survey_nhu_cau_anonymized.csv`](report/survey_nhu_cau_anonymized.csv), [`report/survey_trai_nghiem_anonymized.csv`](report/survey_trai_nghiem_anonymized.csv).
  - **Review chéo theo phân công (Nhóm 11 — `dat_lich_nha_khoa_173820_n11`):** [`report/ReviewCheo_N11.md`](report/ReviewCheo_N11.md) *(ngoài ra có bản tham khảo đã review trước đó cho Nhóm 24 tại [`report/PEER_REVIEW_N24.md`](report/PEER_REVIEW_N24.md))*.
  - **Sơ đồ hệ thống (`draw.io` nhiều tab):** Tệp nguồn [`report/so_do_he_thong.drawio`](report/so_do_he_thong.drawio) (7 tab đánh số `1.`–`7.` khớp báo cáo) · [Mở sơ đồ công khai trên diagrams.net](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=classic&highlight=0000ff&edit=_blank&layers=1&nav=1&dark=auto#R7V1rd9o4E%2F41nNP9sDm%2BYz4SkrTdtkm20G33%2FcIxtgFvjE3BpEl%2F%2FSvJkizL4mYwNiLdS%2FFNBul5RjOjmVFL781exkHot%2FTbltJtaQr8V%2B95gTNZODNwEDkzcPGmpWnqFTjst3pWq6vCu3pGq6O2btXW9XWro4Mz82mrp7e6WgQ%2Bu%2BhCt9U15%2FBoiu%2FrdlzYJnzW1qMJaBUcBl76grHx03K9%2Fu8vX5Z%2FBu%2Btv8xP8QrewX418gVnL%2B8Xznz6Jfb8EJzxXtImNKtjpI16r%2Fhbt3UlPTNZkBep2Yl%2B8Jv8PHLbKvD8Ze7GJI7DJJjnT7pxFPlukjvnLBbxr%2Fxt4zjMv3XuTPzCib7rhMWz3wMvmeKzhqJkFz74wWSKX90x8YWZQ27GJ5ZTx4t%2FMaeKHUm6cxHHydrLWZ%2F3%2FDBkBgy%2Fp6Xd7f8s%2FZkLP0oOby5Rh%2BEoLLaJX7NMXkn%2FJv4LuHY9TWYhOKGCj%2BM4Svr4Bnqc4kK1wLETBpMIHLigVX8BTqRtPjvhCreZskIhrFAIK%2Btjrx8gK2ztHnzuEVYYj%2FDoA2GF3QOH94gV2v173Ly%2FAF%2BV%2BRWb%2B4Qhhh%2FP%2FGTxCo6nDE50M233VwYqg3Q5fo1BoIS5Qy47GNIT2vKu4wTuwUNVZkQRKncY0kW8ijzfw8P3axokfn%2FuuPDqLyAluNEOwrAXh%2FECPavrI0MzNTzqzPkx%2BgPOL5NF%2FOQzVzRfNwxlC250%2BC%2BD4DgEQcvqNLQLNtePNgiiJobjsYWGiWSEE52gBPk3gJwIRuw3lEBGjHRXKTmWSCtwOFLFLgextA%2FGphPDCtUGE7bFhZRVhpXOwMpU8rNo1w2qqVA0qdWz47c4%2BoFIt3TY7W0Cl5UBliUA1QDBQAnD2aRoTIOhREVngb2c2Rx%2BUFRzVBD16E1WEE6WAEzrlvuRvITN3x6wXJz4Biu8VpuwicuLVwvVbRdHFQAq2Q8Y2XiTTeBJHTnibnb3OQKfkAeZHXhcqF3AaCp3lMnDhyZcg%2BQHvvTLx0b%2F0dtBPzCV4%2BC9uFes0zmLiJwVOMFAqOegLP3SS4DnfYXUNoasMKyf72By3x46I1LbbGTlmUQyoY62j6%2B%2BTGysXVHlWnpBsB5eg%2FvAweNzM8hkRBzcJEg%2FksLNqCuV1MlPURvkMMCVIT0i0hvIAH07aO6dkdvaL5OP2hpE5N25%2FYC3pJbGye4ioUI17xtevVXczy5MFmsd70RR2Xc5I7zSG57VP7Rl4SvA8o1TTmK7KynRNHqZ%2FJibdtTtFXMdOgJsWntC7dgwHl0zParyF8FPkqJsETlPobXQaMI1rh9C7iK1G0FuTld66PPQmSjrgsYrm4EmQHrSQHxw5bLYwOp21AyIndEjvRpropt2AeVw%2FhOhaM4muS0n0aeX6en2Ot79XrLMNe13zUzpP%2BXcf4mXyR21c1slxc%2Fxt5VXys%2FO3Saqpq%2FL721L1nJmveV5PpgGcsUc5gVBYLm8I6xvgclMPcbk1UlNXZXW5qTK53G6ATk1WVxPcf8TuBvY41MTdbMU1KBIdNN2zWtd0uf8mSB9BzrugORSvfWLPcFNGS1eb6W1TZfW2qTJ52%2FrUveZQiuO5GGro6byenqZBau3XItezqb8hrG6Ak009xMmmNtPJpsrqZFNlcrLdM6GmnJ69Xi%2Fny6dSSndbrF7fEHI3wLGmHuJYU5vpWFNldaxVPmHXHdHWgxb1U4Cpfn032%2BxBF0dG1kRus3mBbeXn7bNztEk6nWsyOdrokvgNTA%2F5SV3pcKULhsBAQxuGtb6iw4K%2FLqAGeHp7I0NgeCnQAMebdojjrZETvCar402TyfH2ntrkAeIDUsNhkFsuc6HoVm%2FwnN4AH5t2iI9Na6aPTZPVx6bJ5GMbTH24JOYhj5oJOQ1mYBK9Bk1tgSWOQmLgrcz8DBR75IjPvO7txhC8Ae427RB3m9ZMd5smq7tNk8zdhul8BxX0MB%2FBusHl9kJVeRMSG2Waa8pV4C4bQ%2BwGuNq0Q1xtWjNdbZqsrrbKaV2fq41JXqdTMWuZb4xCp%2FkpLY23uZG3fZqut9UXpG43L96tPO3Pzg0npzRwdZnccNv4r1BPWxeul%2BfU9EJw6yytO9BCdWFwI3fRpL54V57%2FDXDA6Yc44PQmTvu6rA44XSYH3Ic49adHuO8KzN406yeptf8TZ6QwhkFTiF37xJ6hpYxGrzfTF6fL6ovTZfLFfcr0bGUZxnl3mtAZFwPKjuL4KaisRND%2BFG6At00%2FxNumN9PbpsvqbdNl8rbRKnE3c3Ahor63mzRIfVN8Gy31pYxSD3uMhsoJ%2F0yCmd8YejfA56Yf4nPTm%2B9z02X1uRlVk7sxeaN44Qz61gU2dRdWDKzPglaV5kWyGaVZfHYuNENKcruGTC60H%2Bm0C51lNNxcWLIpWVuokamWDIt%2B1h7qUmB9AxxnxiGOM6OJc7chq%2BPMkMlxxlrXqeNsRmzrO8Rkenl3vjeG1rVP5hlWyijlRjPdZoasbjNDJrfZD7YKW1a8hbGiXfqRp%2F9zJPWcmunqrDmcboAfzTjEj2Y0049myOpHM2Tyo9HtFWA%2B94Y6TA3mbwMcZcYhjjKjmY4y44wdZeieNfu14OeZrXHYe9BVsrNP%2FoJovx9t234%2F35YwmLPnLLFjmcBm9ev5o2Il5sdn07V%2BR5NeT%2Ftb3LuFfXwKe%2FQUdsupb9Oetz16Dmwu0erco4dFq3JD8U7iFjsmWjahThu7ohJdu2zDQ46Jl7XWOUAbLl%2BX%2BykFynalAHZrAAjVxeOWxHNOVYjiyBdpCekfcMVzllOqg%2By4F88Avka8HU%2Fjd9ppG0UFwmrnoaN18tAxa4aOs5PvBwjBOfy4moVdN4EDTfHx2Rn54WO8DJIghjgZxUkSz9YCiJcYjLJYGPD7Gqp3tYtD2MmPoJ0fQDrD1TaCOxn59YwgrJ8qWCUTDmwm51v5%2FsgjWk7be6RpXkptI72T6VfPSG9aJVWe0wLb3Yp8qdtHUlW4jfOMusdytZPcBY8BBdk%2FoglvOKZp2buM6Pq9jBSmSBt7AxMIA6dhtN1RFeNt2IXx1sz8gOvceNfrOQfDvZOQrnO415bHnrIW5TKzNpnUosHJy3mUgIBaO%2BV3Et91YiBf5SU3wutqPFVcma3EOIMbah7nnYKhyo6z5%2Fj22BWNs%2BWa%2Fmi8yzjvVt7jhDW6ygxzvQsncJhHlfJ5PNZc4Th71sgyrV3GWRBqHk1Wr1QZy0op35xsXGlEGn5NW2vauJpNF9Nrp%2Br1af8KVyAgmjJREQ1htF63L2RlNV1w77h1kbJ0oPzOarxUtSFRiVGmvtP6RrnxcnuAd5HK1OmNW03liN7LZAN8PIuPONX4K5vle%2F3j3266fP%2Fhz4rCfM0uhE1hdb3L4GBU7aaP6qa9apJsows0pYv2rWjISJvkuLaR7lQ60rbri8X3yDYNUzlIP9sQUs6K8DWhbieKgjG1IiaMPCYswvameMZXZBGmufQX72UzWL%2B9XzVq7vCGCwKp9Ilcb70PfkijKetG5rU7WhcY1ZfDrttL9snHo2ZI3i5Esng1HNTC4SO%2FOJahl6zdnGJ%2B2sVu1mrtVk7Nby0ZoHqtbzzeacmO3ls0tPVa3ypjwCbrVrLlbTTm71aq5Wy05u7Vdc7e25exWu3y3am8K1tpu7dTcrZIqWMQBUFu%2FSipciY1dW79KKl3VAwyto%2F%2BrLWm%2FHmBpHWfaUiTt2ANsreN0rKQKgXqAtSWoMLx%2Fx3ak7NcgcstPXatiBZpcMhPTy%2FHcj%2FC9HMIo%2B2vHfZqghCtRsTLWcbzBuzASjEyaTEH%2BBr8yXHk%2BU%2B8f%2Fy3FAJafI4k6Vu8AWtIP4MlynXWY63xzBz7Sgj7dDoxkg8%2FAhKJCcew0BAYnDxFcPY1%2FW786%2Fe6%2Fvj4Okv8ZkTVWE3Ffv2U%2BX1Tms15n5nOK6y8Ew3YP47p1q7VspdWBezRsyvOP1sIfkqMHvg%2F80jSpuqKEOkHitEkGhSwjkkACWqiuzjlGH853GfG90qaLi8jgH2HQJ%2FqzBT66CC3b0mIL1VPQ4nG6uBw6VeXNFgdf5VKfm5U4q%2B%2BaNV91vO8%2BQ68UR3dTVjx%2F73thQgd%2F10lz5lVDABwue5NKEZLJ1a412FAfTs9RbPTWFC0tZGfDpO2qcq63S4lO08RE6UgTRsIcUL84u%2BezjGpjwMH%2B90%2BSVzzaziqJ82ASVmcqYdRk1bsMsYlDJ1AGZp4TTSm%2BVdf7rOGt4p9o%2BiBUSbKt5KEi4%2BWD5HqpSBPVzK%2FWPNqlbfIG0NXOK9POPA6iZLlfK9m3fYRPrxd9tNTMdtzv1L7GZ9WVax9xLO2I3YYltQxJj1dM4LJuBApvaelLBRRD4LXpoEmWA5xn9EsAI5iZbNGUt6kgSGKcrnQxnC1wqn1czhZkQrn2m83Zsss4VDm7KM7STd7SQrgw35dWYElNAUhJmlHURszkJtu7ZEMsuighJV%2BK6SKoXVROj0vttnqU9ptN7bILiZegT0%2BL1F6zZ5Sbpgys46ZwThYWy74Q6haodeRZuSAaznRWPtmKjrFuRQejiYiM%2Fvwf9dH8dv%2Bp99x9%2FF9%2F5Ty6QzEm3pZsLmrJxmjakg1anGGWbB6nWSHStEIWFNfwvySroYSr5WX1s3AdB5T9f6JlGoPILrJMw8syZb2A3230DlEZDDmXaaoYW0EFe5XL5OP3lKnXvWrI5Us%2F1Zha%2BTE1Ob7aNY%2FPvNLE3AMX1oSJuuqVUlwJWZfHz9%2FXz8R8qmHrFdHbFiyfcKn5Nr8BZO2yWzs3LGgiLIhrMmxaYI1w8bWKyjSQNdINor4wjbfrxkKlFTA907c9Q4QFWxvpWwW9EAu6CAuDomubv4Ut5%2FHtX62pIWCouQKyMfR2miRINWtwVxI44VdgbjnRJNwBHaE%2FTrDCsMA9pQi0gx3Lde0DGngX7I0bJ4Ge2H6l6oEpGHpOnVfpJEB3Ba577HeaFM5y7LV07K%2Fj%2BCmIJsvaBr3NK%2Fp1C39vr%2Br1ZzXmejrm35b%2BojkDTpcJ6xrw0oEzhuRreJmBlKv5WFjCEwRuXoarnosSVomP4kiu%2BoKNZJynq34j%2BbTS5JsLVHKp2OcV2fc59dWtCPVwjD0ttHshzFMVsubAb5pwJOoVVFFNKfWCZnOvbPBKBk1puUfcQYVdJ8DMZyJDmV3vTtAqNutfvQwaFlhCEmWOFUKmc%2B13SrXfbBaWjTMxJA%2F73EBCsvULs4NirjAtH1RyIXzUuNgRXTtu7Ajvm9OlC%2FsyyheVy%2BAqLR%2BLUV%2FXOwd6XR4bDX7yIp6tI7GRb%2F%2FY5ie%2FVqvKqAKXrXV4Ab6f4uS7d23wC2G6xTuCyPGxmMhZuyUlSbOZWLY85gXMu16RiowjaG0i1Dsa%2FtMBj%2BSTRP64GHLyNqR%2BZBu1sIBlS6gUly2yegE2arFkuSDuQmlxmygU9kW7EDaqJKyXX%2B49luOWa99UqjWBS7bfbLaXrf2bsUFaugum4myWhTW6mN0M1dQ3nBq%2BKD0x3dz0QqjOT7w0er%2BiideQkYql60VfAheLU%2B%2FmjYy2b1F5odQ09SPnB%2FMxPmcauXCyJEMTJhluKp03paZbq1A%2BCxh6MI3rs8oVkfzkhz9Cyzc6vvNyPfn%2B39ef1%2B%2BKAfSWkXhRGYlmnRmJKVb9Z4QzPhWxdPXIzfzovy4TtFktrjF5wsqSfMoiGblGpCyaO6ZAZVqBuj3AlYtkVWxDa48wVEQzfyHCVWnrI2uXlJhMR7BFSDu4AKXy7jF0Xv3F6arMUTzQCIs8XOoNiDd3zJI6T7isS5ZUUt9N7jIPHSaJSjlxYUIeMvxiQe2Q2Sme%2Fjwhw2Ve0lpGNlwKe059e11R7cquNwui%2BjBid5qFkR1L3B4CElW17JG3F0h803XsLSDRcyBRFRFKaOlbC5wfkKOOcv8eHH8iFRZuB%2BDol78CI7%2BgQCCCkQhf%2FMDutJ5hI%2Bgzx39C5RRBI7WN3D0GV0w4GsKeX%2FmxoK8zPbdbQhsUvjEVmct86Ya2NJYQga3Opc1bHALrbUDd%2B68Vg3c9th27b2Au1O9gF0mRIIJEzsyt6eTboHViEpEoM3HZJf5qhAlSEPfpl9RR0hdgJoBNEgLqBs6PaJ6u89EoQJ9rlznZtKC9Xf2SOPVstqRFicXirQfuOQzi5preHj2GOPVutoxVjq10pQ9u8sU1kddF90urF7MVu7oFdErmK6x0wy338vkrCgggRT46lRee%2FEkSNTKI1G7QCQK0nwFlXq50rxrQ9EE8Py5pmgR63hhqxSdPQDLJtuZsi%2FkigG4rqiV4rGrACFdzV0DsxdhPSRxhVnosWFNX3UmBfDK5peZ0tcxZux3BnmfqJp3B%2FGQr1k%2BCZyYAWGqXwpxR5VMJgoBOQm3zcsSQK5sDtUlQI5a%2BOtTiykamBR%2FDMkO3rUiq726yR8zyiD2xD6R7ZDxlFV4lUPalU3ouQToUZOfgd57OkFCYTej5X8fBo8bpVredMaQUmAbT9OYnbrPA1Mni%2FSxYKTPJ1Fd5esu7EgYoeAEkQ%2F6nMT1aFxcz%2BjTn777zfDV6XKe%2FDPVf67%2BWRNe9hbXc1FxPVZj4nrQb2DienYGPHNw%2Bl1gt8TqqLV606wziNU5XmxOsagYE4wjcNTO%2FcUyjpDztVAGdd1%2BYGHO25YqSHa8g7etEveuUsCjxq1%2B8tVWrLrxqMmDx32CfxRRtM%2B%2BmNxeRW8fB1tNiDSshiGy8bFGx48tUmgw0X4QXOtgEzpgFba%2BzhqnmtB9VgsubaVZuBxF3n7AVLYDE3ZrAFTmLtbMEmhv5uAaxZEvQmT6B1zxnOWU8mDHKKcBMmuFiN24WErjnNB2ulFu175U9MH%2BW1OYPgts4vf6VgDIl2l0d1ULr6ZgZwuLAxy%2FXYnaqRlxY79qSWjotueZ%2B0hC3W2PXWV%2FSfjdH4ET3fk8BHhPghgJPWCsA0sk8sRyz6V2BKp4%2FGHw5bOZzqi9fl9PP%2F3jROAXwan3r3565rPvjEMf4vPdvZ%2BEwfj1D6HofI%2BdwNniA%2FxKX%2F3lPI6W0GuxwcXG6aDTLB0tYlmDpPxoc0xMTiYzV8GbkLKQ1WJpV8MMWhGI3aNJyzODJniTkD2jbllcOTMODTXdnRndx49FZkC34a7EeHxNpugpzIk7Z5mgRuHBt%2BfAjReoza%2BgQWh6idgg3nJEiSYZttvzFheE8%2FW2Pxiv4NDQ1613Lv71fQDGfOQuXucJB%2FsnPElAGpPs6iqALtiMbAvQDa1moHujXYBOCtm7r2EAx1jfDvdRyo3PI3qCOqofVkBsRkSFWGIkG3VyBO5uMXKWUCi%2F69H0siVd42ttWFLeiUP9vz%2BD7oLNjxyoiSdxdOWN%2FkhBDS52Q3fqzyCkHr5%2BETKIKeZD1Xz0XQRFZnHxfjSVxatFgj9n%2Bzj00FT0HPi%2FlldXV80R%2FFa9O7hZ5xBae5JQ2gz7qhDe%2FkviLyInHDJ6NX%2Fbw9yP%2BunC95MvsFdzIjnTogZBCHnR9xfP0KNbBRI7gqhITjfv8IJZrxmIpaMiLdmjIjO7hYH6D%2F9A160orncweOxji%2FEclic3wkkrDyft8uBEanAZ0OTKwriVYqwPdMuKnLDC+rYb8oplw1vZSEZL9khGId7KBDJuLGcgO7zKxitmvS8tvEZFeOXjd1g9jIs73AA3AaKgfd7CxrmSroH91X%2B4Rwew8e%2F9fnrh11IW3JUNWsyGRVrcEVdCcRpl1TAWfND5s1nECSNpBUgUWtASwK1soOIFiDlRiCxdMUerkft4xgEUoQGxJaqWMTBqnGB3aZu8odq97bhUQmpoH6tOq3LqFxjl6j5fTg26NoxMvf0KVVO7laPYJO04Ir3%2Bu3Eff9%2F87t9%2BeLoedL8bynPnvRh2hfhTj4YyEaeMh4fHVrFALISo1heRWjjxFqJ6YHNJu84Q1cE0W4qFouKJHrVgiMF%2BawPwFzIRruuIo7x7oubb9Ry2vnAhaSEhllfz1xOGt5IYBeKg53etqHW9qj1cZdsSHzFMhqAi3XZ5TdQM1kk%2Bp1szoyo%2BhXAXfOIr7mN%2BFUqwGjA2fUvs9e9Ybd2xRBD91r%2F92heoIABpAGa2ItuHwi99%2FJSiAsIEIghN6vxN3%2BNEC9o9kJOOn%2FmBGH6cT6FgU%2BAeYSIHagk3t99%2FVMxBCt603iY%2BNivPAeK7a944Q2nzjJN7FMWMVzEKGTXL4JoOvTi%2FPdU3qlXV6bgHcFy6LhIA0RtgkMAxGAcABSnYSDxMmFO8Y97gT8brl6HaAkQ3r%2BMh54DvgAwouiJ0SqaDJ%2F8uBqBolqClZZOXqIUwkGVeiWKixdI5REpvjo2x8KgPkWzbU8ViZTew7evgzeZksqUNopy%2BUAoh07%2BSXskFSrLq0DAQSAjhksH8w%2Foz0N3ioO0n6ar4fNKUEDmOUASAt3DiYtxGDsCwRZNnFfQcIxbngSA1k4CuL7KTjz5yTCZit6XCqUZERL40HkhzzrwOSyCkgD8HjcWtRIDOZLG0iDJAj4NAdpwpekPt71PiHS4yyDEFEUg8pKFA9pJpih3I%2F3R8RzK2Ts3jJdQyt25TuQC0sLPlYgsYmOwFeWUvMgy8xKLmiV1iawRjeOQR2iNx2PdV0RCyx9brqKIhNb1w8Onj%2Ffv38QWL7aggEJiC55BE9xQJK2APhCuUs7y%2BolIBxKQFXDVg3467c6ZzxfxM2Lswv8PGNM8efnWwjgYRlMqKx144IL%2FxQJN7gf8TT8J7rGW9E74KysylVSBrbRFTBj11p1sw7oVMz%2BSTLexgcHUEYkJzW97uiYSE4%2Fdf7%2Fc3r9pN7yY6CELiZCqoOWQWUao6ADRAZUDYktBKYL1DeXdJKDOjRaJwkG7rewoU5wglSLjFJLa3ThejP0gEUkR9BNmDrRxgLUToDi3tJkl1GwmFUkDdW9pYNk1S4OFP48lM3TGY3%2FkCw0d19JsTRgT%2BfX28eHN0imqDCk8mAk1XW4b0kmWbwU9lekWyEHhRB6Y64ejV8F0%2F0rNnBmQHQ6xPjL6809MpgGwclZDFC99ull9m7%2FCqNthsUjjtmUisq%2BM22NH6LFQbN0ei4n8z8fb729E5onMzueb1X%2FMe4gmhvf4hC98JIxJ0nnmSExdHf4Mn4fuhHDlCJbIiRqfvmEYA9PgHf9tma9zQk1%2Bq4%2SrJnzUZwEY6kY7%2FntsSVivOnr5kjoo7x%2FGHy8%2B9jrDj4%2B3L%2Fxfq3Nv6OrMqMyUORXQw%2B7%2FCJglnsrUQgpMNG9GIVwIf0aMDcs3pRXCFh2V8Nlpcjldp7LNp9bWrf3bu%2Ba6s1m8ng8BlwWMXnccWzNFDH5YfA47D3c3L6x%2FAWP%2FnRlEzBcPHAIYfAJk6XJwsrmUCpp2436AF04JJFQN1wKflPZTVvY2vt2nbpPKxcrIKkUZj51VOG4OrVFQwDf4fXz%2F4oiZ7zC4nkNUe13Ka2a9vXlNO2T%2Fl5ZgGRGymtlaY0C3dpOZ1fXhSwOrfWct4x9u3ymWqXIeC3ggFrLJcj4k1uOzBNO64I5tunNROO1L5OguhP1P6x943XuZWVku03e4oqm9%2FIE1ZauZRf3M7LJeXqCoZoM85FOWaqssmHFwOK3NKIYK46ISAaM10VxOWRc6gMfnfMittvk%2BNjtW8dpf1mTydl80gvQ8fNhUYIxAZZGweDkD4px3TSfgPFBlAwS25vVg%2FcMD4vJtUjWz2qopinfYGUri37jdMbOC3a2%2BiN0YRw1nEJZ2unbd9Uj9x%2B%2Byjt1y4vjlobAD8whkUb0Zn%2FAw%3D%3D)) *(lưu ý: đây là link viewer nhúng trực tiếp; có thể thay bằng link Google Drive của tệp `so_do_he_thong.drawio` với quyền Ai có liên kết đều xem được nếu muốn URL ngắn gọn hơn)*.
  - **Checklist tự kiểm (Mức Đạt) & Mục lục Xuất sắc:** [`report/CHECKLIST_TU_KIEM.md`](report/CHECKLIST_TU_KIEM.md) · [`report/MUC_LUC_XUAT_SAC.md`](report/MUC_LUC_XUAT_SAC.md) · [`report/SECURITY_PRIVACY_REPORT.md`](report/SECURITY_PRIVACY_REPORT.md).

## 2. Phạm vi MVP (Bảng Đã làm / Chưa làm)

### Tổng quan phạm vi

| Trạng thái | Nội dung |
|---|---|
| ✅ Đã làm | Đăng ký/đăng nhập JWT + bcrypt + giới hạn đăng nhập sai (`ratelimit.py`); quên/đổi mật khẩu; tìm kiếm & lọc kèo nâng cao; bản đồ tương tác Leaflet/OpenStreetMap; tạo/sửa/đóng/mở lại/hủy kèo cho Host đã xác thực; đăng ký ghép sân & trừ/hoàn slot nguyên tử chống Overbooking; ẩn/lộ SĐT hai chiều theo trạng thái duyệt (NFR-04); đánh giá chéo & tính điểm uy tín (FR-10, FR-11); trang Quản trị viên & xử lý báo cáo vi phạm; thông báo thời gian thực WebSocket `/ws`, nhắc lịch trong ứng dụng & xuất lịch `.ics`; bộ kiểm thử tự động (`unittest` + `pytest` đa luồng & phân quyền); triển khai Netlify & Render. |
| 🟡 Giả lập | Gửi mã OTP qua SMS/Email (`OTP_DEV_MODE=1` trả `otp_demo` và ghi log console để demo); thanh toán cọc nội bộ (`payments` với trạng thái `paid`/`refunded`/`forfeited` và luật hoàn/mất cọc trước 2 giờ, chưa gọi webhook cổng thật); nhắc lịch ngoại tuyến chưa gửi SMS/Email/Push. |
| ⬜ Chưa làm | Tích hợp cổng thanh toán MoMo/VNPay sandbox/production qua Webhook; tích hợp nhà cung cấp SMS/Email OTP thật; thông báo đẩy ngoại tuyến (FCM/APNs); thu hồi JWT khi đổi mật khẩu (token blacklist); xác thực OTP lại khi thay đổi SĐT/email trong hồ sơ; Redis pub/sub khi mở rộng nhiều worker. |
| 🚫 Ngoài phạm vi | Quản lý bán hàng căn-tin tại sân; đặt lịch thuê sân cố định theo quý/năm cho doanh nghiệp. |

### Đối chiếu chi tiết 5 nhóm chức năng trọng tâm

| Nhóm chức năng | Phần đã cài đặt trong mã nguồn (`src/`) | Phần đang giả lập / chưa cài đặt |
|---|---|---|
| **1. Xác thực OTP (`FR-01`)** | Sinh mã OTP 6 số, lưu bản băm HMAC-SHA256 (`otp_codes`), hết hạn sau 5 phút, giới hạn gửi lại 30 giây, khóa mã sau 5 lần nhập sai; luồng kích hoạt tài khoản và quên mật khẩu. | Chưa kết nối nhà cung cấp SMS/Email thật; mặc định `OTP_DEV_MODE=1` in mã ra console và trả `otp_demo` trong phản hồi API. |
| **2. Thanh toán cọc (`UC-01`)** | Bảng `payments` (`momo`/`vnpay`/`bank`), mã giao dịch duy nhất, hoàn cọc khi Host từ chối/hủy kèo hoặc Player hủy trước ≥ 2 giờ, giữ cọc khi hủy sát giờ. | Chưa kết nối API/Webhook cổng thanh toán MoMo/VNPay thật; giao dịch được xác nhận nội bộ trong `services.create_booking`. |
| **3. Đánh giá & điểm uy tín (`FR-10`, `FR-11`)** | Chỉ mở khóa sau khi trận kết thúc, mỗi lượt chỉ đánh giá 1 lần (`uq_review_once`), đánh giá chéo Host↔Player, tự tính điểm trung bình và gắn nhãn `"Uy tín"` / cảnh báo `"Tài khoản thường xuyên bùng kèo"`. | Chưa có cơ chế khiếu nại tự động hoặc trọng số suy giảm theo thời gian của đánh giá cũ. |
| **4. Quản trị (`Admin`)** | Xác thực/thu hồi quyền chủ sân, khóa/mở khóa tài khoản vi phạm (chặn cả JWT cũ), tiếp nhận & xử lý báo cáo vi phạm (`reports`), hủy kèo vi phạm, xem thống kê hệ thống (`/api/admin/stats`). | Chưa có nhật ký kiểm toán thao tác quản trị (audit log) dạng bảng riêng hoặc phân cấp nhiều quyền admin. |
| **5. Nhắc lịch (`FR-09`)** | Tác vụ nền `scheduler_loop` (mỗi 60 giây) tạo thông báo nhắc trước 120 phút cho Player & Host, đẩy tức thời qua WebSocket `/ws`, hỗ trợ xuất tệp `.ics` vào Google Calendar / Lịch. | Chưa gửi nhắc lịch qua SMS, Email hoặc Mobile/Web Push khi người dùng đóng hoàn toàn trình duyệt. |

## 3. Kiến trúc & công nghệ

```mermaid
flowchart LR
    User([Player / Host / Admin]) -->|HTTPS + WSS| UI[Frontend Web: HTML5, CSS3, Vanilla JS, Leaflet - Netlify / Static]
    UI -->|REST API JSON + JWT / WebSocket /ws| API[Backend API: Python, FastAPI, Uvicorn - Render]
    API -->|SQLAlchemy ORM| DB[(Database: SQLite WAL / PostgreSQL)]
    UI -->|Tile Layer & Geocoding| Map([OpenStreetMap / Nominatim])
```

- **Ngôn ngữ & Framework:** Python 3.11+ (hỗ trợ Python 3.10+), FastAPI, Uvicorn, SQLAlchemy ORM, Pydantic, `bcrypt`, `PyJWT`; Frontend dùng HTML5, CSS3, Vanilla JavaScript, Leaflet.js (OpenStreetMap).
- **Cơ sở dữ liệu (8 bảng trong `src/models.py`):** `users`, `courts`, `bookings`, `payments`, `reviews`, `notifications`, `reports`, `otp_codes` (có cơ chế tự sao lưu và chuyển đổi từ CSDL cũ 3 bảng tại `src/legacy_migration.py`).
- **Cấu trúc thư mục mã nguồn (`src/`):**
  - `main.py`: Khởi tạo ứng dụng FastAPI, CORS, WebSocket `/ws`, tác vụ định kỳ `scheduler_loop` và phục vụ `frontend/` tại `/`.
  - `database.py`, `models.py`, `schemas.py`: Kết nối SQLite (bật `PRAGMA foreign_keys=ON` và `WAL`), định nghĩa 8 bảng và lược đồ Pydantic.
  - `rules.py`, `services.py`, `security.py`, `ratelimit.py`, `realtime.py`: Luật nghiệp vụ thuần Python, khóa luồng chống overbooking, JWT/bcrypt/phân quyền, chống dò mật khẩu và hub WebSocket.
  - `routers/`: `auth.py`, `users.py`, `courts.py`, `bookings.py`, `reviews.py`, `notifications.py`, `reports.py`, `admin.py`.
  - `seed.py`, `legacy_migration.py`: Nạp dữ liệu demo synthetic và chuyển đổi dữ liệu cũ.
  - `frontend/`: `index.html`, `login.html`, `style.css`, `common.js`, `main.js`, `host.js`, `extras.js`, `login.js`, `favicon.svg`, `manifest.json`.
  - `tests/`: `conftest.py`, `test_rules.py`, `test_ratelimit.py`, `test_legacy_migration.py`, `test_api.py`.

## 4. Cài đặt & cách sử dụng

**Yêu cầu môi trường:** Python 3.10+ (khuyến nghị Python 3.11) và trình duyệt web hiện đại.

### Cài đặt & chạy cục bộ

```bash
# 1. Di chuyển vào thư mục mã nguồn của nhóm
cd submissions/ghep_san_cau_long_173820_n18/src

# 2. Tạo môi trường ảo và cài đặt thư viện
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

pip install -r requirements.txt

# 3. Khởi chạy máy chủ Backend (tự động nạp dữ liệu mẫu synthetic)
uvicorn main:app --reload
# Backend chạy tại: http://127.0.0.1:8000 (Tài liệu API: http://127.0.0.1:8000/docs)
```

*Để chạy Frontend cục bộ:* Mở trực tiếp file `src/frontend/index.html` bằng tiện ích Live Server trên VS Code (hoặc truy cập trực tiếp đường link Web đã deploy trên Netlify: [https://eclectic-eclair-a19237.netlify.app/](https://eclectic-eclair-a19237.netlify.app/)).

**Dữ liệu & tài khoản mẫu (Synthetic):**
Hệ thống tự động sinh sẵn các ca đánh cầu lông mô phỏng tại các quận ở Hà Nội (Bách Khoa, Cầu Giấy, Thanh Xuân, Hà Đông) thông qua `seed.py`. Người kiểm thử có thể tạo nhanh tài khoản mới ở màn hình Đăng nhập với vai trò `Player` hoặc `Host`.

**Kịch bản sử dụng:**
1. *Kịch bản 1 — Tìm kiếm và lọc sân theo khu vực/giờ:* Người chơi mở trang chủ → Chọn bộ lọc Quận (ví dụ: Hai Bà Trưng) và ngày chơi → Hệ thống trả về danh sách các ca đánh phù hợp dưới 0.5 giây kèm vị trí ghim trên bản đồ.
2. *Kịch bản 2 — Đăng ký ghép sân & trừ slot tự động:* Người chơi đăng nhập → Chọn ca đánh còn chỗ trống (ví dụ: `4/6 chỗ trống`) → Bấm **"Xin ghép sân"** → Hệ thống xác nhận đặt chỗ và cập nhật số chỗ trống giảm xuống còn `3/6`.
3. *Kịch bản 3 — Chủ sân tạo ca vãng lai mới:* Người dùng đăng nhập với vai trò Host → Mở mục tạo ca vãng lai → Nhập thông tin sân, tọa độ, thời gian, số slot và chi phí → Bấm lưu → Ca đánh mới xuất hiện ngay trên danh sách tìm kiếm và bản đồ.

| Biến môi trường | Mặc định | Ý nghĩa |
|---|---|---|
| `DATABASE_URL` | `sqlite:///./badminton.db` | Chuỗi kết nối CSDL (SQLite hoặc PostgreSQL) |
| `SECRET_KEY` | `khoa_bi_mat_cua_do_an` | Khóa ký JWT & HMAC OTP (bắt buộc thay đổi khi triển khai thật) |
| `ADMIN_PASSWORD` | `admin123` | Mật khẩu khởi tạo tài khoản `admin` |
| `SEED_DEMO` | `1` | `1` để tự nạp dữ liệu demo khi DB trống; `0` để tắt |
| `OTP_DEV_MODE` | `1` | `1` trả `otp_demo` trong API để thử nghiệm không cần SMS/Email |
| `DISABLE_SCHEDULER` | `0` | `1` để tắt vòng lặp nhắc lịch tự động (dùng khi test) |

### Chạy kiểm thử

```bash
# Tại thư mục submissions/ghep_san_cau_long_173820_n18/src

# 1. Chạy toàn bộ bộ kiểm thử (unit + integration API, gồm test tranh chỗ cuối & phân quyền)
pytest -q

# 2. Chạy riêng unit test thuần Python (không cần cài thêm thư viện ngoài)
python -m unittest tests.test_rules tests.test_legacy_migration tests.test_ratelimit -v
```

Để kiểm tra cấu trúc thư mục nộp bài trước khi push PR (tại thư mục gốc repo):

```bash
python scripts/validate_submission.py submissions/ghep_san_cau_long_173820_n18
```

### Dữ liệu & tài khoản mẫu (Synthetic)

Khi khởi chạy lần đầu, `seed.py` tự tạo các ca đánh mẫu tại Hà Nội (Hai Bà Trưng, Thanh Xuân, Cầu Giấy, Nam Từ Liêm, Long Biên, Hà Đông) và các tài khoản thử nghiệm:
- **Người chơi (`Player`):** `thao` / `123456` (hoặc `nam`, `minh`, `linh`, `quang` / `123456`)
- **Chủ sân (`Host` đã xác thực):** `host_hung` / `123456` (hoặc `host_lan` / `123456`)
- **Quản trị viên (`Admin`):** `admin` / `admin123`

### Kịch bản sử dụng & kiểm chứng chính

1. **Kịch bản 1 — Tìm kiếm, lọc kèo & xem bản đồ (Player):** Mở trang chủ → chọn bộ lọc Quận (ví dụ `Hai Bà Trưng`), ngày chơi và trình độ → danh sách kèo và ghim tọa độ trên bản đồ cập nhật khớp bộ lọc, không lộ SĐT chủ sân khi chưa được duyệt.
2. **Kịch bản 2 — Xin ghép sân, chống Overbooking & bảo vệ SĐT (Player & Host):** Đăng nhập bằng `thao` / `123456` → chọn kèo còn chỗ trống → bấm **"Xin ghép sân"** (và chọn phương thức cọc giả lập nếu kèo có cọc) → số chỗ trống giảm nguyên tử; nếu nhiều người cùng bấm vào slot cuối, chỉ 1 người giữ được chỗ và các yêu cầu sau nhận HTTP `409` (*"Đã kín chỗ!"*). Sau đó đăng nhập `host_hung` / `123456` để duyệt yêu cầu, lúc này SĐT hai bên mới được hiển thị.
3. **Kịch bản 3 — Tạo kèo mới, đánh giá sau trận & quản trị (Host & Admin):** Chủ sân `host_hung` tạo ca vãng lai mới (hệ thống chặn ngày giờ trong quá khứ); sau khi trận kết thúc, hai bên đánh giá chéo để cập nhật điểm uy tín; hoặc đăng nhập `admin` / `admin123` để xác thực chủ sân mới và xử lý báo cáo vi phạm.

## 5. Hướng phát triển Tuần 11–15

| Tuần | Mục tiêu | Đầu việc chính | Phụ trách | Tiêu chí hoàn thành | Trạng thái |
|:---:|---|---|---|---|:---:|
| 11 | Chốt MVP & triển khai Cloud | Đóng băng phạm vi MVP; deploy Frontend lên Netlify và Backend FastAPI lên Render; hoàn thiện README 6 mục | Thành viên 1, Thành viên 2 | Web chạy ổn định trực tuyến; README đầy đủ 6 mục | ✅ |
| 12 | Kiểm thử & tích hợp | Viết unit test (`test_rules`, `test_ratelimit`, `test_legacy_migration`) và integration test (`test_api.py` có test tranh slot cuối & phân quyền) | Thành viên 2 | Bộ test tự động hoàn chỉnh và tái lập được | ✅ |
| 13 | Bảo mật & tối ưu hiệu năng | Rà soát phân quyền JWT, ẩn SĐT theo trạng thái duyệt, chống dò mật khẩu, cập nhật slot realtime qua WebSocket | Thành viên 2, Thành viên 1 | Phân quyền chặt chẽ; không lộ dữ liệu nhạy cảm | ✅ |
| 14 | Khảo sát, review chéo & video demo | Tổng hợp khảo sát người dùng ẩn danh; thực hiện review chéo theo phân công; quay video demo | Thành viên 1, Thành viên 2 | Có báo cáo khảo sát, bài review chéo và video demo | 🚧 |
| 15 | Nghiệm thu & hoàn thiện hồ sơ cuối kỳ | Đồng bộ báo cáo, slide, tài liệu SDLC (SRS/RTM/C4/ERD/OpenAPI/Test/AI_USAGE) và phiếu trả lời BKT-3 | Thành viên 1, Thành viên 2 | Đầy đủ artifact trên PR và PDF khớp commit hash trên Teams | 🚧 |

## 6. Nhóm & tuân thủ

- **Mã nhóm:** `173820_n18`
- **Thành viên:**
  - **`173820_n18_tv1` (BA / Frontend):** Phân tích nghiệp vụ, giao diện HTML/CSS/JS + bản đồ Leaflet, khảo sát người dùng, báo cáo & slide.
  - **`173820_n18_tv2` (BA / Backend / QA):** Phân tích nghiệp vụ, kiến trúc FastAPI/SQLAlchemy, xử lý đồng thời, bảo mật, triển khai Render & kiểm thử.
- **Xác nhận Zero PII/PHI & bảo mật repo công khai:** Toàn bộ dữ liệu người dùng, lịch sử đặt sân, đánh giá trong `seed.py` và dữ liệu khảo sát đính kèm đều là dữ liệu mô phỏng hoặc đã ẩn danh; không commit `.env`, mật khẩu thật, API key, email cá nhân hay mã truy cập chỉnh sửa Drive/Form.
- **Công cụ AI đã sử dụng & phạm vi:** Sử dụng trợ lý AI hỗ trợ rà soát cấu trúc RESTful API, giao diện Responsive, kịch bản kiểm thử đồng thời và chuẩn hóa tài liệu kỹ thuật; mọi mã nguồn, sơ đồ và tài liệu đều được thành viên kiểm thử, đối chiếu và chịu trách nhiệm (chi tiết xem `AI_USAGE.md`).
- **Dữ liệu / Tệp lớn (>10MB):** Không lưu tệp >10MB trực tiếp trong Git; các tệp dung lượng lớn (nếu có, như video demo bản gốc) được lưu trên nền tảng ngoài và dẫn liên kết tại đây.

## Cấu trúc thư mục bài nộp

- `README.md` — Tài liệu tổng quan, hướng dẫn cài đặt/cấu hình/chạy/kiểm thử/demo và bảng Đã làm/Chưa làm
- `submission.json` — Metadata nhóm và mã case study (`CS-16`, `ghep_san_cau_long`)
- `report/` — Báo cáo cuối kỳ, báo cáo khảo sát đã ẩn danh, tài liệu đặc tả/kiến trúc/kiểm thử/review chéo
- `slides/` — Slide bảo vệ đồ án
- `src/` — Mã nguồn Backend (FastAPI), Frontend (HTML/CSS/JS/Leaflet) và bộ kiểm thử `tests/`