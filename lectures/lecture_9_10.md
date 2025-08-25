# Лекция 9-10: Навигация и маршрутизация

## 1. Понятие навигации в мобильных приложениях

Навигация в мобильных приложениях — это способ, которым пользователи перемещаются между различными экранами (страницами) приложения. Эффективная и интуитивно понятная навигация является ключевым элементом хорошего пользовательского опыта (UX).

Во Flutter навигация осуществляется с помощью **Навигатора (Navigator)**, который управляет стеком `Route` (маршрутов). Каждый экран в приложении представлен как `Route`. Когда вы переходите на новый экран, он помещается на вершину стека. Когда вы возвращаетесь назад, текущий экран удаляется из стека.

**Основные концепции:**
*   **Стек маршрутов (Route Stack):** Навигатор работает как стек. Когда вы "пушите" (push) новый маршрут, он добавляется на вершину стека. Когда вы "попаете" (pop) маршрут, он удаляется с вершины, и предыдущий маршрут становится активным.
*   **Маршрут (Route):** Абстрактное представление экрана или страницы в приложении. Во Flutter чаще всего используются `MaterialPageRoute` для создания маршрутов, которые соответствуют стилю Material Design.

## 2. Переход между экранами: Navigator.push и Navigator.pop

Flutter предоставляет простые методы для управления стеком маршрутов.

### `Navigator.push()`

Используется для перехода на новый экран. Он помещает новый маршрут на вершину стека.

**Синтаксис:**
```dart
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => const NewScreen(),
  ),
);
```
*   `context`: Объект `BuildContext`, который предоставляет доступ к дереву виджетов. Он необходим для того, чтобы Навигатор знал, откуда происходит навигация.
*   `MaterialPageRoute`: Создает маршрут, который анимирует переход на новый экран в соответствии с Material Design.
*   `builder`: Функция, которая возвращает виджет нового экрана.

**Пример:**
```dart
import 'package:flutter/material.dart';

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Home Screen')),
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            Navigator.push(
              context,
              MaterialPageRoute(
                builder: (context) => const DetailScreen(),
              ),
            );
          },
          child: const Text('Go to Detail Screen'),
        ),
      ),
    );
  }
}

class DetailScreen extends StatelessWidget {
  const DetailScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Detail Screen')),
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            Navigator.pop(context); // Возвращаемся на предыдущий экран
          },
          child: const Text('Go Back'),
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: HomeScreen()));
}
```

### `Navigator.pop()`

Используется для возврата на предыдущий экран. Он удаляет текущий маршрут с вершины стека.

**Синтаксис:**
```dart
Navigator.pop(context);
```

## 3. Передача данных между экранами

Часто возникает необходимость передавать данные с одного экрана на другой.

### Передача данных вперед (от родителя к дочернему)

Данные передаются через конструктор дочернего виджета.

**Пример:**
```dart
import 'package:flutter/material.dart';

class ProductListScreen extends StatelessWidget {
  const ProductListScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Product List')),
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            Navigator.push(
              context,
              MaterialPageRoute(
                builder: (context) => const ProductDetailScreen(productName: 'Laptop', price: 1200.0),
              ),
            );
          },
          child: const Text('View Laptop Details'),
        ),
      ),
    );
  }
}

class ProductDetailScreen extends StatelessWidget {
  final String productName;
  final double price;

  const ProductDetailScreen({super.key, required this.productName, required this.price});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(productName)),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('Product: $productName', style: const TextStyle(fontSize: 24)),
            Text('Price: $${price.toStringAsFixed(2)}', style: const TextStyle(fontSize: 20)),
            ElevatedButton(
              onPressed: () {
                Navigator.pop(context);
              },
              child: const Text('Go Back'),
            ),
          ],
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: ProductListScreen()));
}
```

### Передача данных назад (от дочернего к родителю)

Данные передаются обратно с помощью `Navigator.pop()`.

**Пример:**
```dart
import 'package:flutter/material.dart';

class SelectItemScreen extends StatefulWidget {
  const SelectItemScreen({super.key});

  @override
  State<SelectItemScreen> createState() => _SelectItemScreenState();
}

class _SelectItemScreenState extends State<SelectItemScreen> {
  String _selectedItem = 'No item selected';

  Future<void> _navigateAndSelectItem(BuildContext context) async {
    final result = await Navigator.push(
      context,
      MaterialPageRoute(
        builder: (context) => const ItemSelectionScreen(),
      ),
    );

    if (!mounted) return; // Проверка, что виджет все еще в дереве

    if (result != null) {
      setState(() {
        _selectedItem = result as String;
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Select Item')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text(_selectedItem, style: const TextStyle(fontSize: 24)),
            ElevatedButton(
              onPressed: () => _navigateAndSelectItem(context),
              child: const Text('Select an Item'),
            ),
          ],
        ),
      ),
    );
  }
}

class ItemSelectionScreen extends StatelessWidget {
  const ItemSelectionScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Choose Item')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            ElevatedButton(
              onPressed: () {
                Navigator.pop(context, 'Item A Selected');
              },
              child: const Text('Select Item A'),
            ),
            ElevatedButton(
              onPressed: () {
                Navigator.pop(context, 'Item B Selected');
              },
              child: const Text('Select Item B'),
            ),
          ],
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: SelectItemScreen()));
}
```

