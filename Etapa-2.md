## Etapa 2: Arquitectura de Componentes (El Layout Dashboard)

En lugar de escribir todo el código HTML en un solo archivo gigante, React nos permite crear "Componentes" (piezas de código reutilizables). El estándar profesional para aplicaciones web es el diseño **Dashboard**: un menú lateral fijo y un área de trabajo fluida.

### 1. Crear el Componente del Menú Lateral (`Sidebar.jsx`)

1. Dentro de la carpeta `src`, crea una nueva carpeta llamada `components`.
2. Dentro de `components`, crea el archivo `Sidebar.jsx` (La primera letra siempre en mayúscula en React).
3. Agrega el siguiente código:

```javascript
import React from 'react';

export function Sidebar() {
  return (
    /* Etiqueta aside: Semántica para barras laterales.
       w-64: Ancho fijo (256px). 
       h-screen: 100% del alto de la ventana. */
    <aside className="w-64 bg-dark-card h-screen border-r border-gray-800 flex flex-col">
      
      {/* Encabezado del Menú */}
      <div className="p-6">
        <h2 className="text-2xl font-bold text-white">
          EduStack <span className="text-brand">IA</span>
        </h2>
      </div>

      {/* Navegación Principal 
          flex-1: Ocupa todo el espacio vertical disponible, empujando el pie hacia abajo. */}
      <nav className="flex-1 px-4 space-y-2">
        
        {/* Enlace Activo */}
        <a href="#" className="flex items-center gap-3 p-3 rounded-lg bg-brand/10 text-brand">
          <span>Dashboard</span>
        </a>

        {/* Enlaces Inactivos (con efecto hover para interactividad) */}
        <a href="#" className="flex items-center gap-3 p-3 rounded-lg text-gray-400 hover:bg-gray-800 hover:text-white transition-colors">
          <span>Mis Clases</span>
        </a>
        <a href="#" className="flex items-center gap-3 p-3 rounded-lg text-gray-400 hover:bg-gray-800 hover:text-white transition-colors">
          <span>Generador IA</span>
        </a>
      </nav>

      {/* Pie del Menú */}
      <div className="p-4 border-t border-gray-800">
        <a href="#" className="flex items-center gap-3 p-3 rounded-lg text-gray-400 hover:bg-gray-800 hover:text-white transition-colors">
          <span>Configuración</span>
        </a>
      </div>

    </aside>
  );
}