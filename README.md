# VNPAY Payment Flutter

Plugin Flutter giúp tích hợp Cổng thanh toán VNPAY (Việt Nam) vào ứng dụng di động một cách dễ dàng. Thư viện này hỗ trợ tạo giao dịch thanh toán và xác minh chữ ký thông qua API của VNPAY.

## ✨ Tính năng

- 🚀 **Tạo URL thanh toán**: Khởi tạo giao dịch thanh toán qua VNPAY với chữ ký HMAC-SHA512
- 🔒 **Bảo mật**: Tự động tạo & xác minh `vnp_SecureHash` để đảm bảo tính toàn vẹn dữ liệu
- ✅ **Xác minh phản hồi**: Kiểm tra chữ ký phản hồi từ VNPAY (Critical Security)
- 📱 **Deeplink Support**: Tự động xử lý callback qua app_links khi người dùng quay lại app
- 🎯 **Mã lỗi đầy đủ**: Bao gồm mô tả chi tiết tất cả 25+ mã lỗi từ VNPAY
- 🇻🇳 **Hỗ trợ Tiếng Việt**: Tích hợp sẵn thông báo lỗi và mô tả bằng tiếng Việt
- 🛠 **Chế độ Debug**: Dễ dàng gỡ lỗi với log chi tiết (Request/Response)

## 🔧 Chuẩn bị

Trước khi bắt đầu, bạn cần chuẩn bị tài khoản VNPAY và cài đặt Sandbox:

