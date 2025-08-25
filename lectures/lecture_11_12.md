# Лекция 11-12: Управление состоянием

## 1. Понятие состояния в Flutter

В Flutter **состояние (state)** — это данные, которые могут изменяться в течение жизни виджета и влиять на его внешний вид или поведение. Управление состоянием является одной из ключевых концепций в разработке Flutter-приложений, поскольку оно определяет, как данные передаются и обновляются в UI.

Как мы уже знаем, виджеты во Flutter бывают двух типов:
*   **StatelessWidget:** Виджеты без состояния. Их внешний вид зависит только от параметров, переданных при создании. Они не могут изменяться после построения.
*   **StatefulWidget:** Виджеты с состоянием. Они могут изменять свое состояние в ответ на события (например, действия пользователя, сетевые запросы) и перестраивать свой UI.

Для простых приложений `StatefulWidget` и его метод `setState()` вполне достаточны для управления состоянием. Однако, по мере роста сложности приложения, управление состоянием становится более сложным. Данные могут потребоваться во многих частях приложения, и передача их через множество виджетов (prop drilling) становится неудобной и ведет к трудноподдерживаемому коду.

Поэтому для более сложных сценариев используются различные **паттерны управления состоянием**.

## 2. Простейшие подходы: setState, InheritedWidget

### `setState()`

Это самый базовый способ управления состоянием в `StatefulWidget`. Когда вы вызываете `setState()`, Flutter перестраивает виджет и его дочерние элементы, которые зависят от измененного состояния.

**Преимущества:**
*   Простота для небольших виджетов и локального состояния.
*   Встроенный механизм Flutter.

**Недостатки:**
*   Не подходит для глобального состояния или состояния, которое должно быть доступно многим виджетам на разных уровнях дерева виджетов.
*   Может привести к избыточным перерисовкам, если `setState()` вызывается слишком часто или в верхних уровнях дерева.

### `InheritedWidget`

`InheritedWidget` — это специальный тип виджета, который позволяет эффективно передавать данные вниз по дереву виджетов. Любой дочерний виджет может получить доступ к данным, предоставленным `InheritedWidget`, и автоматически перестроиться, если эти данные изменятся.

**Преимущества:**
*   Эффективный способ передачи данных вниз по дереву без "prop drilling".
*   Дочерние виджеты перестраиваются только тогда, когда изменяются данные, на которые они подписаны.

**Недостатки:**
*   Сам по себе `InheritedWidget` не предоставляет логики для изменения состояния. Он только предоставляет данные. Для изменения состояния обычно требуется комбинация с `StatefulWidget` или другими паттернами.
*   Может быть сложным в реализации для новичков.

`InheritedWidget` является основой для многих других пакетов управления состоянием, таких как `Provider`.

## 3. Provider: простой и популярный подход

**Provider** — это один из самых популярных и рекомендуемых пакетов для управления состоянием во Flutter. Он основан на `InheritedWidget` и значительно упрощает его использование, предоставляя более удобный API.

**Основные концепции Provider:**
*   **`ChangeNotifier`:** Класс, который может уведомлять своих слушателей об изменениях. Ваши модели данных или бизнес-логика будут расширять этот класс.
*   **`ChangeNotifierProvider`:** Виджет, который предоставляет экземпляр `ChangeNotifier` своим дочерним элементам. Когда `ChangeNotifier` вызывает `notifyListeners()`, `ChangeNotifierProvider` перестраивает только те виджеты, которые "слушают" изменения.
*   **`Consumer`:** Виджет, который "слушает" изменения в `ChangeNotifier` и перестраивает только свою часть UI, когда данные изменяются.
*   **`Provider.of<T>(context)`:** Метод для получения экземпляра `ChangeNotifier` из контекста. `listen: false` используется, если вам не нужно перестраивать виджет при изменении данных (например, для вызова методов).

