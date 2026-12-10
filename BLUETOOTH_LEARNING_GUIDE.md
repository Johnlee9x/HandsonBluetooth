# Học Bluetooth với HandsonBluetooth

Mục tiêu là tự làm một **CCU giả lập ở phía BLE** để luyện trọn luồng Android nhận dữ liệu, từ firmware, gói byte, kết nối GATT đến giao diện. Sau đó có thể dùng cùng bo để học thêm Bluetooth Classic RFCOMM.

## Y-Connect và CCU

Yamaha công bố Y-Connect kết nối qua Bluetooth với **Communication Control Unit (CCU)** trên xe tương thích. Tài liệu của một số dòng xe yêu cầu điện thoại hỗ trợ BLE 4.1 trở lên. Các nguồn công khai dưới đây chưa xác nhận chip trong CCU hay cấu trúc payload. [Yamaha Y-Connect](https://global.yamaha-motor.com/business/mc/connectivity/yconnect/iceg/) · [Yêu cầu Bluetooth trên dòng xe tương thích](https://global.yamaha-motor.com/business/mc/connectivity/yconnect/lc.html)

Trong bài thực hành, **ESP32 chạy firmware mô phỏng và đóng vai BLE peripheral/GATT server**. App Android đóng vai central/GATT client. Firmware tạo dữ liệu xe giả, mã hóa thành byte theo quy ước của bài tập và cung cấp qua GATT. App đọc hoặc nhận thông báo, giải mã dữ liệu rồi cập nhật màn hình.

## Chọn bo

| Mục tiêu | Bo phù hợp |
| --- | --- |
| Học cả BLE và Bluetooth Classic RFCOMM/SPP với một bo | ESP32-DevKitC dùng ESP32-WROOM-32E, thuộc dòng ESP32 gốc |
| Chỉ làm bài BLE | ESP32-C3-DevKitM-1. ESP32-S3 cũng hỗ trợ BLE |

Kiểm tra tên chip/module trong mô tả khi mua. ESP32 gốc hỗ trợ cả Classic và BLE. ESP32-C3 và ESP32-S3 hỗ trợ BLE. Cho bài mô phỏng điện áp, bạn cần một bo phát triển, cáp USB có truyền dữ liệu và điện thoại Android thật. Dữ liệu do firmware tạo nên bài đầu tiên có thể chạy ngay với bo và cáp. [Bảng khả năng Bluetooth của Espressif](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-guides/bt-architecture/overview.html)

## Bài BLE: đọc và theo dõi điện áp

### 1. Thống nhất dữ liệu trước khi viết firmware

Tạo một service UUID và một characteristic UUID riêng cho bài thử. Dùng cùng UUID trong firmware và app. Characteristic hỗ trợ `Read` để lấy trạng thái ban đầu và `Notify` để nhận giá trị mới.

| Thuộc tính | Quy ước của bài tập |
| --- | --- |
| Độ dài | 2 byte |
| Kiểu và thứ tự byte | Số nguyên 16 bit không dấu, little-endian |
| Đơn vị | mV |
| Ví dụ | `38 31` trong hệ hex → 12.600 mV → hiển thị 12,6 V |

Có thể bắt đầu ở Kotlin trước khi mua bo. Viết bộ giải mã nhận `ByteArray`, kiểm thử gói `38 31` cho kết quả `12600` và xử lý payload có độ dài khác 2 byte.

### 2. Nạp firmware mô phỏng

1. Dùng mẫu `bleprph` của ESP-IDF để chạy thử một BLE peripheral. Chọn đúng target theo bo rồi build và nạp qua USB.
2. Thêm service và characteristic của bài điện áp. Đặt giá trị ban đầu là 12.600 mV, sau đó đổi sang 12.500 mV sau vài giây. Khi có client đã đăng ký, gửi notification với giá trị mới.
3. Nạp firmware đã sửa. Dữ liệu giả có thể khai báo trong code và được firmware tạo khi chạy. Một lần nạp là đủ để chạy kịch bản. Nếu cần thay giá trị ngay khi test, có thể mở rộng firmware để nhận lệnh qua USB Serial.

[Mẫu bleprph của Espressif](https://github.com/espressif/esp-idf/tree/master/examples/bluetooth/nimble/bleprph)

### 3. Kiểm tra firmware rồi tích hợp Android

1. Trên điện thoại, dùng nRF Connect để quét bo, kết nối, tìm đúng UUID, đọc giá trị ban đầu rồi bật notification. Đối chiếu byte nhận được với bảng trên.
2. Trong HandsonBluetooth, thực hiện luồng **xin quyền → scan → kết nối → khám phá service → đọc → đăng ký notification**. Với các thao tác GATT bất đồng bộ như đọc characteristic và ghi descriptor, đợi callback tương ứng trước khi chạy thao tác tiếp theo.
3. Tắt ESP32 giữa phiên. Kiểm tra app báo mất kết nối và khi kết nối lại, app đọc giá trị hiện tại rồi đăng ký lại notification.

[nRF Connect for Mobile](https://www.nordicsemi.com/Products/Development-tools/nRF-Connect-for-mobile) · [Android BLE overview](https://developer.android.com/develop/connectivity/bluetooth/ble/ble-overview) · [Quyền Bluetooth trên Android](https://developer.android.com/develop/connectivity/bluetooth/bt-permissions) · [Hàng đợi thao tác GATT](https://punchthrough.com/android-ble-operation-queue/)

## Bài Bluetooth Classic: gửi và nhận tin nhắn

Trên ESP32 gốc, có thể nạp riêng mẫu `BluetoothSerial` để thử SPP. Mẫu của Espressif chuyển tiếp byte giữa Bluetooth và USB Serial, nên bạn có thể gửi `ping\n` từ Android và nhập `pong` ở Serial Monitor để kiểm tra chiều ngược lại. Nếu có hai điện thoại, có thể làm bài chat với một máy nghe trên `BluetoothServerSocket` và máy còn lại kết nối bằng `BluetoothSocket` qua cùng UUID.

RFCOMM cung cấp luồng byte. App cần tự xác định ranh giới tin nhắn, chẳng hạn bằng ký tự xuống dòng. Thử gửi hai tin liên tiếp để kiểm tra trường hợp một lần đọc nhận một phần tin hoặc nhiều tin. Chạy các thao tác socket có thể chặn ngoài luồng UI.

[Mẫu BluetoothSerial của Espressif](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/bluetooth.html) · [Android: tìm thiết bị](https://developer.android.com/develop/connectivity/bluetooth/find-bluetooth-devices) · [Kết nối RFCOMM](https://developer.android.com/develop/connectivity/bluetooth/connect-bluetooth-devices) · [Truyền dữ liệu](https://developer.android.com/develop/connectivity/bluetooth/transfer-data) · [Đặc tả SPP](https://www.bluetooth.com/specifications/specs/serial-port-profile-1-2/)

## Áp dụng vào dự án Y-Connect

Khi làm phần Android cho một mẫu xe cụ thể, lấy đặc tả CCU đúng phiên bản firmware và một CCU test từ nhóm phụ trách. Những thông tin cần có gồm:

- Service UUID, characteristic UUID và chiều trao đổi dữ liệu, gồm `read`, `write`, `notify` hoặc `indicate`.
- Cấu trúc payload, độ dài, thứ tự byte, đơn vị, phiên bản giao thức và cách biểu diễn lỗi.
- Trình tự kết nối, ghép đôi hoặc xác thực, điều kiện dữ liệu bắt đầu được gửi và cách xử lý khi mất kết nối.
- Một số payload mẫu kèm giá trị kỳ vọng để viết test cho bộ giải mã Kotlin.

Dùng ESP32 để kiểm thử những phần của giao thức mà firmware mô phỏng đã triển khai. Dùng CCU test để xác minh luồng thật và kiểm tra khác biệt theo mẫu xe hoặc phiên bản firmware. Khi phát triển thiết bị của riêng mình thành sản phẩm, xác định thêm cách người dùng nhận đúng thiết bị, quyền truy cập, cách cập nhật firmware và các yêu cầu về nguồn, anten, vỏ và chứng nhận cho thị trường dự kiến.

## Nguồn học và dự án tham khảo

| Nguồn | Phần nên đọc hoặc thử |
| --- | --- |
| [Bluetooth LE Primer của Bluetooth SIG](https://www.bluetooth.com/bluetooth-le-primer/) | Advertising, central/peripheral và GATT |
| [Google Android Platform Samples](https://github.com/android/platform-samples/tree/main/samples/connectivity/bluetooth/ble) | Các ví dụ BLE dùng API Android |
| [Punch Through Android BLE Guide](https://punchthrough.com/android-ble-guide/) | Ví dụ Kotlin từ scan đến read, write và notify |
| [Nordic Kotlin BLE Library](https://github.com/nordicsemi/Kotlin-BLE-Library) | Cách thư viện tổ chức kết nối và thao tác BLE |
| [Google BluetoothChat](https://github.com/android/connectivity-samples/tree/main/BluetoothChat) | Luồng Classic client/server. Mẫu đã ngừng bảo trì, đối chiếu quyền và API với Android Developers |
| [SimpleBluetoothTerminal](https://github.com/kai-morich/SimpleBluetoothTerminal) | App terminal Classic cho thiết bị hỗ trợ SPP |
| [SimpleBluetoothLeTerminal](https://github.com/kai-morich/SimpleBluetoothLeTerminal) | Ví dụ truyền dữ liệu qua các service và characteristic BLE tùy chỉnh |
| [Bài viết Classic RFCOMM bằng Kotlin của Moiks](https://moiks.com/blog/android-bluetooth-classic-file-sharing-kotlin-compose/) | Ví dụ truyền tệp qua socket, coroutines và StateFlow |
