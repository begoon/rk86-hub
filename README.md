# Всё, что вы когда-либо хотели знать про Радио-86РК и его клоны

Список "живой" и постоянно обновляется. Принимаются пул-реквесты.

## Эмуляторы

### rk86.ru

[rk86.ru](https://rk86.ru) - Онлайновый эмулятор Александра Дёмина. Поддерживает только Радио-86РК, включая цвет.

[![rk86.ru](assets/rk86.png)](https://rk86.ru)

Интегрированы:

- отладчик
- ассемблер (asm8)
- компилятор C (порт c8080)
- компилятор PL/M-80
- визуализатор магнитофонных записей РК
- [веб-компонента](https://rk86.ru/web/) для встраивания эмулятора в другие сайты
- снапшоты

npm пакеты:

- [npx rk86](https://www.npmjs.com/package/rk86) - эмулятор rk86 для терминала
- [веб-компонента &lt;radio86-emulator&gt;](https://www.npmjs.com/package/radio86-emulator)

Исходники: <https://github.com/begoon/rk86-js>

### 86rk.ru

[86rk.ru](https://86rk.ru) - Онлайновый эмулятор Виталия Поединка. Поддерживает несколько клонов Радио-86РК, включая цвет.

[![86rk.ru](assets/86rk.png)](https://86rk.ru)

Интегрированы:

- отладчик
- дизассемблер
- редактор знакогенератора

Исходники: <https://github.com/radio-86rk/86rk.ru>

## emu80

[emu80.org](https://online.emu80.org) - Открытый мультиплатформенный эмулятор Виктора Пыхонина для старых советских бытовых компьютеров: «Радио-86РК», «Апогей», «Партнёр», «Микроша», «Микро-80», «ЮТ-88», «Электроника КР-04», «Орион-128», «Специалист», «Эврика», «Лик», «Специалист-MX», «Сура», «Веста», «Хобби», «Вектор-06Ц», «Львов», «Корвет».

[![emu80](assets/emu80.png)](https://online.emu80.org)

Исходники: <https://github.com/vpyk/emu80v4>

## Radio86RK Emulator

[Radio86RK Emulator](https://github.com/Alumolin/Radio86RK-Emulator) — настольный эмулятор «Радио-86РК» для Windows 11 x64 на C++20. Исполняет оригинальный «МОНИТОР» и машинный код КР580ВМ80А. Есть виртуальная клавиатура РК, отладчик с дизассемблером и примеры запуска программ и игр.

[Выпуски](https://github.com/Alumolin/Radio86RK-Emulator/releases) · [Руководство](https://github.com/Alumolin/Radio86RK-Emulator/blob/main/README_RU.md)

## Монитор

- <https://rk86.ru/monitor> - интерактивный справочник по [каноническому Монитору 32КБ](https://github.com/begoon/rk86-monitor)
- <https://github.com/radio-86rk/MONITOR> - Монитор для разных версий компьютера "Радио-86РК" от Виталия Поединка

## Программные средства

- <https://github.com/begoon/asm8> - универсальный ассемблер для i8080
- <https://github.com/alexey-f-morozov/c8080> - компилятор С Алексея Морозова
- <https://github.com/begoon/c8080-js> - порт компилятора c8080 в Typescript
- <https://github.com/begoon/plm80> - компилятор PL/M-80
- <https://github.com/begoon/i8080-core> - Intel 8080 (KR580VM80A) microprocessor core model in C
- <https://github.com/begoon/i8080-js> - Intel 8080 (KR580VM80A) microprocessor in JavaScript

## Игры с исходными текстами

- [Volcano](https://github.com/begoon/volcano) - восстановление и ремейк игры "Volcano"
- [Лестница](https://github.com/begoon/lestnica) - восстановление игры "Лестница"
- [Диверсант](https://github.com/begoon/diverse) - восстановление игры "Диверсант"
- [Алмаз](https://github.com/begoon/aliaz1) - восстановление игры "Алмаз"
- [ПВО](https://github.com/begoon/pvo) - восстановление игры "ПВО"
- [Клад](https://github.com/begoon/klad) - восстановление игры "Клад"
- [Space](https://github.com/begoon/space) - восстановление игры "SPACE"
- [chars](https://github.com/begoon/rk86-maximite/tree/master/programs/chars) - печать символов знакогенератора РК
- [sokoban](https://github.com/begoon/rk86-maximite/tree/master/programs/sokoban) - игра Сокобан

[Skills для Claude Code](https://github.com/begoon/rk86-reverse) для дизассемблирования программ для РК.

## Статьи из журнала «Радио»

[articles.rk86.ru](https://articles.rk86.ru) - все статьи о Радио-86РК из журнала «Радио» (1986–1997) с полнотекстовым поиском: схемы, доработки, программы и листинги. Коды программ из статей можно скачать (.bin, .rkr) и одной кнопкой запустить в эмуляторе [rk86.ru](https://rk86.ru); контрольные суммы проверены по таблицам из статей.

## Документация

- Книга [Зеленко Г., Панов С., Попов С., "Домашний компьютер"](https://github.com/begoon/rk86-js/blob/master/info/%D0%97%D0%B5%D0%BB%D0%B5%D0%BD%D0%BA%D0%BE%20%D0%93.%2C%20%D0%9F%D0%B0%D0%BD%D0%BE%D0%B2%20%D0%A1.%2C%20%D0%9F%D0%BE%D0%BF%D0%BE%D0%B2%20%D0%A1.%2C%20%D0%94%D0%BE%D0%BC%D0%B0%D1%88%D0%BD%D0%B8%D0%B9%20%D0%BA%D0%BE%D0%BC%D0%BF%D1%8C%D1%8E%D1%82%D0%B5%D1%80.pdf)
- [Справочник программиста для РК](https://github.com/begoon/rk86-js/blob/master/info/RK86.md)
- [intel8080.com](https://intel8080.com) - Интерактивный справочник по мнемоникам Intel 8080
- [Микросхемы РК](https://github.com/begoon/rk86/tree/master/%D0%9C%D0%B8%D0%BA%D1%80%D0%BE%D1%81%D1%85%D0%B5%D0%BC%D1%8B)
- [Полезные таблицы](https://github.com/begoon/rk86/tree/master/%D0%A2%D0%B0%D0%B1%D0%BB%D0%B8%D1%86%D1%8B)

## Прочее

- [TTF шрифт для Радио-86РК](https://github.com/begoon/rk86-font) (TTF, SVG)
- [РК на железе Maximite](https://github.com/begoon/rk86-maximite)
- [Форум по Радио-86РК](http://www.nedopc.org/forum/viewforum.php?f=93&sid=8230e7f4261f34dd63b1ab9a409439f8) на nedopc.org
