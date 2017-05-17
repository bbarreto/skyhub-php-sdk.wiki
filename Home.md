## Instalação
```
composer require bbarreto/skyhub-php-sdk
```

## Autenticando

``` php
include 'vendor/autoload.php';
use Skyhub\Marketplace;
$skyhub = new Skyhub\Marketplace();
$skyhub->setAuth('<user_skyhub>', '<api_key>');
```

### Alterar endpoint da API
```php
$skyhub->setEndpoint('https://localhost:8888/');
```

### Definir user-agent para as chamadas
```php
$skyhub->setUserAgent('lojaXYZ');
```

### Definir gerente de contas
O ID do gerente de contas serve para o processo de homologação. Deve ser fornecido pela SkyHub.
```php
$skyhub->setAccountManager('xW4o97fSesEw');
```

## Produtos

### Adicionando um produto

``` php
$produto = $skyhub->products()->insert([
    'sku'=>'72350973',
    'name'=>'Teste de produto',
    'description'=>'Produto de teste da API'
]);
```

### Consultando a lista de produtos

``` php
$produtos = $skyhub->products()->get(1, 10);
```

[Referência de produtos](https://github.com/bbarreto/skyhub-php-sdk/wiki/Produtos/)