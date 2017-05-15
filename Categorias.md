### Listar todas as categorias
``` php
$retorno = $skyhub->categories()->get();
```

### Inserir categoria
``` php
$retorno = $skyhub->categories()->insert($id, $label);
```

Exemplo:
``` php
$retorno = $skyhub->categories()->insert(3905, 'Sofás');
```

### Atualizar categoria

``` php
$retorno = $skyhub->categories($id)->update($label);
```

Exemplo:
``` php
$retorno = $skyhub->categories(3905)->update('Sofás e Poltronas');
```

### Excluir categoria
``` php
$retorno = $skyhub->products($id)->delete();
```

Exemplo:
``` php
$retorno = $skyhub->products(3905)->delete();
```