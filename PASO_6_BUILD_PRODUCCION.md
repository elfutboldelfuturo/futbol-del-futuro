# Paso 6: Build de Producción

## 🎯 Objetivo
Crear un build de producción de tu aplicación para Android (y opcionalmente iOS) usando EAS Build.

---

## 📋 Pre-requisitos

### 1. Verificar EAS CLI

Primero, necesitas verificar si EAS CLI está instalado. Si tienes problemas con PowerShell, sigue estos pasos:

#### Opción A: Habilitar ejecución de scripts en PowerShell (Recomendado)

1. Abre PowerShell como **Administrador**
2. Ejecuta este comando:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```
3. Presiona `Y` cuando te pregunte
4. Cierra y vuelve a abrir PowerShell

#### Opción B: Usar Command Prompt (CMD) en lugar de PowerShell

Si prefieres no cambiar la política de PowerShell, puedes usar CMD:
1. Abre **Command Prompt** (no PowerShell)
2. Navega a tu proyecto:
```cmd
cd "C:\Users\juanp\futbol-del-futuro - copia (2)"
```
3. Ejecuta los comandos de EAS desde ahí

### 2. Instalar EAS CLI (si no está instalado)

```bash
npm install -g eas-cli
```

### 3. Iniciar sesión en EAS

```bash
eas login
```

Esto te pedirá:
- Tu email de Expo
- Tu contraseña

Si no tienes cuenta, puedes crearla en: https://expo.dev

---

## 🏗️ Crear Build de Producción

### Para Android (AAB - App Bundle)

El AAB es el formato requerido por Google Play Store.

```bash
eas build --platform android --profile production
```

**¿Qué pasará?**
1. EAS te preguntará si quieres crear credenciales automáticamente → Responde `Y`
2. El build se procesará en los servidores de Expo (puede tomar 15-30 minutos)
3. Recibirás un enlace para descargar el AAB cuando esté listo

### Para Android (APK - Alternativa)

Si prefieres un APK para testing o distribución directa:

```bash
eas build --platform android --profile preview
```

**Diferencia:**
- **AAB (production)**: Formato para Google Play Store
- **APK (preview)**: Formato para instalación directa en dispositivos

### Para iOS (si aplica)

```bash
eas build --platform ios --profile production
```

**Nota:** Para iOS necesitarás:
- Cuenta de desarrollador de Apple ($99/año)
- Certificados y perfiles de aprovisionamiento

---

## 📱 Opciones de Build

### Build Local (más rápido, pero requiere configuración)

Si tienes Android Studio configurado, puedes hacer builds locales:

```bash
eas build --platform android --profile production --local
```

**Ventajas:**
- Más rápido
- No consume créditos de EAS

**Desventajas:**
- Requiere Android Studio y SDK configurado
- Más complejo de configurar

### Build en la Nube (Recomendado)

```bash
eas build --platform android --profile production
```

**Ventajas:**
- No requiere configuración local
- Funciona en cualquier máquina
- Maneja credenciales automáticamente

**Desventajas:**
- Puede tomar más tiempo
- Requiere cuenta de Expo (gratis para builds básicos)

---

## 🔍 Verificar Estado del Build

Mientras el build está en proceso, puedes:

1. **Ver el progreso en la terminal**
2. **Abrir el enlace que te proporciona EAS** en el navegador
3. **Ir a:** https://expo.dev/accounts/[tu-usuario]/projects/futbol-del-futuro/builds

---

## 📥 Descargar el Build

Una vez completado el build:

1. **Desde la terminal:** EAS te dará un enlace directo
2. **Desde el dashboard:** Ve a https://expo.dev y descarga el build
3. **Para AAB:** Descarga el archivo `.aab`
4. **Para APK:** Descarga el archivo `.apk`

---

## ✅ Verificaciones Post-Build

Antes de publicar, verifica:

- [ ] El archivo se descargó correctamente
- [ ] El tamaño del archivo es razonable (no debería ser extremadamente grande)
- [ ] Si es APK, puedes instalarlo en un dispositivo de prueba
- [ ] La versión en `app.json` es correcta

---

## 🔄 Actualizar Versión para Próximos Builds

Cuando quieras crear una nueva versión:

1. **Actualiza `app.json`:**
```json
{
  "expo": {
    "version": "1.0.1",  // Incrementa la versión
    "android": {
      "versionCode": 2  // Incrementa el código de versión
    }
  }
}
```

2. **Crea un nuevo build:**
```bash
eas build --platform android --profile production
```

---

## 🐛 Solución de Problemas Comunes

### Error: "EAS CLI not found"
```bash
npm install -g eas-cli
```

### Error: "Not logged in"
```bash
eas login
```

### Error: "Execution policy"
Ver sección "Pre-requisitos" arriba para solucionar PowerShell.

### Error: "No credentials found"
EAS te preguntará si quieres crear credenciales automáticamente. Responde `Y`.

### Build falla
1. Revisa los logs en el dashboard de Expo
2. Verifica que `app.json` esté correctamente configurado
3. Asegúrate de que todas las dependencias estén instaladas (`npm install`)

---

## 📊 Comandos Útiles

```bash
# Ver builds anteriores
eas build:list

# Ver detalles de un build específico
eas build:view [BUILD_ID]

# Cancelar un build en progreso
eas build:cancel [BUILD_ID]

# Ver configuración actual
eas build:configure
```

---

## 🚀 Próximo Paso

Una vez que tengas el build:
- **Paso 7:** Publicación en Google Play Store

---

## 📝 Notas Importantes

1. **Primera vez:** El primer build puede tardar más (20-30 minutos)
2. **Builds subsecuentes:** Suelen ser más rápidos (10-15 minutos)
3. **Cuenta gratuita:** Expo ofrece builds gratuitos, pero con límites
4. **AAB vs APK:** 
   - Usa AAB para Google Play Store
   - Usa APK para testing o distribución directa

---

## 💡 Tips

- **Haz un build de preview primero** para probar antes del build de producción
- **Guarda el enlace del build** para referencia futura
- **Verifica el tamaño del build** (debería ser razonable, no gigante)
- **Prueba el APK en un dispositivo** antes de subir el AAB a la store


