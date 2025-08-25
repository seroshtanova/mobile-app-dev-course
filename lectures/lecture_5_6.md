# Лекция 5-6: Виджеты и основы UI

## 1. Понятие виджета: StatelessWidget и StatefulWidget

Во Flutter весь пользовательский интерфейс (UI) строится из **виджетов (Widgets)**. Виджеты — это строительные блоки, которые описывают, как должен выглядеть и вести себя элемент UI. Они могут быть как видимыми элементами (кнопки, текст, изображения), так и невидимыми (макеты, отступы, контроллеры).

Существует два основных типа виджетов во Flutter:

### StatelessWidget (Виджет без состояния)

*   **Определение:** Виджет, который не изменяет свое состояние после создания. Его внешний вид и поведение полностью зависят от параметров, переданных ему при создании (конструктора).
*   **Когда использовать:** Для статических частей UI, которые не меняются в ответ на действия пользователя или внешние события. Примеры: `Text`, `Icon`, `Image`, `AppBar`, `Padding`, `Row`, `Column`.
*   **Жизненный цикл:** `StatelessWidget` имеет простой жизненный цикл. Он создается, метод `build()` вызывается один раз для построения UI, и после этого виджет не изменяется, пока не будет перестроен родительским виджетом.

**Пример:**
```dart
import 'package:flutter/material.dart';

class MyTextWidget extends StatelessWidget {
  final String text;

  const MyTextWidget({super.key, required this.text});

  @override
  Widget build(BuildContext context) {
    return Text(
      text,
      style: const TextStyle(fontSize: 24, color: Colors.blue),
    );
  }
}

void main() {
  runApp(const MaterialApp(
    home: Scaffold(
      body: Center(
        child: MyTextWidget(text: 'Hello from StatelessWidget'),
      ),
    ),
  ));
}
```

### StatefulWidget (Виджет с состоянием)

*   **Определение:** Виджет, который может изменять свое состояние в течение времени жизни. Его внешний вид и поведение могут меняться в ответ на действия пользователя, сетевые события или другие изменения данных.
*   **Когда использовать:** Для динамических частей UI, которые должны обновляться. Примеры: `Checkbox`, `Slider`, `TextField`, а также виджеты, которые отображают данные, полученные из сети или от пользователя.
*   **Жизненный цикл:** `StatefulWidget` состоит из двух частей: самого `StatefulWidget` и объекта `State`. Объект `State` хранит изменяемое состояние и логику виджета. Метод `setState()` вызывается для уведомления фреймворка о том, что состояние изменилось, и виджет должен быть перестроен.

**Пример:**
```dart
import 'package:flutter/material.dart';

class CounterWidget extends StatefulWidget {
  const CounterWidget({super.key});

  @override
  State<CounterWidget> createState() => _CounterWidgetState();
}

class _CounterWidgetState extends State<CounterWidget> {
  int _counter = 0;

  void _incrementCounter() {
    setState(() {
      _counter++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      mainAxisAlignment: MainAxisAlignment.center,
      children: [
        Text(
          'Counter: $_counter',
          style: const TextStyle(fontSize: 30),
        ),
        ElevatedButton(
          onPressed: _incrementCounter,
          child: const Text('Increment'),
        ),
      ],
    );
  }
}

void main() {
  runApp(const MaterialApp(
    home: Scaffold(
      body: Center(
        child: CounterWidget(),
      ),
    ),
  ));
}
```

## 2. Основные виджеты для макетирования (Container, Row, Column, Stack)

Flutter предоставляет мощные виджеты для создания сложных макетов. Они позволяют располагать элементы UI в различных конфигурациях.

### Container

`Container` — это универсальный виджет, который может содержать другие виджеты и предоставляет широкие возможности для стилизации и позиционирования. Он может быть использован для добавления отступов, полей, границ, фона, теней и трансформаций.

**Основные свойства:**
*   `child`: Виджет, который содержится внутри `Container`.
*   `padding`: Внутренние отступы (пространство между содержимым и границей `Container`).
*   `margin`: Внешние отступы (пространство вокруг `Container`).
*   `color`: Цвет фона `Container`.
*   `decoration`: Более сложные декорации, такие как границы, тени, градиенты. Если используется `decoration`, свойство `color` должно быть внутри `decoration`.
*   `width`, `height`: Ширина и высота `Container`.
*   `alignment`: Выравнивание дочернего виджета внутри `Container`.

