# 🍏 Foodimental App v2

> Sistema de Gestión Integrado para la industria alimentaria — desarrollado íntegramente durante mis prácticas profesionales.

---

## 🎯 El problema que resuelve

Empresas del sector alimentario que gestionan trazabilidad de laboratorio, cumplimiento normativo ISO y auditorías en **papel o Excel**. Foodimental digitaliza y automatiza esos procesos eliminando errores manuales y dependencias del papel.

---

## ⚙️ Stack Tecnológico

| Capa | Tecnología |
|---|---|
| Frontend | React 18 (Vite), JavaScript, CSS3 |
| Backend | Node.js, Express (API RESTful) |
| Base de Datos | MySQL (integridad referencial, triggers, índices) |
| Seguridad | JWT + Bcrypt, Helmet, Rate Limiting |
| Informes | PDFKit (generación dinámica de PDFs) |
| Infraestructura | PM2, Nginx (proxy inverso) |

---

## 🏗️ Arquitectura

```
├── backend/
│   ├── server.js          # Punto de entrada, seguridad global (Helmet, CORS)
│   ├── routes/            # Endpoints y Rate Limiting
│   ├── controllers/       # Lógica de negocio (Lab, Regulación, Usuarios)
│   ├── database.js        # Pool de conexiones MySQL
│   └── utils/             # Generación de PDFs, formateo de logs
│
└── frontend/
    ├── src/App.jsx         # Enrutamiento y protección de rutas privadas
    ├── src/pages/          # Laboratorio, Regulación, ISO, Inventario
    ├── src/services/       # Comunicación asíncrona con el backend
    └── src/styles/         # Sistema de variables CSS (Dark/Light mode)
```

---

## 🔬 Módulos principales

### Laboratorio
- Trazabilidad completa de muestras (quién, qué, cuándo)
- Gestión de inventario reactivo con alertas automáticas por caducidad (triggers MySQL)
- Generación automática de informes técnicos en PDF

### Regulación (ISO)
- Control de normativas ISO y gestión documental
- Seguimiento de auditorías internacionales
- Panel de cumplimiento normativo

### Seguridad de grado industrial
- **RBAC** (Role-Based Access Control) con 5 niveles de acceso
- Logs de auditoría permanentes en base de datos y archivo
- Rate Limiting: protección contra fuerza bruta y DDoS
- Tokens JWT con validación por middleware en cada ruta privada

---

## 👥 Sistema de Roles

| Rol | Acceso |
|---|---|
| 👑 Administrador | Gestión de usuarios, auditoría global |
| 🔬 Director Técnico | Ejecución y validación de análisis |
| ⚖️ Líder Regulación | Gestión ISO y auditorías |
| 👩‍🔬 Técnico | Operativa diaria, introducción de muestras |
| 👁️ Visualizador | Solo lectura (auditores externos) |

---

## 🚀 Despliegue

La aplicación está pensada para producción con Nginx como proxy inverso y PM2 para la gestión de procesos del backend, garantizando disponibilidad continua.

---

## 💡 Lo que aprendí

- Tomar decisiones de arquitectura sin supervisión directa
- Diseñar bases de datos relacionales con integridad referencial real
- Implementar seguridad a nivel de aplicación (no solo autenticación básica)
- Coordinar frontend y backend como un sistema coherente, no como dos piezas separadas

---

> ⚠️ El código fuente es privado por acuerdo con la empresa. Este repositorio documenta la arquitectura, el stack y las decisiones técnicas del proyecto.

---

**Antonio Tirado** · [LinkedIn](https://linkedin.com/in/antonio-tirado7) · [tiradogonzalez567@gmail.com](mailto:tiradogonzalez567@gmail.com)
