## Marina Quotations
```
GET: /api/marina/quotations/ -> redirige a /api/quotations/active ✔️ 💯
GET: /api/marina/quotations/:group ✔️ 💯
GET: /api/marina/quotations/:id ✔️ 💯
POST: /api/marina/quotations/✔️ 💯
PATCH: /api/marina/quotations/:id/sent/ ✔️ 💯 (Falta las plantillas del lado del front)
PATCH: /api/marina/quotations/:id/accept/
PATCH: /api/marina/quotations/:id/validate/
PATCH: /api/marina/quotations/:id/decline/
PATCH: /api/marina/quotations/:id/pay/
PATCH: /api/marina/quotations/:id/pay-moratorium/
PATCH: /api/marina/quotations/:id/add-moratorium/
PATCH: /api/marina/quotations/:id/cancel/
PATCH: /api/marina/quotations/:id/delete/
PATCH: /api/marina/quotations/:id/arrive/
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

##  Slips Occupation
```
GET: /api/slips-occupation/
POST: /api/slips-occupation/
PUT: /api/slips-occupation/:id
DELETE: /api/slips-occupation/:id
```

## Slips
```
GET: /api/slips/
```

## Slip Types
```
GET: /api/slip-types/
```

## LÓGICA DE ESTATUS Y GRUPOS DE LAS COTIZACIONES
-----

### Grupos

- Active [todas + las bloqueadas]
- Draft [1]
- Cancelled [10, 5]
- Deleted [12, 13]
- Finished [9]
- Inactive [11]

### Estatus

1. Borrador
2. Enviado
3. Aceptado
4. Validado
5. Declinado
6. Sin pagos
7. Pago Parcial
8. Pagada
9. Terminada
10. Cancelada
11. Eliminada
12. Inactiva
13. Caducada
14. Bloqueado