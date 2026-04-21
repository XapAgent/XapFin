# XapFin — Cómo usar

## Apertura local (recomendado)

Para que el Service Worker funcione, abre el archivo desde un servidor local:

### Opción A: Python (sin instalación extra)
```bash
cd /ruta/a/esta/carpeta
python3 -m http.server 8080
```
Luego abre: http://localhost:8080/index.html

### Opción B: VS Code
Instala la extensión "Live Server" y haz clic en "Go Live".

### Opción C: Doble clic
Abre `index.html` directamente desde el explorador de archivos.
(El Service Worker no funcionará, pero la app sí).

## Primera vez
- Requiere conexión a internet para cargar Tailwind, Chart.js y Font Awesome.
- Tras la primera carga, el Service Worker guarda todo en caché → funciona offline.

## Atajos de teclado
| Atajo | Acción |
|-------|--------|
| `Ctrl+E` | Exportar copia de seguridad JSON |
| `Ctrl+1` | Dashboard |
| `Ctrl+2` | Activos |
| `Ctrl+3` | Inversiones |
| `Ctrl+4` | Pasivos |
| `Ctrl+5` | Seguros |
| `Ctrl+6` | Nóminas |
| `Ctrl+7` | Cuentas |
| `Ctrl+8` | Movimientos |
| `Ctrl+9` | Categorías |
| `Esc` | Cerrar modal |

## Privacidad
- Todos los datos se guardan en **IndexedDB** local (en tu navegador).
- No se envía nada a ningún servidor.
- Usa "Exportar copia de seguridad" para hacer backup de tus datos.
