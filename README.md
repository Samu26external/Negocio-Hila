# Mi Negocio – instalación y uso

App web simple para anotar ventas y compras y ver la ganancia. Funciona sin internet y los datos quedan **solo en el celular**.

## 1. Publicar en GitHub Pages (una sola vez)

1. En GitHub: **New repository** → nombre `mi-negocio` → **Public** → Create.
2. **Add file → Upload files** → subí los 5 archivos: `index.html`, `sw.js`, `manifest.json`, `icon-192.png`, `icon-512.png` → Commit.
3. **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main` / `(root)` → Save.
4. En 1–2 minutos queda en: `https://TU-USUARIO.github.io/mi-negocio/`

> El repositorio público solo contiene el código. Las ventas de tu mamá **no** se suben a GitHub: quedan en su celular.

## 2. Instalar en el celular de tu mamá (Android + Chrome)

1. Abrí el link en **Chrome** (con internet, solo esta vez).
2. Menú ⋮ → **Agregar a pantalla de inicio** / **Instalar app**.
3. Aparece el ícono verde "Mi Negocio". Desde ahí abre sin internet.
4. Primera vez: entrá a **⚙️ Ajustes → Productos → Cambiar** y cargá cuántos tiene hoy en casa de cada producto.

## 3. Cómo funciona

| Botón | Qué hace |
|---|---|
| 🛒 Vendí | Elige producto y cantidad, le muestra cuánto cobrar. Resta del stock. |
| 📦 Compré mercadería | Cantidad, precio por unidad y dónde compró. Suma al stock y recalcula el costo promedio. |
| 💰 ¿Cuánto gané? | Hoy / semana (desde el lunes) / mes: vendido, ganancia, plata para reponer, stock y lo más vendido. |
| 💾 Guardar copia | Archivo `.txt` con todos los datos, para mandar por WhatsApp. Avisa si pasan 7 días sin copia. |
| 📊 Enviar Excel | Archivo `.csv` con todas las ventas y compras, para mandarte por WhatsApp. |
| Deshacer | Aparece 9 segundos después de cada carga. |

**Ganancia** = (precio de venta − costo promedio en ese momento) × cantidad. Si compra el mismo producto a distintos precios, el costo se promedia según el stock.

## 4. El archivo para Excel (`ventas-mi-negocio-AAAA-MM-DD.csv`)

Una fila por movimiento, separada por `;` (Excel en español lo abre en columnas directo):

`Tipo; Fecha; Hora; Producto; Cantidad; Precio unitario; Total; Costo unitario; Ganancia; Lugar de compra`

- Tipo = `Venta` o `Compra`. Para compras, *Precio unitario* = lo que pagó.
- Ideal para una tabla dinámica (por Tipo, Producto, mes o Lugar de compra).
- Si tu Excel está en inglés: **Datos → Desde texto/CSV** → delimitador *punto y coma*.
- En Python: `pd.read_csv(archivo, sep=';', encoding='utf-8-sig')`.

## 5. Recuperar datos (celular nuevo o borrado)

Instalar la app → **⚙️ Ajustes → 📂 Recuperar una copia** → elegir el último `.txt` (de WhatsApp: guardarlo primero en el celular). Reemplaza todo lo que haya.

## 6. Riesgos y validaciones

- **Si se borran los datos de Chrome o se desinstala la app, se pierde lo que no tenga copia.** Por eso existe el aviso semanal.
- El archivo de copia no tiene contraseñas, pero sí ventas y montos: compartilo solo con chats de confianza.
- Si WhatsApp no aparece al compartir, el archivo se guarda en **Descargas** y se puede adjuntar desde ahí.
- Probado en Chrome (simulación de Android). Conviene hacer una venta y una copia de prueba en el celular real antes de dárselo.

## 7. Actualizar la app

Editá `index.html`, subilo de nuevo y en `sw.js` cambiá `mi-negocio-v1` → `mi-negocio-v2`. El celular toma la nueva versión al abrirla una o dos veces con internet. Los datos no se tocan.
