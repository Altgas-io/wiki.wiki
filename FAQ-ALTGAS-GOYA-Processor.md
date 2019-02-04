## FAQ : Технологии процессора GOYA в ALTGAS
### Вопрос 1
**Какие "процессорные" проекты в мире наиболее близки к процессору онтологий **ONTOProc** - как основе ALTGAS-технологий?**

✔️ 
Например, проект от одного из со-основателей ARM Corporation - **Steve Furber** - "**SpiNNaker**"

Цифровая "модель мозга" на основе очень большого количества ARM-ядер:

["On October 14, 2018 the HBP announced that the million core milestone had been achieved"](https://en.wikipedia.org/wiki/SpiNNaker)

[ "SpiNNaker Project - The SpiNNaker Chip"](http://apt.cs.manchester.ac.uk/projects/SpiNNaker/)

### Вопрос 2
**Чем чип GOYA похож на GPU-ядра? Зачем нужна технология Streamer'а?**

✔️

### Вопрос 3
**Чем чип GOYA для поиска эффективнее подхода Intel x86 или GPU?**

✔️
Все решает оптимизированный транспорт специализированных данных. Т.е. способ доставки и подготовки данных к вычислителям на чипе. От транспортной системы на чипе зависит основная производительность. Как и в GPU. Но в GPU - другие форматы данных (растровые) и слишком длинный конвейер.

**Например, Яндекс в своем коде ранжирования использует просто инструкцию PREFETCH в x86 архитектуре**

Такого рода:

        PREFETCH_READ(data + 128, 3);
        PREFETCH_READ(data + 256, 3);
        PREFETCH_READ(data + 512, 3);
 
Мы же можем организовать наиболее оптимальный транспорт (зная форматы) на чипе, намного эффективнее обычных методов транспорта.

[Про PREFETCH у Intel см. "Unabridged Pentium 4"]

### Вопрос 4
**Есть ли научная критика для подхода GOYA-чипа для поиска?**

✔️ Например, критика из самого Google (Urs Hölzle, Google)

[Brawny cores still beat wimpy cores, most of the time ](https://static.googleusercontent.com/media/research.google.com/ru//pubs/archive/36448.pdf)

"Slower but energy efficient “wimpy” cores only win for general workloads if their single-core speed is reasonably close to that of mid-range “brawny” cores."

Но, в конечном итоге, специализированная архитектура "**поискового процессора**" станет намного эффективнее.

### Вопрос 5
**Какие основные драйверы архитектуры для GOYA-чипа?**

✔️ 
- Подход к децентрализации поиска от ALTGAS [[ALSEARCH](https://github.com/Altgas-io/wiki/wiki/ALSEARCH)]

- Рекомендации самого Google [[The Datacenter as a Computer: Designing Warehouse-Scale Machines, Third Edition](https://www.morganclaypool.com/doi/pdf/10.2200/S00874ED3V01Y201809CAC046)]

### Вопрос 6
**Пример моделей СУПЕР-Транспорта (кто уже "почти" на рынке)?**

✔️ 

- Wave (+ MIPS)

Система на основе CGRA. Идейно похоже на FPGA, но данные ходят группами и гораздо быстрее. **Десятки тысяч процессороподобных элементов на кристалле**.

[Очень близко к концепции GOYA-ALTGAS](https://habr.com/post/414163/)

- P2012/STHORM 

[Up to 32 clusters 544 processors !](http://www.mcsoc-forum.org/2012/files/MCSoC12Benini) **GAS-NUMA**
**architecture.**