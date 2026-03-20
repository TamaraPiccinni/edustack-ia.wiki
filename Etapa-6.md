## Etapa 6: Experiencia de Usuario (UX) y Exportación a Word (.docx)

Un Gestor de Contenidos no está completo si el usuario no puede extraer la información de forma cómoda. En esta etapa, mejoramos la UX añadiendo funcionalidades de ofimática: copiar al portapapeles nativo y generar un archivo de Microsoft Word real.

### 1. Instalación de Dependencias

JavaScript en el navegador no puede crear archivos `.docx` (que son complejos archivos comprimidos con XML) de forma nativa. Para solucionar esto, instalamos dos librerías especializadas:

```bash
npm install docx file-saver

docx: Construye la estructura interna y los párrafos del documento Word.

file-saver: Se encarga de forzar al navegador a descargar el archivo en la computadora del usuario.

2. Implementación de la Lógica de Exportación (AIGenerator.jsx)
Importamos las librerías en la parte superior de nuestro componente:

import { Document, Packer, Paragraph, TextRun } from "docx";
import { saveAs } from "file-saver";

Añadimos un nuevo estado para manejar el feedback visual del botón de copiar:

const [copiado, setCopiado] = useState(false);

Gemini dijo
¡Claro que sí! Aquí tienes el documento listo para tu Wiki. Esta etapa es crucial porque documenta cómo interactuar con el sistema operativo del usuario (portapapeles y descargas), lo cual es una habilidad muy valorada.

Markdown
## Etapa 6: Experiencia de Usuario (UX) y Exportación a Word (.docx)

Un Gestor de Contenidos no está completo si el usuario no puede extraer la información de forma cómoda. En esta etapa, mejoramos la UX añadiendo funcionalidades de ofimática: copiar al portapapeles nativo y generar un archivo de Microsoft Word real.

### 1. Instalación de Dependencias

JavaScript en el navegador no puede crear archivos `.docx` (que son complejos archivos comprimidos con XML) de forma nativa. Para solucionar esto, instalamos dos librerías especializadas:

```bash
npm install docx file-saver
docx: Construye la estructura interna y los párrafos del documento Word.

file-saver: Se encarga de forzar al navegador a descargar el archivo en la computadora del usuario.

2. Implementación de la Lógica de Exportación (AIGenerator.jsx)
Importamos las librerías en la parte superior de nuestro componente:

JavaScript
import { Document, Packer, Paragraph, TextRun } from "docx";
import { saveAs } from "file-saver";
Añadimos un nuevo estado para manejar el feedback visual del botón de copiar:

JavaScript
const [copiado, setCopiado] = useState(false);
Creamos las dos funciones asíncronas que manejarán los eventos de los botones:

A. Función para Copiar al Portapapeles
Utilizamos la API moderna navigator.clipboard, que se comunica directamente con el sistema operativo.

const copiarTexto = async () => {
    try {
      await navigator.clipboard.writeText(resultado);
      setCopiado(true); // Cambia el estado visual del botón
      
      // Restaura el botón a su estado original después de 2 segundos
      setTimeout(() => setCopiado(false), 2000); 
    } catch (err) {
      console.error('Error al copiar: ', err);
      alert('No se pudo copiar el texto.');
    }
  };

B. Función para Exportar a Word
Esta función empaqueta el texto plano devuelto por la IA en la estructura requerida por Microsoft Word, respetando los saltos de línea.

const descargarWord = async () => {
    // 1. Instanciamos un nuevo documento
    const doc = new Document({
      sections: [{
        properties: {},
        children: [
          // Título Principal
          new Paragraph({
            children: [
              new TextRun({
                text: `Material EduStack: ${accion.toUpperCase()}`,
                bold: true,
                size: 28, // 14pt
              }),
            ],
            spacing: { after: 400 },
          }),
          
          // Contenido Dinámico: Separamos el texto por saltos de línea (\n)
          // y creamos un párrafo independiente para cada línea.
          ...resultado.split('\n').map(linea => {
            return new Paragraph({
              children: [
                new TextRun({ text: linea, size: 22 }) // 11pt
              ],
              spacing: { after: 120 },
            });
          })
        ],
      }],
    });

    // 2. Compilamos el documento y forzamos la descarga
    const blob = await Packer.toBlob(doc);
    saveAs(blob, `EduStack-${accion}.docx`);
  };

3. Actualización de la Interfaz (UI)
Modificamos el renderizado condicional del resultado para incluir una "barra de herramientas" superior con nuestros nuevos botones de acción.

{/* ZONA DE RESULTADO Y EXPORTACIÓN */}
      {resultado && (
        <div className="mt-8 bg-dark border border-brand/30 rounded-lg shadow-inner overflow-hidden">
          
          <div className="bg-gray-800/50 px-6 py-3 border-b border-gray-800 flex items-center justify-between">
            <h4 className="text-sm font-bold text-brand uppercase">
              Resultado Listo
            </h4>
            
            <div className="flex gap-2">
              <button onClick={copiarTexto} className="...">
                {copiado ? '¡Copiado!' : 'Copiar'}
              </button>
              
              <button onClick={descargarWord} className="...">
                Descargar .docx
              </button>
            </div>
          </div>

          <div className="p-6 text-gray-300 whitespace-pre-wrap max-h-[500px] overflow-y-auto">
            {resultado}
          </div>
          
        </div>
      )}

Conceptos Clave
APIs del Navegador: Uso de navigator.clipboard para interactuar con el portapapeles del sistema.

Manejo de Blobs: Uso de objetos binarios grandes (Blob) para crear y manipular archivos directamente en la memoria del navegador (Front-end) sin necesidad de un servidor (Back-end) que los genere.