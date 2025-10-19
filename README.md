# Página de Confirmación de Registro

Una página web elegante y moderna para confirmar el registro de usuarios en aplicaciones móviles con autenticación de Supabase.

## 📋 Descripción

Esta página web sirve como punto de confirmación para usuarios que se registran en la aplicación móvil **Sistema de Almacenes**. Proporciona una experiencia visual atractiva y profesional después de que el usuario confirma su email a través del enlace enviado por Supabase.

## ✨ Características

- 🎨 **Diseño moderno** con gradientes y animaciones suaves
- 📱 **Completamente responsivo** para dispositivos móviles y desktop
- ✅ **Confirmación visual** con iconos animados y efectos
- 🔄 **Auto-cierre automático** opcional después de 10 segundos
- 🌐 **Detección de dispositivos** móviles para instrucciones específicas
- 🎯 **Optimizado para Supabase** como página de redirección

## 📁 Estructura de archivos

```
almacenes_registro_confirmacion/
├── index.html          # Página principal de confirmación
├── styles.css          # Estilos CSS separados
└── README.md           # Este archivo
```

## 🚀 Uso

1. Sube los archivos `index.html` y `styles.css` a tu servidor web
2. Configura la URL de confirmación en Supabase apuntando a tu dominio
3. Los usuarios serán redirigidos automáticamente después de confirmar su email

## 🔧 Configuración en Supabase

En tu proyecto de Supabase, configura la URL de confirmación como:
```
https://tudominio.com/confirmacion/
```

## 🎨 Personalización

Puedes personalizar fácilmente:
- Colores en `styles.css` (variables de gradiente)
- Texto de confirmación en `index.html`
- Tiempo de auto-cierre en el JavaScript
- Información de la aplicación

## 📱 Compatibilidad

- ✅ Navegadores modernos (Chrome, Firefox, Safari, Edge)
- ✅ Dispositivos móviles (iOS, Android)
- ✅ Tablets y desktop
- ✅ Modo oscuro compatible