# API: `POST /api/products/search`

## Назначение
Эндпоинт выполняет поиск и фильтрацию товаров с поддержкой пагинации.

## URL
`/api/products/search`

## Метод
`POST`

## Заголовки
- `Content-Type: application/json`
- `Authorization: Bearer <token>` (опционально; по тестам endpoint работает и в режиме `No Auth`)

## Тело запроса
```json
{
  "filters": {
    "id": "",
    "categories": [],
    "subscription_exists": "",
    "id_in": "",
    "is_related_for": "",
    "product_group": [],
    "search_string": "",
    "price_from": "",
    "price_to": "",
    "price_currency": "",
    "product_owner": [],
    "product_owner_name": "",
    "product_manufacture": [],
    "avg_raiting_from": "",
    "avg_raiting_to": "",
    "c_aprooved_feedbacks_from": "",
    "c_aprooved_feedbacks_to": "",
    "price_discount_from": "",
    "price_discount_to": "",
    "weight_search_by": "",
    "weight_from": "",
    "weight_to": "",
    "length_search_by": "",
    "length_from": "",
    "length_to": "",
    "width_from": "",
    "width_to": "",
    "height_from": "",
    "height_to": "",
    "owner_rating_from": "",
    "show_whishlist": "",
    "only_featured": "",
    "only_new": "",
    "with_discount": "",
    "is_good_for_promo": "",
    "from_modal": "",
    "ordering": "",
    "variant_25": [],
    "variant_24": [],
    "variant_1": [],
    "variant_3": [],
    "variant_4": [],
    "variant_13": []
  },
  "paginate": {
    "page": 1,
    "pp_items": 15
  }
}
```

## Параметры `filters`

### Общие фильтры
| Поле | Тип | Описание |
|---|---|---|
| `id` | `string \| number` | Точный ID товара. |
| `id_in` | `string` | Список ID через разделитель (обычно `1,2,3`). |
| `search_string` | `string` | Поисковая строка (по названию/описанию). |
| `categories` | `array<number \| string>` | Список категорий. |
| `product_group` | `array<number \| string>` | Фильтр по группам товаров. |
| `product_owner` | `array<number \| string>` | Список владельцев товара. |
| `product_owner_name` | `string` | Фильтр по имени владельца. |
| `product_manufacture` | `array<number \| string>` | Список производителей. |
| `is_related_for` | `string \| number` | Связанные товары для указанного объекта/товара. |
| `subscription_exists` | `boolean \| string` | Наличие подписки. |

### Цена и скидка
| Поле | Тип | Описание |
|---|---|---|
| `price_from` | `number \| string` | Минимальная цена. |
| `price_to` | `number \| string` | Максимальная цена. |
| `price_currency` | `string` | Валюта цены (например, `USD`, `RUB`). |
| `price_discount_from` | `number \| string` | Минимальная скидка. |
| `price_discount_to` | `number \| string` | Максимальная скидка. |
| `with_discount` | `boolean \| string` | Только товары со скидкой. |

### Рейтинги и отзывы
| Поле | Тип | Описание |
|---|---|---|
| `avg_raiting_from` | `number \| string` | Минимальный средний рейтинг. |
| `avg_raiting_to` | `number \| string` | Максимальный средний рейтинг. |
| `owner_rating_from` | `number \| string` | Минимальный рейтинг владельца. |
| `c_aprooved_feedbacks_from` | `number \| string` | Минимум подтвержденных отзывов. |
| `c_aprooved_feedbacks_to` | `number \| string` | Максимум подтвержденных отзывов. |

### Габариты и вес
| Поле | Тип | Описание |
|---|---|---|
| `weight_search_by` | `string` | Режим фильтрации веса (например, `kg`, `g`, либо логика сравнения). |
| `weight_from` | `number \| string` | Минимальный вес. |
| `weight_to` | `number \| string` | Максимальный вес. |
| `length_search_by` | `string` | Режим фильтрации длины. |
| `length_from` | `number \| string` | Минимальная длина. |
| `length_to` | `number \| string` | Максимальная длина. |
| `width_from` | `number \| string` | Минимальная ширина. |
| `width_to` | `number \| string` | Максимальная ширина. |
| `height_from` | `number \| string` | Минимальная высота. |
| `height_to` | `number \| string` | Максимальная высота. |

### Флаги и служебные поля
| Поле | Тип | Описание |
|---|---|---|
| `show_whishlist` | `boolean \| string` | Показать товары из вишлиста пользователя. |
| `only_featured` | `boolean \| string` | Только избранные/рекомендуемые товары. |
| `only_new` | `boolean \| string` | Только новые товары. |
| `is_good_for_promo` | `boolean \| string` | Товары, подходящие для промо. |
| `from_modal` | `boolean \| string` | Признак запроса из модального окна (служебный флаг UI). |
| `ordering` | `string` | Сортировка (например: `price_asc`, `price_desc`, `newest`). |

