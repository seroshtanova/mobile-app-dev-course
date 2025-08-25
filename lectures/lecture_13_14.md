# Лекция 13-14: Работа с API и хранение данных

## 1. Введение в API и HTTP-запросы

В современных мобильных приложениях часто требуется взаимодействовать с внешними сервисами для получения или отправки данных. Это взаимодействие осуществляется через **API (Application Programming Interface)**, используя протокол **HTTP (Hypertext Transfer Protocol)**.

### Что такое API?

API — это набор правил и протоколов, по которым одно программное обеспечение взаимодействует с другим. В контексте веб-разработки, это набор эндпоинтов (URL-адресов), к которым можно отправлять запросы для выполнения определенных операций (например, получить список товаров, отправить данные пользователя).

### Что такое HTTP?

HTTP — это протокол прикладного уровня для передачи данных. Он является основой для обмена информацией в World Wide Web. HTTP-запросы состоят из:
*   **Метода (Verb):** Определяет тип операции (GET, POST, PUT, DELETE).
*   **URL (Uniform Resource Locator):** Адрес ресурса, к которому обращается запрос.
*   **Заголовков (Headers):** Дополнительная информация о запросе (например, тип контента, авторизация).
*   **Тела (Body):** Данные, отправляемые с запросом (для POST, PUT).

### Основные HTTP-методы:
*   **GET:** Запрос на получение данных с сервера. Не должен изменять состояние сервера.
*   **POST:** Отправка данных на сервер для создания нового ресурса.
*   **PUT:** Отправка данных на сервер для обновления существующего ресурса.
*   **DELETE:** Запрос на удаление ресурса с сервера.

## 2. Использование пакета `http` для сетевых запросов

Для выполнения HTTP-запросов в Flutter обычно используется пакет `http`.

**Установка:**
Добавьте зависимость в `pubspec.yaml`:
```yaml
dependencies:
  flutter:
    sdk: flutter
  http: ^1.1.0 # Используйте актуальную версию
```
Затем выполните `flutter pub get`.

**Пример GET-запроса:**
```dart
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;
import 'dart:convert'; // Для работы с JSON

class DataFetchingScreen extends StatefulWidget {
  const DataFetchingScreen({super.key});

  @override
  State<DataFetchingScreen> createState() => _DataFetchingScreenState();
}

class _DataFetchingScreenState extends State<DataFetchingScreen> {
  String _data = "";
  bool _isLoading = false;

  Future<void> _fetchData() async {
    setState(() {
      _isLoading = true;
      _data = "Fetching data...";
    });

    try {
      final response = await http.get(Uri.parse("https://jsonplaceholder.typicode.com/posts/1"));

      if (response.statusCode == 200) {
        // Успешный ответ
        final Map<String, dynamic> jsonResponse = json.decode(response.body);
        setState(() {
          _data = "Title: ${jsonResponse["title"]}\nBody: ${jsonResponse["body"]}";
        });
      } else {
        // Ошибка сервера
        setState(() {
          _data = "Failed to load data: ${response.statusCode}";
        });
      }
    } catch (e) {
      // Ошибка сети или парсинга
      setState(() {
        _data = "Error: $e";
      });
    } finally {
      setState(() {
        _isLoading = false;
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Fetch Data Example"),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            ElevatedButton(
              onPressed: _isLoading ? null : _fetchData,
              child: const Text("Fetch Data"),
            ),
            const SizedBox(height: 20),
            _isLoading
                ? const CircularProgressIndicator()
                : Padding(
                    padding: const EdgeInsets.all(16.0),
                    child: Text(
                      _data,
                      textAlign: TextAlign.center,
                      style: const TextStyle(fontSize: 18),
                    ),
                  ),
          ],
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: DataFetchingScreen()));
}
```

