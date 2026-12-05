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

1. User -> WebApp: selectProduct() - користувач вибирає товар, WebApp відповідає, що товар додано до кошика

2. User -> WebApp: checkout() - користувач оформлює замовлення

3. WebApp -> OrderService: createOrder() - система створює замовлення і повертає orderId

4. WebApp -> PaymentService: processPayment() - сервіс оплати підтверджує транзакцію

5. WebApp -> OrderService: confirmOrder() - замовлення підтверджується

6. OrderService -> EmailService: sendConfirmation() - система надсилає email з підтвердженням

7. WebApp -> User: «Замовлення оформлено»

Завдання 4. Діаграма діяльності «Реєстрація користувача у вебсистемі».

Код діаграми: task_4

Зображення діаграми: diagram_task_4.png

Позначення: чорне коло - початок, коло з обручем - кінець, ромб - розгалуження.

Послідовність дій:

1. Відкриття форми реєстрації

2. Введення даних користувача

3. Перевірка валідності даних

4. Розгалуження «Дані коректні?»:

- ні -> повідомлення про помилку і повернення до введення даних

- так -> створення облікового запису

5. Надсилання листа з підтвердженням

6. Кінець

Завдання 5. Діаграма компонентів «Система онлайн-замовлення їжі».

Код діаграми: task_5

Зображення діаграми: diagram_task_5.png

Компоненти: Web Client, Backend API, Database, Payment Service, Notification Service.

Позначення: прямокутник - компонент, кружечок - інтерфейс, пунктирна стрілка - виклик.

Інтерфейси:

REST API - надає Backend API

SQL - надає Database

IPayment - надає Payment Service

INotification - надає Notification Service

Залежності (хто кого викликає):

Web Client -> Backend API через REST API (HTTPS / JSON: меню, кошик, замовлення)

Backend API -> Database через SQL (збереження і читання замовлень, меню, користувачів)

Backend API -> Payment Service через IPayment (processPayment - оплата замовлення)

Backend API -> Notification Service через INotification (sendNotification - email / SMS клієнту)

Payment Service -> Backend API через REST API (webhook зі статусом оплати)
