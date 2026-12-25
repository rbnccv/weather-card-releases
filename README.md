# Weather Card

Fondo de pantalla animado y widget del clima para Android. La escena cambia con el pronóstico real: sol y luna, nubes por capas, lluvia, nieve, niebla y tormentas con rayos.

> **Descarga oficial:** usá únicamente los instalables publicados en las Releases de este repositorio. Verificá siempre el SHA-256 antes de instalar.

## Descarga e instalación

1. Abrí la [última versión publicada](https://github.com/rbnccv/weather-card-releases/releases/latest).
2. Descargá el APK, por ejemplo `weather-card-1.0.0.apk`.
3. Verificá su integridad. En Windows (PowerShell):

   ```powershell
   Get-FileHash .\weather-card-1.0.0.apk -Algorithm SHA256
   ```

   El hash esperado de cada versión se publica junto al instalable en la Release.
4. En Android, permití la instalación desde el navegador o la app de archivos que uses (Ajustes → Aplicaciones → Acceso especial → Instalar aplicaciones desconocidas).
5. Abrí el APK y completá la instalación.
6. En Weather Card tocá **«Usar mi ubicación»** para configurar el clima automáticamente, o ingresá coordenadas con **«Usar coordenadas»**.

Requisito: Android 8.0 (API 26) o superior. Se necesita conexión a Internet para actualizar el pronóstico; con los últimos datos guardados, el fondo y el widget siguen funcionando sin conexión.

## Qué incluye

- Fondo de pantalla animado reactivo al clima, con cielo, estrellas, sol/luna, nubes, niebla, nieve, lluvia con salpicaduras y rayos.
- Widget de inicio con temperatura, condición, sensación, humedad, rocío, viento, presión, barra solar, fase lunar/crepuscular y pronóstico por horas.
- Diez estados de prueba (Despejado, Parcial, Nublado, Niebla, Llovizna, Lluvia, Nieve, Tormenta, Granizo y Aguanieve) y ajustes de hora simulada, viento, nubosidad, halo y árbol.
- Interfaz oscura con acentos lavanda, pensada para leerse de noche.

## Privacidad

- Sin cuentas, anuncios, analytics ni compras dentro de la app.
- Permiso de ubicación aproximada **opcional**: solo se pide para «Usar mi ubicación» y las coordenadas se envían por HTTPS a Open-Meteo para obtener el pronóstico.
- Los datos del pronóstico y las preferencias se guardan localmente en tu dispositivo.
- Política de privacidad completa: https://weathercard-privacy.wwwrubenwww.workers.dev/privacidad

## Licencia de uso

Weather Card se distribuye bajo una **licencia de solo uso**: podés descargar, instalar y usar la aplicación tal como se publica, para fines personales. No está permitido redistribuir el instalable, modificarlo ni usarlo para suplantar al autor. Leé el texto completo en [LICENSE](LICENSE).

La app no está afiliada a Open-Meteo; los datos meteorológicos se rigen por los términos de ese servicio.

## Apoyo

Si te gusta la app, podés invitarme un café en [Ko-fi](https://ko-fi.com/rbnccv). Es totalmente opcional y no desbloquea funciones.

## Contacto

wwwrubenwww@gmail.com