GitHub Сховище вихідного коду WAX блокчейна завантажується в каталог **wax-blockchain**. Процес завантаження і складання може зайняти від декількох хвилин до декількох годин, в залежності від вашого інтернет-з'єднання, операційної системи і технічних характеристик обладнання.

Щоб завантажити репозиторій вихідного коду блокчейну WAX:

1. З командного рядка клонуйте репозиторій Git.

`git clone https://github.com/worldwide-asset-exchange/wax-blockchain.git`

2. Змініть каталог на wax-blockchain.

`cd wax-blockchain`

3. Оновіть підмодулі Git.

`git submodule update --init --recursive`

## Створіть блокчейн WAX
Якщо ви використовуєте наші образи Docker, вам **не** потрібно виконувати ці кроки.

Щоб створити блокчейн WAX з вихідного коду, ви можете використовувати наступні кроки. Якщо у вас встановлена попередня версія, спочатку вам потрібно видалити її. Зверніться до розділу "[Деінсталювати WAX](https://github.com/dapplicaio/waxio_document_ukrainian/wiki/%D0%94%D0%B5%D1%96%D0%BD%D1%81%D1%82%D0%B0%D0%BB%D1%8E%D0%B2%D0%B0%D1%82%D0%B8-WAX)" для отримання додаткової інформації.

> **Важливе зауваження:** Зверніться до розділу "[Відомі проблеми](https://github.com/dapplicaio/waxio_document_ukrainian/wiki/%D0%92%D1%96%D0%B4%D0%BE%D0%BC%D1%96-%D0%BF%D1%80%D0%BE%D0%B1%D0%BB%D0%B5%D0%BC%D0%B8)", якщо ви зіткнулися з проблемою при збірці або використовували замість цього наші [образи Docker](https://github.com/dapplicaio/waxio_document_ukrainian/wiki/%D0%9F%D0%BE%D1%81%D1%96%D0%B1%D0%BD%D0%B8%D0%BA-%D0%BF%D0%BE-%D1%88%D0%B2%D0%B8%D0%B4%D0%BA%D0%BE%D0%BC%D1%83-%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA%D1%83-Docker) (рекомендується). Збірка з джерела не підтримується.

1. Запустите скрипт сборки и установите каталог установки.

`./wax_build.sh -i ~/wax-blockchain`

> **Примітка:** Дії в цьому пункті встановлюють [Блокчейн Інструменти](https://github.com/dapplicaio/waxio_document_ukrainian/wiki/%D0%91%D0%BB%D0%BE%D0%BA%D1%87%D0%B5%D0%B9%D0%BD-%D0%86%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B8) в каталог **wax-blockchain/bin**.

2. Встановіть WAX в каталог, який ви вказали в кроці 4.

`./wax_install.sh`

3. Необов'язковий. Додайте каталог блокчейн інструментів до свого шляху.

`echo "export PATH=~/wax-blockchain/bin:$PATH" >> ~/.bashrc && source ~/.bashrc`

## Що далі?
***
[**Перевірка установки WAX блокчейна**](https://github.com/dapplicaio/waxio_document_ukrainian/wiki/%D0%9F%D0%B5%D1%80%D0%B5%D0%B2%D1%96%D1%80%D0%BA%D0%B0-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B8-WAX-%D0%B1%D0%BB%D0%BE%D0%BA%D1%87%D0%B5%D0%B9%D0%BD%D0%B0)
***






