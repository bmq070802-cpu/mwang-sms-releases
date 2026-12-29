# Mwang SMS — Bản phát hành

Kho này chỉ chứa **tệp cài đặt chính thức** của ứng dụng Android Mwang SMS (`space.mwang.sms`).
Mã nguồn không nằm ở đây.

## Cài lần đầu

1. Trên điện thoại Android, mở: https://github.com/bmq070802-cpu/mwang-sms-releases/releases/latest/download/MwangSMS.apk
2. Mở tệp vừa tải. Nếu Android hỏi, cho phép trình duyệt cài ứng dụng.
3. Bấm **Cài đặt**.

Nếu máy đã có Mwang SMS, bản mới được cài **đè lên**, giữ nguyên dữ liệu. Không cần gỡ ứng dụng.

## Không bật được quyền SMS (dòng "Cho phép" bị mờ)

Android 15 trở lên khóa quyền SMS của ứng dụng cài từ tệp. Mở khóa một lần:

1. Vào **Cài đặt điện thoại › Ứng dụng › SMS** (Mwang SMS).
2. Bấm **⋮** ở góc trên bên phải › **Cho phép cài đặt bị hạn chế**.
3. Vào **Quyền › SMS › Cho phép**.

Nếu không thấy mục ở bước 2: mở ứng dụng, bấm cấp quyền SMS một lần rồi làm lại từ bước 1.

## Cập nhật về sau

Mở Mwang SMS › **Cài đặt › Cập nhật ứng dụng › Kiểm tra cập nhật**, hoặc chờ ứng dụng tự báo khi có bản mới.
Ứng dụng kiểm tra SHA-256, tên gói và chữ ký trước khi cài, và không cài khi đang gửi SMS hoặc Zalo.

## Kiểm tra tệp

Mỗi bản phát hành có `SHA256SUMS.txt` và `release.json`.
Chứng chỉ ký (SHA-256): `00e85de698ab0c9e5901ec7aa3a1f2ac36ef59d1a2f64fd341e9b6cbbb0ce700`
