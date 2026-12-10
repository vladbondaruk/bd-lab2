# Лабораторна робота 2. Створення складних SQL запитів

## Загальна інформація

**Здобувач освіти:** Бондарук Владислав

**Група:** ІПЗ-31

**Обраний рівень складності:** 1

## Виконання завдань

### Рівень 1

#### 1. З'єднання таблиць

**Завдання 1.1:** INNER JOIN - список товарів з категоріями та постачальниками

```sql
SELECT p.product_name, c.category_name, s.company_name, p.unit_price
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
INNER JOIN suppliers s ON p.supplier_id = s.supplier_id
ORDER BY c.category_name, p.product_name;
```

**Результат виконання:**

<img width="1543" height="711" alt="image" src="https://github.com/user-attachments/assets/f9665dc5-ee14-4825-9219-a672900cd0dc" />

**Пояснення:** Запит з'єднує три таблиці: `products`, `categories` та `suppliers`. З'єднання відбувається за зовнішніми ключами `category_id` і `supplier_id`. INNER JOIN залишає лише ті товари, для яких є і категорія, і постачальник. Результат відсортовано за назвою категорії, а потім за назвою товару.

**Завдання 1.2:** LEFT JOIN - клієнти з кількістю замовлень

```sql
SELECT c.contact_name, c.city, r.region_name,
       COUNT(o.order_id) AS order_count
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
LEFT JOIN regions r ON c.region_id = r.region_id
GROUP BY c.customer_id, c.contact_name, c.city, r.region_name
ORDER BY order_count DESC;
```

**Результат виконання:**

ВСТАВТЕ_СКРІНШОТ_1.2

**Пояснення:** LEFT JOIN включає всіх клієнтів з таблиці `customers`, навіть якщо в них немає жодного замовлення (для таких клієнтів `order_count` дорівнює 0). INNER JOIN на цьому прикладі відкинув би клієнтів без замовлень. Агрегатна функція `COUNT(o.order_id)` рахує замовлення кожного клієнта, а `GROUP BY` групує рядки за клієнтом.

**Завдання 1.3:** Множинне з'єднання - детальна інформація про замовлення

```sql
SELECT o.order_id, o.order_date, c.contact_name, p.product_name,
       cat.category_name, oi.quantity, oi.unit_price
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id
JOIN categories cat ON p.category_id = cat.category_id
ORDER BY o.order_date DESC, o.order_id;
```

**Результат виконання:**

<img width="1543" height="711" alt="image" src="https://github.com/user-attachments/assets/dc89d932-ac40-4d70-ae4d-52e5c78b36a1" />

**Аналіз складності:** Запит з'єднує п'ять таблиць послідовно: `orders` → `customers` (хто замовив), `orders` → `order_items` (позиції замовлення), `order_items` → `products` (який товар), `products` → `categories` (категорія товару). Усі з'єднання виконуються за первинними та зовнішніми ключами, тому запит має помірну складність. Для пришвидшення на великих обсягах даних варто мати індекси на стовпцях `customer_id`, `order_id`, `product_id` та `category_id`.

#### 2. Агрегатні функції

**Завдання 2.1:** Статистика товарів за категоріями

```sql
SELECT c.category_name,
       COUNT(p.product_id) AS product_count,
       AVG(p.unit_price) AS avg_price,
       MIN(p.unit_price) AS min_price,
       MAX(p.unit_price) AS max_price
FROM categories c
LEFT JOIN products p ON c.category_id = p.category_id
GROUP BY c.category_id, c.category_name
ORDER BY product_count DESC;
```

**Результат виконання:**

<img width="1543" height="711" alt="image" src="https://github.com/user-attachments/assets/bc2bf491-85ab-4971-b698-6b6f99670b40" />

**Пояснення:** Для кожної категорії рахуємо кількість товарів (`COUNT`), середню (`AVG`), мінімальну (`MIN`) та максимальну (`MAX`) ціну. LEFT JOIN дозволяє показати і категорії без товарів.

**Завдання 2.2:** Продажі за регіонами з використанням HAVING

