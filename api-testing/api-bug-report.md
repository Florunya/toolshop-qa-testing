# API Bug Report

## Title

API возвращает успешный результат проверки оплаты при передаче несуществующего способа оплаты.

## General Information

- **Severity:** Normal
- **Status:** Potential defect — Requires clarification
- **Endpoint:** `POST /payment/check`
- **Environment:** Toolshop v3.0, Postman

## Steps to Reproduce

1. Создать POST-запрос к endpoint `/payment/check`.
2. Выбрать Body → raw → JSON.
3. Передать следующие данные:

   ```json
   {
       "method": "InvalidPaymentMethod"
   }
   ```

4. Нажать Send.

## Expected Result

Сервер отклоняет невалидный способ оплаты и возвращает статус-код 400 или 422 с сообщением об ошибке.

## Actual Result

Сервер возвращает статус-код `200 OK`.

Response Body:

```json
{
    "message": "Payment was successful"
}
```

## Notes

Ожидаемый результат основан на предполагаемой бизнес-логике. Правила обработки невалидного способа оплаты явно не описаны в документации API и требуют уточнения.

Фактическое проведение оплаты и создание заказа не проверялись.