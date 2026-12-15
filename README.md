# Las Cositas de Viktor — Puertas en Stock & A Medida (LM Palencia)

Aplicación web profesional single-file (`index.html`, sin dependencias externas obligatorias, 100% funcional offline/local) diseñada para asesores de venta de **Leroy Merlin Compact Palencia**.

## Funcionalidades principales

1. **Paso 1 — Hueco y Medidas**:
   - Carga de foto de obra o foto demo generada en canvas.
   - Calibrador interactivo SVG en **Modo A (Referencia)** con presets (`Enchufe 8,5 cm`, `Puerta actual 72,5 cm`, `Puerta actual 82,5 cm`, `Rodapié 10 cm`) y **Modo B (Hueco de puerta)** arrastrable.
   - Cálculo automático de la medida de hoja recomendada (`62,5 / 72,5 / 82,5 / 92,5 cm`) e indicador de si encaja en **Stock** o requiere **A Medida**.

2. **Paso 2 — Tipo y Modelo**:
   - **Puertas en Stock**: 11 series reales de Leroy Merlin España (*Basic Mallorca*, *Artens Line Lucerna*, *New Sahara*, *Tokyo*, *Artens Luz 4V*, *Loft Industrial*, *Granero*, *Corredera Empotrada*, *Plegable PVC*, *SegurPlus Blindada*, *Fortress Acorazada*) con filtros por categoría y selectores de medidas/tabique/apertura.
   - **Puertas A Medida**: Hoja simple (`50–120 cm`) o doble hoja (`120–200 cm`), alto (`180–250 cm`), tabique (`7–30 cm`), galce extensible/fijo, tapetas (`7/9 cm`, `Recta/Biselada`), acabados RAL personalizado, vidrios y extras técnicos (35 dB, cierre magnético, bisagras ocultas 3D).

3. **Paso 3 — Configurador y Visor Interactivo**:
   - **Vista 3D Interactiva** (rotación con ratón/táctil, ángulos rápidos y apertura/cierre de hoja en vivo).
   - **Alzado Técnico 2D** con cotas exactas de hoja, tapetas y hueco mínimo de obra.
   - **Sobre Foto** con control de opacidad sobre el hueco calibrado.
   - Pestañas de **Acabados y Apertura**, **Herrajes y Kits** y **Servicios LM** (medición descontable, instalación oficial, retirada, transporte gratis > 600 € y cálculo legal de **IVA reducido 10%** con regla del 40% en materiales).

4. **Paso 4 — Presupuesto y Lista de Compra**:
   - Desglose por partidas con SKUs y enlaces directos a `leroymerlin.es`.
   - Exportación a **Portapapeles**, **CSV (UTF-8 BOM, separador `;`)**, **Impresión A4** y **PDF nativo**.

5. **Modales y Persistencia en `localStorage`**:
   - **Clientes RGPD** (`viktor_puertas_rgpd_clients_v1` y bloqueo PIN `viktor_puertas_rgpd_pin_v1`).
   - **Ofertas / Campañas** (`viktor_puertas_offers_v1`).
   - **Proveedores A Medida Palencia y CyL** (`viktor_puertas_suppliers_v1`), precargado con *Puertas JEYMA*, *Puertas Pelayo*, *Expopuertas Palencia*, *Hijos de Ángel Diéguez* y *Red Hogami · Leroy Merlin Compact Palencia*.

## Uso local

Abre `/home/antigravity/puertas-de-viktor/index.html` directamente en cualquier navegador moderno.
