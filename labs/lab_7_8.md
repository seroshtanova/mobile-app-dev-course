# Лабораторная работа 7-8: Интерактивные элементы и обработка пользовательского ввода

## Задание 1: Создать экран входа (Login Screen) с полями для ввода email и пароля, кнопкой "Войти" и базовой валидацией.

**Цель:** Попрактиковаться в использовании `TextField`, `ElevatedButton` и базовой валидации форм.

**Пошаговый алгоритм:**

1.  **Создайте новый Flutter-проект:**
    ```bash
    flutter create login_app
    cd login_app
    ```

2.  **Откройте проект в вашей IDE**.

3.  **Очистите `main.dart`:**
    *   Замените весь стандартный код в `lib/main.dart` на следующую структуру `StatefulWidget`:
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
          title: 'Login App',
          theme: ThemeData(
            primarySwatch: Colors.blue,
          ),
          home: const LoginScreen(),
        );
      }
    }

    class LoginScreen extends StatefulWidget {
      const LoginScreen({super.key});

      @override
      State<LoginScreen> createState() => _LoginScreenState();
    }

    class _LoginScreenState extends State<LoginScreen> {
      final _formKey = GlobalKey<FormState>();
      final TextEditingController _emailController = TextEditingController();
      final TextEditingController _passwordController = TextEditingController();

      @override
      void dispose() {
        _emailController.dispose();
        _passwordController.dispose();
        super.dispose();
      }

      void _submitForm() {
        if (_formKey.currentState!.validate()) {
          // Если форма валидна, можно выполнить вход
          ScaffoldMessenger.of(context).showSnackBar(
            SnackBar(content: Text('Logging in with ${_emailController.text}')),
          );
          // В реальном приложении здесь будет логика аутентификации
        }
      }

      @override
      Widget build(BuildContext context) {
        return Scaffold(
          appBar: AppBar(
            title: const Text('Login'),
          ),
          body: Center(
            child: SingleChildScrollView(
              padding: const EdgeInsets.all(16.0),
              child: Form(
                key: _formKey,
                child: Column(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: [
                    const Text(
                      'Welcome Back!',
                      style: TextStyle(fontSize: 32, fontWeight: FontWeight.bold),
                    ),
                    const SizedBox(height: 40),
                    TextFormField(
                      controller: _emailController,
                      decoration: const InputDecoration(
                        labelText: 'Email',
                        hintText: 'Enter your email',
                        border: OutlineInputBorder(),
                        prefixIcon: Icon(Icons.email),
                      ),
                      keyboardType: TextInputType.emailAddress,
                      validator: (value) {
                        if (value == null || value.isEmpty) {
                          return 'Please enter your email';
                        }
                        if (!value.contains('@')) {
                          return 'Please enter a valid email';
                        }
                        return null;
                      },
                    ),
                    const SizedBox(height: 20),
                    TextFormField(
                      controller: _passwordController,
                      decoration: const InputDecoration(
                        labelText: 'Password',
                        hintText: 'Enter your password',
                        border: OutlineInputBorder(),
                        prefixIcon: Icon(Icons.lock),
                      ),
                      obscureText: true,
                      validator: (value) {
                        if (value == null || value.isEmpty) {
                          return 'Please enter your password';
                        }
                        if (value.length < 6) {
                          return 'Password must be at least 6 characters long';
                        }
                        return null;
                      },
                    ),
                    const SizedBox(height: 40),
                    SizedBox(
                      width: double.infinity,
                      height: 50,
                      child: ElevatedButton(
                        onPressed: _submitForm,
                        child: const Text(
                          'Login',
                          style: TextStyle(fontSize: 18),
                        ),
                      ),
                    ),
                  ],
                ),
              ),
            ),
          ),
        );
      }
    }
    ```

4.  **Запустите приложение** и проверьте функциональность.

**Ожидаемый результат:** Экран входа с двумя полями ввода (email и пароль), кнопкой "Войти". При попытке входа с пустыми или некорректными данными должны отображаться сообщения об ошибках валидации.

## Задание 2: Создать экран с переключателем (Switch) для включения/выключения уведомлений и отображением текущего статуса.

**Цель:** Попрактиковаться в использовании `Switch` и обновлении состояния `StatefulWidget`.

**Пошаговый алгоритм:**

1.  **Создайте новый Flutter-проект:**
    ```bash
    flutter create notification_settings_app
    cd notification_settings_app
    ```

2.  **Откройте проект в вашей IDE**.

3.  **Очистите `main.dart`:**
    *   Замените весь стандартный код в `lib/main.dart` на следующую структуру `StatefulWidget`:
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
          title: 'Notification Settings',
          theme: ThemeData(
            primarySwatch: Colors.green,
          ),
          home: const NotificationSettingsScreen(),
        );
      }
    }

    class NotificationSettingsScreen extends StatefulWidget {
      const NotificationSettingsScreen({super.key});

      @override
      State<NotificationSettingsScreen> createState() => _NotificationSettingsScreenState();
    }

    class _NotificationSettingsScreenState extends State<NotificationSettingsScreen> {
      bool _notificationsEnabled = true; // Начальное состояние

      @override
      Widget build(BuildContext context) {
        return Scaffold(
          appBar: AppBar(
            title: const Text('Notification Settings'),
          ),
          body: Center(
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                Row(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: [
                    const Text(
                      'Enable Notifications',
                      style: TextStyle(fontSize: 20),
                    ),
                    Switch(
                      value: _notificationsEnabled,
                      onChanged: (bool newValue) {
                        setState(() {
                          _notificationsEnabled = newValue;
                        });
                      },
                    ),
                  ],
                ),
                const SizedBox(height: 20),
                Text(
                  _notificationsEnabled ? 'Notifications are ON' : 'Notifications are OFF',
                  style: TextStyle(
                    fontSize: 24,
                    fontWeight: FontWeight.bold,
                    color: _notificationsEnabled ? Colors.green : Colors.red,
                  ),
                ),
              ],
            ),
          ),
        );
      }
    }
    ```

