# CONTEXTO PARA PRUEBA TÉCNICA O PROYECTO DE SOFTWARE

## 1. INFORMACIÓN GENERAL

- **Nombre del Proyecto:** [Nombre del proyecto o prueba]
- **Fecha:** [Fecha de inicio]
- **Rol:** Líder de Desarrollo de Software
- **Stack Tecnológico:** PHP (Laravel), JavaScript, JQuery, Angular, React, .NET C#, JWT, REST/SOAP, MySQL/PostgreSQL

---

## 2. OBJETIVO DEL PROYECTO

[Describe aquí el problema principal que debe resolver el proyecto o la prueba técnica. Sé específico.]

**Ejemplo:** "Construir una API REST para gestionar usuarios y productos, con autenticación JWT. El frontend debe permitir registro, login y visualización de productos protegidos."

---

## 3. RESTRICCIONES DE TIEMPO

Duración máxima: [Tiempo disponible, ej. 1 hora]. Se debe priorizar el flujo completo sobre la perfección.

---

## 4. ARQUITECTURA DE LA SOLUCIÓN

- **Enfoque:** Microservicios simulados. Cada módulo de negocio (ej. Usuario, Producto) debe exponer sus propios endpoints REST y tener su propia lógica.
- **Autenticación:** Centralizada con **JWT** (JSON Web Token) y un middleware de validación.
- **Comunicación:** APIs REST (SOAP se implementará solo si se solicita explícitamente).

---

## 5. ESTRUCTURA DE CARPETAS DEL PROYECTO

La siguiente estructura debe replicarse para organizar el código. La IA generará los archivos en las rutas correspondientes.

```plaintext
📁 nombre-proyecto/
├── 📁 backend/                     # Lógica del servidor
│   ├── 📁 api/
│   │   ├── index.php              # Punto de entrada único (enrutador)
│   │   ├── 📁 modules/            # Cada módulo es un "microservicio" simulado
│   │   │   ├── 📁 usuario/        # Servicio de Usuarios
│   │   │   │   ├── routes.php     # Endpoints: /api/usuarios/...
│   │   │   │   └── UsuarioService.php
│   │   │   ├── 📁 producto/       # Servicio de Productos
│   │   │   │   ├── routes.php
│   │   │   │   └── ProductoService.php
│   │   │   └── 📁 [otro-modulo]/  # Según requisitos (ej. pedido)
│   │   │       ├── routes.php
│   │   │       └── [Modulo]Service.php
│   │   ├── 📁 shared/             # Código común a todos los módulos
│   │   │   ├── JwtHandler.php     # Genera y valida JWT
│   │   │   ├── Database.php       # Conexión a la base de datos
│   │   │   └── Response.php       # Estandariza respuestas HTTP
│   │   └── 📁 middleware/
│   │       └── AuthMiddleware.php # Valida JWT en cada request
│   ├── 📁 config/
│   │   └── config.php             # Configuración (DB, JWT secret)
│   └── 📁 vendor/                 # Dependencias (composer)
├── 📁 frontend/                   # Interfaz de usuario
│   ├── index.html                 # Página principal
│   ├── 📁 css/
│   │   └── style.css
│   └── 📁 js/
│       └── app.js                 # Lógica de frontend (llamadas AJAX)
├── 📁 database/                   # Scripts de base de datos
│   └── script.sql                 # Esquema y datos de prueba
├── 📁 docs/
│   └── README.md                  # Guía de instalación y ejecución
└── 📁 vendor/                     # Dependencias globales