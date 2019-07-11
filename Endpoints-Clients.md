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
```

## Bank Account
```
GET: /api/clients/:id/bank-accounts/
PUT: /api/clients/:id/bank-accounts/:number
DELETE: /api/clients/:id/bank-accounts/:number
```

## Social Reason
```
GET: /api/clients/:id/social-reasons/
PUT: /api/clients/:id/social-reasons/:rfc
DELETE: /api/clients/:id/social-reasons/:rfc
```

## Electronic Wallet
```
GET: /api/clients/:id/electronic-wallet/
POST: /api/clients/:id/electronic-wallet/
PATCH: /api/clients/:id/electronic-wallet/marina
```

## Electronic Wallet Historic
```
GET: /api/clients/:id/electronic-wallet-historic/
```