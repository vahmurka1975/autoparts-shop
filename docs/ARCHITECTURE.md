# ARCHITECTURE

Версия: черновик 0.1. Дата: 15.12.2026.

## 1. Принципы

- Модульный монолит на Django. Один деплой, один репозиторий, чёткие границы между приложениями. Для одного исполнителя и малого бюджета микросервисы не нужны.
- Данные поставщиков приводятся к единой модели через адаптеры. Остальной код о конкретных поставщиках ничего не знает.
- Поиск идёт по собственному индексу. Живые запросы к API поставщиков допустимы только для уточнения цены и наличия, с кэшем и таймаутами.
- Любой сбой поставщика не должен ломать выдачу: показываем то, что есть, и помечаем устаревшие данные.
- Секреты хранятся в переменных окружения, в репозиторий не попадают.

## 2. Стек

| Компонент | Решение |
|---|---|
| Сервер | Python, Django, Django REST Framework |
| Интерфейс | Django-шаблоны + HTMX на старте (SEO без отдельного SPA). Позже можно вынести в Next.js |
| База данных | PostgreSQL |
| Поиск | Meilisearch (поиск по артикулу, бренду, названию, терпимость к опечаткам) |
| Очереди и расписание | Celery + Redis |
| Кэш | Redis |
| Файлы | Локальное хранилище, позже S3-совместимое |
| Запуск | Docker Compose (web, worker, beat, postgres, redis, meilisearch, nginx) |

## 3. Модули (Django-приложения)

| Приложение | Ответственность |
|---|---|
| `accounts` | Пользователи, роли (гость, розница, опт), профиль, гараж |
| `catalog` | Бренды, категории, товары, кроссы, характеристики, страницы для SEO |
| `suppliers` | Поставщики, настройки подключения, адаптеры, загрузка прайсов и API |
| `offers` | Предложения поставщиков: цена, остаток, срок поставки, склад |
| `pricing` | Наценки, правила по поставщикам, брендам, ролям; расчёт итоговой цены |
| `search` | Индексация в Meilisearch, поисковые запросы, объединение с аналогами |
| `cart` | Корзина, оформление заказа |
| `orders` | Заказы, статусы, позиции, история, возвраты |
| `payments` | Онлайн-оплата (карта, СБП), вебхуки, чеки через онлайн-кассу |
| `delivery` | Способы доставки, ТК и курьеры, расчёт стоимости |
| `integrations` | 1С (обмен заказами и остатками), база кроссов, CRM, уведомления |
| `vin` | Подбор по VIN и по марке/модели (последняя очередь) |
| `content` | Статические страницы, оферта, SEO-тексты |
| `adminpanel` | Расширения Django admin: заказы, клиенты, поставщики, отчёты |

Зависимости идут в одну сторону: `orders` → `offers`, `pricing`, `catalog`. `catalog` и `suppliers` не зависят от `orders`.

## 4. Модель данных

### 4.1. Основные сущности

| Сущность | Ключевые поля |
|---|---|
| `Brand` | id, name, normalized_name, aliases |
| `Category` | id, parent_id, name, slug |
| `Product` | id, brand_id, article, normalized_article, name, category_id, description, attrs (JSON) |
| `CrossReference` | id, product_id, analog_product_id, source, type (аналог, замена, оригинал) |
| `Supplier` | id, code, name, kind (api, file), is_active, config (JSON, без секретов), priority |
| `SupplierAccount` | id, supplier_id, credentials_ref (ссылка на секрет в окружении), rate_limit, timeout |
| `SupplierOffer` | id, supplier_id, product_id, supplier_sku, price_base, currency, stock_qty, lead_days, warehouse, updated_at, is_stale |
| `PricingRule` | id, scope (supplier, brand, category, global), scope_id, role, markup_percent, markup_fixed, min_price, priority |
| `User` | id, email, phone, role, company_id |
| `Company` | id, name, inn, kpp, payment_terms, credit_limit, balance |
| `Vehicle` | id, user_id, vin, make, model, year, engine |
| `Cart` / `CartItem` | id, user_id или session_key, offer_id, qty |
| `Order` | id, user_id, status, total, delivery_id, payment_id, comment, created_at, external_1c_id |
| `OrderItem` | id, order_id, offer_id, product_id, supplier_id, qty, price_final, price_base, supplier_status |
| `Payment` | id, order_id, provider, status, amount, external_id, receipt_id |
| `DeliveryMethod` | id, code, name, provider, config (JSON) |
| `ImportJob` | id, supplier_id, started_at, finished_at, status, rows_total, rows_ok, rows_failed, error_log |
| `RawPriceRow` | id, import_job_id, payload (JSON), error (для разбора ошибок, хранится ограниченное время) |

