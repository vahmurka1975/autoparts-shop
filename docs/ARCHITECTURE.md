# ARCHITECTURE

Версия: черновик 0.3. Дата: 16.12.2026. Изменения: стек переведён с Python/Django на PHP/Laravel; добавлены модули из ТЗ 3.8–3.14 (B2B, свой склад, маркетплейсы, финансы, кассы, CRM); нумерация модулей и этапов сверена с TZ.md.

## 1. Принципы

- Модульный монолит на Laravel. Один деплой, один репозиторий, чёткие границы между модулями. Код каждого модуля лежит в `app/Modules/<Модуль>`. Для одного исполнителя и малого бюджета микросервисы не нужны.
- Данные поставщиков приводятся к единой модели через адаптеры. Остальной код о конкретных поставщиках ничего не знает.
- Поиск идёт по собственному индексу. Живые запросы к API поставщиков допустимы только для уточнения цены и наличия, с кэшем и таймаутами.
- Любой сбой поставщика не должен ломать выдачу: показываем то, что есть, и помечаем устаревшие данные.
- Секреты хранятся в переменных окружения (`.env`), в репозиторий не попадают.

## 2. Стек

| Компонент | Решение |
|---|---|
| Сервер | PHP 8.3, Laravel (текущая стабильная версия) |
| Интерфейс | Blade + Livewire на старте (серверный рендеринг, SEO без отдельного SPA). Позже можно вынести в Next.js или Nuxt |
| API | Маршруты `routes/api.php`, авторизация через Laravel Sanctum |
| Админка | Filament |
| База данных | PostgreSQL 16 |
| Поиск | Meilisearch через Laravel Scout (поиск по артикулу, бренду, названию, терпимость к опечаткам) |
| Очереди и расписание | Очереди Laravel на Redis, Horizon для мониторинга, планировщик Laravel (`schedule:work`) |
| Кэш | Redis |
| Файлы | Laravel Storage: локальный диск, позже S3-совместимое хранилище |
| Чтение прайсов | openspout/openspout (потоковое чтение XLSX и CSV) |
| Деньги | brick/math (`BigDecimal`) |
| Качество кода | Pest (тесты), Larastan (статический анализ), Laravel Pint (форматирование) |
| Запуск | Docker Compose: app (PHP-FPM), nginx, queue (Horizon), scheduler, postgres, redis, meilisearch |

## 3. Модули

| Модуль (`app/Modules/...`) | Ответственность |
|---|---|
| `Accounts` | Пользователи, роли (гость, розница, опт), профиль, гараж |
| `Catalog` | Бренды, категории, товары, кроссы, характеристики, страницы для SEO |
| `Suppliers` | Поставщики, настройки подключения, адаптеры, загрузка прайсов и API |
| `Offers` | Предложения поставщиков: цена, остаток, срок поставки, склад |
| `Pricing` | Наценки, правила по поставщикам, брендам, ролям; расчёт итоговой цены |
| `Search` | Индексация в Meilisearch, поисковые запросы, объединение с аналогами |
| `Cart` | Корзина, оформление заказа |
| `Orders` | Заказы, статусы, позиции, история, возвраты |
| `Payments` | Онлайн-оплата (карта, СБП), вебхуки, чеки через онлайн-кассу |
| `Delivery` | Способы доставки, ТК и курьеры, расчёт стоимости |
| `Warehouse` | Собственный склад: остатки, резервирование под заказ, приоритет своих позиций в выдаче, синхронизация остатков с 1С |
| `B2b` | Компании, субклиенты, индивидуальные наценки, отсрочка и кредитный лимит, API для клиентов |
| `Marketplaces` | Выгрузка товаров, цен и остатков на ZZAP, Дром, Яндекс Маркет и Ozon, приём заказов с площадок, статусы, комиссии |
| `Finance` | Платежи, взаиморасчёты с клиентами и поставщиками, балансы, отчёты по выручке, марже и комиссиям, выгрузка в 1С |
| `Fiscal` | Чеки по 54-ФЗ: Комтет Касса для онлайн-оплаты, офлайн-кассы АТОЛ, терминалы эквайринга; чеки продажи, возврата и коррекции |
| `Crm` | Карточки клиентов, обращения, задачи менеджеров, воронка продаж, двусторонний обмен с amoCRM |
| `Integrations` | 1С (обмен заказами, клиентами, остатками и документами), база кроссов, уведомления |
| `Vin` | Подбор по VIN и по марке/модели, оригинальные каталоги и TecDoc (последняя очередь) |
| `Content` | Статические страницы, оферта, SEO-тексты, карта сайта, микроразметка |
| `app/Filament` | Админка: ресурсы Filament для заказов, клиентов, поставщиков, отчётов |

