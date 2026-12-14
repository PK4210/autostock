# 🔧 AutoStock

**Sistema de gestión en la nube para casas de repuestos de vehículos y talleres** (Paraguay).
Ventas, stock, compras, caja, taller y facturación electrónica en una sola plataforma, que usan varios negocios a la vez.

> 🔒 **Código privado.** Este repositorio es solo una presentación del proyecto. Demo en vivo disponible a pedido.

<p align="center">
  <a href="https://www.youtube.com/watch?v=18wnHCNdZnE"><img src="https://img.youtube.com/vi/18wnHCNdZnE/maxresdefault.jpg" alt="AutoStock: del mostrador al taller"></a>
  <br><sub>▶️ <b>Demo:</b> del mostrador al taller (clic para ver en YouTube) · <a href="https://www.youtube.com/watch?v=RoL8zGnJEgg">versión vertical para celular</a></sub>
</p>

---

## El problema

Una casa de repuestos maneja miles de artículos, de muchas marcas, con varios precios, en una o más sucursales. Tiene que vender rápido en el mostrador, saber qué tiene en cada estante, controlar la caja, comprarle a proveedores y emitir facturas electrónicas válidas ante la SET. Normalmente eso se reparte entre varios programas que no se hablan entre sí.

## Qué hace

- 🛒 **Punto de venta** rápido para mostrador, con varias formas de pago, ventas a crédito y devoluciones.
- 📦 **Inventario**: stock por sucursal y por ubicación en estante, lotes, movimientos y controles de inventario.
- 🏷️ **Catálogo y precios**: marcas, políticas de precios, precios por cantidad e impresión de etiquetas.
- 🚚 **Compras y proveedores**: órdenes, pagos y devoluciones a proveedores.
- 💵 **Caja y finanzas**: apertura y cierre de caja, gastos, cuentas bancarias y terminales de tarjeta.
- 🔩 **Taller**: órdenes de trabajo para el servicio mecánico.
- 🧾 **Facturación electrónica SIFEN** (Paraguay), con impresión de tickets en impresoras térmicas mediante un agente local.
- 📊 **Dashboard y reportes** configurables, notificaciones push y auditoría de cada acción.
- 🏢 **Multi-negocio**: cada negocio entra por su propio dominio y tiene sus datos totalmente aislados; los módulos se activan según lo que contrata.
- 🛠️ **Panel de plataforma** aparte para dar de alta negocios, dominios, módulos, roles y permisos.
- 📱 Se instala como app (PWA) en celular o computadora.

## Arquitectura

```mermaid
flowchart LR
    N[Negocios<br/>su propio dominio] --> P[Caddy<br/>HTTPS automático]
    A[Administrador<br/>de plataforma] --> P
    P --> FE[App de negocios<br/>Next.js]
    P --> ADM[Panel de plataforma<br/>Next.js]
    FE --> API[API REST<br/>Spring Boot]
    ADM --> API
    API --> DB[(PostgreSQL<br/>datos aislados por negocio)]
    API --> R[(Redis)]
    API --> S[SIFEN<br/>facturación electrónica]
    API -.-> PA[Agente de impresión<br/>en el local]
```

- El navegador nunca habla directo con la API ni guarda credenciales sensibles: pasa por el servidor de Next.js.
- Certificados HTTPS emitidos automáticamente para cada dominio nuevo.
- Despliegue continuo con Docker Compose y GitHub Actions.

## Stack

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=flat&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js_15-000000?style=flat&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

- **Backend:** Java 21, Spring Boot 3, Spring Security con JWT, JPA, Flyway, Redis, generación de PDF.
- **Frontend:** Next.js 15, React 19, TypeScript, Tailwind CSS v4, Zod, react-hook-form, Zustand, Recharts.
- **Calidad:** más de 350 archivos de pruebas automáticas (JUnit en el backend, Vitest en el frontend) y CI en cada cambio.

---

Desarrollado por [Pedro Kazlauskas](https://github.com/PK4210).
