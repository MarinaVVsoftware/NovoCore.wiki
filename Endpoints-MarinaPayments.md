Ubicación en la repo de la documentación en Insomnia:
> https://github.com/MarinaVVsoftware/NovoCore/blob/master/docs/API%20Testing/Novocore-MarinaPayments.json

## Payment Methods
```
GET: /api/payment-methods/
```

## Marina Payment Quotation Services
```
GET: /api/marina/marina-payment-quotation-services/
GET: /api/clients/:id/marina-payment-quotation-services/
```

## Marina Quotation Debts
```
GET: /api/marina/marina-quotation-debts/
GET: /api/clients/:id/marina-quotation-debts/
GET: /api/clients/:id/boats/:name/marina-quotation-debts/
GET: /api/marina/quotations/:id/marina-quotation-debts/
```

## Marina Payment Moratorium Charges
```
GET: /api/marina/marina-moratorium-charges/
GET: /api/clients/:id/marina-moratorium-charges/
GET: /api/clients/:id/boats/:name/marina-moratorium-charges/
GET: /api/marina/quotations/:id/marina-moratorium-charges/
```