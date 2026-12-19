FITZEDD — paquete listo para compilación en la nube desde tu Samsung

IMPORTANTE:
Este ZIP NO es el APK. Contiene el proyecto web y un flujo de GitHub Actions
que solicita a un servidor Linux crear el proyecto Android y compilar el APK.

PASOS GENERALES DESDE EL TELÉFONO:
1. Crea una cuenta gratuita en GitHub si no tienes una.
2. Crea un repositorio nuevo llamado fitzedd (puede ser privado).
3. Sube el CONTENIDO de esta carpeta al repositorio, conservando las carpetas:
   - www/
   - .github/workflows/android-apk.yml
   - package.json
   - capacitor.config.json
4. Abre la pestaña Actions del repositorio.
5. Acepta habilitar GitHub Actions si GitHub lo solicita.
6. En "Build FITZEDD APK", pulsa "Run workflow".
7. Espera a que termine en verde.
8. Abre la ejecución completada y descarga el artefacto "FITZEDD-APK".
9. Descomprime el artefacto descargado; dentro estará app-debug.apk.
10. Abre el APK en tu Samsung y permite instalar desde esa fuente cuando Android lo solicite.

NOTAS:
- La compilación se hace en los servidores de GitHub, no en tu celular.
- Necesitas conexión a Internet y una cuenta de GitHub.
- No necesitas Google Play ni cuenta de Google para este método.
- No compartas contraseñas ni tokens con nadie.
- El APK debug sirve para instalar y probar directamente; no es una publicación de Play Store.
- La aplicación guarda datos localmente. Exporta respaldo antes de desinstalarla.
