# VozHome — Domótica por voz | SENATI

Laboratorio #8 — Taller de Desarrollo de Aplicaciones con Machine Learning.

**Aplicación desplegada:** https://audioprueba.vercel.app

Panel web de control virtual por voz con Teachable Machine, TensorFlow.js 3.21.0 y Speech Commands 0.5.4. La inferencia se realiza en el navegador; no se envía audio a una API de reconocimiento.

## Ejecutar
1. Abre el proyecto con Live Server en VS Code (localhost) o en un alojamiento HTTPS.
2. Si los tres archivos exportados están en `my_audio_model/`, el panel los cargará automáticamente. Si no, selecciona **Cargar ZIP de Teachable Machine** una sola vez. El ZIP se conserva en IndexedDB en ese navegador y se restaura al regresar, salvo que se borren los datos del sitio.
3. Activa el micrófono y autoriza su uso. Espera en silencio hasta que termine la calibración inicial y pronuncia una palabra por vez, dejando silencios entre comandos.
4. Detén el micrófono al terminar.

## Clases del modelo recibido
- Ruido de fondo: no modifica el dispositivo.
- encender: iluminación virtual encendida.
- apagar: iluminación virtual apagada.
- alerta: indicador visual de alarma.

Las probabilidades se muestran por clase. El foco empieza apagado. Se ignoran las predicciones durante la calibración inicial; se requiere detectar ruido de fondo o baja confianza antes de aceptar comandos. Solo se ejecuta la clase ganadora con confianza ≥ 80% en dos ventanas consecutivas. El silencio o una predicción inferior al umbral permite repetir una orden. El historial registra la hora y la confianza. No hay conexión a dispositivos físicos.

## Archivos
- `index.html`: interfaz, clasificación, controles e historial.
- `my_audio_model/model.json`, `metadata.json`, `weights.bin`: exportación actualizada de Teachable Machine. Arquitectura y metadatos ya publicados y verificados contra el ZIP original. Falta subir únicamente `weights.bin` (5 746 672 bytes, SHA-256 `9634d0eda3d9a4121454c19a68dc4a811adcf38dfcfda7ab5f39a7becb77f205`). Al publicarlo, la carga será automática en cualquier dispositivo; mientras tanto, usar el ZIP guardado localmente.

## Verificación y evidencias
Registrar capturas reales de: entrenamiento de las cuatro clases, foco encendido, foco apagado, alerta visual e historial. Probar también ruido de fondo, rechazo de baja confianza y detener micrófono. No confundir confianza por predicción con exactitud global: esta última requiere un conjunto de prueba independiente.

## Nota sobre la guía
La sección final de presentación menciona laboratorio #7 y posturas corporales. El objetivo y el código de las páginas 1–7 corresponden al laboratorio #8 de audio; confirmar la inconsistencia con el instructor.

## Referencias
- https://teachablemachine.withgoogle.com/
- https://github.com/tensorflow/tfjs-models/tree/master/speech-commands
