¡Claro! Aquí tienes el archivo `guia_git.md` completo, en formato Markdown puro, listo para copiar, pegar y guardar.

---

```markdown
# GUÍA RÁPIDA DE GIT

echo "# prueba" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/maomauro/prueba.git
git push -u origin main


git remote add origin https://github.com/maomauro/prueba.git
git branch -M main
git push -u origin main

## 🔧 CONFIGURACIÓN INICIAL
(Solo la primera vez que usas Git en tu computadora)

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu.correo@email.com"
```

---

## 📁 CLONAR UN REPOSITORIO (Descargar un proyecto existente)

```bash
# Clona un repositorio desde GitHub (HTTPS)
git clone https://github.com/usuario/nombre-repositorio.git

# Clona un repositorio desde GitHub (SSH)
git clone git@github.com:usuario/nombre-repositorio.git

# Clona un repositorio en una carpeta específica
git clone https://github.com/usuario/nombre-repositorio.git nombre-carpeta
```

---

## 📂 INICIALIZAR UN REPOSITORIO (Crear uno nuevo desde cero)

```bash
# Crear una carpeta para el proyecto
mkdir mi-proyecto
cd mi-proyecto

# Inicializar Git en la carpeta actual
git init

# Conectar el repositorio local a un remoto en GitHub
git remote add origin https://github.com/usuario/nombre-repositorio.git
```

---

## 📝 COMANDOS BÁSICOS DEL DÍA A DÍA

### Ver el estado de los archivos
```bash
git status
```

### Agregar archivos al área de preparación (staging)
```bash
# Agregar un archivo específico
git add nombre-archivo.php

# Agregar todos los archivos modificados
git add .
```

### Crear un commit (guardar cambios localmente)
```bash
git commit -m "Descripción clara del cambio"
```

### Ver el historial de commits
```bash
git log --oneline
git log --oneline --graph
```

---

## ☁️ TRABAJAR CON REPOSITORIOS REMOTOS (GitHub)

### Subir cambios al repositorio remoto
```bash
# Primera vez que subes el repositorio
git push -u origin main

# Subir cambios después del primer push
git push origin main
```

### Descargar cambios del repositorio remoto
```bash
# Descargar cambios y fusionarlos con tu rama actual
git pull origin main

# Solo descargar cambios (sin fusionar)
git fetch origin
```

### Ver repositorios remotos configurados
```bash
git remote -v
```

---

## 🌿 TRABAJAR CON RAMAS

### Crear una nueva rama
```bash
git branch nombre-rama
```

### Cambiar a otra rama
```bash
git checkout nombre-rama
```

### Crear y cambiar a una nueva rama en un solo comando
```bash
git checkout -b nombre-rama
```

### Ver todas las ramas (local y remotas)
```bash
git branch -a
```

### Fusionar una rama con la rama actual
```bash
git merge nombre-rama
```

### Eliminar una rama (local)
```bash
git branch -d nombre-rama
```

---

## ⚠️ COMANDOS ÚTILES PARA SITUACIONES COMUNES

### Descartar cambios en un archivo (sin haber hecho commit)
```bash
git checkout -- nombre-archivo.php
```

### Deshacer un commit (manteniendo los cambios en staging)
```bash
git reset --soft HEAD~1
```

### Deshacer un commit (eliminando los cambios)
```bash
git reset --hard HEAD~1
```

### Ver qué archivos están sin rastrear
```bash
git status -u
```

### Guardar cambios temporalmente (stash)
```bash
# Guardar cambios sin hacer commit
git stash

# Recuperar el último stash
git stash pop

# Ver lista de stashes
git stash list
```

---

## 🔄 FLUJO DE TRABAJO RECOMENDADO PARA LA PRUEBA

1. **Clona o inicializa el repositorio.**
2. **Crea una rama** para tu desarrollo: `git checkout -b desarrollo`.
3. **Desarrolla tu solución** (usa `git add .` y `git commit -m "..."` frecuentemente).
4. **Sube tu rama a GitHub**: `git push origin desarrollo`.
5. **Al finalizar**, fusiona tu rama con `main`: `git checkout main` → `git merge desarrollo` → `git push origin main`.

---

## 📌 NOTAS ADICIONALES

- **Cada commit es un punto de guardado** en tu trabajo. Haz commits frecuentes y con mensajes descriptivos.
- **Usa `.gitignore`** para excluir archivos que no deban subirse (ej. `vendor/`, `node_modules/`, `.env`).
- **Si usas GitHub Copilot o IA**, verifica que los archivos generados no contengan secretos (contraseñas, claves API) antes de hacer commit.
```

---

¿Necesitas que agregue algún otro comando o sección? 😊