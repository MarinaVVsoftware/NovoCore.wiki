Ubicación en la repo de la documentación en Insomnia:
> https://github.com/MarinaVVsoftware/NovoCore/blob/master/docs/API%20Testing/Novocore-Clients.json

## Clients
```
GET: /api/clients/
GET: /api/clients/:id/
	- obtiene todo su desmadrito
POST: /api/clients/
PUT: /api/clients/:id/
DELETE: /api/clients/:id/
	- elim el cliente
	- elim sus cuentas bancarias
	- elim sus razones sociales
	- elim su firma electrónica
	- elim su cartera electrónica

GET: /api/clients/:id/account-statement/
        - obtiene la relación de pagos y deudas
        - calcula las deudas actuales del cliente
        - calcula las fechas de pagos y cargos moratorios del cliente
```

## Bank Account
```
GET: /api/clients/:id/bank-account/
PUT: /api/clients/:id/bank-account/:number
DELETE: /api/clients/:id/bank-account/:number
```

## Social Reason
```
GET: /api/clients/:id/social-reason/
PUT: /api/clients/:id/social-reason/:rfc
DELETE: /api/clients/:id/social-reason/:rfc
```

## Electronic Wallet
```
GET: /api/clients/:id/electronic-wallet/
POST: /api/clients/:id/electronic-wallet/
```

## Electronic Wallet Historic
```
GET: /api/clients/:id/electronic-wallet-historic/
```