1. **Đăng ký Merchant Account**: Truy cập [VNPAY Merchant Portal](https://sandbox.vnpayment.vn/merchantv2/Users/Login.htm) để đăng ký tài khoản và lấy `TMN Code`, `Hash Secret`
2. **Cài đặt Sandbox**: Làm theo [Hướng dẫn Sandbox](https://sandbox.vnpayment.vn/apis/vnpay-demo/) để có hướng dẫn test chi tiết

## 📦 Cài đặt

Chạy lệnh sau để cài đặt phiên bản mới nhất:

```bash
flutter pub add vnpay_payment_flutter
```

Hoặc thêm thủ công vào file `pubspec.yaml`:

## ⚙️ Cấu hình

Để xử lý việc quay trở lại ứng dụng từ VNPAY (Deep Link), bạn cần cấu hình cho Android và iOS.

### Android

Mở file `android/app/src/main/AndroidManifest.xml` và thực hiện 2 bước sau:

1. **Thêm quyền truy vấn (Queries)**: Thêm thẻ `<queries>` vào **bên ngoài** thẻ `<application>` (cùng cấp với `<application>`).

```xml
<manifest ...>
    <!-- Thêm đoạn này -->
    <queries>
        <intent>
            <action android:name="android.intent.action.VIEW" />
            <data android:scheme="https" />
        </intent>
    </queries>

    <application ...>
       ...
    </application>
</manifest>
```

2. **Thêm Intent Filter**: Thêm vào bên trong thẻ `<activity>` của `MainActivity` để nhận kết quả trả về từ VNPAY.

```xml
<manifest ...>
  <application ...>
    <activity ...>
      <!-- ... các cấu hình khác ... -->

      <!-- Thêm Intent Filter này cho Deep Link -->
      <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <!-- Thay thế "vnpaypayment" nếu cần -->
        <data android:scheme="vnpaypayment" android:host="return" />
      </intent-filter>

    </activity>
  </application>
</manifest>
```

### iOS

Mở file `ios/Runner/Info.plist` và thêm cấu hình sau:

```xml
<key>CFBundleURLTypes</key>
<array>
  <dict>
    <key>CFBundleURLName</key>
    <string>vnpaypayment</string>
    <key>CFBundleURLSchemes</key>
    <array>
      <!-- Thay thế "vnpaypayment" nếu cần -->
      <string>vnpaypayment</string>
    </array>
  </dict>
</array>
```

## 🎯 Hướng dẫn sử dụng

### 1. Khởi tạo VNPAYPayment

```dart
import 'package:vnpay_payment_flutter/vnpay_payment_flutter.dart';

// Khởi tạo với thông tin từ VNPAY Merchant Portal
final vnpayPayment = VNPAYPayment(
  tmnCode: "QSH8CM1P",           // ⚠️ Thay bằng TMN Code của bạn
  hashSecret: "MMPPY5JGKXN...",  // ⚠️ Thay bằng Hash Secret của bạn
  isSandbox: true,               // true: Test mode, false: Production
);
```

### 2. Tạo yêu cầu thanh toán

```dart
import 'package:url_launcher/url_launcher.dart';

final now = DateTime.now();
final txnRef = 'ORD_${now.millisecondsSinceEpoch}'; // Mã đơn duy nhất

// Tạo URL thanh toán với HMAC-SHA512 signature
final paymentUrl = vnpayPayment.generatePaymentUrl(
  txnRef: txnRef,                    // Mã đơn hàng (phải duy nhất)
  amount: 100000,                    // Số tiền VND (chia hết cho 100)
  orderInfo: 'Thanh toán đơn hàng #123456',
  returnUrl: 'vnpaypayment://return', // ⚠️ Deeplink scheme (phải khớp config)
  ipAddr: '192.168.1.1',             // IP khách hàng
  orderType: 'billpayment', 
  expireDate: now.add(Duration(minutes: 15)),
);

try {
  if (await canLaunchUrl(Uri.parse(paymentUrl))) {
    // Mở URL thanh toán trong trình duyệt
    await launchUrl(
      Uri.parse(paymentUrl),
      mode: LaunchMode.externalApplication,
    );
  }
} catch (e) {
  print("Lỗi thanh toán: $e");
}
```

### 3. Kiểm tra trạng thái giao dịch

Bạn nên kiểm tra trạng thái giao dịch khi người dùng quay lại ứng dụng (sử dụng `WidgetsBindingObserver` để phát hiện trạng thái `AppLifecycleState.resumed`).

```dart
import 'package:app_links/app_links.dart';

class PaymentPage extends StatefulWidget {
  @override
  State<PaymentPage> createState() => _PaymentPageState();
}

class _PaymentPageState extends State<PaymentPage> with WidgetsBindingObserver {
  late AppLinks _appLinks;
  late VNPAYPayment vnpayPayment;

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addObserver(this);
    _initAppLinks();
  }

  void _initAppLinks() {
    _appLinks = AppLinks();
  
    // Lắng nghe deeplink khi app đang chạy
    _appLinks.uriLinkStream.listen(
      (uri) {
        debugPrint('Deeplink received: $uri');
        if (uri.scheme == 'vnpaypayment' && uri.host == 'return') {
          _handlePaymentReturn(uri);
        }
      },
      onError: (err) {
        debugPrint('Deeplink error: $err');
      },
    );
  }

  void _handlePaymentReturn(Uri uri) {
    final params = uri.queryParameters;
  
    // ⚠️ CRITICAL: Xác minh chữ ký (Bắt buộc để bảo vệ chống giả mạo)
    // Nếu signature không hợp lệ => dữ liệu có thể bị tấn công
    final isValid = vnpayPayment.verifyResponse(params);
    if (!isValid) {
      print('❌ Lỗi: Chữ ký không hợp lệ - Có thể dữ liệu bị giả mạo!');
      return;
    }

    // Lấy thông tin chi tiết từ response code của VNPAY
    final responseCode = VNPayResponseCode.getByCode(
      params['vnp_ResponseCode'] ?? '99',
    );

    if (responseCode.isSuccess) {
      print('✅ ${responseCode.message}');
      // Tính số tiền (VNPAY gửi x100)
      print('Số tiền: ${int.parse(params['vnp_Amount'] ?? '0') ~/ 100} VND');
    } else {
      print('❌ ${responseCode.message}');
      print('Chi tiết: ${responseCode.description}');
    }
  }

  @override
  void dispose() {
    WidgetsBinding.instance.removeObserver(this);
    super.dispose();
  }
}
```

## 📝 Ví dụ

Xem thư mục `example` để tham khảo mã nguồn ứng dụng mẫu hoàn chỉnh.

```bash
cd example
flutter run
```

Ứng dụng mẫu bao gồm:

- Form nhập thông tin thanh toán
- Khởi tạo giao dịch
- Xử lý deeplink callback
- Hiển thị chi tiết trạng thái giao dịch

## 📊 Mã phản hồi

Thư viện tích hợp đầy đủ các mã lỗi từ [VNPAY API Documentation](https://sandbox.vnpayment.vn/apis/docs/bang-ma-loi/)

### Mã giao dịch thanh toán

| Code         | Ý nghĩa                                    | Tình trạng |
| ------------ | -------------------------------------------- | ------------ |
| **00** | ✅ Giao dịch thành công                   | Thành công |
| **07** | ⚠️ Trừ tiền OK, giao dịch bị nghi ngờ | Thành công |
| 09           | Thẻ/TK chưa đăng ký InternetBanking     | Thất bại   |
| 10           | Xác thực thẻ/TK sai > 3 lần              | Thất bại   |
| 11           | Hết hạn chờ thanh toán                   | Thất bại   |
| 12           | Thẻ/TK bị khóa                            | Thất bại   |
| 13           | Nhập sai OTP                                | Thất bại   |
| 24           | Khách hàng hủy giao dịch                 | Thất bại   |
| 51           | Không đủ tiền                            | Thất bại   |
| 65           | Vượt hạn mức giao dịch trong ngày      | Thất bại   |
| 75           | Ngân hàng đang bảo trì                  | Thất bại   |
| 79           | Nhập sai mật khẩu > số lần quy định   | Thất bại   |
| 99           | Các lỗi khác                              | Thất bại   |

Sử dụng `VNPayResponseCode` class để lấy chi tiết:

```dart
final responseCode = VNPayResponseCode.getByCode('00');
print(responseCode.code);        // '00'
print(responseCode.message);     // 'Giao dịch thành công'
print(responseCode.description); // 'Giao dịch thanh toán thành công'
print(responseCode.isSuccess);   // true
```

## 📚 Tài liệu & Hỗ trợ

- 📖 [VNPAY API Documentation](https://sandbox.vnpayment.vn/apis/docs)
- 🔑 [Response Codes Reference](https://sandbox.vnpayment.vn/apis/docs/bang-ma-loi/)
- 📝 [Payment Integration Guide](https://sandbox.vnpayment.vn/apis/docs/thanh-toan-pay/pay.html)
- 💬 **Support**: support.vnpayment@vnpay.vn | 1900 55 55 77

## ✅ Checklist tích hợp

- [ ] Đăng ký tài khoản VNPAY Merchant
- [ ] Lấy TMN Code & Hash Secret từ VNPAY
- [ ] Cài đặt thư viện (`flutter pub add`)
- [ ] Cấu hình Intent Filter Android
- [ ] Cấu hình CFBundleURLTypes iOS
- [ ] Khởi tạo `VNPAYPayment` với credentials
- [ ] Tạo payment URL bằng `generatePaymentUrl()`
- [ ] Mở URL bằng `url_launcher`
- [ ] Setup `AppLinks` listener để nhận deeplink
- [ ] Xác minh chữ ký bằng `verifyResponse()` ⚠️ **QUAN TRỌNG**
- [ ] Kiểm tra response code bằng `VNPayResponseCode`
- [ ] Hiển thị trạng thái giao dịch cho người dùng
- [ ] Test với Sandbox credentials
- [ ] Chuyển sang Production credentials

## 🤝 Đóng góp

Phát hiện lỗi hoặc có đề xuất? Vui lòng tạo issue hoặc pull request tại GitHub.

## 📄 License

MIT License - xem file [LICENSE](LICENSE)

## ⚖️ Tuyên bố miễn trừ trách nhiệm

Gói thư viện này là một triển khai của bên thứ ba và không trực thuộc chính thức VNPAY. Vui lòng tham khảo [Tài liệu API VNPAY chính thức](https://sandbox.vnpayment.vn/apis/docs) để biết thêm chi tiết.

---

**Version**: 2.1.0
**Last Updated**: December 2025
**Flutter**: >= 3.0
**Dart**: >= 3.0

### 2. Tạo URL thanh toán

```dart
final now = DateTime.now();
final txnRef = 'ORD_${now.millisecondsSinceEpoch}';

final paymentUrl = vnpayPayment.generatePaymentUrl(
  txnRef: txnRef,  // Mã đơn hàng duy nhất
  amount: 100000,  // Số tiền (VND)
  orderInfo: 'Thanh toán đơn hàng #123',
  returnUrl: 'vnpaypayment://return',  // Deeplink scheme
  ipAddr: '192.168.1.1',  // IP của khách hàng
  orderType: 'billpayment',
  expireDate: now.add(Duration(minutes: 15)),
);

print('Payment URL: $paymentUrl');
```

### 3. Mở trang thanh toán

```dart
if (await canLaunchUrl(Uri.parse(paymentUrl))) {
  await launchUrl(
    Uri.parse(paymentUrl),
    mode: LaunchMode.externalApplication,  // Mở bằng browser
  );
}
```

### 4. Xử lý kết quả thanh toán

```dart
class PaymentPage extends StatefulWidget {
  @override
  State<PaymentPage> createState() => _PaymentPageState();
}

class _PaymentPageState extends State<PaymentPage> with WidgetsBindingObserver {
  late AppLinks _appLinks;

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addObserver(this);
    _initAppLinks();
  }

  void _initAppLinks() {
    _appLinks = AppLinks();
  
    // Lắng nghe deeplink khi app đang chạy
    _appLinks.uriLinkStream.listen(
      (uri) {
        debugPrint('Deeplink received: $uri');
        if (uri.scheme == 'vnpaypayment' && uri.host == 'return') {
          _handlePaymentReturn(uri);
        }
      },
      onError: (err) {
        debugPrint('Deeplink error: $err');
      },
    );
  }

  void _handlePaymentReturn(Uri uri) {
    final params = uri.queryParameters;
    debugPrint('Payment params: $params');

    // 1. Xác minh chữ ký
    final isValid = vnpayPayment.verifyResponse(params);
    if (!isValid) {
      showDialog(
        context: context,
        builder: (ctx) => AlertDialog(
          title: Text('⚠️ Lỗi bảo mật'),
          content: Text('Chữ ký không hợp lệ!'),
          actions: [TextButton(onPressed: () => Navigator.pop(ctx), child: Text('OK'))],
        ),
      );
      return;
    }

    // 2. Lấy thông tin mã lỗi
    final responseCodeStr = params['vnp_ResponseCode'] ?? '99';
    final responseCode = VNPayResponseCode.getByCode(responseCodeStr);

    // 3. Hiển thị kết quả
    if (responseCode.isSuccess) {
      showDialog(
        context: context,
        builder: (ctx) => AlertDialog(
          title: Text('✅ ${responseCode.message}'),
          content: Text(
            'Mã đơn: ${params['vnp_TxnRef']}\n'
            'Số tiền: ${int.parse(params['vnp_Amount'] ?? '0') ~/ 100} VND\n'
            '${responseCode.description}',
          ),
          actions: [TextButton(onPressed: () => Navigator.pop(ctx), child: Text('OK'))],
        ),
      );
    } else {
      showDialog(
        context: context,
        builder: (ctx) => AlertDialog(
          title: Text('❌ ${responseCode.message}'),
          content: Text(
            'Mã lỗi: $responseCodeStr\n'
            'Mã đơn: ${params['vnp_TxnRef']}\n'
            '${responseCode.description}',
          ),
          actions: [TextButton(onPressed: () => Navigator.pop(ctx), child: Text('Thử lại'))],
        ),
      );
    }
  }

  @override
  void dispose() {
    WidgetsBinding.instance.removeObserver(this);
    super.dispose();
  }
}
```
