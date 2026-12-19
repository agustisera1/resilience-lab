# Resilience Lab

Laboratorio de backend para implementar patrones de resiliencia en una pasarela de pagos. La idea es entender cada patrón implementándolo desde cero, sin una librería que ya lo resuelva, y más adelante sumarlo a Greenaway como su pasarela de pagos.

Hecho con Node.js, TypeScript y Express, sobre una arquitectura hexagonal (puertos y adaptadores).

![Flujo de un cobro](docs/architecture/charge.svg)

## Qué hay hoy

- `POST /charge` y `POST /refund` contra un procesador de pagos simulado.
- Validación de cada pedido contra reglas de negocio antes de llamar al procesador.
- Un circuit breaker que protege las llamadas al procesador, con timeout en cada llamada.
- Las piezas se conectan al arrancar la app en `main.ts`, sin un framework de inyección de dependencias.
- Tests con Vitest, sin levantar el servidor ni el procesador.

## El procesador simulado

Imita (con mucha modestia) la API de Stripe. Los últimos cuatro dígitos de la tarjeta fuerzan cada caso:

| `last4` | Respuesta | Para el breaker |
|---|---|---|
| `0002` | Tarjeta rechazada (402) | Respuesta válida |
| `0500` | Procesador caído | Falla |
| `0001` | Tarda 30 segundos | Falla por timeout |
| Cualquier otro | Cobro aprobado | Respuesta válida |

## Circuit breaker

Después de 5 fallas seguidas se abre y rechaza las llamadas al instante durante 15 segundos. Pasado ese tiempo deja pasar una sola petición de prueba. Si responde bien se cierra, y si falla se vuelve a abrir. Una llamada que tarda más de 10 segundos cuenta como falla.

Los tests cubren dos casos que aparecieron al romperlo. Una falla que llega con el circuito ya abierto no reinicia la espera, y mientras se prueba si el procesador volvió pasa una sola petición.

Por ahora el estado vive en la memoria del proceso, así que cada instancia tiene el suyo.

## Cómo correrlo

Necesita un `.env` en la raíz:

```
hostname=127.0.0.1
port=3000
```

```
npm install
npm run dev
npm test
```

En `src/tests/postman/` hay ejemplos de pedidos para probar cada caso.

## Estructura

```
src/
├── domain/            Modelos, reglas de negocio y puertos
├── application/       Casos de uso: cobrar y reembolsar
├── infrastructure/
│   ├── ingress/http/  Servidor Express
│   └── egress/        Adaptador del procesador y circuit breaker
├── stubs/             Procesador simulado
└── tests/
```

## Próximos pasos

- Pasar el circuit breaker a un decorator sobre el adaptador, para que el caso de uso no dependa de infraestructura.
- Idempotencia de pedidos y conciliación de los cobros que quedaron sin respuesta.
- Reembolsos asíncronos.
- Retries con backoff, rate limiting sobre la API y graceful shutdown.
- Observabilidad y trazabilidad.
- Compartir el estado del breaker entre instancias con Redis.
