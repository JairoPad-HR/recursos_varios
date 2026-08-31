# Cómo ligar un commit a un issue en GitHub

Vincular un *commit* a un *issue* en GitHub facilita la trazabilidad de los cambios y permite automatizar el flujo de trabajo (por ejemplo, cerrando de forma automática los *issues* resueltos cuando el código llega a la rama principal).

---

## 1. Palabras clave para cerrar issues automáticamente

GitHub reconoce ciertas palabras clave (*keywords*) precedidas o seguidas de la referencia al número del *issue* (ej. `#10`). Si el *commit* se fusiona (*merge*) en la rama predeterminada de la plantilla/repositorio (normalmente `main` o `master`), el *issue* se cerrará de forma automática.

### Palabras clave aceptadas (Español e Inglés)
* **Fixes / Fix / Fixed**
* **Closes / Close / Closed**
* **Resolves / Resolve / Resolved**

*Nota: Las palabras clave no son sensibles a mayúsculas ni minúsculas (`fixes`, `Fixes` o `FIXES` funcionarán por igual).*

---

## 2. Convención de commits y mensajes personalizados

### ¿Puedo agregar un mensaje personalizado aparte de las palabras clave?
**¡Sí, absolutamente!** De hecho, es la **buena práctica recomendada** en control de versiones. La palabra clave con el número de *issue* no necesita ser todo el mensaje del *commit*. Puedes incluirla al principio, al final o dentro de una estructura estandarizada como **Conventional Commits**.

### Estructura recomendada (Conventional Commits)
Una estructura profesional común sigue el formato:
`<tipo>(<alcance opcional>): <descripción personalizada> (<palabra_clave> #ID)`

#### Ejemplos de commits personalizados:

1. **Mensaje descriptivo estándar:**
   ```bash
   git commit -m "Corregido el error de validación en el formulario de registro. Fixes #10"
   ```

2. **Mensaje utilizando Conventional Commits:**
   ```bash
   git commit -m "fix(auth): corregir fallo al procesar tokens expiratarios (closes #10)"
   ```

3. **Mensaje con título y cuerpo detallado (Commit multilìnea):**
   ```bash
   git commit -m "feat(api): agregar endpoint de exportación a PDF" -m "Se implementó el soporte para WeasyPrint en el backend de reportes. Resolves #25"
   ```

---

## 3. Ejemplos prácticos de uso

### Ligar y cerrar un solo issue
```bash
git commit -m "fix: ajustar estilos del menú lateral. Fixes #10"
```

### Ligar y cerrar múltiples issues a la vez
Puedes usar la palabra clave para cada *issue* o concatenar varios números:
```bash
git commit -m "refactor: optimizar consultas SQL. Closes #10, closes #12, fixes #15"
```

### Vincular un issue SIN cerrarlo automáticamente
Si solo estás trabajando en un avance y **no quieres que se cierre** el *issue* todavía, simplemente menciona el número del *issue* con `#` sin usar ninguna palabra clave de cierre:
```bash
git commit -m "wip(ui): avance parcial en el rediseño del dashboard. Ref #10"
```

---

## 4. Consideraciones y Reglas Importantes

1. **Rama de destino:** El cierre automático **solo ocurre cuando el commit se fusiona en la rama predeterminada** del repositorio (por lo general `main` o `master`).
2. **Pull Requests (PR):** Si trabajas en una rama secundaria (ej. `feature/login`), el *issue* mostrará la referencia al *commit*, pero se mantendrá abierto hasta que la PR sea aprobada y fusionada (*merged*) a la rama principal. También puedes incluir la palabra clave en la descripción del Pull Request.
3. **Múltiples repositorios:** Si el *issue* pertenece a otro repositorio de la misma organización o usuario, especifica el repositorio completo:
   ```bash
   git commit -m "fix: corregir inconsistencia de datos. Fixes usuario/repositorio#10"
   ```
4. **Símbolo de referencia:** Asegúrate siempre de colocar el símbolo `#` antes del número del *issue*.
