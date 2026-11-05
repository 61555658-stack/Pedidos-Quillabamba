# QUILLAYAA — Pedidos Quillabamba

Plataforma de delivery local para Quillabamba. Los clientes pueden explorar restaurantes, hacer pedidos y consultar su estado; los negocios gestionan pedidos y caja; los repartidores atienden entregas; y la administración supervisa la operación.

La interfaz web está diseñada para adaptarse a celulares y computadoras.

## Funcionalidades

- Catálogo de restaurantes, carrito y proceso de compra.
- Historial, seguimiento y constancias de pedidos para clientes.
- Paneles para negocios, cajeros, repartidores y administración.
- Gestión de pedidos, turnos de caja y asignación de repartidores.
- Inicio de sesión y permisos según el rol del usuario.
- API para conectar la aplicación web con los datos y las operaciones.

## Tecnologías

- **Monorepo y paquetes:** pnpm workspaces.
- **Lenguaje:** TypeScript; Node.js 24 para el entorno del proyecto.
- **Frontend:** React 19, Vite, Tailwind CSS 4, TanStack Query y Wouter.
- **Componentes e interacción:** Radix UI, Lucide, Framer Motion y Recharts.
- **API:** Express 5.
- **Datos:** PostgreSQL, `pg`, Drizzle ORM y Drizzle Kit.
- **Contratos y validación:** OpenAPI, Zod y Orval para generar clientes y esquemas.

## Estructura del proyecto

```text
artifacts/
  pedidos-quillabamba/  Aplicación web
  api-server/           API Express
lib/
  api-spec/             Especificación y generación de la API
  api-client-react/     Cliente y hooks para React
  api-zod/              Esquemas compartidos de validación
  db/                   Conexión y esquema de PostgreSQL
scripts/                Scripts de soporte del monorepo
```

## Requisitos

- Node.js 24.
- pnpm.
- PostgreSQL accesible para la aplicación.

La API necesita `DATABASE_URL` con la conexión a PostgreSQL. Algunas funciones requieren configuración adicional en el entorno: `SENDGRID_API_KEY` y `SENDGRID_FROM_EMAIL` para correo, `CROMA_API_KEY` para las consultas que usan ese servicio y `PRIVATE_OBJECT_DIR` para archivos privados. Configura los valores sensibles como secretos del entorno; no los guardes en el repositorio.

## Instalación y ejecución

Desde la raíz del proyecto:

```bash
pnpm install
```

Configura las variables de entorno necesarias y ejecuta la API y la web en terminales separadas:

```bash
pnpm --filter @workspace/api-server run dev
```

```bash
pnpm --filter @workspace/pedidos-quillabamba run dev
```

En Replit, estos servicios corresponden a los workflows **API Server** y **web**. La aplicación web usa el puerto configurado por Vite y se comunica con la API del proyecto.

## Comandos útiles

```bash
# Revisar tipos en los paquetes y artefactos
pnpm run typecheck

# Revisar tipos y compilar los paquetes
pnpm run build

# Compilar solo la aplicación web
pnpm --filter @workspace/pedidos-quillabamba run build

# Regenerar cliente y esquemas desde la especificación OpenAPI
pnpm --filter @workspace/api-spec run codegen
```

Para aplicar cambios del esquema a una base de datos de desarrollo:

```bash
pnpm --filter @workspace/db run push
```

Revisa los cambios antes de aplicarlos y no ejecutes este comando contra una base de datos de producción sin un procedimiento de migración revisado.
