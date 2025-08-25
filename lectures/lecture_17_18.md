# Лекция 17-18: Тестирование и развертывание

## 1. Введение в тестирование мобильных приложений

Тестирование является неотъемлемой частью процесса разработки мобильных приложений. Оно помогает выявлять ошибки, обеспечивать стабильность, производительность и соответствие требованиям. Во Flutter существует несколько видов тестирования:

*   **Unit Tests (Модульные тесты):** Тестируют отдельные функции, методы или классы в изоляции, без учета UI. Они быстрые и помогают убедиться, что бизнес-логика работает корректно.
*   **Widget Tests (Виджет-тесты):** Тестируют отдельные виджеты или небольшие группы виджетов. Они проверяют, как виджеты отображаются и взаимодействуют с пользователем, но без запуска на реальном устройстве или эмуляторе.
*   **Integration Tests (Интеграционные тесты):** Тестируют взаимодействие между несколькими виджетами, сервисами или даже всем приложением. Они запускаются на реальном устройстве или эмуляторе и имитируют пользовательские сценарии.

### Unit Tests (Модульные тесты)

Модульные тесты проверяют логику без UI. Для их написания используется пакет `test`.

**Пример:**
```dart
// test/counter_test.dart
import 'package:flutter_app/main.dart'; // Предполагаем, что CounterModel находится в main.dart
import 'package:flutter_test/flutter_test.dart';

void main() {
  group('CounterModel', () {
    test('Counter should start at 0', () {
      final counter = CounterModel();
      expect(counter.count, 0);
    });

    test('Counter should increment', () {
      final counter = CounterModel();
      counter.increment();
      expect(counter.count, 1);
    });

    test('Counter should decrement', () {
      final counter = CounterModel();
      counter.decrement();
      expect(counter.count, -1);
    });

    test('Counter should not go below 0 if only positive increments are allowed', () {
      final counter = CounterModel();
      counter.increment();
      counter.increment();
      counter.decrement();
      expect(counter.count, 1);
    });
  });
}
```
Для запуска: `flutter test test/counter_test.dart`

### Widget Tests (Виджет-тесты)

Виджет-тесты проверяют UI и взаимодействие. Для их написания используется пакет `flutter_test`.

**Пример:**
```dart
// test/widget_test.dart
import 'package:flutter/material.dart';
import 'package:flutter_app/main.dart'; // Предполагаем, что MyApp находится в main.dart
import 'package:flutter_test/flutter_test.dart';

void main() {
  testWidgets('Counter increments smoke test', (WidgetTester tester) async {
    // Build our app and trigger a frame.
    await tester.pumpWidget(const MyApp());

    // Verify that our counter starts at 0.
    expect(find.text('0'), findsOneWidget);
    expect(find.text('1'), findsNothing);

    // Tap the '+' icon and trigger a frame.
    await tester.tap(find.byIcon(Icons.add));
    await tester.pump();

    // Verify that our counter has incremented.
    expect(find.text('0'), findsNothing);
    expect(find.text('1'), findsOneWidget);
  });
}
```
Для запуска: `flutter test test/widget_test.dart`

## 2. Подготовка приложения к развертыванию

Перед публикацией приложения в магазинах (Google Play Store и Apple App Store) необходимо выполнить ряд шагов.

### 2.1. Обновление информации о приложении

*   **`pubspec.yaml`:** Убедитесь, что `name`, `description`, `version` и `environment` корректно настроены.
    ```yaml
    name: my_app
    description: A new Flutter project.
    publish_to: 'none' # Remove this line if you wish to publish to pub.dev
    version: 1.0.0+1 # version: <major>.<minor>.<patch>+<build_number>
    ```
*   **Иконки приложения:** Создайте иконки для Android и iOS. Можно использовать пакет `flutter_launcher_icons`.
*   **Splash Screen (Экран-заставка):** Настройте экран-заставку. Можно использовать пакет `flutter_native_splash`.

### 2.2. Подписание приложения

Приложения для Android и iOS должны быть подписаны цифровым сертификатом для обеспечения их подлинности и целостности.

*   **Android:**
    1.  **Создайте ключ подписи:** Используйте `keytool` для создания файла `keystore`.
        ```bash
        keytool -genkey -v -keystore ~/upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload
        ```
    2.  **Настройте подписание в Gradle:** Добавьте информацию о `keystore` в `android/app/build.gradle`.
    3.  **Создайте AAB (Android App Bundle):**
        ```bash
        flutter build appbundle
        ```
        Это создаст файл `.aab` в `build/app/outputs/bundle/release/app-release.aab`.

*   **iOS:**
    1.  **Зарегистрируйтесь в Apple Developer Program.**
    2.  **Создайте сертификаты и профили подготовки (Provisioning Profiles)** в Apple Developer Portal.
    3.  **Настройте подписание в Xcode:** Откройте проект iOS в Xcode (`ios/Runner.xcworkspace`) и настройте автоматическое или ручное подписание.
    4.  **Создайте IPA (iOS App Archive):**
        ```bash
        flutter build ipa
        ```
        Это создаст файл `.ipa` в `build/ios/archive/Runner.xcarchive/Products/Applications/Runner.app`.

## 3. Развертывание приложения

### 3.1. Google Play Store (Android)

1.  **Создайте аккаунт разработчика Google Play:** Требуется единовременная плата.
2.  **Войдите в Google Play Console.**
3.  **Создайте новое приложение:** Заполните всю необходимую информацию (название, описание, скриншоты, категории и т.д.).
4.  **Загрузите AAB-файл:** Загрузите сгенерированный `app-release.aab` в соответствующий трек (например, внутреннее тестирование, закрытое тестирование, открытое тестирование или продакшн).
5.  **Настройте выпуск:** Укажите страны, цены, возрастные ограничения и т.д.
6.  **Отправьте на проверку:** Google проверит ваше приложение на соответствие правилам.

### 3.2. Apple App Store (iOS)

1.  **Создайте аккаунт разработчика Apple:** Требуется ежегодная плата.
2.  **Войдите в App Store Connect.**
3.  **Создайте новое приложение:** Заполните информацию о приложении (название, описание, скриншоты, категории и т.д.).
4.  **Загрузите IPA-файл через Xcode или Transporter:**
    *   Откройте Xcode, перейдите в `Product > Archive`.
    *   После архивации выберите `Distribute App` и следуйте инструкциям для загрузки в App Store Connect.
    *   Или используйте приложение Transporter для загрузки IPA.
5.  **Настройте выпуск:** Выберите сборку, которую хотите выпустить, заполните метаданные, укажите цены и доступность.
6.  **Отправьте на проверку:** Apple проверит ваше приложение на соответствие их рекомендациям (App Store Review Guidelines). Это может занять несколько дней.

## 4. Обновления приложений

Для выпуска обновлений необходимо увеличить номер версии в `pubspec.yaml` (например, с `1.0.0+1` на `1.0.1+2`). Затем повторите процесс сборки и развертывания, загрузив новую версию в соответствующие магазины приложений. Пользователи получат уведомление о доступности обновления и смогут его установить.

