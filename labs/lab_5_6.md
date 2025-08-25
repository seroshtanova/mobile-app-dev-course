# Лабораторная работа 5-6: Виджеты и основы UI

## Задание 1: Создать макет экрана с использованием Container, Row и Column для отображения информации о профиле пользователя (фото, имя, email).

**Цель:** Попрактиковаться в использовании основных виджетов для макетирования.

**Пошаговый алгоритм:**

1.  **Создайте новый Flutter-проект:**
    ```bash
    flutter create user_profile_app
    cd user_profile_app
    ```

2.  **Откройте проект в вашей IDE** (VS Code или Android Studio).

3.  **Очистите `main.dart`:**
    *   Удалите весь стандартный код в `lib/main.dart` и замените его на базовую структуру:
    ```dart
    import 'package:flutter/material.dart';

    void main() {
      runApp(const MyApp());
    }

    class MyApp extends StatelessWidget {
      const MyApp({super.key});

      @override
      Widget build(BuildContext context) {
        return MaterialApp(
          title: 'User Profile',
          home: Scaffold(
            appBar: AppBar(
              title: const Text('User Profile'),
            ),
            body: Center(
              child: Container(
                // Здесь будет ваш макет
              ),
            ),
          ),
        );
      }
    }
    ```

4.  **Добавьте `Container` для основного блока профиля:**
    *   Внутри `Center` добавьте `Container` с `width`, `height`, `color` и `padding`.
    ```dart
    Container(
      width: 300,
      padding: const EdgeInsets.all(20.0),
      decoration: BoxDecoration(
        color: Colors.white,
        borderRadius: BorderRadius.circular(10.0),
        boxShadow: [
          BoxShadow(
            color: Colors.grey.withOpacity(0.5),
            spreadRadius: 5,
            blurRadius: 7,
            offset: const Offset(0, 3), // changes position of shadow
          ),
        ],
      ),
      child: Column(
        mainAxisSize: MainAxisSize.min, // Чтобы колонка занимала минимум места
        children: [
          // Здесь будут элементы профиля
        ],
      ),
    )
    ```

5.  **Добавьте `CircleAvatar` для фото профиля:**
    *   Внутри `Column` добавьте `CircleAvatar`.
    ```dart
    const CircleAvatar(
      radius: 50,
      backgroundImage: NetworkImage('https://via.placeholder.com/150'), // Замените на URL реального фото
    ),
    const SizedBox(height: 20), // Отступ
    ```

6.  **Добавьте `Text` для имени и email:**
    *   Используйте `Text` виджеты для отображения имени и email.
    ```dart
    const Text(
      'John Doe',
      style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
    ),
    const SizedBox(height: 10),
    const Text(
      'john.doe@example.com',
      style: TextStyle(fontSize: 16, color: Colors.grey),
    ),
    ```

7.  **Добавьте `Row` для иконок социальных сетей (опционально):**
    *   Если хотите, добавьте `Row` с `Icon` виджетами.
    ```dart
    const SizedBox(height: 20),
    Row(
      mainAxisAlignment: MainAxisAlignment.center,
      children: const [
        Icon(Icons.facebook, size: 30),
        SizedBox(width: 20),
        Icon(Icons.telegram, size: 30),
        SizedBox(width: 20),
        Icon(Icons.camera_alt, size: 30),
      ],
    ),
    ```

8.  **Запустите приложение** и проверьте результат.

**Ожидаемый результат:** Экран с карточкой профиля пользователя, содержащей фото, имя, email и, возможно, иконки социальных сетей, расположенные по центру.

## Задание 2: Разработать экран с кнопкой, которая при нажатии меняет цвет фона.

**Цель:** Попрактиковаться в использовании `StatefulWidget` и изменении состояния UI.

**Пошаговый алгоритм:**

1.  **Создайте новый Flutter-проект:**
    ```bash
    flutter create color_changer_app
    cd color_changer_app
    ```

2.  **Откройте проект в вашей IDE**.

3.  **Измените `main.dart`:**
    *   Замените содержимое `lib/main.dart` на следующую структуру `StatefulWidget`:
    ```dart
    import 'package:flutter/material.dart';

    void main() {
      runApp(const MyApp());
    }

    class MyApp extends StatefulWidget {
      const MyApp({super.key});

      @override
      State<MyApp> createState() => _MyAppState();
    }

    class _MyAppState extends State<MyApp> {
      Color _backgroundColor = Colors.white; // Начальный цвет фона

      void _changeColor() {
        setState(() {
          // Логика изменения цвета
          if (_backgroundColor == Colors.white) {
            _backgroundColor = Colors.blue;
          } else {
            _backgroundColor = Colors.white;
          }
        });
      }

      @override
      Widget build(BuildContext context) {
        return MaterialApp(
          title: 'Color Changer',
          home: Scaffold(
            backgroundColor: _backgroundColor, // Применяем цвет фона
            appBar: AppBar(
              title: const Text('Color Changer'),
            ),
            body: Center(
              child: ElevatedButton(
                onPressed: _changeColor, // Привязываем метод к кнопке
                child: const Text('Change Background Color'),
              ),
            ),
          ),
        );
      }
    }
    ```

4.  **Запустите приложение** и проверьте, как меняется цвет фона при нажатии на кнопку.

**Ожидаемый результат:** Приложение с кнопкой, которая при каждом нажатии меняет цвет фона между белым и синим.

## Задание 3: Использовать виджеты Text, Image, Icon для создания простого интерфейса.

**Цель:** Закрепить навыки работы с базовыми UI-элементами.

**Пошаговый алгоритм:**

1.  **Создайте новый Flutter-проект:**
    ```bash
    flutter create basic_ui_app
    cd basic_ui_app
    ```

2.  **Откройте проект в вашей IDE**.

3.  **Очистите `main.dart`** и используйте базовую структуру `StatelessWidget`:
    ```dart
    import 'package:flutter/material.dart';

    void main() {
      runApp(const MyApp());
    }

    class MyApp extends StatelessWidget {
      const MyApp({super.key});

      @override
      Widget build(BuildContext context) {
        return MaterialApp(
          title: 'Basic UI',
          home: Scaffold(
            appBar: AppBar(
              title: const Text('Basic UI Elements'),
            ),
            body: Center(
              child: Column(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  // Здесь будут ваши виджеты
                ],
              ),
            ),
          ),
        );
      }
    }
    ```

4.  **Добавьте `Text` виджет:**
    ```dart
    const Text(
      'Welcome to my App!',
      style: TextStyle(fontSize: 28, fontWeight: FontWeight.bold),
    ),
    const SizedBox(height: 20),
    ```

5.  **Добавьте `Image` виджет:**
    *   Используйте `Image.network` для загрузки изображения из интернета.
    ```dart
    Image.network(
      'https://flutter.dev/images/flutter-logo-sharing.png', // Лого Flutter
      width: 150,
      height: 150,
    ),
    const SizedBox(height: 20),
    ```

6.  **Добавьте `Icon` виджет:**
    ```dart
    const Icon(
      Icons.favorite,
      color: Colors.red,
      size: 50,
    ),
    const SizedBox(height: 10),
    const Text(
      'Your favorite app!',
      style: TextStyle(fontSize: 18, color: Colors.grey),
    ),
    ```

7.  **Запустите приложение** и проверьте результат.

**Ожидаемый результат:** Экран с заголовком, приветственным текстом, логотипом Flutter, иконкой сердца и подписью, расположенными по центру.

