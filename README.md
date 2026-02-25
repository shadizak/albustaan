# 📚 توثيق شامل: تدفق الدفع من السلة حتى النجاح
## Flutter E-Commerce - WooCommerce Integration

---

## 📋 جدول المحتويات

1. [نظرة عامة على البنية](#نظرة-عامة-على-البنية)
2. [المرحلة 1: إضافة المنتج للسلة](#المرحلة-1-إضافة-المنتج-للسلة)
3. [المرحلة 2: عملية Checkout](#المرحلة-2-عملية-checkout)
4. [المرحلة 3: اختيار طريقة الدفع](#المرحلة-3-اختيار-طريقة-الدفع)
5. [المرحلة 4: إنشاء الطلب](#المرحلة-4-إنشاء-الطلب)
6. [المرحلة 5: الحصول على رابط الدفع](#المرحلة-5-الحصول-على-رابط-الدفع)
7. [المرحلة 6: WebView والدفع](#المرحلة-6-webview-والدفع)
8. [المرحلة 7: اكتشاف نجاح الدفع](#المرحلة-7-اكتشاف-نجاح-الدفع)
9. [إضافة طريقة دفع جديدة (Paymob مثال)](#إضافة-طريقة-دفع-جديدة-paymob-مثال)
10. [API Endpoints المرجعية](#api-endpoints-المرجعية)

---

## 🏗️ نظرة عامة على البنية

### البنية التقنية

```
Flutter App (Mobile)
    ↓
WooCommerce Service Layer (Dart)
    ↓
HTTP Requests (REST API)
    ↓
WordPress Backend (PHP)
    ↓
WooCommerce Plugin
    ↓
Payment Gateway (Paymob/Stripe/etc)
```

### المكونات الرئيسية

1. **CartModel**: إدارة السلة محليًا في Flutter
2. **WooCommerceService**: طبقة التواصل مع API
3. **PaymentWebview**: WebView لعرض صفحة الدفع
4. **Order Model**: نموذج بيانات الطلب

---

## 🛒 المرحلة 1: إضافة المنتج للسلة

### الملفات المعنية

- `lib/models/cart/cart_model_woo.dart`
- `lib/models/cart/mixin/local_mixin.dart`

### الكود الأساسي

```dart
String addProductToCart({
  context,
  Product? product,
  int? quantity = 1,
  ProductVariation? variation,
  Function? notify,
  isSaveLocal = true,
  Map? options,
}) {
  // 1. إنشاء مفتاح فريد للمنتج
  var key = product.id.toString();
  
  // إذا كان المنتج متغير (variation)
  if (variation != null) {
    if (variation.id != null) {
      key += '-${variation.id}';
    }
    // إضافة خصائص الـ variation للمفتاح
    for (var attribute in variation.attributes) {
      if (attribute.id == null) {
        key += '-${attribute.name!}${attribute.option!}';
      }
    }
  }
  
  // 2. حساب الكمية الإجمالية
  var total = !productsInCart.containsKey(key)
      ? quantity
      : productsInCart[key]! + quantity!;
  
  // 3. التحقق من المخزون
  var stockQuantity = variation == null 
      ? product.stockQuantity 
      : variation.stockQuantity;
  
  // 4. التحقق من إدارة المخزون
  if (!product.manageStock) {
    productsInCart[key] = total;
  } else {
    // التحقق من توفر الكمية
    if (total > stockQuantity && !product.backordersAllowed) {
      return 'الكمية المتاحة: $stockQuantity';
    }
    productsInCart[key] = total;
  }
  
  // 5. حفظ المنتج في السلة
  item[key] = product;
  if (variation != null) {
    productVariationInCart[key] = variation;
  }
  
  // 6. حفظ محليًا (Local Storage)
  if (isSaveLocal) {
    saveCartToLocal(
      product: product,
      quantity: quantity,
      variation: variation,
    );
  }
  
  // 7. إشعار الواجهة بالتحديث
  notifyListeners();
  
  return ''; // نجاح
}
```

### التخزين المحلي

```dart
// حفظ في UserBox (Hive Database)
void saveCartToLocal({Product? product, int? quantity, ProductVariation? variation}) {
  final items = UserBox().productsInCart ?? [];
  items.add({
    'product': product.toLocalJson(),
    'quantity': quantity,
    'variation': variation?.toLocalJson() ?? 'null',
  });
  UserBox().productsInCart = items;
}
```

### بنية البيانات

```dart
class CartModel {
  Map<String, int> productsInCart = {};  // {'123': 2, '456-789': 1}
  Map<String, Product> item = {};        // {'123': Product(...)}
  Map<String, ProductVariation> productVariationInCart = {};
  ShippingMethod? shippingMethod;
  PaymentMethod? paymentMethod;
  Coupons? couponObj;
  Address? address;
}
```

---

## 🛍️ المرحلة 2: عملية Checkout

### الملف: `lib/frameworks/woocommerce/index.dart`

### دالة `doCheckout()`

```dart
@override
Future<void> doCheckout(BuildContext context, {
  Function? success, 
  Function? error, 
  Function? loading
}) async {
  final cartModel = Provider.of<CartModel>(context, listen: false);
  final userModel = Provider.of<UserModel>(context, listen: false);

  // إذا كان One Page Checkout مفعل
  if (kPaymentConfig.enableOnePageCheckout) {
    loading!(true);
    
    // 1. تحويل السلة إلى JSON
    var params = Order().toJson(
      cartModel, 
      userModel.user != null ? userModel.user!.id : null, 
      true,
      context: context
    );
    params['token'] = userModel.user != null ? userModel.user!.cookie : null;
    
    // 2. الحصول على رابط الدفع
    var url = await Services().api.getCheckoutUrl(
      params, 
      Provider.of<AppModel>(context, listen: false).langCode
    )!;
    
    loading(false);

    // 3. فتح WebView للدفع
    String? orderNum;
    await FluxNavigate.push(
      MaterialPageRoute(
        builder: (context) => PaymentWebview(
          url: url,
          onFinish: (number) async {
            orderNum = number;
          },
        )
      ),
      forceRootNavigator: true,
    );
    
    // 4. بعد نجاح الدفع
    if (orderNum != null) {
      cartModel.clearCart(); // تنظيف السلة
      
      // عرض شاشة النجاح
      if (kPaymentConfig.showWebviewCheckoutSuccessScreen) {
        await Navigator.push(
          context,
          MaterialPageRoute(
            builder: (context) => WebviewCheckoutSuccessScreen(
              order: Order(number: orderNum),
            )
          ),
        );
      }
    }
    return;
  }

  // إذا لم يكن One Page Checkout
  success!(); // الانتقال لشاشة Checkout العادية
}
```

---

## 💳 المرحلة 3: اختيار طريقة الدفع

### الملف: `lib/screens/checkout/widgets/payment_methods.dart`

### دالة `placeOrder()`

```dart
void placeOrder(PaymentMethodModel paymentMethodModel, CartModel cartModel) {
  // 1. تعيين طريقة الدفع
  final paymentMethod = paymentMethodModel.paymentMethods
      .firstWhere((item) => item.id == selectedId);
  
  cartModel.setPaymentMethod(paymentMethod);
  
  // 2. استدعاء placeOrder من Framework
  Services().widget.placeOrder(
    context,
    cartModel: cartModel,
    onLoading: widget.onLoading,
    paymentMethod: paymentMethod,
    success: (Order? order) async {
      if (order != null) {
        // معالجة المنتجات المحجوزة (Bookings)
        for (var item in order.lineItems) {
          var product = cartModel.getProductById(item.productId!);
          if (product?.bookingInfo != null) {
            product!.bookingInfo!.idOrder = order.id;
            var booking = await createBooking(product.bookingInfo)!;
          }
        }
        widget.onFinish!(order);
      }
      widget.onLoading?.call(false);
      isPaying = false;
    },
    error: (message) {
      widget.onLoading?.call(false);
      if (message != null) {
        Tools.showSnackBar(ScaffoldMessenger.of(context), message);
      }
      isPaying = false;
    },
  );
}
```

### أنواع طرق الدفع

```dart
// 1. الدفع عند الاستلام (COD)
if (paymentMethod.id == 'cod') {
  createOrder(context, cod: true, ...);
  return;
}

// 2. المحفظة الإلكترونية (Wallet)
if (paymentMethod.id == 'wallet') {
  createOrder(context, cod: true, ...);
  // معالجة الدفع من المحفظة
  Provider.of<WalletModel>(context, listen: false)
      .processPayment(order.id!, user.cookie!);
  return;
}

// 3. التحويل البنكي (BACS)
if (paymentMethod.id == 'bacs') {
  createOrder(context, bacs: true, ...);
  return;
}

// 4. طرق الدفع الأخرى (Paymob, Stripe, etc)
// يتم فتح WebView
makePaymentWebview(context, params, ...);
```

---

## 📦 المرحلة 4: إنشاء الطلب

### الملف: `lib/frameworks/woocommerce/index.dart`

### دالة `createOrder()`

```dart
@override
Future<void> createOrder(BuildContext context, {
  Function? onLoading,
  Function? success,
  Function? error,
  bool paid = false,
  bool cod = false,
  bool bacs = false,
  String transactionId = ''
}) async {
  final cartModel = Provider.of<CartModel>(context, listen: false);
  final userModel = Provider.of<UserModel>(context, listen: false);

  try {
    // 1. استدعاء API لإنشاء الطلب
    final order = await Services().api.createOrder(
      cartModel: cartModel,
      user: userModel,
      paid: paid,
      transactionId: transactionId
    )!;

    // 2. تحديث حالة الطلب حسب طريقة الدفع
    if (bacs) {
      await Services().api.updateOrder(
        order.id,
        status: 'on-hold',
        token: userModel.user != null ? userModel.user!.cookie : null
      );
    }
    
    if (cod && kPaymentConfig.updateOrderStatus) {
      await Services().api.updateOrder(
        order.id,
        status: 'processing',
        token: userModel.user != null ? userModel.user!.cookie : null
      );
    }
    
    // 3. حفظ الطلب محليًا للضيوف
    if (!isLoggedIn) {
      var items = UserBox().orders;
      if (items.isNotEmpty) {
        listOrder = items;
      }
      listOrder.add(order.toOrderJson(cartModel, null));
      UserBox().orders = listOrder;
    }
    
    success!(order);
  } catch (e, trace) {
    printLog(e.toString());
    if (error != null) {
      error(e.toString());
    }
  }
}
```

### الملف: `lib/frameworks/woocommerce/services/woo_commerce.dart`

### دالة `createOrder()` - API Call

```dart
@override
Future<Order> createOrder({
  CartModel? cartModel,
  UserModel? user,
  bool? paid,
  String? transactionId
}) async {
  try {
    // 1. تحويل CartModel إلى JSON
    final params = Order()
        .toJson(cartModel!, user!.user != null ? user.user!.id : null, paid);
    
    if (transactionId != null) {
      params['transaction_id'] = transactionId;
    }
    
    print('params $params');

    // 2. إرسال Request
    final response = await httpPost(
      '$domain/wp-json/api/flutter_order/create'.toUri()!,
      body: convert.jsonEncode(params),
      headers: {
        'User-Cookie': user.user != null ? user.user!.cookie! : '',
        'Content-Type': 'application/json'
      }
    );
    
    // 3. معالجة الرد
    var body = convert.jsonDecode(response.body);
    checkExpiredCookie(response);
    
    if (response.statusCode == 201 && body['message'] == null) {
      // معالجة خاصية الشحن
      if (cartModel.shippingMethod == null &&
          kPaymentConfig.enableShipping &&
          body['shipping_lines'].length > 0) {
        body['shipping_lines'][0]['method_title'] = null;
      }
      return Order.fromJson(body);
    } else {
      // معالجة الأخطاء
      if (body['data']?['params'] is Map &&
          body['data']?['params'].isNotEmpty) {
        throw Exception(body['data']?['params'].values.join(' '));
      }
      throw Exception(body['message']);
    }
  } catch (e) {
    rethrow;
  }
}
```

### بنية JSON المرسلة

```json
{
  "set_paid": false,
  "line_items": [
    {
      "product_id": 123,
      "variation_id": 456,
      "quantity": 2,
      "subtotal": "100.00",
      "total": "100.00"
    }
  ],
  "customer_id": 789,
  "currency": "SAR",
  "payment_method": "paymob",
  "payment_method_title": "Paymob",
  "billing": {
    "first_name": "أحمد",
    "last_name": "محمد",
    "address_1": "الرياض",
    "city": "الرياض",
    "state": "الرياض",
    "postcode": "12345",
    "country": "SA",
    "email": "ahmed@example.com",
    "phone": "+966501234567"
  },
  "shipping": {
    "first_name": "أحمد",
    "last_name": "محمد",
    "address_1": "الرياض",
    "city": "الرياض",
    "state": "الرياض",
    "postcode": "12345",
    "country": "SA"
  },
  "shipping_lines": [
    {
      "method_id": "flat_rate",
      "method_title": "الشحن السريع",
      "total": "25.00"
    }
  ],
  "fee_lines": [],
  "coupon_lines": [],
  "customer_note": "ملاحظات العميل"
}
```

### API Request Details

```
POST /wp-json/api/flutter_order/create
Content-Type: application/json
User-Cookie: [user_cookie_token]

Response (201 Created):
{
  "id": 12345,
  "number": "12345",
  "status": "pending",
  "currency": "SAR",
  "total": "125.00",
  "line_items": [...],
  "billing": {...},
  "shipping": {...}
}
```

---

## 🔗 المرحلة 5: الحصول على رابط الدفع

### الملف: `lib/frameworks/woocommerce/services/woo_commerce.dart`

### دالة `getCheckoutUrl()`

```dart
@override
Future<String> getCheckoutUrl(
  Map<String, dynamic> params, 
  String? lang
) async {
  try {
    // 1. تحويل params إلى Base64
    var str = convert.jsonEncode(params);
    var bytes = convert.utf8.encode(str);
    var base64Str = convert.base64.encode(bytes);

    // 2. إرسال Request
    final response = await httpPost(
      '$domain/wp-json/api/flutter_user/checkout'.toUri()!,
      body: convert.jsonEncode({
        'order': base64Str,
      }),
      headers: {'Content-Type': 'application/json'}
    );
    
    var body = convert.jsonDecode(response.body);
    checkExpiredCookie(response);

    // 3. معالجة الرد
    if (response.statusCode == 200) {
      // الحالة 1: إذا كان الرد Map ويحتوي على payment_url
      if (body is Map<String, dynamic>) {
        final paymentUrl = body['payment_url'] ??
            body['redirect_url'] ??
            body['url'] ??
            body['checkout_url'];
        
        if (paymentUrl != null && paymentUrl is String) {
          // رابط Paymob مباشر
          return paymentUrl;
        }
      }

      // الحالة 2: إذا كان الرد String (كود)
      if (body is String) {
        // إذا كان رابط Paymob مباشر
        if (body.contains('paymob.com') || body.contains('unifiedcheckout')) {
          return body;
        }

        // بناء رابط Checkout
        final webParam = UniversalPlatform.isWeb ? '&platform=web' : '';
        
        if (kPaymentConfig.enableOnePageCheckout ||
            kPaymentConfig.nativeOnePageCheckout ||
            kPaymentConfig.guestCheckout ||
            params['token'] == null) {
          
          var checkoutPageSlug = Map<String, dynamic>.from(
            kPaymentConfig.checkoutPageSlug
          );
          String? slug = checkoutPageSlug[lang!];
          slug ??= checkoutPageSlug.values.toList().first;
          slug = slug!.contains('?') ? '$slug&' : '$slug?';
          
          final finalUrl = '$domain/${slug}code=$body&mobile=true$webParam&mobile=1';
          return finalUrl;
        } else {
          final finalUrl = '$domain/mstore-checkout?code=$body&mobile=true$webParam&mobile=1';
          return finalUrl;
        }
      }
      
      // خطأ
      var message = body is Map ? body['message'] : body.toString();
      throw Exception(message ?? S.current.canNotSaveOrder);
    } else {
      var message = body is Map ? body['message'] : body.toString();
      throw Exception(message ?? S.current.canNotSaveOrder);
    }
  } catch (err) {
    rethrow;
  }
}
```

### API Request Details

```
POST /wp-json/api/flutter_user/checkout
Content-Type: application/json

Request Body:
{
  "order": "eyJzZXRfcGFpZCI6ZmFsc2UsImxpbmVfaXRlbXMiOlt7InByb2R1Y3RfaWQiOjEyMywidmFyaWF0aW9uX2lkIjo0NTYsInF1YW50aXR5IjoyfV0sImN1c3RvbWVyX2lkIjo3ODksImN1cnJlbmN5IjoiU0FSIn0="
}

Response (200 OK):
// الحالة 1: رابط Paymob مباشر
"https://accept.paymob.com/api/acceptance/iframes/123456?payment_token=abc123"

// الحالة 2: كود للتحقق
"ABC123XYZ"

// الحالة 3: JSON مع payment_url
{
  "payment_url": "https://accept.paymob.com/api/acceptance/iframes/123456?payment_token=abc123",
  "order_id": 12345
}
```

---

## 🌐 المرحلة 6: WebView والدفع

### ما هو WebView؟

**WebView** هو مكون في Flutter يعرض صفحات الويب داخل التطبيق. يعمل كـ browser مصغر داخل التطبيق.

### الملف: `lib/screens/checkout/payment_webview_screen.dart`

### بنية PaymentWebview

```dart
class PaymentWebview extends StatefulWidget {
  final String? url;           // رابط الدفع
  final Function? onFinish;     // callback عند النجاح
  final Function? onClose;      // callback عند الإغلاق
  final String? token;          // token المستخدم
}
```

### دالة `build()`

```dart
@override
Widget build(BuildContext context) {
  return Scaffold(
    appBar: AppBar(
      title: Text('الدفع'),
      leading: IconButton(
        icon: Icon(Icons.close),
        onPressed: () {
          widget.onClose?.call();
          Navigator.of(context).pop();
        },
      ),
    ),
    body: WebView(
      initialUrl: widget.url,
      javascriptMode: JavascriptMode.unrestricted,
      onPageStarted: (String url) {
        print('[PaymentWebview] Page started: $url');
      },
      onPageFinished: (String url) {
        print('[PaymentWebview] Page finished: $url');
      },
      onWebViewCreated: (WebViewController controller) {
        _webViewController = controller;
      },
      navigationDelegate: (NavigationRequest request) {
        // مراقبة تغييرات URL
        handleUrlChanged(request.url);
        
        // السماح بالتنقل
        return NavigationDecision.navigate;
      },
    ),
  );
}
```

### كيف يعمل WebView في Flutter؟

1. **WebView Widget**: يعرض صفحة HTML داخل التطبيق
2. **NavigationDelegate**: يراقب تغييرات URL
3. **JavaScript**: يمكن تفعيل JavaScript للتفاعل مع الصفحة
4. **Cookies**: يحتفظ بـ cookies الجلسة

### دالة `makePaymentWebview()`

```dart
Future<void> makePaymentWebview(
  context, 
  Map<String, dynamic> params,
  Function? onLoading, 
  Function? success, 
  Function? error
) async {
  try {
    onLoading!(true);

    // 1. الحصول على رابط الدفع
    var url = await Services().api.getCheckoutUrl(
      params, 
      Provider.of<AppModel>(context, listen: false).langCode
    )!;
    
    print('url is $url');
    onLoading(false);
    
    // 2. فتح WebView
    await Navigator.push(
      context,
      MaterialPageRoute(
        builder: (context) => PaymentWebview(
          url: url,
          onFinish: (number) {
            // 3. عند النجاح، إنشاء Order object
            success!(number != null ? Order(number: number) : null);
          }
        )
      ),
    );
  } catch (e, trace) {
    error!(e.toString());
    printLog(trace.toString());
  }
}
```

---

## ✅ المرحلة 7: اكتشاف نجاح الدفع

### الملف: `lib/screens/checkout/payment_webview_screen.dart`

### دالة `handleUrlChanged()`

```dart
void handleUrlChanged(String url) {
  if (url.isEmpty || _hasProcessedSuccess) {
    return;
  }

  print('[PaymentWebview] 🔄 URL changed: $url');

  final domain = Services().api.domain;
  final uri = Uri.tryParse(url);
  if (uri == null) return;

  // التحقق من العودة للموقع
  final currentDomain = uri.host.toLowerCase();
  final domainHost = domain.isNotEmpty
      ? domain.split('://').last.split('/').first.toLowerCase()
      : '';
  final isBackOnSite = domain.isNotEmpty &&
      (url.toLowerCase().contains(domainHost) ||
          currentDomain.contains(domainHost));

  // 1. WooCommerce Success URL
  if (url.contains('/order-received/')) {
    final items = url.split('/order-received/');
    if (items.length > 1) {
      orderId = items[1].split('/')[0].split('?')[0];
      _completePayment();
      return;
    }
  }

  // 2. Paymob WooCommerce Callback
  if (uri != null &&
      uri.queryParameters.containsKey('wc-api') &&
      uri.queryParameters['wc-api'] == 'paymob_callback') {
    
    // استخراج order ID
    orderId = uri.queryParameters['order_id'] ??
        uri.queryParameters['orderId'] ??
        uri.queryParameters['order'] ??
        uri.queryParameters['merchant_order_id'] ??
        '0';

    // التحقق من النجاح
    final isSuccess = uri.queryParameters['success'] == 'true' ||
        uri.queryParameters['status'] == 'success' ||
        uri.queryParameters['result'] == 'SUCCESS' ||
        uri.queryParameters['txn_response_code'] == 'APPROVED' ||
        uri.queryParameters['payment_status'] == 'success' ||
        !uri.queryParameters.containsKey('error');

    if (isSuccess) {
      _completePayment();
      return;
    }
  }

  // 3. العودة للموقع مع success parameters
  if (isBackOnSite && uri != null) {
    final hasSuccessParam = uri.queryParameters.containsKey('success') ||
        uri.queryParameters.containsKey('status') ||
        uri.queryParameters.containsKey('result') ||
        uri.queryParameters.containsKey('payment_status');

    final isSuccessValue = uri.queryParameters['success'] == 'true' ||
        uri.queryParameters['status'] == 'success' ||
        uri.queryParameters['result'] == 'SUCCESS' ||
        uri.queryParameters['payment_status'] == 'success' ||
        uri.queryParameters['txn_response_code'] == 'APPROVED';

    if (hasSuccessParam && isSuccessValue) {
      orderId = uri.queryParameters['order_id'] ??
          uri.queryParameters['orderId'] ??
          uri.queryParameters['order'] ??
          '0';
      _completePayment();
      return;
    }
  }
}
```

### دالة `_completePayment()`

```dart
void _completePayment() {
  if (_hasProcessedSuccess) {
    return; // تم المعالجة مسبقًا
  }

  if (orderId == null || orderId!.isEmpty) {
    orderId = '0';
  }

  _hasProcessedSuccess = true;
  _timeoutTimer?.cancel();

  print('[PaymentWebview] ✅✅✅ PAYMENT COMPLETED SUCCESSFULLY! ✅✅✅');
  print('[PaymentWebview] Order ID: $orderId');

  // استدعاء callback
  widget.onFinish?.call(orderId);

  // إغلاق WebView
  if (kPaymentConfig.showWebviewCheckoutSuccessScreen) {
    if (mounted) {
      Navigator.of(context).pop();
    }
  }
}
```

### أنماط URL للنجاح

```
1. WooCommerce:
   https://example.com/checkout/order-received/12345/?key=wc_order_abc123

2. Paymob Callback:
   https://example.com/?wc-api=paymob_callback&order_id=12345&success=true

3. Generic Success:
   https://example.com/checkout/success?order_id=12345&success=true

4. Paymob Direct:
   https://accept.paymob.com/api/acceptance/iframes/123456?payment_token=abc123
   → ثم redirect إلى:
   https://example.com/?wc-api=paymob_callback&order_id=12345&success=true
```

---

## 🔧 إضافة طريقة دفع جديدة (Paymob مثال)

### الخطوة 1: إضافة Payment Method في Backend (WordPress)

#### ملف WordPress Plugin

```php
<?php
/**
 * Plugin Name: Paymob Payment Gateway
 * Description: طريقة دفع Paymob للتطبيق
 */

// إضافة Payment Gateway
add_filter('woocommerce_payment_gateways', 'add_paymob_gateway');

function add_paymob_gateway($gateways) {
    $gateways[] = 'WC_Paymob_Gateway';
    return $gateways;
}

// تعريف Payment Gateway Class
class WC_Paymob_Gateway extends WC_Payment_Gateway {
    
    public function __construct() {
        $this->id = 'paymob';
        $this->method_title = 'Paymob';
        $this->method_description = 'طريقة دفع Paymob';
        $this->has_fields = false;
        
        // Load settings
        $this->init_form_fields();
        $this->init_settings();
        
        // Settings
        $this->title = $this->get_option('title');
        $this->description = $this->get_option('description');
        $this->enabled = $this->get_option('enabled');
        $this->api_key = $this->get_option('api_key');
        $this->integration_id = $this->get_option('integration_id');
        $this->hmac_secret = $this->get_option('hmac_secret');
        
        // Hooks
        add_action('woocommerce_update_options_payment_gateways_' . $this->id, 
            array($this, 'process_admin_options'));
        add_action('woocommerce_api_paymob_callback', array($this, 'handle_callback'));
    }
    
    public function init_form_fields() {
        $this->form_fields = array(
            'enabled' => array(
                'title' => 'تفعيل',
                'type' => 'checkbox',
                'label' => 'تفعيل طريقة دفع Paymob',
                'default' => 'no'
            ),
            'title' => array(
                'title' => 'العنوان',
                'type' => 'text',
                'default' => 'Paymob'
            ),
            'api_key' => array(
                'title' => 'API Key',
                'type' => 'text'
            ),
            'integration_id' => array(
                'title' => 'Integration ID',
                'type' => 'text'
            ),
            'hmac_secret' => array(
                'title' => 'HMAC Secret',
                'type' => 'text'
            )
        );
    }
    
    public function process_payment($order_id) {
        $order = wc_get_order($order_id);
        
        // 1. الحصول على Payment Token من Paymob
        $payment_token = $this->get_payment_token($order);
        
        if (!$payment_token) {
            wc_add_notice('خطأ في الحصول على رمز الدفع', 'error');
            return array('result' => 'fail');
        }
        
        // 2. بناء رابط الدفع
        $payment_url = "https://accept.paymob.com/api/acceptance/iframes/" . 
                      $this->integration_id . 
                      "?payment_token=" . $payment_token;
        
        // 3. حفظ payment_token في Order Meta
        update_post_meta($order_id, '_paymob_payment_token', $payment_token);
        
        // 4. إرجاع رابط الدفع
        return array(
            'result' => 'success',
            'redirect' => $payment_url
        );
    }
    
    private function get_payment_token($order) {
        // 1. الحصول على Auth Token
        $auth_response = wp_remote_post('https://accept.paymob.com/api/auth/tokens', array(
            'body' => json_encode(array(
                'api_key' => $this->api_key
            )),
            'headers' => array(
                'Content-Type' => 'application/json'
            )
        ));
        
        $auth_data = json_decode(wp_remote_retrieve_body($auth_response), true);
        $auth_token = $auth_data['token'] ?? null;
        
        if (!$auth_token) {
            return false;
        }
        
        // 2. إنشاء Order في Paymob
        $order_response = wp_remote_post('https://accept.paymob.com/api/ecommerce/orders', array(
            'body' => json_encode(array(
                'auth_token' => $auth_token,
                'delivery_needed' => 'false',
                'amount_cents' => (int)($order->get_total() * 100),
                'currency' => 'EGP',
                'merchant_order_id' => $order->get_id(),
                'items' => array()
            )),
            'headers' => array(
                'Content-Type' => 'application/json'
            )
        ));
        
        $order_data = json_decode(wp_remote_retrieve_body($order_response), true);
        $paymob_order_id = $order_data['id'] ?? null;
        
        if (!$paymob_order_id) {
            return false;
        }
        
        // 3. الحصول على Payment Key
        $payment_key_response = wp_remote_post('https://accept.paymob.com/api/acceptance/payment_keys', array(
            'body' => json_encode(array(
                'auth_token' => $auth_token,
                'amount_cents' => (int)($order->get_total() * 100),
                'expiration' => 3600,
                'order_id' => $paymob_order_id,
                'billing_data' => array(
                    'apartment' => 'NA',
                    'email' => $order->get_billing_email(),
                    'floor' => 'NA',
                    'first_name' => $order->get_billing_first_name(),
                    'street' => $order->get_billing_address_1(),
                    'building' => 'NA',
                    'phone_number' => $order->get_billing_phone(),
                    'shipping_method' => 'NA',
                    'postal_code' => $order->get_billing_postcode(),
                    'city' => $order->get_billing_city(),
                    'country' => $order->get_billing_country(),
                    'last_name' => $order->get_billing_last_name(),
                    'state' => $order->get_billing_state()
                ),
                'currency' => 'EGP',
                'integration_id' => (int)$this->integration_id
            )),
            'headers' => array(
                'Content-Type' => 'application/json'
            )
        ));
        
        $payment_key_data = json_decode(wp_remote_retrieve_body($payment_key_response), true);
        return $payment_key_data['token'] ?? null;
    }
    
    public function handle_callback() {
        // التحقق من HMAC
        $hmac = $_GET['hmac'] ?? '';
        $order_id = $_GET['order_id'] ?? 0;
        $success = $_GET['success'] ?? 'false';
        
        $order = wc_get_order($order_id);
        
        if (!$order) {
            wp_die('Order not found');
        }
        
        // التحقق من HMAC
        $calculated_hmac = hash_hmac('sha512', 
            $order_id . $success, 
            $this->hmac_secret
        );
        
        if ($hmac !== $calculated_hmac) {
            wp_die('Invalid HMAC');
        }
        
        // تحديث حالة الطلب
        if ($success === 'true') {
            $order->payment_complete();
            $order->add_order_note('تم الدفع بنجاح عبر Paymob');
            wc_reduce_stock_levels($order_id);
        } else {
            $order->update_status('failed', 'فشل الدفع عبر Paymob');
        }
        
        // Redirect
        wp_redirect($order->get_checkout_order_received_url());
        exit;
    }
}
```

### الخطوة 2: تعديل API Endpoint في WordPress

#### ملف: `wp-content/plugins/flutter-woo/api/flutter_user/checkout.php`

```php
<?php
/**
 * API Endpoint: /wp-json/api/flutter_user/checkout
 */

add_action('rest_api_init', function () {
    register_rest_route('api/flutter_user', '/checkout', array(
        'methods' => 'POST',
        'callback' => 'flutter_checkout',
        'permission_callback' => '__return_true'
    ));
});

function flutter_checkout($request) {
    $params = json_decode($request->get_body(), true);
    $order_data = base64_decode($params['order']);
    $order_json = json_decode($order_data, true);
    
    // إنشاء Order في WooCommerce
    $order = wc_create_order();
    
    // إضافة المنتجات
    foreach ($order_json['line_items'] as $item) {
        $order->add_product(
            wc_get_product($item['product_id']),
            $item['quantity']
        );
    }
    
    // إضافة العنوان
    if (isset($order_json['billing'])) {
        $order->set_billing_address_1($order_json['billing']['address_1']);
        $order->set_billing_city($order_json['billing']['city']);
        $order->set_billing_country($order_json['billing']['country']);
        $order->set_billing_email($order_json['billing']['email']);
        $order->set_billing_phone($order_json['billing']['phone']);
    }
    
    // تعيين طريقة الدفع
    $payment_method = $order_json['payment_method'] ?? 'paymob';
    $order->set_payment_method($payment_method);
    $order->set_payment_method_title($order_json['payment_method_title'] ?? 'Paymob');
    
    // حفظ الطلب
    $order->save();
    
    // إذا كانت طريقة الدفع Paymob
    if ($payment_method === 'paymob') {
        $gateway = new WC_Paymob_Gateway();
        $result = $gateway->process_payment($order->get_id());
        
        if ($result['result'] === 'success') {
            return array(
                'payment_url' => $result['redirect'],
                'order_id' => $order->get_id()
            );
        }
    }
    
    // للطرق الأخرى، إرجاع كود
    return generate_checkout_code($order->get_id());
}

function generate_checkout_code($order_id) {
    // إنشاء كود فريد
    $code = wp_generate_password(32, false);
    
    // حفظ الكود في Transient
    set_transient('checkout_code_' . $code, $order_id, 3600);
    
    return $code;
}
```

### الخطوة 3: إضافة Payment Method في Flutter

#### ملف: `lib/frameworks/woocommerce/index.dart`

```dart
@override
void placeOrder(context, {
  CartModel? cartModel,
  PaymentMethod? paymentMethod,
  Function? onLoading,
  Function? success,
  Function? error
}) {
  Provider.of<CartModel>(context, listen: false)
      .setPaymentMethod(paymentMethod);

  final user = Provider.of<UserModel>(context, listen: false).user;

  // إضافة حالة Paymob
  if (paymentMethod!.id == 'paymob') {
    var params = Order().toJson(cartModel!, user?.id, true, context: context);
    params['token'] = user?.cookie;
    makePaymentWebview(context, params, onLoading, success, error);
    return;
  }

  // باقي الطرق...
}
```

### الخطوة 4: تحديث Payment Methods Widget

#### ملف: `lib/screens/checkout/widgets/payment_methods.dart`

```dart
void placeOrder(PaymentMethodModel paymentMethodModel, CartModel cartModel) {
  final paymentMethod = paymentMethodModel.paymentMethods
      .firstWhere((item) => item.id == selectedId);
  
  // إضافة معالجة Paymob
  if (paymentMethod.id == 'paymob') {
    Services().widget.placeOrder(
      context,
      cartModel: cartModel,
      onLoading: widget.onLoading,
      paymentMethod: paymentMethod,
      success: (Order? order) async {
        if (order != null) {
          widget.onFinish!(order);
        }
        widget.onLoading?.call(false);
        isPaying = false;
      },
      error: (message) {
        widget.onLoading?.call(false);
        if (message != null) {
          Tools.showSnackBar(ScaffoldMessenger.of(context), message);
        }
        isPaying = false;
      },
    );
    return;
  }
  
  // باقي الطرق...
}
```

---

## 📡 API Endpoints المرجعية

### 1. إنشاء الطلب

```
POST /wp-json/api/flutter_order/create
Content-Type: application/json
User-Cookie: [user_cookie_token]

Request Body:
{
  "set_paid": false,
  "line_items": [...],
  "customer_id": 123,
  "currency": "SAR",
  "payment_method": "paymob",
  "billing": {...},
  "shipping": {...}
}

Response (201 Created):
{
  "id": 12345,
  "number": "12345",
  "status": "pending",
  "total": "125.00"
}
```

### 2. الحصول على رابط الدفع

```
POST /wp-json/api/flutter_user/checkout
Content-Type: application/json

Request Body:
{
  "order": "base64_encoded_order_data"
}

Response (200 OK):
// الحالة 1: رابط مباشر
"https://accept.paymob.com/api/acceptance/iframes/123456?payment_token=abc123"

// الحالة 2: JSON
{
  "payment_url": "https://accept.paymob.com/api/acceptance/iframes/123456?payment_token=abc123",
  "order_id": 12345
}

// الحالة 3: كود
"ABC123XYZ"
```

### 3. تحديث حالة الطلب

```
POST /wp-json/api/flutter_order/update/{order_id}
Content-Type: application/json
User-Cookie: [user_cookie_token]

Request Body:
{
  "status": "processing"
}

Response (200 OK):
{
  "id": 12345,
  "status": "processing"
}
```

### 4. Paymob Callback

```
GET /?wc-api=paymob_callback&order_id=12345&success=true&hmac=abc123

Response:
Redirect to: /checkout/order-received/12345/
```

---

## 🔐 الأمان والتحقق

### 1. Cookie Authentication

```dart
// إرسال Cookie في Header
headers: {
  'User-Cookie': user.cookie!,
  'Content-Type': 'application/json'
}
```

### 2. HMAC Verification (Paymob)

```php
$hmac = hash_hmac('sha512', $order_id . $success, $hmac_secret);
if ($hmac !== $_GET['hmac']) {
    // Invalid request
}
```

### 3. Base64 Encoding

```dart
// تشفير بيانات الطلب
var str = convert.jsonEncode(params);
var bytes = convert.utf8.encode(str);
var base64Str = convert.base64.encode(bytes);
```

---

## 📝 ملاحظات مهمة

1. **WebView Timeout**: يتم تعيين timeout 10 دقائق لمنع التحميل اللانهائي
2. **Duplicate Processing**: يتم التحقق من `_hasProcessedSuccess` لمنع المعالجة المكررة
3. **Error Handling**: جميع الـ API calls محاطة بـ try-catch
4. **Local Storage**: يتم حفظ السلة والطلبات محليًا للضيوف
5. **State Management**: استخدام Provider لإدارة الحالة

---

## 🎯 الخلاصة

1. **السلة**: حفظ محلي في Flutter + Hive
2. **Checkout**: تحويل السلة إلى JSON وإرسالها للـ API
3. **إنشاء الطلب**: POST إلى `/flutter_order/create`
4. **رابط الدفع**: POST إلى `/flutter_user/checkout`
5. **WebView**: عرض صفحة الدفع
6. **اكتشاف النجاح**: مراقبة URL changes
7. **إكمال الدفع**: تنظيف السلة وعرض النجاح

---
