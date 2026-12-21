# AnalizadorPlantillasFM

Aplicación de escritorio multiplataforma para analizar plantillas de **Football Manager 27** a partir de exportaciones HTML. Convierte la tabla de datos de tu equipo en un panel visual en modo oscuro para tomar decisiones rápidas de gestión y planificación.

> **Nota:** Este repositorio almacena únicamente los ejecutables compilados (`Releases`) y la documentación de uso.

---

## ¿Qué permite hacer la app?

* **Evaluación rápida de plantilla:** analiza atributos clave, posición, minutos y calificación media de cada jugador sin bucear en tablas gigantes dentro del juego.
* **Control contractual y salarial:** visualiza salarios (`Sueldo`), valor de mercado, fecha de fin de contrato (`Final`) y rol acordado (`Tiempo de juego real`).
* **Diagnóstico por demarcaciones:** calcula el total de jugadores, calidad media global, edad media y el estado de cada posición (*Bien cubierta*, *Corta de efectivos*, *Falta calidad titular*, *Sobrepoblada*).
* **Alertas de Dirección Deportiva:** lista automáticamente qué jugadores sobran o faltan en cada demarcación según el nivel de tu liga.
* **Multiplataforma y modo oscuro:** funciona en Windows, Linux y macOS sin necesidad de instalar dependencias extra.

## Capturas de pantalla

### Pantalla de inicio y guía integrada
<img width="826" height="554" alt="image" src="https://github.com/user-attachments/assets/7ebdccc6-7fa5-49f8-a504-d7bb5a9a88fa" />


### Vista de Plantilla
<img width="826" height="554" alt="image" src="https://github.com/user-attachments/assets/0e377552-a94d-455b-b175-3af1de469385" />


### Vista de Diagnóstico y Alertas
<img width="826" height="554" alt="image" src="https://github.com/user-attachments/assets/09dc7c30-ad12-45a3-aba2-a97be3e8c2b1" />


---

## Descargas

Descarga la última versión desde la sección de [Releases](https://github.com/alvaro1valverdee/AnalizadorPlantillasFM-Releases/releases/latest):

| Sistema operativo | Archivo | Notas |
| :--- | :--- | :--- |
| **Windows (x64)** | `AnalizadorPlantillasFM-v1.0.1-win-x64.zip` | Descomprimir y ejecutar `AnalizadorPlantillasFM.UI.exe`. |
| **Linux (x64)** | `AnalizadorPlantillasFM-v1.0.1-linux-x64.zip` | Puede requerir `chmod +x AnalizadorPlantillasFM.UI`. |
| **macOS (Apple Silicon)** | `AnalizadorPlantillasFM-v1.0.1-osx-arm64.zip` | Puede requerir `chmod +x AnalizadorPlantillasFM.UI`. |

Cada paquete `.zip` incluye la aplicación lista para usar (sin necesidad de instalar .NET) y la vista **`Analizador.fmf`** dentro de la carpeta `Assets`.

---

## Requisitos previos (Exportar desde FM27)

Para exportar los datos de tu plantilla desde Football Manager 27 necesitas dos herramientas externas gratuitas:

1. **[BepInEx 6 (builds oficiales)](https://builds.bepinex.dev/projects/bepinex_be):** framework necesario para cargar plugins en el juego.
2. **[FM27 Exporter en GitHub (oficial, por v1adicke)](https://github.com/v1adicke/fm27-exporter)** *(o espejo alternativo en [FM Scout](https://www.fmscout.com/a-fm27-exporter.html))*: mod que permite exportar la vista actual de la plantilla a formato HTML.

*(Puedes seguir la guía interactiva paso a paso dentro de la pantalla de inicio de la propia aplicación).*

---

## Guía rápida de uso

1. Instala el mod **FM27 Exporter** (requiere **BepInEx 6**) en la carpeta raíz de instalación de *Football Manager 27*.
2. Copia el archivo **`Analizador.fmf`** (dentro de la carpeta `Assets` de tu `.zip`) en `Documentos\Sports Interactive\Football Manager 27\views`.
3. En FM, ve a **Plantilla → selector de vistas → Personalizar → Importar vista** y elige **`Analizador.fmf`**.
4. Con el ratón sobre la lista de la plantilla, pulsa **`F8`** (sin seleccionar jugadores, o solo 1, para exportar toda la plantilla).
5. El archivo `.html` se guardará en `Documentos\Sports Interactive\Football Manager 27\exports`. Abre **AnalizadorPlantillasFM**, selecciona el nivel de tu liga y pulsa **«Cargar plantilla HTML...»**.

---

## Solución de problemas en Linux y macOS

Si al descomprimir no se abre con doble clic, abre una terminal dentro de la carpeta extraída y concede permisos de ejecución:

```bash
chmod +x AnalizadorPlantillasFM.UI
```
### Linux (Ubuntu / GNOME)
1. Descomprime el archivo `.zip` en una carpeta fija (por ejemplo, `~/Aplicaciones/AnalizadorPlantillasFM`).
2. Abre una terminal en esa carpeta y ejecuta:
   ```bash
   chmod +x AnalizadorPlantillasFM.UI
   ./AnalizadorPlantillasFM.UI 
3. *(Opcional)* **Para tener el icono en el menú y en el Dock de Ubuntu**, ejecuta el script incluido una sola vez:
   ```bash
   chmod +x instalar-acceso-directo.sh
   ./instalar-acceso-directo.sh
   ```
   A partir de ese momento podrás abrir la app desde el menú de aplicaciones (tecla Super) con su icono personalizado. Si mueves la carpeta de sitio, vuelve a ejecutar el script.
---

## Créditos y agradecimientos

- **FM27 Exporter** por *v1adicke* (herramienta externa de exportación, no incluida en los binarios).
- **BepInEx** por su framework de carga de plugins.
- Desarrollado por [alvaro1valverdee](https://github.com/alvaro1valverdee) usando C# y Avalonia UI.
