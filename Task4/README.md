# Task4: BPMN-процесс платежной Saga

Директория содержит файлы:

- `payment-saga.bpmn` — BPMN 2.0 XML-диаграмма процесса.
- `payment-saga-bpmn.png` — PNG-экспорт BPMN-диаграммы, сделан через demo.bpmn.io.
- `payment-saga.png` — визуальное представление процесса (экспортировано из PlantUML activity diagram).

Диаграмма показывает:

- старт платежа пользователем;
- создание платежа и Saga instance;
- списание денег с клиента (idempotency key);
- сохранение состояния Saga;
- вызов FraudCheck/external checks с timeout, retry и idempotency key;
- ветки antifraud `allow`, `deny` и `manual review`;
- ожидание manual review (UserTask) до 20 минут;
- Timer Boundary Event (cut-off) с default allow → `CUTOFF_APPROVED`;
- pivot point перед переводом денег контрагенту;
- перевод денег контрагенту и успешное завершение (`COMPLETED`);
- компенсационную ветку refund с retry;
- параллельные уведомления клиента и security после блокировки;
- переход в `INCIDENT_REQUIRED` только после исчерпания автоматических retries.

## BPMN-элементы

| Элемент | Использование |
|---|---|
| Start Event | Инициация платежа |
| Service Task | Create payment, debit, antifraud, transfer, refund, notify |
| User Task | Manual review (оператор) |
| Timer Boundary Event | Cut-off 20 минут (`PT20M`) на manual review task |
| Exclusive Gateway | Debit result, antifraud result, manual review result, transfer result, refund result; merge путей allow / cut-off перед transfer |
| End Event | COMPLETED, REJECTED, BLOCKED, INCIDENT_REQUIRED |

## Pivot Point

Pivot point — Service Task `transfer` (Transfer Money to Counterparty). До его успешного завершения оркестратор запускает компенсацию при любом сбое. После `TRANSFER_SUCCEEDED` базовая Saga считается `COMPLETED`.

## Compensation Path

Compensation path запускается при antifraud `deny`, manual review `deny` или ошибке до pivot point. Автоматический `refund` повторяется с тем же idempotency key; `INCIDENT_REQUIRED` создаётся только после исчерпания retry policy.

## PNG-диаграмма

Основной визуальный артефакт задания — `payment-saga-bpmn.png`, экспортированный из `payment-saga.bpmn` через demo.bpmn.io.

## BPMN XML

Файл `payment-saga.bpmn` — стандартный BPMN 2.0 XML с секцией `bpmndi` (координаты элементов). Просмотр и экспорт: загрузить на [demo.bpmn.io](https://demo.bpmn.io/).