```sql
SELECT r.region_name,
       SUM(oi.quantity * oi.unit_price * (1 - oi.discount)) AS total_sales
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
JOIN customers c ON o.customer_id = c.customer_id
JOIN regions r ON c.region_id = r.region_id
GROUP BY r.region_name
HAVING SUM(oi.quantity * oi.unit_price * (1 - oi.discount)) > 10000
ORDER BY total_sales DESC;
```

**Результат виконання:**

<img width="1543" height="711" alt="image" src="https://github.com/user-attachments/assets/05a4725b-3f7b-477e-bc1b-f783fa44dee3" />

**Пояснення:** Запит рахує суму продажів (`SUM`) з урахуванням знижки по кожному регіону клієнтів. `HAVING` залишає лише ті регіони, сума продажів яких перевищує 10000 грн. Умова в `HAVING`, а не в `WHERE`, бо вона стосується результату агрегатної функції.

**Завдання 2.3:** Постачальники з кількістю товарів більше 2

```sql
SELECT s.company_name, COUNT(p.product_id) AS product_count
FROM suppliers s
JOIN products p ON s.supplier_id = p.supplier_id
GROUP BY s.supplier_id, s.company_name
HAVING COUNT(p.product_id) > 2
ORDER BY product_count DESC;
```

**Результат виконання:**

<img width="1543" height="711" alt="image" src="https://github.com/user-attachments/assets/a5fee028-93e2-4dd8-a763-a06cfba8a6b3" />

**Пояснення:** Групуємо товари за постачальниками, рахуємо їх кількість і за допомогою `HAVING` залишаємо лише тих постачальників, у яких більше двох товарів.

#### 3. Базові підзапити

**Завдання 3.1:** Товари з ціною вище середньої по категорії

```sql
SELECT p.product_name, p.unit_price, c.category_name
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
WHERE p.unit_price > (
    SELECT AVG(p2.unit_price)
    FROM products p2
    WHERE p2.category_id = p.category_id
)
ORDER BY c.category_name, p.unit_price DESC;
```

**Результат виконання:**

<img width="1543" height="711" alt="image" src="https://github.com/user-attachments/assets/f4854607-f44f-4c5a-b0f4-06b15bd221ca" />

**Пояснення:** Це корельований підзапит: для кожного товару він обчислює середню ціну його категорії (`p2.category_id = p.category_id`) і порівнює з ціною товару. У результат потрапляють лише товари, дорожчі за середнє по власній категорії.

**Завдання 3.2:** Клієнти з замовленнями у 2024 році

```sql
SELECT customer_id, contact_name, city
FROM customers
WHERE customer_id IN (
    SELECT customer_id
    FROM orders
    WHERE order_date >= '2024-01-01' AND order_date < '2025-01-01'
);
```

**Результат виконання:**

<img width="1543" height="711" alt="image" src="https://github.com/user-attachments/assets/7fc15249-dd8b-4b97-9cf3-2ea4af22fed6" />

**Пояснення:** Підзапит повертає список ідентифікаторів клієнтів, які мали замовлення протягом 2024 року, а зовнішній запит з оператором `IN` виводить інформацію про цих клієнтів.

**Завдання 3.3:** Товари з загальною кількістю продажів

```sql
SELECT p.product_name, p.unit_price,
       (SELECT COALESCE(SUM(oi.quantity), 0)
        FROM order_items oi
        WHERE oi.product_id = p.product_id) AS total_sold
FROM products p
ORDER BY total_sold DESC;
```

**Результат виконання:**

<img width="1543" height="711" alt="image" src="https://github.com/user-attachments/assets/62f0549f-e9fa-4413-bb62-c567cb67ee11" />

**Пояснення:** Підзапит у `SELECT` додає до кожного товару обчислюване поле `total_sold`: сумарну кількість проданих одиниць. Функція `COALESCE` замінює `NULL` на 0 для товарів, які ще не продавалися.

## Висновки

**Самооцінка**: 3

**Обгрунтування**: Виконано всі завдання рівня 1: з'єднання таблиць (INNER JOIN, LEFT JOIN, множинне з'єднання), агрегатні функції з GROUP BY та HAVING, базові підзапити (корельований, з IN, у SELECT). Запити виконуються без помилок і повертають очікувані результати.
