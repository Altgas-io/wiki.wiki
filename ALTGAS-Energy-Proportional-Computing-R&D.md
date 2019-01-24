## Энергетически-пропорциональный компьютинг в ALTGAS

### Мотивация 

Если спрос на поиск будет непрерывно расти с ростом количества знаний, фактологии и Оракула [[Спрос](https://github.com/Altgas-io/wiki/wiki/ALTGAS-Deep-ONTO-for-ALSEARCH-R&D)], то как остановить **бесконтрольный рост себестоимости одного поискового запроса** (из-за вовлечения в поиск все большего числа VM ядер)?

Бесконтрольный рост потребления энергии на один запрос приведет к слишком дорогому сервису и резкому падению спроса на [AL SEARCH](https://github.com/Altgas-io/wiki/wiki/ALSEARCH).

Для создания [EnergyCoin](https://github.com/Altgas-io/wiki/wiki/ALTGAS-EnergyCoin-Basics) нам нужен и стабильный спрос и стабильное сжигание газа AlGas (т.е. энергии). Т.е. нужен баланс.

### Решение - адаптивный компьютинг

**Energy proportional computing**

Теоретические работы по "**Энергетически-пропорциональному компьютингу**" начал [Luiz André Barroso](http://www.barroso.org/) из Google. 

Данная тема особенно широко раскрыта в книге [The Datacenter as a Computer: Designing Warehouse-Scale Machines, Third Edition](https://www.morganclaypool.com/doi/10.2200/S00874ED3V01Y201809CAC046)

### Адаптивный компьютинг в ALSEARCH

Рассмотрим схему [базовой "энергетики" запроса в поиске AL SEARCH](https://github.com/Altgas-io/wiki/wiki/AKKA)

 [Адаптивное включение и выключение ядер в AL SEARCH](https://user-images.githubusercontent.com/46300574/51705256-2c931f80-202c-11e9-8d12-7282381065a7.png)

![Energy proportional computing. ALSEARCH](https://user-images.githubusercontent.com/46300574/51705256-2c931f80-202c-11e9-8d12-7282381065a7.png)