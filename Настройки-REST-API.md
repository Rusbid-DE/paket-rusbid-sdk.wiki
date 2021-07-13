## Изменения статуса посылки

### Описание

Запрос будет отправлен на указанный адрес после изменения статуса посылки

### Отправляемые параметры

| Имя        | Обязателен | Тип   | Описание                      |
| ---------- | ---------- | ----- | ----------------------------- |
| package_id | Да         | Число | Идентификатор посылки         |
| status_id  | Да         | Число | Идентификатор статуса посылки |

### Возвращаемые значения

Запрос ничего не должен возвращать

### Пример использования

```php
// Запрос будет отправлен на URL: https://example.ru/package.php
// Ниже приведен пример файла package.php

if(!isset($_REQUEST['package_id']) || !isset($_REQUEST['status_id']))
{
    die('Что то пошло не так!');
}

// API ключ полученный на странице (https://paket.rusbid.de/rest-api)
$api_key = 'hPMKKYFGkbsKs3tmGtVo1bnFtf7MiLRalPH30iA0KtQPHyWRJ';

use \Motokraft\PaketRusBid\PaketRusBid;

$paket = new PaketRusBid($api_key);
$package = $paket->getPackage();

if(!$result = $package->getItem($_REQUEST['package_id']))
{
    die('Посылка с ID:' . $_REQUEST['package_id'] . ' не найдена!');
}

echo 'ID: ' . $result->getId() . '<br>';
echo 'Вес: ' . $result->getWeight() . '<br>';
echo 'Фактический вес: ' . $result->getAWeight() . '<br>';
echo 'Трек номер: ' . $result->getTrack() . '<br>';

if(!$status = $result->getStatus())
{
    die('Статус посылки не определен!');
}

echo 'ID: ' . $status->getId() . '<br>';
echo 'Заголовок на Русском: ' . $status->getTitleRu() . '<br>';
echo 'Заголовок на Немецком: ' . $status->getTitleDe() . '<br>';

///////////////////////////////////////////////////////////////////

$status = $paket->getStatus();

if(!$result = $status->getItem($_REQUEST['status_id']))
{
    die('Статус с ID:' . $_REQUEST['status_id'] . ' не найден!');
}

echo 'ID: ' . $result->getId() . '<br>';
echo 'Заголовок на Русском: ' . $result->getTitleRu() . '<br>';
echo 'Заголовок на Немецком: ' . $result->getTitleDe() . '<br>';
```

***

## Изменение статуса наложенного платежа

### Описание

Запрос будет отправлен на указанный адрес после изменения статуса наложенного платежа.

### Отправляемые параметры

| Имя        | Обязателен | Тип   | Описание                                  |
| ---------- | ---------- | ----- | ----------------------------------------- |
| package_id | Да         | Число | Идентификатор посылки                     |
| status_id  | Да         | Число | Идентификатор статуса наложенного платежа |

### Возвращаемые значения

Запрос ничего не должен возвращать

### Пример использования

```php
// Запрос будет отправлен на URL: https://example.ru/pod.php
// Ниже приведен пример файла pod.php

if(!isset($_REQUEST['package_id']) || !isset($_REQUEST['status_id']))
{
    die('Что то пошло не так!');
}

// API ключ полученный на странице (https://paket.rusbid.de/rest-api)
$api_key = 'hPMKKYFGkbsKs3tmGtVo1bnFtf7MiLRalPH30iA0KtQPHyWRJ';

use \Motokraft\PaketRusBid\PaketRusBid;

$paket = new PaketRusBid($api_key);
$package = $paket->getPackage();

if(!$result = $package->getItem($_REQUEST['package_id']))
{
    die('Посылка с ID:' . $_REQUEST['package_id'] . ' не найдена!');
}

echo 'ID: ' . $result->getId() . '<br>';
echo 'Вес: ' . $result->getWeight() . '<br>';
echo 'Фактический вес: ' . $result->getAWeight() . '<br>';
echo 'Трек номер: ' . $result->getTrack() . '<br>';

$podstatus = $paket->getPodStatus();

if(!$status = $podstatus->getItem($_REQUEST['status_id']))
{
    die('Статус с ID:' . $_REQUEST['status_id'] . ' не найден!');
}

echo 'ID: ' . $status->getId() . '<br>';
echo 'Заголовок на Русском: ' . $status->getTitleRu() . '<br>';
echo 'Заголовок на Немецком: ' . $status->getTitleDe() . '<br>';
```