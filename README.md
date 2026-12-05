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


Завдання 6. Проєкт з трьох діаграм «Онлайн-магазин».

Код діаграм: task_6_use_case, task_6_class, task_6_sequence

Зображення діаграм: diagram_task_6_use_case.png, diagram_task_6_class.png, diagram_task_6_sequence.png

1. Use Case Diagram - взаємодія користувача з системою.

Актори: Покупець, Адміністратор, Платіжна система.

Варіанти використання: вхід у систему, перегляд каталогу, додавання товару в кошик, оформлення замовлення, оплата замовлення, перевірка картки, застосування промокоду, керування товарами.

`<<include>>` Оформлення замовлення -> Оплата замовлення (оформлення замовлення завжди містить оплату)

`<<include>>` Оплата замовлення -> Перевірка картки (оплата завжди містить перевірку картки)

`<<extend>>` Оформлення замовлення -> Застосування промокоду (лише якщо є промокод)

2. Class Diagram - основні сутності.

Класи: Customer, Cart, Product, Order, OrderItem, Payment, інтерфейс PaymentGateway.

Атрибути і методи:

Customer: customerId, name, email; addToCart(), placeOrder()

Cart: cartId, totalPrice; addItem(), getTotal()

Product: productId, name, price; getPrice()

Order: orderId, createdAt, status; calculateTotal(), pay(), updateStatus()

OrderItem: quantity, price; getSubtotal()

Payment: paymentId, amount, status; process()

PaymentGateway: charge()

Зв'язки:

`composition` Customer -> Cart, 1 (кошик не існує без покупця)

`aggregation` Cart -> Product, 0..* (кошик містить товари, але товари існують і без кошика)

`association` Customer -> Order, 0..* (покупець оформлює замовлення)

`composition` Order -> OrderItem, 1..* (позиції замовлення не існують без самого замовлення)

`association` OrderItem -> Product, 1 (кожна позиція посилається на один товар)

`association` Order -> Payment, 0..1 (замовлення оплачується один раз або ще не оплачене)

`dependency` Payment -> PaymentGateway (оплата використовує платіжну систему для списання коштів)

3. Sequence Diagram - процес оплати.

Об'єкти: Покупець, :Order, :Payment, PaymentGateway (платіжна система).

Позначення: суцільна стрілка - виклик, пунктирна стрілка - зворотна відповідь, рамка alt - розгалуження (виконується лише одна з гілок).

Послідовність:

1. Покупець -> Order: pay(cardNumber) - покупець запускає оплату замовлення

2. Order -> Order: calculateTotal() - замовлення рахує загальну суму

3. Order -> Payment: new Payment(amount) - створюється об'єкт оплати на цю суму

4. Order -> Payment: process(cardNumber) - замовлення передає дані картки на оплату

5. Payment -> PaymentGateway: charge(cardNumber, amount) - запит до платіжної системи на списання коштів

Якщо оплату підтверджено (alt):

6. PaymentGateway -> Payment: true - платіжна система підтверджує транзакцію

7. Payment -> Order: true - оплата пройшла успішно

8. Order -> Order: updateStatus("PAID") - замовлення отримує статус «оплачено»

9. Order -> Покупець: «Оплата успішна»

Якщо оплату відхилено (alt):

10. PaymentGateway -> Payment: false - платіжна система відхиляє транзакцію

11. Payment -> Order: false - оплата не пройшла

12. Order -> Покупець: «Оплату відхилено»

Як діаграми пов'язані між собою:

Варіанти використання з Use Case реалізуються методами класів: «Додавання товару в кошик» - Customer.addToCart(), «Оформлення замовлення» - Customer.placeOrder(), «Оплата замовлення» - Order.pay().

Учасники Sequence Diagram (Order, Payment, PaymentGateway) - це об'єкти класів з Class Diagram, а повідомлення між ними - це їхні методи.

Актор «Платіжна система» з Use Case - це інтерфейс PaymentGateway у Class Diagram і учасник у Sequence Diagram.
