### Listar variações de um produto
``` php
$variacoes = $skyhub->products(101)->variations()->get();
```

### Inserir variação de um produto
``` php
$retorno = $skyhub->products($sku_pai)->variations()->insert([
    "sku"=> "TESTEABC_VAR1",
    "qty"=> 100,
    "ean"=> "9823093830285"
]);
```

### Atualizar variação de um produto
``` php
$retorno = $skyhub->products()->variations()->update('TESTEABC_VAR1', [
    "qty"=> 100,
    "ean"=> "9823093830285"
]);
```

### Excluir variação de um produto
``` php
$retorno = $skyhub->products()->variations()->delete('TESTEABC_VAR1');
```