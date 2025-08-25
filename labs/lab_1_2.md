# Лабораторная работа 1-2: Введение в мобильную разработку и Flutter

## Задание 1: Установка Flutter SDK и настройка среды разработки

**Цель:** Установить Flutter SDK, настроить среду разработки (VS Code или Android Studio) и убедиться, что все готово для создания Flutter-приложений.

**Пошаговый алгоритм:**

1.  **Скачайте Flutter SDK:**
    *   Перейдите на официальный сайт Flutter: [flutter.dev/docs/get-started/install](https://flutter.dev/docs/get-started/install)
    *   Выберите вашу операционную систему (Windows, macOS или Linux).
    *   Скачайте архив с Flutter SDK.

2.  **Распакуйте архив:**
    *   Создайте папку для Flutter (например, `C:\flutter` на Windows или `~/flutter` на macOS/Linux).
    *   Распакуйте скачанный архив в эту папку.

3.  **Добавьте Flutter в PATH:**
    *   **Windows:**
        *   В поиске Windows найдите "Изменение системных переменных среды".
        *   Нажмите "Переменные среды".
        *   В разделе "Системные переменные" найдите переменную `Path` и нажмите "Изменить".
        *   Нажмите "Создать" и добавьте полный путь к папке `flutter\bin` (например, `C:\flutter\bin`).
        *   Нажмите "ОК" во всех окнах.
    *   **macOS/Linux:**
        *   Откройте терминал.
        *   Откройте файл конфигурации вашей оболочки (например, `~/.bashrc`, `~/.zshrc` или `~/.profile`).
        *   Добавьте в конец файла следующую строку, заменив `[ПУТЬ_К_ВАШЕЙ_ПАПКЕ_FLUTTER]` на ваш путь:
            ```bash
            export PATH="$PATH:[ПУТЬ_К_ВАШЕЙ_ПАПКЕ_FLUTTER]/bin"
            ```
        *   Сохраните файл и выполните команду `source ~/.bashrc` (или соответствующий файл).

4.  **Проверьте установку:**
    *   Откройте новый терминал.
    *   Выполните команду:
        ```bash
        flutter doctor
        ```
    *   Эта команда проверит вашу систему и покажет, что еще нужно установить или настроить. Обратите внимание на разделы `Android toolchain` и `Android Studio` (или `VS Code`).

5.  **Настройте среду разработки (VS Code):**
    *   Установите Visual Studio Code с официального сайта: [code.visualstudio.com](https://code.visualstudio.com/)
    *   Откройте VS Code, перейдите в раздел Extensions (Ctrl+Shift+X).
    *   Найдите и установите плагин "Flutter". Он автоматически установит и плагин "Dart".

6.  **Настройте среду разработки (Android Studio):**
    *   Установите Android Studio с официального сайта: [developer.android.com/studio](https://developer.android.com/studio)
    *   Откройте Android Studio, перейдите в `File > Settings > Plugins` (на macOS: `Android Studio > Preferences > Plugins`).
    *   В Marketplace найдите и установите плагин "Flutter". Согласитесь на установку плагина "Dart".
    *   Перезапустите Android Studio.

7.  **Настройте эмулятор Android:**
    *   В Android Studio перейдите в `Tools > Device Manager` (или `AVD Manager`).
    *   Нажмите "Create device".
    *   Выберите устройство (например, Pixel 4) и нажмите "Next".
    *   Выберите образ системы (например, API 30) и нажмите "Next".
    *   Нажмите "Finish".

8.  **Финальная проверка:**
    *   Снова выполните `flutter doctor` в терминале. Убедитесь, что все пункты отмечены галочками (кроме Xcode, если вы не на macOS).

## Задание 2: Создание и запуск первого Flutter-приложения "Hello World"

**Цель:** Создать новое Flutter-приложение, запустить его на эмуляторе и изменить его, чтобы оно отображало "Hello World!".

**Пошаговый алгоритм:**

1.  **Создайте новый проект:**
    *   **Через терминал:**
        ```bash
        flutter create hello_world_app
        cd hello_world_app
        ```
    *   **Через VS Code:**
        *   Нажмите `Ctrl+Shift+P`, введите "Flutter: New Project", выберите "Application".
        *   Выберите папку и введите имя проекта `hello_world_app`.
    *   **Через Android Studio:**
        *   `File > New > New Flutter Project`, выберите "Flutter Application", введите имя проекта `hello_world_app`.

2.  **Откройте проект:**
    *   Откройте папку `hello_world_app` в VS Code или Android Studio.

3.  **Запустите эмулятор:**
    *   В Android Studio запустите эмулятор из Device Manager.
    *   В VS Code выберите эмулятор в правом нижнем углу.

4.  **Запустите приложение:**
    *   **Через терминал:** `flutter run`
    *   **Через VS Code:** Нажмите `F5`.
    *   **Через Android Studio:** Нажмите зеленую кнопку "Run".

5.  **Измените код:**
    *   Откройте файл `lib/main.dart`.
    *   Замените весь код в этом файле на следующий:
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
              title: 'Hello Flutter',
              home: Scaffold(
                appBar: AppBar(
                  title: const Text('My First App'),
                ),
                body: const Center(
                  child: Text(
                    'Hello World!',
                    style: TextStyle(fontSize: 24, color: Colors.blue),
                  ),
                ),
              ),
            );
          }
        }
        ```

6.  **Проверьте результат:**
    *   Сохраните файл `main.dart`.
    *   Благодаря Hot Reload, приложение на эмуляторе должно автоматически обновиться и показать "Hello World!" синего цвета.

## Задание 3: Изменение текста и цвета в приложении "Hello World"

**Цель:** Попрактиковаться в изменении UI-элементов в Flutter.

**Пошаговый алгоритм:**

1.  **Откройте проект `hello_world_app`**.

2.  **Измените текст:**
    *   В файле `lib/main.dart` найдите виджет `Text` с текстом "Hello World!".
    *   Измените текст на "Welcome to Flutter!".

3.  **Измените цвет текста:**
    *   В виджете `Text` найдите свойство `style`.
    *   Измените `color: Colors.blue` на `color: Colors.red`.

4.  **Измените заголовок AppBar:**
    *   Найдите виджет `AppBar` и его свойство `title`.
    *   Измените текст в `Text` с "My First App" на "Flutter Basics".

5.  **Сохраните файл и проверьте результат:**
    *   Приложение на эмуляторе должно обновиться и показать новые текст и цвета.

**Ожидаемый результат:** Приложение с заголовком "Flutter Basics" и текстом "Welcome to Flutter!" красного цвета по центру экрана.