**Преимущества Provider:**
*   **Простота использования:** Гораздо проще, чем чистый `InheritedWidget`.
*   **Эффективность:** Перестраивает только те части UI, которые действительно зависят от измененных данных.
*   **Гибкость:** Подходит для различных сценариев управления состоянием.
*   **Хорошая документация и сообщество:** Широко используется, много примеров и поддержки.

**Пример использования Provider:**

1.  **Добавьте зависимость в `pubspec.yaml`:**
    ```yaml
    dependencies:
      flutter:
        sdk: flutter
      provider: ^6.0.5 # Используйте актуальную версию
    ```
    Затем выполните `flutter pub get`.

2.  **Создайте модель данных с `ChangeNotifier`:**
    ```dart
    import 'package:flutter/foundation.dart';

    class CounterModel extends ChangeNotifier {
      int _count = 0;

      int get count => _count;

      void increment() {
        _count++;
        notifyListeners(); // Уведомляем слушателей об изменении
      }

      void decrement() {
        _count--;
        notifyListeners();
      }
    }
    ```

3.  **Оберните ваше приложение в `ChangeNotifierProvider`:**
    ```dart
    import 'package:flutter/material.dart';
    import 'package:provider/provider.dart';

    void main() {
      runApp(
        ChangeNotifierProvider(
          create: (context) => CounterModel(),
          child: const MyApp(),
        ),
      );
    }

    class MyApp extends StatelessWidget {
      const MyApp({super.key});

      @override
      Widget build(BuildContext context) {
        return MaterialApp(
          title: 'Provider Counter App',
          theme: ThemeData(
            primarySwatch: Colors.blue,
          ),
          home: const CounterScreen(),
        );
      }
    }
    ```

4.  **Используйте `Consumer` или `Provider.of` для доступа к данным и методам:**
    ```dart
    class CounterScreen extends StatelessWidget {
      const CounterScreen({super.key});

      @override
      Widget build(BuildContext context) {
        return Scaffold(
          appBar: AppBar(
            title: const Text('Counter App with Provider'),
          ),
          body: Center(
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: <Widget>[
                const Text(
                  'You have pushed the button this many times:',
                ),
                Consumer<CounterModel>( // Слушаем изменения в CounterModel
                  builder: (context, counter, child) {
                    return Text(
                      '${counter.count}',
                      style: Theme.of(context).textTheme.headlineMedium,
                    );
                  },
                ),
              ],
            ),
          ),
          floatingActionButton: FloatingActionButton(
            onPressed: () {
              // Получаем экземпляр CounterModel и вызываем метод
              Provider.of<CounterModel>(context, listen: false).increment();
            },
            tooltip: 'Increment',
            child: const Icon(Icons.add),
          ),
        );
      }
    }
    ```

## 4. BLoC/Cubit: для сложной бизнес-логики

**BLoC (Business Logic Component)** и его упрощенная версия **Cubit** — это паттерны управления состоянием, которые помогают отделить бизнес-логику от UI. Они особенно полезны для больших и сложных приложений, где требуется четкое разделение ответственности и тестируемость.

**Основные концепции BLoC:**
*   **События (Events):** Входные данные для BLoC, которые представляют действия пользователя или другие события.
*   **Состояния (States):** Выходные данные из BLoC, которые представляют текущее состояние UI.
*   **BLoC:** Класс, который принимает события, обрабатывает их и выдает новые состояния.

**Основные концепции Cubit:**
*   **Cubit:** Упрощенная версия BLoC. Вместо событий, Cubit использует методы, которые напрямую изменяют состояние.
*   **Состояния (States):** Как и в BLoC, это выходные данные.

**Преимущества BLoC/Cubit:**
*   **Четкое разделение ответственности:** Бизнес-логика полностью отделена от UI, что делает код более модульным и легким для тестирования.
*   **Тестируемость:** Легко тестировать бизнес-логику независимо от UI.
*   **Предсказуемость:** Состояние изменяется только в ответ на события/методы, что упрощает отладку.
*   **Масштабируемость:** Отлично подходит для больших приложений с комплексной логикой.

