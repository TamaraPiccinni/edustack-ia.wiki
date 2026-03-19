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

2. Ensamblar el Layout en App.jsx
Ahora importamos el componente Sidebar dentro de nuestro archivo principal y configuramos el área de trabajo derecha. Reemplaza el contenido de src/App.jsx con esto:

import React from 'react';
import { Sidebar } from './components/Sidebar';

function App() {
  return (
    /* Contenedor principal: flex coloca el Sidebar y el Main uno al lado del otro */
    <div className="flex h-screen bg-dark text-white">
      
      {/* Instanciamos nuestra "pieza de Lego" */}
      <Sidebar />

      {/* Área de Trabajo
          flex-1: Ocupa el ancho restante que no usa el Sidebar.
          overflow-y-auto: Permite scroll vertical solo en esta zona si el contenido es muy largo. */}
      <main className="flex-1 p-8 overflow-y-auto">
        <header className="mb-8">
          <h1 className="text-3xl font-bold">Bienvenida, Profe 👋</h1>
          <p className="text-gray-400 mt-1">¿Qué contenido vamos a procesar hoy?</p>
        </header>

        {/* Contenedor temporal (Placeholder) */}
        <div className="bg-dark-card border border-gray-800 rounded-xl p-6 shadow-lg">
          <p className="text-gray-400">
            El área de trabajo está lista para recibir el formulario.
          </p>
        </div>
      </main>

    </div>
  );
}

export default App;


