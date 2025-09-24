
# Kick-off Flutter – Montaje de Proyectos Existentes

Este proyecto está pensado como **guía práctica para alumnos** que comienzan con Flutter y necesitan aprender a clonar proyectos existentes desde GitHub y ejecutarlos correctamente.

---

## 🚀 Pasos para usar este proyecto en Chrome

### 1. Clonar el repositorio
Elige una carpeta de trabajo sin espacios ni acentos y clona:

```bash
git clone https://github.com/CarlosBasulto/Kick-off-Flutter-Montaje-de-Proyectos-Existentes.git
cd Kick-off-Flutter-Montaje-de-Proyectos-Existentes
```

### 2. Instalar dependencias
```bash
flutter pub get
```

### 3. Generar carpetas de plataforma (si faltan)
```bash
flutter create .
```

### 4. Ver dispositivos disponibles
```bash
flutter devices
```
Debería aparecer `Chrome (web)` en la lista.

### 5. Ejecutar en Chrome
```bash
flutter run -d chrome
```
Si Chrome da problemas de renderizado:
```bash
flutter run -d chrome --web-renderer html
```

---

## ✅ Checklist rápido

1. Clonar el repo.  
2. `flutter pub get`  
3. `flutter create .`  
4. `flutter run -d chrome`  

---

## 📌 Anexo: Problemas comunes con proyectos obsoletos

Cuando se clonan proyectos antiguos de Flutter, pueden aparecer errores. Aquí están los más frecuentes:

### 1. Dependencias incompatibles (`pubspec.yaml`)
```
Because <paquete> requires SDK version ^2.x.x and your Dart SDK is 3.x.x, version solving failed.
```
**Solución:** actualizar el bloque `environment` en `pubspec.yaml`:
```yaml
environment:
  sdk: ">=3.0.0 <4.0.0"
```

---

### 2. Tipografías antiguas de Material 2
Errores como:
```
The getter 'headline4' isn't defined for the class 'TextTheme'.
```
**Causa:** cambio a Material 3 en Flutter.  

**Equivalencias comunes:**

| Antiguo (Material 2) | Nuevo (Material 3) |
|-----------------------|--------------------|
| headline1             | displayLarge       |
| headline2             | displayMedium      |
| headline3             | displaySmall       |
| headline4             | headlineMedium     |
| headline5             | headlineSmall      |
| headline6             | titleLarge         |
| subtitle1             | titleMedium        |
| subtitle2             | titleSmall         |
| bodyText1             | bodyLarge          |
| bodyText2             | bodyMedium         |
| caption               | bodySmall          |
| button                | labelLarge         |
| overline              | labelSmall         |

**Solución:** sustituir los estilos antiguos por los equivalentes modernos.

---

### 3. Advertencias en `index.html` (apps web)
Ejemplo de advertencia:
```
Local variable for "serviceWorkerVersion" is deprecated.
```
**Solución:** no afectan a la ejecución. Se corrigen actualizando la plantilla web, pero pueden ignorarse en clase.

---

### 4. Falta de carpetas de plataforma (`android/`, `ios/`, etc.)
**Problema:** el proyecto no tiene soporte para ciertas plataformas.  
**Solución:** ejecutar:
```bash
flutter create .
```

---

### 5. Repositorios demasiado grandes
**Problema:** proyectos que pesan cientos de MB.  
**Causa:** incluyen carpetas que no deberían versionarse (`build/`, `.gradle/`, etc.).  
**Solución:**  
- Usar clonación ligera:  
  ```bash
  git clone --depth 1 <url_repo>
  ```
- Revisar `.gitignore` para evitar subir ficheros innecesarios.

---

👉 Conclusión: para evitar estos problemas en clase, es mejor trabajar con repositorios mínimos y actualizados, como este, que aseguran compatibilidad con Flutter 3.x y evitan errores de versiones obsoletas.