**Пример:**
```dart
Container(
  margin: const EdgeInsets.all(10.0),
  padding: const EdgeInsets.all(20.0),
  color: Colors.blue,
  child: const Text(
    'Hello Container',
    style: TextStyle(color: Colors.white),
  ),
)
```

### Row (Ряд)

`Row` — виджет, который располагает свои дочерние виджеты горизонтально.

**Основные свойства:**
*   `children`: Список виджетов, которые будут расположены в ряду.
*   `mainAxisAlignment`: Как дочерние виджеты должны быть расположены вдоль главной оси (горизонтально).
    *   `start`, `end`, `center`, `spaceBetween`, `spaceAround`, `spaceEvenly`.
*   `crossAxisAlignment`: Как дочерние виджеты должны быть расположены вдоль поперечной оси (вертикально).
    *   `start`, `end`, `center`, `stretch`, `baseline`.

**Пример:**
```dart
Row(
  mainAxisAlignment: MainAxisAlignment.spaceAround,
  children: const [
    Icon(Icons.home),
    Icon(Icons.star),
    Icon(Icons.settings),
  ],
)
```

### Column (Колонка)

`Column` — виджет, который располагает свои дочерние виджеты вертикально.

**Основные свойства:**
*   `children`: Список виджетов, которые будут расположены в колонке.
*   `mainAxisAlignment`: Как дочерние виджеты должны быть расположены вдоль главной оси (вертикально).
    *   `start`, `end`, `center`, `spaceBetween`, `spaceAround`, `spaceEvenly`.
*   `crossAxisAlignment`: Как дочерние виджеты должны быть расположены вдоль поперечной оси (горизонтально).
    *   `start`, `end`, `center`, `stretch`, `baseline`.

**Пример:**
```dart
Column(
  mainAxisAlignment: MainAxisAlignment.center,
  crossAxisAlignment: CrossAxisAlignment.center,
  children: const [
    Text('First item'),
    Text('Second item'),
    Text('Third item'),
  ],
)
```

### Stack (Стек)

`Stack` — виджет, который позволяет располагать виджеты друг над другом (как стопка карт). Виджеты в `Stack` могут быть позиционированы относительно краев `Stack`.

**Основные свойства:**
*   `children`: Список виджетов, которые будут наложены друг на друга.
*   `alignment`: Как дочерние виджеты должны быть выровнены по умолчанию.
*   `fit`: Как непозиционированные дочерние виджеты должны заполнять `Stack`.

**Пример:**
```dart
Stack(
  children: <Widget>[
    Container(
      width: 100,
      height: 100,
      color: Colors.red,
    ),
    Positioned(
      top: 20,
      left: 20,
      child: Container(
        width: 60,
        height: 60,
        color: Colors.blue,
      ),
    ),
  ],
)
```

## 3. Текстовые виджеты, кнопки, изображения

Flutter предоставляет базовые виджеты для отображения текста, интерактивных кнопок и изображений.

### Text (Текст)

`Text` — виджет для отображения текстовых строк.

**Основные свойства:**
*   `data`: Строка текста для отображения.
*   `style`: `TextStyle` для настройки шрифта, размера, цвета, жирности и т.д.
*   `textAlign`: Выравнивание текста.
*   `maxLines`, `overflow`: Управление отображением длинного текста.

**Пример:**
```dart
Text(
  'This is some text.',
  style: TextStyle(
    fontSize: 20,
    color: Colors.green,
    fontWeight: FontWeight.bold,
  ),
  textAlign: TextAlign.center,
)
```

### Кнопки

Flutter предлагает несколько типов кнопок:

*   **`ElevatedButton`**: Кнопка с тенью, которая поднимается при нажатии.
*   **`TextButton`**: Простая текстовая кнопка без тени.
*   **`OutlinedButton`**: Кнопка с контуром.
*   **`IconButton`**: Кнопка, содержащая только иконку.
*   **`FloatingActionButton` (FAB)**: Круглая кнопка, обычно используемая для основного действия на экране.

Все кнопки имеют свойство `onPressed`, которое принимает функцию, вызываемую при нажатии.

**Пример:**
```dart
Column(
  children: [
    ElevatedButton(
      onPressed: () {
        print('Elevated Button pressed');
      },
      child: const Text('Click Me'),
    ),
    TextButton(
      onPressed: () {
        print('Text Button pressed');
      },
      child: const Text('Learn More'),
    ),
    IconButton(
      onPressed: () {
        print('Icon Button pressed');
      },
      icon: const Icon(Icons.favorite),
    ),
  ],
)
```

