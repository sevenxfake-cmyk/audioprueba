# VozHome — Domótica por voz | SENATI

Laboratorio #8 — Taller de Desarrollo de Aplicaciones con Machine Learning.

**Aplicación desplegada:** https://audioprueba.vercel.app

Panel web de control virtual por voz con Teachable Machine, TensorFlow.js 3.21.0 y Speech Commands 0.5.4. La inferencia se realiza en el navegador; no se envía audio a una API de reconocimiento.

## Ejecutar
1. Abre el proyecto con Live Server en VS Code (localhost) o en un alojamiento HTTPS.
2. El modelo entrenado está incluido en `my_audio_model/` y se carga automáticamente. No es necesario descargar ni cargar un ZIP para usar la aplicación publicada.
3. Activa el micrófono y autoriza su uso. Espera en silencio hasta que termine la calibración inicial y pronuncia una palabra por vez, dejando silencios entre comandos.
4. Detén el micrófono al terminar.

## Clases del modelo recibido
- Ruido de fondo: no modifica el dispositivo.
- encender: iluminación virtual encendida.
- apagar: iluminación virtual apagada.
- alerta: indicador visual de alarma.

Las probabilidades se muestran por clase. El foco empieza apagado. Se ignoran las predicciones durante la calibración inicial. Después, una sola predicción ganadora con confianza ≥ 80% activa el comando; una alerta persistente detectada durante la calibración se filtra hasta que cambie la predicción. El silencio o una predicción inferior al umbral permite repetir una orden. El historial registra la hora y la confianza. No hay conexión a dispositivos físicos.

## Archivos
- `index.html`: interfaz, clasificación, controles e historial.
- `my_audio_model/model.json`, `metadata.json`, `weights.bin`: exportación actualizada de Teachable Machine. Los tres archivos están publicados y sus hashes Git coinciden exactamente con el ZIP original. El modelo se carga automáticamente en cualquier dispositivo compatible.

## Verificación y evidencias
Registrar capturas reales de: entrenamiento de las cuatro clases, foco encendido, foco apagado, alerta visual e historial. Probar también ruido de fondo, rechazo de baja confianza y detener micrófono. No confundir confianza por predicción con exactitud global: esta última requiere un conjunto de prueba independiente.

## Nota sobre la guía
La sección final de presentación menciona laboratorio #7 y posturas corporales. El objetivo y el código de las páginas 1–7 corresponden al laboratorio #8 de audio; confirmar la inconsistencia con el instructor.

## Referencias
- https://teachablemachine.withgoogle.com/
- https://github.com/tensorflow/tfjs-models/tree/master/speech-commands
