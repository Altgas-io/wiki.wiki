## Обзор "конкурентов" ALTGAS

1. **Каналы Lightning Network VS Каналы ALTGAS**

Сеть **Lightning Network** реализует протокол маршрутизации **Onion** [[Onion Routing project](https://www.cypherpunks.ca/~iang/pubs/SphinxOR.pdf)], описывающий работу промежуточных узлов канала.

Ключевыми узлами в каналах ALTGAS являются ядра aVM [инновация], которые создаются на основе данных доверенного дерева ALTGAS Tree [инновация].

Преимущества ALTGAS:

- Каналы ALTGAS более защищены
- Каналы ALTGAS более быстры (строятся по методологии как и обычный сетевой роутинг - для массивной загрузки пакетами данных - транзакциями)
- Каналы ALTGAS эффективно масштабируют сеть Ethereum (шардинг второй фазы)

***

2. **MultiVAC - специализированные кластеры инструкций**

Специализированные кластеры инструкций для Блокчейна и решение задачи шардинга.

"We thus create our own specialized blockchain-dedicated instruction set
 the [BISC](https://www.mtv.ac/) (**Blockchain Instruction Set Computer**)"

В ALTGAS данный подход более широко трактуется, т.к. количество кластеров инструкций не ограничено.

***

3. **ETHEREUM**

**В Ethereum AlGas не очень нужен** (на данный момент при активном PoW майнинге).

Т.к. заработок на транзакциях (TxFee) в Ethereum - меньше одного процента от вознаграждения за блок (для PoW майнера).
Майнеры этого почти не замечают.

AlGas будет нужен в Блокчейнах совершенно нового поколения, например, ориентированных на **реактивное программирование** (для сервисов массового обслуживания, когда даже небольшие TxFee станут сильно значимы для бизнеса).

***

4. **Color Platform**

 Свой чип для консенсуса и защиты приватных Блокчейн-данных пользователей:

"The underlying consensus algorithm of Color’s DL (Distributed Ledger) layer employs
eventually hybrid software/hardware implementation that utilizes P2P transactions and
[cryptographically secure PUF chips](https://colors.org/)."

Применение специализированных чипов в ALTGAS гораздо шире - в том числе и для контейнера виртуальных машин.
Тем не менее, тенденция рынка на **trusted hardware** для Блокчейна уже очевидна.

***

5. **Htmlcoin**

Htmlcoin, как и ALTGAS, расширяет пространство газа виртуальной машины EVM, но не меняя саму каноническую Ethereum EVM.

Htmlcoin можно условно считать ["light"-форком Ethereum](https://docs.wixstatic.com/ugd/d420c8_b9d99ea79d644ac783e73561ce4713bf.pdf), тогда как ALTGAS - "heavy"-форк по той же модели.

**Вывод**: 
["Полумеры" по расширению EVM и расширению пространства газа.](https://www.htmlcoin.com/)

***

6. **NeoVM**

Выход "абстракции EVM" за пределы Блокчейна у [NEO](http://docs.neo.org/en-us/index.html ):

"NeoVM can be ported to any blockchain or even **non-blockchain system used, increasing the utility of the smart contracts**."

Аналогичный подход у ALTGAS - через концепцию "**VM decoupling**"

***

7. **Fantom foundation**

Редкий случай - использование **регистровой виртуальной машины** для смарт контрактов.
ALTGAS также использует регистровую машину (в то время как, Ethereum - стековую).

Аналогично, как и ALTGAS, [FANTOM](https://fantom.foundation/) использует функциональный язык программирования. 

***

8. **hpb-project**

- из экосистемы блокчейна NEO

**Продукт**: ускорители Блокчейна на чипах (**Blockchain Offload Engine**).

Из особенностей - использование технологий [HLS](https://github.com/hpb-project/BOE/tree/master/hls) (**high level synthesis**)

В ALTGAS на высокопроизводительных ядрах роутинга (для транспортной системы транзакций) также будет активно использоваться HLS для ускорения определенных транспортных инструкций.  

Используемый софт для HLS - Mentor Catapult (в ALTGAS) и Xilinx - у HPB.

Потенциально, HPB может стать и участником ALTGAS экосистемы (уже готовые IP блоки для FUPE пространства).

***

9. **BOSCoin**

- Как и ALTGAS, монета на основе онтологий (OWL)

Похожая модель контракта: "**The underlying computation model in OWL is Timed Automata**".

OWL ([BOSCoin](https://boscoin.io/)) : 

**OWL for Web Ontology Language is being developed in the context of BOSCoin**. **The underlying computation model in OWL is Timed Automata, and hence bears some similarity with Scilla**. However, OWL advocates for pure functions without side effects, while Scilla is not purely functional and hence allows complex yet cleanly separated interactions with other contracts.

***

10. **University of Electronic Science and Technology of China**
- Кастомизация Ethereum EVM и новое ценообразование газа (научное исследование).

[An Adaptive Gas Cost Mechanism for Ethereum to Defend Against Under-Priced DoS Attacks](https://www4.comp.polyu.edu.hk/~csxluo/DoSEVM.pdf) 

***

11. **XAIN - Proof of Kernel Work**
- Начало перехода к адаптивному консенсусу на базе классического PoW.
- Ввод доверенной среды Trusted Execution Environment (TEE) - прообраз "**майнинга целостности**" в ALTGAS

Исследование [trade-offs between data security, availability, and cost.](https://xain.io/assets/downloads/xain-pokw-yellow-paper--v1.3.pdf)

***

12. **ARM and Intel**
- Концепция TEE и [Hardware assisted security for Blockchain](https://asokan.org/asokan/research/Blockchains-and-hw-security.pdf)
- Концепция [Fast off-chain transactions with TEEs](https://asokan.org/asokan/research/Blockchains-and-hw-security.pdf)

***

13. **Zilliqa**

[Zilliqa плотно изучает опыт Monero по приватным транзакциям](https://www.meetup.com/ru-RU/Ethereum-Singapore/events/251981614/)

Учитывая возможности по перемешиванию и гибридизации газа (AlGas), ALTGAS еще значительно усилит текущую модель приватных транзакций.

***

14. **Zilliqa** (Singapore) - **концепция смарт-контрактов и шардинга, очень близкая к ALTGAS**

["Computational Sharding using Dataflow Paradigm"](https://docs.zilliqa.com/whitepaper.pdf)

Zilliqa делает, упрощенно говоря, "**супер-компьютер на Блокчейне**".

Т.е. предлагает **новый способ продажи вычислений** (как и ALTGAS).

Интересно, кто первый научится эффективно защищать и продавать не только вычисления, но и данные на Блокчейне (данные намного проще украсть)?

**ALTGAS также работает над проблемой данных и параллельных вычислений в консенсусе.**

"ZILLIQA focuses on specific applications with requirements not met today. 

1) Computation with parallelizable computation load: Scientific computing over large data is a typical example where one requires a large amount of distributed computing power. Moreover, **most of these computations are highly parallelizable**, examples include linear algebra operations on large matrices, **search in the sea of huge amount of data** and simulation on a large dataset among others. ZILLIQA provides such computing tasks an inexpensive and short turnaround alternative. Moreover, with the right incentive in place with **computational sharding**, and security budgeting ZILLIQA can be leveraged as a readily available and highly reliable resource for such heavy computation load. "

***

15. **Brahma OS**

Еще одна система тагетирует "**Relay-уровень**"

[(на этот раз через специализированный Blockchain-OS)](https://medium.com/brahmalabs/brahma-os-the-decentralized-value-operation-system-is-coming-7a19f0c5dc9c)

В полку адептов "Polkadot-идей" все прибывает, что неизбежно приведет к новому витку оптимизаций.

Чем, в том числе, занимается и ALTGAS [[Межблокчейн в ALTGAS](https://github.com/Altgas-io/wiki/wiki/Relay-Chain)].

Однако, оригинальная статья Виталика Бутерина про "**Relay layer**" (еще до Polkadot-эпохи):

["Chain Interoperability Vitalik Buterin September 9, 2016"](https://static1.squarespace.com/static/55f73743e4b051cfcc0b02cf/t/5886800ecd0f68de303349b1/1485209617040/Chain+Interoperability.pdf)

**ALTGAS также разрабатывает свою OS.**

***

16. **GOYA**

***

17. **IOTA**

IOTA - конкурент ALTGAS в области IoT решений [[ALTGAS IoT](https://github.com/Altgas-io/wiki/wiki/ALTGAS-IoT)].

У IOTA есть определенные слабости:

"Some blockchain systems claim they have solved the scalability problem; e.g. the well-known IOTA, EOS,
and Hedera. But each one still compromises some properties of safety, liveness, and fault-tolerance or the
trilemma. **IOTA proposes tangle to increase the parallelism but it lacks a token economy model and is less**
**secure.** EOS combines DPoS and PBFT with the tradeoff of decentralization. Hedera is secure and scalable,
but its liveness is not guaranteed."

ALTGAS предлагает и супер-эффективную модель "токенов" (газа AlGas) и решает проблему security для IoT при помощи AWAL кошельков с F8 технологией [[AWAL & F8](https://github.com/Altgas-io/wiki/wiki/AWAL)].

***

18. **MultiClet** 

Ускорение Ethereum [Ethash](https://habr.com/ru/post/434982/)

"Основной задачей сейчас является изготовление многопроцессорной платы для мультиклеточного майнера криптовалют и суперкомпьютинга. Конкурентоспособность планируется достичь за счёт маленького энергопотребления и архитектуры, хорошо подходящей для произвольных вычислений."

***

19. **TRON**
- конкурент для **ALTGAS DataWallet**

"Основатель TRON Foundation и владелец сервиса BitTorrent Джастин Сан анонсировал запуск «децентрализованной P2P-сети для хранения файлов»."

"«Добро пожаловать в новое поколение децентрализованных систем хранения данных. BTFS станет крупнейшей децентрализованной P2P-сетью хранения файлов с почти 100 млн пользовательских узлов BitTorrent, более 1000 нод TRON, 27 нодами суперпредставителей и глобальными нодами TronGrid. Осталось три дня! Вы взволнованы?»"

[**Децентрализованная P2P-сеть для хранения файлов**](https://forklog.com/dzhastin-san-poobeshhal-zapustit-sistemu-hraneniya-fajlov-novogo-pokoleniya-bittorrent-vyros-v-tsene/)

***
## Полезные ссылки

1. [ALTGAS Foundation Whitepaper](https://github.com/Altgas-io/wiki/wiki/ALTGAS-Foundation-Whitepaper-Russian)

- _**План развития ALTGAS Foundation**_

2. [FAQ - Как стать партнером ALTGAS Foundation и зачем это нужно](https://github.com/Altgas-io/wiki/wiki/FAQ-ALTGAS-Partnerships)

- _**Взаимодействие с ALTGAS Foundation**_

***
 