Типовая структура модуля: `Models/`, `Actions/` (бизнес-операции), `Jobs/`, `Http/Controllers/`, `Livewire/`, `Providers/<Модуль>ServiceProvider.php`. Миграции лежат общим списком в `database/migrations`.

Зависимости идут в одну сторону: `Orders` → `Offers`, `Pricing`, `Catalog`. `Catalog` и `Suppliers` не зависят от `Orders`. `Marketplaces`, `Finance`, `Fiscal` и `Crm` зависят от `Orders` и подписываются на его события (`OrderPlaced`, `OrderPaid`, `OrderStatusChanged`), а `Orders` о них не знает.

### 3.1. Соответствие модулям ТЗ

| Модуль ТЗ | Модули кода | Этап |
|---|---|---|
| 3.1 Каталог и поиск | `Catalog`, `Search`, `Offers` | 7.2 |
| 3.2 Прайсы и поставщики | `Suppliers`, `Offers`, `Pricing` | 7.2 |
| 3.3 Корзина и заказ | `Cart`, `Orders`, `Payments`, `Delivery` | 7.3 (доставка и платёжные системы подключаются на 7.5) |
| 3.4 Личный кабинет | `Accounts`, `Orders` | 7.3 |
| 3.5 Админка | `app/Filament` | 7.3, ресурсы добавляются на каждом этапе |
| 3.6 Подбор по VIN и авто | `Vin` | 7.4 |
| 3.7 Контент и SEO | `Content`, `Catalog` | 7.3 |
| 3.8 B2B-функции | `B2b`, `Pricing` | 7.4 |
| 3.9 Свой склад | `Warehouse` | 7.2 (синхронизация с 1С на 7.5) |
| 3.10 Маркетплейсы | `Marketplaces` | 7.5 |
| 3.11 Финансовый модуль | `Finance` | 7.3 (выгрузка в 1С на 7.5) |
| 3.12 Кассы и эквайринг | `Fiscal` | 7.5 |
| 3.13 CRM-модуль и amoCRM | `Crm` | 7.3 (обмен с amoCRM на 7.5) |
| 3.14 Гараж клиента | `Accounts` (модель `Vehicle`) | 7.3 (автоподбор по VIN на 7.4) |

## 4. Модель данных

### 4.1. Основные сущности

Модели Eloquent, таблицы во множественном числе в snake_case по соглашению Laravel. Поля `created_at` и `updated_at` есть во всех таблицах, если не указано иное. JSON-поля хранятся как `jsonb`.

| Модель | Таблица | Ключевые поля |
|---|---|---|
| `Brand` | `brands` | id, name, normalized_name, aliases (jsonb) |
| `Category` | `categories` | id, parent_id, name, slug |
| `Product` | `products` | id, brand_id, article, normalized_article, name, category_id, description, attrs (jsonb) |
| `CrossReference` | `cross_references` | id, product_id, analog_product_id, source, type (аналог, замена, оригинал) |
| `Supplier` | `suppliers` | id, code, name, kind (api, file), is_active, config (jsonb, без секретов), priority |
| `SupplierAccount` | `supplier_accounts` | id, supplier_id, credentials_ref (имя переменной окружения с секретом), rate_limit, timeout |
| `SupplierOffer` | `supplier_offers` | id, supplier_id, product_id, supplier_sku, price_base, currency, stock_qty, lead_days, warehouse, updated_at, is_stale |
| `PricingRule` | `pricing_rules` | id, scope (supplier, brand, category, global), scope_id, role, markup_percent, markup_fixed, min_price, priority |
| `User` | `users` | id, email, phone, role, company_id |
| `Company` | `companies` | id, name, inn, kpp, payment_terms, credit_limit, balance |
| `Vehicle` | `vehicles` | id, user_id, vin, make, model, year, engine |
| `Cart` | `carts` | id, user_id или session_id, created_at, updated_at |
| `CartItem` | `cart_items` | id, cart_id, supplier_offer_id, qty |
| `Order` | `orders` | id, user_id, status, total, delivery_method_id, comment, created_at, external_1c_id |
| `OrderItem` | `order_items` | id, order_id, supplier_offer_id, product_id, supplier_id, qty, price_final, price_base, supplier_status |
| `Payment` | `payments` | id, order_id, provider, status, amount, external_id, receipt_id |
| `DeliveryMethod` | `delivery_methods` | id, code, name, provider, config (jsonb) |
| `ImportJob` | `import_jobs` | id, supplier_id, started_at, finished_at, status, rows_total, rows_ok, rows_failed, error_log |
| `RawPriceRow` | `raw_price_rows` | id, import_job_id, payload (jsonb), error (для разбора ошибок, хранится ограниченное время) |
| `WarehouseStock` | `warehouse_stocks` | id, product_id, qty, reserved_qty, cost_price, external_1c_id |
| `Marketplace` | `marketplaces` | id, code (zzap, drom, yandex_market, ozon), is_active, config (jsonb, без секретов) |
| `MarketplaceOrder` | `marketplace_orders` | id, marketplace_id, external_id, order_id, status, commission |
| `LedgerEntry` | `ledger_entries` | id, company_id или supplier_id, order_id, type, amount, created_at (взаиморасчёты и балансы) |
| `Receipt` | `receipts` | id, payment_id, provider (komtet, atol), type (продажа, возврат, коррекция), status, fiscal_data (jsonb) |
| `CrmTask` | `crm_tasks` | id, user_id (клиент), manager_id, title, status, due_at, amocrm_id |

