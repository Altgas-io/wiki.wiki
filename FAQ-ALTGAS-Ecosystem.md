## FAQ Экосистема ALTGAS
### Вопрос 1
**Какие открытые архитектуры (класса open hardware) существуют для создания "широкого" FUPE-пространства?**

✔️ В fabless индустрии существует уже достаточно много открытых HW проектов:

Некоторые из них могут быть использованы не только для FUPE-пространства, но и для создания независимого модуля KANT в ALTGAS.

- VLIW архитектура **VEX** (изначальная разработка VLIW в HP) - [[ρ-VEX Project (The Dynamically Reconfigurable VLIW Processor)](http://rvex.ewi.tudelft.nl/)]

- **RISC-V** [[RISC-V Foundation | Instruction Set Architecture (ISA)](https://riscv.org/)]
- **Shakti-T** [Shakti-T: A RISC-V Processor with Light Weight Security Extensions](https://www.researchgate.net/publication/317915136_Shakti-T_A_RISC-V_Processor_with_Light_Weight_Security_Extensions)

***

### Вопрос 2
**Какие ASIP-языки существуют? Какие есть мировые поставщики ASIP софта?**

✔️ Существует несколько общепринятых в fabless индустрии ADL-языков для создания ASIP.
Софт любого из этих вендоров пригоден для создания нового KANT-модуля в ALTGAS.

- Язык PPDL (МФТИ, Россия)
- Язык nML - Retarget (ADL nML), слился с Synopsys 
- Язык LISA - LISATek (ADL LISA), слился с Synopsys 
- Язык Codasip [[Custom Processors](https://www.codasip.com/)]
- Язык [**GOL**](https://github.com/Altgas-io/wiki/wiki/ALTGAS-GOL-Language-R&D) (платформа **ALTGAS**) [[**ALTGAS-GOL**](https://github.com/Altgas-io/wiki/wiki/ALTGAS-GOL-Language-R&D)]
 
***
### Вопрос 3
**Какой софт можно использовать для точной калибровки потребления энергии AlGas'ом? 
Ведь мы строим "EnergyCoin" и нужно знать точную энергоемкость и себестоимость газа (особенно в HW-варианте).**

✔️ Например:

- **DoceaPower** (Компания приобретена Intel'ом) - [Intel® Docea™ solutions](https://www.intel.com/content/www/us/en/system-modeling-and-simulation/docea/overview.html)
 
- Модель [потребления энергии VLIW-инструкциями](http://home.dei.polimi.it/silvano/Paperi_IEEE/DAES_july06.pdf ) 

[Energy per Operation in VLIW](https://user-images.githubusercontent.com/46300574/51925925-1f49ac80-2401-11e9-8345-3c31c27625c0.png)

![Energy per Operation in VLIW](https://user-images.githubusercontent.com/46300574/51925925-1f49ac80-2401-11e9-8345-3c31c27625c0.png)

_"Reducing the complexity of instruction-level power models for VLIW processors."_
_A. Bona · M. Sami · D. Sciuto · C. Silvano · V. Zaccaria · R. Zafalon_

На основе статистики инструкций из ISS симулятора (сколько раз выполнялась каждая инструкция), и данных о потреблении каждой инструкцией можно построить полное потребление. Т.е. мы будем знать потребление на этапе симуляции. Как его оптимизировать – дополнительная задача. Пока проще понять, как оптимизировать performance.

***

### Вопрос 4
**Какие открытые архитектуры (но с полностью закрытыми реализациями) существуют для создания "широкого" FUPE-пространства?**

✔️
Данные архитектуры не являются **"open source hardware"**, но могут быть использованы:

### Вопрос 5

**Какая существует (потенциально) экосистема для F8-TPM?**

✔️
[Arm Corstone Foundation IP](https://developer.arm.com/products/system-design/corstone-foundation-ip)

***

### Вопрос 6

**Какие есть варианты для инфраструктурной интеграции ALTGAS?**

✔️

- [**Fluence is a decentralized database network**](https://github.com/fluencelabs/fluence)

«Fluence is a decentralized database network that allows to deploy many existing first-class SQL/NoSQL/GraphQL databases such as SQLite or Redis into the decentralized environment. It will support many complex database operations, such as aggregate functions, joins, or stored procedures.»

***

## Полезные ссылки

1. [ALTGAS Foundation Whitepaper](https://github.com/Altgas-io/wiki/wiki/ALTGAS-Foundation-Whitepaper-Russian)

2. [FAQ - Как стать партнером ALTGAS Foundation и зачем это нужно](https://github.com/Altgas-io/wiki/wiki/FAQ-ALTGAS-Partnerships)