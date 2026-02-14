# v-letter-arial

Guía rápida para subir este (y otros) proyectos a GitHub usando Git.

## 1. Proyecto nuevo (esta carpeta)

Ya tienes este proyecto configurado, pero para recordar los pasos básicos:

```bash
cd "C:\Users\Playmaker\Desktop\v_letter arial"

# Inicializar git (solo la primera vez)
git init

# Ver estado (opcional)
git status

# Añadir todos los archivos al commit
git add .

# Crear el primer commit
git commit -m "Primer commit"

# Asegurar que la rama se llama main
git branch -M main

# Conectar al remoto de GitHub (solo una vez)
git remote add origin https://github.com/Playmaker4339/v-letter-arial.git

# Subir la rama main al remoto
git push -u origin main
```

## 2. Subir cambios posteriores (día a día)

Cada vez que hagas cambios en el proyecto:

```bash
cd "C:\Users\Playmaker\Desktop\v_letter arial"

# Ver qué ha cambiado
git status

# Añadir cambios (todos o archivos específicos)
git add .

# Crear un commit con una descripción
git commit -m "Describe aquí tus cambios"

# Subir al repositorio de GitHub
git push
```

## 3. Si clonas este repo en otro PC

```bash
# Clonar el repositorio
git clone https://github.com/Playmaker4339/v-letter-arial.git

cd v-letter-arial

# Editas archivos, luego:
git status

git add .

git commit -m "Descripción de los cambios"

git push
```

Con esto tienes una referencia rápida de los comandos más usados en tu flujo actual.