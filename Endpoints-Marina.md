## Marina Quotations
```
GET: /api/marina/quotations/ -> redirige a /api/quotations/active
GET: /api/marina/quotations/:group
        - group = active, deleted, draft, canceled
GET: /api/marina/quotations/:id
POST: /api/marina/quotations/
PATCH: /api/marina/quotations/:id/
PATCH: /api/marina/quotations/:id/<action>
	- <draft> crear borrador
	- <formal> convertir a cotización real 
	- <accept> aceptar
	- <validate> validar
	- <pay> pagar servicio
	- <pay-moratorium> pagar cargo moratorio
	- <add-moratorium> crear cargo moratorio
	- <cancel> cancelar
	- <delete> eliminar
	- <arrive> llegó el barco (arrived)
```

## Marina Quotation Status Types
```
GET: /api/marina/quotation-status/
```

## Marina Mooring Rates
```
GET: /api/marina/mooring-rates/
POST: /api/marina/mooring-rates/:type
PUT: /api/marina/mooring-rates/:type/:id
DELETE: /api/marina/mooring-rates/:type:/id
```

## Marina Mooring Rate Types
```
GET: /api/marina/mooring-rate-types/
```

## Marina Quotations Services
```
GET: /api/marina/quotation-services/
POST: /api/marina/quotation-services/
```

## Marina Service Types
```
GET: /api/marina/marina-services/
```