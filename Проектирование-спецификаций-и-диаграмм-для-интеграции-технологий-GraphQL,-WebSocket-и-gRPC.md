# Задание 
В рамках данного задания необходимо создать технические спецификации для системы, которая будет использовать следующие технологии:
- GraphQL для клиент-серверного взаимодействия и получения данных.
- WebSocket для двусторонней связи с клиентом (реализация реального времени).
- gRPC для эффективного обмена данными между сервисами внутри системы (микросервисная архитектура).

# GraphQL
## Задача
Спроектировать спецификации для API GraphQL, которое будет взаимодействовать с фронтендом. Основные операции API должны включать:
- Запросы для получения данных (queries).
- Мутации для изменения данных (mutations).
- Подписки для получения обновлений в реальном времени (subscriptions).

## Требования:
1. Определите основные типы данных, которые будут использоваться в API (например, пользователи, заказы, товары).
2. Опишите запросы и мутации, которые будут необходимы для работы с этими данными.
3. Спроектируйте подписки для получения обновлений данных в реальном времени.

## Задание:
- Составьте схему GraphQL для этих операций (используйте SDL – Schema Definition Language).

### SDL
GraphQL API для банковского приложения (просмотр счетов, переводы, история операций, уведомления и управление профилем).

```graphql
scalar DateTime #кастомные пользовательские типы: для представления даты и времени
scalar Decimal #для точных десятичных вычислений

type User {
  id: ID!
  firstName: String!
  lastName: String!
  age: Int!
  education: String
  workplace: String
  email: String!
  phone: String!
  address: String!
  registration address: String
  isMarried: Boolean!
  hasChildren: Boolean!
  isTwoFactorEnabled: Boolean!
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
  transactions: [Transaction!]!
}

enum AccountType {
  CREDIT
  DEPOSIT
  SAVINGS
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
  WITHDRAWAL
  PAYMENT
  DEPOSIT
  INTEREST
}

enum TransactionStatus {
  PENDING
  COMPLETED
  FAILED
  CANCELLED
}


type Notification {
  id: ID!
  type: NotificationType!
  title: String!
  message: String!
  date: DateTime!
  read: Boolean!
}
type Query {
  me: User! 
  currentAccount(id: ID!): CurrentAccount #получение счета по ID
  currentAccounts: [CurrentAccount!]! #все счета User
  transactionsHistory(
    currentAccountId: ID!
    fromDateTime: DateTime
    toDateTime: DateTime
    type: AccountType!
    limit: Int
    offset: Int
  ): TransactionConnection!
}

type Mutation {
  updateProfile(input: ProfileUpdateInput!): User!
  changePassword(currentPassword: String!, newPassword: String!): Boolean!
  enableTwoFactorAuth: Boolean!
  register(input: UserRegisterInput!): AuthPayload!
  login(email: String!, password: String!): AuthPayload!
  logout: Boolean!
  refreshToken(refreshToken: String!): AuthPayload!
  createAccount(currency: Currency!): Account!
  closeAccount(accountId: ID!): Boolean!
  transfer(input: TransferInput!): Transaction!
  withdraw(accountId: ID!, amount: Decimal!): Transaction!
  deposit(accountId: ID!, amount: Decimal!): Transaction!
  markNotificationAsRead(id: ID!): Notification!
  deleteNotification(id: ID!): Boolean!
}

type Subscription {
  transactionProcessed(accountId: ID!): Transaction!
  notifications: Notification!
  balanceChanged(accountIds: [ID!]!): AccountBalanceUpdate!
  authAlert: AuthAlertEvent
}
```

### Возможные ошибки
1. **Ошибки аутентификации**:
   - Неверные учетные данные (AuthenticationError)
   - Истекший токен доступа
   - Недостаточно прав для операции
2. **Ошибки валидации**:
   - Неверный формат input-данных (ValidationError)
   - Обязательные поля не заполнены (значения null там, где тип помечен знаком "!")
3. **Ошибки переводов**:
   - Недостаточно средств
   - Счет не найден (AccountNotFoundError)
