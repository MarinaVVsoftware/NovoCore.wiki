## Clients
```
GET: /api/clients/
GET: /api/clients/:id/
	- obtiene todo su desmadrito
PUT: /api/clients/:id/
	- crea el cliente
	- crea sus cuentas bancarias
	- crea sus razones sociales
	- crea su firma electrónica
	- crea su cartera electrónica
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
	- crea un "historic"
```

## Electronic Wallet Historic
```
GET: /api/clients/:id/electronic-wallet-historic/
```