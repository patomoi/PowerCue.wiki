# PowerCue Power Management

Programa que apaga, reinicia, suspende o hiberna tu equipo cuando tú quieras: dentro de un rato (por ejemplo 45 minutos) o a una hora exacta (por ejemplo 23:30). Útil para dejar una película, una descarga o un respaldo terminando y que el equipo se apague solo.

## Instalación

Descarga el archivo que corresponda desde la sección **Releases**.

| Si usas… | Descarga | Cómo abrirlo |
|---|---|---|
| Windows (lo más fácil) | `PowerCue-5.1-windows.zip` | Extrae **todo** el contenido en una carpeta y abre `PowerCue.bat` con doble clic |
| Windows, en consola | `powercue.bat` | Doble clic, o `powercue.bat 45` desde cmd |
| Linux | `powercue.sh` | `chmod +x powercue.sh` y luego `./powercue.sh` |
| Python | `powercue.pyw` | `python powercue.pyw` (requiere Python 3 con tkinter) |

No necesitas instalar nada más en Windows. La versión gráfica usa PowerShell, que ya viene con Windows 10 y 11.

### Aviso de Windows
La primera vez puede aparecer «Windows protegió su PC», porque el programa no está firmado digitalmente. Pulsa **Más información** y luego **Ejecutar de todas formas**. Cada release incluye `SHA256SUMS.txt` para que verifiques la descarga.

## Uso básico

1. Elige la **acción**: apagar, reiniciar, suspender o hibernar.
2. Elige **cuándo**:
   - un botón rápido (15 min, 30 min, 1 h, 2 h, 4 h, 8 h),
   - uno de tus **4 presets**,
   - un tiempo **personalizado** (hasta 12 horas),
   - o una **hora exacta** (hoy o mañana).
3. Durante la cuenta regresiva puedes **sumar o restar 5 minutos**, sumar 15, o **cancelar**.
4. El programa avisa a los **5 minutos** y al **minuto** final.
5. Al llegar a cero hay un **aviso final de 30 segundos** donde puedes **posponer 5 minutos** o **cancelar** antes de que se ejecute la acción.

Si cierras la ventana con un temporizador en marcha, el programa te pregunta antes: al salir, el temporizador se cancela y el PC no se toca.

## Modo DEBUG

Actívalo para probar sin riesgo: simula todo y **nunca toca el PC**. Siempre arranca desactivado.

## Línea de comandos

Sin argumentos se abre el menú o la ventana. Con un tiempo, un preset o `--repetir`, programa de inmediato.

```
powercue.bat 45                       apagar en 45 minutos
powercue.bat 23:30                    apagar a las 23:30
powercue.bat 1h30 --accion suspender  suspender en 1 h 30 min
powercue.bat --preset 2 --debug       probar el preset 2 sin apagar
powercue.bat --ayuda                  todas las opciones
```

Formatos de tiempo: `45`, `45m`, `2h`, `1h30` (duración, de 1 minuto a 12 horas) y `23:30` (hora exacta).

En la versión gráfica de PowerShell las opciones se escriben así: `-Accion`, `-Preset`, `-Repetir`, `-ModoDebug`, `-Segundos`, `-Ayuda`. Por ejemplo: `PowerCue.bat 1h30 -Accion suspender`.

## Tus datos

Los presets y la última acción se guardan en:

- Windows: `%APPDATA%\PowerCue\`
- Linux: `~/.config/PowerCue/`

Para desinstalar en Windows, borra la carpeta del programa y esa carpeta.

## Preguntas frecuentes

**«Suspender» hiberna mi equipo.** En Windows, si la hibernación está activada, «suspender» puede terminar hibernando.

**«Hibernar» da error.** La hibernación puede estar desactivada. Actívala con `powercfg /hibernate on` en una consola de administrador.

**La ventana se ve algo borrosa.** La versión de PowerShell no ajusta el escalado en pantallas de alta resolución.

**El horario de verano.** En `powercue.bat`, un cambio de horario durante la cuenta la desplaza una hora, porque usa solo el reloj. Las otras versiones no tienen este problema.

## Más información

- Notas de desarrollo y limitaciones: `docs/NOTAS-DE-DESARROLLO.md`
- Autor original: Patomoi