Основна мережа WAX надає набір ендпойнтів **nodeos** API (RPC API), дозволяючи вам взаємодіяти з WAX блокчейном. В процесі експлуатації цей API доступний з `https://chain.wax.io`. 

Тепер, коли у вас є локальна нода, що працює на вашому локальному сервері розробки, ці ендпойнти можуть бути доступні з вашої локальної IP-адреси: `http://127.0.0.1:8888`. Цей API ендпойнт ініціалізується, коли ви передаєте параметр `plugin eosio::chain_api_plugin` в **nodeos**.

Щоб перевірити свій локальний RPC API, з командного рядка виконайте запит **curl** до ендпойнту get_info:

    curl --request POST \
    --url http://127.0.0.1:8888/v1/chain/get_info \
    --header 'content-type: application/x-www-form-urlencoded; charset=UTF-8'

Ви повинні отримати таку відповідь JSON:

    {
       "server_version":"448287d5",
       "chain_id":"cf057bbfb72640471fd910bcb67639c22df9f92470936cddc1ade0e2f2e7dc4f",
       "head_block_num":1937,
       "last_irreversible_block_num":1936,
       "last_irreversible_block_id":"000007905e94a4406ef34a227cf815154ac6886bf54deaa2d35db606cb4b667d",
       "head_block_id":"00000791a899e1751e60a13b77817f7243496cdd68010cd84505023200fd9e8a",
       "head_block_time":"2019-07-16T21:43:19.500",
       "head_block_producer":"eosio",
       "virtual_block_cpu_limit":1384557,
       "virtual_block_net_limit":7271761,
       "block_cpu_limit":199900,
       "block_net_limit":1048576,
       "server_version_string":"v1.7.3"
    }

> **Порада:** зверніть увагу на параметр "head_block_producer": "eosio". Локально, eosio є системною обліковим записом. Якщо ви зробите запит до WAX mainnet API, він поверне фактичного виробника блоку (наприклад, "head_block_producer": "strongblock1").

Для виклику цього ендпйонта повинен бути запущений **nodeos**. Якщо ні, ви отримаєте наступне повідомлення:

`curl: (7) Failed to connect to 127.0.0.1 port 8888: Connection refused`

## Додаткова інформація
Зверніться до [WAX RPC API](https://github.com/dapplicaio/waxio_document_ukrainian/wiki/WAX-RPC-API) для отримання додаткової інформації.

## Що далі?
***
[**Створити гаманець**](https://github.com/dapplicaio/waxio_document_ukrainian/wiki/%D0%A1%D1%82%D0%B2%D0%BE%D1%80%D0%B8%D1%82%D0%B8-%D0%B3%D0%B0%D0%BC%D0%B0%D0%BD%D0%B5%D1%86%D1%8C)
***