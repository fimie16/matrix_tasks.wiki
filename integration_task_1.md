# Задание: Проектирование спецификаций и диаграмм для интеграции технологий GraphQL, WebSocket и gRPC
В рамках данного задания необходимо создать технические спецификации для системы, которая будет использовать следующие технологии:
- GraphQL для клиент-серверного взаимодействия и получения данных.
- WebSocket для двусторонней связи с клиентом (реализация реального времени).
- gRPC для эффективного обмена данными между сервисами внутри системы (микросервисная архитектура).

## 1. GraphQL:
### Задача: Спроектировать спецификации для API GraphQL, которое будет взаимодействовать с фронтендом. Основные операции API должны включать:
- Запросы для получения данных (queries).
- Мутации для изменения данных (mutations).
- Подписки для получения обновлений в реальном времени (subscriptions).

### Требования:
1. Определите основные типы данных, которые будут использоваться в API (например, пользователи, заказы, товары).
2. Опишите запросы и мутации, которые будут необходимы для работы с этими данными.
3. Спроектируйте подписки для получения обновлений данных в реальном времени.

### Задание:
- Составьте схему GraphQL для этих операций (используйте SDL – Schema Definition Language).
GraphQL API для мобильного банкинга. Система будет включать функционал для клиентов банка: просмотр счетов, переводы, история операций, уведомления и управление профилем.

#### SDL
# GraphQL API для банковского приложения

## Контекст
Давайте разработаем GraphQL API для мобильного банкинга. Система будет включать функционал для клиентов банка: просмотр счетов, переводы, история операций, уведомления и управление профилем.

## Схема GraphQL (SDL)

```graphql
scalar DateTime
scalar Decimal

type Query {
  # Профиль пользователя
  me: User
  
  # Счета
  accounts: [Account!]!
  account(id: ID!): Account
  
  # Транзакции
  transactions(
    accountId: ID!
    fromDate: DateTime
    toDate: DateTime
    limit: Int
    offset: Int
  ): TransactionConnection!
  
  # Получение курсов валют
  exchangeRates: [ExchangeRate!]!
}

type Mutation {
  # Аутентификация
  login(username: String!, password: String!): AuthPayload
  logout: Boolean
  
  # Переводы
  transfer(
    fromAccountId: ID!
    toAccountId: ID!
    amount: Decimal!
    currency: String!
    description: String
  ): TransferResult!

  # Управление профилем
  updateProfile(input: ProfileInput!): User
  changePassword(oldPassword: String!, newPassword: String!): Boolean
}

type Subscription {
  # Уведомления
  notifications: Notification!
  
  # Обновления баланса
  balanceChanged(accountIds: [ID!]!): AccountBalanceUpdate!
}

  # Типы данных
type User {
  id: ID!
  firstName: String!
  lastName: String!
  email: String!
  phone: String
  createdAt: DateTime!
  lastLogin: DateTime
}

type Account {
  id: ID!
  number: String!
  name: String!
  type: AccountType!
  currency: String!
  balance: Decimal!
  availableBalance: Decimal!
  createdAt: DateTime!
}

enum AccountType {
  CURRENT
  SAVINGS
  CREDIT
  DEPOSIT
}

type Transaction {
  id: ID!
  account: Account!
  amount: Decimal!
  currency: String!
  type: TransactionType!
  description: String!
  date: DateTime!
  counterparty: String
  status: TransactionStatus!
}

enum TransactionType {
  TRANSFER
  PAYMENT
  DEPOSIT
  WITHDRAWAL
  FEE
  INTEREST
}

enum TransactionStatus {
  PENDING
  COMPLETED
  FAILED
  CANCELLED
}

type TransactionConnection {
  totalCount: Int!
  nodes: [Transaction!]!
}

type ExchangeRate {
  fromCurrency: String!
  toCurrency: String!
  rate: Decimal!
  lastUpdated: DateTime!
}

type Notification {
  id: ID!
  type: NotificationType!
  title: String!
  message: String!
  date: DateTime!
  read: Boolean!
}

enum NotificationType {
  TRANSACTION
  SECURITY
  PROMOTION
  SYSTEM
}

type AccountBalanceUpdate {
  accountId: ID!
  newBalance: Decimal!
  updatedAt: DateTime!
}

**Входные данные**
input ProfileInput {
  firstName: String
  lastName: String
  email: String
  phone: String
}

**Результаты операций**
type AuthPayload {
  token: String!
  user: User!
}

type TransferResult {
  success: Boolean!
  message: String
  transaction: Transaction
}

  # Ошибки
interface Error {
  message: String!
}

type AuthenticationError implements Error {
  message: String!
  code: String!
}

type ValidationError implements Error {
  message: String!
  fields: [FieldError!]!
}

type FieldError {
  field: String!
  message: String!
}

type InsufficientFundsError implements Error {
  message: String!
  availableBalance: Decimal!
  requestedAmount: Decimal!
}

type AccountNotFoundError implements Error {
  message: String!
  accountId: ID!
}

type TransactionError implements Error {
  message: String!
  code: String!
}

union TransferError = InsufficientFundsError | AccountNotFoundError | TransactionError
```

## Возможные ошибки

