# postgres-multitenant-boilerplate

Estructura base para SaaS multi-tenant con PostgreSQL.

Cada cliente tiene su propio schema aislado. La separación de datos se hace a nivel de base de datos con row-level security, no en el código.

Lo construí cuando estaba diseñando la arquitectura de Udix y necesitaba asegurarme de que los datos de un cliente nunca podían cruzarse con los de otro.

Stack: Node.js, PostgreSQL, JWT.
