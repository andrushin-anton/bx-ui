# UI Buttons

Библиотека кнопок для Bitrix Framework, предоставляющая единообразный API для создания различных типов кнопок с поддержкой состояний, стилей и предустановок.

## Установка

```javascript
import { Button } from 'ui.buttons';
```

## Основные компоненты

### Button

Базовый класс для создания кнопок.

```javascript
const button = new Button({
  text: 'Сохранить',
  color: Button.Color.SUCCESS,
  onclick: (btn) => {
    btn.setState(Button.State.CLOCKING);
    // выполнение действия
    btn.setState(null);
  }
});
```

#### Параметры конструктора (ButtonOptions)

- `text` (string) - текст кнопки
- `color` (ButtonColor) - цвет кнопки
- `size` (ButtonSize) - размер кнопки
- `icon` (ButtonIcon) - иконка
- `state` (ButtonState) - состояние кнопки
- `style` (ButtonStyle) - стиль кнопки
- `tag` (ButtonTag) - HTML-тег
- `onclick` (Function) - обработчик клика
- `disabled` (boolean) - отключена ли кнопка

#### Методы

- `setState(state: ButtonState | null)` - установить состояние кнопки
- `setDisabled(disabled: boolean)` - включить/отключить кнопку
- `render()` - получить DOM-элемент кнопки

### SplitButton

Кнопка с выпадающим меню.

```javascript
const splitButton = new SplitButton({
  text: 'Действие',
  color: Button.Color.PRIMARY,
  subButtons: [
    new SplitSubButton({
      text: 'Опция 1',
      onclick: () => {}
    }),
    new SplitSubButton({
      text: 'Опция 2',
      onclick: () => {}
    })
  ]
});
```

## Перечисления

### Button.Color

Доступные цвета кнопок:
- `SUCCESS` - зеленый (для подтверждающих действий)
- `PRIMARY` - основной цвет
- `DANGER` - красный (для опасных действий)
- `SECONDARY` - вторичный цвет
- `LIGHT` - светлый
- `LINK` - как ссылка

### Button.State

Состояния кнопки:
- `CLOCKING` - процесс загрузки (показывает анимацию)
- `DISABLED` - отключено
- `WAITING` - ожидание

### Button.Size

Размеры кнопок:
- `SMALL` - маленькая
- `MEDIUM` - средняя (по умолчанию)
- `LARGE` - большая
- `EXTRA_SMALL` - очень маленькая

### Button.Style

Стили кнопок:
- `FILLED` - заливка
- `OUTLINE` - контур
- `PLAIN` - без обводки

### Button.Tag

HTML-теги для кнопок:
- `BUTTON` - `<button>` (по умолчанию)
- `A` - `<a>`
- `SPAN` - `<span>`

## Предустановленные кнопки

Готовые кнопки с настроенными стилями и текстами:

```javascript
import { 
  AddButton,      // Добавить
  ApplyButton,    // Применить
  CancelButton,   // Отменить
  CloseButton,    // Закрыть
  CreateButton,   // Создать
  SaveButton,     // Сохранить
  SendButton,     // Отправить
  SettingsButton  // Настройки
} from 'ui.buttons';

const saveBtn = new SaveButton({
  onclick: () => {
    // действие сохранения
  }
});
```

### Предустановленные SplitButton

```javascript
import {
  AddSplitButton,
  ApplySplitButton,
  CancelSplitButton,
  CloseSplitButton,
  CreateSplitButton,
  SaveSplitButton,
  SendSplitButton
} from 'ui.buttons';
```

## ButtonCounter

Счетчик для отображения на кнопке.

```javascript
import { ButtonCounter, ButtonCounterColor, ButtonCounterSize } from 'ui.buttons';

const counter = new ButtonCounter({
  value: 5,
  color: ButtonCounterColor.SUCCESS,
  size: ButtonCounterSize.MEDIUM
});

const button = new Button({
  text: 'Уведомления',
  counter: counter
});
```

### ButtonCounterColor

- `SUCCESS` - зеленый
- `DANGER` - красный
- `PRIMARY` - основной

### ButtonCounterSize

- `SMALL` - маленький
- `MEDIUM` - средний
- `LARGE` - большой

## ButtonManager

Менеджер для управления группой кнопок.

```javascript
import { ButtonManager } from 'ui.buttons';

const manager = new ButtonManager();
manager.addButton(button1);
manager.addButton(button2);
manager.disableAll(); // отключить все кнопки
manager.enableAll();  // включить все кнопки
```

## Пример использования с Popup

```javascript
import { Popup } from 'main.popup';
import { Button } from 'ui.buttons';
import { Loc } from 'main.core';

const popup = new Popup({
  titleBar: 'Подтверждение',
  content: 'Вы уверены?',
  buttons: [
    new Button({
      text: Loc.getMessage('ACCEPT'),
      color: Button.Color.SUCCESS,
      onclick: (button) => {
        button.setState(Button.State.CLOCKING);
        performAction()
          .then(() => {
            popup.close();
            button.setState(null);
          })
          .catch((err) => {
            console.error(err);
            button.setState(null);
          });
      }
    })
  ]
});
```

## Интерфейсы TypeScript

Библиотека предоставляет TypeScript типы:

```typescript
import type { 
  ButtonOptions,
  BaseButtonOptions,
  SplitButtonOptions,
  SplitSubButtonOptions,
  ButtonCounterOptions
} from 'ui.buttons';
```

## Зависимости

- `ui.icon-set.outline` - набор иконок (outline)
- `ui.icon-set.main` - основной набор иконок
- `ui.cnt` - компоненты счетчиков

## Рекомендации

- Используйте `Button.State.CLOCKING` для индикации асинхронных операций
- Всегда сбрасывайте состояние кнопки после завершения операции
- Для однотипных действий используйте предустановленные кнопки
- Используйте `Button.Color.DANGER` для потенциально опасных действий (удаление, отмена)
- Используйте `Button.Color.SUCCESS` для подтверждающих действий (сохранить, применить)