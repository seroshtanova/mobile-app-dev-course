# Лекция 3-4: Основы языка Dart

## 1. Переменные, типы данных, операторы

Dart — это язык со строгой типизацией, но с возможностью вывода типов. Это означает, что вы можете явно указывать типы данных или позволить Dart определить их автоматически.

### Переменные

Переменные используются для хранения данных. В Dart переменные объявляются с использованием ключевых слов `var`, `final`, `const` или с явным указанием типа.

*   **`var`**: Универсальное ключевое слово. Тип переменной определяется при первом присваивании значения и не может быть изменен в дальнейшем.
    ```dart
    var name = 'Alice'; // name имеет тип String
    // name = 123; // Ошибка: нельзя изменить тип
    ```
*   **Явное указание типа**: Рекомендуется для лучшей читаемости и предотвращения ошибок.
    ```dart
    String firstName = 'John';
    int age = 30;
    double price = 99.99;
    bool isActive = true;
    ```
*   **`final`**: Переменная, значение которой может быть присвоено только один раз. Значение может быть определено во время выполнения (runtime).
    ```dart
    final String city = 'New York';
    final DateTime now = DateTime.now(); // Значение определяется во время выполнения
    ```
*   **`const`**: Переменная, значение которой должно быть известно во время компиляции. Используется для констант.
    ```dart
    const double PI = 3.14159;
    const int MAX_VALUE = 100;
    ```

### Встроенные типы данных

Dart имеет следующие основные встроенные типы данных:

*   **Numbers (Числа)**:
    *   `int`: Целые числа (например, `1`, `100`, `-5`).
    *   `double`: Числа с плавающей точкой (например, `3.14`, `1.0`, `-0.5`).
*   **Strings (Строки)**:
    *   `String`: Последовательность символов Unicode. Строки заключаются в одинарные или двойные кавычки.
    ```dart
    String message = 'Hello, Dart!';
    String multiLine = '''Это
многострочная
строка.''';
    ```
    *   Интерполяция строк: Включение выражений в строки с помощью `${expression}` или `$variable`.
    ```dart
    String name = 'Bob';
    int age = 25;
    print('My name is $name and I am $age years old.'); // My name is Bob and I am 25 years old.
    ```
*   **Booleans (Булевы значения)**:
    *   `bool`: Представляет логические значения `true` или `false`.
    ```dart
    bool isLogged = true;
    bool hasPermission = false;
    ```
*   **Lists (Списки)**:
    *   `List`: Упорядоченная коллекция значений. Аналог массивов в других языках.
    ```dart
    List<int> numbers = [1, 2, 3, 4, 5];
    List<String> fruits = ['apple', 'banana', 'orange'];
    ```
*   **Maps (Карты)**:
    *   `Map`: Неупорядоченная коллекция пар ключ-значение.
    ```dart
    Map<String, String> capitals = {
      'USA': 'Washington D.C.',
      'Japan': 'Tokyo'
    };
    ```
*   **Sets (Множества)**:
    *   `Set`: Неупорядоченная коллекция уникальных значений.
    ```dart
    Set<int> uniqueNumbers = {1, 2, 3, 3, 4}; // {1, 2, 3, 4}
    ```

### Операторы

Dart поддерживает стандартные операторы, знакомые по другим языкам программирования.

*   **Арифметические операторы:** `+`, `-`, `*`, `/`, `~/` (целочисленное деление), `%` (остаток от деления).
*   **Операторы сравнения:** `==`, `!=`, `>`, `<`, `>=`, `<=`.
*   **Логические операторы:** `&&` (И), `||` (ИЛИ), `!` (НЕ).
*   **Операторы присваивания:** `=`, `+=`, `-=`, `*=`, `/=`, `%=`.
*   **Операторы инкремента/декремента:** `++`, `--`.
*   **Условные операторы:** `? :` (тернарный оператор), `??` (оператор нулевого слияния).

## 2. Управляющие структуры (if/else, switch, циклы)

Управляющие структуры позволяют контролировать поток выполнения программы.

### Условные операторы

*   **`if`, `else if`, `else`**:
    ```dart
    int score = 75;
    if (score >= 90) {
      print('Отлично');
    } else if (score >= 70) {
      print('Хорошо');
    } else {
      print('Удовлетворительно');
    }
    ```
*   **`switch`**:
    ```dart
    String grade = 'B';
    switch (grade) {
      case 'A':
        print('Very Good');
        break;
      case 'B':
        print('Good');
        break;
      default:
        print('Pass');
    }
    ```

### Циклы

*   **`for` цикл**:
    ```dart
    for (int i = 0; i < 5; i++) {
      print(i);
    }

    List<String> fruits = ['apple', 'banana', 'cherry'];
    for (String fruit in fruits) {
      print(fruit);
    }
    ```
*   **`while` цикл**:
    ```dart
    int count = 0;
    while (count < 3) {
      print('Count: $count');
      count++;
    }
    ```
*   **`do-while` цикл**:
    ```dart
    int i = 0;
    do {
      print('Do-while: $i');
      i++;
    } while (i < 3);
    ```

## 3. Функции, классы и объекты

Dart — объектно-ориентированный язык, поэтому концепции функций, классов и объектов являются фундаментальными.

### Функции

Функции — это блоки кода, которые выполняют определенную задачу. Они могут принимать аргументы и возвращать значения.

*   **Объявление функции**:
    ```dart
    void greet(String name) {
      print('Hello, $name!');
    }

    int add(int a, int b) {
      return a + b;
    }

    void main() {
      greet('Alice'); // Вызов функции
      int sum = add(5, 3);
      print('Sum: $sum');
    }
    ```