## 4. Именованные маршруты (Named Routes)

Для более сложной навигации и лучшей организации кода можно использовать именованные маршруты. Это позволяет обращаться к экранам по их именам, а не создавать `MaterialPageRoute` каждый раз.

### Определение именованных маршрутов

Именованные маршруты определяются в свойстве `routes` виджета `MaterialApp`.

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MaterialApp(
    initialRoute: '/', // Начальный маршрут
    routes: {
      '/': (context) => const HomeScreen(),
      '/detail': (context) => const DetailScreen(),
      '/settings': (context) => const SettingsScreen(),
    },
  ));
}

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Home Screen')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            ElevatedButton(
              onPressed: () {
                Navigator.pushNamed(context, '/detail');
              },
              child: const Text('Go to Detail Screen'),
            ),
            ElevatedButton(
              onPressed: () {
                Navigator.pushNamed(context, '/settings');
              },
              child: const Text('Go to Settings'),
            ),
          ],
        ),
      ),
    );
  }
}

class DetailScreen extends StatelessWidget {
  const DetailScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Detail Screen')),
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            Navigator.pop(context);
          },
          child: const Text('Go Back'),
        ),
      ),
    );
  }
}

class SettingsScreen extends StatelessWidget {
  const SettingsScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Settings Screen')),
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            Navigator.pop(context);
          },
          child: const Text('Go Back'),
        ),
      ),
    );
  }
}
```

### Переход по именованным маршрутам

*   **`Navigator.pushNamed()`**: Переходит на новый экран по его имени.
    ```dart
    Navigator.pushNamed(context, '/detail');
    ```
*   **`Navigator.popAndPushNamed()`**: Удаляет текущий маршрут и переходит на новый.
*   **`Navigator.pushReplacementNamed()`**: Заменяет текущий маршрут новым.
*   **`Navigator.of(context).pushNamedAndRemoveUntil()`**: Переходит на новый маршрут и удаляет все предыдущие маршруты до определенного условия.

### Передача данных с именованными маршрутами

Данные передаются через аргументы `arguments`.

```dart
// На первом экране
Navigator.pushNamed(
  context,
  '/detail',
  arguments: {
    'id': 123,
    'name': 'Product A',
  },
);

// На втором экране
class DetailScreen extends StatelessWidget {
  const DetailScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final args = ModalRoute.of(context)!.settings.arguments as Map<String, dynamic>;
    final int id = args['id'];
    final String name = args['name'];

    return Scaffold(
      appBar: AppBar(title: Text('Product $id')),
      body: Center(
        child: Text('Product Name: $name'),
      ),
    );
  }
}
```

## 5. Нижняя навигационная панель (BottomNavigationBar)

`BottomNavigationBar` — это виджет, который отображает несколько пунктов назначения в нижней части экрана. Он часто используется для переключения между основными разделами приложения.

**Основные свойства:**
*   `items`: Список `BottomNavigationBarItem`, каждый из которых представляет собой вкладку с иконкой и текстом.
*   `currentIndex`: Индекс текущей выбранной вкладки.
*   `onTap`: Callback-функция, вызываемая при нажатии на вкладку.

**Пример:**
```dart
import 'package:flutter/material.dart';

class MainScreen extends StatefulWidget {
  const MainScreen({super.key});

  @override
  State<MainScreen> createState() => _MainScreenState();
}

class _MainScreenState extends State<MainScreen> {
  int _selectedIndex = 0;

  static const List<Widget> _widgetOptions = <Widget>[
    Text(
      'Index 0: Home',
      style: TextStyle(fontSize: 30, fontWeight: FontWeight.bold),
    ),
    Text(
      'Index 1: Search',
      style: TextStyle(fontSize: 30, fontWeight: FontWeight.bold),
    ),
    Text(
      'Index 2: Profile',
      style: TextStyle(fontSize: 30, fontWeight: FontWeight.bold),
    ),
  ];

  void _onItemTapped(int index) {
    setState(() {
      _selectedIndex = index;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Bottom Navigation Bar Example')),
      body: Center(
        child: _widgetOptions.elementAt(_selectedIndex),
      ),
      bottomNavigationBar: BottomNavigationBar(
        items: const <BottomNavigationBarItem>[
          BottomNavigationBarItem(
            icon: Icon(Icons.home),
            label: 'Home',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.search),
            label: 'Search',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.person),
            label: 'Profile',
          ),
        ],
        currentIndex: _selectedIndex,
        selectedItemColor: Colors.amber[800],
        onTap: _onItemTapped,
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: MainScreen()));
}
```

