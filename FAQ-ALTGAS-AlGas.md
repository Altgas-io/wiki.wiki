## FAQ: Какие задачи потенциально могут стать "альтернативным газом" AlGas

### Пример 1
**ALTGAS: Газ "проверки подлинности картин и произведений искусства"**

✔️ **Спрос:**

"**Эксперт: есть все основания предполагать, что действует некая ОПС из чиновников и сотрудников крупнейших музеев России по продаже произведений искусств.**
Необходим полный аудит основных фондов музеев и **проверка картин на подлинность**.

В последние годы на черном рынке увеличилось количество предложений на картины, которые значатся в музейных фондах."

✔️ **Пример** [решения](https://github.com/Altgas-io/wiki/wiki/ALTGAS-Deep-ONTO-for-ALSEARCH-R&D) на ALTGAS 

- картина Леонардо Да Винчи.

Структура картины "**Мона Лиза**" (**сфумато "sfumato" Леонардо Да Винчи** и бесконечная онтологичность частных особенностей картины) становится состоянием, сохраняемым в Блокчейне.

Это эквивалентно работе экспертов аукциона по проверке подлинности.

Только несколько "посвященных людей" на основе максимального числа "тайн" картины могут выработать принадлежность (критерий принадлежности к Леонардо). В ALTGAS можно использовать тот же фундаментальный принцип.

Но в ALTGAS такое "состояние" сохраняется через контейнер VM, одновременно становясь удобной матрицей для вычислений.

**Принцип для консенсуса:**

Если ты знаешь всю "атомную структуру" объекта - ты являешься владельцем в глазах окружающих. "Атомная структура" кодируется через VM, путем отображений.

***

### Пример 2

**Tanner design flow for automotive IC design (specialized AI chips, smart sensor systems)**

✔️

"LiDAR sensors with **specialized AI chips** for object identification are fascinating. But “simple” smart sensor systems, like passenger airbag deployment systems, are also key to autonomous drive vehicles. A typical trait of a smart sensor system is that the sensing device is implemented using MEMS and the rest of the circuitry is an analog/mixed-signal (AMS) design implemented in a CMOS technology.

**Tanner design flow unites these domains for automotive IC design** "

***
### Пример 3
**Поиск инопланетных техносигнатур**

✔️

"Группа ученых из Калифорнийского университета в Беркли провели **поиск техносигнатур** (признаков развитых технологий) у звезды KIC 8462852 (звезда Табби). Некоторые специалисты подозревают, что вокруг этого светила, необычного своими апериодическими изменениями яркости, вращаются мегаструктуры, построенные инопланетной цивилизацией. Астрономы зафиксировали несколько аномальных сигналов, о которых они рассказали в препринте, опубликованном в репозитории [[The Breakthrough Listen Search for Intelligent Life: Searching Boyajian's Star for Laser Line Emission](https://arxiv.org/abs/1812.10161)]"

***

### Пример 4
**ASMR**

✔️

Продажа "шепота".

ASMR-сервисы быстро растут. На пространстве ASMR можно строить сервисы, аналогично музыкальным. 

***

### Пример 5
**Создание кошелька из VM в TON**

✔️

Базовая идея : **создание кошелька нужно рассматривать как AlGas**.

// Create new simple wallet

<{  SETCP0 DUP IFNOTRET INC 32 THROWIF  // return if recv_internal, fail unless recv_external

    512 INT LDSLICEX DUP 32 PLDU   // sign cs cnt

    c4 PUSHCTR CTOS 32 LDU 256 LDU ENDS  // sign cs cnt cnt' pubk

    s1 s2 XCPU            // sign cs cnt pubk cnt' cnt

    EQUAL 33 THROWIFNOT   // ( seqno mismatch? )

    s2 PUSH HASHSU        // sign cs cnt pubk hash

    s0 s4 s4 XC2PU        // pubk cs cnt hash sign pubk

    CHKSIGNU              // pubk cs cnt ?

    34 THROWIFNOT         // signature mismatch

    ACCEPT

    SWAP 32 LDU NIP 

    DUP SREFS IF:<{

      8 LDU LDREF         // pubk cnt mode msg cs

      s0 s2 XCHG SENDRAWMSG  // pubk cnt cs ; ( message sent )

    }>

    ENDS

    INC NEWC 32 STU 256 STU ENDC c4 POPCTR

}>c

[**Create new simple wallet**](https://test.ton.org/HOWTO.txt)

***

## Полезные ссылки

1. [ALTGAS Foundation Whitepaper](https://github.com/Altgas-io/wiki/wiki/ALTGAS-Foundation-Whitepaper-Russian)

- _**План развития ALTGAS Foundation**_

2. [FAQ - Как стать партнером ALTGAS Foundation и зачем это нужно](https://github.com/Altgas-io/wiki/wiki/FAQ-ALTGAS-Partnerships)

- _**Взаимодействие с ALTGAS Foundation**_

***