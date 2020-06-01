WAX-CDT надає каталог **wax-cdt/examples**, в який входять наступні приклади смарт-контрактів:

* Hello World
* Приклад multi_index
* Приклад вбудованої транзакції

Кожен проект включає в себе два файли **CMakeLists.txt**: один в кореневому каталозі проекту, а інший в каталозі проектів **src**. Ви можете використовувати ці файли для автоматичної генерації файлів WASM і ABI для прикладів проектів.
У цьому посібнику ви дізнаєтеся, як використовувати сценарії **make** для створення прикладу Hello World.

> **Примітка:** Ці зразки були створені за допомогою **eosio-init** (частина набору інструментів "[Опції WAX-CDT](https://github.com/dapplicaio/waxio_document_ukrainian/wiki/%D0%9E%D0%BF%D1%86%D1%96%D1%97-WAX-CDT)"). Зверніться до розділу «[Створення смарт-контракту](https://github.com/dapplicaio/waxio_document_ukrainian/wiki/%D0%A1%D1%82%D0%B2%D0%BE%D1%80%D0%B5%D0%BD%D0%BD%D1%8F-%D1%81%D0%BC%D0%B0%D1%80%D1%82-%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%B0%D0%BA%D1%82%D1%83)», щоб налаштувати ці сценарії для ваших смарт-контрактів.

## Скомпілюйте Hello World

Щоб скомпілювати приклад Hello World:

1. З командного рядка перейдіть до **wax-cdt/examples/hello**.

`cd wax-cdt/examples/hello`

2. Cтворіть каталог **build**.

`mkdir build`

> **Примітка:** За замовчуванням eosio-init створює каталог **build**. Оскільки цей каталог порожній, він не завантажений в Git. Якщо ви використовуєте eosio-init для [Створення смарт-контракту](https://github.com/dapplicaio/waxio_document_ukrainian/wiki/%D0%A1%D1%82%D0%B2%D0%BE%D1%80%D0%B5%D0%BD%D0%BD%D1%8F-%D1%81%D0%BC%D0%B0%D1%80%D1%82-%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%B0%D0%BA%D1%82%D1%83), вы сможете пропустить этот шаг.

3. Перейдіть в каталог **build**

`cd build`

4. Ініціалізуйте **cmake** із каталогу **wax-cdt/examples/hello**, щоб записати необхідні файли збірки в каталог **build**.

`cmake ..`

Консоль виведе наступні завдання збірки:

    -- The C compiler identification is GNU 7.4.0
    -- The CXX compiler identification is GNU 7.4.0
    -- Check for working C compiler: /usr/bin/cc
    -- Check for working C compiler: /usr/bin/cc -- works
    -- Detecting C compiler ABI info
    -- Detecting C compiler ABI info - done
    -- Detecting C compile features
    -- Detecting C compile features - done
    -- Check for working CXX compiler: /usr/bin/c++
    -- Check for working CXX compiler: /usr/bin/c++ -- works
    -- Detecting CXX compiler ABI info
    -- Detecting CXX compiler ABI info - done
    -- Detecting CXX compile features
    -- Detecting CXX compile features - done
    -- Setting up Eosio Wasm Toolchain 1.6.1 at /usr/local/eosio.cdt
    CMake Warning (dev) in CMakeLists.txt:
      No cmake_minimum_required command is present.  A line of code such as

        cmake_minimum_required(VERSION 3.10)

      should be added at the top of the file.  The version specified may be lower
      if you wish to support older CMake versions for this project.  For more
      information run "cmake --help-policy CMP0000".
    This warning is for project developers.  Use -Wno-dev to suppress it.

    -- Configuring done
    -- Generating done
    -- Build files have been written to: waxblockchain/wax-blockchain/wax-cdt/examples/hello/build

5. Збірка скриптів.

`make`

Консоль виведе наступні завдання збірки:

    [  5%] Performing build step for 'hello_project'
    [100%] Built target hello
    [ 11%] No install step for 'hello_project'
    [ 16%] No test step for 'hello_project'
    [ 22%] Completed 'hello_project'
    [ 50%] Built target hello_project
    [ 55%] Performing configure step for 'hello_tests_project'

Створіть сценарії. Тепер ви зможете знайти файли **hello.wasm** и **hello.abi** в каталозі **build/hello**.

## Що далі?
***
[**Інструменти збірки WAX-CDT**](https://github.com/dapplicaio/waxio_document_ukrainian/wiki/%D0%86%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B8-%D0%B7%D0%B1%D1%96%D1%80%D0%BA%D0%B8-WAX-CDT)
***

