# Лекция 7-8: Интерактивные элементы и обработка пользовательского ввода

## 1. TextField для ввода текста

`TextField` — это виджет Flutter, который позволяет пользователю вводить текст с помощью клавиатуры. Он является одним из наиболее часто используемых интерактивных элементов в мобильных приложениях.

**Основные свойства:**
*   `controller`: Используется для управления текстом в `TextField`, получения его значения и очистки. Обычно используется `TextEditingController`.
*   `decoration`: `InputDecoration` для настройки внешнего вида поля ввода (подсказка, метка, иконки, границы).
    *   `labelText`: Метка, которая "плавает" над полем ввода при фокусе.
    *   `hintText`: Подсказка, которая отображается внутри поля, когда оно пустое.
    *   `prefixIcon`, `suffixIcon`: Иконки до или после текста.
    *   `border`: Тип границы (например, `OutlineInputBorder`, `UnderlineInputBorder`).
*   `keyboardType`: Тип клавиатуры, которая должна появиться (например, `TextInputType.emailAddress`, `TextInputType.number`).
*   `obscureText`: Если `true`, скрывает вводимый текст (для паролей).
*   `onChanged`: Callback-функция, вызываемая при каждом изменении текста.
*   `onSubmitted`: Callback-функция, вызываемая при нажатии Enter/Done на клавиатуре.

**Пример:**
```dart
import 'package:flutter/material.dart';

class MyTextFieldScreen extends StatefulWidget {
  const MyTextFieldScreen({super.key});

  @override
  State<MyTextFieldScreen> createState() => _MyTextFieldScreenState();
}

class _MyTextFieldScreenState extends State<MyTextFieldScreen> {
  final TextEditingController _nameController = TextEditingController();
  String _displayText = "";

  @override
  void dispose() {
    _nameController.dispose(); // Обязательно очищайте контроллеры
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("TextField Example"),
      ),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          children: [
            TextField(
              controller: _nameController,
              decoration: const InputDecoration(
                labelText: "Enter your name",
                hintText: "John Doe",
                prefixIcon: Icon(Icons.person),
                border: OutlineInputBorder(),
              ),
              keyboardType: TextInputType.text,
              onChanged: (text) {
                setState(() {
                  _displayText = "Hello, $text!";
                });
              },
              onSubmitted: (text) {
                print("Submitted: $text");
              },
            ),
            const SizedBox(height: 20),
            Text(
              _displayText,
              style: const TextStyle(fontSize: 24),
            ),
          ],
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: MyTextFieldScreen()));
}
```

## 2. Checkbox, Radio, Switch

Эти виджеты используются для выбора опций или изменения состояния.

### Checkbox (Флажок)

`Checkbox` позволяет пользователю выбрать один или несколько вариантов из списка.

**Основные свойства:**
*   `value`: Текущее состояние флажка (`true` или `false`).
*   `onChanged`: Callback-функция, вызываемая при изменении состояния.

**Пример:**
```dart
import 'package:flutter/material.dart';

class MyCheckboxScreen extends StatefulWidget {
  const MyCheckboxScreen({super.key});

  @override
  State<MyCheckboxScreen> createState() => _MyCheckboxScreenState();
}

class _MyCheckboxScreenState extends State<MyCheckboxScreen> {
  bool _isChecked = false;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Checkbox Example"),
      ),
      body: Center(
        child: Row(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Checkbox(
              value: _isChecked,
              onChanged: (bool? newValue) {
                setState(() {
                  _isChecked = newValue!;
                });
              },
            ),
            const Text("Remember me"),
          ],
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: MyCheckboxScreen()));
}
```

### Radio (Переключатель)

`Radio` позволяет пользователю выбрать только один вариант из группы.

**Основные свойства:**
*   `value`: Значение, которое представляет этот `Radio`.
*   `groupValue`: Текущее выбранное значение для всей группы `Radio`.
*   `onChanged`: Callback-функция, вызываемая при выборе этого `Radio`.

**Пример:**
```dart
import 'package:flutter/material.dart';

enum SingingCharacter { lafayette, jefferson }

class MyRadioScreen extends StatefulWidget {
  const MyRadioScreen({super.key});

  @override
  State<MyRadioScreen> createState() => _MyRadioScreenState();
}

class _MyRadioScreenState extends State<MyRadioScreen> {
  SingingCharacter? _character = SingingCharacter.lafayette;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Radio Example"),
      ),
      body: Column(
        children: <Widget>[
          ListTile(
            title: const Text("Lafayette"),
            leading: Radio<SingingCharacter>(
              value: SingingCharacter.lafayette,
              groupValue: _character,
              onChanged: (SingingCharacter? value) {
                setState(() {
                  _character = value;
                });
              },
            ),
          ),
          ListTile(
            title: const Text("Jefferson"),
            leading: Radio<SingingCharacter>(
              value: SingingCharacter.jefferson,
              groupValue: _character,
              onChanged: (SingingCharacter? value) {
                setState(() {
                  _character = value;
                });
              },
            ),
          ),
        ],
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: MyRadioScreen()));
}
```

