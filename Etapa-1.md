2.Instalar Dependencias de Diseño e Interfaz
Instalamos el motor de Tailwind v4, junto con las librerías de animaciones e íconos:

npm install tailwindcss @tailwindcss/vite framer-motion lucide-react

3. Configurar Vite + Tailwind
Abre el archivo vite.config.js y asegúrate de que tenga esta estructura para que el empaquetador reconozca a Tailwind:

import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [
    react(),
    tailwindcss(),
  ],
})

4. Definir Variables Globales y Modo Oscuro
Limpia el archivo src/index.css y define la paleta de colores nativa:

@import "tailwindcss";

@theme {
  --color-dark: #0f172a;
  --color-dark-card: #1e293b;
  --color-brand: #3b82f6;
}

body {
  background-color: var(--color-dark);
  color: #f8fafc;
  font-family: 'Inter', system-ui, sans-serif;
}

5. Renderizar el Componente Inicial
Limpia el archivo src/App.jsx y establece el punto de entrada de la aplicación:

import React from 'react';

function App() {
  return (
    <div className="min-h-screen flex items-center justify-center">
      <div className="text-center">
        <h1 className="text-4xl font-bold text-white mb-4">
          EduStack <span className="text-brand">IA</span>
        </h1>
        <p className="text-gray-400">
          Entorno de trabajo inicializado correctamente.
        </p>
      </div>
    </div>
  );
}

export default App;

6. Ejecutar el Servidor de Desarrollo

npm run dev

Haz Ctrl + Clic en el enlace local (usualmente http://localhost:5173/) para ver la aplicación en vivo.
