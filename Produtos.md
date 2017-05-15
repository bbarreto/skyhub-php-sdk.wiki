### Listar produtos
    $retorno = $skyhub->products()->get(1, 10);

### Pesquisar produto por SKU
    $retorno = $skyhub->products(102)->getBySku();

### Inserir novo produto
    $retorno = $skyhub->products()->insert([
        'sku'=>'TESTEABC',
        'description'=>'Produto de teste da API',
        'name'=>'Teste de produto'
    ]);

### Atualizar dados de um produto
    $retorno = $skyhub->products(102)->update([
        'name'=>'Mesa Lateral Paleta 40x40 Vermelha - TESTE 2'
    ]);

### Inserir variação de um produto
    $retorno = $skyhub->products('TESTEABC')->addVariation([
        "sku"=> "TESTEABC_VAR1",
        "qty"=> 100,
        "ean"=> "9823093830285"
    ]);

### Excluir produto por SKU
    $retorno = $skyhub->products('TESTEABC')->delete();

### Listar todas as URLs de um produto
    $retorno = $skyhub->products()->urls();

### Retornar urls de uma plataforma específica
    $retorno = $skyhub->products()->urls('Magento');