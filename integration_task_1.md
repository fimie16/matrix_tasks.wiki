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

  # Входные данные
input ProfileInput {
  firstName: String
  lastName: String
  email: String
  phone: String
}

  # Результаты операций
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
  # Получение информации о пользователе и счетах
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

  # Выполнение перевода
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

  # Подписка на уведомления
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

- Опишите возможные ошибки, которые могут возникнуть при выполнении запросов или мутаций.

1. Ошибки аутентификации:
* Неверные учетные данные (AuthenticationError)
* Истекший токен доступа
* Недостаточно прав для операции
2. Ошибки валидации:
* Неверный формат данных (ValidationError)
* Обязательные поля не заполнены
* Неверный формат email/телефона
3. Ошибки переводов:
* Недостаточно средств (InsufficientFundsError)
* Счет не найден (AccountNotFoundError)
* Одинаковые счета для перевода
* Превышен лимит перевода
* Неподдерживаемая валюта
4. Ошибки запросов:
* Счет не принадлежит пользователю
* Период для выписки слишком большой
* Превышен лимит запрашиваемых транзакций
5. Системные ошибки:
* Временная недоступность сервиса
* Ошибка обработки транзакции (TransactionError)
* Технические работы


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
# WebSocket API для банковского приложения (дополнение к GraphQL)

## Контекст
Дополним нашу банковскую систему WebSocket соединениями для обработки событий в реальном времени. WebSocket будем использовать для критически важных уведомлений, которые требуют мгновенного отображения пользователю.

## Протокол взаимодействия

### 1. Подключение клиента
- **URL соединения**: `wss://api.bank.example.com/ws` (secure WebSocket)
- **Аутентификация**: 
  - Клиент должен передать JWT-токен в параметрах подключения: `wss://api.bank.example.com/ws?token=<JWT>`
  - Если токен невалидный/отсутствует - сервер немедленно разрывает соединение с кодом 4401 (Unauthorized)

### 2. Формат сообщений
Все сообщения передаются в формате JSON с единой структурой:
```json
{
  "event": "тип_события",
  "data": { ... },
  "timestamp": "2023-11-20T12:00:00Z"
}
```

### 3. Основные события

#### От сервера клиенту:
1. **balance.update** - Изменение баланса счета
   ```json
   {
     "event": "balance.update",
     "data": {
       "accountId": "acc123",
       "newBalance": 1500.75,
       "currency": "USD",
       "changeAmount": -100.00,
       "transactionId": "txn789"
     },
     "timestamp": "2023-11-20T12:00:00Z"
   }
   ```

2. **transaction.status** - Изменение статуса транзакции
   ```json
   {
     "event": "transaction.status",
     "data": {
       "transactionId": "txn789",
       "newStatus": "COMPLETED",
       "oldStatus": "PENDING",
       "reason": null
     },
     "timestamp": "2023-11-20T12:00:01Z"
   }
   ```

3. **security.alert** - Важные уведомления безопасности
   ```json
   {
     "event": "security.alert",
     "data": {
       "type": "SUSPICIOUS_LOGIN",
       "message": "New login from device: iPhone 13 (Moscow, RU)",
       "actionRequired": true,
       "alertId": "alt123"
     },
     "timestamp": "2023-11-20T12:00:02Z"
   }
   ```

4. **system.notification** - Общие системные уведомления
   ```json
   {
     "event": "system.notification",
     "data": {
       "title": "New bank feature",
       "message": "We've added cryptocurrency support!",
       "priority": "LOW",
       "notificationId": "notif456"
     },
     "timestamp": "2023-11-20T12:00:03Z"
   }
   ```

5. **connection.heartbeat** - Пинг для поддержания соединения
   ```json
   {
     "event": "connection.heartbeat",
     "data": {},
     "timestamp": "2023-11-20T12:00:04Z"
   }
   ```

