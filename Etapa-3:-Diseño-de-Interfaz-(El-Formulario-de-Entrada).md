1. Crear el Componente del Formulario (AIGenerator.jsx)
En la carpeta src/components, crea un archivo llamado AIGenerator.jsx.

Pega el siguiente código que define la estructura del formulario con clases de Tailwind para un diseño oscuro y moderno:

import React from 'react';

export function AIGenerator() {
  return (
    /* Contenedor principal tipo tarjeta redondeada */
    <div className="bg-dark-card border border-gray-800 rounded-xl p-6 shadow-lg">
      
      <div className="mb-6 border-b border-gray-800 pb-4">
        <h3 className="text-xl font-semibold text-white">Generador de Contenido IA</h3>
      </div>

      <form className="space-y-6">
        
        {/* Campo: Título */}
        <div>
          <label className="block text-sm font-medium text-gray-400 mb-2">
            Título del Material (Opcional)
          </label>
          <input 
            type="text" 
            placeholder="Ej: Arquitectura de Microcontroladores..." 
            className="w-full bg-dark border border-gray-700 rounded-lg p-3 text-white placeholder-gray-500 focus:outline-none focus:ring-1 focus:ring-brand transition-all"
          />
        </div>

        {/* Campo: Área de Texto (Contenido bruto) */}
        <div>
          <label className="block text-sm font-medium text-gray-400 mb-2">
            Contenido Base (Pega aquí el texto de tu clase)
          </label>
          <textarea 
            placeholder="Pega aquí el texto que quieres procesar..."
            className="w-full h-48 bg-dark border border-gray-700 rounded-lg p-3 text-white placeholder-gray-500 focus:outline-none focus:ring-1 focus:ring-brand transition-all resize-none"
          ></textarea>
        </div>

        {/* Controles Inferiores: Selector y Botón */}
        <div className="flex items-end gap-4">
          
          <div className="flex-1">
            <label className="block text-sm font-medium text-gray-400 mb-2">
              ¿Qué necesitas generar?
            </label>
            <select className="w-full bg-dark border border-gray-700 rounded-lg p-3 text-white focus:outline-none focus:ring-1 focus:ring-brand cursor-pointer">
              <option value="resumen">Resumen para alumnos (Lenguaje sencillo)</option>
              <option value="examen">Examen Múltiple Choice (5 preguntas)</option>
              <option value="rubrica">Rúbrica de Evaluación (Formato Tabla)</option>
            </select>
          </div>

          <button 
            type="button" 
            className="bg-brand hover:bg-blue-600 text-white font-medium py-3 px-6 rounded-lg transition-colors"
          >
            Generar con IA
          </button>
          
        </div>

      </form>
    </div>
  );
}

2. Inyectar el Formulario en el Área de Trabajo
Volvemos al archivo principal (src/App.jsx) para importar y mostrar nuestra nueva pieza de Lego, reemplazando el contenedor temporal.

import React from 'react';
import { Sidebar } from './components/Sidebar';
// Importamos el nuevo componente
import { AIGenerator } from './components/AIGenerator';

function App() {
  return (
    <div className="flex h-screen bg-dark text-white">
      
      <Sidebar />

      <main className="flex-1 p-8 overflow-y-auto">
        <header className="mb-8">
          <h1 className="text-3xl font-bold">Bienvenida, Profe 👋</h1>
          <p className="text-gray-400 mt-1">¿Qué contenido vamos a procesar hoy?</p>
        </header>

        {/* Inyectamos el componente del formulario aquí */}
        <AIGenerator />

      </main>

    </div>
  );
}

export default App;