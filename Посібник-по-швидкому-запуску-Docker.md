[Docker](https://www.docker.com/) - це контейнерна платформа, схожа на віртуальну машину. Docker дозволяє запускати програмне забезпечення, програми та навіть операційні системи, такі як Ubuntu, з ізольованого середовища. Зверніться до керівництва [Docker's Overview](https://www.docker.com/why-docker), щоб дізнатися більше.

Наші образи Docker для розробки і експлуатації забезпечують швидкий і простий спосіб запуску блокчейна WAX за лічені хвилини. Ви також можете використовувати образи Docker для створення і розгортання смарт-контрактів.

Використання нашого середовища Docker дає наступні переваги:
* Додає зручності і швидкості Вашій розробці
* Усуває необхідність керувати вихідним кодом
* Усуває необхідність відповідати вимогам [підтримуваних операційних систем](https://github.com/dapplicaio/waxio_document_ukrainian/wiki/%D0%9F%D1%96%D0%B4%D1%82%D1%80%D0%B8%D0%BC%D1%83%D0%B2%D0%B0%D0%BD%D1%96-%D0%BE%D0%BF%D0%B5%D1%80%D0%B0%D1%86%D1%96%D0%B9%D0%BD%D1%96-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B8)
* Не перезаписує існуючу установку EOSIO
* Упрощает обновление и опробование новых функций
* Спрощує перемикання між середовищем експлуатації і середовищем розробки

## Що включено
Нижче представлено список наших основних образів Docker. Повний список можна знайти в [waxteam - Docker репозиторії] (https://hub.docker.com/u/waxteam).

### [waxteam/dev](https://hub.docker.com/r/waxteam/dev)
Цей образ **розробки** включає в себе все необхідне для запуску і запуску блокчейна WAX. Цей образ можна використати для запуску у WAX, створивши локальне середовище розробки, а також для створення та компіляції смарт-контрактів із використанням [інструментарію розробки контрактів WAX (WAX CDT)](https://github.com/dapplicaio/waxio_document_ukrainian/wiki/%D0%86%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%80%D1%96%D0%B9-%D1%80%D0%BE%D0%B7%D1%80%D0%BE%D0%B1%D0%BA%D0%B8-%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%B0%D0%BA%D1%82%D1%96%D0%B2-WAX-(WAX-CDT))

### [waxteam/cdt](https://hub.docker.com/r/waxteam/cdt)
Використовуйте цей образ для створення та складання смарт-контрастів, використовуючи [інструментарій розробки контрактів WAX (WAX CDT)](https://github.com/dapplicaio/waxio_document_ukrainian/wiki/%D0%86%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%80%D1%96%D0%B9-%D1%80%D0%BE%D0%B7%D1%80%D0%BE%D0%B1%D0%BA%D0%B8-%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%B0%D0%BA%D1%82%D1%96%D0%B2-WAX-(WAX-CDT)). Цей образ **не дозволяє** вам запускати WAX-вузол або використовувати [Блокчейн Інструменти](https://github.com/dapplicaio/waxio_document_ukrainian/wiki/%D0%91%D0%BB%D0%BE%D0%BA%D1%87%D0%B5%D0%B9%D0%BD-%D0%86%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B8).

### [waxteam/production](https://hub.docker.com/r/waxteam/production)
Рекомендується використовувати наші [експлуатаційні образи Docker](https://hub.docker.com/r/waxteam/production), щоб запустити екслуатаційний вузол. Зверніться до ["Запуск вузла WAX"](https://github.com/worldwide-asset-exchange/wax-blockchain/tree/develop/samples/mainnet) для отримання додаткової інформації.

## Що далі?
***
[**Запустіть WAX-контейнер**](https://github.com/dapplicaio/waxio_document_ukrainian/wiki/%D0%97%D0%B0%D0%BF%D1%83%D1%81%D0%BA-WAX-%D0%BA%D0%BE%D0%BD%D1%82%D0%B5%D0%B9%D0%BD%D0%B5%D1%80%D0%B0)
***
