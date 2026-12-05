Інструмент для роботи з UML: PlantUML.

Перегляд і експорт: онлайн-редактор plantuml.com/plantuml.

Завдання 1. Діаграма варіантів використання «Система бронювання квитків у кінотеатрі».

Код діаграми: task_1

Зображення діаграми: diagram_task_1.png

Актори: Клієнт, Адміністратор, Платіжна система.

Варіанти використання: вхід у систему, перегляд сеансів, бронювання квитка, оплата квитка, скасування бронювання, керування сеансами, вибір місця, перевірка картки, застосування знижки, повернення коштів.

Зв'язки:

`<<include>>`  Бронювання квитка  -> Вибір місця (бронювання завжди містить вибір місця)

`<<include>>`  Оплата квитка -> Перевірка картки (оплата завжди містить перевірку картки)

`<<extend>>`  Оплата квитка  -> Застосування знижки (лише якщо у клієнта є промокод / знижка)

`<<extend>>`  Скасування бронювання  -> Повернення коштів  (лише якщо квиток уже було оплачено)

Завдання 2. Діаграма класів «Система керування бібліотекою».

Код діаграми: task_2

Зображення діаграми: diagram_task_2.png

Класи: Book, Reader, Loan, Librarian, LibraryCard.

Атрибути і методи:

Book: isbn, title, available; isAvailable(), setAvailable()

Reader: readerId, name, phone; borrowBook(), returnBook()

Loan: loanId, issueDate, dueDate; close(), isOverdue()

Librarian: employeeId, name; addBook(), removeBook()

LibraryCard: cardNumber, expiryDate; isValid()

Зв'язки:

`association` Reader -> Loan, 1..* (читач оформлює видачі)

`association` Book -> Loan, 1..* (книга видається багато разів)

`aggregation` Librarian -> Book, 0..* (бібліотекар керує каталогом, книги існують і без нього)

`association` Librarian -> Loan, 0..* (бібліотекар реєструє видачі)

`composition` Reader -> LibraryCard, 1 (читацький квиток не існує без читача)

Завдання 3. Діаграма послідовностей «Користувач оформлює замовлення в онлайн-магазині».

Код діаграми: task_3

Зображення діаграми: diagram_task_3.png

Об'єкти: User, WebApp, OrderService, PaymentService, EmailService.

Послідовність:

1. User -> WebApp: selectProduct() — користувач вибирає товар, WebApp відповідає, що товар додано до кошика

2. User -> WebApp: checkout() — користувач оформлює замовлення

3. WebApp -> OrderService: createOrder() — система створює замовлення і повертає orderId

4. WebApp -> PaymentService: processPayment() — сервіс оплати підтверджує транзакцію

5. WebApp -> OrderService: confirmOrder() — замовлення підтверджується

6. OrderService -> EmailService: sendConfirmation() — система надсилає email з підтвердженням

7. WebApp -> User: «Замовлення оформлено»
