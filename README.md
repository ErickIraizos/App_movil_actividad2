# 📱 App Móvil - Actividad 2: Ionic con Pestañas

## 🎯 **Descripción del Proyecto**
Esta es una aplicación móvil desarrollada con **Ionic Framework** y **React** que demuestra la funcionalidad básica de pestañas (TAB). La aplicación incluye tres pestañas principales con navegación completa y está configurada para funcionar tanto en navegador web como en dispositivos móviles.

## ✨ **Características Principales**
- 🏠 **3 Pestañas Funcionales**: Tab1, Tab2, Tab3
- 📱 **Navegación por Pestañas**: Barra inferior con iconos
- 🔄 **React Router**: Navegación automática entre páginas
- 🎨 **UI Nativa**: Componentes Ionic con diseño responsive
- 📱 **Capacitor**: Soporte para dispositivos móviles (Android/iOS)

## 🛠️ **Tecnologías Utilizadas**
- **Ionic Framework** - UI nativa para aplicaciones móviles
- **React** - Biblioteca de JavaScript para interfaces
- **TypeScript** - Superset de JavaScript con tipado estático
- **Vite** - Herramienta de construcción rápida
- **Capacitor** - Runtime nativo para dispositivos móviles
- **Ionicons** - Iconos vectoriales para la interfaz

## 📋 **Requisitos Previos**
- Node.js (versión 16 o superior)
- npm (incluido con Node.js)
- Navegador web moderno
- Android Studio (para desarrollo móvil)

## 🚀 **Instalación y Ejecución**

### **1. Clonar el repositorio**
```bash
git clone https://github.com/ErickIraizos/App_movil_actividad2.git
cd App_movil_actividad2/miAppIonic
```

### **2. Instalar dependencias**
```bash
npm install
```

### **3. Ejecutar en navegador**
```bash
npm run dev
```
La aplicación se abrirá en `http://localhost:5173`

### **4. Construir para producción**
```bash
npm run build
```

## 📱 **Desarrollo Móvil**

### **Android**
```bash
# Construir y sincronizar
npm run cap:build

# Abrir en Android Studio
npm run cap:android

# Generar APK
cd android
.\gradlew.bat assembleDebug
```

### **iOS (macOS requerido)**
```bash
# Construir y sincronizar
npm run cap:build

# Abrir en Xcode
npm run cap:ios
```

## 📁 **Estructura del Proyecto**
```
miAppIonic/
├── src/
│   ├── pages/          # Páginas de las pestañas
│   │   ├── Tab1.tsx    # Primera pestaña
│   │   ├── Tab2.tsx    # Segunda pestaña
│   │   └── Tab3.tsx    # Tercera pestaña
│   ├── components/     # Componentes reutilizables
│   ├── theme/         # Estilos y temas
│   └── App.tsx        # Componente principal
├── android/            # Proyecto nativo Android
├── ios/               # Proyecto nativo iOS
├── public/            # Archivos estáticos
├── dist/              # Build de producción
└── package.json       # Dependencias y scripts
```

## 🎯 **Funcionalidades Implementadas**
- ✅ Navegación entre pestañas
- ✅ Interfaz de usuario nativa de Ionic
- ✅ Componentes reutilizables
- ✅ Estructura modular y organizada
- ✅ Soporte para dispositivos móviles
- ✅ Generación de APK para Android

## 📚 **Scripts Disponibles**
- `npm run dev` - Servidor de desarrollo
- `npm run build` - Construcción para producción
- `npm run cap:sync` - Sincronizar con plataformas móviles
- `npm run cap:build` - Construir y sincronizar para móviles
- `npm run cap:android` - Abrir proyecto en Android Studio
- `npm run cap:ios` - Abrir proyecto en Xcode

## 🔧 **Solución de Problemas**

### **Error de dependencias**
```bash
npm install --force
```

### **Problemas de sincronización**
```bash
npx cap sync
```

### **Limpiar y reconstruir**
```bash
rm -rf dist/
npm run build
npx cap sync
```

## 📱 **Generación de APK**
Para generar un APK instalable en tu dispositivo Android:

1. **Construir la aplicación:**
   ```bash
   npm run build
   ```

2. **Sincronizar con Android:**
   ```bash
   npx cap sync android
   ```

3. **Generar APK:**
   ```bash
   cd android
   .\gradlew.bat assembleDebug
   ```

4. **El APK se encontrará en:**
   ```
   android/app/build/outputs/apk/debug/app-debug.apk
   ```

## 🤝 **Contribución**
1. Fork del proyecto
2. Crear rama para nueva funcionalidad (`git checkout -b feature/AmazingFeature`)
3. Commit de cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abrir Pull Request

## 📄 **Licencia**
Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 👨‍💻 **Autor**
**Erick Iraizos** - [GitHub](https://github.com/ErickIraizos)

## 🙏 **Agradecimientos**
- Ionic Framework por el excelente framework móvil
- React por la biblioteca de UI
- Capacitor por el runtime nativo

---

**⭐ ¡No olvides darle una estrella al repositorio si te gustó el proyecto!**
