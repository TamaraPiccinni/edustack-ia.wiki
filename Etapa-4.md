## Etapa 4: Lógica de Estado y Manejo de Formularios (React Hooks)

En el desarrollo web moderno, no leemos los valores de los inputs usando `document.getElementById()`. En su lugar, utilizamos la memoria interna de React llamada **Estado (State)** a través del hook `useState`. 

Esta arquitectura permite que la interfaz de usuario reaccione instantáneamente a cualquier cambio en los datos sin necesidad de recargar la página (comportamiento "Single Page Application").

### 1. Implementación del Estado en el Componente

Abrimos el archivo `src/components/AIGenerator.jsx` y modificamos la lógica superior para importar el hook `useState` y definir las variables que almacenarán los datos del formulario y el estado de carga de la interfaz.

```javascript
import React, { useState } from 'react';
import { Sparkles, FileText, Send, Loader2 } from 'lucide-react';

export function AIGenerator() {
  // --- EL ESTADO (La memoria del componente) ---
  const [titulo, setTitulo] = useState('');
  const [contenido, setContenido] = useState('');
  const [accion, setAccion] = useState('resumen');
  
  // Estado para controlar la UI mientras la IA procesa
  const [cargando, setCargando] = useState(false); 

  // --- LÓGICA DE NEGOCIO (Simulación de API) ---
  const manejarEnvio = async (evento) => {
    evento.preventDefault(); // Evita la recarga del navegador al enviar el form
    
    // Validación de seguridad básica
    if (contenido.trim() === '') {
      alert("Por favor, pega el contenido de la clase primero.");
      return;
    }

    // Activamos la animación de carga en el botón
    setCargando(true);

    // Formateamos los datos en un objeto JSON listo para enviar a la API
    console.log("Enviando a la IA:", { titulo, contenido, accion });
    
    // Simulamos la latencia (retraso) de una llamada a un servidor externo (2 segundos)
    setTimeout(() => {
      setCargando(false);
      alert("¡Simulación terminada! Mira la consola (F12) para ver los datos atrapados.");
      // Limpiamos la memoria tras el envío exitoso
      setTitulo('');
      setContenido('');
    }, 2000);
  };

2. Data Binding (Enlace de Datos Bidireccional)
Modificamos el HTML del componente para conectar ("atar") los elementos visuales con las variables de estado.

El atributo value={variable} hace que el input muestre lo que hay en memoria.

El evento onChange={(e) => setVariable(e.target.value)} hace que cada pulsación de tecla actualice la memoria instantáneamente.

return (
    // ... contenedor superior ...
      
      {/* Atamos el evento onSubmit del formulario a nuestra función lógica */}
      <form onSubmit={manejarEnvio} className="space-y-6">
        
        <div>
          <label className="block text-sm font-medium text-gray-400 mb-2">
            Título del Material
          </label>
          <input 
            type="text" 
            value={titulo} 
            onChange={(e) => setTitulo(e.target.value)}
            className="..."
          />
        </div>

        <div>
          <label className="block text-sm font-medium text-gray-400 mb-2">
            Contenido Base
          </label>
          <textarea 
            value={contenido}
            onChange={(e) => setContenido(e.target.value)}
            className="..."
          ></textarea>
        </div>

        <div className="flex items-end gap-4">
          <div className="flex-1">
            <select 
              value={accion}
              onChange={(e) => setAccion(e.target.value)}
              className="..."
            >
              <option value="resumen">Resumen para alumnos</option>
              {/* ... más opciones ... */}
            </select>
          </div>

          {/* Renderizado Condicional: Modifica su aspecto y estado según la variable "cargando" */}
          <button 
            type="submit" 
            disabled={cargando}
            className={`... ${cargando ? 'opacity-50 cursor-not-allowed' : ''}`}
          >
            {cargando ? (
              <>
                <Loader2 size={18} className="animate-spin" />
                <span>Procesando...</span>
              </>
            ) : (
              <>
                <span>Generar con IA</span>
                <Send size={18} />
              </>
            )}
          </button>
        </div>
      </form>
    // ... cierre de contenedores ...
  );
}