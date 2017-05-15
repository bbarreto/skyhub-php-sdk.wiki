### Listar produtos
``` php
$retorno = $skyhub->products()->get($page, $per_page);
```

### Pesquisar produto por SKU
``` php
$retorno = $skyhub->products(102)->getBySku();
```

### Inserir novo produto
``` php
$retorno = $skyhub->products()->insert([
    'sku'=>'TESTEABC',
    'description'=>'Produto de teste da API',
    'name'=>'Teste de produto'
]);
```

### Atualizar dados de um produto
``` php
$retorno = $skyhub->products($sku)->update([
    'name'=>'Mesa Lateral Paleta 40x40 Vermelha - TESTE 2'
]);
```

### Inserir variação de um produto
``` php
$retorno = $skyhub->products($sku)->addVariation([
    "sku"=> "TESTEABC_VAR1",
    "qty"=> 100,
    "ean"=> "9823093830285"
]);
```

### Excluir produto por SKU
``` php
$retorno = $skyhub->products($sku)->delete();
```

### Listar todas as URLs de um produto
``` php
$retorno = $skyhub->products()->urls();
```

### Retornar urls de uma plataforma específica
``` php
$retorno = $skyhub->products()->urls('Magento');
```