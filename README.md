# NovaStore - Catálogo

Catálogo web estático (un solo archivo `index.html`) con carrito y pedido por WhatsApp.

## Enlace público (para compartir por WhatsApp)
1. En GitHub: **Settings → Pages**
2. En **Build and deployment**: *Deploy from a branch* → `main` / `/ (root)` → **Save**
3. Enlace: `https://gersone469-sys.github.io/catalogomejorado/`

## Modo administrador
Abre el enlace con `?editar=1`:
`https://gersone469-sys.github.io/catalogomejorado/?editar=1`

Permite: agregar/editar/eliminar productos, subir fotos (se comprimen automáticamente), cambiar nombre/WhatsApp/ubicación.

## Sincronización en la nube (Firebase) — para que los cambios se vean en todos los dispositivos
Por defecto (sin configurar) el catálogo guarda en `localStorage` del navegador, así que los cambios solo se ven en ese dispositivo.

Para sincronizar en tiempo real entre celular/PC y el enlace público:

1. Crea un proyecto gratis en https://console.firebase.google.com/
2. En el proyecto: **Compilación → Realtime Database → Crear base de datos** (modo de prueba para empezar).
3. En **Configuración del proyecto (engranaje) → Tus apps → Web (</>)** copia el `firebaseConfig`.
4. Abre `index.html` y pega tus valores en el bloque `const firebaseConfig = { ... }` (al inicio del script).
5. Sube el `index.html` actualizado a GitHub.

Cuando Firebase esté configurado:
- Al guardar en `?editar=1` desde cualquier dispositivo, los cambios se guardan en la nube.
- Cualquier persona con el enlace público verá los cambios en tiempo real (sin volver a subir el HTML).

### Reglas (Realtime Database)
Para pruebas rápidas (público):
```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```
> Nota: con esto cualquiera que conozca la URL de la base puede escribir. Para más seguridad, configura Firebase Authentication y restringe la escritura.

## Notas
- Las imágenes se comprimen automáticamente en el navegador antes de guardarse.
- Si la base de datos está vacía, la primera carga sube automáticamente los productos actuales como datos iniciales.
