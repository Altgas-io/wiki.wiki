## Диалектика состояний в ALTGAS

**Все в мире есть состояние**

- Состояние Оракула (ALTGAS-OLAP)
- Состояние транзакции
- Состояние виртуальной машины
- Состояние программы (смарт-контракта)

При этом, состояния из начальной, чисто статической, фазы могут перетекать в динамику, совершать полезную работу.
И в этом заключается диалектичность состояний.


### Верификация на уровне Genesis AlGas

**Цель**: доказать однозначность воспроизведения (автогенерацией) ядер из состояния статического описания на Оракуле. 

### Верификаторы состояний aVM

Любой aVM, выпущенный на рынок должен быть доступен для верификации.

Какие независимые верификаторы мы можем использовать для этого?

Genesys-Pro

https://www.research.ibm.com/haifa/dept/vst/simulation_pvt.shtml
https://www.research.ibm.com/haifa/projects/verification/genesys_pro/index.shtml

_"Genesys-Pro is a generic state-of-the-art test program generator for processor and multi-processor functional verification. Leveraging experience of over two decades in test generator development, this is the central tool used for functional verification of IBM POWER and System Z designs. Genesys-Pro is also licensed by external companies for ARM designs."_


**Цель**:

Зачем вводим дополнительную детализацию состояний?

Мы хотим упростить сложный вычислительный консенсус, и перенести "доказательство вычислений" в **Trusted Hardware**. 

Но **Trusted Hardware** должно быть заранее подтвержденным и в любой момент времени независимо верифицируемым.

## Парадигма "канала транзакций"

Канал транзакции строится на матрице из aVM и множестве промежуточных состояний.

Т.е. строится отображение **{State} <=> {aVM}**

Одна aVM может работать сразу с несколькими состояниями (за счет многоядерности и многокластерности).

Такой подход открывает сразу множество новых возможностей для развития Ethereum-подобных цепочек.
