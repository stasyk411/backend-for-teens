# 💻 Практическое задание: Установка Python и первая программа

## 🎯 Цель задания

На практике установить Python, настроить окружение и написать первые программы.

## 📋 Чек-лист выполнения

### Часть 1: Установка и проверка

**Отметь выполненное:** ✅

- [ ] **1.1** Скачал Python с [python.org](https://python.org/downloads/)
- [ ] **1.2** Установил с галочкой "Add Python to PATH"
- [ ] **1.3** Проверил установку: `python --version`
- [ ] **1.4** Установил VS Code с [code.visualstudio.com](https://code.visualstudio.com/)
- [ ] **1.5** Установил расширение Python в VS Code

### Часть 2: Первые команды

**Выполни в командной строке и запиши результат:**

```bash
# 1. Проверь версию Python
python --version

# Результат: ____________________

# 2. Запусти интерпретатор Python
python

# 3. Внутри Python выполни:
# 3.1
print("Привет от будущего backend-разработчика!")

# Результат: ____________________

# 3.2
2 + 3 * 4

# Результат: ____________________

# 3.3
10 ** 2

# Результат: ____________________

# 3.4 Выход из Python
exit()
```

### Часть 3: Первая программа в файле

**Задание 3.1: Создай файл `hello.py`**

```bash
# В командной строке создай файл
echo print("Моя первая программа на Python!") > hello.py
```

**Задание 3.2: Запусти программу**

```bash
python hello.py

# Результат: ____________________
```

**Задание 3.3: Усложни программу**
Открой `hello.py` в VS Code и замени содержимое на:

```python
# hello.py - Моя первая программа
print("=" * 40)
print("🚀 ПРОГРАММА: Backend Developer v1.0")
print("=" * 40)
print()
print("👤 Имя: [Впиши своё имя]")
print("🎂 Возраст: [Впиши свой возраст]")
print("🎯 Цель: Стать backend-разработчиком!")
print()
print("📊 Математические вычисления:")
print("2 + 2 =", 2 + 2)
print("10 * 5 =", 10 * 5)
print("100 / 3 =", 100 / 3)
print()
print("✅ Python успешно установлен и работает!")
print("🎉 Поздравляю с первой программой!")
```

**Задание 3.4: Запусти обновлённую программу**

```bash
python hello.py

# Результат (скопируй вывод):
# __________________________________
# __________________________________
# __________________________________
```

### Часть 4: Настройка VS Code

**Задание 4.1: Создай проектную структуру**

```bash
# Создай папку для проекта
mkdir my_first_project
cd my_first_project

# Создай файлы
mkdir src tests
New-Item -Path src/main.py,src/utils.py,tests/test_basic.py,requirements.txt -ItemType File -Force
```

**Задание 4.2: Настрой VS Code для проекта**

1. Открой папку `my_first_project` в VS Code
2. Создай файл `.vscode/settings.json`:

```json
{
  "python.defaultInterpreterPath": "python",
  "editor.formatOnSave": true,
  "python.formatting.provider": "black",
  "files.autoSave": "afterDelay"
}
```

**Задание 4.3: Напиши простую программу в `src/main.py`**

```python
# src/main.py
import utils

def main():
    print("🎯 Мой первый Python проект!")
    print()

    # Используем функции из utils.py
    name = input("Как тебя зовут? ")
    age = int(input("Сколько тебе лет? "))

    greeting = utils.create_greeting(name, age)
    print(greeting)

    # Математические операции
    a = 15
    b = 3
    print(f"\n📊 Математика:")
    print(f"{a} + {b} = {utils.add(a, b)}")
    print(f"{a} * {b} = {utils.multiply(a, b)}")
    print(f"{a} / {b} = {utils.divide(a, b):.2f}")

if __name__ == "__main__":
    main()
```

**Задание 4.4: Создай `src/utils.py`**

```python
# src/utils.py
def create_greeting(name, age):
    """Создаёт приветствие для пользователя"""
    return f"👋 Привет, {name}! Тебе {age} лет. Отличный возраст чтобы начать программировать!"

def add(a, b):
    """Сложение двух чисел"""
    return a + b

def multiply(a, b):
    """Умножение двух чисел"""
    return a * b

def divide(a, b):
    """Деление двух чисел"""
    if b == 0:
        return "Ошибка: деление на ноль!"
    return a / b

def is_even(number):
    """Проверяет чётное ли число"""
    return number % 2 == 0
```

**Задание 4.5: Запусти проект**

```bash
python src/main.py

# Результат (опиши что происходит):
# __________________________________
# __________________________________
```

### Часть 5: Решение проблем

**Ситуация 1: Python не найден**

```
'python' не является внутренней или внешней командой...
```

**Твои действия:**

1. Переустанови Python с ✅ "Add Python to PATH"
2. Перезагрузи компьютер
3. Проверь: `python --version`

**Ситуация 2: VS Code не видит Python**

**Твои действия в VS Code:**

1. Нажми `Ctrl+Shift+P`
2. Введи `Python: Select Interpreter`
3. Выбери правильную версию Python

**Ситуация 3: Программа не запускается**

**Проверь:**

- [ ] Файл сохранён (Ctrl+S)
- [ ] Расширение `.py`
- [ ] Нет русских букв в командах
- [ ] Правильные кавычки

### Часть 6: Творческое задание

**Задание 6.1: Создай программу-визитку**
Напиши программу `business_card.py` которая:

1. Выводит твоё имя и контакты
2. Считает сколько дней прошло с твоего дня рождения
3. Показывает твои навыки в виде списка
4. Считает процент освоения backend

**Пример:**

```python
# business_card.py
name = "Станислав Беляков"
birth_year = 2009
current_year = 2026
skills = ["Python", "Git", "Backend основы", "HTTP"]

# Вычисления
age = current_year - birth_year
days_alive = age * 365
progress = (len(skills) / 10) * 100  # 10 - всего навыков для backend

print(f"👤 {name}")
print(f"🎂 {age} лет ({days_alive} дней)")
print(f"🎯 Backend прогресс: {progress:.1f}%")
print("📚 Навыки:")
for skill in skills:
    print(f"  ✅ {skill}")
```

**Задание 6.2: Программа-калькулятор**
Создай калькулятор который:

1. Спрашивает два числа
2. Предлагает выбрать операцию (+, -, \*, /)
3. Выводит результат
4. Спрашивает хочешь ли ещё посчитать

### Часть 7: Дополнительные вызовы

**Вызов 7.1: Установи дополнительные библиотеки**

```bash
# Установи библиотеку для цветного вывода
pip install rich

# Создай программу с цветным выводом
# color_demo.py
from rich import print
from rich.table import Table

table = Table(title="Мои навыки")
table.add_column("Навык", style="cyan")
table.add_column("Уровень", style="green")
table.add_row("Python", "⭐⭐⭐")
table.add_row("Backend", "⭐")
table.add_row("Git", "⭐⭐")

print(table)
```

**Вызов 7.2: Создай виртуальное окружение**

```bash
# Создай виртуальное окружение
python -m venv venv

# Активируй (Windows)
venv\Scripts\activate

# Активируй (Mac/Linux)
source venv/bin/activate

# Установи библиотеки только в это окружение
pip install requests
```

### Часть 8: Тестирование работы

**Тест 8.1: Проверка установки**

```bash
# Запусти этот скрипт проверки
python -c "
import sys
print('=' * 50)
print('ПРОВЕРКА УСТАНОВКИ PYTHON')
print('=' * 50)
print(f'Версия Python: {sys.version}')
print(f'Платформа: {sys.platform}')
print('=' * 50)
print('✅ Все проверки пройдены!' if sys.version_info >= (3, 10) else '❌ Нужен Python 3.10+')
"
```

**Тест 8.2: Проверка VS Code**

1. Открой любой `.py` файл в VS Code
2. Нажми `Ctrl+F5`
3. Программа должна запуститься
4. Внизу должен быть терминал с результатом

## 📊 Система оценки

### 🥉 Бронза (15 XP)

- Выполнены Часть 1 и Часть 2
- Python установлен и проверен
- Первая программа `hello.py` работает

### 🥈 Серебро (25 XP)

- Выполнены Часть 1-4
- VS Code настроен
- Проект `my_first_project` работает

### 🥇 Золото (35 XP)

- Выполнены все Части 1-8
- Созданы творческие программы
- Установлены дополнительные библиотеки
- Работает виртуальное окружение

## 📤 Как сдать задание

### Вариант 1: Скриншоты

1. Сделай скриншоты:
   - `python --version`
   - Запуск `hello.py`
   - Проект в VS Code
2. Сохрани в папку `screenshots/`

### Вариант 2: Файлы

1. Создай папку `solutions/day-02/`
2. Положи туда:
   - `hello.py`
   - `business_card.py`
   - `src/` с проектом
3. Добавь файл `report.md` с отчётом

### Вариант 3: Видео

1. Запиши видео (3-5 минут):
   - Установка Python
   - Первая программа
   - Работа в VS Code
2. Загрузи на YouTube (можно приватно)

## 🆘 Помощь

### Если не получается:

1. **Перезагрузи компьютер** после установки Python
2. **Проверь PATH**:
   ```bash
   echo %PATH%
   # Должна быть папка Python
   ```
3. **Используй полный путь**:
   ```bash
   C:\Users\ТвоёИмя\AppData\Local\Programs\Python\Python311\python.exe hello.py
   ```

### Полезные ресурсы:

- [Официальная документация Python](https://docs.python.org/3/)
- [VS Code для Python](https://code.visualstudio.com/docs/python/python-tutorial)
- [Python Tutor](https://pythontutor.com/) — визуализатор кода

## 🎯 Итог задания

**После выполнения ты:**
✅ Установил Python и VS Code  
✅ Написал первые программы  
✅ Настроил среду разработки  
✅ Создал свой первый проект  
✅ Научился решать типичные проблемы

**Получил:**

- 🎖️ Бейдж "Python мастер установки"
- 📊 XP в зависимости от уровня
- 🚀 Основы для следующих уроков

---

**💪 Не сдавайся! Каждый разработчик начинал с установки Python.  
Ты на правильном пути!**
