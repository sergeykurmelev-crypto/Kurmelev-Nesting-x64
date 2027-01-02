# 🟢 Kurmelev-Nesting (x64)

Программа-макрос для автоматической раскладки векторных объектов, букв и рамок на лист в **CorelDRAW** с минимальным расходом материала и точным соблюдением зазора между деталями. Инструмент предназначен для подготовки файлов к лазерной резке, фрезеровке на станках с ЧПУ, плоттерной резке и гравировке. Макрос автоматически размещает векторные фигуры, кривые (включая текст) и рамки на листах, минимизируя расход материала и обеспечивая точный, заданный пользователем зазор между объектами.

* **Бесплатно и без интернета:** программа полностью бесплатная, не требует регистрации или ключей активации и работает локально на вашем компьютере без подключения к сети.

Версии начинаются с 2.7. Предыдущие тестировались в "в полевых условиях" и были нестабильны.
Просьба, при выявлении багов, связаться с автором по почте (отправлять проблемные моменты в раскладке, с указанием проблеммы внутри файла .CDR до 25 версии). **sergeykurmelev@gmail.com** 


---

<p align="right">
<sub><i>Автор: Курмелёв Сергей (Минск, Беларусь 2026–2027)</i></sub>
</p>

---
 🟢 Kurmelev-Nesting v.2.7 (x64)
---

<img width="258" height="472" alt="image" src="https://github.com/user-attachments/assets/2f8c470e-077e-46a7-a4f5-6af6ffa4e17d" /><img width="550" height="631" alt="Пример2_1" src="https://github.com/user-attachments/assets/6a02142e-00f5-4357-a378-9134faf5ba32" />



## 🟢 Системные требования

* **Операционная система:** Windows 7, Windows 10 или Windows 11 (только **x64**).
* **CorelDRAW:** версии от **2020 (v22)** до **2026+ (v27)** (только **x64**).
* **Компоненты системы:** пакет **Microsoft Visual C++ 2015–2022 Redistributable (x64)** (обычно уже установлен в Windows).

---

## 🟢 Установка и обновление

1. Скачайте актуальный установочный файл **`Kurmelev-Nesting-v.2.7-x64-Setup.exe`** из раздела **Releases**.
2. Закройте CorelDraw.
3. Запустите установщик.
4. Отметьте установленные версии CorelDRAW, к которым нужно подключить макрос, и нажмите **«Установить»** *(или **«Обновить»** поверх старой версии — ваши настройки и позиция окна сохранятся)*.
5. После завершения появится ярлык **Kurmelev-Nesting** на Рабочем столе, а также макрос **`KurmelevNesting.Run`** внутри CorelDRAW.
<img width="924" height="294" alt="УстОбн" src="https://github.com/user-attachments/assets/747f2117-3c3e-4097-8855-efef6a840e4d" />


---
### Как вывести кнопку на панель инструментов CorelDRAW
* Откройте **Инструменты → Параметры → Настройка → Команды → Макросы**, найдите **`KurmelevNesting.Run`** и перетащите на любую панель инструментов.
* Если в вашей сборке CorelDRAW отсутствует модуль VBA, просто запускайте программу с ярлыка на Рабочем столе — она автоматически подключится к открытому документу CorelDRAW.

---

## 🟢 Режимы укладки

| Режим | Назначение |
| :--- | :--- |
| **Стандартный (фигурный)** | Базовая точная раскладка фигурных деталей с заданным шагом угла и отступом между деталями. |
| **Плотно (разные детали)** | Максимально плотное заполнение листа разноразмерными фигурами. |
| **Уплотнить пазы (Текст / Е, Ш)** | Взаимное сцепление зубьев и пазов для букв и схожих контуров. |
| **Быстро (лазер / плоттер)** | Скоростная укладка с отступом от `0` до `1.0 мм` (включая `0 мм` впритык по одной линии реза без пересечений). |
| **По столбцам** | Быстрая гильотинная укладка прямоугольников полосами (1 проход фрезы) с опцией вложения рамок-матрёшек друг в друга. |

---

## 🟢 Дополнительные функции

