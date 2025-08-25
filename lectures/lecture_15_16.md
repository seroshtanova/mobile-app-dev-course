# Лекция 15-16: Работа с камерой и геолокацией

## 1. Доступ к камере и галерее изображений

Мобильные приложения часто требуют доступа к камере устройства для съемки фотографий или видео, а также к галерее для выбора существующих изображений или видео. Во Flutter для этого используется пакет `image_picker`.

**Установка:**
Добавьте зависимость в `pubspec.yaml`:
```yaml
dependencies:
  flutter:
    sdk: flutter
  image_picker: ^1.0.7 # Используйте актуальную версию
```
Затем выполните `flutter pub get`.

**Настройка для платформы (важно!):**

*   **iOS:** Добавьте следующие строки в `ios/Runner/Info.plist`:
    ```xml
    <key>NSPhotoLibraryUsageDescription</key>
    <string>This app needs access to your photo library to pick images.</string>
    <key>NSCameraUsageDescription</key>
    <string>This app needs access to your camera to take photos.</string>
    <key>NSMicrophoneUsageDescription</key>
    <string>This app needs access to your microphone to record videos.</string>
    ```
*   **Android:** В `android/app/src/main/AndroidManifest.xml` убедитесь, что есть следующие разрешения (обычно они добавляются автоматически, но стоит проверить):
    ```xml
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    ```
    Для Android 10 (API 29) и выше, `WRITE_EXTERNAL_STORAGE` может не требоваться, если вы не сохраняете файлы в общие каталоги.

**Пример использования `image_picker`:**
```dart
import 'dart:io';
import 'package:flutter/material.dart';
import 'package:image_picker/image_picker.dart';

class ImagePickerScreen extends StatefulWidget {
  const ImagePickerScreen({super.key});

  @override
  State<ImagePickerScreen> createState() => _ImagePickerScreenState();
}

class _ImagePickerScreenState extends State<ImagePickerScreen> {
  File? _imageFile;
  final ImagePicker _picker = ImagePicker();

  Future<void> _pickImage(ImageSource source) async {
    final XFile? pickedFile = await _picker.pickImage(source: source);

    if (pickedFile != null) {
      setState(() {
        _imageFile = File(pickedFile.path);
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Image Picker Example"),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            _imageFile == null
                ? const Text("No image selected.")
                : Image.file(_imageFile!, height: 200),
            const SizedBox(height: 20),
            Row(
              mainAxisAlignment: MainAxisAlignment.spaceAround,
              children: [
                ElevatedButton.icon(
                  onPressed: () => _pickImage(ImageSource.camera),
                  icon: const Icon(Icons.camera_alt),
                  label: const Text("Take Photo"),
                ),
                ElevatedButton.icon(
                  onPressed: () => _pickImage(ImageSource.gallery),
                  icon: const Icon(Icons.photo_library),
                  label: const Text("Pick from Gallery"),
                ),
              ],
            ),
          ],
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: ImagePickerScreen()));
}
```

## 2. Получение текущего местоположения (геолокация)

Многие мобильные приложения используют данные о местоположении пользователя (GPS). Во Flutter для этого используется пакет `geolocator`.

**Установка:**
Добавьте зависимость в `pubspec.yaml`:
```yaml
dependencies:
  flutter:
    sdk: flutter
  geolocator: ^11.0.0 # Используйте актуальную версию
```
Затем выполните `flutter pub get`.

**Настройка для платформы (важно!):**

*   **iOS:** Добавьте следующие строки в `ios/Runner/Info.plist`:
    ```xml
    <key>NSLocationWhenInUseUsageDescription</key>
    <string>This app needs access to your location when in use.</string>
    <key>NSLocationAlwaysUsageDescription</key>
    <string>This app needs access to your location even when in the background.</string>
    ```
*   **Android:** В `android/app/src/main/AndroidManifest.xml` добавьте разрешения:
    ```xml
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    ```
    Для фонового местоположения (если требуется):
    ```xml
    <uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
    ```

**Пример использования `geolocator`:**
```dart
import 'package:flutter/material.dart';
import 'package:geolocator/geolocator.dart';

class LocationScreen extends StatefulWidget {
  const LocationScreen({super.key});

  @override
  State<LocationScreen> createState() => _LocationScreenState();
}

class _LocationScreenState extends State<LocationScreen> {
  String _locationMessage = "";

  Future<void> _getCurrentLocation() async {
    bool serviceEnabled;
    LocationPermission permission;

    // Проверка, включена ли служба геолокации
    serviceEnabled = await Geolocator.isLocationServiceEnabled();
    if (!serviceEnabled) {
      setState(() {
        _locationMessage = "Location services are disabled.";
      });
      return;
    }

    // Проверка разрешений
    permission = await Geolocator.checkPermission();
    if (permission == LocationPermission.denied) {
      permission = await Geolocator.requestPermission();
      if (permission == LocationPermission.denied) {
        setState(() {
          _locationMessage = "Location permissions are denied.";
        });
        return;
      }
    }

    if (permission == LocationPermission.deniedForever) {
      setState(() {
        _locationMessage = "Location permissions are permanently denied, we cannot request permissions.";
      });
      return;
    }

    // Получение текущего местоположения
    try {
      Position position = await Geolocator.getCurrentPosition(
        desiredAccuracy: LocationAccuracy.high,
      );
      setState(() {
        _locationMessage = "Latitude: ${position.latitude}, Longitude: ${position.longitude}";
      });
    } catch (e) {
      setState(() {
        _locationMessage = "Error getting location: $e";
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Geolocation Example"),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            ElevatedButton.icon(
              onPressed: _getCurrentLocation,
              icon: const Icon(Icons.location_on),
              label: const Text("Get Current Location"),
            ),
            const SizedBox(height: 20),
            Text(
              _locationMessage,
              textAlign: TextAlign.center,
              style: const TextStyle(fontSize: 18),
            ),
          ],
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: LocationScreen()));
}
```