### Варианты (атрибуты)
| Поле | Тип | Описание |
|---|---|---|
| `variant_25` | `array<number \| string>` | Фильтр по значениям атрибута `25`. |
| `variant_24` | `array<number \| string>` | Фильтр по значениям атрибута `24`. |
| `variant_1` | `array<number \| string>` | Фильтр по значениям атрибута `1`. |
| `variant_3` | `array<number \| string>` | Фильтр по значениям атрибута `3`. |
| `variant_4` | `array<number \| string>` | Фильтр по значениям атрибута `4`. |
| `variant_13` | `array<number \| string>` | Фильтр по значениям атрибута `13`. |

## Параметры `paginate`
| Поле | Тип | Обязательный | Описание |
|---|---|---|---|
| `page` | `number` | Нет* | Номер страницы, начиная с `1` (рекомендуемое значение). |
| `pp_items` | `number` | Нет* | Количество элементов на странице (рекомендуемое значение `>= 1`). |

`*` По фактическим тестам `paginate` может отсутствовать или быть `null` без `form_errors`, но это нестабильное поведение и не рекомендуется для клиентов.

## Пример запроса
```bash
curl -X POST 'https://example.com/api/products/search' \
  -H 'Content-Type: application/json' \
  -d '{
    "filters": {
      "search_string": "cream",
      "categories": [10, 11],
      "price_from": 10,
      "price_to": 200,
      "with_discount": true,
      "only_new": true,
      "ordering": "price_asc"
    },
    "paginate": {
      "page": 1,
      "pp_items": 15
    }
  }'
```

## Пример успешного ответа
```json
{
  "form_errors": null,
  "success_message": "Success",
  "page_data": {
    "min_max": {
      "max_price": {},
      "min_price": {},
      "max_weight": {},
      "min_weight": {},
      "max_length": {},
      "min_length": {},
      "max_height": {},
      "min_height": {},
      "max_width": {},
      "min_width": {}
    },
    "variants": {},
    "selects": {
      "manufacture": [],
      "sellers": [],
      "categories": [],
      "measures": {
        "max_price": {},
        "min_price": {},
        "max_weight": {},
        "min_weight": {},
        "max_length": {},
        "min_length": {},
        "max_height": {},
        "min_height": {},
        "max_width": {},
        "min_width": {}
      },
      "discounts": {
        "any": 0
      },
      "raiting_above_45": 0
    },
    "products": {
      "data": [],
      "rpag": {
        "has_next": false,
        "has_previous": false,
        "has_other_pages": false,
        "next_page_number": null,
        "previous_page_number": null,
        "start_index": 0,
        "end_index": 0,
        "page": 1,
        "total_count": 295,
        "selected_count": 0,
        "pages": 1
      }
    }
  },
  "exc_stack": "",
  "debug": [],
  "user_groups": "",
  "user_perms": "",
  "spent": 0.63,
  "locale": "en",
  "url_name": "products_search"
}
```

## Ключевые поля ответа
| Поле | Тип | Описание |
|---|---|---|
| `success_message` | `string` | Статус успешного выполнения (например, `Success`). |
| `form_errors` | `object \| null` | Ошибки формы/валидации (если есть). |
| `page_data.products.data` | `array` | Массив найденных товаров на текущей странице. |
| `page_data.products.rpag.page` | `number` | Текущая страница. |
| `page_data.products.rpag.total_count` | `number` | Общее число товаров (без учета пагинации). |
| `page_data.products.rpag.selected_count` | `number` | Число товаров после применения фильтров. |
| `page_data.products.rpag.pages` | `number` | Общее число страниц. |
| `spent` | `number` | Время обработки запроса (сек). |

## Структура `page_data`
| Поле | Тип | Назначение | Стабильность |
|---|---|---|---|
| `page_data.min_max` | `object` | Агрегаты диапазонов для фильтров (`price/weight/length/height/width`). | Средняя: в тестах часто пустые объекты (`{}`). |
| `page_data.variants` | `object` | Доступные значения вариантов/атрибутов для фильтрации. | Средняя: в тестах часто `{}`. |
| `page_data.selects` | `object` | Наборы значений для UI-фильтров (селекты). | Высокая: поле стабильно присутствует. |
| `page_data.selects.manufacture` | `array` | Список производителей для фильтра. | Средняя: часто пустой массив. |
| `page_data.selects.sellers` | `array` | Список продавцов для фильтра. | Средняя: часто пустой массив. |
| `page_data.selects.categories` | `array<object>` | Категории с локализацией и счетчиками. | Средняя: может быть пустым или содержать объекты. |
| `page_data.selects.measures` | `object` | Доп. агрегаты диапазонов для UI. | Средняя: в тестах часто пустые объекты внутри. |
| `page_data.selects.discounts` | `object` | Данные по скидкам (например, `any`). | Средняя. |
| `page_data.selects.raiting_above_45` | `number` | Счетчик товаров с рейтингом выше порога. | Средняя. |
| `page_data.products` | `object` | Результаты поиска и пагинация. | Высокая: базовая структура стабильно возвращается. |
| `page_data.products.data` | `array<object>` | Массив товаров на текущей странице. | Средняя: в тестах часто пустой. |
| `page_data.products.rpag` | `object` | Параметры пагинации (`page`, `pages`, `has_next` и др.). | Средняя: замечены несогласованности в отдельных полях. |