*   **Стрелочные функции (Arrow functions)**: Для коротких функций, состоящих из одного выражения.
    ```dart
    int multiply(int a, int b) => a * b;
    ```
*   **Необязательные параметры**: Могут быть позиционными или именованными.
    ```dart
    // Позиционные необязательные параметры в квадратных скобках
    void sayHello(String name, [String? greeting]) {
      print(greeting ?? 'Hello, $name!');
    }
    sayHello('Bob');
    sayHello('Charlie', 'Hi');

    // Именованные необязательные параметры в фигурных скобках
    void printDetails({String? name, int? age}) {
      print('Name: $name, Age: $age');
    }
    printDetails(name: 'David', age: 40);
    printDetails(age: 20);
    ```

### Классы и объекты

Классы — это шаблоны для создания объектов. Объекты — это экземпляры классов.

*   **Объявление класса**:
    ```dart
    class Car {
      String brand;
      String model;
      int year;

      // Конструктор
      Car(this.brand, this.model, this.year);

      // Метод класса
      void displayInfo() {
        print('Brand: $brand, Model: $model, Year: $year');
      }
    }

    void main() {
      // Создание объекта (экземпляра класса)
      Car myCar = Car('Toyota', 'Camry', 2020);
      myCar.displayInfo();

      Car anotherCar = Car('Honda', 'Civic', 2018);
      anotherCar.displayInfo();
    }
    ```
*   **Геттеры и Сеттеры**:
    ```dart
    class Circle {
      double radius;

      Circle(this.radius);

      // Геттер
      double get area => 3.14 * radius * radius;

      // Сеттер
      set diameter(double value) {
        radius = value / 2;
      }
    }

    void main() {
      Circle c = Circle(5);
      print('Area: ${c.area}'); // Использование геттера
      c.diameter = 20; // Использование сеттера
      print('New radius: ${c.radius}');
    }
    ```
*   **Наследование**:
    ```dart
    class Animal {
      void eat() {
        print('Animal is eating.');
      }
    }

    class Dog extends Animal {
      void bark() {
        print('Woof!');
      }
    }

    void main() {
      Dog myDog = Dog();
      myDog.eat(); // Метод из родительского класса
      myDog.bark();
    }
    ```

## 4. Коллекции (списки, карты, множества)

Коллекции используются для хранения групп объектов.

### Списки (List)

Упорядоченные коллекции элементов. Элементы доступны по индексу.

```dart
void main() {
  List<String> fruits = ['apple', 'banana', 'orange'];
  print(fruits[0]); // apple
  print(fruits.length); // 3

  fruits.add('grape');
  print(fruits); // [apple, banana, orange, grape]

  fruits.remove('banana');
  print(fruits); // [apple, orange, grape]

  List<int> numbers = List.filled(3, 0); // [0, 0, 0]
  numbers[0] = 1;
  print(numbers); // [1, 0, 0]
}
```

### Карты (Map)

Коллекции пар ключ-значение. Ключи должны быть уникальными.

```dart
void main() {
  Map<String, String> countries = {
    'USA': 'Washington',
    'France': 'Paris',
    'Japan': 'Tokyo'
  };
  print(countries['USA']); // Washington

  countries['Germany'] = 'Berlin';
  print(countries); // {USA: Washington, France: Paris, Japan: Tokyo, Germany: Berlin}

  print(countries.containsKey('France')); // true
  print(countries.values); // (Washington, Paris, Tokyo, Berlin)
}
```

### Множества (Set)

Коллекции уникальных элементов. Порядок элементов не гарантируется.

```dart
void main() {
  Set<int> uniqueNumbers = {1, 2, 3, 2, 4};
  print(uniqueNumbers); // {1, 2, 3, 4}

  uniqueNumbers.add(5);
  print(uniqueNumbers); // {1, 2, 3, 4, 5}

  uniqueNumbers.remove(2);
  print(uniqueNumbers); // {1, 3, 4, 5}

  print(uniqueNumbers.contains(3)); // true
}
```

## 5. Асинхронное программирование (Future, async/await)

В мобильной разработке часто приходится выполнять операции, которые занимают время (например, сетевые запросы, чтение файлов). Асинхронное программирование позволяет выполнять эти операции, не блокируя основной поток UI, что обеспечивает плавность работы приложения.

### `Future`

`Future` представляет собой результат асинхронной операции, который будет доступен в будущем. Он может быть успешно завершен (с результатом) или завершен с ошибкой.

```dart
Future<String> fetchUserData() {
  return Future.delayed(Duration(seconds: 2), () => 'User data loaded');
}

void main() {
  print('Fetching data...');
  fetchUserData().then((data) {
    print(data); // Выполнится через 2 секунды
  }).catchError((error) {
    print('Error: $error');
  });
  print('Operation started.');
}
```

### `async` и `await`

Ключевые слова `async` и `await` делают асинхронный код более читаемым и похожим на синхронный.

*   Функция, помеченная как `async`, всегда возвращает `Future`.
*   Ключевое слово `await` может использоваться только внутри `async` функции и заставляет выполнение кода ждать завершения `Future`.

```dart
Future<String> fetchOrder() {
  return Future.delayed(Duration(seconds: 3), () => 'Large Latte');
}

Future<void> main() async {
  print('Start ordering...');
  try {
    String order = await fetchOrder(); // Ждем завершения fetchOrder
    print('Order received: $order');
  } catch (e) {
    print('Error fetching order: $e');
  }
  print('End ordering.');
}
```

В этом примере `await fetchOrder()` приостанавливает выполнение `main` до тех пор, пока `fetchOrder()` не вернет результат. При этом основной поток приложения не блокируется, и UI остается отзывчивым.

