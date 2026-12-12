# GymBro

Webapp personal para llevar las métricas del gimnasio desde el celular.

- Rutinas por día con los bloques del plan: movilidad, zona media y desarrollo (patrones A–E obligatorios, F opcional).
- Volumen de carga = series × repes × peso, por ejercicio, día y semana.
- Ciclo de 5 semanas: S1 base, S2–S4 +5% de volumen (peso redondeado al salto del ejercicio), S5 descarga al 50% del volumen de S1.
- Semana 6: "¿Repetimos plani?" → nuevo ciclo que arranca con los pesos de la semana 4.
- Datos guardados **solo en el celular** (IndexedDB). Backup con Exportar/Importar en Ajustes.
- PWA: se instala en la pantalla de inicio y funciona sin internet.

## Uso

Es un sitio estático (sin build ni servidor). Publicalo en Vercel, GitHub Pages o similar, abrilo en el celular y elegí **Agregar a pantalla de inicio**.

Para probarlo localmente: `python3 -m http.server` y abrir http://localhost:8000.

Al publicar cambios, subí la versión de `CACHE` en `sw.js` para que el celular tome la nueva versión.