### Image (Изображение)

`Image` — виджет для отображения изображений. Изображения могут быть загружены из различных источников:

*   **`Image.asset()`**: Из локальных ресурсов проекта (папка `assets`).
*   **`Image.network()`**: Из интернета по URL.
*   **`Image.file()`**: Из файловой системы устройства.
*   **`Image.memory()`**: Из байтов в памяти.

**Основные свойства:**
*   `src`: Путь к изображению (для `Image.asset`, `Image.network`).
*   `width`, `height`: Ширина и высота изображения.
*   `fit`: Как изображение должно быть масштабировано внутри своего контейнера (`BoxFit.cover`, `BoxFit.contain`, `BoxFit.fill` и т.д.).

**Пример:**
```dart
Column(
  children: [
    // Изображение из интернета
    Image.network(
      'https://flutter.dev/images/flutter-logo-sharing.png',
      width: 100,
      height: 100,
    ),
    // Изображение из локальных ресурсов (предполагается, что оно есть в assets/images/logo.png)
    // Для этого нужно добавить в pubspec.yaml:
    // flutter:
    //   assets:
    //     - assets/images/
    Image.asset(
      'assets/images/logo.png',
      width: 100,
      height: 100,
    ),
  ],
)
```

## 4. Работа с отступами и выравниванием

Правильное использование отступов и выравнивания критически важно для создания хорошо выглядящего UI.

### Padding (Внутренние отступы)

`Padding` — виджет, который добавляет пустое пространство вокруг своего дочернего виджета. Это внутренний отступ.

**Пример:**
```dart
Padding(
  padding: const EdgeInsets.all(16.0), // Отступ со всех сторон
  child: Text('Text with padding'),
)

Padding(
  padding: const EdgeInsets.symmetric(horizontal: 20.0, vertical: 10.0), // Горизонтальный и вертикальный отступ
  child: Text('Text with symmetric padding'),
)

Padding(
  padding: const EdgeInsets.only(left: 10.0, top: 5.0), // Отступ только слева и сверху
  child: Text('Text with specific padding'),
)
```

### Margin (Внешние отступы)

`Margin` — это внешние отступы, которые добавляются вокруг виджета. Обычно `margin` задается с помощью виджета `Container`.

**Пример:**
```dart
Container(
  margin: const EdgeInsets.all(10.0),
  color: Colors.red,
  child: const Text('Text in a container with margin'),
)
```

### Align (Выравнивание)

`Align` — виджет, который выравнивает своего дочернего виджета внутри себя.

**Пример:**
```dart
SizedBox(
  width: 200,
  height: 200,
  child: Align(
    alignment: Alignment.bottomRight, // Выравнивание в правом нижнем углу
    child: Text('Bottom Right'),
  ),
)
```

### Center (Центрирование)

`Center` — виджет, который центрирует своего дочернего виджета.

**Пример:**
```dart
Center(
  child: Text('Centered Text'),
)
```

## 5. Горячая перезагрузка и горячий рестарт

Эти две функции являются одними из ключевых преимуществ Flutter, значительно ускоряющих процесс разработки.

### Горячая перезагрузка (Hot Reload)

*   **Что это:** Позволяет мгновенно применять изменения в коде к запущенному приложению без потери текущего состояния UI и данных. Это достигается путем инъекции нового кода в работающую Dart Virtual Machine.
*   **Когда использовать:** Для быстрых итераций при изменении UI, добавлении новых функций, исправлении ошибок.
*   **Как использовать:** Просто сохраните файл после внесения изменений. В IDE (VS Code, Android Studio) обычно есть кнопка Hot Reload (иконка молнии).

### Горячий рестарт (Hot Restart)

*   **Что это:** Перезапускает приложение с нуля, сбрасывая все состояние, но без полной перекомпиляции и переустановки приложения. Это быстрее, чем полная пересборка.
*   **Когда использовать:** Когда изменения затрагивают состояние приложения, которое не может быть обновлено с помощью Hot Reload (например, изменения в `main()` или `initState()`, глобальные переменные).
*   **Как использовать:** В IDE обычно есть кнопка Hot Restart (иконка круговой стрелки).

