1. ¿Para qué sirve el comando git init?¿Qué carpeta oculta se crea automáticamente para rastrear los cambios?.
Git Init sirve para iniciar un repositorio en local.
2. ¿Qué comando has usado para confirmar que tu identidad es la correcta antes de empezar?
git config --global user.name
git config --global user.email

1. ¿Por qué es importante el uso de .gitignore en proyectos profesionales?
Para poder crear archivos y que el control de versiones ignore los archivos que contengan lo configurado en el .gitignore

2. Si un archivo está "preparado" (staged), ¿en qué área de Git se encuentra y cuál es el comando para ver esta diferencia antes de confirmar?.
Se encuentra en el area de preparación, a la espera de un commit.
git status

1. ¿Qué ocurre con los archivos de tu carpeta local cuando saltas de una rama a otra?
Que desaparecen hasta que vuelvas a su rama o aparecera cuando fusiones ramas. 

2. ¿Cuál es la principal ventaja de trabajar con ramas independientes en lugar de hacer todo en la rama main?.
Que puedes hacer pruebas sin que lo que hagas afecte a la rama main.

1. Al clonar un repositorio, ¿qué nombre recibe por defecto el servidor remoto en nuestra configuración local?.
Recibe el nombre de origin

2. ¿Qué comando usarías para ver la URL del servidor remoto que acabas de configurar?
git remote -v

1. ¿Qué comandos has utilizado para comprobar si el repositorio local está actualizado?
git status

2. ¿Cuál es la diferencia fundamental entre ejecutar un git fetch y git pull según lo que acabas de experimentar?.
Un git fetch verifica los cambios, mientras que git pull envia lo que hay en el repo de github al local.

Indica los tres comandos que más te ha costado entender y explica por qué.
git fetch, porque al usarlo no parecia realizar nada hasta que me di cuenta que si.
git merge, porque me generaba muchos conflictos al principio hasta que supe el error y dejo de haber conflictos.
git remote porque me fallaba mucho al mandar las cosas al repo de github para iniciarlo.