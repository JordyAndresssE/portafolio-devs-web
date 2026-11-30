# Portafolio de Programadores

Proyecto interciclo. Aplicación web donde los programadores publican su portafolio de proyectos y los usuarios solicitan asesorías. Es el frontend del sistema e integra autenticación con Firebase y tres microservicios backend.

## Funcionalidades

- Página de inicio y perfil público de cada programador.
- Inicio de sesión con selección de rol.
- Panel de administrador, panel de programador y panel de usuario, protegidos por rol.
- Gestión de proyectos y solicitud de asesorías.
- Notificaciones y reportes generados por el microservicio de FastAPI.

## Arquitectura

| Componente | Repositorio | Responsabilidad |
| --- | --- | --- |
| Frontend | este repositorio | Interfaz en Angular. |
| API Jakarta EE | `portafolio-devs-asesorias-api` | Asesorías, usuarios, proyectos y personas. |
| API Spring Boot | `portafolio-devs-usuarios-proyectos-api` | Usuarios y proyectos. |
| API FastAPI | `portafolio-devs-notificaciones-reportes-api` | Notificaciones y reportes. |

## Tecnologías

- Angular 20 con renderizado del lado del servidor
- Firebase y AngularFire para autenticación
- SCSS
- Vercel para el despliegue

## Configuración

Copia `src/environments/environment.example.ts` a `src/environments/environment.ts` y completa la URL del backend y las credenciales de Firebase. Ese archivo está excluido del control de versiones.

## Ejecución

```bash
npm install
npm start
```

La aplicación queda disponible en `http://localhost:4200`. Para generar la versión de producción:

```bash
npm run build
```
