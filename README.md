# 🧪 Practical Lesson STT-PZ-1: JavaScript Unit Testing

## 📋 Опис проекту

Цей проект демонструє впровадження юніт-тестування в JavaScript використовуючи:
- **Mocha** - гнучкий JavaScript test framework
- **Chai** - BDD/TDD assertion library

## 🎯 Завдання

- ✅ Запуск Mocha в браузері
- ✅ Реалізація юніт-тестів для функцій з `lib.js`
- ✅ Використання концепцій TDD/BDD

## 📁 Структура проекту

```
stt-pz-1/
├── js/
│   ├── lib.js          # Бібліотека функцій для тестування
│   └── lib.spec.js     # Юніт-тести
├── index.spec.html     # HTML runner для Mocha
├── .editorconfig       # Налаштування редактора
├── .gitignore          # Git ignore файл
└── README.md           # Ця інструкція
```

## 🚀 Як запустити тести

### Метод 1: Відкрити в браузері
1. Відкрийте файл `index.spec.html` у будь-якому сучасному браузері
2. Тести запустяться автоматично
3. Результати відобразяться на сторінці

### Метод 2: Використання Live Server (VS Code)
1. Встановіть розширення "Live Server" в VS Code
2. Клік правою кнопкою на `index.spec.html`
3. Виберіть "Open with Live Server"

## 📦 Тестовані функції

### 1. `sum(a, b)`
Додає два числа (з конвертацією рядків)
```javascript
sum(2, 3) // → 5
sum('5', 3) // → 8
```

### 2. `pow(x, n)`
Піднімає число до степеня
```javascript
pow(2, 3) // → 8
pow(5, 2) // → 25
```

### 3. `factorial(n)`
Обчислює факторіал числа (рекурсивно)
```javascript
factorial(5) // → 120
factorial(0) // → 1
```

### 4. `fibonacci(n)`
Обчислює n-те число Фібоначчі
```javascript
fibonacci(6) // → 8
fibonacci(10) // → 55
```

### 5. `removeByName(list, name)`
Видаляє елемент з масиву за ім'ям
```javascript
removeByName(['a', 'b', 'c'], 'b') // → ['a', 'c']
```

### 6. `makeCounter(currentCount)`
Створює лічильник-замикання
```javascript
const counter = makeCounter(5);
counter() // → 5
counter() // → 6
```

### 7. `getAsyncTimerId(time)`
Створює асинхронний таймер
```javascript
getAsyncTimerId(1000)
```

### 8. `asyncMultiply(x)`
Асинхронно множить число на 2
```javascript
await asyncMultiply(5) // → 10
```

### 9. `httpGet(url)`
Виконує GET HTTP запит
```javascript
await httpGet('https://api.example.com/data')
```

## 📊 Статистика тестів

- **Всього тестів**: 60+
- **Синхронні тести**: 45+
- **Асинхронні тести**: 15+
- **Інтеграційні тести**: 4

## 🧪 Типи тестів

### ✅ Позитивні тести
Перевіряють правильну роботу функцій з валідними даними

### ❌ Негативні тести
Перевіряють обробку помилок і граничних випадків

### 🔄 Асинхронні тести
Тестування Promise-based функцій

### 🔗 Інтеграційні тести
Перевірка взаємодії між різними функціями

## 📚 Концепції BDD/TDD

### BDD Style (Behavior-Driven Development)
```javascript
describe('Група тестів', function() {
    it('повинна робити щось', function() {
        expect(result).to.equal(expected);
    });
});
```

### Основні Chai assertions

#### Рівність
```javascript
expect(value).to.equal(5);
expect(value).to.deep.equal([1, 2, 3]);
```

#### Типи
```javascript
expect(value).to.be.a('string');
expect(value).to.be.instanceof(Promise);
```

#### Булеві значення
```javascript
expect(value).to.be.true;
expect(value).to.be.false;
```

#### Порівняння
```javascript
expect(value).to.be.greaterThan(5);
expect(value).to.be.closeTo(3.14, 0.01);
```

#### Властивості об'єктів
```javascript
expect(obj).to.have.property('name');
```

#### Помилки
```javascript
expect(() => fn()).to.throw('Error message');
```

## ⏱️ Асинхронне тестування

### З async/await
```javascript
it('async test', async function() {
    this.timeout(5000); // Збільшуємо timeout
    const result = await asyncFunction();
    expect(result).to.equal(10);
});
```

### З Promise
```javascript
it('promise test', function() {
    return promiseFunction().then(result => {
        expect(result).to.equal(10);
    });
});
```

## 🎨 Кастомізація

### Зміна timeout
```javascript
mocha.timeout(3000); // Глобально
this.timeout(5000);  // Для конкретного тесту
```

### Стилі Mocha
- `bdd` - describe(), it() (за замовчуванням)
- `tdd` - suite(), test()
- `qunit` - QUnit style

## 🔧 Критерії прийняття

- ✅ Розуміння базових концепцій TDD/BDD
- ✅ Налаштування тестового середовища
- ✅ Покриття всіх функцій тестами
- ✅ Тести для позитивних сценаріїв
- ✅ Тести для негативних сценаріїв
- ✅ Тести граничних випадків
- ✅ Асинхронне тестування

## 📖 Додаткові ресурси

- [Mocha Documentation](https://mochajs.org/)
- [Chai Assertion Library](https://www.chaijs.com/)
- [BDD vs TDD](https://www.browserstack.com/guide/tdd-vs-bdd-vs-atdd)

## 👨‍💻 Автор

Студент групи STT
Практична робота з Unit Testing

## 📝 Ліцензія

Навчальний проект для вивчення концепцій тестування

---

**Успіхів у тестуванні! 🚀**