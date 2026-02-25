# 📚 Complete Documentation: Payment Flow from Cart to Success
## Flutter E-Commerce - WooCommerce Integration

---

## 📋 Table of Contents

- [Architecture Overview](#-architecture-overview)
- [Phase 1: Adding Product to Cart](#-phase-1-adding-product-to-cart)
- [Phase 2: Checkout Process](#-phase-2-checkout-process)
- [Phase 3: Payment Method Selection](#-phase-3-payment-method-selection)
- [Phase 4: Order Creation](#-phase-4-order-creation)
- [Phase 5: Getting Payment URL](#-phase-5-getting-payment-url)
- [Phase 6: WebView and Payment](#-phase-6-webview-and-payment)
- [Phase 7: Payment Success Detection](#-phase-7-payment-success-detection)
- [Adding New Payment Method (Paymob Example)](#-adding-new-payment-method-paymob-example)
- [API Endpoints Reference](#-api-endpoints-reference)

---

## 🏗️ Architecture Overview

### Technical Architecture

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

### Main Components

1. **CartModel**: Local cart management in Flutter
2. **WooCommerceService**: API communication layer
3. **PaymentWebview**: WebView to display payment page
4. **Order Model**: Order data model

---

## 🛒 Phase 1: Adding Product to Cart

### Related Files

- `lib/models/cart/cart_model_woo.dart`
- `lib/models/cart/mixin/local_mixin.dart`

### Core Code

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
  // 1. Create unique product key
  var key = product.id.toString();
  
  // If product has variation
  if (variation != null) {
    if (variation.id != null) {
      key += '-${variation.id}';
    }
    // Add variation attributes to key
    for (var attribute in variation.attributes) {
      if (attribute.id == null) {
        key += '-${attribute.name!}${attribute.option!}';
      }
    }
  }
  
  // 2. Calculate total quantity
  var total = !productsInCart.containsKey(key)
      ? quantity
      : productsInCart[key]! + quantity!;
  
  // 3. Check stock availability
  var stockQuantity = variation == null 
      ? product.stockQuantity 
      : variation.stockQuantity;
  
  // 4. Check stock management
  if (!product.manageStock) {
    productsInCart[key] = total;
  } else {
    // Check quantity availability
    if (total > stockQuantity && !product.backordersAllowed) {
      return 'Available quantity: $stockQuantity';
    }
    productsInCart[key] = total;
  }
  
  // 5. Save product to cart
  item[key] = product;
  if (variation != null) {
    productVariationInCart[key] = variation;
  }
  
  // 6. Save locally (Local Storage)
  if (isSaveLocal) {
    saveCartToLocal(
      product: product,
      quantity: quantity,
      variation: variation,
    );
  }
  
  // 7. Notify UI of update
  notifyListeners();
  
  return ''; // Success
}
```

### Local Storage

```dart
// Save to UserBox (Hive Database)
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

### Data Structure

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

## 🛍️ Phase 2: Checkout Process

### File: `lib/frameworks/woocommerce/index.dart`

### `doCheckout()` Function

```dart
@override
Future<void> doCheckout(BuildContext context, {
  Function? success, 
  Function? error, 
  Function? loading
}) async {
  final cartModel = Provider.of<CartModel>(context, listen: false);
  final userModel = Provider.of<UserModel>(context, listen: false);

  // If One Page Checkout is enabled
  if (kPaymentConfig.enableOnePageCheckout) {
    loading!(true);
    
    // 1. Convert cart to JSON
    var params = Order().toJson(
      cartModel, 
      userModel.user != null ? userModel.user!.id : null, 
      true,
      context: context
    );
    params['token'] = userModel.user != null ? userModel.user!.cookie : null;
    
    // 2. Get payment URL
    var url = await Services().api.getCheckoutUrl(
      params, 
      Provider.of<AppModel>(context, listen: false).langCode
    )!;
    
    loading(false);

    // 3. Open WebView for payment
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
    
    // 4. After successful payment
    if (orderNum != null) {
      cartModel.clearCart(); // Clear cart
      
      // Show success screen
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

  // If not One Page Checkout
  success!(); // Navigate to regular Checkout screen
}
```

---

## 💳 Phase 3: Payment Method Selection

### File: `lib/screens/checkout/widgets/payment_methods.dart`

### `placeOrder()` Function

```dart
void placeOrder(PaymentMethodModel paymentMethodModel, CartModel cartModel) {
  // 1. Set payment method
  final paymentMethod = paymentMethodModel.paymentMethods
      .firstWhere((item) => item.id == selectedId);
  
  cartModel.setPaymentMethod(paymentMethod);
  
  // 2. Call placeOrder from Framework
  Services().widget.placeOrder(
    context,
    cartModel: cartModel,
    onLoading: widget.onLoading,
    paymentMethod: paymentMethod,
    success: (Order? order) async {
      if (order != null) {
        // Handle booking products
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

### Payment Method Types

```dart
// 1. Cash on Delivery (COD)
if (paymentMethod.id == 'cod') {
  createOrder(context, cod: true, ...);
  return;
}

// 2. Wallet Payment
if (paymentMethod.id == 'wallet') {
  createOrder(context, cod: true, ...);
  // Process wallet payment
  Provider.of<WalletModel>(context, listen: false)
      .processPayment(order.id!, user.cookie!);
  return;
}

// 3. Bank Transfer (BACS)
if (paymentMethod.id == 'bacs') {
  createOrder(context, bacs: true, ...);
  return;
}

// 4. Other payment methods (Paymob, Stripe, etc)
// Open WebView
makePaymentWebview(context, params, ...);
```

---

## 📦 Phase 4: Order Creation

### File: `lib/frameworks/woocommerce/index.dart`

### `createOrder()` Function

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
    // 1. Call API to create order
    final order = await Services().api.createOrder(
      cartModel: cartModel,
      user: userModel,
      paid: paid,
      transactionId: transactionId
    )!;

    // 2. Update order status based on payment method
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
    
    // 3. Save order locally for guests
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

### File: `lib/frameworks/woocommerce/services/woo_commerce.dart`

### `createOrder()` - API Call

```dart
@override
Future<Order> createOrder({
  CartModel? cartModel,
  UserModel? user,
  bool? paid,
  String? transactionId
}) async {
  try {
    // 1. Convert CartModel to JSON
    final params = Order()
        .toJson(cartModel!, user!.user != null ? user.user!.id : null, paid);
    
    if (transactionId != null) {
      params['transaction_id'] = transactionId;
    }
    
    print('params $params');

    // 2. Send Request
    final response = await httpPost(
      '$domain/wp-json/api/flutter_order/create'.toUri()!,
      body: convert.jsonEncode(params),
      headers: {
        'User-Cookie': user.user != null ? user.user!.cookie! : '',
        'Content-Type': 'application/json'
      }
    );
    
    // 3. Process response
    var body = convert.jsonDecode(response.body);
    checkExpiredCookie(response);
    
    if (response.statusCode == 201 && body['message'] == null) {
      // Handle shipping
      if (cartModel.shippingMethod == null &&
          kPaymentConfig.enableShipping &&
          body['shipping_lines'].length > 0) {
        body['shipping_lines'][0]['method_title'] = null;
      }
      return Order.fromJson(body);
    } else {
      // Handle errors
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

### JSON Structure Sent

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
    "first_name": "John",
    "last_name": "Doe",
    "address_1": "Riyadh",
    "city": "Riyadh",
    "state": "Riyadh",
    "postcode": "12345",
    "country": "SA",
    "email": "john@example.com",
    "phone": "+966501234567"
  },
  "shipping": {
    "first_name": "John",
    "last_name": "Doe",
    "address_1": "Riyadh",
    "city": "Riyadh",
    "state": "Riyadh",
    "postcode": "12345",
    "country": "SA"
  },
  "shipping_lines": [
    {
      "method_id": "flat_rate",
      "method_title": "Fast Shipping",
      "total": "25.00"
    }
  ],
  "fee_lines": [],
  "coupon_lines": [],
  "customer_note": "Customer notes"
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

## 🔗 Phase 5: Getting Payment URL

### File: `lib/frameworks/woocommerce/services/woo_commerce.dart`

### `getCheckoutUrl()` Function

```dart
@override
Future<String> getCheckoutUrl(
  Map<String, dynamic> params, 
  String? lang
) async {
  try {
    // 1. Convert params to Base64
    var str = convert.jsonEncode(params);
    var bytes = convert.utf8.encode(str);
    var base64Str = convert.base64.encode(bytes);

    // 2. Send Request
    final response = await httpPost(
      '$domain/wp-json/api/flutter_user/checkout'.toUri()!,
      body: convert.jsonEncode({
        'order': base64Str,
      }),
      headers: {'Content-Type': 'application/json'}
    );
    
    var body = convert.jsonDecode(response.body);
    checkExpiredCookie(response);

    // 3. Process response
    if (response.statusCode == 200) {
      // Case 1: If response is Map and contains payment_url
      if (body is Map<String, dynamic>) {
        final paymentUrl = body['payment_url'] ??
            body['redirect_url'] ??
            body['url'] ??
            body['checkout_url'];
        
        if (paymentUrl != null && paymentUrl is String) {
          // Direct Paymob URL
          return paymentUrl;
        }
      }

      // Case 2: If response is String (code)
      if (body is String) {
        // If it's a direct Paymob URL
        if (body.contains('paymob.com') || body.contains('unifiedcheckout')) {
          return body;
        }

        // Build checkout URL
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
      
      // Error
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
// Case 1: Direct Paymob URL
"https://accept.paymob.com/api/acceptance/iframes/123456?payment_token=abc123"

// Case 2: Verification code
"ABC123XYZ"

// Case 3: JSON with payment_url
{
  "payment_url": "https://accept.paymob.com/api/acceptance/iframes/123456?payment_token=abc123",
  "order_id": 12345
}
```

---

## 🌐 Phase 6: WebView and Payment

### What is WebView?

**WebView** is a Flutter component that displays web pages inside the app. It works as a mini browser within the application.

### File: `lib/screens/checkout/payment_webview_screen.dart`

### PaymentWebview Structure

```dart
class PaymentWebview extends StatefulWidget {
  final String? url;           // Payment URL
  final Function? onFinish;    // Callback on success
  final Function? onClose;     // Callback on close
  final String? token;         // User token
}
```

### `build()` Function

```dart
@override
Widget build(BuildContext context) {
  return Scaffold(
    appBar: AppBar(
      title: Text('Payment'),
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
        // Monitor URL changes
        handleUrlChanged(request.url);
        
        // Allow navigation
        return NavigationDecision.navigate;
      },
    ),
  );
}
```

### How WebView Works in Flutter?

1. **WebView Widget**: Displays HTML page inside the app
2. **NavigationDelegate**: Monitors URL changes
3. **JavaScript**: Can enable JavaScript for page interaction
4. **Cookies**: Maintains session cookies

### `makePaymentWebview()` Function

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

    // 1. Get payment URL
    var url = await Services().api.getCheckoutUrl(
      params, 
      Provider.of<AppModel>(context, listen: false).langCode
    )!;
    
    print('url is $url');
    onLoading(false);
    
    // 2. Open WebView
    await Navigator.push(
      context,
      MaterialPageRoute(
        builder: (context) => PaymentWebview(
          url: url,
          onFinish: (number) {
            // 3. On success, create Order object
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

## ✅ Phase 7: Payment Success Detection

### File: `lib/screens/checkout/payment_webview_screen.dart`

### `handleUrlChanged()` Function

```dart
void handleUrlChanged(String url) {
  if (url.isEmpty || _hasProcessedSuccess) {
    return;
  }

  print('[PaymentWebview] 🔄 URL changed: $url');

  final domain = Services().api.domain;
  final uri = Uri.tryParse(url);
  if (uri == null) return;

  // Check if back on site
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
    
    // Extract order ID
    orderId = uri.queryParameters['order_id'] ??
        uri.queryParameters['orderId'] ??
        uri.queryParameters['order'] ??
        uri.queryParameters['merchant_order_id'] ??
        '0';

    // Check success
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

  // 3. Back on site with success parameters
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

### `_completePayment()` Function

```dart
void _completePayment() {
  if (_hasProcessedSuccess) {
    return; // Already processed
  }

  if (orderId == null || orderId!.isEmpty) {
    orderId = '0';
  }

  _hasProcessedSuccess = true;
  _timeoutTimer?.cancel();

  print('[PaymentWebview] ✅✅✅ PAYMENT COMPLETED SUCCESSFULLY! ✅✅✅');
  print('[PaymentWebview] Order ID: $orderId');

  // Call callback
  widget.onFinish?.call(orderId);

  // Close WebView
  if (kPaymentConfig.showWebviewCheckoutSuccessScreen) {
    if (mounted) {
      Navigator.of(context).pop();
    }
  }
}
```

### Success URL Patterns

```
1. WooCommerce:
   https://example.com/checkout/order-received/12345/?key=wc_order_abc123

2. Paymob Callback:
   https://example.com/?wc-api=paymob_callback&order_id=12345&success=true

3. Generic Success:
   https://example.com/checkout/success?order_id=12345&success=true

4. Paymob Direct:
   https://accept.paymob.com/api/acceptance/iframes/123456?payment_token=abc123
   → Then redirect to:
   https://example.com/?wc-api=paymob_callback&order_id=12345&success=true
```

---

## 🔧 Adding New Payment Method (Paymob Example)

### Step 1: Add Payment Method in Backend (WordPress)

#### WordPress Plugin File

```php
<?php
/**
 * Plugin Name: Paymob Payment Gateway
 * Description: Paymob payment method for the app
 */

// Add Payment Gateway
add_filter('woocommerce_payment_gateways', 'add_paymob_gateway');

function add_paymob_gateway($gateways) {
    $gateways[] = 'WC_Paymob_Gateway';
    return $gateways;
}

// Define Payment Gateway Class
class WC_Paymob_Gateway extends WC_Payment_Gateway {
    
    public function __construct() {
        $this->id = 'paymob';
        $this->method_title = 'Paymob';
        $this->method_description = 'Paymob payment method';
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
                'title' => 'Enable',
                'type' => 'checkbox',
                'label' => 'Enable Paymob payment method',
                'default' => 'no'
            ),
            'title' => array(
                'title' => 'Title',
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
        
        // 1. Get Payment Token from Paymob
        $payment_token = $this->get_payment_token($order);
        
        if (!$payment_token) {
            wc_add_notice('Error getting payment token', 'error');
            return array('result' => 'fail');
        }
        
        // 2. Build payment URL
        $payment_url = "https://accept.paymob.com/api/acceptance/iframes/" . 
                      $this->integration_id . 
                      "?payment_token=" . $payment_token;
        
        // 3. Save payment_token in Order Meta
        update_post_meta($order_id, '_paymob_payment_token', $payment_token);
        
        // 4. Return payment URL
        return array(
            'result' => 'success',
            'redirect' => $payment_url
        );
    }
    
    private function get_payment_token($order) {
        // 1. Get Auth Token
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
        
        // 2. Create Order in Paymob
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
        
        // 3. Get Payment Key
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
        // Verify HMAC
        $hmac = $_GET['hmac'] ?? '';
        $order_id = $_GET['order_id'] ?? 0;
        $success = $_GET['success'] ?? 'false';
        
        $order = wc_get_order($order_id);
        
        if (!$order) {
            wp_die('Order not found');
        }
        
        // Verify HMAC
        $calculated_hmac = hash_hmac('sha512', 
            $order_id . $success, 
            $this->hmac_secret
        );
        
        if ($hmac !== $calculated_hmac) {
            wp_die('Invalid HMAC');
        }
        
        // Update order status
        if ($success === 'true') {
            $order->payment_complete();
            $order->add_order_note('Payment successful via Paymob');
            wc_reduce_stock_levels($order_id);
        } else {
            $order->update_status('failed', 'Payment failed via Paymob');
        }
        
        // Redirect
        wp_redirect($order->get_checkout_order_received_url());
        exit;
    }
}
```

### Step 2: Modify API Endpoint in WordPress

#### File: `wp-content/plugins/flutter-woo/api/flutter_user/checkout.php`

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
    
    // Create Order in WooCommerce
    $order = wc_create_order();
    
    // Add products
    foreach ($order_json['line_items'] as $item) {
        $order->add_product(
            wc_get_product($item['product_id']),
            $item['quantity']
        );
    }
    
    // Add address
    if (isset($order_json['billing'])) {
        $order->set_billing_address_1($order_json['billing']['address_1']);
        $order->set_billing_city($order_json['billing']['city']);
        $order->set_billing_country($order_json['billing']['country']);
        $order->set_billing_email($order_json['billing']['email']);
        $order->set_billing_phone($order_json['billing']['phone']);
    }
    
    // Set payment method
    $payment_method = $order_json['payment_method'] ?? 'paymob';
    $order->set_payment_method($payment_method);
    $order->set_payment_method_title($order_json['payment_method_title'] ?? 'Paymob');
    
    // Save order
    $order->save();
    
    // If payment method is Paymob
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
    
    // For other methods, return code
    return generate_checkout_code($order->get_id());
}

function generate_checkout_code($order_id) {
    // Create unique code
    $code = wp_generate_password(32, false);
    
    // Save code in Transient
    set_transient('checkout_code_' . $code, $order_id, 3600);
    
    return $code;
}
```

### Step 3: Add Payment Method in Flutter

#### File: `lib/frameworks/woocommerce/index.dart`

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

  // Add Paymob case
  if (paymentMethod!.id == 'paymob') {
    var params = Order().toJson(cartModel!, user?.id, true, context: context);
    params['token'] = user?.cookie;
    makePaymentWebview(context, params, onLoading, success, error);
    return;
  }

  // Other methods...
}
```

### Step 4: Update Payment Methods Widget

#### File: `lib/screens/checkout/widgets/payment_methods.dart`

```dart
void placeOrder(PaymentMethodModel paymentMethodModel, CartModel cartModel) {
  final paymentMethod = paymentMethodModel.paymentMethods
      .firstWhere((item) => item.id == selectedId);
  
  // Add Paymob handling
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
  
  // Other methods...
}
```

---

## 📡 API Endpoints Reference

### 1. Create Order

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

### 2. Get Payment URL

```
POST /wp-json/api/flutter_user/checkout
Content-Type: application/json

Request Body:
{
  "order": "base64_encoded_order_data"
}

Response (200 OK):
// Case 1: Direct URL
"https://accept.paymob.com/api/acceptance/iframes/123456?payment_token=abc123"

// Case 2: JSON
{
  "payment_url": "https://accept.paymob.com/api/acceptance/iframes/123456?payment_token=abc123",
  "order_id": 12345
}

// Case 3: Code
"ABC123XYZ"
```

### 3. Update Order Status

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

## 🔐 Security and Verification

### 1. Cookie Authentication

```dart
// Send Cookie in Header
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
// Encode order data
var str = convert.jsonEncode(params);
var bytes = convert.utf8.encode(str);
var base64Str = convert.base64.encode(bytes);
```

---

## 📝 Important Notes

1. **WebView Timeout**: 10-minute timeout is set to prevent infinite loading
2. **Duplicate Processing**: `_hasProcessedSuccess` check prevents duplicate processing
3. **Error Handling**: All API calls are wrapped in try-catch
4. **Local Storage**: Cart and orders are saved locally for guests
5. **State Management**: Provider is used for state management

---

## 🎯 Summary

1. **Cart**: Local storage in Flutter + Hive
2. **Checkout**: Convert cart to JSON and send to API
3. **Create Order**: POST to `/flutter_order/create`
4. **Payment URL**: POST to `/flutter_user/checkout`
5. **WebView**: Display payment page
6. **Success Detection**: Monitor URL changes
7. **Complete Payment**: Clear cart and show success

---

**Created**: 2024  
**Version**: 1.0  
**Developer**: Albustan E-Commerce Team
