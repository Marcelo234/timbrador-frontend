# ⏱️ Sistema de Control de Turnos y Autenticación Segura

Aplicación web **Full Stack** para el registro y monitoreo de jornadas laborales en equipo, integrada con un módulo completo de autenticación y gestión de sesiones desarrollado bajo **Arquitectura Limpia (Clean Architecture)**.

## 🚀 Características principales

- **Autenticación segura con JWT:** Manejo de *Access Token* y *Refresh Token* con renovación automática e invisible para el usuario.
- **Gestión de usuarios:** Registro con validación robusta de datos y recuperación de contraseñas mediante tokens temporales.
- **Control de turnos en tiempo real:** Registro de entrada, pausas de almuerzo y salida, con visualización del estado del equipo y actualización automática.
- **Historial semanal:** Consulta detallada de jornadas, cálculo de horas efectivas trabajadas y seguimiento de cumplimiento diario.
- **Seguridad aplicada:** Cifrado de contraseñas con BCrypt, *rate limiting*, políticas CORS y encabezados de seguridad HTTPS.

## 🛠️ Stack Tecnológico

### Backend (`AuthBackend`)
- **C# / .NET 8** – ASP.NET Core Web API
- **Arquitectura Limpia** (separación por capas de Dominio, Aplicación, Infraestructura y Presentación)
- **Entity Framework Core** – Persistencia y acceso a datos
- **JWT Bearer Authentication** – Seguridad y control de sesiones
- **BCrypt.Net** – Hashing seguro de credenciales
- **FluentValidation** – Validación de reglas de negocio y entradas

### Frontend (`auth-frontend`)
- **Angular 17+** – Arquitectura modular y responsiva
- **RxJS** – Manejo de estado reactivo y actualización periódica
- **Angular HTTP Interceptors** – Inyección y renovación automática de tokens JWT
- **Angular Reactive Forms** – Formularios con validaciones dinámicas

## ⚙️ Instalación y ejecución local

### 1. Clonar el repositorio
```bash
git clone [https://github.com/Marcelo234/timbrador-frontend.git](https://github.com/Marcelo234/timbrador-frontend.git)
cd timbrador-frontend
