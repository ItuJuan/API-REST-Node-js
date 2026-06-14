Mi primera API REST

Este proyecto lo desarrollé para la asignatura de Programación Backen del Instituto IPG. Es una API básica para gestionar libros, desarrollada siguiendo el tutorial de Midudev (https://youtu.be/BImKbdy-ubM?si=GrzHlRmVAS9wyqUt). Me sirve como base de estudio para entender cómo funciona el backend, el protocolo HTTP, las rutas y la persistencia de datos en archivos locales.
Las pruebas con Postman las reemplacé por la herramienta REQUESTS.HTTP
Para luego subirlo a github.
Primero verificar si contaba con los paquetes de frame y entorno utilizando la terminal (node npm)
Luego los paquetes que iba a utilizar para desarrollar pero no para que funcionara la API
En ese punto anterior ejeucté gitignore
Realicé las configuraciones y los distintos enrutamientos necesarios para cada acción dentro de la API Rest
Por últiimo lo probé como antes lo mencioné y lo sibí a mi repositorio.

---
Dificultades

La primera parte de configuración del entorno no tuve problema, pero luego al aplicar CRUD tuve que solicitar ayuda a la IA para resolver cuestiones que resultarron ser que el servidor se congelaba, por distintos motivos, el principal era cuando usaba la terminal, lo que se resolvió utilizando el comando que me sugirió la IA Bash
kill -9 $(lsof -t -i:3000)




