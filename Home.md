# FSM - Швейцарский нож для диагностики Linux

FSM (Ferrix System Monitor) - [my](https://github.com/mskrasnov/) pet-project. It's a free/libre program for gathering information about the software and hardware of computers running the Linux OS. Consider is a somewhat stripped-down alternative to Hardinfo, but implemented with a different technology stack.

The upcoming `v0.4.0` version plans to add:

- [X] RAM, swap usage and CPU utilization charts;
- [ ] Information about mounted filesystems;
- [ ] Information about desktop environment;
- [ ] More DMI system information;

![](screens/screen1.png)

## Comparative Analyzis of FSM and Hardinfo

### Technology stack

| Criterion             | FSM                     | Hardinfo   |
|----------------------:|-------------------------|------------|
| Programming language  | Rust                    | C          |
| GUI Framework         | [iced](https://iced.rs) | GTK (2, 3) |
| Internationalization  | fluent                  | gettext    |
| `systemd` support     | Display of systemd services list | Display of OS boot list |
| External dependencies | Aims to minimize external dependencies, active use of static linking | Has some external dependencies (for reading DMI, EDID data, etc.), active use of dynamic linking |

### Functionality

**Hardware:**

| Function       | FSM    | Hardinfo |
|---------------:|--------|----------|
| Processors     | +      | +        |
| RAM            | +      | +[^1]    |
| Storage        | - [^2]  | +        |
| PCI Devices    | - [^3]  | +        |
| USB Devices    | -[^4]  | +        |
| Printers       | -      | +        |
| Laptop battery | +      | +[^5]    |
| Sensors        | -[^6]  | +        |
| DMI Tables     | +[^7]  | +[^8]    |
| EDID Data      | +      | +        |
| Network        | -[^9]  | +        |
| Audio          | -[^10] | +        |
| Video          | -[^11] | +        |
| Input Devices  | -[^12] | +        |
|----------------|--------|----------|
| **Total:**     | 5      | **11**   |

In addition to displaying "dry" data, FSM also has a separate "System Monitor" page showing CPU usage charts (separately for each CPU Core), RAM usage, and swap usage (separately for each swap file or partition). Harindfo has something similar, but on my system these charts don't work correctly. Moreover, in FSM they looks better.

![](screens/sysmon.png)

**Software:**

| Функция | FSM    | Hardinfo |
|--------:|--------|----------|
| Установленная ОС | + | + |
| Ядро Linux | + | + |
| Модули ядра | + | + |
| Системный менеджер | + | - (только список запусков ОС) |
| Список пользователей | + | + |
| Список групп | + | + |
| Переменные окружения | + | + |
| Установленное ПО | - ([#16](https://github.com/mskrasnov/Ferrix/issues/16)) | - |
| Средства разработки | - ([#17](https://github.com/mskrasnov/Ferrix/issues/17)) | + |
| Информация о рабочем окружении | - ([#22](https://github.com/mskrasnov/Ferrix/issues/22)) | + |

**Бенчмарки:**

> В принципе, Hardinfo поддерживает огромное число бенчмарков, так что если вам нужны именно они, то рекомендую использовать именно Hardinfo. Тем не менее, в Ferrix когда-нибудь в будущем я планирую добавить поддержку внешнего инструмента: [`sysbench`](https://github.com/akopytov/sysbench). Несмотря на то, что я дал себе слово по минимуму использовать внешние зависимости (динамические библиотеки или отдельные программы), для этого компонента думаю сделать исключение.
>
> Или же вообще не стоит добавлять в Ferrix поддержку бенчмарков?

| Функция | FSM | Hardinfo |
|--------:|--------|----------|
| Тестирование процессора и ОЗУ с помощью `sysbench` | - (думаю над добавлением поддержки, но обещать не могу) | + |
| Всё остальное | - (нет и не планируется) | + |

---

### Примечания

[^1]: Некоторые данные отображает некорректно, да и в целом интерфейс просмотра информации об ОЗУ крайне ужасен и неудобен.

[^2]: см. issue [#7](https://github.com/mskrasnov/FSM/issues/7)

[^3]: см. issue [#8](https://github.com/mskrasnov/FSM/issues/8)

[^4]: см. issue [#9](https://github.com/mskrasnov/FSM/issues/9)

[^5]: Некоторые данные отображает некорректно.

[^6]: см. issue [#11](https://github.com/mskrasnov/FSM/issues/11)

[^7]: Не все данные отображаются в GUI, см. issue [#1](https://github.com/mskrasnov/FSM/issues/1).

[^8]: Отображаются далеко не все данные.

[^9]: см. issue [#18](https://github.com/mskrasnov/FSM/issues/18)

[^10]: см. issue [#19](https://github.com/mskrasnov/FSM/issues/19)

[^11]: см. issue [#20](https://github.com/mskrasnov/FSM/issues/20)

[^12]: см. issue [#21](https://github.com/mskrasnov/FSM/issues/21)
