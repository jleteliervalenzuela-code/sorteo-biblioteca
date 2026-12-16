# Sorteo por Nombres al Azar

Aplicación web ligera y autocontenida para realizar sorteos aleatorios a partir de una lista manual o un archivo `.csv` / `.txt`.

## Características
- Selección aleatoria mediante `window.crypto.getRandomValues` (algoritmo Fisher-Yates).
- Importación directa de archivos `.csv` (separados por `;` o `,`) y `.txt` sin enviar datos a servidores externos (todo se procesa localmente en el navegador).
- Configuración de cantidad de ganadores, suplentes y filtro automático de duplicados.
- Estilos encapsulados para integrarse fácilmente en sitios externos o plataformas como **LibGuides** mediante `<iframe>`.