#### От клиента серверу:
1. **subscribe** - Подписка на определенные события
   ```json
   {
     "event": "subscribe",
     "data": {
       "channels": ["balance", "transactions", "security"]
     },
     "timestamp": "2023-11-20T12:00:05Z"
   }
   ```

2. **unsubscribe** - Отписка от событий
   ```json
   {
     "event": "unsubscribe",
     "data": {
       "channels": ["transactions"]
     },
     "timestamp": "2023-11-20T12:00:06Z"
   }
   ```

3. **heartbeat.ack** - Ответ на пинг
   ```json
   {
     "event": "heartbeat.ack",
     "data": {},
     "timestamp": "2023-11-20T12:00:07Z"
   }
   ```

## Управление подключениями

### Подключение пользователя:
1. Клиент устанавливает WebSocket соединение с JWT токеном
2. Сервер проверяет токен и:
   - При успехе: регистрирует соединение в Connection Pool
   - При ошибке: закрывает соединение с кодом 4401
3. Сервер отправляет приветственное сообщение с ID соединения

### Отключение пользователя:
1. При нормальном закрытии клиент отправляет:
   ```json
   {
     "event": "connection.close",
     "data": {
       "reason": "USER_INITIATED"
     }
   }
   ```
2. Сервер удаляет соединение из Connection Pool
3. При аварийном отключении сервер ждет 30 секунд перед удалением (на случай переподключения)

### Поведение при ошибках:
- При невалидном формате сообщения - сервер отправляет ошибку и закрывает соединение
- При частых ошибках (более 5 в минуту) - временная блокировка соединения (5 мин)

## Пример сценариев работы

### Сценарий 1: Перевод средств
1. Пользователь инициирует перевод через GraphQL
2. Сервер через WebSocket отправляет:
   - `transaction.status` (PENDING)
   - `balance.update` (с новым балансом)
3. После обработки транзакции:
   - `transaction.status` (COMPLETED)

### Сценарий 2: Подозрительная активность
1. Система безопасности обнаруживает вход с нового устройства
2. WebSocket рассылает всем активным сессиям пользователя:
   ```json
   {
     "event": "security.alert",
     "data": {
       "type": "NEW_DEVICE",
       "message": "New login from Chrome on Windows (Berlin, DE)",
       "actionRequired": true
     }
   }
   ```

## Оптимизации и масштабирование

1. **Компрессия сообщений**: Все сообщения сжимаются с помощью gzip
2. **Кэширование**: Частые уведомления (курсы валют) кэшируются на 5 секунд
3. **Шардирование**: Соединения распределяются по нодам по userID
4. **Очередь сообщений**: Для оффлайн-пользователей сохраняются critical-уведомления (до 24 часов)

## Отличие от GraphQL Subscriptions

WebSocket в этой системе используется для:
- Критически важных уведомлений (безопасность, баланс)
- Событий, требующих мгновенной реакции
- Широковещательных сообщений (обновления системы)

GraphQL Subscriptions лучше подходят для:
- Комплексных данных, требующих агрегации
- Персональных уведомлений (не критичных по времени)
- Ситуаций, когда нужна точная форма данных как в GraphQL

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

# gRPC API для банковской системы

## Контекст
Разработаем gRPC API для взаимодействия микросервисов внутри банковской системы. Основные сервисы будут включать: `UserService`, `AccountService`, `TransactionService`, `NotificationService` и `FraudDetectionService`.

## Архитектура сервисов

1. **UserService** - управление пользователями и аутентификация
2. **AccountService** - управление банковскими счетами
3. **TransactionService** - обработка финансовых операций
4. **NotificationService** - управление уведомлениями
5. **FraudDetectionService** - мониторинг подозрительной активности

## Прото-файлы (`bank.proto`)

