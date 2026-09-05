
```mermaid
flowchart TB
classDef open fill:#2da44e,color:#fff,stroke:#fff
classDef closed fill:#57606a,color:#fff,stroke:#fff

subgraph M5 ["v0.9.4 (2026-05-31)"]
  style M5 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
  I42("Когда нечего постить, не чистятся устаревшие"):::closed
  I35("Разобрать проблему"):::closed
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
  I2("Тестирование"):::open
end

I51("Missing debug logging for observation selection — hard to troubleshoot selection logic"):::open
I50("Critical: Unreliable lock mechanism with fixed 5-minute TTL can cause data corruption"):::open
I49("Asymmetric behavior in unique_taxon:priority mode causes unpredictable pool management"):::open
I48("Atomic file writes needed to prevent corruption during save"):::open
I47("Date parsing errors silently replaced with Date.today — masks data corruption"):::open
I46("Missing environment variable validation causes silent failures in notifications"):::open
I45("Missing schema validation for iNaturalist API responses — silent nulls on breaking changes"):::open

I23 --> I2
I22 --> I2
I16 --> I20
I8 --> I20

M5 ==> M2
M2 ==> M3

linkStyle 0 stroke:#0366d6,stroke-width:2px
linkStyle 1 stroke:#0366d6,stroke-width:2px
linkStyle 2 stroke:#0366d6,stroke-width:2px
linkStyle 3 stroke:#0366d6,stroke-width:2px

linkStyle 4 stroke:#666666,stroke-width:4px
linkStyle 5 stroke:#666666,stroke-width:4px

%% Clickable links
click M5 href "https://github.com/inat-get/inat-channel/milestone/5"
click I42 href "https://github.com/inat-get/inat-channel/issues/42"
click I35 href "https://github.com/inat-get/inat-channel/issues/35"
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
click I2 href "https://github.com/inat-get/inat-channel/issues/2"
click I51 href "https://github.com/inat-get/inat-channel/issues/51"
click I50 href "https://github.com/inat-get/inat-channel/issues/50"
click I49 href "https://github.com/inat-get/inat-channel/issues/49"
click I48 href "https://github.com/inat-get/inat-channel/issues/48"
click I47 href "https://github.com/inat-get/inat-channel/issues/47"
click I46 href "https://github.com/inat-get/inat-channel/issues/46"
click I45 href "https://github.com/inat-get/inat-channel/issues/45"
```