Свой склад хранится отдельно от `supplier_offers`, но в выдаче показывается как предложение с приоритетом (ТЗ 3.9). Состав полей модулей этапов 7.3–7.5 уточняется при их проектировании.

Таблица `import_jobs` не пересекается со служебной таблицей очередей Laravel `jobs`.

### 4.2. Связи
```
Brand 1─* Product *─1 Category
Product *─* Product            (через CrossReference)
Supplier 1─* SupplierOffer *─1 Product
User *─1 Company
User 1─* Vehicle
Cart 1─* CartItem *─1 SupplierOffer
Order 1─* OrderItem *─1 SupplierOffer
Order 1─* Payment              (повторные попытки оплаты)
Supplier 1─* ImportJob 1─* RawPriceRow
```

### 4.3. Правила

- Артикул хранится в двух видах: исходном и нормализованном (верхний регистр, без пробелов, дефисов и точек). Поиск и сопоставление идут по нормализованному.
- Товар уникален по паре (`brand_id`, `normalized_article`), в миграции это уникальный индекс.
- В `OrderItem` цена и данные предложения копируются на момент заказа. Изменение прайса не меняет старые заказы.
- Деньги хранятся в колонках `decimal(12, 2)`. В моделях используется cast `decimal:2` (значение приходит строкой), арифметика идёт через `Brick\Math\BigDecimal`. Тип `float` для денег запрещён.
- Индексы PostgreSQL: `normalized_article`, (`supplier_id`, `supplier_sku`), `supplier_offers.updated_at`.
- Старые строки `RawPriceRow` и `ImportJob` удаляются через `Prunable` и команду `model:prune` по расписанию.

## 5. Схема адаптеров поставщиков

### 5.1. Общий интерфейс

Каждый поставщик реализует один класс. Все адаптеры возвращают одинаковые структуры (DTO).

```php
<?php

namespace App\Modules\Suppliers\Data;

use Brick\Math\BigDecimal;

final readonly class OfferData
{
    public function __construct(
        public string $supplierSku,
        public string $brand,
        public string $article,
        public string $name,
        public BigDecimal $price,
        public string $currency,
        public int $stockQty,
        public ?int $leadDays,
        public ?string $warehouse,
        public array $raw, // исходные данные для отладки
    ) {}
}

final readonly class OrderLine
{
    public function __construct(
        public string $supplierSku,
        public int $qty,
        public BigDecimal $price, // цена, с которой оформлен заказ
    ) {}
}

final readonly class SupplierOrderResult
{
    public function __construct(
        public string $externalId,
        public bool $accepted,
        public ?string $message = null,
    ) {}
}

final readonly class SupplierOrderStatus
{
    public function __construct(
        public string $externalId,
        public string $status, // нормализованный статус: accepted, in_transit, ready, rejected
        public array $raw,
    ) {}
}
```

В коде каждый класс лежит в своём файле (PSR-4), здесь они собраны вместе для краткости.