### 4.2. Связи
```
Brand 1─* Product *─1 Category
Product *─* Product            (через CrossReference)
Supplier 1─* SupplierOffer *─1 Product
User *─1 Company
User 1─* Vehicle
Order 1─* OrderItem *─1 SupplierOffer
Order 1─1 Payment
Supplier 1─* ImportJob 1─* RawPriceRow
```

### 4.3. Правила

- Артикул хранится в двух видах: исходном и нормализованном (верхний регистр, без пробелов, дефисов и точек). Поиск и сопоставление идут по нормализованному.
- Товар уникален по паре (`brand_id`, `normalized_article`).
- В `OrderItem` цена и данные предложения копируются на момент заказа. Изменение прайса не меняет старые заказы.
- Деньги хранятся как `Decimal`, не `float`.
- Индексы PostgreSQL: `normalized_article`, (`supplier_id`, `supplier_sku`), `SupplierOffer.updated_at`.

## 5. Схема адаптеров поставщиков

### 5.1. Общий интерфейс

Каждый поставщик реализует один класс. Все адаптеры возвращают одинаковые структуры.
```python
@dataclass
class OfferDTO:
    supplier_sku: str
    brand: str
    article: str
    name: str
    price: Decimal
    currency: str
    stock_qty: int
    lead_days: int | None
    warehouse: str | None
    raw: dict

# исходные данные для отладки

class SupplierAdapter(Protocol):
    code: str

    def search(self, article: str, brand: str | None = None) -&gt; list[OfferDTO]: ...
    def get_offer(self, supplier_sku: str) -&gt; OfferDTO | None: ...
    def create_order(self, items: list[OrderLine]) -&gt; SupplierOrderResult: ...
    def order_status(self, external_id: str) -&gt; SupplierOrderStatus: ...
```

Для поставщиков с файлом прайса используется другой интерфейс:
```python
class PriceFileAdapter(Protocol):
    code: str
    def parse(self, file: IO[bytes]) -&gt; Iterator[OfferDTO]: ...
```

### 5.2. Структура кода
```
suppliers/
  base.py

# интерфейсы, DTO, исключения
  registry.py

# code -&gt; класс адаптера
  http.py

# общий клиент: таймауты, повторы, лимиты, логи
  normalize.py

# нормализация артикулов и брендов
  adapters/
    autorus.py
    rossko.py
    armtek.py
    euroauto.py
    avtoevro.py
    forumauto.py
    partkom.py
    berg.py
    powerint.py
    4tochki.py
    plusx_file.py

# прайс-лист Компании Плюс Х
  tasks.py

# Celery-задачи
```

### 5.3. Поставщики

| Поставщик | Адаптер | Способ |
|---|---|---|
| Авторусь | `autorus` | API |
| Росско | `rossko` | API |
| Армтэк | `armtek` | API |
| ЕвроАвто | `euroauto` | API |
| Автоевро | `avtoevro` | API |
| ФорумАвто | `forumauto` | API |
| Партком | `partkom` | API |
| Берг | `berg` | API |
| Пауэринтернешенал | `powerint` | API |
| 4 точки | `4tochki` | API |
| Компания Плюс Х | `plusx_file` | Прайс-лист (файл) |