**Пример POST-запроса:**
```dart
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;
import 'dart:convert';

class PostDataScreen extends StatefulWidget {
  const PostDataScreen({super.key});

  @override
  State<PostDataScreen> createState() => _PostDataScreenState();
}

class _PostDataScreenState extends State<PostDataScreen> {
  final TextEditingController _titleController = TextEditingController();
  final TextEditingController _bodyController = TextEditingController();
  String _response = "";
  bool _isLoading = false;

  Future<void> _postData() async {
    setState(() {
      _isLoading = true;
      _response = "Sending data...";
    });

    try {
      final response = await http.post(
        Uri.parse("https://jsonplaceholder.typicode.com/posts"),
        headers: <String, String>{
          'Content-Type': 'application/json; charset=UTF-8',
        },
        body: jsonEncode(<String, String>{
          'title': _titleController.text,
          'body': _bodyController.text,
          'userId': '1',
        }),
      );

      if (response.statusCode == 201) { // 201 Created
        final Map<String, dynamic> jsonResponse = json.decode(response.body);
        setState(() {
          _response = "Post created successfully!\nID: ${jsonResponse["id"]}\nTitle: ${jsonResponse["title"]}";
        });
      } else {
        setState(() {
          _response = "Failed to create post: ${response.statusCode}";
        });
      }
    } catch (e) {
      setState(() {
        _response = "Error: $e";
      });
    } finally {
      setState(() {
        _isLoading = false;
      });
    }
  }

  @override
  void dispose() {
    _titleController.dispose();
    _bodyController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Post Data Example"),
      ),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          children: [
            TextField(
              controller: _titleController,
              decoration: const InputDecoration(labelText: "Title"),
            ),
            TextField(
              controller: _bodyController,
              decoration: const InputDecoration(labelText: "Body"),
            ),
            const SizedBox(height: 20),
            ElevatedButton(
              onPressed: _isLoading ? null : _postData,
              child: const Text("Create Post"),
            ),
            const SizedBox(height: 20),
            _isLoading
                ? const CircularProgressIndicator()
                : Text(
                    _response,
                    textAlign: TextAlign.center,
                    style: const TextStyle(fontSize: 16),
                  ),
          ],
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: PostDataScreen()));
}
```

## 3. Парсинг JSON-данных

Большинство API возвращают данные в формате JSON (JavaScript Object Notation). Для работы с JSON в Dart используется встроенная библиотека `dart:convert`.

*   **`json.decode(String jsonString)`:** Преобразует JSON-строку в объект Dart (обычно `Map<String, dynamic>` или `List<dynamic>`).
*   **`json.encode(Object dartObject)`:** Преобразует объект Dart в JSON-строку.

Для более сложных JSON-структур рекомендуется создавать модели данных (классы Dart), которые будут представлять вашу JSON-структуру. Это упрощает доступ к данным и делает код более безопасным.

**Пример модели данных и парсинга:**
```dart
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;
import 'dart:convert';

// 1. Создаем модель данных
class Post {
  final int userId;
  final int id;
  final String title;
  final String body;

  const Post({
    required this.userId,
    required this.id,
    required this.title,
    required this.body,
  });

  // Фабричный конструктор для создания Post из JSON
  factory Post.fromJson(Map<String, dynamic> json) {
    return Post(
      userId: json['userId'] as int,
      id: json['id'] as int,
      title: json['title'] as String,
      body: json['body'] as String,
    );
  }
}

class PostFetchingScreen extends StatefulWidget {
  const PostFetchingScreen({super.key});

  @override
  State<PostFetchingScreen> createState() => _PostFetchingScreenState();
}

class _PostFetchingScreenState extends State<PostFetchingScreen> {
  Post? _post;
  bool _isLoading = false;

  Future<void> _fetchPost() async {
    setState(() {
      _isLoading = true;
      _post = null;
    });

    try {
      final response = await http.get(Uri.parse("https://jsonplaceholder.typicode.com/posts/2"));

      if (response.statusCode == 200) {
        final Map<String, dynamic> jsonResponse = json.decode(response.body);
        setState(() {
          _post = Post.fromJson(jsonResponse); // Используем фабричный конструктор
        });
      } else {
        // Handle error
        print("Failed to load post: ${response.statusCode}");
      }
    } catch (e) {
      print("Error: $e");
    }
    finally {
      setState(() {
        _isLoading = false;
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Fetch Post Example"),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            ElevatedButton(
              onPressed: _isLoading ? null : _fetchPost,
              child: const Text("Fetch Post"),
            ),
            const SizedBox(height: 20),
            _isLoading
                ? const CircularProgressIndicator()
                : _post == null
                    ? const Text("Press button to fetch post")
                    : Card(
                        margin: const EdgeInsets.all(16),
                        child: Padding(
                          padding: const EdgeInsets.all(16.0),
                          child: Column(
                            crossAxisAlignment: CrossAxisAlignment.start,
                            children: [
                              Text(
                                _post!.title,
                                style: const TextStyle(fontSize: 20, fontWeight: FontWeight.bold),
                              ),
                              const SizedBox(height: 10),
                              Text(_post!.body),
                              const SizedBox(height: 10),
                              Text("User ID: ${_post!.userId}", style: const TextStyle(color: Colors.grey)),
                            ],
                          ),
                        ),
                      ),
          ],
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: PostFetchingScreen()));
}
```

