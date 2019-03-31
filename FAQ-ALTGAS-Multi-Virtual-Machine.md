## FAQ: Вопросы про виртуальную-машину ALTGAS (Multi-VM)

### Вопрос 1
**Какие есть практические примеры "мультикластерного" использования aVM?**

✔️ 

Виртуальная машина ALTGAS (**aVM**) используется в мультикластерном варианте, например, в **структурном кошельке AWAL** (кошелек-держатель контента).

**Первый кластер** FUPE ресурсов (не turing-complete) - "отвечает" за учет расхода газа AlGas (комиссия за операции кошелька, например).

**Второй кластер** FUPE ресурсов (turing-complete) - "отвечает" за криптографические и другие операции.


***

### Вопрос 2

**По какому интерфейсу происходит внешнее управление aVM?**

✔️ 

- **GDI** - Generic Debug Instrument Interface

Используется GDI Server и GDI Client.

***

## Полезные ссылки
1. [ALTGAS Foundation Whitepaper](https://github.com/Altgas-io/wiki/wiki/ALTGAS-Foundation-Whitepaper-Russian)

2. [FAQ - Как стать партнером ALTGAS Foundation и зачем это нужно](https://github.com/Altgas-io/wiki/wiki/FAQ-ALTGAS-Partnerships)