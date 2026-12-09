# Lịch sử thay đổi

Mọi thay đổi đáng kể của `com.riseon.vibration` được ghi ở đây. Định dạng theo
[Keep a Changelog](https://keepachangelog.com/vi/1.1.0/), đánh số theo
[Semantic Versioning](https://semver.org/lang/vi/).

## [Unreleased]

## [3.1.1] - 2026-12-09

- Dev đọc heading lịch sử của bản đã phát hành không còn nhãn đề xuất.

## [3.1.0] - 2026-12-07

### 3.1.0

- Người bảo trì giữ `.meta` của tooling ngoài Git theo PackageTemplate; metadata của asset trong package vẫn được theo dõi.
- Dev đọc `Vibration.IsSupported` trước khi cung cấp điều khiển rung; desktop/WebGL nhận một lỗi lúc khởi tạo và các lệnh Play không gọi native. Editor vẫn cho phép thử game với rung không tác động.

## [3.0.0] - 2026-12-03

### Sửa

- Người bảo trì dùng cùng revision tooling cho launcher, lint và release; validator kiểm meta/GUID ở gốc plugin `.androidlib`.

### Đồng bộ chung

- Người bảo trì dùng launcher, checklist và workflow lint/release cùng revision UPM có kiểm SHA/digest. Dev chạy `python tools/riseon.py check` theo CONTRIBUTING; repo nguồn giữ tooling ngoài archive package.

- Người dùng tra repository nguồn từ metadata package và cài đúng version của manifest trong ví dụ README. Người bảo trì kiểm bytes C# trong worktree, Git blob và archive trước khi phát hành; version giữ nguyên tới bước phát hành.

### Đổi

- Người dùng API tạo nhịp qua constructor `VibrationPulse` hoặc chỉnh field
  serialize trong Inspector. Ba getter `DelayMs`, `DurationMs`, `Intensity`
  chỉ dành cho assembly nền tảng của pack. Khi nâng cấp, game đang đọc các
  getter này cần giữ các giá trị cấu hình của mình trước khi tạo pulse;
  tên, kiểu, thứ tự và giá trị field serialize không đổi.
- Inspector của từng nhịp dùng giới hạn giá trị từ Odin; constructor vẫn
  clamp thời lượng, khoảng nghỉ và cường độ khi game tạo nhịp bằng code.
- Người đọc README nền tảng xem số đo thiết bị, giới hạn và các bước kiểm
  build; mẫu code dùng comment tiếng Anh.
- Người bảo trì Android đọc helper khởi tạo ngay trong hàm worker sử dụng nó.

### Sửa

- Game có thể phát pattern lại sau lỗi tạo engine Core Haptics: lần phát sau
  thử tạo engine lại, log giữ nguyên `NSError`. Chỉ thiết bị không hỗ trợ
  Core Haptics mới chuyển pattern thành cú chạm hệ thống.

## [2.0.1] - 2026-11-20

### Đổi

- Cần Unity 6000.3, bản đang dùng để phát triển: `package.json` ghi `unity`, nên Package
  Manager không cài pack vào project Unity cũ hơn.

## [2.0.0] - 2026-11-20

### Đổi

- Cần Odin Inspector như mọi pack RiseOn: mọi assembly chỉ compile khi có
  `ODIN_INSPECTOR`, thiếu Odin thì project báo một lỗi từ
  `RiseOn.Vibration.Requirements`. Pack không dùng Odin; luật chung để mọi pack
  cài đặt như nhau.
- Assembly và namespace iOS đổi thành `RiseOn.Vibration.IOS`, hàm native thành
  `ROVibrationPlayLevel`, `ROVibrationPlayPattern`. Asmdef nào tham chiếu
  `RiseOn.Vibration.iOS` thì đổi theo.

## [1.0.1] - 2026-11-09

### Sửa

- Android: `Vibration.Play` không còn chặn main thread. Mọi lời gọi sang Java,
  kể cả lần khởi động, chạy trên một thread nền riêng; `Play` chỉ ghi yêu cầu
  rồi trả về. Trước đây mỗi lần gọi chờ dịch vụ rung của hệ thống 4 đến 60 ms
  trên Samsung A30s, lần đầu trên 150 ms. Yêu cầu tới dồn dập thì yêu cầu mới
  thay yêu cầu chưa kịp chạy.

## [1.0.0] - 2026-09-25

Bản phát hành đầu tiên.

### Thêm

- `Vibration.Play` với các overload: mức có sẵn `VibrationLevel` (`Light`,
  `Medium`, `Heavy`), một nhịp (thời lượng, cường độ), chuỗi nhịp
  `VibrationPulse` và `VibrationPattern` serializable. Công tắc
  `Vibration.Enabled`.
- Hiện thực cho Android (`Vibrator`, package tự khai quyền `VIBRATE`) và iOS
  (UIKit cho mức có sẵn, Core Haptics cho nhịp).
- Giấy phép MIT.