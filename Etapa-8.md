## Etapa 8: Historial Persistente y Comunicación entre Componentes

Para evitar que el usuario pierda su trabajo al recargar la página, implementamos un sistema de historial. Como no estamos utilizando una base de datos externa (Backend), aprovechamos la API `localStorage` del navegador, que permite guardar información localmente de forma persistente y gratuita.

En esta etapa aplicamos un concepto clave de React llamado **Levantamiento de Estado (State Lifting)**: movemos el estado al componente "padre" (`App.jsx`) para que pueda compartir la información entre sus componentes "hijos" (`Sidebar.jsx` y `AIGenerator.jsx`).

### 1. El Componente Padre (`App.jsx`)

Transformamos `App.jsx` para que sea el administrador central de los datos. Utilizamos `useState` para inicializar el historial leyendo el disco duro del navegador, y `useEffect` para guardar automáticamente cualquier cambio.

```javascript
import React, { useState, useEffect } from 'react';
import { Sidebar } from './components/Sidebar';
import { AIGenerator } from './components/AIGenerator';

function App() {
  // 1. INICIALIZACIÓN PEREZOSA (Lazy Initialization)
  // Lee el localStorage solo la primera vez que carga la app
  const [historial, setHistorial] = useState(() => {
    const datosGuardados = localStorage.getItem('edustack_historial');
    return datosGuardados ? JSON.parse(datosGuardados) : [];
  });

  // 2. EFECTO SECUNDARIO (Sincronización con el disco)
  // Se ejecuta automáticamente cada vez que la variable 'historial' cambia
  useEffect(() => {
    localStorage.setItem('edustack_historial', JSON.stringify(historial));
  }, [historial]);

  // 3. FUNCIÓN CONTROLADORA
  // Añade un nuevo elemento al inicio de la lista
  const agregarAlHistorial = (nuevoItem) => {
    setHistorial([nuevoItem, ...historial]);
  };

  return (
    <div className="flex h-screen bg-dark text-white">
      {/* Pasamos los datos (estado) al Sidebar para que los dibuje */}
      <Sidebar historial={historial} />

      <main className="flex-1 p-8 overflow-y-auto">
        {/* ... encabezado ... */}
        
        {/* Pasamos la función al Generador para que nos avise de nuevos datos */}
        <AIGenerator onGenerarExito={agregarAlHistorial} />
      </main>
    </div>
  );
}

export default App;

2. El Componente Emisor (AIGenerator.jsx)
Modificamos el formulario para que reciba la función del padre a través de sus propiedades (props) y la ejecute cuando la Inteligencia Artificial devuelva un resultado exitoso.

// 1. Recibimos la función (prop) como parámetro
export function AIGenerator({ onGenerarExito }) {
  // ... estados y lógica ...

  const manejarEnvio = async (evento) => {
    // ... lógica de fetch a la API ...

      const datos = await respuestaServidor.json();
      
      if (datos.candidates && datos.candidates[0].content.parts[0].text) {
         setResultado(datos.candidates[0].content.parts[0].text);
         
         // 2. DISPARAMOS EL EVENTO HACIA EL PADRE
         // Enviamos un objeto estructurado con los detalles de la generación
         if (onGenerarExito) {
           onGenerarExito({
             id: Date.now(), // ID único basado en el tiempo
             titulo: titulo || 'Documento sin título',
             accion: accion,
             fecha: new Date().toLocaleDateString()
           });
         }
      }
    // ... resto del código ...
  };

3. El Componente Receptor (Sidebar.jsx)
El menú lateral ahora recibe el arreglo (array) de datos y utiliza la función .map() de JavaScript para renderizar una lista dinámica en la interfaz.

// 1. Recibimos el estado de los datos
export function Sidebar({ historial }) {
  return (
    <aside className="...">
      {/* ... navegación principal ... */}

      {/* 2. ZONA DE HISTORIAL */}
      <div className="pt-6 pb-2">
        <h3 className="text-xs font-semibold text-gray-500 uppercase tracking-wider flex items-center gap-2 px-3">
          <History size={14} />
          Historial Reciente
        </h3>
      </div>

      <div className="space-y-1 overflow-y-auto max-h-64 pr-2 custom-scrollbar">
        {/* Renderizado condicional: Lista vacía vs Lista con datos */}
        {(!historial || historial.length === 0) ? (
          <p className="text-sm text-gray-500 px-3 italic">No hay documentos recientes.</p>
        ) : (
          historial.map((item) => (
            <a key={item.id} href="#" className="block p-3 rounded-lg hover:bg-gray-800 transition-colors border-l-2 border-transparent hover:border-brand">
              <p className="text-sm font-medium text-gray-300 truncate">
                {item.titulo}
              </p>
              <div className="flex items-center justify-between mt-1">
                <span className="text-xs text-brand truncate max-w-[120px]">
                  {item.accion.split(' ')[0]}
                </span>
                <span className="text-xs text-gray-500">{item.fecha}</span>
              </div>
            </a>
          ))
        )}
      </div>
      {/* ... pie del menú ... */}
    </aside>
  );
}

Conceptos Clave
State Lifting (Levantamiento de Estado): El patrón de diseño donde un estado que necesitan dos componentes "hermanos" se mueve a su componente "padre" común.

useEffect: Hook de React que permite ejecutar código (como guardar en localStorage) como "efecto secundario" a un cambio en las variables del componente.

localStorage: Memoria clave-valor persistente nativa del navegador web. Solo almacena cadenas de texto (Strings), por lo que requerimos usar JSON.stringify() al guardar y JSON.parse() al leer.