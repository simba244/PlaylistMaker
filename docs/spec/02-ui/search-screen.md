# Экран «Поиск» (SearchActivity)

## Макет

- Фон: `@color/background_settings_screen` (белый день / #1A1B22 ночь).
- Шапка 56 dp (`header_height`): стрелка назад (`arrow_back`, tint
  `@color/icon_settings`) + заголовок «Поиск» (`search_title`,
  YS Display Medium 22 sp).
- Контейнер поля поиска: 52 dp (`search_container_height`), боковые отступы 16 dp.
  Фон поля имеет отступы по 8 dp сверху и снизу.
- Поле поиска: 36 dp (`search_field_height`), фон
  `search_field_background` (скругление 8 dp, `#E6E8EB` день /
  `#FFFFFF` ночь). Лупа, `EditText` и крестик — дочерние элементы одного
  `FrameLayout`:
  - лупа `search.xml` 16 dp, tint `@color/search_field_hint` (серый днём, тёмный ночью);
  - `EditText` (`input_search`): hint `search_hint`,
    `inputType="text"`, `maxLines="1"`, шрифт YS Display Regular 16 sp,
    текст `@color/search_field_text`, hint `@color/search_field_hint`,
    прозрачный фон, область нажатия на всю высоту контейнера (52 dp),
    автозаполнение отключено;
  - крестик (`button_clear`) 16 dp, поверх правой части поля, по умолчанию
    `gone`. Tint — `@color/search_field_hint` (серый днём, тёмный ночью).
    Область нажатия — 40 dp в ширину и на всю высоту поля (36 dp).
    У `EditText` зарезервировано место по краям для обеих иконок.

## Логика

- Стрелка назад — `finish()`.
- `TextWatcher`: в `onTextChanged` крестик виден, только если запрос
  не пустой. Заглушка `TODO` для будущего поиска.
- Тап по крестику: очистить поле, скрыть клавиатуру
  (`InputMethodManager.hideSoftInputFromWindow`); крестик скрывается
  сам через `TextWatcher`.
- Тап по полю — клавиатура появляется системой, обработка не нужна.
- Поворот экрана: запрос сохраняется через
  `onSaveInstanceState`/`onRestoreInstanceState` (ключ
  `SEARCH_QUERY_KEY`, см. `docs/rules/0009-instance-state.md`).

## Кейсы (из домашки)

- Пустой запрос → виден hint «Поиск», крестик скрыт.
- Непустой запрос → крестик виден.
- Тап по крестику → поле пустое, клавиатура скрыта, крестик скрыт.
- Ночной режим: экран тёмный, поле белое, текст в поле тёмный.

## Учебный список треков

Под поиском с отступом 16 dp отображается RecyclerView из пяти Track,
заданных в домашнем задании. Список виден сразу и сохраняется при вводе и
очистке запроса. Поиск и переход по нажатию на трек появятся в следующих заданиях.
Спецификация и объяснение реализации находятся в ../04-track-list-sdd.md.
