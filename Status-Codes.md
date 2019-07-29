## Status Codes

Estos son los status codes utilizados dentro de la API de Novocore.

- 200 (OK) todo ok + respuesta en body
- 201 (Created) se recibe solicitud y se procesa antes de la respuesta
- 202 (Accepted) se recibe solicitud, pero es procesada después de la respuesta
- 204 (No Content) todo ok sin respuesta en body
- 400 (Bad Request) error genérico
- 401 (Unauthorized) falta de autorización
- 403 (Forbidden) tienes autorización, pero no el permiso
- 404 (Not found) URI equivocada
- 405 (Method Not Allowed) URI correcta, pero no es el método correcto
- 406 (Not Acceptable) falta de headers necesarios o headers con datos incorrectos