1. **Ошибки аутентификации**:
   - Неверные учетные данные (AuthenticationError)
   - Истекший токен доступа
   - Недостаточно прав для операции

2. **Ошибки валидации**:
   - Неверный формат данных (ValidationError)
   - Обязательные поля не заполнены
   - Неверный формат email/телефона

3. **Ошибки переводов**:
   - Недостаточно средств (InsufficientFundsError)
   - Счет не найден (AccountNotFoundError)
   - Одинаковые счета для перевода
   - Превышен лимит перевода
   - Неподдерживаемая валюта

4. **Ошибки запросов**:
   - Счет не принадлежит пользователю
   - Период для выписки слишком большой
   - Превышен лимит запрашиваемых транзакций

5. **Системные ошибки**:
   - Временная недоступность сервиса
   - Ошибка обработки транзакции (TransactionError)
   - Технические работы

#### Примеры запросов

```graphql
**Получение информации о пользователе и счетах**
query GetUserData {
  me {
    firstName
    lastName
    email
  }
  accounts {
    id
    number
    balance
    currency
  }
}

**Выполнение перевода**
mutation MakeTransfer {
  transfer(
    fromAccountId: "acc123"
    toAccountId: "acc456"
    amount: 100.50
    currency: "USD"
    description: "За обед"
  ) {
    success
    message
    transaction {
      id
      date
      status
    }
    ... on TransferError {
      message
      ... on InsufficientFundsError {
        availableBalance
        requestedAmount
      }
    }
  }
}

**Подписка на уведомления**
subscription WatchNotifications {
  notifications {
    id
    type
    title
    message
    date
  }
}
```

Эта схема предоставляет полный набор операций для мобильного банкинга с обработкой ошибок и возможностью реальных обновлений через подписки.

#### Примеры запросов
##### Получение информации о пользователе и счетах
`query GetUserData {
  me {
    firstName
    lastName
    email
  }
  accounts {
    id
    number
    balance
    currency
  }
}`

#### Выполнение перевода
`mutation MakeTransfer {
  transfer(
    fromAccountId: "acc123"
    toAccountId: "acc456"
    amount: 100.50
    currency: "USD"
    description: "За обед"
  ) {
    success
    message
    transaction {
      id
      date
      status
    }
    ... on TransferError {
      message
      ... on InsufficientFundsError {
        availableBalance
        requestedAmount
      }
    }
  }
}`

##### Подписка на уведомления
`subscription WatchNotifications {
  notifications {
    id
    type
    title
    message
    date
  }
}`

- Опишите возможные ошибки, которые могут возникнуть при выполнении запросов или мутаций.

Ошибки аутентификации:
Неверные учетные данные (AuthenticationError)
Истекший токен доступа
Недостаточно прав для операции

Ошибки валидации:
Неверный формат данных (ValidationError)
Обязательные поля не заполнены
Неверный формат email/телефона

Ошибки переводов:
Недостаточно средств (InsufficientFundsError)
Счет не найден (AccountNotFoundError)
Одинаковые счета для перевода
Превышен лимит перевода
Неподдерживаемая валюта

Ошибки запросов:
Счет не принадлежит пользователю
Период для выписки слишком большой
Превышен лимит запрашиваемых транзакций

Системные ошибки:
Временная недоступность сервиса
Ошибка обработки транзакции (TransactionError)
Технические работы




## 2. WebSocket:
### Задача: Спроектировать систему обмена данными в реальном времени с использованием WebSocket. Основная цель – обеспечивать уведомления для
пользователей в реальном времени о событиях, например, о создании новых заказов, изменениях статусов.

### Требования:
1. Описание ролей и событий, которые будут передаваться через WebSocket (например, уведомления, обновления статусов).
2. Протокол взаимодействия (например, как клиент будет подписываться на события, как сервер будет отправлять уведомления).

### Задание:
- Опишите, как клиент будет подключаться к серверу через WebSocket.
- Опишите, как будет происходить передача данных через WebSocket, как будет обрабатываться подключение и отключение пользователей.
- Создайте описание событий, которые могут быть отправлены клиентам через WebSocket.

_Пример_:
`{
 "event": "order_created",
 "data": {
 "order_id": "123",
 "status": "pending"
 }
}`

## 3. gRPC:
### Задача: Спроектировать систему для взаимодействия микросервисов с использованием gRPC. Описать, как сервисы будут обмениваться данными, используя
интерфейсы и сообщения gRPC.

### Требования:
1. Опишите основные сервисы, которые будут взаимодействовать друг с другом (например, сервис заказов, сервис пользователей, сервис платежей).
2. Спроектируйте .proto файлы для gRPC сервисов, определив нужные запросы и ответы.
3. Укажите, какие сообщения и структуры данных будут передаваться между сервисами.

### Задание:
- Определите gRPC сервисы и методы.
- Опишите структуру запросов и ответов (например, для получения информации о заказах, создания пользователя).

_Пример_:
`syntax = "proto3";
service OrderService {
 rpc GetOrder (OrderRequest) returns (OrderResponse);
}
message OrderRequest {
 string order_id = 1;
}
message OrderResponse {
 string order_id = 1;
 string status = 2;
}`