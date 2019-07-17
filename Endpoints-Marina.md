Ubicación en la repo de la documentación en Insomnia:
> https://github.com/MarinaVVsoftware/NovoCore/blob/master/docs/API%20Testing/Novocore-Marina.json


## Marina Quotations
```
GET: /api/marina/quotations -> redirige a /api/quotations/?filterBy=active/ ✔️ 💯
GET: /api/marina/quotations?filterBy=[group]/ ✔️ 💯
GET: /api/marina/quotations/:id
POST: /api/marina/quotations/✔️ 💯
PATCH: /api/marina/quotations/:id/send/
PATCH: /api/marina/quotations/:id/accept/
PATCH: /api/marina/quotations/:id/validate/
PATCH: /api/marina/quotations/:id/decline/
PATCH: /api/marina/quotations/:id/pay/
PATCH: /api/marina/quotations/:id/add-moratorium/
PATCH: /api/marina/quotations/:id/suspend/
GET: /api/marina/quotations/:id/cancel/
PATCH: /api/marina/quotations/:id/cancel/
PATCH: /api/marina/quotations/:id/delete/
PATCH: /api/marina/quotations/:id/arrive/
PATCH: /api/marina/quotations/:id/arrival-date/
```

## Marina Quotation Status
```
GET: /api/marina/quotation-status/
```

## Marina Mooring Tariff
```
GET: /api/marina/mooring-rates/
POST: /api/marina/mooring-rates/:type
PUT: /api/marina/mooring-rates/:type/:id
DELETE: /api/marina/mooring-rates/:type:/id
```

## Marina Mooring Tariff Types
```
GET: /api/marina/mooring-rate-types/
```

## Marina Quotation Services
```
GET: /api/marina/quotation-services/
POST: /api/marina/quotation-services/
```

## Marina Quotation Service Types
```
GET: /api/marina/quotation-service-types/
```

##  Slips Occupation
```
GET: /api/marina/slips-occupation/
GET: /api/marina/slips-occupation/:quotation
POST: /api/marina/slips-occupation/
PUT: /api/marina/slips-occupation/:quotation
```

## Slips
```
GET: /api/marina/slips/  ✔️💯
```

## Slip Types
```
GET: /api/marina/slip-types/  ✔️💯
```

## Marina Quotation Timeline
```
GET: /api/marina/quotations/:id/timeline/  ✔️💯
POST: /api/marina/quotations/:id/timeline/  ✔️💯
```

## Marina Quotation Timeline Types
```
GET: /api/marina/timeline-types/  ✔️💯
```

## Notifications
```
GET: /api/marina/notifications/
GET: /api/marina/notifications/:quotation
POST: /api/marina/notifications/:quotation/
PATCH: /api/marina/notifications/:quotation/:notification
DELETE: /api/marina/notifications/:quotation/:notification
```

## Notification Types
```
GET: /api/marina/notification-types/
```


## Notification Status
```
GET: /api/marina/notifications-status/
```



## LÓGICA DE ESTATUS Y GRUPOS DE LAS COTIZACIONES
-----

### Grupos

- Draft [1]
- Active [2, 3, 4, 6, 7, 8, 9 ,10]
- Finished [11]
- Cancelled [5, 12, 13]
- Deleted [14]

### Estatus

1. Borrador
2. Enviado
3. Aceptado
4. Validado
5. Declinado
6. Sin pagos
7. Pago Parcial
8. Cargo Moratorio
9. Suspensión
10. Pagado
11. Terminado
12. Cancelado
13. Caducado
14. Eliminado