## 3. Отправка уведомлений (Push Notifications) - краткий обзор

Push-уведомления — это сообщения, отправляемые на мобильное устройство пользователя, даже если приложение неактивно. Они являются мощным инструментом для вовлечения пользователей и предоставления актуальной информации.

Для реализации push-уведомлений в Flutter обычно используется **Firebase Cloud Messaging (FCM)**.

**Основные шаги:**
1.  **Настройка Firebase:** Создайте проект Firebase и добавьте ваше Flutter-приложение, как было описано в предыдущей лекции.
2.  **Добавление зависимости:** Добавьте `firebase_messaging` в `pubspec.yaml`.
    ```yaml
    dependencies:
      flutter:
        sdk: flutter
      firebase_messaging: ^14.7.15 # Используйте актуальную версию
      firebase_core: ^2.24.2 # Требуется для инициализации Firebase
    ```
3.  **Настройка платформы:** Выполните необходимые настройки для iOS и Android (например, добавление `GoogleService-Info.plist` для iOS, `google-services.json` для Android).
4.  **Инициализация FCM:** Инициализируйте Firebase в `main()` и запросите разрешения на уведомления.
5.  **Обработка уведомлений:** Реализуйте логику для обработки уведомлений, когда приложение находится на переднем плане, в фоновом режиме или закрыто.

**Пример (краткий, без полной реализации):**
```dart
import 'package:firebase_core/firebase_core.dart';
import 'package:firebase_messaging/firebase_messaging.dart';
import 'package:flutter/material.dart';
// import 'firebase_options.dart'; // Этот файл генерируется при настройке Firebase

// Обработчик фоновых сообщений (должен быть функцией верхнего уровня)
Future<void> _firebaseMessagingBackgroundHandler(RemoteMessage message) async {
  await Firebase.initializeApp();
  print("Handling a background message: ${message.messageId}");
}

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  // await Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform); // Раскомментировать после настройки Firebase

  // FirebaseMessaging.onBackgroundMessage(_firebaseMessagingBackgroundHandler); // Раскомментировать после настройки Firebase

  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Push Notifications Example',
      theme: ThemeData(
        primarySwatch: Colors.deepPurple,
      ),
      home: const NotificationTestScreen(),
    );
  }
}

class NotificationTestScreen extends StatefulWidget {
  const NotificationTestScreen({super.key});

  @override
  State<NotificationTestScreen> createState() => _NotificationTestScreenState();
}

class _NotificationTestScreenState extends State<NotificationTestScreen> {
  String _message = "Waiting for messages...";

  @override
  void initState() {
    super.initState();
    _setupFirebaseMessaging();
  }

  void _setupFirebaseMessaging() async {
    // Запрос разрешений на уведомления (для iOS)
    // NotificationSettings settings = await FirebaseMessaging.instance.requestPermission(
    //   alert: true,
    //   badge: true,
    //   sound: true,
    // );

    // if (settings.authorizationStatus == AuthorizationStatus.authorized) {
    //   print('User granted permission');
    // } else {
    //   print('User declined or has not accepted permission');
    // }

    // Получение токена устройства
    // String? token = await FirebaseMessaging.instance.getToken();
    // print("FCM Token: $token");

    // Обработка сообщений, когда приложение на переднем плане
    FirebaseMessaging.onMessage.listen((RemoteMessage message) {
      print('Got a message whilst in the foreground!');
      print('Message data: ${message.data}');

      if (message.notification != null) {
        setState(() {
          _message = "Foreground Message: ${message.notification!.title} - ${message.notification!.body}";
        });
        print('Message also contained a notification: ${message.notification}');
      }
    });

    // Обработка сообщений, когда приложение открывается из уведомления (terminated state)
    FirebaseMessaging.instance.getInitialMessage().then((RemoteMessage? message) {
      if (message != null) {
        setState(() {
          _message = "Initial Message: ${message.notification!.title} - ${message.notification!.body}";
        });
      }
    });

    // Обработка сообщений, когда приложение открывается из уведомления (background but not terminated)
    FirebaseMessaging.onMessageOpenedApp.listen((RemoteMessage message) {
      setState(() {
        _message = "Opened from background: ${message.notification!.title} - ${message.notification!.body}";
      });
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Push Notifications"),
      ),
      body: Center(
        child: Text(
          _message,
          textAlign: TextAlign.center,
          style: const TextStyle(fontSize: 20),
        ),
      ),
    );
  }
}
```

**Примечание:** Полная настройка Firebase Cloud Messaging требует создания проекта Firebase, добавления конфигурационных файлов и запуска приложения на реальном устройстве или эмуляторе с поддержкой Google Play Services. Это выходит за рамки простой лабораторной работы, но важно для понимания функциональности push-уведомлений. Для демонстрации можно использовать тестовые уведомления из консоли Firebase.

