# Plan de 12 semanas

**Ritmo:** 4 sesiones por semana de 1,5 a 2 horas (unas 7 horas en total). Si una semana no llegás, no pasa nada: seguí desde donde quedaste, no saltees.

**Regla de oro:** escribí vos el código. Si usás IA, que sea para que te explique algo, no para que lo escriba. En una entrevista tenés que poder defender cada línea.

**Al terminar cada sesión:** tildá la tarea, hacé commit y anotá en una línea qué aprendiste (al final de este archivo).

---

## Semana 1 — PHP orientado a objetos y Composer

- [ ] **S1.** Clases, interfaces, clases abstractas, `readonly` y tipos estrictos. Ejercicio: `practice/01-oop` con una interfaz `PaymentMethod` y dos implementaciones.
- [ ] **S2.** Inyección de dependencias: por qué pasar las dependencias por constructor. Reescribí el ejercicio para que una clase `Checkout` reciba un `PaymentMethod`.
- [ ] **S3.** Composer: `composer init`, autoload PSR-4 y namespaces. Mové el ejercicio a `practice/02-composer` con autoload.
- [ ] **S4.** Instalá una librería (por ejemplo `nesbot/carbon`) y usala. Leé qué hay dentro de `vendor/` y de `composer.lock`.

## Semana 2 — Tests y SQL

- [ ] **S1.** PHPUnit: tests de `Checkout` en `practice/03-phpunit`. Usá un *mock* o una clase falsa de `PaymentMethod`.
- [ ] **S2.** SQL: joins (inner, left), `GROUP BY` y `HAVING` sobre una base de ejemplo. Guardá las consultas en `practice/04-sql`.
- [ ] **S3.** Índices: qué son, `EXPLAIN` y cuándo conviene agregar uno. Probá una consulta antes y después de agregar un índice.
- [ ] **S4.** Transacciones y bloqueo: `BEGIN`, `COMMIT`, `ROLLBACK` y `SELECT ... FOR UPDATE`. Escribí en el README por qué hacen falta para descontar stock.

## Semana 3 — Laravel: primeros pasos

- [ ] **S1.** Creá Laravel en una carpeta aparte (`composer create-project laravel/laravel tmp`), copiá su contenido a la raíz del repo sin pisar este README, `PLAN.md` ni `docs/`, y levantalo con `php artisan serve`. Recorré la estructura de carpetas.
- [ ] **S2.** Laravel Bootcamp oficial: rutas, controladores y vistas (hasta donde llegues).
- [ ] **S3.** Migraciones y Eloquent: creá la tabla `products` según [docs/architecture.md](docs/architecture.md).
- [ ] **S4.** Seeders y factories: generá 50 productos de prueba.

## Semana 4 — API REST de productos

- [ ] **S1.** `routes/api.php`, controlador de API y `GET /api/products` con paginación.
- [ ] **S2.** Form Requests para validar: `POST` y `PATCH` de productos.
- [ ] **S3.** API Resources para dar formato a las respuestas. Filtros por SKU, nombre y stock bajo.
- [ ] **S4.** Primeros tests de API (`php artisan make:test`): listar, crear y fallar la validación.

## Semana 5 — Autenticación y roles

- [ ] **S1.** Sanctum: `POST /api/auth/token` y rutas protegidas.
- [ ] **S2.** Columna `role` en usuarios. Policies o Gates: solo `admin` crea y edita productos.
- [ ] **S3.** Tests: sin token → 401, con rol equivocado → 403.
- [ ] **S4.** Repaso: leé tu código de punta a punta y refactorizá lo que no se entienda.

## Semana 6 — Movimientos de stock

- [ ] **S1.** Tabla `stock_movements` y relación con `products`.
- [ ] **S2.** `POST /api/products/{sku}/stock` dentro de `DB::transaction` con `lockForUpdate()`. El stock nunca baja de 0.
- [ ] **S3.** Mové la lógica a una clase de servicio (`StockService`) para que el controlador quede corto.
- [ ] **S4.** Tests: movimiento válido, stock insuficiente y que se cree el registro de auditoría.

## Semana 7 — Importación CSV

- [ ] **S1.** `POST /api/imports/stock`: subir archivo y leerlo fila por fila.
- [ ] **S2.** Validá todas las filas primero y devolvé los errores con número de fila.
- [ ] **S3.** Opción "todo o nada": si una fila falla, no se aplica ninguna (transacción).
- [ ] **S4.** Tests con archivos CSV de ejemplo en `tests/fixtures`.

## Semana 8 — Docker y WooCommerce local

- [ ] **S1.** `docker-compose.yml` con la app, MySQL y Redis.
- [ ] **S2.** Sumá un contenedor de WordPress + WooCommerce. Creá productos con los mismos SKU.
- [ ] **S3.** Generá claves de la API REST de WooCommerce y probá `GET /wp-json/wc/v3/products` con Postman o curl.
- [ ] **S4.** Cliente HTTP de Laravel: clase `WooCommerceClient` que lea las claves desde `.env`.

## Semana 9 — Colas: stock hacia WooCommerce

- [ ] **S1.** Colas con Redis. Job `PushStockToWooCommerce`.
- [ ] **S2.** Despachá el job después del commit de cada movimiento (`afterCommit`).
- [ ] **S3.** Reintentos con espera creciente (`tries`, `backoff`) y tabla `sync_logs`.
- [ ] **S4.** Tests con `Http::fake()` y `Queue::fake()`.

## Semana 10 — Webhooks: pedidos desde WooCommerce

- [ ] **S1.** Endpoint `POST /api/webhooks/woocommerce/orders` y verificación de la firma `X-WC-Webhook-Signature`.
- [ ] **S2.** Tabla `orders`. Si el pedido ya existe, responder 200 sin repetir nada.
- [ ] **S3.** Job que descuenta stock por cada producto del pedido.
- [ ] **S4.** Configurá el webhook en el WooCommerce local, hacé un pedido de prueba y mirá el resultado de punta a punta.

## Semana 11 — Conciliación y logs

- [ ] **S1.** Comando `php artisan sync:reconcile` que compara el stock local con el de WooCommerce.
- [ ] **S2.** Programalo para que corra cada hora (scheduler).
- [ ] **S3.** `GET /api/sync-logs` con filtros.
- [ ] **S4.** Tests de la conciliación y del endpoint de logs.

## Semana 12 — Pulido y publicación

- [ ] **S1.** GitHub Actions: tests en cada push. Insignia en el README.
- [ ] **S2.** README final: cómo levantarlo, capturas o GIF, decisiones técnicas.
- [ ] **S3.** Deploy en un servidor barato o en un servicio gratuito, con un WooCommerce de demo.
- [ ] **S4.** Actualizá LinkedIn, el CV y Upwork: "Backend Developer PHP (Laravel · WordPress)". Fijá el repo en tu perfil.

---

## Después de la semana 12

- Redis como caché, patrones de diseño (Repository, Strategy), nociones de diseño de sistemas.
- Inertia + React para sumarle un panel visual.
- Empezar a postularte a puestos de backend PHP o Laravel semi senior.

## Recursos

- Documentación de Laravel: laravel.com/docs
- Laravel Bootcamp (oficial, gratis): bootcamp.laravel.com
- Laracasts, "30 Days to Learn Laravel" (gratis)
- Aprendible (en español)
- Documentación de la API REST de WooCommerce: woocommerce.github.io/woocommerce-rest-api-docs

## Diario de aprendizaje

| Fecha | Sesión | Qué aprendí |
| --- | --- | --- |
| | | |
