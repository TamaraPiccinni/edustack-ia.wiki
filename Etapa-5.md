## Etapa 5: Conexión Segura a la API (Inteligencia Artificial)

En esta etapa conectaremos nuestro formulario con el cerebro de Google Gemini. Para lograr esto sin comprometer la seguridad de nuestras credenciales en un repositorio público, implementaremos peticiones HTTP asíncronas (`fetch`) y manejaremos variables de entorno (`.env`).

### 1. Configuración de Variables de Entorno Seguras

Las *API Keys* (Claves de interfaz) son contraseñas que permiten a nuestra aplicación consumir servicios pagos o limitados. **Nunca deben exponerse en el código fuente.**

1.  En la raíz del proyecto (junto a `package.json`), crea un archivo llamado `.env`.
2.  Dentro del archivo, define la variable de entorno para Vite (debe comenzar con `VITE_`):
    ```env
    VITE_GEMINI_API_KEY=tu_clave_real_de_google_aqui
    ```
3.  Asegúrate de que el archivo `.gitignore` incluya la línea `.env` para que Git ignore este archivo al hacer *commits*.

### 2. Implementación de la Petición a la API (`AIGenerator.jsx`)

Modificamos la función `manejarEnvio` para que, en lugar de simular un tiempo de carga, envíe los datos reales a Google Gemini utilizando el método `POST` y espere la respuesta.

Agregamos un nuevo estado (`resultado`) y utilizamos un bloque `try...catch` para manejar posibles errores de conexión.

```javascript
import React, { useState } from 'react';
import { Sparkles, FileText, Send, Loader2, CheckCircle } from 'lucide-react';

export function AIGenerator() {
  const [titulo, setTitulo] = useState('');
  const [contenido, setContenido] = useState('');
  const [accion, setAccion] = useState('resumen');
  const [cargando, setCargando] = useState(false);
  
  // Nuevo estado para almacenar el texto generado por la IA
  const [resultado, setResultado] = useState(''); 

  const manejarEnvio = async (evento) => {
    evento.preventDefault();
    
    if (contenido.trim() === '') {
      alert("Por favor, pega el contenido de la clase primero.");
      return;
    }

    setCargando(true);
    setResultado(''); 

    // ESTRUCTURA TRY...CATCH (Manejo de Promesas)
    try {
      // 1. Ingeniería de Prompts (Instrucción oculta)
      const instrucciones = `Actúa como un profesor experto en tecnología. Tarea solicitada: ${accion}. Contexto del material: ${titulo}. Material base a procesar: ${contenido}`;

      // 2. Lectura Segura de la API Key desde el entorno de Vite
      const API_KEY = import.meta.env.VITE_GEMINI_API_KEY; 
      const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${API_KEY}`;

      // 3. Petición HTTP (POST) a la API de Gemini
      const respuestaServidor = await fetch(url, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          contents: [{ parts: [{ text: instrucciones }] }]
        })
      });

      // 4. Procesamiento de la respuesta JSON
      const datos = await respuestaServidor.json();
      
      // 5. Navegación del objeto de respuesta para extraer el texto útil
      if (datos.candidates && datos.candidates[0].content.parts[0].text) {
         const textoGenerado = datos.candidates[0].content.parts[0].text;
         setResultado(textoGenerado); // Actualizamos la pantalla con el resultado
      } else {
         setResultado("Hubo un error al leer la respuesta de la IA. Revisa la consola.");
         console.log(datos); 
      }

    } catch (error) {
      console.error("Error de red:", error);
      setResultado("Ocurrió un error de conexión con los servidores de Inteligencia Artificial.");
    } finally {
      setCargando(false);
    }
  };

  return (
    <div className="bg-dark-card border border-gray-800 rounded-xl p-6 shadow-lg">
      {/* ... (Encabezado y Formulario se mantienen igual) ... */}
      
      {/* RENDERIZADO CONDICIONAL DEL RESULTADO */}
      {/* Solo se dibuja en el DOM si 'resultado' contiene datos (es verdadero) */}
      {resultado && (
        <div className="mt-8 p-6 bg-dark border border-brand/30 rounded-lg shadow-inner">
          <h4 className="text-lg font-bold text-brand mb-4 flex items-center gap-2">
            <CheckCircle size={20} />
            Resultado Generado:
          </h4>
          
          {/* La clase whitespace-pre-wrap es fundamental para que CSS 
              respete los saltos de línea (\n) generados por la IA */}
          <div className="text-gray-300 whitespace-pre-wrap leading-relaxed">
            {resultado}
          </div>
        </div>
      )}

    </div>
  );
}


Conceptos Clave
API (Application Programming Interface): Un puente de comunicación entre dos sistemas de software.

JSON (JavaScript Object Notation): El formato estándar en el que enviamos y recibimos datos de la API.

Asincronismo (async/await): JavaScript no se detiene a esperar a que Google responda. await le indica a la función que pause su ejecución interna hasta que la promesa de la API se resuelva, sin congelar el resto de la interfaz del usuario.

