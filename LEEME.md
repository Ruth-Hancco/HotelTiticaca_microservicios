# Hotel Titicaca — Microservicios (Spring Boot 4.1.2 + Spring Cloud 2025.1.4 + Angular 22)

Repositorio: https://github.com/Ruth-Hancco/HotelTiticaca_microservicios

Documentación completa (arquitectura, transacciones, errores): **hotel/README.md**

## Contenido
| Carpeta | Qué es | Puerto |
|---|---|---|
| ms-config-server | Configuración centralizada (lee `config-data` desde GitHub) | 7070 |
| ms-eureka-server | Registro y descubrimiento | 8761 |
| ms-gateway-server | Único punto de entrada, CORS y rutas | 8080 |
| hotel/ms-habitacion-service | Habitaciones, tipos y tarifas (PostgreSQL) | 8091 |
| hotel/ms-huesped-service | Huéspedes (MySQL) | 8092 |
| hotel/ms-reserva-service | Reservas, check-in, check-out (MySQL, Feign + Circuit Breaker) | 8093 |
| hotel/ms-consumo-service | Servicios extra y consumos (PostgreSQL, Feign) | 8094 |
| hotel/ms-pago-service | Adelantos y pagos (PostgreSQL) | 8095 |
| hotel/hotel-frontend | Frontend Angular 22 | 4200 |
| config-data | Archivos `*-development.yml` que sirve el Config Server | — |

## Requisitos
JDK 17+, Maven (incluido como `mvnw`), PostgreSQL (postgres/123456), MySQL (root/123456),
Node.js 22.12+ y Angular CLI 22 (`npm install -g @angular/cli@22`).

## Ejecutar
1. Crear las bases de PostgreSQL con `hotel/bd/crear_bases.sql` (las de MySQL se crean solas).
2. Abrir la carpeta en IntelliJ (detecta el `pom.xml` raíz con los 8 microservicios).
3. Levantar en orden: **ms-config-server → ms-eureka-server → los 5 servicios de `hotel/` → ms-gateway-server**.
4. Frontend:
   ```
   cd hotel/hotel-frontend
   npm install
   ng serve -o
   ```
5. Abrir http://localhost:4200 (cada servicio carga datos de ejemplo la primera vez).

En Windows también se puede usar `powershell -ExecutionPolicy Bypass -File .\hotel\iniciar-hotel.ps1`.

> Si al inicio aparece «servicio no disponible», esperar ~30 s a que los servicios se registren en Eureka.