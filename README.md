# Sổ tập: cài lên iPhone

App gồm 6 file: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`.
Dữ liệu lưu ngay trên iPhone, không cần tài khoản, không tốn tiền, dùng được cả khi không có mạng.

## 1. Đưa app lên GitHub Pages (làm trên máy tính, khoảng 10 phút)

1. Vào https://github.com, tạo tài khoản (miễn phí).
2. Bấm **New repository**. Tên: `so-tap`, chọn **Public**, bấm **Create repository**.
3. Trong repo mới, bấm dòng **uploading an existing file**. Kéo thả cả 6 file ở trên vào (không kéo file HUONG-DAN.md và file sao lưu .json), rồi bấm **Commit changes**.
4. Vào **Settings → Pages**. Ở mục *Build and deployment*, chọn Source: **Deploy from a branch**, Branch: **main**, thư mục **/ (root)**, rồi bấm **Save**.
5. Chờ 1–2 phút, tải lại trang. GitHub hiện link dạng `https://TEN-CUA-BAN.github.io/so-tap/`.

Repo để Public chỉ công khai code của app. Dữ liệu tập và ăn của bạn nằm trên điện thoại, không lên GitHub.

## 2. Cài lên iPhone

1. Mở link ở trên bằng **Safari**.
2. Bấm nút **Chia sẻ** (ô vuông có mũi tên), chọn **Thêm vào MH chính**, rồi bấm **Thêm**.
3. Từ giờ mở app bằng icon quả tạ trên màn hình chính.

Lưu ý: app mở từ màn hình chính có bộ nhớ riêng, tách với tab Safari. Luôn dùng và nhập dữ liệu trong app ở màn hình chính.

## 3. Nhập 42 set đã log

1. Lưu file `so-tap-backup-2026-12-21.json` vào app **Tệp** (Files) trên iPhone.
2. Mở app Sổ tập, vào tab **Lịch sử**, kéo xuống mục **Sao lưu**, bấm **Nhập file sao lưu** và chọn file đó.

## 4. Sao lưu định kỳ

Tab **Lịch sử → Sao lưu → Xuất file sao lưu**, rồi lưu vào Tệp, iCloud Drive hoặc gửi cho chính mình.
App tự nhắc khi đã 7 ngày chưa sao lưu. Đổi máy hay lỡ xoá app thì cài lại và nhập file sao lưu mới nhất.
**Xuất CSV** để mở bằng Excel hoặc Google Sheets.

## 5. Khi muốn sửa app

Tải file mới lên repo, đè file cũ (Add file → Upload files). Nếu sửa `index.html`, tăng số phiên bản ở dòng đầu `sw.js`
(`so-tap-v1` thành `so-tap-v2`) để iPhone lấy bản mới. Dữ liệu trên máy giữ nguyên.
