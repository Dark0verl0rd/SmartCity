SMART CITY CARTAGENA — PAQUETE LISTO PARA VERCEL

Este proyecto es un sitio estático: HTML, CSS y JavaScript en un solo archivo.
No requiere npm, compilación, framework ni variables de entorno.

DESPLIEGUE CON VERCEL (SIN TERMINAL)
1. Extrae este ZIP en tu computador.
2. Entra a https://vercel.com e inicia sesión.
3. Selecciona Add New... > Project.
4. Importa un repositorio GitHub que contenga estos archivos, o usa la opción de despliegue disponible en tu panel.
5. Si Vercel solicita configuración:
   - Framework Preset: Other
   - Build Command: dejar vacío
   - Output Directory: .
   - Install Command: dejar vacío
6. Pulsa Deploy.

DESPLIEGUE CON VERCEL CLI
1. Instala Node.js si aún no lo tienes.
2. Abre una terminal en esta carpeta.
3. Ejecuta:
   npm install -g vercel
   vercel
4. Sigue las instrucciones e inicia sesión cuando se solicite.
5. Para publicar en producción:
   vercel --prod

IMPORTANTE
- El archivo de entrada es index.html.
- Los datos y sensores de este prototipo son simulados en el navegador.
- No hay conexión a sensores físicos, base de datos ni backend.
- Para sensores reales se necesita una API o servidor que reciba y entregue sus lecturas.