* **Текст в кривые** — переводит выделенный текст в кривые, разделяет отдельные буквы и автоматически объединяет внутренние отверстия (`а`, `о`, `в`, `р`, `0` и др.) без запуска раскладки.
* **Копий** — задаёт итоговое количество комплектов выделенного набора деталей (`1` — только выделенные объекты; `N` — разложить ровно `N` полных комплектов).
* **Разрешить вложение** — укладывает мелкие детали внутрь отверстий и рамок крупных деталей.
* **Автоперенос рядов листов** — при ширине раскладки более `15 000 мм` (`15 м`) следующие листы автоматически переносятся новым рядом ниже.

---

## 🟢 Особенности работы

* Раскладываются только **векторные** объекты (растровые изображения не поддерживаются).
* Расчёт ведётся строго по **осевой (центральной) линии** контура без учёта толщины абриса и заливки.
* Сгруппированные объекты (`Ctrl + G`) обрабатываются как единая деталь.
* На время раскладки окно CorelDRAW временно блокируется от случайных кликов и прокрутки колёсика мыши, а сразу по завершении автоматически разблокируется.

---

## 🔴 Удаление программы (Uninstall_Kurmelev-Nesting.exe)

> [!CAUTION]
> Для полного удаления программы **Kurmelev-Nesting** и очистки всех её компонентов из **CorelDRAW** и Windows используется отдельная утилита **`Uninstall_Kurmelev-Nesting.exe`**.

### Что удаляет деинсталлятор
* Исполняемый файл программы, иконку и папку установки **Kurmelev-Nesting**.
* Ярлык программы с **Рабочего стола**.
* Встроенный VBA-модуль `KurmelevNesting` из глобального проекта `GlobalMacros` всех установленных версий **CorelDRAW 2020–2026+ (x64)**.

### Порядок удаления
1. Закройте окно программы **Kurmelev-Nesting** и CoreDraw, если они запущены.
2. Запустите файл **`Uninstall_Kurmelev-Nesting.exe`** и подтвердите удаление.
3. Дождитесь завершения очистки и сообщения об успешном удалении *(если в CorelDRAW установлен модуль VBA, утилита автоматически удалит модуль `KurmelevNesting` из него)*.
4. Если ранее вы выносили кнопку макроса на панель инструментов в самом **CorelDRAW**, удалите её вручную.

---

> [!TIP]
> ### Поддержать проект (Donate)
> Если вы считаете эту программу полезной, вы можете поддержать её дальнейшую разработку добровольным пожертвованием:
> * **Перевод на карту Белкарт (Беларусь и Россия):** `9112 3860 1194 1571` Siarhei K.
> * **USDT (сеть TRC-20 / TRON):** `TEkyXZEzYhKN1f3JXhuPz7bYrJ2hxjuiCS`

---
🌍 English Description

Kurmelev-Nesting v.2.7 (x64) is a free, standalone offline auto-nesting macro for CorelDRAW 2020–2026+ (x64) designed for laser cutting, CNC routing, plotters, and engraving. It automatically arranges vector shapes, text curves, and frames on sheets with minimal material waste and an exact guaranteed clearance gap.
Developer: Kurmelev Sergey, Belarus, 2027

Key Features

• 100% Free & Offline: No registration, no activation keys, and no internet connection required.
• True-Shape Nesting: Accurate layout of complex vector shapes with customizable step angle and clearance gap.
• Pocket Interlocking: Tight nesting of letters and slotted parts (E, W, U, etc.).
• Fast Laser / Plotter Mode: High-speed layout with 0 to 1.0 mm gap (including 0 mm edge-to-edge).
• Column Mode & Multi-Set Copies: Fast guillotine strip packing (with frame-in-frame nesting) and multi-set duplication.

System Requirements

• OS: Windows 7 / 10 / 11 (x64 only)
• Host Application: CorelDRAW 2020–2026+ (x64 only)
• Runtime: Microsoft Visual C++ 2015–2022 Redistributable (x64)

> [!NOTE]
> **English UI Version:** The current release features a Russian user interface. If there is community interest, an **English UI version** will be released! Feel free to star this repository or email your request directly to **sergeykurmelev@gmail.com**.

 ---

 
> [!TIP]
> ### Support the Project (Donate)
> If you find this program useful, you can support its further development with a voluntary donation:
> * **USDT (TRC-20 / TRON network):** `TEkyXZEzYhKN1f3JXhuPz7bYrJ2hxjuiCS`