## 4. Локальное хранение данных: `shared_preferences`

Для хранения небольших объемов простых данных (например, настроек пользователя, флагов) в Flutter часто используется пакет `shared_preferences`.

**Установка:**
Добавьте зависимость в `pubspec.yaml`:
```yaml
dependencies:
  flutter:
    sdk: flutter
  shared_preferences: ^2.2.2 # Используйте актуальную версию
```
Затем выполните `flutter pub get`.

**Пример использования:**
```dart
import 'package:flutter/material.dart';
import 'package:shared_preferences/shared_preferences.dart';

class SettingsScreen extends StatefulWidget {
  const SettingsScreen({super.key});

  @override
  State<SettingsScreen> createState() => _SettingsScreenState();
}

class _SettingsScreenState extends State<SettingsScreen> {
  bool _isDarkMode = false;
  String _userName = "";
  final TextEditingController _nameController = TextEditingController();

  @override
  void initState() {
    super.initState();
    _loadSettings();
  }

  Future<void> _loadSettings() async {
    final prefs = await SharedPreferences.getInstance();
    setState(() {
      _isDarkMode = prefs.getBool('isDarkMode') ?? false;
      _userName = prefs.getString('userName') ?? "Guest";
      _nameController.text = _userName;
    });
  }

  Future<void> _saveSettings() async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setBool('isDarkMode', _isDarkMode);
    await prefs.setString('userName', _userName);
    ScaffoldMessenger.of(context).showSnackBar(
      const SnackBar(content: Text('Settings saved!')), 
    );
  }

  @override
  void dispose() {
    _nameController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("User Settings"),
      ),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Row(
              mainAxisAlignment: MainAxisAlignment.spaceBetween,
              children: [
                const Text("Dark Mode"),
                Switch(
                  value: _isDarkMode,
                  onChanged: (bool value) {
                    setState(() {
                      _isDarkMode = value;
                    });
                  },
                ),
              ],
            ),
            const SizedBox(height: 20),
            TextField(
              controller: _nameController,
              decoration: const InputDecoration(labelText: "User Name"),
              onChanged: (value) {
                setState(() {
                  _userName = value;
                });
              },
            ),
            const SizedBox(height: 20),
            ElevatedButton(
              onPressed: _saveSettings,
              child: const Text("Save Settings"),
            ),
            const SizedBox(height: 20),
            Text("Current User: $_userName"),
            Text("Dark Mode Enabled: $_isDarkMode"),
          ],
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: SettingsScreen()));
}
```

## 5. Введение в Firebase (Firestore/Realtime Database) - краткий обзор

Для более сложных сценариев хранения данных, синхронизации в реальном времени и аутентификации пользователей часто используются облачные решения, такие как **Firebase** от Google.

Firebase предоставляет множество сервисов, но для хранения данных наиболее актуальны:

### Firestore (Cloud Firestore)

*   **Тип:** NoSQL-база данных, ориентированная на документы.
*   **Особенности:** Хранит данные в коллекциях документов. Отлично подходит для сложных, иерархических данных. Поддерживает запросы в реальном времени, что позволяет мгновенно обновлять UI при изменении данных на сервере. Имеет мощные возможности для офлайн-работы.
*   **Когда использовать:** Для большинства современных приложений, требующих гибкой структуры данных, масштабируемости и синхронизации в реальном времени.

### Realtime Database (Firebase Realtime Database)

*   **Тип:** NoSQL-база данных, ориентированная на JSON-дерево.
*   **Особенности:** Хранит данные в виде одного большого JSON-дерева. Также поддерживает синхронизацию в реальном времени. Проще в использовании для очень простых структур данных.
*   **Когда использовать:** Для приложений с простыми, плоскими структурами данных, где важна скорость и простота.

