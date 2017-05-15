### Consultar histórico de frete
``` php
$frete = $skyhub->freight();

//definir filtros
$frete->page = 1;
$frete->saleSystems = ['Submarino', 'Americanas'];

$retorno = $frete->get();
```