4.  **Запустите приложение** и проверьте функциональность.

**Ожидаемый результат:** Экран с переключателем "Enable Notifications" и текстом, который динамически меняется, отображая текущий статус уведомлений (включены/выключены) и меняя цвет в зависимости от статуса.

## Задание 3: Реализовать экран с ползунком (Slider) для выбора уровня громкости (от 0 до 100) и отображением выбранного значения.

**Цель:** Попрактиковаться в использовании `Slider` и отображении динамически изменяющихся значений.

**Пошаговый алгоритм:**

1.  **Создайте новый Flutter-проект:**
    ```bash
    flutter create volume_slider_app
    cd volume_slider_app
    ```

2.  **Откройте проект в вашей IDE**.

3.  **Очистите `main.dart`:**
    *   Замените весь стандартный код в `lib/main.dart` на следующую структуру `StatefulWidget`:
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
          title: 'Volume Slider App',
          theme: ThemeData(
            primarySwatch: Colors.orange,
          ),
          home: const VolumeSliderScreen(),
        );
      }
    }

    class VolumeSliderScreen extends StatefulWidget {
      const VolumeSliderScreen({super.key});

      @override
      State<VolumeSliderScreen> createState() => _VolumeSliderScreenState();
    }

    class _VolumeSliderScreenState extends State<VolumeSliderScreen> {
      double _currentVolume = 50; // Начальное значение громкости

      @override
      Widget build(BuildContext context) {
        return Scaffold(
          appBar: AppBar(
            title: const Text('Volume Control'),
          ),
          body: Center(
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                const Text(
                  'Adjust Volume',
                  style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
                ),
                const SizedBox(height: 30),
                Slider(
                  value: _currentVolume,
                  min: 0,
                  max: 100,
                  divisions: 100, // 100 делений для значений от 0 до 100
                  label: _currentVolume.round().toString(),
                  onChanged: (double newValue) {
                    setState(() {
                      _currentVolume = newValue;
                    });
                  },
                ),
                const SizedBox(height: 20),
                Text(
                  'Volume: ${_currentVolume.round()}',
                  style: const TextStyle(fontSize: 28),
                ),
              ],
            ),
          ),
        );
      }
    }
    ```

4.  **Запустите приложение** и проверьте функциональность.

**Ожидаемый результат:** Экран с ползунком, который позволяет выбрать значение громкости от 0 до 100. Над ползунком отображается текущее выбранное значение, которое обновляется в реальном времени при перемещении ползунка.