### Преимущества Firebase:
*   **Backend-as-a-Service (BaaS):** Позволяет разработчикам сосредоточиться на фронтенде, не беспокоясь о серверной инфраструктуре.
*   **Синхронизация в реальном времени:** Данные автоматически обновляются на всех подключенных клиентах.
*   **Офлайн-поддержка:** Приложения продолжают работать даже без подключения к интернету.
*   **Масштабируемость:** Автоматически масштабируется по мере роста приложения.
*   **Интеграция:** Легко интегрируется с другими сервисами Firebase (аутентификация, облачные функции, хранилище файлов).

**Установка (пример для Firestore):**
1.  Создайте проект Firebase на [console.firebase.google.com](https://console.firebase.google.com/).
2.  Добавьте приложение Flutter к вашему проекту Firebase, следуя инструкциям в консоли Firebase.
3.  Добавьте зависимости в `pubspec.yaml`:
    ```yaml
    dependencies:
      flutter:
        sdk: flutter
      firebase_core: ^2.24.2 # Используйте актуальную версию
      cloud_firestore: ^4.13.3 # Используйте актуальную версию
    ```
    Затем выполните `flutter pub get`.

**Инициализация Firebase (в `main()`):**
```dart
import 'package:firebase_core/firebase_core.dart';
import 'firebase_options.dart'; // Этот файл генерируется автоматически

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );
  runApp(const MyApp());
}
```

**Пример записи/чтения из Firestore:**
```dart
import 'package:flutter/material.dart';
import 'package:cloud_firestore/cloud_firestore.dart';

class FirestoreExampleScreen extends StatefulWidget {
  const FirestoreExampleScreen({super.key});

  @override
  State<FirestoreExampleScreen> createState() => _FirestoreExampleScreenState();
}

class _FirestoreExampleScreenState extends State<FirestoreExampleScreen> {
  final TextEditingController _messageController = TextEditingController();
  final FirebaseFirestore _firestore = FirebaseFirestore.instance;

  Future<void> _addMessage() async {
    if (_messageController.text.isNotEmpty) {
      await _firestore.collection('messages').add({
        'text': _messageController.text,
        'timestamp': FieldValue.serverTimestamp(),
      });
      _messageController.clear();
    }
  }

  @override
  void dispose() {
    _messageController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Firestore Example"),
      ),
      body: Column(
        children: [
          Expanded(
            child: StreamBuilder<QuerySnapshot>(
              stream: _firestore.collection('messages').orderBy('timestamp').snapshots(),
              builder: (context, snapshot) {
                if (snapshot.hasError) {
                  return Center(child: Text('Error: ${snapshot.error}'));
                }
                if (snapshot.connectionState == ConnectionState.waiting) {
                  return const Center(child: CircularProgressIndicator());
                }

                final messages = snapshot.data!.docs;

                return ListView.builder(
                  itemCount: messages.length,
                  itemBuilder: (context, index) {
                    final message = messages[index];
                    return ListTile(
                      title: Text(message['text']),
                      subtitle: Text(message['timestamp']?.toDate().toString() ?? 'No timestamp'),
                    );
                  },
                );
              },
            ),
          ),
          Padding(
            padding: const EdgeInsets.all(8.0),
            child: Row(
              children: [
                Expanded(
                  child: TextField(
                    controller: _messageController,
                    decoration: const InputDecoration(hintText: "Enter message"),
                  ),
                ),
                IconButton(
                  icon: const Icon(Icons.send),
                  onPressed: _addMessage,
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}

// Для запуска этого примера, вам нужно будет настроить Firebase в вашем проекте.
// main() функция должна быть изменена, как показано выше, и вам нужен файл firebase_options.dart.
// Это выходит за рамки простой лабораторной работы, но важно для понимания.
// void main() {
//   runApp(const MaterialApp(home: FirestoreExampleScreen()));
// }
```

**Примечание:** Для полноценной работы с Firebase требуется дополнительная настройка проекта, которая выходит за рамки простой лабораторной работы, но студентам следует знать о существовании таких мощных инструментов для работы с данными.

