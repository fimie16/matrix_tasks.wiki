# Документация 

## Контекст:
Компания разрабатывает маркетплейс для онлайн-продаж товаров от множества поставщиков. 
Требуется внедрить подсистему, которая позволит продавцам эффективно управлять своими товарами, заказами и взаимодействовать с клиентами и администрацией платформы.

Основные функции системы:
- регистрация продавца,
- размещение карточек товаров,
- управление товарами на складе,
- обработка заказов,
- взаимодействие с клиентами и администрацией платформы.

## Описание бизнес-процессов

![BPMN_ver_1](https://github.com/fimie16/matrix_tasks/blob/main/camunda_modeler_bp_ver_1.png)
<details>
  <summary>Развернуть оригинальный xml-текст</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bpmn:definitions xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL" xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI" xmlns:dc="http://www.omg.org/spec/DD/20100524/DC" xmlns:zeebe="http://camunda.org/schema/zeebe/1.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:di="http://www.omg.org/spec/DD/20100524/DI" xmlns:modeler="http://camunda.org/schema/modeler/1.0" id="Definitions_1xiar67" targetNamespace="http://bpmn.io/schema/bpmn" exporter="Camunda Modeler" exporterVersion="5.32.0" modeler:executionPlatform="Camunda Cloud" modeler:executionPlatformVersion="8.6.0">
  <bpmn:collaboration id="Collaboration_1xdywkt">
    <bpmn:participant id="Participant_0c5b1ia" name="Администратор площадки" processRef="Process_0nobsla" />
    <bpmn:participant id="Participant_0gsw9ds" name="ПродавецАналитика ОС по каждому покупателю" processRef="Process_16pgmnr" />
    <bpmn:participant id="Participant_15ffk30" name="Служба поддержки" processRef="Process_02w7yfx" />
    <bpmn:participant id="Participant_0nurj9e" name="Покупатель" processRef="Process_1chqziz">
      <bpmn:participantMultiplicity />
    </bpmn:participant>
    <bpmn:participant id="Participant_09tmyfa" name="Банк">
      <bpmn:participantMultiplicity />
    </bpmn:participant>
    <bpmn:messageFlow id="Flow_1jk56bq" sourceRef="Activity_0mxzoaq" targetRef="Event_0ofhzz4" />
    <bpmn:messageFlow id="Flow_1tz88ov" sourceRef="Activity_0mxzoaq" targetRef="Event_1401316" />
    <bpmn:messageFlow id="Flow_1c7h06p" sourceRef="Event_1hny8oy" targetRef="Participant_09tmyfa" />
    <bpmn:messageFlow id="Flow_0imcgnu" sourceRef="Event_134enyd" targetRef="Activity_0sh56e5" />
    <bpmn:messageFlow id="Flow_0jecaa1" sourceRef="Event_1drxvjr" targetRef="Participant_09tmyfa" />
    <bpmn:messageFlow id="Flow_1lzakqy" sourceRef="Event_0kliu8k" targetRef="Activity_10hrhld" />
    <bpmn:messageFlow id="Flow_05s5jnz" sourceRef="Event_1q2186s" targetRef="Activity_10kj5pt" />
  </bpmn:collaboration>
  <bpmn:process id="Process_0nobsla" isExecutable="true">
    <bpmn:laneSet id="LaneSet_0ltwn3o">
      <bpmn:lane id="Lane_17v07yu" name="Ручная/системная валидация данных об юридических лицах">
        <bpmn:flowNodeRef>Activity_0lxx5kj</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>Activity_0kt9sjd</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>Activity_15ugsic</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>Gateway_06ku0z8</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>Gateway_0g0l19r</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>Event_0kzvu0i</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>Activity_0mxzoaq</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>Activity_10hrhld</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>Event_0vmxyqi</bpmn:flowNodeRef>
      </bpmn:lane>
    </bpmn:laneSet>
    <bpmn:exclusiveGateway id="Gateway_06ku0z8" name="Все данные корректные?" default="Flow_1rlsacx">
      <bpmn:incoming>Flow_0mysioa</bpmn:incoming>
      <bpmn:outgoing>Flow_1rlsacx</bpmn:outgoing>
      <bpmn:outgoing>Flow_179nx37</bpmn:outgoing>
    </bpmn:exclusiveGateway>
    <bpmn:serviceTask id="Activity_0mxzoaq" name="Вызов обработки  решения">
      <bpmn:incoming>Flow_0h62n1q</bpmn:incoming>
      <bpmn:outgoing>Flow_12o8cj3</bpmn:outgoing>
    </bpmn:serviceTask>
    <bpmn:sequenceFlow id="Flow_1rlsacx" name="Да" sourceRef="Gateway_06ku0z8" targetRef="Activity_0kt9sjd" />
    <bpmn:sequenceFlow id="Flow_179nx37" name="Нет" sourceRef="Gateway_06ku0z8" targetRef="Activity_15ugsic" />
    <bpmn:task id="Activity_15ugsic" name="Отправка уведомления о необходимости внесения корректировок">
      <bpmn:incoming>Flow_179nx37</bpmn:incoming>
      <bpmn:outgoing>Flow_111mvso</bpmn:outgoing>
    </bpmn:task>
    <bpmn:task id="Activity_0kt9sjd" name="Отправка уведомления об успешной валидации">
      <bpmn:incoming>Flow_1rlsacx</bpmn:incoming>
      <bpmn:outgoing>Flow_0sni1rv</bpmn:outgoing>
    </bpmn:task>
    <bpmn:task id="Activity_0lxx5kj" name="Уведомление регулирующих органов о регистрации продавца">
      <bpmn:incoming>Flow_0sni1rv</bpmn:incoming>
      <bpmn:outgoing>Flow_1juis5p</bpmn:outgoing>
    </bpmn:task>
    <bpmn:endEvent id="Event_0kzvu0i">
      <bpmn:incoming>Flow_12o8cj3</bpmn:incoming>
    </bpmn:endEvent>
    <bpmn:boundaryEvent id="Event_0vmxyqi" attachedToRef="Activity_15ugsic">
      <bpmn:errorEventDefinition id="ErrorEventDefinition_0w24g8n" />
    </bpmn:boundaryEvent>
    <bpmn:sequenceFlow id="Flow_0h62n1q" sourceRef="Gateway_0g0l19r" targetRef="Activity_0mxzoaq" />
    <bpmn:sequenceFlow id="Flow_0mysioa" sourceRef="Activity_10hrhld" targetRef="Gateway_06ku0z8" />
    <bpmn:sequenceFlow id="Flow_0sni1rv" sourceRef="Activity_0kt9sjd" targetRef="Activity_0lxx5kj" />
    <bpmn:sequenceFlow id="Flow_111mvso" sourceRef="Activity_15ugsic" targetRef="Gateway_0g0l19r" />
    <bpmn:sequenceFlow id="Flow_12o8cj3" sourceRef="Activity_0mxzoaq" targetRef="Event_0kzvu0i" />
    <bpmn:sequenceFlow id="Flow_1juis5p" sourceRef="Activity_0lxx5kj" targetRef="Gateway_0g0l19r" />
    <bpmn:exclusiveGateway id="Gateway_0g0l19r">
      <bpmn:incoming>Flow_1juis5p</bpmn:incoming>
      <bpmn:incoming>Flow_111mvso</bpmn:incoming>
      <bpmn:outgoing>Flow_0h62n1q</bpmn:outgoing>
    </bpmn:exclusiveGateway>
    <bpmn:receiveTask id="Activity_10hrhld" name="Валидация по алгоритмам">
      <bpmn:outgoing>Flow_0mysioa</bpmn:outgoing>
    </bpmn:receiveTask>
  </bpmn:process>
  <bpmn:process id="Process_16pgmnr" isExecutable="false">
    <bpmn:laneSet id="LaneSet_0nahwox" />
    <bpmn:startEvent id="Event_0s5ye08">
      <bpmn:outgoing>Flow_0cuai7h</bpmn:outgoing>
    </bpmn:startEvent>
    <bpmn:intermediateCatchEvent id="Event_0ofhzz4">
      <bpmn:outgoing>Flow_1m8pdbw</bpmn:outgoing>
      <bpmn:messageEventDefinition id="MessageEventDefinition_0xygh2p" />
    </bpmn:intermediateCatchEvent>
    <bpmn:userTask id="Activity_1t64aev" name="Заполнение данных об организации">
      <bpmn:extensionElements>
        <zeebe:userTask />
      </bpmn:extensionElements>
      <bpmn:incoming>Flow_0d0lxnm</bpmn:incoming>
      <bpmn:incoming>Flow_16wnyqt</bpmn:incoming>
      <bpmn:outgoing>Flow_186ma3t</bpmn:outgoing>
      <bpmn:outgoing>Flow_1a488om</bpmn:outgoing>
    </bpmn:userTask>
    <bpmn:intermediateCatchEvent id="Event_1j3n1x7" name="Ожидание проверки">
      <bpmn:incoming>Flow_186ma3t</bpmn:incoming>
      <bpmn:timerEventDefinition id="TimerEventDefinition_1uilw54" />
    </bpmn:intermediateCatchEvent>
    <bpmn:userTask id="Activity_09in0qg" name="Модерация карточек товара">
      <bpmn:extensionElements>
        <zeebe:userTask />
      </bpmn:extensionElements>
      <bpmn:incoming>Flow_0zbq939</bpmn:incoming>
      <bpmn:incoming>Flow_1oot0h2</bpmn:incoming>
      <bpmn:outgoing>Flow_0xpgofj</bpmn:outgoing>
      <bpmn:multiInstanceLoopCharacteristics />
    </bpmn:userTask>
    <bpmn:intermediateThrowEvent id="Event_1hny8oy">
      <bpmn:incoming>Flow_0buu6d2</bpmn:incoming>
      <bpmn:messageEventDefinition id="MessageEventDefinition_0v7f8ul" />
    </bpmn:intermediateThrowEvent>
    <bpmn:intermediateThrowEvent id="Event_0kliu8k">
      <bpmn:incoming>Flow_1a488om</bpmn:incoming>
      <bpmn:messageEventDefinition id="MessageEventDefinition_09ld9lr" />
    </bpmn:intermediateThrowEvent>
    <bpmn:adHocSubProcess id="Activity_173bgvs" name="Обработка результата" default="Flow_0zbq939">
      <bpmn:incoming>Flow_1m8pdbw</bpmn:incoming>
      <bpmn:outgoing>Flow_16wnyqt</bpmn:outgoing>
      <bpmn:outgoing>Flow_0zbq939</bpmn:outgoing>
      <bpmn:subProcess id="Activity_16n8xwv" name="Обработка результата валидации">
        <bpmn:exclusiveGateway id="Gateway_14ih982" name="Валидация пройдена?">
          <bpmn:incoming>Flow_0styw8q</bpmn:incoming>
          <bpmn:outgoing>Flow_0abcozy</bpmn:outgoing>
          <bpmn:outgoing>Flow_1fjj0bj</bpmn:outgoing>
        </bpmn:exclusiveGateway>
        <bpmn:sequenceFlow id="Flow_0abcozy" name="Да" sourceRef="Gateway_14ih982" targetRef="Activity_06ikhdi" />
        <bpmn:sequenceFlow id="Flow_1fjj0bj" name="Нет" sourceRef="Gateway_14ih982" targetRef="Activity_107h6qy" />
        <bpmn:task id="Activity_107h6qy" name="Повторное заполнение данных">
          <bpmn:incoming>Flow_1fjj0bj</bpmn:incoming>
          <bpmn:outgoing>Flow_1aidz0j</bpmn:outgoing>
        </bpmn:task>
        <bpmn:intermediateCatchEvent id="Event_05kr3zm" name="Получение уведомления">
          <bpmn:outgoing>Flow_0styw8q</bpmn:outgoing>
          <bpmn:messageEventDefinition id="MessageEventDefinition_0uokh1k" />
        </bpmn:intermediateCatchEvent>
        <bpmn:task id="Activity_1wor3u1" name="Продолжение заполнение информации">
          <bpmn:incoming>Flow_0g3gl87</bpmn:incoming>
        </bpmn:task>
        <bpmn:task id="Activity_06ikhdi" name="Прохождение онбординга со службой поддержки">
          <bpmn:incoming>Flow_0abcozy</bpmn:incoming>
          <bpmn:outgoing>Flow_0g3gl87</bpmn:outgoing>
        </bpmn:task>
        <bpmn:intermediateCatchEvent id="Event_0l8tmyj">
          <bpmn:incoming>Flow_1aidz0j</bpmn:incoming>
          <bpmn:timerEventDefinition id="TimerEventDefinition_1wy3xgp" />
        </bpmn:intermediateCatchEvent>
        <bpmn:sequenceFlow id="Flow_0g3gl87" sourceRef="Activity_06ikhdi" targetRef="Activity_1wor3u1" />
        <bpmn:sequenceFlow id="Flow_0styw8q" sourceRef="Event_05kr3zm" targetRef="Gateway_14ih982" />
        <bpmn:sequenceFlow id="Flow_1aidz0j" sourceRef="Activity_107h6qy" targetRef="Event_0l8tmyj" />
      </bpmn:subProcess>
    </bpmn:adHocSubProcess>
    <bpmn:subProcess id="Activity_12in93i" name="Вход на площадку">
      <bpmn:incoming>Flow_11nd2xc</bpmn:incoming>
      <bpmn:outgoing>Flow_0d0lxnm</bpmn:outgoing>
      <bpmn:subProcess id="Activity_1pxf3h8" name="Алгоритм входа">
        <bpmn:startEvent id="Event_0xfzt33" />
      </bpmn:subProcess>
    </bpmn:subProcess>
    <bpmn:subProcess id="Activity_085heoa" name="Регистрация">
      <bpmn:incoming>Flow_0cuai7h</bpmn:incoming>
      <bpmn:outgoing>Flow_11nd2xc</bpmn:outgoing>
      <bpmn:subProcess id="Activity_05krltr" name="Регистрация нового пользователя">
        <bpmn:startEvent id="Event_1x19mpq" />
      </bpmn:subProcess>
    </bpmn:subProcess>
    <bpmn:subProcess id="Activity_0sh56e5" name="Управление заказами">
      <bpmn:incoming>Flow_125vztl</bpmn:incoming>
      <bpmn:outgoing>Flow_0buu6d2</bpmn:outgoing>
      <bpmn:outgoing>Flow_1sx14xm</bpmn:outgoing>
    </bpmn:subProcess>
    <bpmn:subProcess id="Activity_1dqrsjt" name="Управление складом и логистикой">
      <bpmn:incoming>Flow_0xpgofj</bpmn:incoming>
      <bpmn:outgoing>Flow_125vztl</bpmn:outgoing>
    </bpmn:subProcess>
    <bpmn:sequenceFlow id="Flow_0cuai7h" sourceRef="Event_0s5ye08" targetRef="Activity_085heoa" />
    <bpmn:sequenceFlow id="Flow_1m8pdbw" sourceRef="Event_0ofhzz4" targetRef="Activity_173bgvs" />
    <bpmn:sequenceFlow id="Flow_0d0lxnm" sourceRef="Activity_12in93i" targetRef="Activity_1t64aev" />
    <bpmn:sequenceFlow id="Flow_16wnyqt" sourceRef="Activity_173bgvs" targetRef="Activity_1t64aev">
      <bpmn:conditionExpression xsi:type="bpmn:tFormalExpression" />
    </bpmn:sequenceFlow>
    <bpmn:sequenceFlow id="Flow_186ma3t" sourceRef="Activity_1t64aev" targetRef="Event_1j3n1x7" />
    <bpmn:sequenceFlow id="Flow_1a488om" sourceRef="Activity_1t64aev" targetRef="Event_0kliu8k" />
    <bpmn:sequenceFlow id="Flow_0zbq939" sourceRef="Activity_173bgvs" targetRef="Activity_09in0qg" />
    <bpmn:sequenceFlow id="Flow_0xpgofj" sourceRef="Activity_09in0qg" targetRef="Activity_1dqrsjt" />
    <bpmn:sequenceFlow id="Flow_0buu6d2" sourceRef="Activity_0sh56e5" targetRef="Event_1hny8oy" />
    <bpmn:sequenceFlow id="Flow_11nd2xc" sourceRef="Activity_085heoa" targetRef="Activity_12in93i" />
    <bpmn:sequenceFlow id="Flow_125vztl" sourceRef="Activity_1dqrsjt" targetRef="Activity_0sh56e5" />
    <bpmn:sequenceFlow id="Flow_1sx14xm" sourceRef="Activity_0sh56e5" targetRef="Gateway_0jvg3sk" />
    <bpmn:sequenceFlow id="Flow_09rnle1" sourceRef="Gateway_0jvg3sk" targetRef="Activity_0etne9v" />
    <bpmn:sequenceFlow id="Flow_14mkubg" sourceRef="Gateway_0jvg3sk" targetRef="Activity_10kj5pt" />
    <bpmn:sequenceFlow id="Flow_13vnr52" sourceRef="Activity_10kj5pt" targetRef="Gateway_0zyycib" />
    <bpmn:sequenceFlow id="Flow_1v4zxuy" sourceRef="Activity_0etne9v" targetRef="Gateway_0zyycib" />
    <bpmn:parallelGateway id="Gateway_0jvg3sk" name="Аналитика и мониторинг отзывов и общей статистики заказов">
      <bpmn:incoming>Flow_1sx14xm</bpmn:incoming>
      <bpmn:outgoing>Flow_09rnle1</bpmn:outgoing>
      <bpmn:outgoing>Flow_14mkubg</bpmn:outgoing>
    </bpmn:parallelGateway>
    <bpmn:eventBasedGateway id="Gateway_0zyycib">
      <bpmn:incoming>Flow_13vnr52</bpmn:incoming>
      <bpmn:incoming>Flow_1v4zxuy</bpmn:incoming>
      <bpmn:outgoing>Flow_107n7lu</bpmn:outgoing>
    </bpmn:eventBasedGateway>
    <bpmn:task id="Activity_0etne9v" name="Аналитика заказов">
      <bpmn:incoming>Flow_09rnle1</bpmn:incoming>
      <bpmn:outgoing>Flow_1v4zxuy</bpmn:outgoing>
    </bpmn:task>
    <bpmn:task id="Activity_10kj5pt" name="Обработка обратной связи покупателей">
      <bpmn:incoming>Flow_14mkubg</bpmn:incoming>
      <bpmn:outgoing>Flow_13vnr52</bpmn:outgoing>
    </bpmn:task>
    <bpmn:sequenceFlow id="Flow_107n7lu" sourceRef="Gateway_0zyycib" targetRef="Activity_0ly5sz2" />
    <bpmn:receiveTask id="Activity_0ly5sz2" name="Принятие управленческих решений">
      <bpmn:incoming>Flow_107n7lu</bpmn:incoming>
      <bpmn:outgoing>Flow_1oot0h2</bpmn:outgoing>
      <bpmn:outgoing>Flow_1ku6m0l</bpmn:outgoing>
    </bpmn:receiveTask>
    <bpmn:sequenceFlow id="Flow_1oot0h2" sourceRef="Activity_0ly5sz2" targetRef="Activity_09in0qg" />
    <bpmn:endEvent id="Event_1rlgbok">
      <bpmn:incoming>Flow_1ku6m0l</bpmn:incoming>
    </bpmn:endEvent>
    <bpmn:sequenceFlow id="Flow_1ku6m0l" sourceRef="Activity_0ly5sz2" targetRef="Event_1rlgbok" />
  </bpmn:process>
  <bpmn:process id="Process_02w7yfx" isExecutable="false">
    <bpmn:laneSet id="LaneSet_1rlv1x2">
      <bpmn:lane id="Lane_07mhu6f" name="Онбординг пользователей">
        <bpmn:flowNodeRef>Activity_1acjau0</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>Event_1401316</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>Event_0z8j4eh</bpmn:flowNodeRef>
      </bpmn:lane>
      <bpmn:lane id="Lane_0ov8jw1" name="Взаимодействие с пользователями">
        <bpmn:flowNodeRef>Activity_1qffesm</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>Event_0zfpg3s</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>Event_1d6s4bx</bpmn:flowNodeRef>
      </bpmn:lane>
    </bpmn:laneSet>
    <bpmn:receiveTask id="Activity_1acjau0" name="Онбординг новых участников">
      <bpmn:incoming>Flow_10dfq0w</bpmn:incoming>
      <bpmn:outgoing>Flow_0t9mqaf</bpmn:outgoing>
    </bpmn:receiveTask>
    <bpmn:manualTask id="Activity_1qffesm" name="Поддержка пользователей платформы">
      <bpmn:incoming>Flow_0rknvte</bpmn:incoming>
      <bpmn:outgoing>Flow_1x2c6vx</bpmn:outgoing>
    </bpmn:manualTask>
    <bpmn:endEvent id="Event_0z8j4eh">
      <bpmn:incoming>Flow_0t9mqaf</bpmn:incoming>
      <bpmn:messageEventDefinition id="MessageEventDefinition_0pr0rk5" />
    </bpmn:endEvent>
    <bpmn:intermediateCatchEvent id="Event_0zfpg3s">
      <bpmn:outgoing>Flow_0rknvte</bpmn:outgoing>
      <bpmn:messageEventDefinition id="MessageEventDefinition_0jsd5fs" />
    </bpmn:intermediateCatchEvent>
    <bpmn:intermediateCatchEvent id="Event_1401316">
      <bpmn:outgoing>Flow_10dfq0w</bpmn:outgoing>
      <bpmn:messageEventDefinition id="MessageEventDefinition_1j51xj1" />
    </bpmn:intermediateCatchEvent>
    <bpmn:intermediateThrowEvent id="Event_1d6s4bx">
      <bpmn:incoming>Flow_1x2c6vx</bpmn:incoming>
      <bpmn:messageEventDefinition id="MessageEventDefinition_1k2u5f7" />
    </bpmn:intermediateThrowEvent>
    <bpmn:sequenceFlow id="Flow_0rknvte" sourceRef="Event_0zfpg3s" targetRef="Activity_1qffesm" />
    <bpmn:sequenceFlow id="Flow_0t9mqaf" sourceRef="Activity_1acjau0" targetRef="Event_0z8j4eh" />
    <bpmn:sequenceFlow id="Flow_10dfq0w" sourceRef="Event_1401316" targetRef="Activity_1acjau0" />
    <bpmn:sequenceFlow id="Flow_1x2c6vx" sourceRef="Activity_1qffesm" targetRef="Event_1d6s4bx" />
  </bpmn:process>
  <bpmn:process id="Process_1chqziz" isExecutable="false">
    <bpmn:intermediateThrowEvent id="Event_1drxvjr">
      <bpmn:incoming>Flow_1cb7ywz</bpmn:incoming>
      <bpmn:messageEventDefinition id="MessageEventDefinition_13mvkxq" />
    </bpmn:intermediateThrowEvent>
    <bpmn:startEvent id="Event_0a0py18">
      <bpmn:outgoing>Flow_0vjw1em</bpmn:outgoing>
    </bpmn:startEvent>
    <bpmn:userTask id="Activity_0r8icqb" name="Оплата заказа">
      <bpmn:extensionElements>
        <zeebe:userTask />
      </bpmn:extensionElements>
      <bpmn:incoming>Flow_0c05wcg</bpmn:incoming>
      <bpmn:outgoing>Flow_0ev0etz</bpmn:outgoing>
      <bpmn:outgoing>Flow_1cb7ywz</bpmn:outgoing>
    </bpmn:userTask>
    <bpmn:userTask id="Activity_04njc5c" name="Оформление заказа">
      <bpmn:extensionElements>
        <zeebe:userTask />
      </bpmn:extensionElements>
      <bpmn:incoming>Flow_11qfgp6</bpmn:incoming>
      <bpmn:outgoing>Flow_0c05wcg</bpmn:outgoing>
      <bpmn:outgoing>Flow_0ki5htx</bpmn:outgoing>
      <bpmn:multiInstanceLoopCharacteristics />
    </bpmn:userTask>
    <bpmn:userTask id="Activity_0q2yqgl" name="Оформление доставки">
      <bpmn:extensionElements>
        <zeebe:userTask />
      </bpmn:extensionElements>
      <bpmn:incoming>Flow_0ev0etz</bpmn:incoming>
      <bpmn:outgoing>Flow_0s49uez</bpmn:outgoing>
    </bpmn:userTask>
    <bpmn:userTask id="Activity_1t9yx9l" name="Получение товара">
      <bpmn:extensionElements>
        <zeebe:userTask />
      </bpmn:extensionElements>
      <bpmn:incoming>Flow_0s49uez</bpmn:incoming>
      <bpmn:outgoing>Flow_1pjq26r</bpmn:outgoing>
    </bpmn:userTask>
    <bpmn:userTask id="Activity_03c5f87" name="Написание отзыва">
      <bpmn:extensionElements>
        <zeebe:userTask />
      </bpmn:extensionElements>
      <bpmn:incoming>Flow_1pjq26r</bpmn:incoming>
      <bpmn:outgoing>Flow_1x1nkem</bpmn:outgoing>
      <bpmn:outgoing>Flow_159bqla</bpmn:outgoing>
    </bpmn:userTask>
    <bpmn:endEvent id="Event_0egoe0r">
      <bpmn:incoming>Flow_1x1nkem</bpmn:incoming>
    </bpmn:endEvent>
    <bpmn:subProcess id="Activity_1ky8bie" name="Регистрация">
      <bpmn:incoming>Flow_0vjw1em</bpmn:incoming>
      <bpmn:outgoing>Flow_1vh8i3b</bpmn:outgoing>
      <bpmn:subProcess id="Activity_0g61bnv" name="Регистрация нового пользователя">
        <bpmn:startEvent id="Event_1dgz6li" />
      </bpmn:subProcess>
    </bpmn:subProcess>
    <bpmn:subProcess id="Activity_1chgznv" name="Вход на площадку">
      <bpmn:incoming>Flow_1vh8i3b</bpmn:incoming>
      <bpmn:outgoing>Flow_11qfgp6</bpmn:outgoing>
      <bpmn:subProcess id="Activity_0477fpi" name="Алгоритм входа">
        <bpmn:startEvent id="Event_12vi1la" />
      </bpmn:subProcess>
    </bpmn:subProcess>
    <bpmn:sequenceFlow id="Flow_0ki5htx" sourceRef="Activity_04njc5c" targetRef="Event_134enyd" />
    <bpmn:sequenceFlow id="Flow_1cb7ywz" sourceRef="Activity_0r8icqb" targetRef="Event_1drxvjr" />
    <bpmn:sequenceFlow id="Flow_0vjw1em" sourceRef="Event_0a0py18" targetRef="Activity_1ky8bie" />
    <bpmn:sequenceFlow id="Flow_0c05wcg" sourceRef="Activity_04njc5c" targetRef="Activity_0r8icqb" />
    <bpmn:sequenceFlow id="Flow_0ev0etz" sourceRef="Activity_0r8icqb" targetRef="Activity_0q2yqgl" />
    <bpmn:sequenceFlow id="Flow_11qfgp6" sourceRef="Activity_1chgznv" targetRef="Activity_04njc5c" />
    <bpmn:sequenceFlow id="Flow_0s49uez" sourceRef="Activity_0q2yqgl" targetRef="Activity_1t9yx9l" />
    <bpmn:sequenceFlow id="Flow_1pjq26r" sourceRef="Activity_1t9yx9l" targetRef="Activity_03c5f87" />
    <bpmn:sequenceFlow id="Flow_1x1nkem" sourceRef="Activity_03c5f87" targetRef="Event_0egoe0r" />
    <bpmn:sequenceFlow id="Flow_1vh8i3b" sourceRef="Activity_1ky8bie" targetRef="Activity_1chgznv" />
    <bpmn:intermediateThrowEvent id="Event_134enyd">
      <bpmn:incoming>Flow_0ki5htx</bpmn:incoming>
      <bpmn:messageEventDefinition id="MessageEventDefinition_0ze9h2m" />
    </bpmn:intermediateThrowEvent>
    <bpmn:intermediateThrowEvent id="Event_1q2186s">
      <bpmn:incoming>Flow_159bqla</bpmn:incoming>
      <bpmn:messageEventDefinition id="MessageEventDefinition_11arp2s" />
    </bpmn:intermediateThrowEvent>
    <bpmn:sequenceFlow id="Flow_159bqla" sourceRef="Activity_03c5f87" targetRef="Event_1q2186s" />
  </bpmn:process>
  <bpmndi:BPMNDiagram id="BPMNDiagram_1">
    <bpmndi:BPMNPlane id="BPMNPlane_1" bpmnElement="Collaboration_1xdywkt">
      <bpmndi:BPMNShape id="Participant_0c5b1ia_di" bpmnElement="Participant_0c5b1ia" isHorizontal="true">
        <dc:Bounds x="130" y="330" width="2710" height="260" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Lane_17v07yu_di" bpmnElement="Lane_17v07yu" isHorizontal="true">
        <dc:Bounds x="160" y="330" width="2680" height="260" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Gateway_06ku0z8_di" bpmnElement="Gateway_06ku0z8" isMarkerVisible="true">
        <dc:Bounds x="705" y="425" width="50" height="50" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="657" y="406" width="66" height="27" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_1pcxmxy_di" bpmnElement="Activity_0mxzoaq">
        <dc:Bounds x="1140" y="410" width="100" height="80" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_15ugsic_di" bpmnElement="Activity_15ugsic">
        <dc:Bounds x="790" y="470" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_0kt9sjd_di" bpmnElement="Activity_0kt9sjd">
        <dc:Bounds x="790" y="350" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_0lxx5kj_di" bpmnElement="Activity_0lxx5kj">
        <dc:Bounds x="930" y="350" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_0kzvu0i_di" bpmnElement="Event_0kzvu0i">
        <dc:Bounds x="1272" y="432" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Gateway_0g0l19r_di" bpmnElement="Gateway_0g0l19r" isMarkerVisible="true">
        <dc:Bounds x="1045" y="425" width="50" height="50" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_1cvixgp_di" bpmnElement="Activity_10hrhld">
        <dc:Bounds x="550" y="410" width="100" height="80" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_0vmxyqi_di" bpmnElement="Event_0vmxyqi">
        <dc:Bounds x="872" y="532" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNEdge id="Flow_1rlsacx_di" bpmnElement="Flow_1rlsacx">
        <di:waypoint x="730" y="425" />
        <di:waypoint x="730" y="390" />
        <di:waypoint x="790" y="390" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="743" y="372" width="13" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_179nx37_di" bpmnElement="Flow_179nx37">
        <di:waypoint x="730" y="475" />
        <di:waypoint x="730" y="510" />
        <di:waypoint x="790" y="510" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="740" y="488" width="20" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0h62n1q_di" bpmnElement="Flow_0h62n1q">
        <di:waypoint x="1095" y="450" />
        <di:waypoint x="1140" y="450" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0mysioa_di" bpmnElement="Flow_0mysioa">
        <di:waypoint x="650" y="450" />
        <di:waypoint x="705" y="450" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0sni1rv_di" bpmnElement="Flow_0sni1rv">
        <di:waypoint x="890" y="390" />
        <di:waypoint x="930" y="390" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_111mvso_di" bpmnElement="Flow_111mvso">
        <di:waypoint x="890" y="510" />
        <di:waypoint x="1070" y="510" />
        <di:waypoint x="1070" y="475" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_12o8cj3_di" bpmnElement="Flow_12o8cj3">
        <di:waypoint x="1240" y="450" />
        <di:waypoint x="1272" y="450" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1juis5p_di" bpmnElement="Flow_1juis5p">
        <di:waypoint x="1030" y="390" />
        <di:waypoint x="1070" y="390" />
        <di:waypoint x="1070" y="425" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNShape id="Participant_0gsw9ds_di" bpmnElement="Participant_0gsw9ds" isHorizontal="true">
        <dc:Bounds x="130" y="590" width="2710" height="320" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_0s5ye08_di" bpmnElement="Event_0s5ye08">
        <dc:Bounds x="192" y="752" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_0ofhzz4_di" bpmnElement="Event_0ofhzz4">
        <dc:Bounds x="1162" y="752" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_1vhkpkn_di" bpmnElement="Activity_1t64aev">
        <dc:Bounds x="540" y="730" width="100" height="80" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_1j3n1x7_di" bpmnElement="Event_1j3n1x7">
        <dc:Bounds x="712" y="752" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="704" y="795" width="53" height="27" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_19og5on_di" bpmnElement="Activity_09in0qg">
        <dc:Bounds x="1440" y="730" width="100" height="80" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_1hny8oy_di" bpmnElement="Event_1hny8oy">
        <dc:Bounds x="1792" y="852" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_0kliu8k_di" bpmnElement="Event_0kliu8k">
        <dc:Bounds x="572" y="632" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_173bgvs_di" bpmnElement="Activity_173bgvs">
        <dc:Bounds x="1280" y="730" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_12in93i_di" bpmnElement="Activity_12in93i">
        <dc:Bounds x="410" y="730" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_085heoa_di" bpmnElement="Activity_085heoa">
        <dc:Bounds x="270" y="730" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_0e82emp_di" bpmnElement="Activity_0sh56e5">
        <dc:Bounds x="1750" y="730" width="100" height="80" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_1dqrsjt_di" bpmnElement="Activity_1dqrsjt">
        <dc:Bounds x="1600" y="730" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Gateway_01r3n6u_di" bpmnElement="Gateway_0jvg3sk">
        <dc:Bounds x="1905" y="745" width="50" height="50" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="1967" y="760" width="88" height="66" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Gateway_0zyycib_di" bpmnElement="Gateway_0zyycib">
        <dc:Bounds x="2505" y="745" width="50" height="50" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_0etne9v_di" bpmnElement="Activity_0etne9v">
        <dc:Bounds x="2320" y="670" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_10kj5pt_di" bpmnElement="Activity_10kj5pt">
        <dc:Bounds x="2320" y="800" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_0ly5sz2_di" bpmnElement="Activity_0ly5sz2">
        <dc:Bounds x="2620" y="730" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_1rlgbok_di" bpmnElement="Event_1rlgbok">
        <dc:Bounds x="2772" y="752" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNEdge id="Flow_0cuai7h_di" bpmnElement="Flow_0cuai7h">
        <di:waypoint x="228" y="770" />
        <di:waypoint x="270" y="770" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1m8pdbw_di" bpmnElement="Flow_1m8pdbw">
        <di:waypoint x="1198" y="770" />
        <di:waypoint x="1280" y="770" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0d0lxnm_di" bpmnElement="Flow_0d0lxnm">
        <di:waypoint x="510" y="770" />
        <di:waypoint x="540" y="770" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_16wnyqt_di" bpmnElement="Flow_16wnyqt">
        <di:waypoint x="1330" y="810" />
        <di:waypoint x="1330" y="860" />
        <di:waypoint x="590" y="860" />
        <di:waypoint x="590" y="810" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_186ma3t_di" bpmnElement="Flow_186ma3t">
        <di:waypoint x="640" y="770" />
        <di:waypoint x="712" y="770" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1a488om_di" bpmnElement="Flow_1a488om">
        <di:waypoint x="590" y="730" />
        <di:waypoint x="590" y="668" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0zbq939_di" bpmnElement="Flow_0zbq939">
        <di:waypoint x="1380" y="770" />
        <di:waypoint x="1440" y="770" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0xpgofj_di" bpmnElement="Flow_0xpgofj">
        <di:waypoint x="1540" y="770" />
        <di:waypoint x="1600" y="770" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0buu6d2_di" bpmnElement="Flow_0buu6d2">
        <di:waypoint x="1800" y="810" />
        <di:waypoint x="1800" y="831" />
        <di:waypoint x="1810" y="831" />
        <di:waypoint x="1810" y="852" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_11nd2xc_di" bpmnElement="Flow_11nd2xc">
        <di:waypoint x="370" y="770" />
        <di:waypoint x="410" y="770" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_125vztl_di" bpmnElement="Flow_125vztl">
        <di:waypoint x="1700" y="770" />
        <di:waypoint x="1750" y="770" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1sx14xm_di" bpmnElement="Flow_1sx14xm">
        <di:waypoint x="1850" y="770" />
        <di:waypoint x="1905" y="770" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_09rnle1_di" bpmnElement="Flow_09rnle1">
        <di:waypoint x="1930" y="745" />
        <di:waypoint x="1930" y="710" />
        <di:waypoint x="2320" y="710" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_14mkubg_di" bpmnElement="Flow_14mkubg">
        <di:waypoint x="1930" y="795" />
        <di:waypoint x="1930" y="840" />
        <di:waypoint x="2320" y="840" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_13vnr52_di" bpmnElement="Flow_13vnr52">
        <di:waypoint x="2420" y="840" />
        <di:waypoint x="2530" y="840" />
        <di:waypoint x="2530" y="795" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1v4zxuy_di" bpmnElement="Flow_1v4zxuy">
        <di:waypoint x="2420" y="710" />
        <di:waypoint x="2530" y="710" />
        <di:waypoint x="2530" y="745" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_107n7lu_di" bpmnElement="Flow_107n7lu">
        <di:waypoint x="2555" y="770" />
        <di:waypoint x="2620" y="770" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1oot0h2_di" bpmnElement="Flow_1oot0h2">
        <di:waypoint x="2670" y="810" />
        <di:waypoint x="2670" y="900" />
        <di:waypoint x="1490" y="900" />
        <di:waypoint x="1490" y="810" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1ku6m0l_di" bpmnElement="Flow_1ku6m0l">
        <di:waypoint x="2720" y="770" />
        <di:waypoint x="2772" y="770" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNShape id="Participant_15ffk30_di" bpmnElement="Participant_15ffk30" isHorizontal="true">
        <dc:Bounds x="130" y="80" width="2710" height="250" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Lane_0ov8jw1_di" bpmnElement="Lane_0ov8jw1" isHorizontal="true">
        <dc:Bounds x="160" y="205" width="2680" height="125" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Lane_07mhu6f_di" bpmnElement="Lane_07mhu6f" isHorizontal="true">
        <dc:Bounds x="160" y="80" width="2680" height="125" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_0ba8gnk_di" bpmnElement="Activity_1acjau0">
        <dc:Bounds x="1310" y="100" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_1qffesm_di" bpmnElement="Activity_1qffesm">
        <dc:Bounds x="1710" y="230" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_1snw7mm_di" bpmnElement="Event_0z8j4eh">
        <dc:Bounds x="1492" y="122" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_0nwtp2l" bpmnElement="Event_0zfpg3s">
        <dc:Bounds x="1632" y="252" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_1401316_di" bpmnElement="Event_1401316">
        <dc:Bounds x="1172" y="122" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_1d6s4bx_di" bpmnElement="Event_1d6s4bx">
        <dc:Bounds x="1852" y="252" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNEdge id="Flow_0rknvte_di" bpmnElement="Flow_0rknvte">
        <di:waypoint x="1668" y="270" />
        <di:waypoint x="1710" y="270" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0t9mqaf_di" bpmnElement="Flow_0t9mqaf">
        <di:waypoint x="1410" y="140" />
        <di:waypoint x="1492" y="140" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_10dfq0w_di" bpmnElement="Flow_10dfq0w">
        <di:waypoint x="1208" y="140" />
        <di:waypoint x="1310" y="140" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1x2c6vx_di" bpmnElement="Flow_1x2c6vx">
        <di:waypoint x="1810" y="270" />
        <di:waypoint x="1852" y="270" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNShape id="BPMNShape_0gwpuyb" bpmnElement="Participant_0nurj9e" isHorizontal="true">
        <dc:Bounds x="130" y="970" width="2710" height="220" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_1drxvjr_di" bpmnElement="Event_1drxvjr">
        <dc:Bounds x="1932" y="1002" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_1efykbc" bpmnElement="Event_0a0py18">
        <dc:Bounds x="1392" y="1102" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_06hv7lx_di" bpmnElement="Activity_0r8icqb">
        <dc:Bounds x="1900" y="1080" width="100" height="80" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_175tiag_di" bpmnElement="Activity_04njc5c">
        <dc:Bounds x="1750" y="1080" width="100" height="80" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_0y52471_di" bpmnElement="Activity_0q2yqgl">
        <dc:Bounds x="2040" y="1080" width="100" height="80" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_0qe691j_di" bpmnElement="Activity_1t9yx9l">
        <dc:Bounds x="2180" y="1080" width="100" height="80" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_11hjwco_di" bpmnElement="Activity_03c5f87">
        <dc:Bounds x="2320" y="1080" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_0egoe0r_di" bpmnElement="Event_0egoe0r">
        <dc:Bounds x="2462" y="1102" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_0ri9cwx" bpmnElement="Activity_1ky8bie">
        <dc:Bounds x="1470" y="1080" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_1ql9jmy" bpmnElement="Activity_1chgznv">
        <dc:Bounds x="1610" y="1080" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_134enyd_di" bpmnElement="Event_134enyd">
        <dc:Bounds x="1782" y="992" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_18bkj2j" bpmnElement="Event_1q2186s">
        <dc:Bounds x="2352" y="1012" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNEdge id="Flow_0ki5htx_di" bpmnElement="Flow_0ki5htx">
        <di:waypoint x="1800" y="1080" />
        <di:waypoint x="1800" y="1028" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1cb7ywz_di" bpmnElement="Flow_1cb7ywz">
        <di:waypoint x="1950" y="1080" />
        <di:waypoint x="1950" y="1038" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_037uqc6" bpmnElement="Flow_0vjw1em">
        <di:waypoint x="1428" y="1120" />
        <di:waypoint x="1470" y="1120" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0c05wcg_di" bpmnElement="Flow_0c05wcg">
        <di:waypoint x="1850" y="1120" />
        <di:waypoint x="1900" y="1120" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0ev0etz_di" bpmnElement="Flow_0ev0etz">
        <di:waypoint x="2000" y="1120" />
        <di:waypoint x="2040" y="1120" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_11qfgp6_di" bpmnElement="Flow_11qfgp6">
        <di:waypoint x="1710" y="1120" />
        <di:waypoint x="1750" y="1120" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0s49uez_di" bpmnElement="Flow_0s49uez">
        <di:waypoint x="2140" y="1120" />
        <di:waypoint x="2180" y="1120" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1pjq26r_di" bpmnElement="Flow_1pjq26r">
        <di:waypoint x="2280" y="1120" />
        <di:waypoint x="2320" y="1120" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1x1nkem_di" bpmnElement="Flow_1x1nkem">
        <di:waypoint x="2420" y="1120" />
        <di:waypoint x="2462" y="1120" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_1sklhj7" bpmnElement="Flow_1vh8i3b">
        <di:waypoint x="1570" y="1120" />
        <di:waypoint x="1610" y="1120" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_159bqla_di" bpmnElement="Flow_159bqla">
        <di:waypoint x="2370" y="1080" />
        <di:waypoint x="2370" y="1048" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNShape id="Participant_1exnzih_di" bpmnElement="Participant_09tmyfa" isHorizontal="true">
        <dc:Bounds x="130" y="910" width="2710" height="60" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNEdge id="Flow_1jk56bq_di" bpmnElement="Flow_1jk56bq">
        <di:waypoint x="1180" y="490" />
        <di:waypoint x="1180" y="752" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1tz88ov_di" bpmnElement="Flow_1tz88ov">
        <di:waypoint x="1190" y="410" />
        <di:waypoint x="1190" y="158" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1c7h06p_di" bpmnElement="Flow_1c7h06p">
        <di:waypoint x="1810" y="888" />
        <di:waypoint x="1810" y="910" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0imcgnu_di" bpmnElement="Flow_0imcgnu">
        <di:waypoint x="1800" y="992" />
        <di:waypoint x="1800" y="810" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0jecaa1_di" bpmnElement="Flow_0jecaa1">
        <di:waypoint x="1950" y="1002" />
        <di:waypoint x="1950" y="970" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1lzakqy_di" bpmnElement="Flow_1lzakqy">
        <di:waypoint x="590" y="632" />
        <di:waypoint x="590" y="490" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_05s5jnz_di" bpmnElement="Flow_05s5jnz">
        <di:waypoint x="2370" y="1012" />
        <di:waypoint x="2370" y="880" />
      </bpmndi:BPMNEdge>
    </bpmndi:BPMNPlane>
  </bpmndi:BPMNDiagram>
  <bpmndi:BPMNDiagram id="BPMNDiagram_1ypjyo3">
    <bpmndi:BPMNPlane id="BPMNPlane_03e2xva" bpmnElement="Activity_085heoa">
      <bpmndi:BPMNShape id="Activity_05krltr_di" bpmnElement="Activity_05krltr" isExpanded="true">
        <dc:Bounds x="160" y="130" width="350" height="200" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_1x19mpq_di" bpmnElement="Event_1x19mpq">
        <dc:Bounds x="200" y="212" width="36" height="36" />
      </bpmndi:BPMNShape>
    </bpmndi:BPMNPlane>
  </bpmndi:BPMNDiagram>
  <bpmndi:BPMNDiagram id="BPMNDiagram_0on8soj">
    <bpmndi:BPMNPlane id="BPMNPlane_011o2r7" bpmnElement="Activity_12in93i">
      <bpmndi:BPMNShape id="Activity_1pxf3h8_di" bpmnElement="Activity_1pxf3h8" isExpanded="true">
        <dc:Bounds x="230" y="150" width="350" height="200" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_0xfzt33_di" bpmnElement="Event_0xfzt33">
        <dc:Bounds x="270" y="232" width="36" height="36" />
      </bpmndi:BPMNShape>
    </bpmndi:BPMNPlane>
  </bpmndi:BPMNDiagram>
  <bpmndi:BPMNDiagram id="BPMNDiagram_0zcaefl">
    <bpmndi:BPMNPlane id="BPMNPlane_0hh3108" bpmnElement="Activity_173bgvs">
      <bpmndi:BPMNShape id="BPMNShape_0lxeel0" bpmnElement="Activity_16n8xwv" isExpanded="true">
        <dc:Bounds x="280" y="160" width="490" height="260" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_04ue2k4" bpmnElement="Gateway_14ih982" isMarkerVisible="true">
        <dc:Bounds x="405" y="275" width="50" height="50" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="361" y="256" width="57" height="27" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_1bb6seu" bpmnElement="Activity_107h6qy">
        <dc:Bounds x="510" y="320" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_0do5d0g" bpmnElement="Event_05kr3zm">
        <dc:Bounds x="312" y="282" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="297" y="325" width="67" height="27" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_1wor3u1_di" bpmnElement="Activity_1wor3u1">
        <dc:Bounds x="650" y="200" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_14cnu1h" bpmnElement="Activity_06ikhdi">
        <dc:Bounds x="510" y="200" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_0l8tmyj_di" bpmnElement="Event_0l8tmyj">
        <dc:Bounds x="682" y="342" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNEdge id="BPMNEdge_0ov51p1" bpmnElement="Flow_0abcozy">
        <di:waypoint x="430" y="275" />
        <di:waypoint x="430" y="240" />
        <di:waypoint x="510" y="240" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="463" y="223" width="13" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_1xptsor" bpmnElement="Flow_1fjj0bj">
        <di:waypoint x="430" y="325" />
        <di:waypoint x="430" y="360" />
        <di:waypoint x="510" y="360" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="454" y="343" width="20" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0g3gl87_di" bpmnElement="Flow_0g3gl87">
        <di:waypoint x="610" y="240" />
        <di:waypoint x="650" y="240" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_0haqdge" bpmnElement="Flow_0styw8q">
        <di:waypoint x="348" y="300" />
        <di:waypoint x="405" y="300" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1aidz0j_di" bpmnElement="Flow_1aidz0j">
        <di:waypoint x="610" y="360" />
        <di:waypoint x="682" y="360" />
      </bpmndi:BPMNEdge>
    </bpmndi:BPMNPlane>
  </bpmndi:BPMNDiagram>
  <bpmndi:BPMNDiagram id="BPMNDiagram_0e30mb3">
    <bpmndi:BPMNPlane id="BPMNPlane_02spkwy" bpmnElement="Activity_0sh56e5" />
  </bpmndi:BPMNDiagram>
  <bpmndi:BPMNDiagram id="BPMNDiagram_0fkt55p">
    <bpmndi:BPMNPlane id="BPMNPlane_1dmuc2s" bpmnElement="Activity_1dqrsjt" />
  </bpmndi:BPMNDiagram>
  <bpmndi:BPMNDiagram id="BPMNDiagram_1cr8s6c">
    <bpmndi:BPMNPlane id="BPMNPlane_0vq3c77" bpmnElement="Activity_1ky8bie">
      <bpmndi:BPMNShape id="BPMNShape_1934lau" bpmnElement="Activity_0g61bnv" isExpanded="true">
        <dc:Bounds x="180" y="160" width="350" height="200" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_0js8mxv" bpmnElement="Event_1dgz6li">
        <dc:Bounds x="220" y="242" width="36" height="36" />
      </bpmndi:BPMNShape>
    </bpmndi:BPMNPlane>
  </bpmndi:BPMNDiagram>
  <bpmndi:BPMNDiagram id="BPMNDiagram_0lh1p7d">
    <bpmndi:BPMNPlane id="BPMNPlane_0t1r2ij" bpmnElement="Activity_1chgznv">
      <bpmndi:BPMNShape id="BPMNShape_0ec8wmi" bpmnElement="Activity_0477fpi" isExpanded="true">
        <dc:Bounds x="180" y="160" width="350" height="200" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_020vg6t" bpmnElement="Event_12vi1la">
        <dc:Bounds x="220" y="242" width="36" height="36" />
      </bpmndi:BPMNShape>
    </bpmndi:BPMNPlane>
  </bpmndi:BPMNDiagram>
</bpmn:definitions>

</details> ```

### Ключевые процессы компании

1. **Регистрация и onboarding продавцов**
   - Привлечение новых продавцов на платформу.
   - Верификация данных продавцов (юридические и контактные данные).
   - Обучение продавцов работе с платформой (инструкции, FAQ, поддержка).
2. **Управление товарами**
   - Добавление, редактирование и удаление карточек товаров.
   - Категоризация товаров для удобства поиска.
   - Модерация товаров перед публикацией.
3. **Управление заказами**
   - Обработка заказов от клиентов.
   - Контроль статусов заказов (новый, в обработке, доставлен, отменен).
   - Интеграция с системами доставки и оплаты.
4. **Взаимодействие с клиентами**
   - Поддержка клиентов через чат и тикеты.
   - Обработка отзывов и рейтингов.
   - Уведомления клиентов о статусе заказов.
5. **Управление складом и логистика**
   - Контроль остатков товаров на складе.
   - Организация доставки товаров клиентам.
   - Возвраты и обмены товаров.
6. **Финансовые операции**
   - Начисление выплат продавцам.
   - Учет комиссий платформы.
   - Формирование отчетов для бухгалтерии.
7. **Аналитика и отчетность**
   - Сбор данных о продажах, клиентах и продавцах.
   - Формирование отчетов для анализа эффективности платформы.
   - Предоставление аналитики продавцам (статистика по товарам, заказам, клиентам).
8. **Развитие платформы**
   - Добавление новых функций и улучшение существующих.
   - Поддержка и масштабирование инфраструктуры.
   - Маркетинг и продвижение платформы.

---

### Заинтересованные стороны проекта

#### Группа 1: **Основные пользователи**
1. **Продавцы**
   - **Интересы:** Упрощение процесса регистрации, удобное управление товарами и заказами, своевременные выплаты, поддержка клиентов.
   - **Каналы взаимодействия:**
     - Онлайн-чат и тикет-система для поддержки.
     - Вебинары и обучающие материалы.
     - Email-рассылки с обновлениями и новостями.
   - **Техники взаимодействия:**
     - Сбор обратной связи через опросы и интервью.
     - Проведение демонстраций новых функций.
2. **Клиенты**
   - **Интересы:** Удобный поиск товаров, быстрая доставка, качественная поддержка, возможность оставлять отзывы.
   - **Каналы взаимодействия:**
     - Встроенный чат на платформе.
     - Email-уведомления о статусе заказов.
     - Страница с FAQ и инструкциями.
   - **Техники взаимодействия:**
     - Анализ отзывов и рейтингов.
     - Проведение опросов для улучшения сервиса.

#### Группа 2: **Внешние стейкхолдеры**
1. **Партнеры по доставке**
   - **Интересы:** Интеграция с платформой, оптимизация процессов доставки, увеличение объема заказов.
   - **Каналы взаимодействия:**
     - API для интеграции с системами доставки.
     - Регулярные совещания и отчеты.
   - **Техники взаимодействия:**
     - Совместная разработка интеграционных решений.
     - Анализ данных о доставке для улучшения сервиса.
2. **Платежные системы**
   - **Интересы:** Обеспечение безопасных и быстрых транзакций, интеграция с платформой.
   - **Каналы взаимодействия:**
     - API для интеграции с платежными системами.
     - Техническая поддержка и документация.
   - **Техники взаимодействия:**
     - Тестирование платежных шлюзов.
     - Оптимизация процессов оплаты.
3. **Поставщики технологий**
   - **Интересы:** Предоставление качественных решений (хостинг, облачные сервисы, CRM и т.д.).
   - **Каналы взаимодействия:**
     - Техническая поддержка и консультации.
     - Контракты и SLA (Service Level Agreement).
   - **Техники взаимодействия:**
     - Мониторинг качества услуг.
     - Переговоры по улучшению условий сотрудничества.

#### Группа 3: **Внутренние стейкхолдеры**
1. **Администрация платформы**
   - **Интересы:** Контроль за качеством товаров и продавцов, обеспечение безопасности и стабильности платформы, сбор комиссий.
   - **Каналы взаимодействия:**
     - Внутренние системы управления (CRM, ERP).
     - Регулярные совещания и отчеты.
   - **Техники взаимодействия:**
     - Проведение workshops для обсуждения требований.
     - Сбор и анализ метрик для принятия решений.
2. **Разработчики**
   - **Интересы:** Создание удобного и функционального продукта, соблюдение сроков и бюджета.
   - **Каналы взаимодействия:**
     - Системы управления проектами (Jira, Trello).
     - Регулярные митинги и code reviews.
   - **Техники взаимодействия:**
     - Использование Agile-методологий (Scrum, Kanban).
     - Проведение ретроспектив для улучшения процессов.
3. **Маркетинговая команда**
   - **Интересы:** Привлечение новых продавцов и клиентов, повышение узнаваемости платформы.
   - **Каналы взаимодействия:**
     - Маркетинговые каналы (соцсети, email-рассылки).
     - Совещания с другими отделами.
   - **Техники взаимодействия:**
     - Анализ данных о поведении пользователей.
     - Проведение A/B-тестирований.
4. **Финансовый отдел**
   - **Интересы:** Контроль выплат продавцам, учет комиссий, формирование отчетов.
   - **Каналы взаимодействия:**
     - Финансовые системы (1С, SAP).
     - Регулярные отчеты и совещания.
   - **Техники взаимодействия:**
     - Анализ финансовых показателей.
     - Проведение аудитов.
5. **Отдел логистики**
   - **Интересы:** Оптимизация процессов доставки, контроль за остатками товаров.
   - **Каналы взаимодействия:**
     - Системы управления складом (WMS).
     - Совещания с разработчиками и продавцами.
   - **Техники взаимодействия:**
     - Анализ данных о доставке.
     - Оптимизация процессов через автоматизацию.
6. **Юридический отдел**
   - **Интересы:** Соблюдение законодательства, проверка данных продавцов.
   - **Каналы взаимодействия:**
     - Юридические системы и базы данных.
     - Совещания с администрацией и разработчиками.
   - **Техники взаимодействия:**
     - Проведение юридических экспертиз.
     - Обучение сотрудников по правовым вопросам.
7. **Аналитики**
   - **Интересы:** Сбор и анализ данных для улучшения платформы.
   - **Каналы взаимодействия:**
     - Системы аналитики (Google Analytics, Tableau).
     - Совещания с другими отделами.
   - **Техники взаимодействия:**
     - Анализ данных и формирование отчетов.
     - Проведение исследований пользовательского опыта.

### Группа 4: **Косвенные стейкхолдеры**
1. **Регуляторы и государственные органы**
   - **Интересы:** Соблюдение законодательства (налоговое, потребительское, защита данных).
   - **Каналы взаимодействия:**
     - Юридические консультации и отчеты.
     - Участие в проверках и аудитах.
   - **Техники взаимодействия:**
     - Соблюдение нормативных требований.
     - Обучение сотрудников по правовым вопросам.
2. **Конкуренты**
   - **Интересы:** Анализ рынка, выявление трендов, улучшение собственных предложений.
   - **Каналы взаимодействия:**
     - Мониторинг конкурентной среды.
     - Участие в отраслевых мероприятиях.
   - **Техники взаимодействия:**
     - Анализ конкурентных преимуществ.
     - Разработка стратегий для удержания лидерства.
3. **Местные сообщества**
   - **Интересы:** Создание рабочих мест, поддержка локальных продавцов, экологическая ответственность.
   - **Каналы взаимодействия:**
     - Участие в социальных и экологических инициативах.
     - Партнерство с локальными организациями.
   - **Техники взаимодействия:**
     - Проведение мероприятий для сообщества.
     - Публичные отчеты о социальной ответственности.
4. **Инвесторы**
   - **Интересы:** Рост стоимости компании, получение прибыли, прозрачность бизнеса.
   - **Каналы взаимодействия:**
     - Финансовые отчеты и презентации.
     - Регулярные встречи и обновления.
   - **Техники взаимодействия:**
     - Предоставление аналитики и прогнозов.
     - Участие в стратегическом планировании.
---

#### Взаимодействие с группами стейкхолдеров

##### Основные пользователи (Продавцы и Клиенты)
- **Каналы:** Онлайн-чат, email-рассылки, вебинары, FAQ.
- **Техники:** Обратная связь, опросы, демонстрации, анализ отзывов.

##### Внутренние стейкхолдеры (Администрация, Разработчики, Маркетинг, Финансы, Логистика, Юристы, Аналитики)
- **Каналы:** CRM, ERP, Jira, Trello, WMS, системы аналитики.
- **Техники:** Совещания, отчеты, workshops, Agile, A/B-тестирования, аудиты.

##### Внешние стейкхолдеры (Партнеры по доставке, Платежные системы, Поставщики технологий)
- **Каналы:** API, техническая поддержка, контракты, SLA.
- **Техники:** Интеграция, тестирование, мониторинг качества, переговоры.

##### Косвенные стейкхолдеры (Регуляторы, Конкуренты, Местные сообщества, Инвесторы)
- **Каналы:** Юридические консультации, мониторинг, социальные инициативы, финансовые отчеты.
- **Техники:** Соблюдение нормативов, анализ конкурентов, публичные отчеты, стратегическое планирование.


---

 

## Требования к функциональности
### Функциональные требования (требования стейкхолдеров) в формате User story:
|№ |Стейкхолдер |Функция системы |Функциональное требование |
|--|------------|----------------|--------------------------|
|1 |Продавец |Регистрация продавца  |Как продавец, я хочу зарегистрироваться на платформе, чтобы начать продавать товары.|                       |
|2 |Продавец |Размещение карточки товара   |Как продавец, я хочу добавлять карточки товаров, чтобы клиенты могли их видеть и покупать.|
|3 |Продавец |Управление остатками товаров |Как продавец, я хочу обновлять количество товаров на складе, чтобы избежать продажи отсутствующих товаров. |
|4 |Покупатель |Получение уведомлений о скидках |Как покупатель, я хочу своевременно получать уведомления о скидках на товары продавца, на которого я подписан, чтобы выгодно приобретать товары.|
|5 |Служба поддержки |Приоритизация тикетов |Как представитель службы поддержки, я хочу, чтобы система сортировала тикеты от пользователей по приоритету, чтобы сначала решать срочные вопросы.|
|6 |Администратор площадки |Валидация данных новых продавцов |Как администратор площадки, я хочу автоматизировать валидацию данных новых юр.лиц, чтобы сократить время на обработку и принятие решений.|
|7 |Продавец |Получение аналитики в реальном времени |Как продавец, я хочу видеть аналитику заказов в реальном времени, чтобы принимать правильные управленческие решения.|

### Функциональные требования (требования стейкхолдеров) в формате Use case:
#### UC 1 - Интеграция с системами доставки
| **Элемент**              | **Описание**                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| **Название**             | Интеграция с системами доставки                                             |
| **Актор**                | Логистический партнер                                                       |
| **Описание**             | Логистический партнер интегрирует свои системы с платформой для автоматической обработки заказов. |
| **Предусловие**          | Логистический партнер имеет API для интеграции.                              |
| **Основной поток**       | 1. Логистический партнер подключает API. <br> 2. Получает данные о заказах. |
| **Альтернативные потоки**| **Альтернативный поток 1:** API недоступен. <br> - Логистический партнер уведомляет администрацию платформы. <br> - Интеграция откладывается до устранения проблемы. <br> **Альтернативный поток 2:** Ошибка в данных заказа. <br> - Логистический партнер уведомляет продавца. <br> - Заказ приостанавливается до исправления данных. |
| **Постусловие**          | Система доставки интегрирована с платформой, заказы автоматически передаются в логистическую систему. |
---

#### UC 2 - Управление продавцами
| **Элемент**              | **Описание**                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| **Название**             | Управление продавцами                                                       |
| **Актор**                | Администратор                                                               |
| **Описание**             | Администратор управляет аккаунтами продавцов (добавляет, блокирует, редактирует). |
| **Предусловие**          | Администратор авторизован в системе.                                        |
| **Основной поток**       | 1. Администратор открывает раздел "Продавцы". <br> 2. Выбирает действие (добавить, заблокировать, редактировать). <br> 3. Сохраняет изменения. |
| **Альтернативные потоки**| **Альтернативный поток 1:** Продавец не прошел верификацию. <br> - Администратор отклоняет заявку на регистрацию. <br> - Продавец получает уведомление. <br> **Альтернативный поток 2:** Продавец нарушил правила платформы. <br> - Администратор блокирует аккаунт. <br> - Продавец уведомляется о блокировке. |
| **Постусловие**          | Аккаунт продавца добавлен, отредактирован или заблокирован.                 |
---

#### UC 3 - Отслеживание заказа
| **Элемент**              | **Описание**                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| **Название**             | Отслеживание заказа                                                         |
| **Актор**                | Клиент                                                                      |
| **Описание**             | Клиент отслеживает статус своего заказа (например, "В обработке", "В пути", "Доставлено"). |
| **Предусловие**          | Клиент авторизован в системе и оформил заказ.                               |
| **Основной поток**       | 1. Клиент открывает раздел "Мои заказы". <br> 2. Просматривает статус заказа. |
| **Альтернативные потоки**| **Альтернативный поток 1:** Заказ задерживается. <br> - Клиент видит уведомление о задержке. <br> - Клиент может связаться с поддержкой. <br> **Альтернативный поток 2:** Заказ потерян. <br> - Клиент уведомляет поддержку. <br> - Заказ восстанавливается или компенсируется. |
| **Постусловие**          | Клиент знает текущий статус своего заказа.                                  |
---

### Нефункциональные требования
1. Система должна обрабатывать до 1000 запросов в секунду.
2. Система должна поддерживать увеличение количества пользователей и товаров без потери производительности.
3. Время безотказной работы системы должно составлять не менее 99,9%.
4. Все данные продавцов и клиентов должны быть защищены с использованием шифрования (SSL/TLS).
5. Интерфейс системы должен быть интуитивно понятным, с минимальным временем обучения для новых пользователей.
6. Система должна поддерживать как минимум два языка (например, русский и английский).
7. Система должна работать на всех современных браузерах (Chrome, Firefox, Safari, Edge).
8. Система должна автоматически создавать резервные копии данных каждые 24 часа.
9. Время отклика системы на действия пользователя не должно превышать 2 секунд.
10. Система должна вести логи всех действий пользователей и ошибок для последующего анализа.


## структура БД
Моделирование базы данных:
● Для моделирования используйте PlantUML Information Engineering Diagram
● Создайте логическуй модель данных системы
● Определите сущности, которые будут использоваться в системе
● Определите атрибуты каждой сущности.
● Установите отношения между сущностями.
Требование: ER диаграмма должна содержать не менее 5 сущностей
## архитектура системы
Описание верхнеуровневой архитектуры системы
● Создайте верхнеуровневую архитектуру системы с использованием диаграммы
C4 в PlantUML. Эта диаграмма должна отображать основные компоненты
системы и их взаимодействие.
● Разработайте диаграмму контекста и диаграмму контейнеров
Требование: Микросервисная архитектура
## описание взаимодействия компонентов системы
Описание взаимодействия компонентов системы:
● Создайте диаграмму последовательности взаимодействия компонентов
системы, используя PlantUML. Эта диаграмма должна показывать, как
различные компоненты взаимодействуют друг с другом. Учтите взаимодействия
между клиентом, системой, базой данных и внешними сервисами.
● Обозначьте основные сообщения и ответы на различных этапах процесса
Требование: Не менее двух диаграмм последовательности. Не менее 3
объектов в каждой