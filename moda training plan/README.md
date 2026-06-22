# moda training plan

Colección de 30 imágenes de moda inspiradas en referencias de **UNIQLO** y **TELFAR**.

## Etapas
1. **Research con subagentes**
   - Subagente 1: analizó el lenguaje visual de UNIQLO.
   - Subagente 2: analizó el lenguaje visual de TELFAR.
   - Subagente 3: investigó opciones gratis/sin registro para generación online.
2. **Dirección creativa**
   - Mezcla de minimalismo utilitario, ropa comercial premium, street-luxury unisex, capas limpias, pantalones anchos, tops compactos y bolsos estructurados.
3. **Generación**
   - 19 imágenes con la generación integrada de Hermes.
   - 10 imágenes con Pollinations.ai.
   - 1 imagen con Hugging Face Space `black-forest-labs/FLUX.1-schnell`.
4. **Organización**
   - Todas las imágenes quedaron en esta carpeta con `manifest.csv` para rastrear la fuente.

## Folder structure
- `hermes/` → 19 imágenes
- `pollinations/` → 10 imágenes
- `huggingface-flux/` → 1 imagen
- `manifest.csv` → lista de archivos y fuente
- `prompts.json` → prompts base usados para la colección

## Visual direction
- Neutros: blanco, marfil, beige, gris piedra, negro, navy.
- Acentos: rojo, oliva, rosa pálido.
- Siluetas: boxy, wide-leg, layered, cropped utility, street-tailored.
- Styling: editorial limpio, bolsos estructurados, casting unisex/diverso.

## Notes
- Se hizo spot-check visual de ejemplos de cada fuente para confirmar que la salida parece editorial de moda plausible.
