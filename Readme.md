# ☁️ CloudStock · Inventario en la Nube

Proyecto de la **Unidad I** de *Computación en la Nube* (Santo Tomás).
Aplicación web de inventario con datos compartidos en la nube: lo que se crea en un dispositivo aparece en tiempo real en cualquier otro.

- **URL pública:** https://maxixdjejeelcrak0-crypto.github.io/cloudstock/
- **Repositorio:** https://github.com/maxixdjejeelcrak0-crypto/cloudstock
- **Integrantes:** maximiliano munoz

## Funcionalidades

- Crear, listar, editar y eliminar productos (CRUD).
- Filtros por nombre, categoría y estado de stock (normal / bajo / sin stock).
- Botones **+ / −** de stock mediante **transacción** (nunca queda negativo).
- Resumen: productos, unidades, valor del inventario, productos con stock bajo.
- Sincronización en tiempo real entre dispositivos.
- Login con Google: los visitantes ven el inventario (solo lectura); solo cuentas autorizadas modifican.
- Validación de formularios y manejo de errores de red / permisos.

## Estructura del repositorio

| Archivo | Contenido |
|---|---|
| `index.html` | Portada con login de Google y aplicación CloudStock (CRUD, filtros, stock, sincronización) en un solo archivo |
| `firestore.rules` | Reglas de seguridad de Firestore |
| `README.md` | Documentación del proyecto |

## Arquitectura

```
Navegador ──HTTPS──▶ GitHub Pages        (hosting: entrega index.html, solo archivos estáticos)
    │
    ├────────────────▶ Firebase Auth      (identidad: login con Google)
    └────────────────▶ Cloud Firestore    (datos: colección "productos" + reglas de seguridad)
```

| Componente | Servicio | Responsabilidad |
|---|---|---|
| Hosting | GitHub Pages | Entregar el HTML/JS. No guarda datos. |
| Datos | Cloud Firestore | Guardar y compartir los productos. |
| Identidad | Firebase Authentication | Saber quién es el usuario. |
| Seguridad | `firestore.rules` | Decidir quién puede leer/escribir y qué datos son válidos. |
| Código | Git + GitHub | Historial y trazabilidad. |

### ¿Qué cambió respecto a `localStorage`?

| | localStorage | Firestore (nube) |
|---|---|---|
| Dónde vive el dato | En el navegador de **un** dispositivo | En servidores del proveedor |
| Otro dispositivo | No lo ve | Lo ve, en tiempo real |
| Si se borra el navegador | Se pierde | Persiste |
| Control de acceso | Ninguno | Reglas + autenticación |
| Escrituras simultáneas | No aplica | Transacciones |

## Modelo de datos

Colección `productos` — el ID del documento lo genera Firestore (estable e inmutable).

| Campo | Tipo | Regla |
|---|---|---|
| `nombre` | string | 2–60 caracteres, único (validado en cliente) |
| `categoria` | string | Abarrotes, Bebidas, Lácteos, Aseo, Otros |
| `precio` | int | ≥ 0 (CLP) |
| `stock` | int | ≥ 0 |
| `creadoEn` | timestamp | del servidor, no modificable |
| `actualizadoEn` | timestamp | del servidor |

## Seguridad

- **No hay secretos en el repositorio.** El objeto `firebaseConfig` es un identificador público del proyecto (no una contraseña); está diseñado para ir en el navegador. La protección real son las **reglas de Firestore** ([`firestore.rules`](firestore.rules)).
- Lectura pública; **escritura solo para correos autorizados** y solo si los datos cumplen tipos y rangos (validación en el servidor, no solo en el navegador).
- Todo lo que no sea la colección `productos` está denegado.
- Dominios autorizados en Firebase Auth: `localhost`, dominios de Firebase y el dominio de GitHub Pages.

### Pruebas de seguridad realizadas

| # | Prueba | Resultado esperado | Evidencia |
|---|---|---|---|
| 1 | Visitante sin sesión intenta crear (consola / Rules Playground) | `permission-denied` | _captura_ |
| 2 | Usuario con Google **no** autorizado intenta crear | `permission-denied` | _captura_ |
| 3 | Usuario autorizado crea producto válido | Permitido | _captura_ |
| 4 | Usuario autorizado intenta `stock = -1` | Rechazado | _captura_ |
| 5 | Usuario autorizado intenta `precio = "abc"` | Rechazado | _captura_ |
| 6 | Crear un producto en el celular y verlo en el PC | Aparece sin recargar | _captura_ |

## Ejecutar en local

Los módulos ES y el login con Google requieren `http://`, no `file://`:

```bash
git clone <URL-del-repo>
cd cloudstock
python -m http.server 8000
# abrir http://localhost:8000  (portada) → "Ingresar al Dashboard"
```

Para usar **tu propio** proyecto Firebase:

1. Crear proyecto en https://console.firebase.google.com
2. Activar **Firestore Database** y **Authentication → Google**.
3. Authentication → Configuración → **Dominios autorizados**: agregar `localhost` y tu `usuario.github.io`.
4. Copiar el `firebaseConfig` de la app web en `index.html`.
5. Firestore → **Reglas**: pegar el contenido de `firestore.rules` (con los correos autorizados) y **Publicar**.

## Publicación

GitHub → *Settings → Pages → Deploy from a branch → `main` / `/ (root)`*.
Ciclo: editar → commit → push → Pages despliega → verificar la URL.

## Limitaciones conocidas

- La unicidad del nombre se valida en el navegador; dos usuarios simultáneos podrían crear el mismo nombre.
- Si la red cae, Firestore deja la escritura en cola; la app avisa tras 8 s, pero la operación podría aplicarse al recuperar la conexión.
- Lectura pública: cualquier persona con la URL puede ver el inventario.

## Historial de trabajo

Ver pestaña **Commits** del repositorio. Convención de mensajes: `Agrega ...`, `Corrige ...`, `Documenta ...`.
