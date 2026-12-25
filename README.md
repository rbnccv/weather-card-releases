<div align="center">

<img src="images/icon-512.png" width="120" alt="Weather Card" />

# Weather Card

**Fondo de pantalla animado y widget del clima para Android**

La escena cambia con el pronóstico real: sol y luna, nubes por capas, lluvia, nieve, niebla y tormentas con rayos.

[![Última versión](https://img.shields.io/github/v/release/rbnccv/weather-card-releases?style=flat-square)](https://github.com/rbnccv/weather-card-releases/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/rbnccv/weather-card-releases/releases/latest)
[![Licencia](https://img.shields.io/badge/Licencia-solo%20uso-B4C7EE?style=flat-square)](LICENSE)
[![Descargas](https://img.shields.io/github/downloads/rbnccv/weather-card-releases/total?style=flat-square)](https://github.com/rbnccv/weather-card-releases/releases)

<a href="https://github.com/rbnccv/weather-card-releases/releases/latest">
  <img src="https://img.shields.io/badge/Descargar_última_versión-APK-2f6fed?style=for-the-badge" alt="Descargar última versión" />
</a>

</div>

<p align="center">
  <img src="images/tormenta.jpg" width="420" alt="Tormenta nocturna con rayo sobre el widget del clima" />
  <br />
  <sub>Tormenta de noche: lluvia, nubes, luna y un rayo sobre el widget.</sub>
</p>

---

## Así se ve

<table>
  <tr>
    <td align="center" width="50%">
      <img src="images/nieve.jpg" width="300" alt="Nieve diurna con copos y árbol entre la niebla" /><br />
      <b>❄️ Nieve</b><br />
      <sub>Copos, héroes de primer plano, árbol entre la niebla y superficie clara de día.</sub>
    </td>
    <td align="center" width="50%">
      <img src="images/lluvia.jpg" width="300" alt="Lluvia diurna con salpicaduras" /><br />
      <b>🌧️ Lluvia</b><br />
      <sub>Gotas con viento, salpicaduras en el vidrio y nubes en capas reales.</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="images/despejado.jpg" width="420" alt="Día despejado con sol intenso" /><br />
  <b>☀️ Despejado</b><br />
  <sub>Cielo limpio y sol con halo. Toda la escena sigue la hora solar del lugar.</sub>
</p>

> Capturas en modo prueba, con el fondo animado real detrás del widget.

## Características

| | |
| --- | --- |
| 🌩️ **Escena viva** | Cielo, estrellas, sol/luna con fases, nubes por capas, niebla, nieve, lluvia y rayos ramificados. |
| 📊 **Widget completo** | Temperatura, condición, sensación, humedad, rocío, viento con flecha de rumbo, presión, barra solar, fase lunar/crepuscular y pronóstico por horas. |
| 📍 **Tu ubicación en un toque** | «Usar mi ubicación» pide la ubicación aproximada y actualiza el pronóstico; también admite coordenadas manuales. |
| 🧪 **Diez estados de prueba** | Despejado, Parcial, Nublado, Niebla, Llovizna, Lluvia, Nieve, Tormenta, Granizo y Aguanieve, con hora, viento, nubosidad, halo y árbol ajustables en vivo. |
| 🌙 **Día y noche reales** | La escena y el widget siguen la elevación solar: amanecer, hora dorada, crepúsculos y noche con titileo de estrellas. |

## Descarga e instalación

> **Descarga oficial:** usá únicamente los instalables publicados en las Releases de este repositorio. Verificá siempre el SHA-256 antes de instalar.

1. Abrí la [última versión publicada](https://github.com/rbnccv/weather-card-releases/releases/latest).
2. Descargá el APK, por ejemplo `weather-card-1.0.0.apk`.
3. Verificá su integridad. En Windows (PowerShell):

   ```powershell
   Get-FileHash .\weather-card-1.0.0.apk -Algorithm SHA256
   ```

   SHA-256 de la v1.0.0 publicada:

   ```text
   E6F10AFA44EB0924E3D05379593328F518A730DC060F47572092084C8863EEC0
   ```

4. En Android, permití la instalación desde el navegador o la app de archivos que uses (Ajustes → Aplicaciones → Acceso especial → Instalar aplicaciones desconocidas).
5. Abrí el APK y completá la instalación.
6. En Weather Card tocá **«Usar mi ubicación»** para configurar el clima automáticamente, o ingresá coordenadas con **«Usar coordenadas»**.
7. Fijá el widget en la pantalla de inicio y activá el fondo animado desde **«Abrir fondo animado»**.

Requisito: Android 8.0 (API 26) o superior. Se necesita conexión a Internet para actualizar el pronóstico; con los últimos datos guardados, el fondo y el widget siguen funcionando sin conexión.

## Privacidad

- Sin cuentas, anuncios, analytics ni compras dentro de la app.
- Permiso de ubicación aproximada **opcional**: solo se pide para «Usar mi ubicación» y las coordenadas se envían por HTTPS a Open-Meteo para obtener el pronóstico.
- Los datos del pronóstico y las preferencias se guardan localmente en tu dispositivo.
- Política de privacidad completa: https://weathercard-privacy.wwwrubenwww.workers.dev/privacidad

## Licencia de uso

Weather Card se distribuye bajo una **licencia de solo uso**: podés descargar, instalar y usar la aplicación tal como se publica, para fines personales. No está permitido redistribuir el instalable, modificarlo ni usarlo para suplantar al autor. Leé el texto completo en [LICENSE](LICENSE).

La app no está afiliada a Open-Meteo; los datos meteorológicos se rigen por los términos de ese servicio.

## Apoyo

<p align="center">
  <a href="https://ko-fi.com/rbnccv">
    <img src="https://img.shields.io/badge/Invitame_un_café_en_Ko--fi-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white" alt="Invitame un café en Ko-fi" />
  </a>
</p>

Es totalmente opcional y no desbloquea funciones.

## Contacto

wwwrubenwww@gmail.com