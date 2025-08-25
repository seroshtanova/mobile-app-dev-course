# Лекция 21-22: Продвинутый UI/UX

## 1. Адаптивный дизайн и отзывчивый UI

В мире мобильных устройств существует огромное разнообразие размеров экранов, разрешений и ориентаций (портретная/альбомная). Создание приложений, которые выглядят и работают хорошо на всех этих устройствах, требует использования принципов **адаптивного дизайна (Adaptive Design)** и **отзывчивого UI (Responsive UI)**.

### Основные концепции:
*   **Адаптивный дизайн:** Приложение адаптируется к различным размерам экрана, предоставляя разные макеты или компоненты для разных устройств (например, отдельный макет для планшетов).
*   **Отзывчивый UI:** Элементы UI динамически изменяют свой размер и расположение в зависимости от доступного пространства, сохраняя при этом один и тот же макет.

### Инструменты Flutter для адаптивного/отзывчивого дизайна:

1.  **`MediaQuery`:** Позволяет получить информацию о текущем медиа-запросе (размер экрана, ориентация, плотность пикселей и т.д.).
    ```dart
    // Получение ширины и высоты экрана
    double screenWidth = MediaQuery.of(context).size.width;
    double screenHeight = MediaQuery.of(context).size.height;

    // Проверка ориентации
    bool isPortrait = MediaQuery.of(context).orientation == Orientation.portrait;
    ```

2.  **`LayoutBuilder`:** Позволяет строить виджеты в зависимости от доступных ограничений (constraints) родительского виджета. Это особенно полезно, когда виджет должен адаптироваться к части экрана, а не ко всему экрану.
    ```dart
    LayoutBuilder(
      builder: (BuildContext context, BoxConstraints constraints) {
        if (constraints.maxWidth > 600) {
          return const Text("Large Screen Layout");
        } else {
          return const Text("Small Screen Layout");
        }
      },
    )
    ```

3.  **`FractionallySizedBox`:** Позволяет задавать размер дочернего виджета как долю от доступного пространства.
    ```dart
    FractionallySizedBox(
      widthFactor: 0.8, // Занимает 80% ширины родителя
      heightFactor: 0.5, // Занимает 50% высоты родителя
      child: Container(color: Colors.blue),
    )
    ```

4.  **`Expanded` и `Flexible`:** Используются внутри `Row` или `Column` для распределения доступного пространства между дочерними элементами.
    *   `Expanded`: Заставляет дочерний виджет заполнить все доступное пространство.
    *   `Flexible`: Позволяет дочернему виджету занимать только необходимое пространство, но при этом может быть расширен.

5.  **`AspectRatio`:** Позволяет задать фиксированное соотношение сторон для виджета, независимо от его размера.

6.  **`OrientationBuilder`:** Позволяет строить виджеты в зависимости от текущей ориентации устройства.

**Пример адаптивного UI с `LayoutBuilder`:**
```dart
import 'package:flutter/material.dart';

class ResponsiveLayoutScreen extends StatelessWidget {
  const ResponsiveLayoutScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Responsive Layout Example'),
      ),
      body: Center(
        child: LayoutBuilder(
          builder: (BuildContext context, BoxConstraints constraints) {
            if (constraints.maxWidth > 600) {
              // Макет для широких экранов (например, планшетов в альбомной ориентации)
              return Row(
                mainAxisAlignment: MainAxisAlignment.spaceEvenly,
                children: [
                  Container(
                    width: 200,
                    height: 200,
                    color: Colors.blue,
                    child: const Center(child: Text('Widget A', style: TextStyle(color: Colors.white))),
                  ),
                  Container(
                    width: 200,
                    height: 200,
                    color: Colors.green,
                    child: const Center(child: Text('Widget B', style: TextStyle(color: Colors.white))),
                  ),
                ],
              );
            } else {
              // Макет для узких экранов (например, телефонов)
              return Column(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  Container(
                    width: 150,
                    height: 150,
                    color: Colors.blue,
                    child: const Center(child: Text('Widget A', style: TextStyle(color: Colors.white))),
                  ),
                  const SizedBox(height: 20),
                  Container(
                    width: 150,
                    height: 150,
                    color: Colors.green,
                    child: const Center(child: Text('Widget B', style: TextStyle(color: Colors.white))),
                  ),
                ],
              );
            }
          },
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: ResponsiveLayoutScreen()));
}
```

## 2. Slivers: гибкие прокручиваемые списки

**Slivers** — это продвинутые прокручиваемые виджеты во Flutter, которые позволяют создавать сложные прокручиваемые эффекты, такие как сжимающиеся заголовки (collapsible app bars), прокручиваемые списки с различными типами элементов и многое другое. Они дают гораздо больший контроль над тем, как элементы ведут себя при прокрутке, по сравнению с обычными `ListView` или `GridView`.

### Основные Slivers:
*   **`CustomScrollView`:** Основной виджет для работы со Slivers. Он принимает список `Sliver` в своем свойстве `slivers`.
*   **`SliverAppBar`:** Аппбар, который может сжиматься или расширяться при прокрутке.
*   **`SliverList`:** Эквивалент `ListView.builder` для Slivers.
*   **`SliverGrid`:** Эквивалент `GridView.builder` для Slivers.
*   **`SliverToBoxAdapter`:** Позволяет вставить обычный (не-Sliver) виджет в `CustomScrollView`.
*   **`SliverFillRemaining`:** Заполняет оставшееся пространство в `CustomScrollView`.

