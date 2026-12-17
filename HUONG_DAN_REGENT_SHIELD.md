# 🛡️ REGENT SHIELD — Hướng dẫn sử dụng

Regent Shield là chương trình giúp bạn **soi máy tính của chính mình** để tìm chỗ yếu về bảo mật, và xem máy đang nói chuyện với những địa chỉ nào trên internet. Giao diện màu xanh lục, có nhân vật đeo mặt nạ canh gác, có radar và có cố vấn AI.

> **Chương trình chỉ ĐỌC thông tin.** Nó không sửa, không xóa, không chặn gì trên máy bạn và không gửi dữ liệu ra ngoài.

---

## 1. Chuẩn bị (làm một lần)

**Bước 1 — Cài Python** (nếu chưa có) từ python.org. Khi cài, nhớ tích vào ô *"Add Python to PATH"*.

**Bước 2 — Cài thư viện đọc thông tin máy.** Mở terminal (Windows: gõ `cmd` vào thanh tìm kiếm) và gõ:

```
pip install psutil
```

**Bước 3 — (Chỉ cần nếu muốn dùng AI)** Cài Ollama từ ollama.com. Đây là phần mềm giúp chạy AI ngay trên máy bạn. Cài xong, gõ:

```
ollama pull qwen2.5:7b
```

Lệnh này tải model AI về (khoảng 5GB, chỉ tải một lần).

---

## 2. Cách chạy

Đặt file `regent_shield_ai.py` vào một thư mục, mở terminal ở thư mục đó và gõ:

```
python regent_shield_ai.py
```

Trình duyệt sẽ tự mở trang `http://127.0.0.1:8666`. Để tắt chương trình, quay lại terminal và nhấn `Ctrl + C`.

**Nên chạy bằng quyền cao nhất** để thấy đầy đủ:
- **Windows:** chuột phải vào Terminal (hoặc CMD) → *Run as administrator*, rồi chạy lệnh.
- **Linux / Mac:** gõ `sudo python3 regent_shield_ai.py`.

Nếu không chạy bằng quyền cao, chương trình vẫn chạy nhưng có thể không thấy hết các kết nối, và sẽ báo cho bạn biết.

---

## 3. Các chức năng

### ⚔ Nút "KÍCH HOẠT CANH GÁC"
Bấm để bắt đầu quét. Quá trình thường mất vài giây. Khi quét, thanh sáng chạy ngang màn hình.

### Đồng hồ điểm an toàn (0–100)
Điểm càng cao thì máy càng an toàn.
- Bắt đầu từ 100 điểm.
- Mỗi mục **nguy hiểm** bị trừ 25 điểm.
- Mỗi mục **cảnh báo** bị trừ 8 điểm.
- Màu vòng tròn: **xanh** (từ 80 trở lên, tốt), **cam** (50–79, cần để ý), **đỏ** (dưới 50, nên xử lý ngay).

### Mắt của nhân vật
Mắt phát sáng xanh lá khi mọi thứ ổn. Mắt chuyển **đỏ** khi máy có mục nguy hiểm.

### 4 thẻ thống kê
Số mục nguy hiểm, số cảnh báo, số cổng đang mở và số kết nối internet đang chạy.

### Tab ⛨ PHÁN QUYẾT
Danh sách mọi phát hiện, xếp từ nặng đến nhẹ. **Bấm vào một dòng** để mở bảng bên phải, trong đó có:
- Chuyện gì đang xảy ra.
- **Cách xử lý** cụ thể.

Mỗi dòng có một trong ba mức: ☠ NGUY HIỂM, ⚠ CẢNH BÁO, ✔ AN TOÀN.

### Tab ⌬ CỔNG MỞ
*Cổng* giống như những "cánh cửa" để máy nói chuyện với mạng. Tab này cho biết cửa nào đang mở, chương trình nào mở cửa đó và phạm vi mở:
- **Chỉ trong máy:** an toàn, chỉ chính máy bạn dùng được.
- **Mở trong mạng LAN:** những máy trong cùng wifi/nhà bạn có thể thấy.
- **Mở ra TOÀN MẠNG:** cửa mở rộng nhất, cần chú ý nhất.

Cổng nào nguy hiểm (ví dụ điều khiển từ xa, chia sẻ file, cơ sở dữ liệu) sẽ được đánh dấu đỏ ở cột "Rủi ro".

### Tab ◈ KẾT NỐI INTERNET
Cho thấy chương trình nào đang nói chuyện với địa chỉ nào, và địa chỉ đó thuộc **Internet** hay **mạng nội bộ**. Nếu kết nối tới cổng mà mã độc hay dùng, dòng đó sẽ bị đánh dấu đỏ.

### Ô tìm kiếm
Gõ tên chương trình, số cổng hoặc địa chỉ để lọc nhanh trong bảng đang xem.

### Tab ✦ CỐ VẤN AI
Một khung chat với AI để hỏi về kết quả quét. Xem mục 4 bên dưới.

### Nút "Lưu báo cáo"
Xuất toàn bộ phát hiện ra file văn bản `regent_report.txt` (kèm điểm, giờ quét và cách xử lý) để bạn lưu lại hoặc gửi cho người có chuyên môn xem.

