# Лекция 19-20: Анимации и кастомные виджеты

## 1. Введение в анимации во Flutter

Анимации делают пользовательский интерфейс более динамичным, интуитивно понятным и приятным в использовании. Flutter предоставляет мощную и гибкую систему анимации.

### Основные концепции:
*   **`Animation`:** Абстрактный класс, который представляет значение, изменяющееся со временем. Он не знает, что отображается на экране.
*   **`AnimationController`:** Управляет `Animation`. Он генерирует новые значения при каждом кадре (тик) и может быть запущен вперед, назад, остановлен или повторен. `AnimationController` требует `TickerProvider` (обычно `SingleTickerProviderStateMixin` или `TickerProviderStateMixin`).
*   **`Tween`:** Определяет диапазон значений, между которыми происходит анимация (например, от 0.0 до 1.0). `Tween` не хранит состояние, а только интерполирует значения.
*   **`CurvedAnimation`:** Позволяет применять нелинейные кривые к анимации, чтобы сделать ее более естественной (например, `Curves.easeOut`, `Curves.bounceIn`).

### Виды анимаций:
*   **Implicit Animations (Неявные анимации):** Простейший способ добавления анимаций. Используются виджеты, которые автоматически анимируют изменения своих свойств (например, `AnimatedContainer`, `AnimatedOpacity`). Идеально подходят для простых, одноразовых анимаций.
*   **Explicit Animations (Явные анимации):** Предоставляют полный контроль над анимацией с помощью `AnimationController` и `Tween`. Используются для сложных, настраиваемых анимаций, повторяющихся анимаций или анимаций, управляемых пользователем.

### Пример Implicit Animation (`AnimatedContainer`):
```dart
import 'package:flutter/material.dart';

class ImplicitAnimationScreen extends StatefulWidget {
  const ImplicitAnimationScreen({super.key});

  @override
  State<ImplicitAnimationScreen> createState() => _ImplicitAnimationScreenState();
}

class _ImplicitAnimationScreenState extends State<ImplicitAnimationScreen> {
  bool _isExpanded = false;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Implicit Animation Example'),
      ),
      body: Center(
        child: GestureDetector(
          onTap: () {
            setState(() {
              _isExpanded = !_isExpanded;
            });
          },
          child: AnimatedContainer(
            duration: const Duration(seconds: 1),
            curve: Curves.fastOutSlowIn,
            width: _isExpanded ? 200.0 : 100.0,
            height: _isExpanded ? 200.0 : 100.0,
            color: _isExpanded ? Colors.blue : Colors.red,
            alignment: _isExpanded ? Alignment.center : AlignmentDirectional.topCenter,
            child: AnimatedDefaultTextStyle(
              duration: const Duration(seconds: 1),
              style: TextStyle(
                color: _isExpanded ? Colors.white : Colors.black,
                fontWeight: FontWeight.bold,
                fontSize: _isExpanded ? 24.0 : 16.0,
              ),
              child: const Text('Tap Me'),
            ),
          ),
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: ImplicitAnimationScreen()));
}
```

### Пример Explicit Animation (простой FadeIn/FadeOut):
```dart
import 'package:flutter/material.dart';

class ExplicitAnimationScreen extends StatefulWidget {
  const ExplicitAnimationScreen({super.key});

  @override
  State<ExplicitAnimationScreen> createState() => _ExplicitAnimationScreenState();
}

class _ExplicitAnimationScreenState extends State<ExplicitAnimationScreen> with SingleTickerProviderStateMixin {
  late AnimationController _controller;
  late Animation<double> _animation;

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(
      duration: const Duration(seconds: 2),
      vsync: this,
    );
    _animation = Tween<double>(begin: 0.0, end: 1.0).animate(_controller);

    // Запускаем анимацию при инициализации
    _controller.forward();

    // Повторяем анимацию
    _controller.addStatusListener((status) {
      if (status == AnimationStatus.completed) {
        _controller.reverse();
      } else if (status == AnimationStatus.dismissed) {
        _controller.forward();
      }
    });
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
        title: const Text('Explicit Animation Example'),
      ),
      body: Center(
        child: FadeTransition(
          opacity: _animation,
          child: const FlutterLogo(size: 150.0),
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: ExplicitAnimationScreen()));
}
```

## 2. Создание кастомных виджетов

