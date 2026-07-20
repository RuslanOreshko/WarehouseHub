# Database

## User

### Призначення

Користувач системи

### Поля

- Id
- FirstName
- LastName
- Email
- PasswordHash
- RoleId
- CreatedAt

### Зв'язки

- User → Role

## Product

### Призначення

Товар який продається, або зберігається на складі

### Поля

- Id
- Name
- Description
- Price

### Зв'язки

- Product → Category
- Product → Supplier

## Category

### Призначення

Викоритовується групування товарів за типом. Дозволяє виконувати пошук та фільтрацію товарів.

### Поля

- Id
- Name
- Description

### Зв'язки

- Category → Product (One-to-Many)

## Werehouse

### Призначення

Представляє фізічний склад, на якому зберігаються товари.

### Поля

- Id
- Name
- Address
- Description

### Зв'язки

- Werehouse → Invetory (One-To-Many)

## Inventory

### Призначення

Зберігається інформація про кількість конкретного товару на конкретному складі.

### Поля

- id
- ProductId
- WerehouseId
- Qantity

### Зв'язки

- Inventory → Product (Many-To-One)
- Inventory → Werehouse (Many-To-One)

## Supplier

### Призначення

Зберігають інформацію про постачальників, які постачають товар до складу.

### Поля

- Id
- Name
- Email
- Phone
- Address

### Зв'язки

- Supplier → Producr

## StockMovement

### Призначення

Зберігає історію всіх операцій і з товарів (надходження, переміщення, списання).

### Поля

- Id
- ProductId
- WerehouseId
- Quantity
- Type
- UserId
- CreatedAt

### Зв'язки

- StockMovement → Product
- StockMovement → Werehouse
- StockMovement → user

## Role

### Призначення

Зберігає роль користувачів системи. Роль визначає набір дозволених дій, які може виконувати користувач.

### Поля

- Id
- Name
- Description

### Зв'язки

- User

## RefreshToken

### Призначення

Зберігає Refresh Token користувача для оновлення Access Token без повторної авторизації

### Поля

- Id
- Token
- UserId
- ExpiresAt
- CreatedAt
- RevokedAt

### Зв'язки

- User

```mermaid
erDiagram

    ROLE ||--o{ USER : "has"

    USER ||--o{ REFRESH_TOKEN : "owns"

    CATEGORY ||--o{ PRODUCT : "contains"

    SUPPLIER ||--o{ PRODUCT : "supplies"

    PRODUCT ||--o{ INVENTORY : "stored_as"

    WAREHOUSE ||--o{ INVENTORY : "contains"

    PRODUCT ||--o{ STOCK_MOVEMENT : "has"

    WAREHOUSE ||--o{ STOCK_MOVEMENT : "occurs_in"

    USER ||--o{ STOCK_MOVEMENT : "performed"

    ROLE {
        uuid Id PK
        string Name
        string Description
    }

    USER {
        uuid Id PK
        string FirstName
        string LastName
        string Email
        string PasswordHash
        uuid RoleId FK
        datetime CreatedAt
    }

    REFRESH_TOKEN {
        uuid Id PK
        string Token
        uuid UserId FK
        datetime CreatedAt
        datetime ExpiresAt
        datetime RevokedAt
    }

    CATEGORY {
        uuid Id PK
        string Name
        string Description
    }

    PRODUCT {
        uuid Id PK
        string Name
        string Description
        decimal Price
        uuid CategoryId FK
        uuid SupplierId FK
    }

    SUPPLIER {
        uuid Id PK
        string Name
        string Email
        string Phone
        string Address
    }

    WAREHOUSE {
        uuid Id PK
        string Name
        string Address
        string Description
    }

    INVENTORY {
        uuid Id PK
        uuid ProductId FK
        uuid WarehouseId FK
        int Quantity
    }

    STOCK_MOVEMENT {
        uuid Id PK
        uuid ProductId FK
        uuid WarehouseId FK
        uuid UserId FK
        string Type
        int Quantity
        datetime CreatedAt
    }
```
