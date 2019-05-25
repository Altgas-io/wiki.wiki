## "Железная" (FPGA) реализация для ALTGAS-виртуальной машины aVM

**FPGA-реализация** виртуальной машины - это "черный ящик" с точки зрения майнера.

При создании FPGA прошивки должен быть реализован функционал ядра, полностью эквивалентный уже существующей SW версии виртуальной машины aVM.

Т.е. должна существовать модель доказательства эквивалентности сборок виртуальной машины **aVM** в SW и в HW версиях.
Данная модель создается при помощи системы **Верификаторов** [[ALTGAS: aVM Debug Container and the FUPE Checker](https://github.com/Altgas-io/wiki/wiki/ALTGAS:-aVM-Debug-Container-and-the-FUPE-Checker)]. 

**Требования к FUPE**: любой блок FUPE [[Базовый газ FUPE](https://github.com/Altgas-io/wiki/wiki/ALTGAS:-%D0%91%D0%B0%D0%B7%D0%BE%D0%B2%D1%8B%D0%B9-%D0%B3%D0%B0%D0%B7-FUPE)] внутри любой реализации VM (как HW, так и SW) должен быть достоверно "наблюдаем" извне в любой момент времени для верификации. И это является частью **доверенной среды вычислений**.


***
### Реализация на Xilinx Kintex

***

## Полезные ссылки
1. [ALTGAS Foundation Whitepaper](https://github.com/Altgas-io/wiki/wiki/ALTGAS-Foundation-Whitepaper-Russian)

2. [FAQ - Как стать партнером ALTGAS Foundation и зачем это нужно](https://github.com/Altgas-io/wiki/wiki/FAQ-ALTGAS-Partnerships)