### Inserir atributo
``` php
$retorno = $skyhub->attributes()->insert('color', 'Cor', [
    'Verde', 'Vermelho', 'Azul'
]);
```

### Atualizar atributo
``` php
$retorno = $skyhub->attributes('color')->update('Cor do móvel', [
    'Preto', 'Branco', 'Verde', 'Vermelho', 'Azul'
]);
```