# GESTOR DE NOTAS

- crear carpeta
- crear repocitorio en GitHub

#iniciar repo en git
- git init local

# cambiar nombre de branch
- git branch -M main

# crear archivo readme.md

# hacer priomer commit

## agregar staging area
- git add .

## confirmar cambios
- git commit -m "mensaje con estar de conventional commit"

# vincular repo local con repo remoto
- git remote add origin <url repo github>

# puiblicar rama main
- git push -u origin main

# inicializar git flow en repo remoto
- git-flow init #(dejar main para produccion y develop para desarrollo del resto dejar por defecto)

# comenzar con una tarea
- git-flow feature start <nombre de la tarea>

    #modo manual
    - git checkout develop
    - git checkout -b feature/<nombre de la tarea>

    - git checkout develop
    - git branch -d feature/<nombre de la tarea>
    - git checkoutb feature/<nombre de la tarea>

## aqui se puede trabajar en la tarea haciendo los commits necesaarios

# finalizar tarea
- git-flow feature finish <nombre de la tarea>

    #modo manual
    - git checkout develop
    - git merge feature/<nombre de la tarea>
    - git branch -D feature/<nombre de la tarea>





