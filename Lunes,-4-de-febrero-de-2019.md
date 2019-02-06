Está es la primera reunión del equipo de desarrollo con la que iniciamos el proyecto que se nos plantea. Un chat descentralizado utilizando SOLID.
En esta reunión estamos presentes:
- Enol García González
- Andres Casillas García
- Tomás Argüelles Di Renzo
Los temas a tratar son:
1. Puesta en común de la información que los miembros del equipo han buscado e investigado en las últimas semanas
2. Elección de los lenguajes, frameworks y demás tecnologías que se van a emplear
3. Comenzar a elaborar la documentación que se nos pide

# Puesta en común de la información
En [esta dirección](https://github.com/solid), se puede consultar casi toda la información relacionada con SOLID. Solid defiende la web descentralizada a través de lo que se conoce como datos enlazados. Esto significa que cada persona tiene en su propiedad sus datos personales, y nadie mas puede tenerlos; el resto de personas que accedan a su información publica o compartida lo harán a través de un dato enlazado, un enlace que indica dónde se encuentran los datos.
Los datos de cada usuario se encuentran almacenados en su POD personal, al que se accede mediante WebID. Sin embargo, investigando en este campo, no es necesario complicarse para acceder. Inrupt, la start-up que gestiona SOLID nos ofrece dos librerias con las que podemos autentificar al usuario y hacer escrituras y lecturas en su POD; estas dos librerías son Solid Auth Client y rdflib.
Hay dos proyectos más en GitHub que nos pueden ayudar a tomar ideas y a guiarnos sobre cómo desarrollar la app:
- [Solid Inbox](https://github.com/solid/solid-inbox)
- [Solid Zagel](https://github.com/solid/solid-zagel)
Los mensajes se tienen que comunicar cifrados para garantizar la seguridad. Nos planteamos un cifrado hibrido entre cifrado asimetrico y simétrico, pero se debe discutir en próximas reuniones. La idea que reside es cifrar los mensajes con una clave simetrica y enviar esa clave, junto con el enlace del mensaje, todo cifrado con clave asimétrica al destinatario.

# Elección de las tecnologías a emplear
El repositorio al que se nos dio acceso esta inicialiazdo con un proyecto base que usa Spring Boot. Sin embargo, a la luz de las librerías y ejemplos que encontramos en internet, creemos que la mejor opción es programar en TypeScript usando el framework Angular. Así podremos aprovechar gran parte de código del que se nos ofrece en internet, y encontrar soporte de una comunidad mayor de usuarios que usan Angular y JavaScript para desarrollar con SOLID.

# Documentación
Uno de los requisitos del desarrollo es documentarlo usando la plantilla [arc42](https://arc42.org/) en formato [AsciiDoc](http://asciidoc.org/). Dejo las descargas de las plantillas en [inglés](https://github.com/arc42/arc42-template/raw/master/dist/arc42-template-EN-withhelp-asciidoc.zip) y en [español](https://github.com/arc42/arc42-template/raw/master/dist/arc42-template-ES-withhelp-asciidoc.zip), con ayuda en la documentación.
Los apartados que debe tratar esta documentación son:
1. Introducción y Metas
2. Restricciones de la Arquitectura
3. Alcance y Contexto del Sistema
4. Estrategia de solución
5. Vista de Bloques
6. Vista de Ejecución
7. Vista de Despliegue
8. Conceptos Transversales (Cross-cutting)
9. Decisiones de Diseño
10. Requerimientos de Calidad
11. Riesgos y deuda técnica
12. Glosario
Hasta que el diseño esté más claro, vamos a empezar la documentación desarrollando los puntos 1, 2 y 3. La introducción la escribirá Tomás; las restricciones, Enol; y el alcance, Andrés.