**Недостатки BLoC/Cubit:**
*   Более крутая кривая обучения по сравнению с Provider.
*   Больше шаблонного кода (boilerplate) для BLoC (меньше для Cubit).

**Пример использования Cubit:**

1.  **Добавьте зависимости в `pubspec.yaml`:**
    ```yaml
    dependencies:
      flutter:
        sdk: flutter
      flutter_bloc: ^8.1.3 # Используйте актуальную версию
      bloc: ^8.1.2 # Используйте актуальную версию
    ```
    Затем выполните `flutter pub get`.

2.  **Создайте Cubit:**
    ```dart
    import 'package:bloc/bloc.dart';

    class CounterCubit extends Cubit<int> {
      CounterCubit() : super(0); // Начальное состояние 0

      void increment() => emit(state + 1);
      void decrement() => emit(state - 1);
    }
    ```

3.  **Оберните ваше приложение в `BlocProvider`:**
    ```dart
    import 'package:flutter/material.dart';
    import 'package:flutter_bloc/flutter_bloc.dart';

    void main() {
      runApp(
        BlocProvider(
          create: (context) => CounterCubit(),
          child: const MyApp(),
        ),
      );
    }

    class MyApp extends StatelessWidget {
      const MyApp({super.key});

      @override
      Widget build(BuildContext context) {
        return MaterialApp(
          title: 'Cubit Counter App',
          theme: ThemeData(
            primarySwatch: Colors.green,
          ),
          home: const CounterScreen(),
        );
      }
    }
    ```

4.  **Используйте `BlocBuilder` или `BlocListener` для доступа к состоянию:**
    ```dart
    class CounterScreen extends StatelessWidget {
      const CounterScreen({super.key});

      @override
      Widget build(BuildContext context) {
        return Scaffold(
          appBar: AppBar(
            title: const Text('Counter App with Cubit'),
          ),
          body: Center(
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: <Widget>[
                const Text(
                  'You have pushed the button this many times:',
                ),
                BlocBuilder<CounterCubit, int>( // Слушаем изменения состояния Cubit
                  builder: (context, count) {
                    return Text(
                      '$count',
                      style: Theme.of(context).textTheme.headlineMedium,
                    );
                  },
                ),
              ],
            ),
          ),
          floatingActionButton: Column(
            mainAxisAlignment: MainAxisAlignment.end,
            children: [
              FloatingActionButton(
                heroTag: 'incrementButton',
                onPressed: () => context.read<CounterCubit>().increment(),
                tooltip: 'Increment',
                child: const Icon(Icons.add),
              ),
              const SizedBox(height: 10),
              FloatingActionButton(
                heroTag: 'decrementButton',
                onPressed: () => context.read<CounterCubit>().decrement(),
                tooltip: 'Decrement',
                child: const Icon(Icons.remove),
              ),
            ],
          ),
        );
      }
    }
    ```

## 5. Выбор подхода к управлению состоянием

Выбор подходящего подхода к управлению состоянием зависит от сложности и масштаба вашего приложения:

*   **`setState()`:** Идеально подходит для локального состояния внутри одного `StatefulWidget` или для очень простых приложений.
*   **`Provider`:** Отличный выбор для большинства средних и даже некоторых крупных приложений. Он прост в освоении, гибок и эффективен. Рекомендуется для начинающих.
*   **`BLoC/Cubit`:** Лучше всего подходит для больших, сложных приложений с четко определенной бизнес-логикой, которая требует высокой тестируемости и предсказуемости. Требует больше усилий для изучения и реализации, но окупается на больших проектах.

Для целей данного курса мы сосредоточимся на `Provider` как на наиболее сбалансированном и широко используемом решении для начинающих.