```php
<?php

namespace App\Modules\Suppliers\Contracts;

interface SupplierAdapter
{
    public function code(): string;

    /** @return list<OfferData> */
    public function search(string $article, ?string $brand = null): array;

    public function getOffer(string $supplierSku): ?OfferData;

    /** @param list<OrderLine> $items */
    public function createOrder(array $items): SupplierOrderResult;

    public function orderStatus(string $externalId): SupplierOrderStatus;
}
```

Для поставщиков с файлом прайса используется другой интерфейс. `parse` — генератор (`yield`), поэтому файл на сотни тысяч строк не загружается в память целиком:

```php
<?php

namespace App\Modules\Suppliers\Contracts;

interface PriceFileAdapter
{
    public function code(): string;

    /** @return iterable<OfferData> */
    public function parse(string $path): iterable;
}
```

### 5.2. Структура кода
```
app/Modules/Suppliers/
  Contracts/
    SupplierAdapter.php
    PriceFileAdapter.php
  Data/                    # DTO: OfferData, OrderLine, SupplierOrderResult, SupplierOrderStatus
  Exceptions/              # SupplierUnavailable, SupplierAuthFailed и др.
  AdapterRegistry.php      # code -> класс адаптера
  SupplierHttpClient.php   # общий клиент: таймауты, повторы, лимиты, логи
  Normalizer.php           # нормализация артикулов и брендов
  Adapters/
    AutorusAdapter.php
    RosskoAdapter.php
    ArmtekAdapter.php
    EuroautoAdapter.php
    AvtoevroAdapter.php
    ForumautoAdapter.php
    PartkomAdapter.php
    BergAdapter.php
    PowerintAdapter.php
    Tochki4Adapter.php     # 4 точки (имя класса PHP не может начинаться с цифры)
    PlusxFileAdapter.php   # прайс-лист Компании Плюс Х
  Jobs/
    ImportSupplierPrice.php
    RefreshSupplierOrderStatus.php
  Providers/
    SuppliersServiceProvider.php
config/suppliers.php       # карта адаптеров, таймауты, лимиты, имена переменных окружения с ключами
```

Реестр строится из `config/suppliers.php`:

```php
'adapters' => [
    'autorus'    => \App\Modules\Suppliers\Adapters\AutorusAdapter::class,
    'plusx_file' => \App\Modules\Suppliers\Adapters\PlusxFileAdapter::class,
    // ...
],
```

`AdapterRegistry::get($code)` создаёт адаптер через контейнер Laravel, поэтому зависимости (HTTP-клиент, логгер) подставляются автоматически. Новый поставщик подключается одним классом, одной строкой в конфиге и записью в таблице `suppliers`.

### 5.3. Поставщики

| Поставщик | Код в реестре | Класс адаптера | Способ |
|---|---|---|---|
| Авторусь | `autorus` | `AutorusAdapter` | API |
| Росско | `rossko` | `RosskoAdapter` | API |
| Армтэк | `armtek` | `ArmtekAdapter` | API |
| ЕвроАвто | `euroauto` | `EuroautoAdapter` | API |
| Автоевро | `avtoevro` | `AvtoevroAdapter` | API |
| ФорумАвто | `forumauto` | `ForumautoAdapter` | API |
| Партком | `partkom` | `PartkomAdapter` | API |
| Берг | `berg` | `BergAdapter` | API |
| Пауэринтернешенал | `powerint` | `PowerintAdapter` | API |
| 4 точки | `4tochki` | `Tochki4Adapter` | API |
| Компания Плюс Х | `plusx_file` | `PlusxFileAdapter` | Прайс-лист (файл) |

### 5.4. Общий HTTP-клиент

Все адаптеры ходят в сеть только через `SupplierHttpClient`. Он построен на HTTP-клиенте Laravel (`Http`, внутри Guzzle) и обеспечивает:

- таймаут на подключение и чтение (по умолчанию 5 и 10 секунд, `connectTimeout()` и `timeout()`);
- повторы с экспоненциальной паузой для временных ошибок (5xx, таймаут), не более 3 (`retry()`);
- ограничение частоты запросов на поставщика по `rate_limit` (`RateLimiter` на Redis);
- circuit breaker: после серии ошибок поставщик отключается на несколько минут (флаг в Redis с TTL), выдача строится без него;
- логирование запроса и времени ответа без паролей и токенов.

### 5.5. Два режима получения данных

