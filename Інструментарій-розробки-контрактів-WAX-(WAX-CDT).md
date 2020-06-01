[Інструментарій розробки контрактів WAX (WAX-CDT)](https://github.com/worldwide-asset-exchange/wax-cdt) включає в себе C / C ++ API і набір інструментів на основі [Clang](https://clang.llvm.org/), використовуваний для створення і розгортання ваших смарт-контрактів.

Інструменти WAX-CDT включені в образ Docker **waxteam/dev**, і ми також надаємо окремий образ Docker **waxteam/cdt**. Щоб запустити інтерактивний контейнер WAX-CDT, ви можете використовувати наступні команди:

`docker run -it --name waxcdt -v /var/share/wax:/wax waxteam/cdt bash`

Зверніться до нашого [Посібнику по швидкому запуску Docker](https://github.com/dapplicaio/waxio_document_ukrainian/wiki/%D0%9F%D0%BE%D1%81%D1%96%D0%B1%D0%BD%D0%B8%D0%BA-%D0%BF%D0%BE-%D1%88%D0%B2%D0%B8%D0%B4%D0%BA%D0%BE%D0%BC%D1%83-%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA%D1%83-Docker) для отримання додаткової інформації.

Якщо ви хочете отримати доступ до наших зразків контрактів і сценаріїв з локального диска або вам потрібно встановити WAX-CDT замість використання Docker, ви можете використовувати цей посібник, щоб завантажити і при необхідності зібрати вихідний код WAX-CDT.

***
**Важливе зауваження:** В даний час попередньо скомпільовані пакети недоступні. Підтримка недоступна при складанні WAX-CDT з вихідного коду.
***

## Що включено
* Бібліотека API C/C ++ для зв'язку з WAX блокчейном
* Зразки смарт-контрактів для прискорення розробки dApp
* Інструменти для створення нових шаблонів смарт-контрактів
* Сценарії і інструменти CMake для створення оптимізованих, високопродуктивних файлів WASM
* Підтримка рікардіанських файлів

Коли ви будете готові розгорнути ваш смарт-контракт в локальному середовищі розробки або в мережі WAX, ви можете використовувати [Інструментарій розробки контрактів WAX (WAX-CDT)](https://github.com/worldwide-asset-exchange/wax-cdt) для перетворення вашого контракту в файл WebAssembly (WASM). Ви також можете використовувати WAX-CDT для створення файлу Application Binary Interface (ABI), який включає в себе [Рікардіанскі контракти](https://github.com/dapplicaio/waxio_document_ukrainian/wiki/%D0%A0%D1%96%D0%BA%D0%B0%D1%80%D0%B4%D1%96%D0%B0%D0%BD%D1%81%D0%BA%D1%96-%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%B0%D0%BA%D1%82%D0%B8) і [Рікардіанскі положення](https://github.com/dapplicaio/waxio_document_ukrainian/wiki/%D0%A0%D1%96%D0%BA%D0%B0%D1%80%D0%B4%D1%96%D0%B0%D0%BD%D1%81%D1%8C%D0%BA%D1%96-%D0%BF%D0%BE%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%BD%D1%8F).

* **Файли WebAssembly (WASM):** Файл WASM - це компактний двійковий формат вашого C++ смарт-контракту, оптимізований для швидкості і продуктивності в мережі. WAX блокчейн використовує цей файл для виконання дій, визначених у вашому смарт-контракті.

* **Файли Application Binary Interface (ABI):** Файл ABI є опис JSON структур, типів, дій, таблиць та інших визначень вашого смарт-контракту. Це дозволяє розробникам і клієнтським інтерфейсам легко інтерпретувати функціональність вашого контракту.

### Приклад ABI
Цей приклад включає в себе Рікардіанський контракт для дії «hi» і Рікардіанське положення для контракту.

    {
        "____comment": "This file was generated with eosio-abigen. DO NOT EDIT Fri Jul 19 13:36:50 2019",
        "version": "eosio::abi/1.1",
        "structs": [
            {
                "name": "hi",
                "base": "",
                "fields": [
                    {
                        "name": "user",
                        "type": "name"
                    }
                ]
            }
        ],
        "types": [],
        "actions": [
            {
                "name": "hi",
                "type": "hi",
                "ricardian_contract": "### Parameters\nInput parameters:\n\n* `user` (string to include in the output)\n\nImplied parameters: \n\n* `account_name` (name of the party invoking and signing the contract)\n\n### Intent\nINTENT. The intention of the author and the invoker of this contract is to print output. It shall have no other effect.\n\n### Term\nTERM. This Contract expires at the conclusion of code execution."
            }
        ],
        "tables": [],
        "ricardian_clauses": [
            {
                "id": "Warranty",
                "body": "The invoker of the contract action shall uphold its Obligations under this Contract in a timely and workmanlike manner, using knowledge and recommendations for performing the services which meet generally acceptable standards set forth by EOS.IO Blockchain Block Producers."
            },
            {
                "id": "Default",
                "body": "The occurrence of any of the following shall constitute a material default under this Contract:"
            },
            {
                "id": "Remedies",
                "body": "In addition to any and all other rights a party may have available according to law, if a party defaults by failing to substantially perform any provision, term or condition of this Contract, the other party may terminate the Contract by providing written notice to the defaulting party. This notice shall describe with sufficient detail the nature of the default. The party receiving such notice shall promptly be removed from being a Block Producer and this Contract shall be automatically terminated."
            },
            {
                "id": "ForceMajeure",
                "body": "If performance of this Contract or any obligation under this Contract is prevented, restricted, or interfered with by causes beyond either party's reasonable control (\"Force Majeure\"), and if the party unable to carry out its obligations gives the other party prompt written notice of such event, then the obligations of the party invoking this provision shall be suspended to the extent necessary by such event. The term Force Majeure shall include, without limitation, acts of God, fire, explosion, vandalism, storm or other similar occurrence, orders or acts of military or civil authority, or by national emergencies, insurrections, riots, or wars, or strikes, lock-outs, work stoppages, or supplier failures. The excused party shall use reasonable efforts under the circumstances to avoid or remove such causes of non-performance and shall proceed to perform with reasonable dispatch whenever such causes are removed or ceased. An act or omission shall be deemed within the reasonable control of a party if committed, omitted, or caused by such party, or its employees, officers, agents, or affiliates."
            },
            {
                "id": "DisputeResolution",
                "body": "Any controversies or disputes arising out of or relating to this Contract will be resolved by binding arbitration under the default rules set forth by the EOS.IO Blockchain. The arbitrator's award will be final, and judgment may be entered upon it by any court having proper jurisdiction."
            },
            {
                "id": "Agreement",
                "body": "This Contract contains the entire agreement of the parties, and there are no other promises or conditions in any other agreement whether oral or written concerning the subject matter of this Contract. This Contract supersedes any prior written or oral agreements between the parties."
            },
            {
                "id": "Severability",
                "body": "If any provision of this Contract will be held to be invalid or unenforceable for any reason, the remaining provisions will continue to be valid and enforceable. If a court finds that any provision of this Contract is invalid or unenforceable, but that by limiting such provision it would become valid and enforceable, then such provision will be deemed to be written, construed, and enforced as so limited."
            },
            {
                "id": "Amendment",
                "body": "This Contract may be modified or amended in writing by mutual agreement between the parties, if the writing is signed by the party obligated under the amendment."
            },
            {
                "id": "GoverningLaw",
                "body": "This Contract shall be construed in accordance with the Maxims of Equity."
            },
            {
                "id": "Notice",
                "body": "Any notice or communication required or permitted under this Contract shall be sufficiently given if delivered to a verifiable email address or to such other email address as one party may have publicly furnished in writing, or published on a broadcast contract provided by this blockchain for purposes of providing notices of this type."
            },
            {
                "id": "WaiverOfContractualRight",
                "body": "The failure of either party to enforce any provision of this Contract shall not be construed as a waiver or limitation of that party's right to subsequently enforce and compel strict compliance with every provision of this Contract."
            },
            {
                "id": "ArbitratorsFeesToPrevailingParty",
                "body": "In any action arising hereunder or any separate action pertaining to the validity of this Agreement, both sides shall pay half the initial cost of arbitration, and the prevailing party shall be awarded reasonable arbitrator's fees and costs."
            },
            {
                "id": "ConstructionAndInterpretation",
                "body": "The rule requiring construction or interpretation against the drafter is waived. The document shall be deemed as if it were drafted by both parties in a mutual effort."
            },
            {
                "id": "InWitnessWhereof",
                "body": "In witness whereof, the parties hereto have caused this Agreement to be executed by themselves or their duly authorized representatives as of the date of execution, and authorized as proven by the cryptographic signature on the transaction that invokes this contract."
            }
        ],
        "variants": [],
        "abi_extensions": []
    }

## Що далі?
***
[**Установка WAX-CDT**](https://github.com/dapplicaio/waxio_document_ukrainian/wiki/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-WAX-CDT)
***

