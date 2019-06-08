## Clients
```
GET: /api/clients/
GET: /api/clients/:id/
	- obtiene todo su desmadrito
POST: /api/clients/
PUT: /api/clients/:id/
DELETE: /api/clients/:id
	- elim el cliente
	- elim sus cuentas bancarias
	- elim sus razones sociales
	- elim su firma electrónica
	- elim su cartera electrónica
```

## Bank Account
```
GET: /api/clients/:id/bank-account/
POST: /api/clients/:id/bank-account/
PUT: /api/clients/:id/bank-account/:id
DELETE: /api/clients/:id/bank-account/:id
```

## Social Reason
```
GET: /api/clients/:id/social-reason/
POST: /api/clients/:id/social-reason/
PUT: /api/clients/:id/social-reason/:id
DELETE: /api/clients/:id/social-reason/:id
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