# Quản lý tài chính – gói PWA (chạy offline)

Thư mục gồm:

| File | Vai trò |
|---|---|
| `index.html` | Toàn bộ ứng dụng (HTML + CSS + JS trong một file) |
| `manifest.json` | Khai báo PWA: tên, màu, icon, chế độ standalone |
| `sw.js` | Service worker: lưu file vào bộ nhớ để mở được khi không có mạng |
| `icons/` | Icon 192, 512, maskable 512, apple-touch, favicon |

Dữ liệu lưu dạng JSON trong IndexedDB trên thiết bị. Không có máy chủ, không cần tài khoản.

## 1. Chạy thử trên máy
Không mở file bằng cách bấm đúp (trình duyệt sẽ không nạp service worker). Hãy chạy một máy chủ nhỏ:

```
cd thu-muc-nay
python -m http.server 8080
```
Mở `http://localhost:8080`. Sau lần nạp đầu, ngắt mạng và tải lại: app vẫn chạy.

## 2. Đưa lên HTTPS (bắt buộc để dùng PWABuilder)
Tải nguyên thư mục lên một nơi host tĩnh miễn phí, ví dụ GitHub Pages, Netlify hoặc Cloudflare Pages. Bạn sẽ có một địa chỉ dạng `https://ten-cua-ban.netlify.app/`.
Mọi đường dẫn trong app là đường dẫn tương đối nên đặt trong thư mục con cũng chạy được.

## 3. Cài như một app (không cần APK)
- Chrome/Edge (máy tính, Android): bấm biểu tượng cài đặt ở thanh địa chỉ, hoặc vào menu ba gạch → Cài đặt → nút "Cài app vào thiết bị".
- iPhone (Safari): nút Chia sẻ → "Thêm vào MH chính".

## 4. Tạo file APK (Android) bằng PWABuilder
1. Vào https://www.pwabuilder.com, dán địa chỉ HTTPS của app, bấm Start.
2. Mục báo cáo cần có Manifest, Service worker và Icons đạt yêu cầu.
3. Chọn Package for stores → Android. Điền Package ID (ví dụ `com.tenban.taichinh`), tên app, phiên bản.
4. Ở phần Signing key chọn "New", rồi tạo gói. **Lưu cẩn thận file keystore và mật khẩu** (mất là không cập nhật được app trên Google Play).
5. Tải về: file `.apk` để cài trực tiếp (bật "cài từ nguồn không xác định"), file `.aab` để đưa lên Google Play, và `assetlinks.json`.
6. Đặt `assetlinks.json` tại `https://TEN-MIEN/.well-known/assetlinks.json` để app ẩn thanh địa chỉ. File này phải nằm ở **gốc** tên miền, nên hãy dùng Netlify/Cloudflare Pages hoặc tên miền riêng, tránh dạng `ten.github.io/thu-muc/`.

## 5. Tạo bản cài Windows
- Cách nhanh: mở địa chỉ app bằng Edge/Chrome, chọn "Cài đặt ứng dụng này".
- Gói MSIX: PWABuilder → Package for stores → Windows. Chọn gói test để cài thử (làm theo hướng dẫn kèm trong file tải về), hoặc nhập thông tin Publisher nếu đưa lên Microsoft Store.

## 6. Lưu ý về dữ liệu
- Mỗi nơi cài (trình duyệt, APK, bản Windows) có kho dữ liệu riêng. Chuyển dữ liệu giữa các nơi bằng Cài đặt → Xuất JSON / Nhập JSON.
- Xóa dữ liệu trình duyệt hoặc gỡ app sẽ mất dữ liệu. Nên xuất JSON sao lưu định kỳ.
- Nhập bằng giọng nói cần micro và Internet (Chrome, Edge, Safari). Nếu không dùng được, hãy gõ câu lệnh vào ô ngay trong form.

## 7. Cập nhật phiên bản
Sửa `index.html`, đổi `VERSION` trong `sw.js` (ví dụ `fin-v2`), tải lại lên host. Người dùng mở app hai lần là nhận bản mới.

## 8. Cấu trúc JSON (tóm tắt)
`settings`, `accounts` (tiền mặt `cash` và bank), `assets`, `reserves`, `savings`, `debts`, `cats` (hạng mục), `tx` (các dòng thu chi, mỗi dòng gắn một mục qua `nk` như `a:cash`, `s:<id>`), `plans` (dự thu chi), `projects` (dự án → giai đoạn → hạng mục), `log` (nhật ký 30 ngày).
