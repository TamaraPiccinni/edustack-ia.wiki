## Etapa 7: Lector de PDFs Nativo en el Navegador (Frontend)

Para mejorar drásticamente el flujo de trabajo docente, eliminamos la necesidad de copiar y pegar textos manualmente. En esta etapa, implementamos la lectura de archivos PDF directamente en el navegador del usuario. Esto es vital para la privacidad y la velocidad, ya que el archivo nunca se sube a un servidor externo para ser leído.

### 1. Instalación de Dependencias

Utilizamos la librería estándar de la industria desarrollada por Mozilla para parsear PDFs con JavaScript:

```bash
npm install pdfjs-dist

2. Configuración del "Worker" en Vite
Para que la lectura del PDF no congele la interfaz de usuario, pdfjs-dist utiliza un hilo de procesamiento secundario llamado Web Worker. En entornos modernos como Vite, debemos importar este worker como una URL estática local.

En la parte superior de AIGenerator.jsx agregamos:

// Importamos la librería principal
import * as pdfjsLib from 'pdfjs-dist';

// Importamos el worker moderno (.mjs) usando el sufijo "?url" nativo de Vite
import workerUrl from 'pdfjs-dist/build/pdf.worker.mjs?url';

// Configuramos la ruta segura y local del worker
pdfjsLib.GlobalWorkerOptions.workerSrc = workerUrl;

3. Implementación de la Lógica de Extracción
Agregamos un nuevo estado para almacenar el nombre del archivo (const [nombreArchivo, setNombreArchivo] = useState('');) y creamos la función asíncrona que lee el documento página por página:

const manejarSubidaPDF = async (evento) => {
    // 1. Capturamos el archivo físico del input
    const archivo = evento.target.files[0];
    if (!archivo) return;
    
    if (archivo.type !== 'application/pdf') {
      alert('Por favor, sube solo archivos PDF.');
      return;
    }

    setNombreArchivo(archivo.name);
    setCargando(true);

    try {
      // 2. Convertimos el archivo a un ArrayBuffer (formato binario legible por JS)
      const buffer = await archivo.arrayBuffer();
      
      // 3. Pasamos el buffer al motor de PDF.js
      const pdf = await pdfjsLib.getDocument({ data: buffer }).promise;
      
      let textoCompleto = '';
      
      // 4. Iteramos sobre cada página del documento
      for (let i = 1; i <= pdf.numPages; i++) {
        const pagina = await pdf.getPage(i);
        const contenidoPagina = await pagina.getTextContent();
        
        // Extraemos y concatenamos los fragmentos de texto
        const textoPagina = contenidoPagina.items.map(item => item.str).join(' ');
        textoCompleto += textoPagina + '\n\n';
      }

      // 5. Inyectamos el texto final en el estado principal del formulario
      setContenido(textoCompleto);

    } catch (error) {
      console.error('Error al leer el PDF:', error);
      alert('Hubo un error al intentar leer el PDF. Puede que esté protegido o corrupto.');
    } finally {
      setCargando(false);
      evento.target.value = ''; // Reseteamos el input
    }
  };

4. Actualización de la Interfaz (UI)
Modificamos el área de "Contenido Base" para incluir un botón estilizado que oculta el clásico y feo <input type="file"> de HTML.

{/* BLOQUE DE ÁREA DE TEXTO Y UPLOAD */}
        <div>
          <div className="flex items-center justify-between mb-2">
            <label className="block text-sm font-medium text-gray-400">
              Contenido Base
            </label>
            
            {/* Botón de carga personalizado (envuelve un input oculto) */}
            <label className="cursor-pointer text-sm text-brand hover:text-blue-400 flex items-center gap-2 bg-brand/10 px-3 py-1 rounded transition-colors">
              <UploadCloud size={16} />
              {nombreArchivo ? 'Cambiar PDF' : 'Subir PDF'}
              <input 
                type="file" 
                accept=".pdf" 
                className="hidden" 
                onChange={manejarSubidaPDF} 
              />
            </label>
          </div>
          
          {/* Feedback de carga exitosa */}
          {nombreArchivo && (
            <p className="text-xs text-green-400 mb-2">
              📄 Archivo cargado: {nombreArchivo}
            </p>
          )}

          <textarea 
            value={contenido} 
            onChange={(e) => setContenido(e.target.value)} 
            placeholder="Pega aquí el texto o sube un PDF..." 
            className="..."
          ></textarea>
        </div>

Conceptos Clave
Web Workers: Hilos de ejecución en segundo plano que permiten realizar tareas pesadas (como leer un PDF de 100 páginas) sin bloquear ni ralentizar la interfaz del usuario.

ArrayBuffer: Objeto utilizado para representar un búfer de datos binarios genérico y de longitud fija, esencial para manipular archivos a bajo nivel en el navegador.