1. Пакетная загрузка (по расписанию). Планировщик Laravel (`routes/console.php`) ставит в очередь задачу `ImportSupplierPrice` для поставщика. Адаптер получает данные, они нормализуются, пишутся в `supplier_offers`, затем обновляется индекс Meilisearch. Подходит для файла прайса и для API, которые отдают выгрузку.
2. Живой запрос (по требованию). Если API отдаёт данные только по запросу артикула, `search` вызывается при поиске, результат кэшируется в Redis на 5–15 минут (`Cache::remember`) и сохраняется в `supplier_offers`. Запросы к поставщикам идут параллельно через `Http::pool` с общим таймаутом, например 3 секунды.

Режим задаётся полем `Supplier.config` и выбирается отдельно для каждого поставщика.

### 5.6. Поток обработки прайса
```
Источник (API / файл)
   ↓ адаптер
OfferData
   ↓ нормализация артикула и бренда (Normalizer)
сопоставление с Product (создание, если нет)
   ↓
upsert в supplier_offers пачками по 1000 строк, пометка пропавших позиций (stock_qty = 0 или удаление)
   ↓
пересчёт цены (Pricing)
   ↓
обновление индекса Meilisearch (Scout)
   ↓
запись итогов в ImportJob
```

Строки с ошибками не останавливают загрузку. Они попадают в `RawPriceRow` с текстом ошибки и видны в админке.

### 5.7. Сопоставление брендов

У каждого поставщика бренды называются по-разному. В `Brand.aliases` хранятся варианты написания. Неизвестный бренд из прайса попадает в очередь на ручное сопоставление в админке Filament, до решения позиции в поиске не участвуют.

### 5.8. Обработка заказа у поставщика

При оформлении заказа система:

1. Перепроверяет цену и наличие через `getOffer`.
2. Если цена или остаток изменились, сообщает покупателю.
3. После оплаты вызывает `createOrder` у поставщика (или создаёт задачу менеджеру, если API не поддерживает заказы).
4. Задача `RefreshSupplierOrderStatus` по расписанию опрашивает `orderStatus` и обновляет `OrderItem.supplier_status`.

## 6. Поиск

- В Meilisearch через Laravel Scout индексируются товары с минимальной ценой, суммарным наличием и сроком (`toSearchableArray()` в модели `Product`).
- Приоритет полей: нормализованный артикул (точное совпадение), бренд, название.
- Запрос по артикулу возвращает сам товар и его аналоги из `CrossReference`.
- Индекс обновляется пакетно после каждого импорта. Полная перестройка запускается artisan-командой `search:reindex`.
- Целевой ответ поиска: до 1–2 секунд (уточнить после ответа о размере прайсов).

## 7. Ценообразование

- Цена для покупателя = базовая цена поставщика, к ней применяется самое приоритетное подходящее правило `PricingRule`.
- Порядок приоритета: поставщик + бренд, бренд, категория, поставщик, общее правило.
- Для оптовых клиентов действуют отдельные правила по роли.
- Итоговая цена считается при импорте через `BigDecimal` и сохраняется, чтобы поиск не пересчитывал её на лету.

## 8. Интеграции

| Интеграция | Подход |
|---|---|
| 1С:Управление торговлей 11 | Обмен заказами, клиентами, остатками своего склада и документами через HTTP-сервис или файлы обмена (CommerceML). Конкретный способ определить после уточнения версии и доступа |
| Платёжные системы | Платёжный шлюз с картой и СБП, подтверждение по вебхуку с проверкой подписи. Маршрут вебхука исключён из CSRF-проверки |
| Комтет Касса (облачная) | Чек по 54-ФЗ по факту онлайн-оплаты и возврата, задачей в очереди |
| Офлайн-кассы АТОЛ | Чеки на розничных точках и пунктах выдачи через драйвер или веб-сервер АТОЛ на точке |
| Терминалы эквайринга | Оплата картой и СБП на точках, привязка платежа к заказу и чеку |
| ZZAP, Дром, Яндекс Маркет, Ozon | Выгрузка товаров, цен и остатков по расписанию, приём заказов в `Orders`, синхронизация статусов. Адаптеры по тому же принципу, что и у поставщиков |
| amoCRM | Двусторонний обмен контактами, сделками и статусами заказов через API amoCRM и вебхуки |
| База кроссов | Периодический импорт в `CrossReference`. Источник и стоимость не определены |
| Доставка | Адаптеры ТК и курьеров по тому же принципу, что и у поставщиков: общий интерфейс расчёта стоимости и срока, реестр по `DeliveryMethod.code` |
