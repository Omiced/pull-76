# 🔀 Guía para crear un Pull Request en GitHub

## 🎯 Objetivo

Aprender a subir cambios a GitHub utilizando ramas (*branches*) y Pull Requests, evitando modificar directamente la rama `main`.

## 📌 ¿Qué es un Pull Request?

Un **Pull Request (PR)** es una solicitud para integrar los cambios realizados en una rama hacia otra rama del repositorio.

Permite que otros colaboradores revisen el código, realicen comentarios y aprueben los cambios antes de integrarlos.

---

## 1. Actualizar el repositorio local

Antes de comenzar, asegúrate de tener la última versión del proyecto.

```bash
git switch main
git pull origin main
```

## 2. Crear una nueva rama

Crea una rama para trabajar en tu funcionalidad o actividad.

```bash
git switch -c feature/nombre-de-tu-funcionalidad
```

Ejemplos de nombres de ramas:

- `feature/login`
- `feature/register-user`
- `fix/navbar-error`
- `docs/update-readme`

**Importante:** No trabajes directamente sobre `main`.

## 3. Realizar tus cambios

Ahora puedes modificar, agregar o eliminar archivos de acuerdo con la tarea asignada.

Cuando termines, revisa los archivos modificados:

```bash
git status
```

## 4. Agregar los cambios (Stage)

Agrega los archivos que deseas incluir en tu próximo commit.

Para agregar todos los cambios:

```bash
git add .
```

Si deseas agregar un archivo específico:

```bash
git add nombre-del-archivo
```

## 5. Crear un commit

Guarda tus cambios mediante un commit con un mensaje claro y descriptivo.

```bash
git commit -m "feat: add login functionality"
```

Ejemplos de mensajes:

- `feat: add user registration`
- `fix: correct login validation`
- `docs: update project documentation`
- `style: improve navbar layout`

## 6. Subir tu rama a GitHub

Envía tu rama al repositorio remoto:

```bash
git push -u origin feature/nombre-de-tu-funcionalidad
```

Ejemplo:

```bash
git push -u origin feature/login
```

## 7. Crear el Pull Request

Una vez que hayas subido tu rama:

1. Entra al repositorio en GitHub.
2. Busca la opción **Compare & pull request**. También puedes ir a la pestaña **Pull requests**.
3. Haz clic en **New pull request**.
4. Configura las ramas:
   - **Base:** `main` (rama donde quieres integrar los cambios).
   - **Compare:** tu rama de trabajo.
5. Escribe un título descriptivo.
6. Agrega una descripción explicando qué cambios realizaste.
7. Haz clic en **Create pull request**.

### Ejemplo de descripción

**Título:** Add login functionality

**Descripción:**

- Added login form.
- Implemented input validation.
- Updated login styles.

## 8. Esperar la revisión

Una vez creado el Pull Request:

1. Espera a que un colaborador o instructor revise tus cambios.
2. Si recibes comentarios, realiza las correcciones necesarias en tu rama.
3. Guarda los cambios con un nuevo commit.
4. Sube nuevamente los cambios:

```bash
git add .
git commit -m "fix: address pull request feedback"
git push
```

Los nuevos cambios aparecerán automáticamente en el mismo Pull Request.

## 9. Integrar los cambios (Merge)

Cuando tu Pull Request haya sido aprobado, el responsable del repositorio podrá integrar los cambios a `main` mediante el botón **Merge pull request**.

¡Listo! Tus cambios ahora forman parte de la rama principal.

---

## 🧠 Resumen de comandos

| Acción | Comando |
|---|---|
| Cambiar a main | `git switch main` |
| Actualizar main | `git pull origin main` |
| Crear rama | `git switch -c nombre-rama` |
| Revisar cambios | `git status` |
| Agregar cambios | `git add .` |
| Crear commit | `git commit -m "mensaje"` |
| Subir rama | `git push -u origin nombre-rama` |
| Cambiar de rama | `git switch nombre-rama` |

## ⚠️ Buenas prácticas

- No realices commits directamente en `main`.
- Utiliza una rama por funcionalidad o tarea.
- Escribe mensajes de commit claros y descriptivos.
- Revisa tus cambios antes de subirlos.
- Describe claramente el propósito de tu Pull Request.
- No incluyas archivos innecesarios, contraseñas o información sensible.
- Atiende los comentarios de revisión antes de solicitar nuevamente la aprobación.

## 📚 Flujo de trabajo

```text
main
  |
  |-- Crear nueva rama
  |
  v
feature/mi-funcionalidad
  |
  |-- Modificar archivos
  |-- git add .
  |-- git commit
  |-- git push
  |
  v
Pull Request
  |
  |-- Code Review
  |-- Correcciones (si son necesarias)
  |
  v
Merge
  |
  v
main actualizado
```

**¡Recuerda!** Un buen Pull Request no solamente contiene código que funciona, también debe ser fácil de entender, revisar y mantener.
