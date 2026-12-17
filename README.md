# Практическая работа №12 — Одностраничное приложение на Vue 3 (Options API)

Интерактивный трекер учебных задач, разработанный на **Vue 3 (Options API)** с использованием сборщика **Vite**, декомпозицией на независимые компоненты, однонаправленным потоком данных (`props` / `emits`), асинхронной загрузкой данных и обработкой состояний интерфейса (`loading`, `error`, `empty`, `success`).

## Архитектура компонентов и поток данных

```text
App.vue (единый источник состояния: items, filters, currentState, selectedStatus, searchQuery)
 ├── ItemForm.vue       ──[emits: @create]──► добавление новой задачи после валидации
 ├── FilterPanel.vue    ◄─[props: filters, selectedStatus, searchQuery, sortBy]─
 │                      ──[emits: @update:status, @update:search, @update:sort, @reset]──►
 └── ItemList.vue       ◄─[props: items (filteredItems), selectedItemId]─
      └── ItemCard.vue  ◄─[props: item, isSelected]─ (v-for с :key="item.id")
                        ──[emits: @select, @cycle-status, @remove]──►
```

## Использование возможностей Vue 3 (Options API) в проекте

1. **`data()` — реактивное состояние компонента:**
   * В `App.vue` хранит массивы `items`, `filters`, `uiStates`, текущее состояние экрана `currentState` (`'loading' | 'error' | 'empty' | 'success'`), текст ошибки `errorMessage`, параметры фильтрации (`selectedStatus`, `searchQuery`, `sortBy`) и `selectedItemId`.
   * В `ItemForm.vue` хранит поля формы (`title`, `status`, `priority`) и объект ошибок валидации `errors`.
2. **`computed` — вычисляемые свойства (с кешированием):**
   * `activeItems` в `App.vue` возвращает пустой массив `` в режиме `'empty'` или полный список `this.items`.
   * `filteredItems` в `App.vue` автоматически фильтрует `activeItems` по статусу и поисковому запросу, а также сортирует по приоритету без изменения исходного массива.
   * `statusLabel` в `ItemCard.vue` преобразует машинный код статуса (`new`, `doing`, `done`) в читаемую подпись.
3. **`methods` — обработчики событий и бизнес-логика:**
   * `loadData()` в `App.vue` выполняет параллельную загрузку `items.json`, `filters.json` и `ui_states.json` через `fetch()` с проверкой `response.ok` и перехватом ошибок в `try / catch`.
   * `handleCreateItem()`, `handleCycleStatus()`, `handleRemoveItem()`, `handleSelectItem()` в `App.vue` обновляют состояние списка при получении событий от дочерних компонентов.
   * `validate()` и `handleSubmit()` в `ItemForm.vue` проверяют обязательные поля перед отправкой формы.
4. **`props` — передача данных от родителя к потомку:**
   * В `FilterPanel.vue`, `ItemList.vue` и `ItemCard.vue` описаны с указанием типов (`type: Array`, `String`, `Object`, `Number`, `Boolean`) и обязательности (`required: true`). Дочерние компоненты не мутируют входные `props`.
5. **`emits` — передача событий от потомка к родителю:**
   * Явно объявлены в каждом дочернем компоненте (`emits: ['create']` в `ItemForm.vue`, `emits: ['select', 'cycle-status', 'remove']` в `ItemCard.vue` и др.).
6. **`mounted()` — хук жизненного цикла:**
   * Вызывается в `App.vue` сразу после монтирования корневого компонента в DOM и запускает `this.loadData()`.

## Запуск и сборка проекта

```bash
# Установка зависимостей
npm install

# Запуск сервера для разработки
npm run dev

# Проверка production-сборки
npm run build
```

## Чек-лист самопроверки (10 сценариев)

1. При открытии страницы отображается состояние `loading`, затем загружаются данные из `/data/*.json` (`success`).
2. Переключение на состояние `error` показывает сообщение `"Test error"` и кнопку «Повторить загрузку».
3. Переключение на состояние `empty` показывает аккуратную заглушку пустого списка.
4. Вкладки статусов (`Все`, `Новые`, `В работе`, `Готово`) корректно фильтруют список карточек.
5. Поле поиска фильтрует задачи по названию без учёта регистра.
6. Сортировка по приоритету перестраивает порядок карточек без изменения исходных данных.
7. Клик по карточке выделяет её и отображает информацию о выбранной задаче в верхней панели.
8. Кнопка «Сменить статус» переключает статус задачи (`new` → `doing` → `done`) и обновляет счётчики.
9. Отправка формы с пустым названием не создаёт задачу и выводит сообщение об ошибке рядом с полем.
10. Команда `npm run build` выполняется без ошибок.