### Switch (Переключатель)

`Switch` используется для переключения между двумя состояниями (вкл/выкл).

**Основные свойства:**
*   `value`: Текущее состояние переключателя (`true` или `false`).
*   `onChanged`: Callback-функция, вызываемая при изменении состояния.

**Пример:**
```dart
import 'package:flutter/material.dart';

class MySwitchScreen extends StatefulWidget {
  const MySwitchScreen({super.key});

  @override
  State<MySwitchScreen> createState() => _MySwitchScreenState();
}

class _MySwitchScreenState extends State<MySwitchScreen> {
  bool _isSwitched = false;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Switch Example"),
      ),
      body: Center(
        child: Row(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            const Text("Enable Notifications"),
            Switch(
              value: _isSwitched,
              onChanged: (bool newValue) {
                setState(() {
                  _isSwitched = newValue;
                });
              },
            ),
          ],
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: MySwitchScreen()));
}
```

## 3. Slider, DatePicker, TimePicker

Эти виджеты позволяют пользователю выбирать значения из диапазона или даты/времени.

### Slider (Ползунок)

`Slider` позволяет пользователю выбирать значение из непрерывного или дискретного диапазона.

**Основные свойства:**
*   `value`: Текущее значение ползунка.
*   `min`, `max`: Минимальное и максимальное значения диапазона.
*   `onChanged`: Callback-функция, вызываемая при изменении значения.
*   `divisions`: Количество делений (для дискретных значений).

**Пример:**
```dart
import 'package:flutter/material.dart';

class MySliderScreen extends StatefulWidget {
  const MySliderScreen({super.key});

  @override
  State<MySliderScreen> createState() => _MySliderScreenState();
}

class _MySliderScreenState extends State<MySliderScreen> {
  double _currentSliderValue = 20;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Slider Example"),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Slider(
              value: _currentSliderValue,
              min: 0,
              max: 100,
              divisions: 5, // 5 делений: 0, 20, 40, 60, 80, 100
              label: _currentSliderValue.round().toString(),
              onChanged: (double value) {
                setState(() {
                  _currentSliderValue = value;
                });
              },
            ),
            Text("Value: ${_currentSliderValue.round()}"),
          ],
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: MySliderScreen()));
}
```

### DatePicker (Выбор даты)

`showDatePicker` — это функция, которая отображает диалоговое окно для выбора даты.

**Пример:**
```dart
import 'package:flutter/material.dart';

class MyDatePickerScreen extends StatefulWidget {
  const MyDatePickerScreen({super.key});

  @override
  State<MyDatePickerScreen> createState() => _MyDatePickerScreenState();
}

class _MyDatePickerScreenState extends State<MyDatePickerScreen> {
  DateTime _selectedDate = DateTime.now();

  Future<void> _selectDate(BuildContext context) async {
    final DateTime? picked = await showDatePicker(
      context: context,
      initialDate: _selectedDate,
      firstDate: DateTime(2000),
      lastDate: DateTime(2101),
    );
    if (picked != null && picked != _selectedDate) {
      setState(() {
        _selectedDate = picked;
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Date Picker Example"),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text("Selected Date: ${_selectedDate.toLocal().toString().split(' ')[0]}"),
            ElevatedButton(
              onPressed: () => _selectDate(context),
              child: const Text("Select Date"),
            ),
          ],
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: MyDatePickerScreen()));
}
```

### TimePicker (Выбор времени)

`showTimePicker` — это функция, которая отображает диалоговое окно для выбора времени.

**Пример:**
```dart
import 'package:flutter/material.dart';

class MyTimePickerScreen extends StatefulWidget {
  const MyTimePickerScreen({super.key});

  @override
  State<MyTimePickerScreen> createState() => _MyTimePickerScreenState();
}

class _MyTimePickerScreenState extends State<MyTimePickerScreen> {
  TimeOfDay _selectedTime = TimeOfDay.now();

  Future<void> _selectTime(BuildContext context) async {
    final TimeOfDay? picked = await showTimePicker(
      context: context,
      initialTime: _selectedTime,
    );
    if (picked != null && picked != _selectedTime) {
      setState(() {
        _selectedTime = picked;
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Time Picker Example"),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text("Selected Time: ${_selectedTime.format(context)}"),
            ElevatedButton(
              onPressed: () => _selectTime(context),
              child: const Text("Select Time"),
            ),
          ],
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: MyTimePickerScreen()));
}
```

