# iOS

[← RiseOn.Vibration](../../../README.md)

## Khi bảo trì plugin

Người bảo trì phải giữ khai báo native `__Internal` trong assembly iOS riêng:
IL2CPP nối các hàm này khi build iOS và WebGL, nên để chung assembly sẽ làm
nền tảng thiếu plugin native bị lỗi liên kết.

Người bảo trì phải giữ `[assembly: AlwaysLinkAssembly]` trong
[AssemblyInfo.cs](AssemblyInfo.cs) để UnityLinker không bỏ bootstrap khi cài
pack dạng package. Khi build Xcode, kiểm framework CoreHaptics được liên kết
và plugin [ROVibration.mm](ROVibration.mm) có trong target.

## Giới hạn thiết bị và hệ thống

Người thiết kế nhịp cần thử trên iPhone đích: iPhone có Core Haptics giữ được
thời lượng nhịp; iPhone 7 chỉ phát cú chạm ở đầu mỗi nhịp, không giữ thời lượng.
iPad và iPhone 6s trở xuống không có phần cứng rung kiểu này.

Khi game không rung, người kiểm thử cần kiểm cài đặt *Rung hệ thống*
(System Haptics) trong Cài đặt → Âm thanh & Cảm ứng và trạng thái thu âm của app.
Lỗi khởi tạo Core Haptics được ghi kèm `NSError` trong log Xcode; người kiểm
thử gọi lại pattern sau khi điều kiện lỗi hết để kiểm engine khởi tạo lại.

## Kiểm trước phát hành

Người phát hành cần biên dịch Obj-C++ bằng Xcode trên Mac và chạy mẫu ở
README chính trên iPhone thật. Kiểm riêng thiết bị hỗ trợ Core Haptics và
thiết bị chỉ có cú chạm hệ thống; kiểm cả lỗi tạo engine rồi lần phát sau
thành công. Compile C# trên Windows không xác nhận plugin native hay cảm giác rung.
