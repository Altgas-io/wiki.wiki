## FAQ: Вопросы про "кошелек" AWAL

### Вопрос 1
**Как кошелек AWAL согласуется с data protection laws и "right to be forgotten"?**

✔️ 
Да, это реальный риск для применения Блокчейна в "европейском праве".

В обычном мире есть "right to be forgotten" - **я могу попросить любой банк удалить все мои транзакции**.

Транзакции из Блокчейна удалить невозможно - так мы попадаем на нарушение закона. И про это мало кто реально думает.

Как же решить данное противоречие?

***

### Вопрос 2
**Является ли "бесконечное запутывание F8" семантически близким понятием к "сильной криптографии"?**

✔️ 
Да, например:

"Так как полученный ключевой поток будет, вообще говоря, вычислительно неотличим от псевдослучайной функции, то для записавшей трафик стороны ситуация окажется, условно говоря, **семантически неотличима от абсолютно стойкого шифрования**."

[Сеансовые ключи (DH) в трафике TLS](https://dxdt.ru/2016/07/19/8039/)

***

### Вопрос 3
**Можно ли в кошельке AWAL хранить не только приватные ключи, но и приватные данные?**

✔️ 

Да, 
именно для этого, семейство кошельков AWAL и создается. Можно хранить любые приватные данные, включая достаточно "тяжеловесный" контент (типа картинок). 

***

### Вопрос 4
**Какое главное, самое ценное свойство кошелька AWAL?**

✔️ 
Кошелек AWAL надежно блокирует любые манипуляции с личными данными как в обычной, так и в крипто-экономике.
Все, что принадлежит пользователю (любые данные) не "уходит" дальше личного пространства пользователя.  

Кошелек AWAL исключает сценарии типа "**_продажи баз личных данных между банками_**" и другие подобные сценарии несанкционированного использования личной информации.

***

### Вопрос 5

**Является ли пространство F8 полностью закрытым (секретным)?**

✔️ 
В идеальной ситуации F8 будет полностью открытым, но количество возможных мутаций (открыто описываемых в F8) будет столь огромным, что обратная инженерия (взлом) случайной сборки программы за разумное время (<1 млн. лет) будет неосуществима.

***

### Вопрос 6

**Какие аппаратные уязвимости процессоров x86 учитываются и влияют на разработку кошелька AWAL?**

✔️ 

При разработке AWAL мы учитываем текущие недостатки и уязвимости x86 и пытаемся их избежать, в том числе, в реализации "железной (HW) версии AWAL".

Например,

- [Intel SGX 'safe' room easily trashed by white-hat hacking marauders: Enclave malware demo'd](https://www.theregister.co.uk/2019/02/12/intel_sgx_hacked)

***

### Вопрос 7

Почему AWAL лучше, чем TPM?

Например,
**"[VeraCrypt](https://ru.wikipedia.org/wiki/VeraCrypt) не поддерживает взаимодействия с TPM, так как, по мнению разработчиков, TPM не может быть использован для решения задач информационной безопасности, так как TPM не обеспечивает никакой защиты компьютера от злоумышленника, получившего физический доступ к компьютеру и, например, установившего аппаратный кейлоггер."**

✔️

***

### Вопрос 8

**На каких фундаментальных технологиях основан кошелек AWAL?**

✔️

Криптография лучше всего работает, когда она не может быть предсказана.

Т.е. атакующий точно не может знать какая криптография используется и каким способом.
Для этого нам сильно помогает технология “**бесконечных мутаций F8**”.

Фундаментальной технологией кошелька является специально созданное для него embedded секьюрное ядро (конкурент ядер ARM в кошельках Ledger и во многих других конкурентах).

Данное ядро используется как в SW так и HW формах – соответственно для SW и HW кошельков.

**Рост целостности и устойчивости с ростом пространства F8.**

Непрерывный рост сложности F8 – одна из основ технологии.

### FUPE пространство как основа возможных бесконечных мутаций

Каждый функциональный элемент ядра онтологически описывается и может порождать дальнейшее деление на типы. 
В дальнейшем из такого бесконечного по мощности пространства строятся (стохастическим способом) пути для сборки продукта.

***

### Вопрос 9

**Удовлетворяет ли AWAL требованиям современных TPM?**

- см. [A Software-Based Trusted Platform Module Emulator](https://pdfs.semanticscholar.org/d224/1ade70d4c828734182434f88583c893ce604.pdf)

✔️

- Как минимум, удовлетворяет, но и улучшает (за счет "**F8**").

***

### Вопрос 10

**Какая ценность кошелька AWAL (ALTGAS WALLET) для крипто-мира?**

✔️

**Кошелек AWAL несет сразу несколько функциональных ценностей:**

- Компонент для реализации структурной целостности (майнинг целостности)

- Кошелек для бирж (криптосейф активов для массового обслуживания)

- Обычный кошелек для обычных обменов валют (BTC, ETH, ..)

- **Fiat Gateway** - шлюз на фиатные валюты (вывод из крипты в доллар)

***
### Вопрос 11

**Зачем нужны кошельки AWAL-"делегаты"?**

✔️

**Кошелек-"делегат"** является кошельком, **делегированным** в контейнер VM [см. также [ALTGAS IoT](https://github.com/Altgas-io/wiki/wiki/ALTGAS-IoT)]. Т.е. находится в "свободном плавании" в агрессивной среде, а не лежит в секретном месте у своего владельца. Именно поэтому, необходима сверх-надежность относительно взломов. 

**Кошелек-"делегат"** управляет доступом к AlGas-"вычислениям" в процессе прохождения транзакцией **TREVAL**-пути сервиса, и, фактически, монетизирует вычисления для их владельца и создателя. При этом, владелец сервиса может быть другим и иметь свой кошелек.  


***
### Вопрос 12

**Какая существует теория защиты через гостевой код?**

✔️
Например,

- [Virtual Ghost: Protecting Applications from Hostile Operating Systems](http://sva.cs.illinois.edu/pubs/VirtualGhost-ASPLOS-2014.pdf) 

- [Secure System Virtualization: End-to-End Verification of Memory Isolation](https://kth.diva-portal.org/smash/get/diva2:1136624/FULLTEXT02.pdf)

- [Ghost Installer in the Shadow: Security Analysis of App Installation on Android](http://seclab.illinois.edu/wp-content/uploads/2018/01/17_DSN_Lee.pdf)

- [Virtualization-based Security (VBS)](https://docs.microsoft.com/en-us/windows-hardware/design/device-experiences/oem-vbs)

***

### Вопрос 13

**Пример "личной информации", которая может храниться в "криптосейфе" AWAL из области медицины? Есть ли на это спрос?**

✔️
Пример спроса из клиники:

"Any info which if leaked that can potentially breach patient confidentiality must be protected. Although we don’t necessarily need to protect all of patient’s data, certain data like HIV status and something simple like blood grouping may need protection."

***

### Вопрос 14

**Какие есть сильные решения для аутентификации, которые можно использовать также и в AWAL?**

✔️

- Intel® Enhanced Privacy ID (EPID) Security Technology

[A Cost-Effective Foundation for End-to-End IoT Security](https://www.intel.com/content/dam/www/public/us/en/documents/white-papers/intel-epid-white-paper.pdf)

***

### Вопрос 15

**Какие есть варианты для аудита защиты кошелька AWAL?**

✔️
### ARM - Platform Security Architecture

**Arm partners with leading global test labs unveiling independent security certification scheme for IoT devices.**

Arm has announced the fourth stage in the roll-out of the **Platform Security Architecture**, an industry best practise framework for standardizing the design of secure IoT devices.

**PSA Certified™** provides a simple and comprehensive approach to security testing. It has two elements: a multi-level security robustness scheme and a developer focused API test scheme. PSA Certified enables IoT solution developers and device makers to establish the security and authenticity of the data collected from a diverse world of IoT devices.
Industry’s leading independent security testing labs will validate the implementation of PSA secure principles, building trust in IoT and services.

***
### Вопрос 16

**Какие есть примеры мутаций в пространстве F8 - как основы защиты AWAL?**

✔️

[Пример поколений мутаций F8](https://user-images.githubusercontent.com/46300574/54078885-92d4b880-42e1-11e9-8920-6f05487a24e3.png)

![Мутации F8](https://user-images.githubusercontent.com/46300574/54078885-92d4b880-42e1-11e9-8920-6f05487a24e3.png)

***

### Вопрос 17

**Какая бизнес модель у кошелька AWAL? Как будет происходить монетизация?**

✔️

**Бизнес модель**:

- Монетизация через механизм **ALTGAS**.

- **ALTGAS** дает возможность ввести TxFee за все операции кошелька.

- Чтобы заставить кошелек работать, нужно купить **пул газа AlGas** и “ввести” в кошелек **депозит**.

“Молекулы” газа AlGas совершают работу по восстановлению запутанной и зашифрованной информации.

Это стоит “денег”.
AlGas – топливо, которое можно купить (на **ALTGAS-бирже**).

[Монетизация AWAL](https://user-images.githubusercontent.com/46300574/55116100-4964d580-50f7-11e9-8db8-8f902b1789ce.png)
![Монетизация AWAL](https://user-images.githubusercontent.com/46300574/55116100-4964d580-50f7-11e9-8db8-8f902b1789ce.png)

***
## Полезные ссылки

1. [ALTGAS Foundation Whitepaper](https://github.com/Altgas-io/wiki/wiki/ALTGAS-Foundation-Whitepaper-Russian)

- _**План развития ALTGAS Foundation**_

2. [FAQ - Как стать партнером ALTGAS Foundation и зачем это нужно](https://github.com/Altgas-io/wiki/wiki/FAQ-ALTGAS-Partnerships)

- _**Взаимодействие с ALTGAS Foundation**_

***