**Пример использования Slivers (`CustomScrollView` с `SliverAppBar` и `SliverList`):**
```dart
import 'package:flutter/material.dart';

class SliversScreen extends StatelessWidget {
  const SliversScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: CustomScrollView(
        slivers: <Widget>[
          SliverAppBar(
            expandedHeight: 200.0, // Высота аппбара при раскрытии
            floating: false, // Аппбар не исчезает при прокрутке вниз
            pinned: true, // Аппбар остается видимым при прокрутке вверх
            flexibleSpace: FlexibleSpaceBar(
              title: const Text('Sliver AppBar Example'),
              background: Image.network(
                'https://picsum.photos/800/400?random=1', // Пример фонового изображения
                fit: BoxFit.cover,
              ),
            ),
          ),
          SliverList(
            delegate: SliverChildBuilderDelegate(
              (BuildContext context, int index) {
                return Container(
                  color: index.isEven ? Colors.white : Colors.grey[200],
                  height: 100.0,
                  child: Center(
                    child: Text('Item $index', style: const TextStyle(fontSize: 24)),
                  ),
                );
              },
              childCount: 50, // Количество элементов в списке
            ),
          ),
        ],
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: SliversScreen()));
}
```

## 3. Кастомная отрисовка с `CustomPainter`

Когда стандартные виджеты или композиция не могут обеспечить необходимый уровень контроля над отрисовкой, можно использовать `CustomPainter`. Он позволяет рисовать произвольные формы, линии, текст и изображения непосредственно на холсте (Canvas).

### Основные компоненты:
*   **`CustomPaint`:** Виджет, который принимает `CustomPainter` и `CustomPainter` для отрисовки.
*   **`CustomPainter`:** Абстрактный класс, который вы должны реализовать. Он имеет два основных метода:
    *   `paint(Canvas canvas, Size size)`: Здесь вы выполняете всю отрисовку, используя объект `Canvas`.
    *   `shouldRepaint(covariant CustomPainter oldDelegate)`: Определяет, нужно ли перерисовывать виджет при изменении его свойств. Возвращает `true`, если нужна перерисовка.

### `Canvas` и `Paint`:
*   **`Canvas`:** Предоставляет методы для рисования (например, `drawLine`, `drawRect`, `drawCircle`, `drawPath`, `drawImage`).
*   **`Paint`:** Определяет, как будет рисоваться (цвет, стиль, толщина линии, заливка).

**Пример использования `CustomPainter` (рисование круга и линии):**
```dart
import 'package:flutter/material.dart';
import 'dart:math' as math;

class MyCustomPainter extends CustomPainter {
  final double animationValue;

  MyCustomPainter(this.animationValue);

  @override
  void paint(Canvas canvas, Size size) {
    final paintCircle = Paint()
      ..color = Colors.blue.withOpacity(0.7)
      ..style = PaintingStyle.fill;

    final paintLine = Paint()
      ..color = Colors.red
      ..strokeWidth = 5.0
      ..style = PaintingStyle.stroke
      ..strokeCap = StrokeCap.round;

    // Рисуем круг в центре
    final center = Offset(size.width / 2, size.height / 2);
    final radius = size.width * 0.4 * animationValue; // Анимируем радиус
    canvas.drawCircle(center, radius, paintCircle);

    // Рисуем линию, исходящую из центра
    final lineLength = size.width * 0.3;
    final endPoint = Offset(
      center.dx + lineLength * math.cos(animationValue * 2 * math.pi), // Анимируем угол
      center.dy + lineLength * math.sin(animationValue * 2 * math.pi),
    );
    canvas.drawLine(center, endPoint, paintLine);

    // Рисуем текст
    final textPainter = TextPainter(
      text: TextSpan(
        text: 'Flutter Custom Paint',
        style: TextStyle(
          color: Colors.black,
          fontSize: 20.0,
          fontWeight: FontWeight.bold,
        ),
      ),
      textDirection: TextDirection.ltr,
    );
    textPainter.layout(minWidth: 0, maxWidth: size.width);
    textPainter.paint(canvas, Offset(center.dx - textPainter.width / 2, center.dy + radius + 10));
  }

  @override
  bool shouldRepaint(covariant MyCustomPainter oldDelegate) {
    return oldDelegate.animationValue != animationValue;
  }
}

class CustomPaintScreen extends StatefulWidget {
  const CustomPaintScreen({super.key});

  @override
  State<CustomPaintScreen> createState() => _CustomPaintScreenState();
}

class _CustomPaintScreenState extends State<CustomPaintScreen> with SingleTickerProviderStateMixin {
  late AnimationController _controller;

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(
      duration: const Duration(seconds: 3),
      vsync: this,
    )..repeat(reverse: true);
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Custom Painter Example'),
      ),
      body: Center(
        child: AnimatedBuilder(
          animation: _controller,
          builder: (context, child) {
            return CustomPaint(
              size: Size(MediaQuery.of(context).size.width * 0.8, MediaQuery.of(context).size.width * 0.8), // Задаем размер холста
              painter: MyCustomPainter(_controller.value),
            );
          },
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: CustomPaintScreen()));
}
```

