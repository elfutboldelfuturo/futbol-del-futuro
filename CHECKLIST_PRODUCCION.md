# Checklist para Lanzamiento de Producción

## ✅ Paso 1: Configuración Básica - COMPLETADO
- [x] app.json actualizado con configuración de producción
- [x] Nombre de la app configurado
- [x] Bundle identifiers configurados (iOS y Android)
- [x] Versionado configurado
- [x] Permisos de Android agregados
- [x] Plugins configurados

## ✅ Paso 2: Icono de la Aplicación - COMPLETADO
- [x] Icono configurado: LOGO NEGRO.png
- [x] Splash screen configurado: LOGO NEGRO.png
- [x] Adaptive icon configurado: LOGO NEGRO.png
- [ ] Verificar que LOGO NEGRO.png sea 1024x1024 píxeles (recomendado)
- [ ] Probar que el icono se vea bien en tamaños pequeños (recomendado)

## 🔄 Paso 3: Instalación de EAS CLI - PREPARADO
- [x] Archivo eas.json creado
- [ ] Instalar EAS CLI globalmente (ejecutar manualmente)
- [ ] Iniciar sesión en EAS (ejecutar manualmente)
- [ ] Verificar configuración (ejecutar manualmente)

## ✅ Paso 4: Variables de Entorno - COMPLETADO
- [x] Verificar que las URLs de producción estén correctas
- [x] Asegurar que no haya credenciales hardcodeadas
- [x] Revisar variables en app.json
- [x] Sistema de logging creado (opcional)

## ⏳ Paso 5: Limpieza de Código (Opcional)
- [ ] Eliminar console.log innecesarios (opcional, no crítico)
- [ ] Verificar que no haya código de debug
- [ ] Revisar comentarios temporales

## 🔄 Paso 5: Testing y Verificación - EN PROGRESO
- [x] Guía de testing completa creada
- [x] Checklist de testing creado
- [ ] Probar en dispositivo Android físico
- [ ] Probar en dispositivo iOS físico (si aplica)
- [ ] Verificar todas las funcionalidades principales
- [ ] Probar autenticación
- [ ] Verificar carga de imágenes y videos
- [ ] Verificar navegación y cambio de roles
- [ ] Probar subir/editar/eliminar contenido

## 🔄 Paso 6: Build de Producción - EN PROGRESO
- [x] Guía de build creada
- [x] Error de build identificado y corregido
- [x] app.json corregido (eliminado expo-router, router en extra, newArchEnabled, react-native-video)
- [ ] EAS CLI instalado y configurado
- [ ] Iniciado sesión en EAS
- [ ] Build para Android (AAB) creado exitosamente
- [ ] Build descargado y verificado
- [ ] Build para iOS (si aplica)

## ⏳ Paso 7: Publicación
- [ ] Crear cuenta de desarrollador (Google Play / App Store)
- [ ] Preparar descripción de la app
- [ ] Preparar screenshots
- [ ] Preparar política de privacidad
- [ ] Subir build a la store
- [ ] Enviar para revisión

