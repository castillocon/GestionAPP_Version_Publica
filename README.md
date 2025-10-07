

# 🏢 Sistema de Gestión Financiera

<div align="center">

![React](https://img.shields.io/badge/React-19.1.1_RC-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8.3-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js->=18.0-339933?style=for-the-badge&logo=node.js&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL->=13.0-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7.1.2_experimental-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-4.1.13_alpha-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

**Sistema completo de gestión financiera para pequeñas y medianas empresas**

[🚀 Inicio Rápido](#-inicio-rápido) • [📚 Documentación](#-características-principales) • [🛠️ Instalación](#️-instalación) • [🤝 Contribuir](#-contribuir)

</div>

---

## 📋 Tabla de Contenidos

- [🎯 Descripción](#-descripción)
- [✨ Características Principales](#-características-principales)
- [🏗️ Arquitectura](#️-arquitectura)
- [🛠️ Tecnologías](#️-tecnologías)
- [📦 Instalación](#-instalación)
- [🚀 Inicio Rápido](#-inicio-rápido)
- [📖 Documentación](#-documentación)
- [🔧 Configuración](#-configuración)
- [🧪 Testing](#-testing)
- [📱 Capturas de Pantalla](#-capturas-de-pantalla)
- [🤝 Contribuir](#-contribuir)
- [📄 Licencia](#-licencia)

---

## 🎯 Descripción

**Sistema de Gestión Financiera** es una aplicación web completa diseñada para automatizar y optimizar la gestión financiera de pequeñas y medianas empresas. Ofrece un conjunto robusto de herramientas para el control de transacciones, gestión de clientes, generación de reportes y análisis financiero en tiempo real.

### 🌟 ¿Por qué elegir este sistema?

- **💼 Gestión Integral**: Control completo de finanzas desde una sola plataforma
- **📊 Análisis Avanzado**: Dashboards interactivos con métricas clave
- **🔄 Automatización**: Transacciones recurrentes y reportes programados
- **📱 Responsive**: Diseño adaptativo para todos los dispositivos
- **🔒 Seguro**: Sistema de respaldos automáticos y validación de datos
- **⚡ Alto Rendimiento**: Optimizado para manejar grandes volúmenes de datos

---

## ✨ Características Principales

### 💰 **Gestión de Transacciones**
- ✅ Registro de ingresos y egresos con categorización
- ✅ Transacciones recurrentes automatizadas
- ✅ Edición masiva de transacciones
- ✅ Cambio de estado (activo/inactivo) por lotes
- ✅ Generación automática de recibos PDF
- ✅ Sistema de referencias únicas

### 👥 **Administración de Clientes**
- ✅ Base de datos completa de clientes
- ✅ Límites de crédito y control de deudas
- ✅ Historial de transacciones por cliente
- ✅ Exportación de datos a Excel/PDF
- ✅ Búsqueda avanzada y filtros inteligentes

### 📊 **Reportes y Analytics**
- ✅ Dashboard ejecutivo con métricas en tiempo real
- ✅ Reportes personalizables con períodos dinámicos
- ✅ Gráficos interactivos (Chart.js)
- ✅ Exportación a PDF y Excel
- ✅ Plantillas de reportes guardables
- ✅ Análisis de categorías y tendencias

### 📧 **Sistema de Comunicación**
- ✅ Envío automático de reportes por email
- ✅ Plantillas de email personalizables
- ✅ Programación de envíos (diario, semanal, mensual)
- ✅ Notificaciones del sistema
- ✅ Alertas automáticas

### 🔧 **Configuración y Administración**
- ✅ Sistema de temas personalizables
- ✅ Gestión de categorías con colores
- ✅ Respaldos automáticos de base de datos
- ✅ Panel de configuración avanzada
- ✅ Logs de actividad del sistema
- ✅ Diagnóstico de estado de BD

### 🚀 **Funcionalidades Avanzadas**
- ✅ Vista compacta de tablas
- ✅ Filtros por columnas
- ✅ Búsqueda inteligente global
- ✅ Modo oscuro/claro
- ✅ Exportación masiva de datos
- ✅ Sistema de ayuda integrado

---

## 🏗️ Arquitectura

```
📁 gestionapp/
├── 📁 src/                   # Aplicación React + TypeScript
│   ├── 📁 components/           # Componentes reutilizables (80+ componentes)
│   ├── 📁 hooks/                # Hooks personalizados
│   ├── 📁 utils/                # Utilidades y helpers
│   ├── 📁 types/                # Definiciones de TypeScript
│   ├── 📁 config/               # Configuraciones
│   ├── 📁 context/              # Context providers
│   └── 📁 assets/               # Recursos estáticos
├── 📁 public/                # Archivos públicos
├── 📁 backend/               # API REST Node.js + Express
│   ├── 📁 routes/              # Rutas de la API (REST endpoints)
│   ├── 📁 services/            # Lógica de negocio (email, pdf)
│   ├── 📁 migrations/          # Migraciones de PostgreSQL
│   ├── 📁 data/                # Configuraciones y plantillas
│   └── 📁 backups/             # Respaldos automáticos
├── 📁 scripts/               # Scripts de utilidad y PowerShell
└── 📁 docs/                  # Documentación del proyecto
```

---

## 🛠️ Tecnologías

### **Frontend**
- **React 19.1.1** - Framework principal (Release Candidate - versión experimental)
- **TypeScript 5.8.3** - Tipado estático para mayor robustez
- **Vite 7.1.2** - Build tool ultrarrápido con HMR (versión experimental)
- **TailwindCSS 4.1.13** - Framework CSS utilitario (versión alpha)
- **Chart.js 4.5.0** - Gráficos interactivos y responsivos
- **React Router Dom 7.9.1** - Navegación SPA (versión experimental)

### **Backend**
- **Node.js** - Runtime de JavaScript (>= 18.0)
- **Express 5.1.0** - Framework web (versión estable más reciente)
- **PostgreSQL** - Base de datos relacional robusta (>= 13.0)
- **Nodemailer 7.0.6** - Envío de emails
- **node-cron 4.2.1** - Tareas programadas
- **Puppeteer 24.22.0** - Generación de PDFs

### **Herramientas de Desarrollo**
- **ESLint 9.33.0** - Linting de código
- **npm-run-all 4.1.5** - Ejecución paralela de scripts
- **dotenv 17.2.2** - Gestión de variables de entorno

### **⚠️ Nota sobre versiones**
Este proyecto utiliza versiones experimentales/RC de algunas tecnologías para aprovechar las últimas características. Para entornos de producción conservadores, considera usar versiones LTS estables.

### **Librerías Adicionales**
- **ExcelJS** - Manipulación de archivos Excel
- **jsPDF + AutoTable** - Generación de PDFs
- **UUID** - Generación de identificadores únicos
- **Date-fns** - Manipulación de fechas
- **Lucide React** - Iconografía moderna

---

## 📦 Instalación

### **Prerequisitos**

Asegúrate de tener instalado:

- **Node.js** >= 18.0.0
- **npm** >= 9.0.0
- **PostgreSQL** >= 13.0
- **Git**

### **Instalación Rápida**

```bash
# 1. Clonar el repositorio
git clone https://github.com/castillocon/gestionapp.git
cd gestionapp

# 2. Instalar dependencias del proyecto
npm run setup

# 3. Configurar base de datos PostgreSQL
# Crear base de datos llamada 'gestion'
createdb gestion

# 4. Configurar variables de entorno
cp backend/.env.example backend/.env
# Editar backend/.env con tus credenciales de BD

# 5. Ejecutar migraciones (si existen)
cd backend && node migrations/run-migrations.js && cd ..

# 6. Iniciar aplicación completa
npm start
```

### **Instalación Manual**

```bash
# Instalar dependencias del frontend
npm install

# Instalar dependencias del backend
cd backend && npm install && cd ..

# Verificar configuración de base de datos
npm run check:db

# Iniciar en modo desarrollo
npm run dev:all
```

### **Scripts Definidos**

Los siguientes scripts están disponibles en `package.json`:

```json
{
  "scripts": {
    "setup": "npm install && cd backend && npm install",
    "start": "npm run dev:all",
    "dev:all": "node scripts/kill-ports.cjs && npm-run-all --parallel dev dev:back",
    "dev": "vite",
    "dev:back": "cd backend && npm start",
    "build": "tsc -b && vite build",
    "check:db": "node scripts/check-db.js",
    "check:db:ps": "powershell -ExecutionPolicy Bypass -File scripts/verificar-bd-clean.ps1",
    "check:db:repair": "powershell -ExecutionPolicy Bypass -File scripts/verificar-bd.ps1 -Reparar"
  }
}
```

---

## 🚀 Inicio Rápido

### **Comando Único**
```bash
npm start
```

Esto iniciará:
- ✅ **Frontend**: http://localhost:5173
- ✅ **Backend**: http://localhost:4000
- ✅ **Liberación automática de puertos**
- ✅ **Hot reload** en ambos servicios

### **Scripts Disponibles**

| Comando | Descripción |
|---------|-------------|
| `npm start` | Inicia frontend + backend |
| `npm run dev` | Solo frontend en modo desarrollo |
| `npm run dev:back` | Solo backend |
| `npm run build` | Build de producción |
| `npm run preview` | Preview del build |
| `npm run lint` | Verificar código |
| `npm run check:db` | Verificar conexión BD |
| `npm run kill-ports` | Liberar puertos ocupados |

### **Primeros Pasos**

1. **Accede al sistema**: http://localhost:5173
2. **Explora el Dashboard**: Métricas y resumen ejecutivo
3. **Registra tu primer cliente**: Menú → Clientes → Agregar
4. **Crea una transacción**: Menú → Transacciones → Registrar
5. **Genera tu primer reporte**: Menú → Reportes → Personalizables

---

## 📖 Documentación

### **Estructura de Componentes**

```typescript
// Ejemplo de componente principal
interface TransaccionProps {
  cliente_id: number;
  categoria_id: number;
  tipo: 'debito' | 'credito';
  monto: number;
  descripcion?: string;
  referencia?: string;
}
```

### **API Endpoints Principales**

| Endpoint | Método | Descripción | Autenticación |
|----------|--------|-------------|---------------|
| `/api/transacciones` | GET/POST/PUT | Gestión de transacciones | No requerida* |
| `/api/clientes` | GET/POST/PUT/DELETE | Administración de clientes | No requerida* |
| `/api/categorias` | GET/POST/PUT | Gestión de categorías | No requerida* |
| `/api/reportes` | GET | Generación de reportes | No requerida* |
| `/api/transacciones_recurrentes` | GET/POST/PUT | Transacciones automáticas | No requerida* |
| `/api/transacciones_recurrentes/bulk-update-status` | PUT | Edición masiva de estado | No requerida* |
| `/api/email` | POST | Envío de correos | No requerida* |
| `/api/backups` | GET/POST | Sistema de respaldos | No requerida* |

**\* Nota**: Actualmente el sistema no implementa autenticación. Está diseñado para redes locales/internas.

### **Base de Datos**

El sistema utiliza PostgreSQL con las siguientes tablas principales:

- `transacciones` - Registro de movimientos financieros
- `clientes` - Información de clientes y límites de crédito
- `categorias` - Categorización de transacciones con colores
- `transacciones_recurrentes` - Configuración de automatización
- `historial_ejecuciones_recurrentes` - Historial de ejecuciones automáticas
- `dashboard_config` - Configuraciones personalizables del dashboard
- `email_templates` - Plantillas de correo personalizables

---

## 🔧 Configuración

### **Variables de Entorno**

Crea el archivo `backend/.env` con la siguiente estructura:

```env
# Base de Datos PostgreSQL
DB_HOST=localhost
DB_PORT=5432
DB_USER=tu_usuario
DB_PASSWORD=tu_password
DB_NAME=gestion

# Configuración de Email (SMTP)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=tu_email@gmail.com
EMAIL_PASS=tu_app_password
EMAIL_FROM="Sistema Gestión <tu_email@gmail.com>"

# Configuración de la Aplicación
PORT=4000
NODE_ENV=development

# Sistema de Respaldos
BACKUP_ENABLED=true
BACKUP_PATH=./backups
BACKUP_RETENTION_DAYS=30

# Configuración de Logs
LOG_LEVEL=info
```

### **Configuración Personalizada**

El sistema incluye paneles de configuración integrados:

- **🎨 Temas**: Panel → Configuración → Temas y Colores
- **📁 Categorías**: Panel → Configuración → Categorías (con colores personalizables)
- **📧 Email**: Panel → Configuración → Email y Plantillas
- **🔒 Respaldos**: Panel → Seguridad → Backups Automáticos
- **⚙️ Sistema**: Panel → Configuración → Configuración General

### **Scripts PowerShell Personalizados**

El proyecto incluye scripts PowerShell para Windows:

- `check:db:ps` - Verificación limpia de conexión a BD
- `check:db:repair` - Reparación automática de problemas de BD

---

## 🧪 Testing

```bash
# Verificar configuración del proyecto
npm run test:config

# Verificar conexión a base de datos
npm run check:db

# Verificar con PowerShell (Windows)
npm run check:db:ps

# Reparar problemas de BD automáticamente (Windows)
npm run check:db:repair

# Linting y verificación de código
npm run lint
npm run type-check
```

### **Validación de Scripts**

Todos los scripts mencionados están definidos en `package.json` y han sido probados en el entorno de desarrollo.

---

## 🚀 Funcionalidades Destacadas

### **Transacciones Recurrentes**
- ⚡ Automatización de pagos mensuales/semanales
- 🔄 Edición masiva de estado (activo/inactivo)
- 📅 Programación flexible de fechas
- 📊 Historial completo de ejecuciones

### **Reportes Inteligentes**
- 📈 Períodos dinámicos (último mes, trimestre, año)
- 🎯 Filtros avanzados por cliente/categoría
- 💾 Plantillas guardables y reutilizables
- 📧 Envío automático programado

### **Dashboard Ejecutivo**
- 📊 Métricas en tiempo real
- 📈 Gráficos interactivos con Chart.js
- 🎛️ Widgets personalizables
- 📱 Diseño completamente responsivo

---

## 🔄 Roadmap

### **Versión Actual (1.0)**
- ✅ Gestión completa de transacciones
- ✅ Sistema de reportes personalizables
- ✅ Automatización de tareas recurrentes
- ✅ Dashboard ejecutivo
- ✅ Sistema de respaldos

### **Próximas Características (1.1)**
- 🔜 API REST pública con autenticación
- 🔜 Integración con bancos (Open Banking)
- 🔜 Aplicación móvil (React Native)
- 🔜 Módulo de inventario
- 🔜 Facturación electrónica

### **Futuro (2.0)**
- 🔮 Inteligencia artificial para predicciones
- 🔮 Multi-empresa y multi-usuario
- 🔮 Integración con contabilidad
- 🔮 Dashboard de business intelligence

---

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Por favor, lee nuestra [guía de contribución](CONTRIBUTING.md).

### **Cómo Contribuir**

1. **Fork** el proyecto
2. **Crea** una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. **Commit** tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. **Push** a la rama (`git push origin feature/AmazingFeature`)
5. **Abre** un Pull Request

### **Reportar Bugs**

Si encuentras un bug, por favor [abre un issue](https://github.com/castillocon/gestionapp/issues) con:
- Descripción detallada del problema
- Pasos para reproducirlo
- Screenshots si es necesario
- Información del sistema

---

## 📊 Estadísticas del Proyecto

![GitHub repo size](https://img.shields.io/github/repo-size/castillocon/gestionapp)
![GitHub last commit](https://img.shields.io/github/last-commit/castillocon/gestionapp)
![GitHub issues](https://img.shields.io/github/issues/castillocon/gestionapp)
![GitHub pull requests](https://img.shields.io/github/issues-pr/castillocon/gestionapp)

---

## 🙏 Agradecimientos

- **React Team** - Por el excelente framework
- **Vite Team** - Por la herramienta de build ultrarrápida
- **TailwindCSS** - Por el framework CSS excepcional
- **PostgreSQL** - Por la base de datos robusta
- **Chart.js** - Por los gráficos interactivos

---

## 📞 Soporte

- **Documentación**: [Wiki del Proyecto](https://github.com/castillocon/gestionapp/wiki)
- **Issues**: [GitHub Issues](https://github.com/castillocon/gestionapp/issues)
- **Discussions**: [GitHub Discussions](https://github.com/castillocon/gestionapp/discussions)
- **Sistema de Ayuda**: Incluido en la aplicación (menú Ayuda)

### **Información Técnica**

- **Entorno de desarrollo**: Windows con PowerShell
- **Base de datos**: PostgreSQL (local)
- **Versiones experimentales**: Se usan RC/Alpha de algunas librerías
- **Scripts personalizados**: Disponibles para Windows PowerShell

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más detalles.

---

<div align="center">

**Hecho con ❤️ para la comunidad de desarrollo**

⭐ **¡No olvides dar una estrella si te gusta el proyecto!** ⭐
