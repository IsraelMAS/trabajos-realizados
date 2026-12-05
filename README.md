# 📁 Trabajos realizados — Israel Angulo Salas

Portafolio de proyectos full stack desarrollados por **Israel Angulo Salas** (IsraelMAS).
Cada carpeta es un **submódulo de Git** que apunta al repositorio original del proyecto.

## Proyectos

| Proyecto | Carpeta | Descripción | Stack | Documentación |
|---|---|---|---|---|
| **Abastix** | [`fullstack/abastix`](https://github.com/IsraelMAS/abastix) | Plataforma de gestión comercial, inventario y punto de venta (POS). | React 19 · Vite · Tailwind CSS 4 · Spring Boot 4 · Java 21 · SQL Server 2022 · RabbitMQ · Docker Compose | [📄 PDF](https://github.com/IsraelMAS/abastix/blob/main/docs/Documentacion_Tecnica.pdf) |
| **FisioMarca** | [`fullstack/FisioMarca`](https://github.com/IsraelMAS/FisioMarca) | Plataforma web para un centro de fisioterapia: reservas con horario real, carrito, pagos y panel de administración. | Microservicios Spring Boot (Eureka, API Gateway, OpenFeign, JWT, SOAP + REST) · Next.js 16 · React 19 · TypeScript · MySQL 8.4 · Docker | [📄 PDF](https://github.com/IsraelMAS/FisioMarca/blob/main/docs/Documentacion_Tecnica.pdf) |
| **Sistema de Carga Aérea** | [`fullstack/sistema-carga-aerea`](https://github.com/IsraelMAS/sistema-carga-aerea) | Gestión de usuarios, vuelos, encomiendas y operaciones de carga aérea con roles. | Spring Boot · Spring Security + JWT · Angular · monorepo pnpm | [📄 PDF](https://github.com/IsraelMAS/sistema-carga-aerea/blob/main/docs/Documentacion_Tecnica.pdf) |
| **Barbershop** | [`java-web/ProyBarberia2025`](https://github.com/IsraelMAS/ProyBarberia2025) | Sistema web de gestión de citas, turnos y control operativo de barberías. | Java Web (JSP/Servlets) · Maven · MySQL | [📄 PDF](https://github.com/IsraelMAS/ProyBarberia2025/blob/main/docs/Documentacion_Tecnica.pdf) |
| **AppWebFerreteria** | [`dotnet/AppWebFerreteria`](https://github.com/IsraelMAS/AppWebFerreteria) | Aplicación web para ferretería con arquitectura en capas (Datos, Dominio, Negocio, Web). | ASP.NET MVC · .NET Framework 4.7.2 · C# | [📄 PDF](https://github.com/IsraelMAS/AppWebFerreteria/blob/main/docs/Documentacion_Tecnica.pdf) |

## Análisis de datos

| Proyecto | Carpeta | Descripción | Herramientas |
|---|---|---|---|
| **Proyectos de Analista de Datos** | [`analisis-datos/proyectos-analista-datos`](https://github.com/IsraelMAS/proyectos-analista-datos) | 3 casos de negocio: SLA de mesa de ayuda (intermedio), auditoría de facturación telecom y fuga de clientes (avanzado), ETL + ABC + quiebres de stock en retail (avanzado). | SQL (CTE, funciones de ventana) · Excel con fórmulas · Python (pandas) · Power BI (DAX) |

## Clonar todo de una vez

```bash
git clone --recurse-submodules https://github.com/IsraelMAS/trabajos-realizados.git
```

Si ya lo clonaste sin submódulos:

```bash
git submodule update --init --recursive
```

Para traer los últimos cambios de todos los proyectos:

```bash
git submodule update --remote --merge
```

## Contacto

- GitHub: [@IsraelMAS](https://github.com/IsraelMAS)
