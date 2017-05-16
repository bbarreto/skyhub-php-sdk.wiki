### Listar todos os pedidos
``` php
$retorno = $skyhub->orders()->get($page, $limit, [$sale_system], $statuses);
```

### Pegar um único pedido
``` php
$retorno = $skyhub->orders($id)->get();
```