4. **Ошибки запросов**:
   - Счет не принадлежит пользователю
   - Превышен лимит запрашиваемых транзакций
5. **Системные ошибки**:
   - Сервер недоступен
   - Ошибка обработки транзакции (TransactionError)

# WebSocket
## Задача
Спроектировать систему обмена данными в реальном времени с использованием WebSocket. Основная цель – обеспечивать уведомления для
пользователей в реальном времени о событиях, например, о создании новых заказов, изменениях статусов.

## Требования
1. Описание ролей и событий, которые будут передаваться через WebSocket (например, уведомления, обновления статусов).
2. Протокол взаимодействия (например, как клиент будет подписываться на события, как сервер будет отправлять уведомления).

## Задание:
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

WebSocket API для банковского приложения для взаимодействия в чате со службой поддержки.
Шаги взаимодействия:
1. Клиент  устанавливает соединение с сервером, переходя с https на wss по определенному URL.
1.1. Клиент передает JWT-токен в параметрах подключения chat?token=<JWT_ACCESS_TOKEN>.
К примеру, ```javascript this.socket = new WebSocket(`wss://api.bank.com/support/chat?token=${this.token}`);```
1.2. Клиент отправляет join_chat, подключаясь к серверу и общается в  формате JSON: ```JSON { "event": "join_chat", "data": { "userId": "user_123" } }```

```javascript 
      this.socket.onopen = () => {
      console.log("WebSocket подключён");
      this.reconnectAttempts = 0;
      this.joinChat();
    };```
Получает chat_joined с chatId и данными специалиста службы поддержки.

2. Сервер проверяет токен и при успехе подключается к клиенту: { "event": "chat_joined", "data": { "chatId": "chat_789", "agent": { "name": "Анна" } } }
```javascript const wss = new WebSocketServer({ port: 8080 });
wss.on("connection", (ws, req) => {
  const token = new URL(req.url!, "ws://localhost").searchParams.get("token"); //получает и проверяет токен
  if (!token || !verifyToken(token)) {
    ws.close(4401, "Unauthorized"); //если верификация не пройдена - прокидывает ошибку
    return;
  }
const activeChats = new Map<string, WebSocket>(); //добавляет чат в активные чаты
```
При ошибке: закрывает соединение с кодом 4401.

3. Сервер получает сообщение от клиента, далее ищет свободного специалиста и подключает его к чату.
Отправляет клиенту уведомление при успешной обработке.
// Клиент → серверу
{
  "event": "send_message",
  "data": { "text": "Не могу войти в аккаунт!" }
}

// Сервер → клиенту (подтверждение доставки)
{
  "event": "message_delivered",
  "data": { "messageId": "msg_123" }
}

// Сервер → клиенту (ответ агента)
{
  "event": "new_message",
  "data": {
    "id": "msg_456",
    "text": "Проверьте логин и пароль.",
    "sender": "agent",
    "timestamp": "2024-05-20T12:00:00Z"
  }
}

4. При закрытии вкладки сервер удаляет чат из activeChats, отправляет уведомление клиенту.
```JSON 
{ "event": "chat_ended", "data": { "reason": "Решён" } } ```
Если соединение разорвалось (например, потеря сети) обе стороны пытаются восстановить соединение (если токен жив).
При нормальном закрытии клиент отправляет:
   ```json
   {
     "event": "connection.close",
     "data": {
       "reason": "USER_INITIATED"
     }
   }```

# 3. gRPC:
## Задача
Спроектировать систему для взаимодействия микросервисов с использованием gRPC. Описать, как сервисы будут обмениваться данными, используя
интерфейсы и сообщения gRPC.

## Требования
1. Опишите основные сервисы, которые будут взаимодействовать друг с другом (например, сервис заказов, сервис пользователей, сервис платежей).
2. Спроектируйте .proto файлы для gRPC сервисов, определив нужные запросы и ответы.
3. Укажите, какие сообщения и структуры данных будут передаваться между сервисами.

## Задание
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

gRPC API для банковской системы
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
### Типичный сценарий перевода средств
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