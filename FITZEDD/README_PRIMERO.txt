FITZEDD v2 — ACTUALIZACIÓN

Incluye:
- Unidades kg/lb con conversión automática.
- Campos editables para carga, repeticiones, número de series y RIR.
- Fecha y notas por entrenamiento.
- Edición y borrado de registros de entrenamiento.
- Vistas de progreso por día, semana y mes.
- Gráfica de peso y gráfica de rendimiento por ejercicio.
- Historial filtrable por día, semana o mes.
- Consejos semanales basados en principios generales de entrenamiento y en los datos registrados.
- Apartado de preguntas para asesoría; incluye respuestas locales generales.

IMPORTANTE SOBRE CHATGPT:
La conexión real a ChatGPT todavía requiere configurar un backend seguro con una API key protegida en el servidor. No introduzcas claves API en la app o en GitHub Pages. En Asesoría IA puedes configurar la URL de un backend que ya controles; sin ella funcionará el asesor local de reglas generales.

ACTUALIZAR LA APP WEB EXISTENTE:
1. Abre tu Codespace del repositorio Fitzedd.
2. Sustituye el contenido de www/index.html por el archivo index.html de esta carpeta.
3. Sustituye www/sw.js por el de esta carpeta.
4. En la terminal ejecuta:
   git add -A
   git commit -m "Actualizar FITZEDD v2"
   git push
5. Espera a que termine la publicación de GitHub Pages.
6. En el Samsung abre FITZEDD y recarga la página. Si sigue mostrando la versión anterior, cierra la app y vuelve a abrirla; el service worker usa ahora caché fitzedd-v2.

Los registros anteriores se conservan porque la app mantiene la misma clave de almacenamiento local fitzedd_v1. Aun así, exporta un respaldo desde Datos antes de actualizar.

Para generar el APK, el workflow Build FITZEDD APK debe terminar en verde en GitHub Actions. El APK se descarga desde Artifacts.
