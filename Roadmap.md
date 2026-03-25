
```mermaid
flowchart TB
classDef open fill:#2da44e,color:#fff,stroke:#fff
classDef closed fill:#57606a,color:#fff,stroke:#fff

subgraph M4 ["v0.9.2 (2026-03-31)"]
  style M4 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
  I27("Поменять created_d1 на updated_since"):::closed
  I15("Приоритет самым залайканым"):::closed
  I13("Добавить перегрузку иконок"):::closed
  I12("Перейти на Markdown"):::closed
  I11("Шаблонизация"):::closed
  I7("Настройка шаблона сообщения"):::closed
  I6("Учет видов"):::closed
  I1("Переписать README"):::closed
end

subgraph M5 ["v0.9.4 (2026-03-31)"]
  style M5 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
  I30("Обрабатывать ошибку парсинга дат"):::open
  I28("Капитализация для английских названий"):::open
end

subgraph M2 ["v1.0 (2026-06-30)"]
  style M2 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
  I29("Выбор способа отсечки"):::open
  I24("Внутренняя документация"):::open
  I21("Выделить чистую логику, написать на нее модульные тесты."):::open
  I20("Нотификация и управление ею"):::open
  I16("Соединить логирование и нотификацию"):::open
  I8("В нотификациях админу тегать канал"):::open
end

subgraph M3 ["v1.2 (2026-12-31)"]
  style M3 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
  I26("Осмысленные исключения"):::open
  I25("Дополнительный котроль конфига"):::open
  I23("Наконец, написать тесты, работающие и с сетью, ограничить их запуск."):::open
  I22("Выделить локальную логику #40;только файлы без сети#41;, написать тесты на нее."):::open
  I19("Реализовать запланированные публикации"):::closed
end

I2("Тестирование"):::open

I12 --> I11
I6 --> I7
I6 --> I1
I15 --> I1

I16 --> I20
I13 --> I7
I12 --> I7
I11 --> I7
I8 --> I20

M4 ==> M5
M5 ==> M2
M2 ==> M3

linkStyle 0 stroke:#000000,stroke-width:1px
linkStyle 1 stroke:#000000,stroke-width:1px
linkStyle 2 stroke:#000000,stroke-width:1px
linkStyle 3 stroke:#000000,stroke-width:1px

linkStyle 4 stroke:#0366d6,stroke-width:2px
linkStyle 5 stroke:#0366d6,stroke-width:2px
linkStyle 6 stroke:#0366d6,stroke-width:2px
linkStyle 7 stroke:#0366d6,stroke-width:2px
linkStyle 8 stroke:#0366d6,stroke-width:2px

linkStyle 9 stroke:#666666,stroke-width:4px
linkStyle 10 stroke:#666666,stroke-width:4px
linkStyle 11 stroke:#666666,stroke-width:4px

%% Clickable links
click M4 href "https://github.com/inat-get/inat-channel/milestone/4"
click I27 href "https://github.com/inat-get/inat-channel/issues/27"
click I15 href "https://github.com/inat-get/inat-channel/issues/15"
click I13 href "https://github.com/inat-get/inat-channel/issues/13"
click I12 href "https://github.com/inat-get/inat-channel/issues/12"
click I11 href "https://github.com/inat-get/inat-channel/issues/11"
click I7 href "https://github.com/inat-get/inat-channel/issues/7"
click I6 href "https://github.com/inat-get/inat-channel/issues/6"
click I1 href "https://github.com/inat-get/inat-channel/issues/1"
click M5 href "https://github.com/inat-get/inat-channel/milestone/5"
click I30 href "https://github.com/inat-get/inat-channel/issues/30"
click I28 href "https://github.com/inat-get/inat-channel/issues/28"
click M2 href "https://github.com/inat-get/inat-channel/milestone/2"
click I29 href "https://github.com/inat-get/inat-channel/issues/29"
click I24 href "https://github.com/inat-get/inat-channel/issues/24"
click I21 href "https://github.com/inat-get/inat-channel/issues/21"
click I20 href "https://github.com/inat-get/inat-channel/issues/20"
click I16 href "https://github.com/inat-get/inat-channel/issues/16"
click I8 href "https://github.com/inat-get/inat-channel/issues/8"
click M3 href "https://github.com/inat-get/inat-channel/milestone/3"
click I26 href "https://github.com/inat-get/inat-channel/issues/26"
click I25 href "https://github.com/inat-get/inat-channel/issues/25"
click I23 href "https://github.com/inat-get/inat-channel/issues/23"
click I22 href "https://github.com/inat-get/inat-channel/issues/22"
click I19 href "https://github.com/inat-get/inat-channel/issues/19"
click I2 href "https://github.com/inat-get/inat-channel/issues/2"
```