## Ошибки
| HTTP код | Когда возвращается (по тестам) | Как определить тип ошибки |
|---|---|---|
| `200` | И при успехе, и при большинстве ошибок валидации/парсинга | Проверять `form_errors`, `success_message`, `page_data` |
| `405` | При неверном методе (`GET /api/products/search`) | Стандартная ошибка метода |

Примечание: коды `400/401/422/500` для `POST /api/products/search` в текущих тестах не подтверждены.


## Реальные сценарии `form_errors` (по тестам в Postman)

### 1) Поисковая строка короче 2 символов или отсутствует
**Пример запроса:**
```json
{
  "filters": {
    "search_string": "c"
  },
  "paginate": {
    "page": 1,
    "pp_items": 15
  }
}
```

**Пример ответа:**
```json
{
  "form_errors": {
    "__all__": [
      {
        "message": "Please type at least 2 symbsols to search a product.",
        "code": ""
      }
    ]
  },
  "success_message": "Success",
  "page_data": null
}
```

### 2) `filters` передан как `null`
**Пример запроса:**
```json
{
  "filters": null,
  "paginate": {
    "page": 1,
    "pp_items": 15
  }
}
```

**Пример ответа:**
```json
{
  "form_errors": {
    "__all__": [
      {
        "message": "Parsing error",
        "code": ""
      }
    ]
  },
  "success_message": null,
  "page_data": null
}
```

### 3) Невалидный JSON / пустое тело запроса
**Пример ответа:**
```json
{
  "form_errors": {
    "__all__": [
      {
        "message": "Body Request Error",
        "code": ""
      }
    ]
  },
  "success_message": null,
  "page_data": null
}
```

### 4) `search_string` передан не строкой (например, числом)
**Пример запроса:**
```json
{
  "filters": {
    "search_string": 12345
  },
  "paginate": {
    "page": 1,
    "pp_items": 15
  }
}
```

**Пример ответа:**
```json
{
  "form_errors": {
    "__all__": [
      {
        "message": "Unexpected error",
        "code": ""
      }
    ]
  },
  "success_message": null,
  "page_data": null
}
```

## Что сейчас не валидируется (по тестам)
- `ordering: "random_sort"` проходит без ошибки.
- `categories: "10"` (строка вместо массива) проходит без ошибки.
- `price_currency: "USDTT"` проходит без ошибки.
- `price_from: "abc"` проходит без ошибки.
- `with_discount: "maybe"` проходит без ошибки.
- `variant_1: "123"` (строка вместо массива) проходит без ошибки.
- `page: 0` и `page: -1` не дают `form_errors`.
- `pp_items: "15"` и `pp_items: null` не дают `form_errors`.
- `paginate: null` и отсутствие `paginate` не дают `form_errors` (возвращается пустой `page_data`).
- `unknown_field` в `filters` игнорируется.

## Подтверждено тестами (важное)
- Endpoint доступен без авторизации (`No Auth`), успешный ответ возвращается без токена.
- `GET /api/products/search` возвращает `405`.
- Минимально стабильная валидация: `search_string` должен быть строкой длиной не менее 2 символов.
- При `search_string` не строка возвращается `Unexpected error` (вместо чистой ошибки валидации).
- При `filters` не-объект (`null` или `[]`) возвращается `Parsing error`.
- При невалидном JSON/неподходящем формате тела возвращается `Body Request Error`.
- Возможны несогласованные поля пагинации в ответе (`has_other_pages: true` при `pages: 1`, `next_page_number: true`).
- `search_string` длиной ~1000 символов принимается без ошибки.
- `pp_items: 10000` принимается без ошибки (лимит не обнаружен по одному запросу).
- Во многих тестах `products.data` пустой и `selected_count = 0`, поэтому влияние части фильтров на реальную выборку подтвердить не удалось.


## Рекомендации по валидации

### Для клиентов API
- Всегда передавайте `filters.search_string` строкой длиной не менее `2` символов, иначе вернется `form_errors.__all__`.
- Отправляйте JSON только в режиме `raw` с `Content-Type: application/json`, иначе возможен `Body Request Error`.
- Не полагайтесь на серверную валидацию типов для большинства полей: валидируйте на клиенте (`number`, `boolean`, `array`) до отправки.
- Для пагинации передавайте безопасные значения: `page >= 1`, `pp_items >= 1`, даже если сервер иногда принимает некорректные значения.
- Лишние поля в `filters` не использовать: сейчас они игнорируются, но это может измениться.
