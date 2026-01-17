# 📊 Сводка по логированию

## ✅ Что добавлено

### 1. Middleware для логирования всех обновлений
- **Файл:** `utils/logging_middleware.py`
- **Функция:** Автоматически логирует все входящие сообщения, callback queries и другие обновления
- **Поля:** user_id, username, chat_id, message_type, is_command, command, text_preview, callback_data

### 2. Детальное логирование в обработчиках

#### `handlers/start.py`
- ✅ `/start` - логирование запуска, загрузки проекта, ошибок
- ✅ `/help` - логирование запроса справки
- ✅ Меню проектов - логирование открытия меню
- ✅ Главное меню - логирование возврата в меню

#### `handlers/expense.py`
- ✅ Входящие текстовые сообщения - парсинг, валидация
- ✅ Команда `/add` - начало, валидация, успех/ошибка
- ✅ Ввод суммы - валидация, ошибки формата
- ✅ Выбор категории - валидация, неверные категории
- ✅ Добавление расхода - успех/ошибка с контекстом
- ✅ Отмена операций - логирование отмены

#### `handlers/export.py`
- ✅ Команда `/export` - начало, параметры
- ✅ Экспорт данных - начало, успех, ошибки, отсутствие данных
- ✅ Получение годов - успех, пустой результат
- ✅ Callback queries - обработка нажатий кнопок

#### `handlers/stats.py`
- ✅ Команда `/month` - запрос, успех, пустые данные
- ✅ Создание графиков - успех, ошибки
- ✅ Длительность операций

#### `handlers/project.py`
- ✅ Создание проекта - начало, успех, ошибки, валидация
- ✅ Список проектов - успех, пустой список
- ✅ Выбор проекта - успех, ошибки
- ✅ Удаление проекта - успех, ошибки

### 3. Логирование в утилитах

#### `utils/excel.py`
- ✅ `add_expense` - начало, успех, ошибки с контекстом
- ✅ `get_month_expenses` - успех, пустые данные, ошибки
- ✅ `get_category_expenses` - успех, пустые данные, ошибки
- ✅ `get_all_expenses` - успех, пустые данные, ошибки
- ✅ `get_day_expenses` - успех, пустые данные, ошибки
- ✅ `set_budget` - успех, ошибки

#### `utils/db.py`
- ✅ Инициализация пула - начало, успех, длительность
- ✅ Закрытие пула - начало, успех
- ✅ `execute` - операции с таблицей, длительность, фильтрация служебных операций
- ✅ `fetch` - операции выборки, длительность, количество строк

#### `utils/helpers.py`
- ✅ Ошибки получения статуса бюджета

#### `utils/visualization.py`
- ✅ Ошибки получения данных бюджета

### 4. Обработка ошибок
- ✅ Глобальный обработчик ошибок в `main.py`
- ✅ Логирование всех исключений с полным контекстом
- ✅ Логирование ошибок Telegram API

## 📋 Типы событий

### Входящие обновления
- `message_received` - текстовое сообщение
- `callback_received` - callback query
- `update_received` - другое обновление

### Команды
- `command_executed` - команда выполнена
- `command_start` - начало команды
- `command_success` - успешное выполнение
- `command_error` - ошибка выполнения

### Валидация
- `invalid_amount_format` - неверный формат суммы
- `invalid_amount` - невалидная сумма
- `invalid_category_selected` - неверная категория
- `invalid_command_format` - неверный формат команды
- `amount_validated` - сумма валидирована
- `category_validated` - категория валидирована

### Операции
- `expense_added` - расход добавлен
- `add_expense_start` - начало добавления
- `add_expense_success` - успешное добавление
- `add_expense_error` - ошибка добавления
- `project_create_success` - проект создан
- `export_success` - экспорт успешен
- `month_stats_sent` - статистика отправлена

### Отсутствие данных
- `month_stats_empty` - нет данных за месяц
- `get_month_expenses_empty` - пустой результат
- `export_no_data` - нет данных для экспорта
- `project_list_empty` - нет проектов

### Ошибки
- `error_occurred` - произошла ошибка
- `critical_error` - критическая ошибка
- `telegram_error` - ошибка Telegram API
- `db_fetch_error` - ошибка выборки из БД
- `db_execute_error` - ошибка выполнения запроса

## 🎯 Результат

Теперь в логах вы увидите:

1. **Каждое входящее сообщение** с деталями
2. **Каждую команду** с параметрами
3. **Каждую операцию** с контекстом (user_id, project_id, amount, etc.)
4. **Каждую ошибку** с полным traceback и контекстом
5. **Валидацию** - почему операция не прошла
6. **Отсутствие данных** - когда и почему нет данных
7. **Производительность** - длительность операций

## 📊 Примеры

### Добавление расхода
```
[timestamp] INFO [telegram.updates] message_received user_id=123 command=/add
[timestamp] INFO [handlers.expense] command_executed command=add user_id=123
[timestamp] INFO [handlers.expense] amount_input_received user_id=123 input_text=100
[timestamp] INFO [handlers.expense] amount_validated user_id=123 amount=100.0
[timestamp] INFO [handlers.expense] category_validated user_id=123 category=продукты amount=100.0
[timestamp] INFO [utils.excel] add_expense_start user_id=123 amount=100.0 category=продукты
[timestamp] INFO [utils.excel] add_expense_success user_id=123 duration=0.025
[timestamp] INFO [handlers.expense] expense_added user_id=123 amount=100.0 category=продукты
```

### Ошибка валидации
```
[timestamp] INFO [handlers.expense] invalid_amount_format user_id=123 input_text=abc reason=not_a_number
[timestamp] INFO [handlers.expense] invalid_category_selected user_id=123 category=неправильная reason=category_not_in_list
```

### Отсутствие данных
```
[timestamp] INFO [handlers.stats] month_stats_empty user_id=123 month=1 year=2026
[timestamp] INFO [utils.excel] get_month_expenses_empty user_id=123 month=1 year=2026
```

## 🔍 Анализ

Теперь можно легко:
- Отследить путь выполнения любой операции
- Найти причину ошибки
- Понять почему нет данных
- Измерить производительность
- Проанализировать использование команд

