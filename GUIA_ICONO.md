# Guía: Preparación del Icono de la Aplicación

## Paso 2: Verificar y Preparar la Imagen del Icono

### Requisitos del Icono para Producción:

#### **Icono Principal (iOS y Android):**
- **Tamaño recomendado:** 1024x1024 píxeles
- **Formato:** PNG (preferible) o JPG
- **Fondo:** 
  - Para iOS: Puede ser transparente o sólido
  - Para Android: Se recomienda fondo sólido o transparente
- **Contenido:** 
  - Sin texto pequeño (no se leerá en tamaños pequeños)
  - Diseño simple y reconocible
  - Centrado en la imagen

#### **Adaptive Icon (Android):**
- **Tamaño:** 1024x1024 píxeles
- **Formato:** PNG
- **Zona segura:** El contenido importante debe estar en el centro (512x512 píxeles)
- **Fondo:** Puede ser transparente o sólido

### Imágenes Disponibles en tu Proyecto:

1. **Logo.jpg** - Actualmente configurado como icono principal
2. **adaptive-icon.png** - Ya existe, ideal para Android
3. **logo1.png, logo2.png** - Alternativas disponibles
4. **Flogo.png, Flogo1.png** - Logos de la aplicación

### Verificación de tu Imagen Actual:

**Para verificar si tu Logo.jpg es adecuado:**

1. Abre la imagen `assets/Logo.jpg` en un editor de imágenes
2. Verifica:
   - ¿Tiene 1024x1024 píxeles? (o al menos es cuadrada)
   - ¿Se ve bien cuando la reduces a 48x48 píxeles?
   - ¿El diseño es claro y reconocible?
   - ¿Tiene un fondo adecuado?

### Recomendaciones:

1. **Si Logo.jpg es adecuado:**
   - Mantener la configuración actual
   - Asegurarse de que sea cuadrada (1024x1024)

2. **Si necesitas mejorar el icono:**
   - Usa un editor como GIMP, Photoshop, o Canva
   - Crea una imagen 1024x1024 píxeles
   - Exporta como PNG para mejor calidad
   - Guarda como `icon.png` en la carpeta `assets/`

3. **Para Android Adaptive Icon:**
   - Si ya tienes `adaptive-icon.png`, verifica que sea 1024x1024
   - Si no, puedes usar la misma imagen del icono principal

### Próximos Pasos:

Una vez que tengas la imagen lista:
- Actualizaremos el `app.json` si es necesario
- Verificaremos que todas las rutas de imágenes sean correctas
- Procederemos al Paso 3: Instalación de EAS CLI


