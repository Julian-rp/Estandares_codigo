#  Guía de Estándares de Codificación - Proyecto Travel Safely

## 1. Reglas de nombres

- **Variables y funciones**: camelCase
  - ✅ `usuarioActivo`, `registrarRuta()`
  - ❌ `Usuario_activo`, `Registrar_ruta`

- **Clases y componentes**: PascalCase
  - ✅ `Conductor`, `ViajeFinalizado`
  - ❌ `claseconductor`, `viaje_finalizado`

- **Constantes**: MAYÚSCULAS_SEPARADAS
  - ✅ `MAX_VIAJES`, `API_URL`

- **Archivos**: kebab-case
  - ✅ `gestionar-rutas.js`, `login-page.jsx`
  - ❌ `GestiónRutas.js`, `LoginPage.jsx`

---

## 2. Comentarios y documentación interna

- Comentarios explicativos antes de funciones o bloques clave:

```js
// Verifica si el conductor tiene una ruta asignada
function verificarRutaAsignada() {
  ...
}

v
