# WalletView

Dashboard financiero para Android que muestra un resumen visual de los
gastos mensuales por categoría mediante una gráfica de pastel y una
gráfica de barras.

- **Lenguaje:** Kotlin (Views/XML)
- **Paquete:** com.anmaoff.walletview
- **Librería de gráficas:** MPAndroidChart
- **Versión:** 1.0.0

## Estructura del repositorio

| Carpeta | Contenido |
|---|---|
| `app/` | Código fuente de la aplicación |
| `release/` | Paquete firmado: `app-release.aab` (Google Play), `app-release.apk` (pruebas), `mapping.txt` (R8) y metadatos de compilación |
| `docs/` | `AndroidManifest.xml` y política de privacidad |

## Cómo generar el paquete

1. Abrir el proyecto en Android Studio.
2. Ir a *Build > Generate Signed App Bundle / APK*.
3. Elegir *Android App Bundle*, seleccionar el keystore y la variante `release`.
4. El archivo se genera en `app/release/`.

El keystore (`.jks`) no se incluye en el repositorio por seguridad.

## Control de versiones

Los cambios se registran con commits descriptivos sobre la rama `main`.
La versión publicada está marcada con la etiqueta `v1.0.0` (sección Releases).

## Autor

Angel Manuel Salazar Sánchez – Universidad Tecnológica de León
Asignatura: Desarrollo de Aplicaciones Móviles
Actividad: AVS.04.01.01 Herramientas para empaquetado y despliegue
