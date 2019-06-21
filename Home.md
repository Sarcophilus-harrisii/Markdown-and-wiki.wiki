# Заголовки (Headers):
h1 или # h1
=
h2 или ## h2
-
### h3
#### h4
##### h5
###### h6
***

### Выделение - акценты (Emphasis):
1. ***Жирный шрифт*** __или жирный шрифт__
<br>
2. _**Наклонный жирный**_
<br>
3. _Наклонный шрифт_ *или наклонный шрифт* _djskdjsk_
<br>
4. ~~Strikethrough~~ или <del>Перечеркнутый текст</del>
<br>
5. Выделение в тексте (Inline code): `<div>`
6. Фрагмент типа `<pre>` :


        /fonts
        /images
        /js

7. Подсветка синтаксиса (Syntax highlighting)

7.1. HTML:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
7.2. CSS:
```css
h1 {
    font-size: 10px;
    color: #000000;
}
```
7.3. JS:
```javascript
function fancyAlert(arg) {
  if(arg) {
    $.facebox({div:'#foo'})
  }
}
```
8. Цитаты (Blockquotes):
> Текст цитаты
> продолжение текста
> цитаты.
>
> Завершение текста цитаты.
***
### Списки (Lists):
### (Unordered)
* Пункт 1
* Пункт 2
* Пункт 3
### (Ordered)
1. Пункт 1
2. Пункт 2
3. Пункт 3

### Перечень задач (Task Lists):
- [ ] Задание 1
- [x] Задание 2 (выполнено)
- [x] Задание 3 (выполнено)
- [x] Задание 4 (выполнено)
***

### Ссылки (Links):
[Сайт Гугл google.com](http://google.com)
<br>
или
<br>
<http://google.com>
<br>
или
<br>
http://github.com
***

### Изображения (Images):
![Машина](http://hq-wallpapers.ru/wallpapers/13/hq-wallpapers_ru_cars_60543_1920x1200.jpg)
***

### Таблицы (Tables):

Название файла  | Содержание файла
----------------|----------------------
style.css       | Пустой файл каскадной таблицы стилей, в который производится сборка необходимых стилей
reset.css       | Reset CSS от Эрика Мейера
normalize.css   | Нормалайзер CSS от Nicolas Gallagher
block.css       | Основные стили блоков системы
addition.css    | Дополнительные стили
fontawesome.css | Стили иконочного шрифта
layout.css      | Основные стили, применительно к определённому сайту
lightbox.css    | Стили лайтбокса, если таковой используется
index.html      | Индексный файл для проверки вносимых изменений
***

### Переход на новую строку:
`"Enter"` или тег `<br>`
***
### Абзацы:

Первый абзац
***
Второй абзац
***
Третий абзац
<hr>

### Эскейпинг или экранирование:
`\ ` - backslash - экранирует следующие спецсимволы:

            `
            ~
            *
            _
            }
            []
            ()
            #
            +
            -
            .
            !

***
### SHA references (SHA-1 hash GitHub)
    16c999e8c71134401a78d4d46435517b2271d6ac
    mojombo@16c999e8c71134401a78d4d46435517b2271d6ac
    mojombo/github-flavored-markdown@16c999e8c71134401a78d4d46435517b2271d6ac

### Username @mentions
    Имя пользователя @mentions
    Ввод символа @, сопровождаемый именем пользователя, уведомит этого человека о том,
    что он должен прийти и просмотреть комментарий.
    Это называется «@mention», потому что вы упоминаете человека.
    Вы также можете применять @mention команды внутри организации.

### Эмоции (Emoji):
[emoji-cheat-sheet](https://github.com/ikatyang/emoji-cheat-sheet/blob/master/README.md)
***
### [Первоисточник](https://guides.github.com/features/mastering-markdown/)
