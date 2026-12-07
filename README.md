# QUILLA-YAA!

## Video de presentación de QUILLA-YAA!

[**▶ Ver video de QUILLA-YAA!**](https://61555658-stack.github.io/Pedidos-Quillabamba/)

**Elige · Pide · Recibe.** Descubre cómo QUILLA-YAA! conecta los pedidos y las entregas en Quillabamba.

- Duración: **1 minuto y 25,5 segundos**.
- Formato: **MP4, HD 1280 × 720, horizontal 16:9**, con narración en español y música instrumental de fondo.
- Explicación de acceso por roles, compras del cliente, gestión del negocio, turnos y confirmación de pago en caja, reparto y administración. Incluye capturas de la aplicación y esquemas ilustrativos.
- Abre **Ver video de QUILLA-YAA!** y presiona reproducir para verlo con música, sin descargarlo.

## Plataforma web de pedidos de comida y bebidas de Quillabamba

### 1. Descripción del proyecto

QUILLA-YAA! es una plataforma web de pedidos en línea que conecta a clientes con negocios de comida y bebidas de Quillabamba, La Convención, Cusco. Los clientes pueden consultar la oferta disponible y realizar pedidos; los negocios gestionan la preparación y entrega de los pedidos desde sus paneles.

### 2. Objetivo general

Desarrollar una plataforma web para gestionar negocios, productos, usuarios, pedidos y entregas de manera organizada y eficiente.

### 3. Funcionalidades principales

- Registro e inicio de sesión de usuarios.
- Gestión de usuarios y acceso según sus roles.
- Consulta de negocios y sus productos.
- Carrito y registro de pedidos.
- Historial y seguimiento del estado de los pedidos.
- Paneles para administrar pedidos recibidos.
- Gestión de caja y asignación de repartidores.
- Panel de repartidor para atender entregas.

### 4. Roles del sistema

- Cliente.
- Repartidor.
- Administrador del negocio.
- Administrador del sistema.

### 5. Tecnologías utilizadas

- **Lenguaje:** TypeScript y JavaScript.
- **Entorno de ejecución:** Node.js 24.
- **Gestor de paquetes y monorepo:** pnpm workspaces.
- **Frontend:** React 19 y Vite.
- **Estilos e interfaz:** Tailwind CSS 4, Radix UI y Lucide.
- **Estado y navegación:** TanStack Query y Wouter.
- **API:** Express 5.
- **Base de datos:** PostgreSQL, con `pg` y Drizzle ORM.
- **Validación y contratos de API:** Zod y OpenAPI; Orval genera el cliente y los esquemas compartidos.

### 6. Base de datos

La aplicación utiliza PostgreSQL para los datos de la plataforma, incluidos usuarios, negocios, productos, pedidos y operaciones de entrega. La API accede a la base de datos mediante `pg` y Drizzle ORM.

La API requiere la variable de entorno `DATABASE_URL`. Otras funciones pueden necesitar configuración adicional, como `SENDGRID_API_KEY` y `SENDGRID_FROM_EMAIL` para el envío de correos, `CROMA_API_KEY` para las consultas a ese servicio y `PRIVATE_OBJECT_DIR` para archivos privados. Configura las credenciales como secretos del entorno y no las agregues al repositorio.

### 7. Repositorio

- **Proyecto:** Pedidos-Quillabamba.
- **Organización/propietario:** 61555658-stack.
- **Rama principal:** `main`.

### 8. Ejecución del proyecto

#### Requisitos

- Node.js 24.
- pnpm.
- Una instancia de PostgreSQL y la variable `DATABASE_URL`.

#### Instalación

Desde la raíz del repositorio:

```bash
pnpm install
```

Configura las variables de entorno y ejecuta cada servicio en una terminal separada:

```bash
pnpm --filter @workspace/api-server run dev
```

```bash
pnpm --filter @workspace/pedidos-quillabamba run dev
```

En Replit, la API y la aplicación web se ejecutan mediante los workflows **API Server** y **web**.

#### Comandos adicionales

```bash
# Verificar tipos en los paquetes y artefactos
pnpm run typecheck

# Verificar tipos y compilar el proyecto
pnpm run build

# Compilar solo la aplicación web
pnpm --filter @workspace/pedidos-quillabamba run build

# Regenerar el cliente y los esquemas desde OpenAPI
pnpm --filter @workspace/api-spec run codegen
```

Para aplicar cambios del esquema a una base de datos de desarrollo:

```bash
pnpm --filter @workspace/db run push
```

Revisa los cambios antes de aplicarlos. No ejecutes este comando contra producción sin un procedimiento de migración revisado.

### 9. Equipo de desarrollo

Proyecto académico – IV Ciclo 2026

Instituto de Educación Superior Tecnológico Privado Urusayhua.

### 10. Estado del proyecto

Desarrollo progresivo de la plataforma QUILLA-YAA!, correspondiente a los entregables académicos del curso EFSRT.