## 4. Обработка событий и жестов

Flutter предоставляет различные способы обработки пользовательских взаимодействий, таких как нажатия, перетаскивания и другие жесты.

### `onPressed` (для кнопок)

Как уже было показано, кнопки имеют свойство `onPressed`, которое принимает функцию, выполняемую при нажатии.

### `GestureDetector`

`GestureDetector` — это виджет, который обнаруживает различные жесты и вызывает соответствующие callback-функции. Он может быть обернут вокруг любого другого виджета.

**Основные свойства:**
*   `onTap`: Нажатие (однократное).
*   `onDoubleTap`: Двойное нажатие.
*   `onLongPress`: Долгое нажатие.
*   `onPanUpdate`, `onPanStart`, `onPanEnd`: Перетаскивание.
*   `onScaleUpdate`, `onScaleStart`, `onScaleEnd`: Масштабирование.

**Пример:**
```dart
import 'package:flutter/material.dart';

class MyGestureDetectorScreen extends StatefulWidget {
  const MyGestureDetectorScreen({super.key});

  @override
  State<MyGestureDetectorScreen> createState() => _MyGestureDetectorScreenState();
}

class _MyGestureDetectorScreenState extends State<MyGestureDetectorScreen> {
  String _message = "Tap, double tap, or long press me!";

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("GestureDetector Example"),
      ),
      body: Center(
        child: GestureDetector(
          onTap: () {
            setState(() {
              _message = "Tapped!";
            });
          },
          onDoubleTap: () {
            setState(() {
              _message = "Double Tapped!";
            });
          },
          onLongPress: () {
            setState(() {
              _message = "Long Pressed!";
            });
          },
          child: Container(
            padding: const EdgeInsets.all(20),
            color: Colors.blue,
            child: Text(
              _message,
              style: const TextStyle(color: Colors.white, fontSize: 20),
            ),
          ),
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: MyGestureDetectorScreen()));
}
```

## 5. Формы и валидация ввода

Для создания форм во Flutter обычно используется виджет `Form` в сочетании с `TextFormField` и `GlobalKey` для управления состоянием формы и валидации.

### `Form` и `TextFormField`

*   **`Form`**: Контейнер для нескольких полей ввода. Позволяет легко управлять состоянием всех полей формы и выполнять валидацию.
*   **`TextFormField`**: Специализированный `TextField`, который интегрируется с `Form` и предоставляет удобные свойства для валидации.

**Основные свойства `TextFormField`:**
*   `controller`: Как и в `TextField`.
*   `decoration`: Как и в `TextField`.
*   `validator`: Функция, которая принимает текущее значение поля и возвращает строку с сообщением об ошибке, если ввод недействителен, или `null`, если ввод действителен.
*   `onSaved`: Callback-функция, вызываемая при сохранении формы.

### `GlobalKey`

`GlobalKey<FormState>` используется для получения доступа к состоянию `Form` и вызова методов, таких как `validate()` и `save()`.

**Пример:**
```dart
import 'package:flutter/material.dart';

class MyFormScreen extends StatefulWidget {
  const MyFormScreen({super.key});

  @override
  State<MyFormScreen> createState() => _MyFormScreenState();
}

class _MyFormScreenState extends State<MyFormScreen> {
  final _formKey = GlobalKey<FormState>(); // Ключ для доступа к состоянию формы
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
      // Если форма валидна, сохраняем данные
      _formKey.currentState!.save();
      print('Email: ${_emailController.text}');
      print('Password: ${_passwordController.text}');
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('Processing Data')),
      );
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Form Validation Example"),
      ),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Form(
          key: _formKey, // Привязываем ключ к форме
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              TextFormField(
                controller: _emailController,
                decoration: const InputDecoration(
                  labelText: "Email",
                  hintText: "Enter your email",
                  border: OutlineInputBorder(),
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
                onSaved: (value) {
                  // Можно сохранить значение здесь, если не используете контроллер
                },
              ),
              const SizedBox(height: 20),
              TextFormField(
                controller: _passwordController,
                decoration: const InputDecoration(
                  labelText: "Password",
                  hintText: "Enter your password",
                  border: OutlineInputBorder(),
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
                onSaved: (value) {
                  // Можно сохранить значение здесь
                },
              ),
              const SizedBox(height: 20),
              Center(
                child: ElevatedButton(
                  onPressed: _submitForm,
                  child: const Text("Submit"),
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}

void main() {
  runApp(const MaterialApp(home: MyFormScreen()));
}
```

Этот пример демонстрирует, как создать простую форму с валидацией для полей email и пароля. При нажатии на кнопку "Submit" форма проверяется на валидность, и если все поля заполнены корректно, данные выводятся в консоль.