Flutter предоставляет богатый набор встроенных виджетов, но иногда требуется создать что-то уникальное, что не покрывается стандартными компонентами. Для этого используются **кастомные виджеты**.

### Когда создавать кастомные виджеты?
*   Когда существующие виджеты не могут быть настроены для достижения желаемого дизайна или функциональности.
*   Когда вы хотите инкапсулировать сложную логику или UI в переиспользуемый компонент.
*   Для оптимизации производительности, если стандартные виджеты слишком тяжелы или неэффективны для вашей задачи.

### Типы кастомных виджетов:
*   **Композиция (Composition):** Самый распространенный и рекомендуемый подход. Вы создаете новый виджет, комбинируя существующие виджеты Flutter. Это позволяет использовать преимущества уже оптимизированных и протестированных компонентов.
*   **Кастомная отрисовка (Custom Painting):** Используется, когда вам нужно нарисовать что-то уникальное на холсте (Canvas) с помощью `CustomPaint` и `CustomPainter`. Это дает полный контроль над отрисовкой, но требует больше усилий и понимания графики.

### Пример кастомного виджета (композиция): `CustomCard`
```dart
import 'package:flutter/material.dart';

class CustomCard extends StatelessWidget {
  final Widget child;
  final Color color;
  final double elevation;
  final EdgeInsetsGeometry padding;

  const CustomCard({
    super.key,
    required this.child,
    this.color = Colors.white,
    this.elevation = 4.0,
    this.padding = const EdgeInsets.all(16.0),
  });

  @override
  Widget build(BuildContext context) {
    return Card(
      color: color,
      elevation: elevation,
      margin: const EdgeInsets.all(8.0),
      child: Padding(
        padding: padding,
        child: child,
      ),
    );
  }
}

class CustomWidgetScreen extends StatelessWidget {
  const CustomWidgetScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Custom Widget Example'),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            CustomCard(
              child: Column(
                children: const [
                  Icon(Icons.star, size: 50, color: Colors.amber),
                  Text('Hello from Custom Card!', style: TextStyle(fontSize: 20)),
                ],
              ),
            ),
            CustomCard(
              color: Colors.lightBlue.shade100,
              elevation: 8.0,
              padding: const EdgeInsets.all(24.0),
              child: const Text(
                'Another Custom Card with different styling.',
                style: TextStyle(fontSize: 18, color: Colors.blueAccent),
              ),
            ),
          ],
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: CustomWidgetScreen()));
}
```

### Пример кастомной отрисовки (`CustomPainter`): `CustomCircle`
```dart
import 'package:flutter/material.dart';
import 'dart:math' as math;

class CustomCirclePainter extends CustomPainter {
  final Color color;
  final double radius;

  CustomCirclePainter({required this.color, required this.radius});

  @override
  void paint(Canvas canvas, Size size) {
    final paint = Paint()
      ..color = color
      ..style = PaintingStyle.fill;

    final center = Offset(size.width / 2, size.height / 2);
    canvas.drawCircle(center, radius, paint);
  }

  @override
  bool shouldRepaint(covariant CustomCirclePainter oldDelegate) {
    return oldDelegate.color != color || oldDelegate.radius != radius;
  }
}

class CustomCircle extends StatelessWidget {
  final Color color;
  final double radius;

  const CustomCircle({super.key, required this.color, required this.radius});

  @override
  Widget build(BuildContext context) {
    return CustomPaint(
      size: Size(radius * 2, radius * 2), // Размер холста
      painter: CustomCirclePainter(color: color, radius: radius),
    );
  }
}

class CustomPaintScreen extends StatefulWidget {
  const CustomPaintScreen({super.key});

  @override
  State<CustomPaintScreen> createState() => _CustomPaintScreenState();
}

class _CustomPaintScreenState extends State<CustomPaintScreen> {
  double _currentRadius = 50.0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Custom Paint Example'),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            CustomCircle(color: Colors.deepPurple, radius: _currentRadius),
            Slider(
              value: _currentRadius,
              min: 20.0,
              max: 100.0,
              divisions: 80,
              label: _currentRadius.round().toString(),
              onChanged: (double newValue) {
                setState(() {
                  _currentRadius = newValue;
                });
              },
            ),
            Text('Radius: ${_currentRadius.round()}'),
          ],
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: CustomPaintScreen()));
}
```