---

## 4. Dùng cố vấn AI

1. **Quét trước.** AI chỉ phân tích khi đã có kết quả quét.
2. Vào tab **✦ CỐ VẤN AI**.
3. Bấm **"Phân tích giúp tôi"** để AI đánh giá tổng quan và nêu 3 việc cần làm đầu tiên.
4. Hoặc gõ câu hỏi riêng rồi nhấn Enter, ví dụ:
   - "Cổng 445 là gì, có cần tắt không?"
   - "Chương trình này chạy từ thư mục Temp có nguy hiểm không?"
   - "Làm sao bật tường lửa?"

**Lần hỏi đầu có thể chậm** vì AI cần khởi động. Các lần sau nhanh hơn.

**Về an toàn của AI:**
- AI chạy ngay trên máy bạn, **dữ liệu quét không rời khỏi máy**.
- AI chỉ đọc và tư vấn, **không có quyền** sửa hay chạy lệnh trên máy.
- Model nhỏ đôi khi giải thích chưa chuẩn. Hãy xem câu trả lời là gợi ý, và đối chiếu với tab "Phán quyết".

**Đổi model AI:** đặt biến môi trường `REGENT_MODEL` trước khi chạy. Ví dụ trên Windows:

```
set REGENT_MODEL=llama3.1:8b
python regent_shield_ai.py
```

(Nhớ chạy `ollama pull llama3.1:8b` trước để tải model đó.)

---

## 5. Chương trình kiểm tra những gì?

| Hạng mục | Chương trình làm gì |
|---|---|
| Cổng nguy hiểm đang mở | Phát hiện các cổng hay bị tấn công (điều khiển từ xa, chia sẻ file, FTP, Telnet, cơ sở dữ liệu...) khi chúng mở ra mạng |
| Kết nối đáng ngờ | Cảnh báo khi máy kết nối tới các cổng mà công cụ tấn công và mã độc hay dùng |
| Chương trình chạy từ thư mục lạ | Chương trình chạy từ Temp hoặc Downloads, nơi mã độc hay ẩn nấp |
| Tường lửa | Kiểm tra tường lửa có đang bật không (Windows, Linux, Mac) |
| Diệt virus (Windows) | Kiểm tra Windows Defender có đang bảo vệ thời gian thực không |
| Remote Desktop (Windows) | Kiểm tra tính năng cho người khác đăng nhập từ xa có đang bật không |

---

## 6. Những điều cần nhớ

- **Chỉ quét máy của chính bạn.** Không dùng để dò máy của người khác.
- Đây là bộ kiểm tra nhanh các lỗi hay gặp, **không thay thế phần mềm diệt virus**.
- **Một dòng đỏ chưa chắc là mã độc.** Ví dụ nếu chính bạn bật Remote Desktop để làm việc thì nó vẫn bị báo, vì cửa này là chỗ có nguy cơ. Hãy đọc giải thích rồi tự quyết định.
- Không có dòng đỏ cũng **không có nghĩa là máy hoàn toàn an toàn**, vì chương trình chỉ kiểm tra những mục trong bảng ở mục 5.
- Trang chỉ mở trên `127.0.0.1`, tức là chỉ máy bạn vào được, người khác trong mạng không xem được.

---

## 7. Xử lý lỗi thường gặp

| Vấn đề | Cách xử lý |
|---|---|
| Báo thiếu `psutil` | Gõ `pip install psutil` |
| Báo "Không đủ quyền xem kết nối" | Chạy lại bằng quyền Admin (Windows) hoặc `sudo` (Linux/Mac) |
| Trang không mở / báo cổng 8666 đang bận | Có chương trình khác đang dùng cổng này. Tắt bản Regent Shield cũ đang chạy, hoặc mở file `.py` và đổi số `PORT = 8666` thành số khác (ví dụ 8667) |
| AI báo "Chưa kết nối được AI" | Kiểm tra Ollama đã cài và đang chạy chưa. Sau đó gõ `ollama pull qwen2.5:7b` |
| AI báo chưa có model | Gõ lệnh `ollama pull` kèm tên model mà thông báo đưa ra |
| AI trả lời rất chậm | Bình thường với model chạy trên máy cá nhân. Hãy đóng bớt chương trình nặng, hoặc thử model nhỏ hơn |
| Lệnh `python` không chạy | Thử `python3`, hoặc cài lại Python và tích ô "Add Python to PATH" |

---

## 8. Các file trong bộ chương trình

| File | Mô tả |
|---|---|
| `regent_shield_ai.py` | **Bản đầy đủ nhất:** giao diện xanh lục, nhân vật đeo mặt nạ, có cố vấn AI |
| `regent_shield.py` | Giống bản trên nhưng không có AI (dùng khi chưa cài Ollama) |
| `doom_shield_pro.py` | Bản web đời trước, tông màu cũ |
| `doom_shield.py` | Bản cửa sổ đơn giản đầu tiên (dùng tkinter, không cần trình duyệt) |

Bạn chỉ cần dùng `regent_shield_ai.py` là đủ.
