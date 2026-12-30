# Màn hình thời tiết Đà Nẵng (iPhone 6s Plus · iOS 15.8.5)

Web App toàn màn hình (PWA) biến iPhone 6s Plus thành màn hình thông minh hiển thị:
- **Thời tiết hiện tại, độ ẩm, gió, mặt trời mọc/lặn** (từ [Open-Meteo](https://open-meteo.com/))
- **Bụi mịn PM2.5, PM10 & US AQI** (từ Open-Meteo Air Quality API)
- **Chỉ số nắng UV** hiện tại và đỉnh trong ngày
- **Dự báo 18 giờ tới** (nhiệt độ, xác suất mưa, UV / PM2.5)
- **Tự động gợi ý mang đồ hôm nay / ngày mai:** Áo mưa / Ô, Áo khoác (phân biệt áo lạnh & áo chống nắng), Khẩu trang (y tế / KF94)
- **Bản đồ trực tiếp Windy** (chuyển lớp Mưa / Gió / Nhiệt / Mây hoặc Ẩn để nhẹ máy)
- **Chế độ dịu mắt ban đêm** tự bật 22:30 – 05:30 (có nút bật/tắt nhanh ở góc trên)
- **Cài đặt linh hoạt:** chọn quận tại Đà Nẵng hoặc nhập tọa độ riêng, chỉnh ngưỡng áo mưa/áo khoác/UV/PM2.5

## 1. Chạy thử ngay từ máy tính Windows (cùng Wi-Fi)
Mở PowerShell trong thư mục này và chạy:
```powershell
py -m http.server 8000 --bind 0.0.0.0
```
Sau đó mở **Safari** trên iPhone 6s Plus và truy cập:
```text
http://<IP-máy-tính>:8000
```
*(Nếu Windows Firewall hỏi, chọn Allow cho mạng Private.)*

## 2. Biến thành màn hình cố định trên iPhone 6s Plus
1. Trong **Safari**, nhấn nút **Chia sẻ (Share)** → **Thêm vào Màn hình chính (Add to Home Screen)** → mở icon **TT Đà Nẵng**.
2. Vào **Cài đặt → Màn hình & Độ sáng → Tự động khóa → Không** (nên giảm độ sáng khi cắm sạc qua đêm).
3. *(Tùy chọn)* Bật **Cài đặt → Trợ năng → Truy cập được hướng dẫn (Guided Access)** để khóa màn hình vào đúng dashboard.

## 3. Dùng lâu dài không cần bật máy tính
Tải cả thư mục `danang-weather-display` lên host tĩnh miễn phí (**GitHub Pages**, **Cloudflare Pages**, hoặc **Vercel**), sau đó mở link đó bằng Safari trên iPhone và thêm vào Màn hình chính.
