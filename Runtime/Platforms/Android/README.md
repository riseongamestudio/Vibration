# Android

[← RiseOn.Vibration](../../../README.md)

## Khi tích hợp package

Người bảo trì phải giữ `[assembly: AlwaysLinkAssembly]` trong
[AssemblyInfo.cs](AssemblyInfo.cs). UnityLinker có thể bỏ assembly nền tảng
không được tham chiếu khi pack cài dạng package, kể cả ở mức stripping Minimal;
khi đó game gọi `Vibration.Play` nhưng không rung.

Khi kiểm bản IL2CPP, người bảo trì kiểm DLL `RiseOn.Vibration.Android` trong
`Library/Bee/artifacts/Android/ManagedStripped/` và bootstrap `AndroidVibration`
trong đầu ra C++ để xác nhận mã nền tảng còn trong build.

## Số đo và lựa chọn hiệu ứng

Người tối ưu game cần tính đến độ trễ dịch vụ rung: số đo trên Samsung A30s
(Android 11) là 4–60 ms mỗi lần gọi `Vibrator.vibrate`, lần đầu kèm khởi động
trên 150 ms. Đây là số đo của thiết bị đó, không phải cam kết cho mọi máy;
gọi dịch vụ này trên main thread sẽ giữ khung hình chờ tương ứng.

Người chỉnh cảm giác rung cần thử trên thiết bị đích. Hiệu ứng hệ thống
`TICK`, `CLICK`, `HEAVY_CLICK` do hãng quyết định thứ tự mạnh nhẹ. Trên Oppo
CPH2121 (Android 12), `CLICK` chạy 34 ms nhưng không cảm nhận được, còn `TICK`
thì có; đây là lý do pack chọn nhịp có thời lượng thay cho các hiệu ứng này.

Số đo cảm giác trên Oppo CPH2121, máy không chỉnh được cường độ: nhịp 20 ms
gần như không cảm thấy, 30 ms mới rung rất nhẹ. Người thiết kế nhịp cần kiểm
cả máy không có amplitude control: những máy này chỉ phân biệt thời lượng,
mọi nhịp có cường độ dương đều rung hết cỡ.

## Kiểm trên thiết bị

Người tích hợp cần chạy mẫu ở README chính trên máy thật có bộ rung, kiểm
ba mức và chuỗi nhịp, rồi kiểm công tắc rung của game. Quyền `VIBRATE` là quyền
thường, được cấp khi cài; người chơi không nhận hộp thoại xin quyền.