### 5.4. Общий HTTP-клиент

Все адаптеры ходят в сеть только через `suppliers/http.py`. Он обеспечивает:

- таймаут на подключение и чтение (по умолчанию 5 и 10 секунд);
- повторы с экспоненциальной паузой для временных ошибок (5xx, таймаут), не более 3;
- ограничение частоты запросов на поставщика (по `rate_limit`);
- circuit breaker: после серии ошибок поставщик отключается на несколько минут, выдача строится без него;
- логирование запроса и времени ответа без паролей и токенов.

### 5.5. Два режима получения данных

1. Пакетная загрузка (по расписанию). Celery beat запускает `import_supplier(code)`. Адаптер получает данные, они нормализуются, пишутся в `SupplierOffer`, затем обновляется индекс Meilisearch. Подходит для файла прайса и для API, которые отдают выгрузку.
2. Живой запрос (по требованию). Если API отдаёт данные только по запросу артикула, `search` вызывается при поиске, результат кэшируется в Redis на 5–15 минут и сохраняется в `SupplierOffer`. Поисковый запрос обращается к поставщикам параллельно с общим тайм-аутом, например 3 секунды.

Режим задаётся полем `Supplier.config` и выбирается отдельно для каждого поставщика.

### 5.6. Поток обработки прайса
```
Источник (API / файл)
   ↓ адаптер
OfferDTO
   ↓ нормализация артикула и бренда
сопоставление с Product (создание, если нет)
   ↓
upsert SupplierOffer, пометка пропавших позиций (stock_qty = 0 или удаление)
   ↓
пересчёт цены (pricing)
   ↓
обновление индекса Meilisearch
   ↓
запись итогов в ImportJob
```

Строки с ошибками не останавливают загрузку. Они попадают в `RawPriceRow` с текстом ошибки и видны в админке.

### 5.7. Сопоставление брендов

У каждого поставщика бренды называются по-разному. В `Brand.aliases` хранятся варианты написания. Неизвестный бренд из прайса попадает в очередь на ручное сопоставление в админке, до решения позиции в поиске не участвуют.

### 5.8. Обработка заказа у поставщика

При оформлении заказа система:
1. Перепроверяет цену и наличие через `get_offer`.
2. Если цена или остаток изменились, сообщает покупателю.
3. После оплаты вызывает `create_order` у поставщика (или создаёт задачу менеджеру, если API не поддерживает заказы).
4. Периодически опрашивает `order_status` и обновляет `OrderItem.supplier_status`.

## 6. Поиск

- В Meilisearch индексируются товары с минимальной ценой, суммарным наличием и сроком.
- Приоритет полей: нормализованный артикул (точное совпадение), бренд, название.
- Запрос по артикулу возвращает сам товар и его аналоги из `CrossReference`.
- Индекс обновляется пакетно после каждого импорта. Полная перестройка запускается командой управления.
- Целевой ответ поиска: до 1–2 секунд (уточнить после ответа о размере прайсов).

## 7. Ценообразование

- Цена для покупателя = базовая цена поставщика, к ней применяется самое приоритетное подходящее правило `PricingRule`.
- Порядок приоритета: поставщик + бренд, бренд, категория, поставщик, общее правило.
- Для оптовых клиентов действуют отдельные правила по роли.
- Итоговая цена считается при импорте и сохраняется, чтобы поиск не пересчитывал её на лету.

## 8. Интеграции

| Интеграция | Подход |
|---|---|
| 1С:Управление торговлей 11 | Обмен заказами, клиентами и остатками через HTTP-сервис или файлы обмена. Конкретный способ определить после уточнения версии и доступа |
| Платёжные системы | Платёжный шлюз с картой и СБП, подтверждение по вебхуку с проверкой подписи |
| Онлайн-касса | Отправка чека по факту оплаты через сервис фискализации |
| База кроссов | Периодический импорт в `CrossReference`. Источник и стоимость не определены |
| Доставка | Адаптеры ТК и курьеров по тому
