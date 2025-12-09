# Paso 3: Instalación y Configuración de EAS CLI

## 🔧 Instalación de EAS CLI

### Opción 1: Instalar globalmente (Recomendado)

**Abre PowerShell como Administrador** y ejecuta:

```powershell
npm install -g eas-cli
```

**Si tienes problemas con la política de ejecución**, primero ejecuta:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Luego intenta instalar EAS CLI nuevamente.

### Opción 2: Usar npx (sin instalación global)

Si prefieres no instalar globalmente, puedes usar:

```powershell
npx eas-cli --version
```

## 🔐 Paso 1: Iniciar Sesión en EAS

Una vez instalado EAS CLI, inicia sesión con tu cuenta de Expo:

```powershell
eas login
```

**Nota:** Si no tienes cuenta de Expo, puedes crearla en: https://expo.dev/signup

## ⚙️ Paso 2: Configurar EAS Build

Ejecuta el siguiente comando para configurar EAS Build en tu proyecto:

```powershell
eas build:configure
```

Esto creará un archivo `eas.json` en la raíz de tu proyecto con la configuración de builds.

## 📋 Paso 3: Verificar la Configuración

Después de configurar, verifica que todo esté correcto:

```powershell
eas build:configure --check
```

## 📝 Configuración Manual (Alternativa)

Si prefieres crear el archivo `eas.json` manualmente, aquí está la configuración recomendada:

```json
{
  "cli": {
    "version": ">= 5.2.0"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal",
      "android": {
        "buildType": "apk"
      }
    },
    "production": {
      "android": {
        "buildType": "app-bundle"
      }
    }
  },
  "submit": {
    "production": {}
  }
}
```

## ✅ Verificación

Para verificar que EAS CLI está instalado correctamente:

```powershell
eas --version
```

Deberías ver algo como: `eas-cli/x.x.x`

## 🚀 Próximos Pasos

Una vez completado el Paso 3:
- ✅ EAS CLI instalado
- ✅ Sesión iniciada en EAS
- ✅ EAS Build configurado
- ✅ Archivo `eas.json` creado

**Siguiente paso:** Paso 4 - Verificar Variables de Entorno y Limpieza de Código


