## Boats
```
GET: /api/clients/:id/boats/ ✔️ 💯
PUT: /api/clients/:id/boats/:name ✔️ 💯
PATCH: /api/clients/:id/boats/:name ✔️ 💯
DELETE: /api/clients/:id/boats/:name ✔️ 💯
```

## Boat Documents
```
GET: /api/clients/:id/boats/:name/boat-documents/ ✔️ 💯
PUT: /api/clients/:id/boats/:name/boat-documents/ ✔️ 💯
PUT: /api/clients/:id/boats/:name/boat-documents/:type ✔️ 💯
```

## Boat Documents Types
```
GET: /api/boats/boat-document-types/ ✔️ 💯
```

## Engines
```
GET: /api/clients/:id/boats/:name/engines
POST: /api/clients/:id/boats/:name/engine
PUT: /api/clients/:id/boats/:name/engines/:id
DELETE: /api/clients/:id/boats/:name/engines/:id
```

## Captains
```
GET: /api/clients/:id/boats/:name/captain
PUT: /api/clients/:id/boats/:name/captain
DELETE: /api/clients/:id/boats/:name/captain
```

## Responsible
```
GET: /api/clients/:id/boats/:name/responsable
PUT: /api/clients/:id/boats/:name/responsable
DELETE: /api/clients/:id/boats/:name/responsable
```

## Boat Electricity
```
GET: /api/clients/:id/boats/:name/boat-electricity
POST: /api/clients/:id/boats/:name/boat-electricity (creacion)
PUT: /api/clients/:id/boats/:name/boat-electricity/:id (modificacion)
DELETE: /api/clients/:id/boats/:name/boat-electricity/:id
```