```protobuf
syntax = "proto3";

package bank;

import "google/protobuf/timestamp.proto";
import "google/protobuf/empty.proto";

option java_multiple_files = true;
option java_package = "com.bank.grpc";
option java_outer_classname = "BankProto";

// Общие сообщения

message DecimalValue {
  int64 units = 1;
  sfixed32 nanos = 2;
}

message User {
  string id = 1;
  string first_name = 2;
  string last_name = 3;
  string email = 4;
  string phone = 5;
  google.protobuf.Timestamp created_at = 6;
}

message Account {
  string id = 1;
  string user_id = 2;
  string number = 3;
  AccountType type = 4;
  string currency = 5;
  DecimalValue balance = 6;
  DecimalValue available_balance = 7;
  google.protobuf.Timestamp created_at = 8;
}

enum AccountType {
  CURRENT = 0;
  SAVINGS = 1;
  CREDIT = 2;
  DEPOSIT = 3;
}

message Transaction {
  string id = 1;
  string from_account_id = 2;
  string to_account_id = 3;
  DecimalValue amount = 4;
  string currency = 5;
  TransactionType type = 6;
  string description = 7;
  google.protobuf.Timestamp date = 8;
  TransactionStatus status = 9;
}

enum TransactionType {
  TRANSFER = 0;
  PAYMENT = 1;
  DEPOSIT = 2;
  WITHDRAWAL = 3;
  FEE = 4;
  INTEREST = 5;
}

enum TransactionStatus {
  PENDING = 0;
  COMPLETED = 1;
  FAILED = 2;
  CANCELLED = 3;
}

// Сервис пользователей
service UserService {
  rpc GetUser (GetUserRequest) returns (User);
  rpc CreateUser (CreateUserRequest) returns (User);
  rpc UpdateUser (UpdateUserRequest) returns (User);
  rpc Authenticate (AuthRequest) returns (AuthResponse);
}

message GetUserRequest {
  string user_id = 1;
}

message CreateUserRequest {
  string first_name = 1;
  string last_name = 2;
  string email = 3;
  string phone = 4;
  string password = 5;
}

message UpdateUserRequest {
  string user_id = 1;
  optional string first_name = 2;
  optional string last_name = 3;
  optional string email = 4;
  optional string phone = 5;
}

message AuthRequest {
  string email = 1;
  string password = 2;
}

message AuthResponse {
  string token = 1;
  User user = 2;
}

// Сервис счетов
service AccountService {
  rpc GetAccount (GetAccountRequest) returns (Account);
  rpc ListAccounts (ListAccountsRequest) returns (ListAccountsResponse);
  rpc CreateAccount (CreateAccountRequest) returns (Account);
  rpc UpdateAccountBalance (UpdateBalanceRequest) returns (Account);
}

message GetAccountRequest {
  string account_id = 1;
}

message ListAccountsRequest {
  string user_id = 1;
  repeated AccountType types = 2;
}

message ListAccountsResponse {
  repeated Account accounts = 1;
}

message CreateAccountRequest {
  string user_id = 1;
  AccountType type = 2;
  string currency = 3;
}

message UpdateBalanceRequest {
  string account_id = 1;
  DecimalValue amount = 2;
  bool is_credit = 3; // true для увеличения, false для уменьшения
}

// Сервис транзакций
service TransactionService {
  rpc CreateTransaction (CreateTransactionRequest) returns (Transaction);
  rpc GetTransaction (GetTransactionRequest) returns (Transaction);
  rpc ListTransactions (ListTransactionsRequest) returns (ListTransactionsResponse);
  rpc ProcessTransaction (ProcessTransactionRequest) returns (Transaction);
}

message CreateTransactionRequest {
  string from_account_id = 1;
  string to_account_id = 2;
  DecimalValue amount = 3;
  string currency = 4;
  string description = 5;
}

message GetTransactionRequest {
  string transaction_id = 1;
}

message ListTransactionsRequest {
  string account_id = 1;
  google.protobuf.Timestamp from_date = 2;
  google.protobuf.Timestamp to_date = 3;
  int32 limit = 4;
  int32 offset = 5;
}

message ListTransactionsResponse {
  repeated Transaction transactions = 1;
  int32 total_count = 2;
}

message ProcessTransactionRequest {
  string transaction_id = 1;
  bool approve = 2;
  string reason = 3;
}

// Сервис уведомлений
service NotificationService {
  rpc SendNotification (NotificationRequest) returns (google.protobuf.Empty);
  rpc GetUserNotifications (GetNotificationsRequest) returns (GetNotificationsResponse);
}

message NotificationRequest {
  string user_id = 1;
  string title = 2;
  string message = 3;
  NotificationType type = 4;
  bool is_critical = 5;
}

enum NotificationType {
  TRANSACTION = 0;
  SECURITY = 1;
  PROMOTION = 2;
  SYSTEM = 3;
}

message GetNotificationsRequest {
  string user_id = 1;
  bool unread_only = 2;
  int32 limit = 3;
}

message GetNotificationsResponse {
  repeated Notification notifications = 1;
}

message Notification {
  string id = 1;
  string user_id = 2;
  string title = 3;
  string message = 4;
  NotificationType type = 5;
  bool is_read = 6;
  google.protobuf.Timestamp created_at = 7;
}

// Сервис мониторинга мошенничества
service FraudDetectionService {
  rpc AnalyzeTransaction (TransactionAnalysisRequest) returns (TransactionAnalysisResponse);
  rpc ReportSuspiciousActivity (SuspiciousActivityRequest) returns (google.protobuf.Empty);
}

message TransactionAnalysisRequest {
  Transaction transaction = 1;
  User user = 2;
  Account account = 3;
}

message TransactionAnalysisResponse {
  bool is_suspicious = 1;
  float risk_score = 2;
  repeated string reasons = 3;
  bool should_block = 4;
}

message SuspiciousActivityRequest {
  string user_id = 1;
  string activity_type = 2;
  string description = 3;
  google.protobuf.Timestamp occurred_at = 4;
  map<string, string> metadata = 5;
}
```

