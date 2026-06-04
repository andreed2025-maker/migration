# Task Manager - React Version

Sistema de gestión de tareas moderno construido con React, Vite, TailwindCSS y localStorage. Versión migrada del sistema legacy con arquitectura mejorada.

## Características

- **React 18**: Construido con la última versión de React y hooks modernos
- **Vite**: Build tool rápido y optimizado
- **TailwindCSS**: Estilos modernos y responsivos
- **Lucide Icons**: Iconos modernos y consistentes
- **localStorage**: Persistencia de datos sin servidor
- **Arquitectura Component-Based**: Código modular y mantenible
- **Context API**: Manejo de estado global eficiente
- **Custom Hooks**: Lógica reutilizable y separada

## Funcionalidades

1. **Autenticación**: Login con múltiples usuarios
2. **CRUD de Tareas**: Crear, leer, actualizar y eliminar tareas
3. **CRUD de Proyectos**: Gestión completa de proyectos
4. **Sistema de Comentarios**: Comentarios en tareas
5. **Historial y Auditoría**: Registro de cambios
6. **Notificaciones**: Sistema de notificaciones por usuario
7. **Búsqueda Avanzada**: Búsqueda con múltiples filtros
8. **Generación de Reportes**: Reportes de tareas, proyectos y usuarios
9. **Exportación CSV**: Exportar datos a CSV

## Instalación

### Prerrequisitos

- Node.js (v18 o superior)
- npm o yarn

### Pasos de Instalación

1. Navegar al directorio del proyecto:
```bash
cd react-version
```

2. Instalar dependencias:
```bash
npm install
```

3. Iniciar el servidor de desarrollo:
```bash
npm run dev
```

4. Abrir el navegador en `http://localhost:5173`

## Uso

1. Usa las credenciales por defecto:
   - Usuario: `admin`
   - Contraseña: `admin`

2. Navega entre las diferentes pestañas para usar las funcionalidades:
   - **Tareas**: Gestión completa de tareas
   - **Proyectos**: Gestión de proyectos
   - **Comentarios**: Agregar y ver comentarios de tareas
   - **Historial**: Ver historial de cambios
   - **Notificaciones**: Ver notificaciones del usuario
   - **Búsqueda**: Buscar tareas con filtros avanzados
   - **Reportes**: Generar reportes y exportar CSV

## Estructura del Proyecto

```
react-version/
├── src/
│   ├── components/       # Componentes React
│   │   ├── Login.jsx
│   │   ├── Layout.jsx
│   │   ├── Tasks.jsx
│   │   ├── Projects.jsx
│   │   ├── Comments.jsx
│   │   ├── History.jsx
│   │   ├── Notifications.jsx
│   │   ├── Search.jsx
│   │   └── Reports.jsx
│   ├── context/          # Context API
│   │   └── AuthContext.jsx
│   ├── hooks/            # Custom Hooks
│   │   └── useStorage.js
│   ├── lib/              # Utilidades
│   │   └── utils.js
│   ├── App.jsx           # Componente principal
│   ├── main.jsx          # Punto de entrada
│   └── index.css         # Estilos globales
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
└── postcss.config.js
```

## Arquitectura

### Componentes

- **Login**: Maneja la autenticación de usuarios
- **Layout**: Estructura principal con navegación
- **Tasks**: CRUD completo de tareas
- **Projects**: CRUD completo de proyectos
- **Comments**: Sistema de comentarios
- **History**: Visualización de historial
- **Notifications**: Sistema de notificaciones
- **Search**: Búsqueda avanzada con filtros
- **Reports**: Generación de reportes y exportación

### Context API

- **AuthContext**: Maneja el estado de autenticación y usuario actual

### Custom Hooks

- **useStorage**: Hook personalizado para manejar localStorage y todas las operaciones CRUD

## Datos por Defecto

El sistema se inicializa con:
- **Usuarios**: admin/admin, user1/user1, user2/user2
- **Proyectos**: Proyecto Demo, Proyecto Alpha, Proyecto Beta

## Scripts Disponibles

- `npm run dev`: Inicia el servidor de desarrollo
- `npm run build`: Crea una versión de producción
- `npm run preview`: Previsualiza la versión de producción
- `npm run lint`: Ejecuta el linter

## Notas

- Todos los datos se guardan en localStorage del navegador
- Los datos persisten entre sesiones
- Para limpiar los datos, usa la consola del navegador: `localStorage.clear()`
- Compatible con cualquier navegador moderno (Chrome, Firefox, Safari, Edge)

## Comparación con Versión Legacy

### Mejoras en la Versión React:

1. **Arquitectura Modular**: Código organizado en componentes reutilizables
2. **Estado Reactivo**: Actualizaciones automáticas de la UI
3. **Hooks Modernos**: Uso de useState, useEffect, useContext
4. **Tipado Mejorado**: Estructura de datos más clara
5. **UI Moderna**: Diseño responsivo con TailwindCSS
6. **Iconos Consistentes**: Uso de Lucide Icons
7. **Separación de Responsabilidades**: Context, Hooks, Components
8. **Mantenibilidad**: Código más fácil de mantener y extender
9. **Performance**: Build optimizado con Vite
10. **Developer Experience**: Hot reload, mejor DX

## Tecnologías Utilizadas

- **React 18.2.0**: Framework UI
- **Vite 5.1.4**: Build tool
- **TailwindCSS 3.4.1**: Framework CSS
- **Lucide React 0.344.0**: Iconos
- **React Router DOM 6.22.0**: Enrutamiento (preparado para uso futuro)
