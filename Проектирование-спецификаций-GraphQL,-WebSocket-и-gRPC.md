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
  isMarried: Boolean
  hasChildren: Boolean
  isTwoFactorEnabled: Boolean!
 }

input ProfileUpdateInput {
  firstName: String
  lastName: String
  age: Int
  education: String
  workplace: String
  phone: String
  address: String
  registrationAddress: String
  isMarried: Boolean
  hasChildren: Boolean
}

input UserRegisterInput {
  firstName: String!
  lastName: String!
  email: String!
  age: Int!
  password: String!
  phone: String!
  address: String!
}

input TransferInput {
  fromAccountId: ID!
  toAccountId: ID!
  amount: Decimal!
  currency: Currency!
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

type AuthPayload {
  user: User!
  sessionId: ID!
  token: String!
  refreshToken: String!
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

enum Currency {
  USD 
  EUR 
  GBP #Sterling
  RUB 
  JPY #Japanese yen
  CNY #Renminbi
  KWD #Kuwaiti Dinar
  CHF #Swiss franc
  TRY #Turkish lira
  INR #Indian rupee
}

enum AuthAlertType {
  NEW_DEVICE
  PASSWORD_CHANGED
  TWO_FACTOR_ENABLED
  TWO_FACTOR_DISABLED
}

type Notification {
  id: ID!
  type: NotificationType!
  title: String!
  message: String!
  date: DateTime!
  read: Boolean!
}

type AuthAlertEvent {
  eventType: AuthAlertType!
  message: String!
  device: String
  location: String
  eventTimestamp: DateTime!
}

type AccountBalanceUpdate {
  user: User! 
  accountId: ID!
  oldBalance: Decimal!
  newBalance: Decimal!
  updatedAt: DateTime!
  balanceChange: Decimal!
  lastTransactionId: ID
  lastTransactionType: TransactionType
  isOverdraft: Boolean!
  isLimitExceeded: Boolean!
}

type Subscription {
  transactionProcessed(accountId: ID!): Transaction!
  notifications: Notification!
  balanceChanged(accountIds: [ID!]!): AccountBalanceUpdate!
  authAlert: AuthAlertEvent
}

type TransactionEdge {
  node: Transaction! #Инфор о транзакции (поля: id, amount, type...).
  cursor: String!    #Уникальный идентификатор позиции в списке для пагинации
}

type PageInfo {
  hasNextPage: Boolean!
  hasPreviousPage: Boolean!
  startPageCursor: String
  endPageCursor: String
}

type TransactionConnection {
  edges: [TransactionEdge!]!
  pageInfo: PageInfo!
  totalCount: Int!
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
  notifications(unreadOnly: Boolean = false): [Notification!]!
  notification(id: ID!): Notification!
  authAlerts: [AuthAlertEvent!]!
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
```
###Примеры запросов
```grphql
query GetUser {
  me {
    id
    firstName
    lastName
    email
    accounts {
      id
      balance
      currency
    }
  }
}
```
```grahpql
query GetTransactions {
  transactions(
    accountId: "acc123",
    first: 10,
    after: "cursor123"
  ) {
    edges {
      node {
        id
        amount
        date
      }
      cursor
    }
    pageInfo {
      hasNextPage
      endPageCursor
    }
  }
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

WebSocket API для банковского приложения для взаимодействия в чате со службой поддержки.
Шаги взаимодействия:
1. Клиент  устанавливает соединение с сервером, переходя с https на wss по определенному URL.
1.1. Клиент передает JWT-токен в параметрах подключения chat?token=<JWT_ACCESS_TOKEN>.
К примеру, 
```javascript 
this.socket = new WebSocket(`wss://api.bank.com/support/chat?token=${this.token}`);
```
1.2. Клиент отправляет join_chat, подключаясь к серверу и общается в  формате JSON: 
```json 
{ "event": "join_chat", "data": { "userId": "user_123" } }
```

```javascript 
      this.socket.onopen = () => {
      console.log("WebSocket подключён");
      this.reconnectAttempts = 0;
      this.joinChat();
    };
```
Получает chat_joined с chatId и данными специалиста службы поддержки.

2. Сервер проверяет токен и при успехе подключается к клиенту: 
```json 
{ "event": "chat_joined", "data": { "chatId": "chat_789", "agent": { "name": "Анна" } } }
```

```javascript 
const wss = new WebSocketServer({ port: 8080 });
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
```json 
{
  "event": "message_delivered",
  "data": { "messageId": "msg_123" }
}
```
```json
{
  "event": "new_message",
  "data": {
    "id": "msg_456",
    "text": "...",
    "sender": "agent",
    "timestamp": "2024-05-20T12:00:00Z"
  }
}
```

4. При закрытии вкладки сервер удаляет чат из activeChats, отправляет уведомление клиенту.
```json 
{ "event": "chat_ended", "data": { "reason": "Решён" } } 
```
Если соединение разорвалось (например, потеря сети) обе стороны пытаются восстановить соединение (если токен жив).
При нормальном закрытии клиент отправляет:
   ```json
   {
     "event": "connection.close",
     "data": {
       "reason": "USER_INITIATED"
     }
   }
```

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

gRpc api для взаимодействия 2 сервисов: TaxiOrderService - клиентский сервис заказа такси, DriverService - сервис поиска ближайшего свободного такси.

## Протофайл taxi.proto
```protobuf
syntax = "proto3";

package taxi.v1;
option go_package = "gen/taxi/v1;taxiv1";

message GeoPoint {
  double latitude = 1;
  double longitude = 2;
}

message Address {
  string display_name = 1; // "ул. Ленина, 10"
  GeoPoint location = 2;
}

message Driver {
  string id = 1;
  string name = 2;
  string car_model = 3;
  string license_plate = 4;
  GeoPoint current_location = 5;
}

enum OrderStatus {
  ORDER_STATUS_UNSPECIFIED = 0;
  ORDER_STATUS_SEARCHING = 1; // Поиск водителя
  ORDER_STATUS_DRIVER_FOUND = 2; // Водитель назначен
  ORDER_STATUS_ON_THE_WAY = 3; // Водитель едет к клиенту
  ORDER_STATUS_IN_PROGRESS = 4; // Поездка началась
  ORDER_STATUS_COMPLETED = 5; // Поездка завершена
  ORDER_STATUS_CANCELLED = 6; // Отменён
}

service TaxiOrderService {
  rpc CreateOrder (CreateOrderRequest) returns (CreateOrderResponse);
  rpc GetOrderStatus (GetOrderStatusRequest) returns (GetOrderStatusResponse);
  rpc CancelOrder (CancelOrderRequest) returns (CancelOrderResponse);
  rpc StreamOrderStatus (StreamOrderStatusRequest) returns (stream OrderStatusUpdate);
}

message CreateOrderRequest {
  string user_id = 1;
  Address pickup_address = 2; // Откуда
  Address destination_address = 3; // Куда
  string payment_method_id = 4; // Карта/наличные
}

message CreateOrderResponse {
  string order_id = 1;
  OrderStatus status = 2;
  optional Driver assigned_driver = 3; // Будет заполнен, если водитель найден
}

message GetOrderStatusRequest {
  string order_id = 1;
}

message GetOrderStatusResponse {
  OrderStatus status = 1;
  optional Driver driver = 2;
  optional GeoPoint driver_location = 3; 
}

message CancelOrderRequest {
  string order_id = 1;
  string reason = 2; 
}

message CancelOrderResponse {
  bool success = 1;
}

message StreamOrderStatusRequest {
  string order_id = 1;
}

message OrderStatusUpdate {
  OrderStatus status = 1;
  optional Driver driver = 2;
  optional GeoPoint driver_location = 3;
}

service DriverService {
  rpc FindNearbyDrivers (FindNearbyDriversRequest) returns (FindNearbyDriversResponse);
  rpc AssignOrder (AssignOrderRequest) returns (AssignOrderResponse);
  rpc UpdateDriverLocation (UpdateDriverLocationRequest) returns (UpdateDriverLocationResponse);
}

message FindNearbyDriversRequest {
  GeoPoint pickup_location = 1;
  int32 max_distance_km = 2; // Радиус поиска (км)
  int32 max_drivers = 3; // Макс. кол-во водителей в ответе
}

message FindNearbyDriversResponse {
  repeated Driver drivers = 1;
}

message AssignOrderRequest {
  string order_id = 1;
  string driver_id = 2;
}

message AssignOrderResponse {
  bool success = 1;
}

message UpdateDriverLocationRequest {
  string driver_id = 1;
  GeoPoint location = 2;
}

message UpdateDriverLocationResponse {
  bool success = 1;
}
```

Примеры вызовов
1. Клиент создаёт заказ (gRPC-запрос)
```java
import io.grpc.ManagedChannel;
import io.grpc.ManagedChannelBuilder;
import taxi.v1.*;

public class TaxiClient {
    public static void main(String[] args) {
        ManagedChannel channel = ManagedChannelBuilder.forAddress("localhost", 50051)
                .usePlaintext()
                .build();

        TaxiOrderServiceGrpc.TaxiOrderServiceBlockingStub taxiClient = 
                TaxiOrderServiceGrpc.newBlockingStub(channel);

        GeoPoint pickupLocation = GeoPoint.newBuilder()
                .setLatitude(55.751244)
                .setLongitude(37.618423)
                .build();

        Address pickupAddress = Address.newBuilder()
                .setDisplayName("ул. Пушкина, 10")
                .setLocation(pickupLocation)
                .build();

        CreateOrderRequest request = CreateOrderRequest.newBuilder()
                .setUserId("user_123")
                .setPickupAddress(pickupAddress)
                .setDestinationAddress(...) 
                .setPaymentMethodId("card_123")
                .build();

        CreateOrderResponse response = taxiClient.createOrder(request);
        System.out.println("Order created. ID: " + response.getOrderId());
        System.out.println("Status: " + response.getStatus());
       
        channel.shutdown();
    }
}
```

2. Сервис водителей ищет ближайшие свободные машины
```java
import io.grpc.ManagedChannel;
import io.grpc.ManagedChannelBuilder;
import taxi.v1.*;

public class DriverServiceClient {
    public static void main(String[] args) {
        ManagedChannel channel = ManagedChannelBuilder.forAddress("driver-service", 50052)
                .usePlaintext()
                .build();

        DriverServiceGrpc.DriverServiceBlockingStub driverClient = 
                DriverServiceGrpc.newBlockingStub(channel);

        GeoPoint location = GeoPoint.newBuilder()
                .setLatitude(55.751244)
                .setLongitude(37.618423)
                .build();

        FindNearbyDriversRequest request = FindNearbyDriversRequest.newBuilder()
                .setPickupLocation(location)
                .setMaxDistanceKm(5)
                .setMaxDrivers(3)
                .build();

        FindNearbyDriversResponse response = driverClient.findNearbyDrivers(request);
        System.out.println("Found drivers: " + response.getDriversList());
        
        channel.shutdown();
    }
}
```
1.3. Стриминг статуса заказа (клиентская часть)
```java
TaxiOrderServiceGrpc.TaxiOrderServiceStub asyncStub = 
        TaxiOrderServiceGrpc.newStub(channel);

StreamOrderStatusRequest request = StreamOrderStatusRequest.newBuilder()
        .setOrderId("order_123")
        .build();

asyncStub.streamOrderStatus(request, new StreamObserver<OrderStatusUpdate>() {
    @Override
    public void onNext(OrderStatusUpdate update) {
        System.out.println("Status update: " + update.getStatus());
        if (update.hasDriver()) {
            System.out.println("Driver: " + update.getDriver().getName());
        }
    }

    @Override
    public void onError(Throwable t) {
        System.err.println("Error in streaming: " + t.getMessage());
    }

    @Override
    public void onCompleted() {
        System.out.println("Streaming completed");
    }
});
```