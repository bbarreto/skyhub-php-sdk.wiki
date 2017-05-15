### Consultar constantes de status de pedidos
``` php
$retorno = $skyhub->statusTypes();
```

### Listar todos os tipos de status cadastrados
``` php
$retorno = $skyhub->statuses()->get();
```

### Inserir novo status
``` php
$retorno = $skyhub->statuses()->insert('statusX', 'desc x', 'APPROVED');
```

### Atualizar status
``` php
$retorno = $skyhub->statuses($id)->update($label, $type);
```

### Excluir status
``` php
$retorno = $skyhub->statuses($id)->delete();
```