## Взаимодействие сервисов

### Типичный сценарий перевода средств:

1. **API Gateway** получает запрос на перевод и вызывает:
   ```grpc
   rpc CreateTransaction (CreateTransactionRequest) returns (Transaction);
   ```
   в `TransactionService`

2. `TransactionService`:
   - Проверяет счета через `AccountService.GetAccount`
   - Проверяет пользователя через `UserService.GetUser`
   - Анализирует транзакцию через `FraudDetectionService.AnalyzeTransaction`

3. При успешных проверках:
   - Обновляет балансы через `AccountService.UpdateAccountBalance`
   - Отправляет уведомления через `NotificationService.SendNotification`

4. Возвращает результат клиенту

### Обработка ошибок

Каждый gRPC метод возвращает стандартные статусы:
- `OK` (0) - успех
- `INVALID_ARGUMENT` (3) - невалидные данные
- `NOT_FOUND` (5) - объект не найден
- `PERMISSION_DENIED` (7) - нет прав
- `FAILED_PRECONDITION` (9) - например, недостаточно средств
- `INTERNAL` (13) - серверная ошибка

## Оптимизации

1. **Deadlines**: Клиенты должны устанавливать разумные таймауты
   ```java
   stub.withDeadlineAfter(3000, TimeUnit.MILLISECONDS).getUser(request);
   ```

2. **Retry Policy**: Для идемпотентных операций настраивается политика повторов

3. **Load Balancing**: Используется gRPC client-side load balancing

4. **Метрики**: Все вызовы инструментируются для сбора метрик (latency, error rate)

## Преимущества такого подхода

1. **Типобезопасность**: Все сообщения строго типизированы
2. **Производительность**: Бинарный протокол и HTTP/2 обеспечивают высокую скорость
3. **Языковая нейтральность**: Сервисы могут быть на разных языках
4. **Сквозное отслеживание**: Встроенная поддержка distributed tracing

Такой gRPC API обеспечивает эффективное взаимодействие микросервисов в банковской системе с четко определенными контрактами и обработкой ошибок.