### Iniciar fila
``` php
$queue = $skyhub->queue();
```

### Recuperar pedido
``` php
$order = $queue()->get();
```

### Excluir item da fila
``` php
$queue->setId($order['code']);
$delete = $queue()->delete();
```