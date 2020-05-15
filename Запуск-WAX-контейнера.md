Щоб запустити Docker образ waxteam/dev:

1. Встановіть [Docker](https://www.docker.com/get-started) (якщо ви цього ще не зробили).
> **Користувачі Linux:** рекомендується налаштувати Docker для роботи без sudo, щоб використовувати всі наші сценарії **make** з підтримкою Docker. Зверніться до розділу «[Дії після установки для Linux](https://docs.docker.com/install/linux/linux-postinstall/)» для отримання додаткової інформації.

2. Створіть новий каталог з ім'ям **wax**. Ви можете використовувати цю папку для зберігання вихідного коду WAX блокчейна, зразків і каталогу ваших смарт-контрактів WAX.

3. З командного рядка запустіть контейнери WAX в інтерактивному режимі і надайте загальний доступ до каталогу wax вашого хоста.

**Linux**

`docker run -it --name waxdev -v /c/wax:/wax waxteam/dev bash`

`docker run -it --name waxcdt -v /c/wax:/wax waxteam/cdt bash`

**Windows 10**

`docker run -it --name waxdev -v c:\wax:/wax waxteam/dev bash`

`docker run -it --name waxcdt -v c:\wax:/wax waxteam/cdt bash`

Введение в консоль что-то похожее на:

`root@b6e444e3cc33:/#`

Тепер у вас повинен бути запущений контейнер з активним сеансом bash. Ви можете використовувати цю сесію bash, щоб слідувати нашим посібникам і підручникам з швидкого старту.

## Що далі?
***
[**Команди запуску**](https://github.com/dapplicaio/waxio_document_ukrainian/wiki/%D0%9A%D0%BE%D0%BC%D0%B0%D0%BD%D0%B4%D0%B8-%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA%D1%83)
***