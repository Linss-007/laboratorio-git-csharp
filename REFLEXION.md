# Reflexion del laboratorio
1. Commit normal vs. Amend
Un commit normal agrega un nuevo registro al historial. git commit --amend reemplaza y modifica el último commit hecho (para corregir mensajes o agregar archivos olvidados).

2. ¿Cuándo ocurrió el Fast-Forward?
En la Parte 5 (feature/perfil). Ocurrió porque main no tuvo commits nuevos mientras la rama existía, permitiendo a Git mover el puntero linealmente.

3. Uso de --no-ff
Fuerza la creación de un merge commit explícito para dejar registro visual en el historial (git log --graph) de que existió una rama separada, aun si era posible hacer un avance rápido.

4. Significado de un conflicto
Ocurre cuando Git encuentra cambios distintos en las mismas líneas de un archivo entre dos ramas y no puede decidir automáticamente qué versión conservar.

5. Resolución del conflicto en config.txt
Se editó config.txt a mano, borrando las marcas de conflicto (<<<<<<<, =======, >>>>>>>) y dejando puerto=3000. Luego se guardó con git add config.txt y se finalizó con git commit --no-edit.

6. Mayor dificultad
La Parte 7 (conflictos), por la necesidad de interpretar los marcadores de Git, editar el archivo correctamente sin dejar marcas sintácticas y completar el flujo del merge a mano.