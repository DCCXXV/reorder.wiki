## Stack
### _Frontend_
- HTML5, CSS3, Javascript (documentación muy buena en [MDN Web Docs](https://developer.mozilla.org/es/))
- [Thymeleaf](https://www.thymeleaf.org) (Motor de _templating_ recomendado por Spring para hacer html dinámico, [Guía de 5 minutos](https://www.thymeleaf.org/doc/articles/standarddialect5minutes.html)
- _Theming_ con [daisy UI](https://daisyui.com/) (Libreria de componentes css)
- [HTMX](https://htmx.org) (Ajax y websockets desde html)

### _Backend_
- Java Spring Boot con Maven (descargar [Maven](https://dlcdn.apache.org/maven/maven-3/3.9.9/binaries/apache-maven-3.9.9-bin.zip) y java (jdk21) si no tienen)
- Base de datos: H2 para desarrollo y testing (va en memoria, no hay que hacer nada extra para que funcione) y PostgreSQL para producción.

## Herramientas
### _Desarrollo_
- Editor: cualquiera ([VSCode](https://code.visualstudio.com/) recomendado, [intelliJ IDEA](https://www.jetbrains.com/idea/) si quieren mejor debug pero es más pesado)
    - Si usan VSCode instalar las siguientes extensiones(Extension Pack for Java, Spring Boot Extension Pack, Lombok, Prettier, Live share (no creo que usemos esta pero no esta mal para programar varios a la vez, recordar commitear con coautores si haceis esto))
- Control de versiones: Instalar [GitHub Desktop](https://desktop.github.com/download/) (obligatorio, facilitara mucho el control de ramas)
- [DBeaver](https://dbeaver.io/download/) (Opcional, lo recomiendo interactuar con la Base de Datos, aunque en principio no debería de hacer falta)

### _Testing_
- Pruebas de unidad con [JUnit 5](https://junit.org/junit5/) + [Mockito](https://site.mockito.org/)
- Pruebas de integración con Spring Test + [Karate](https://karatelabs.github.io/karate/) + [TestContainers](https://testcontainers.com/)
- Pruebas de sistema y aceptación manuales

### _Documentación_
- Pruebas de sistema y aceptación utilizando Google Docs, en la carpeta compartida por todos los integrantes del equipo ubicada en Google Drive.
- Tablero KanBan y Product Backlog en Notion.

### _Integración Continua (CI)_
Se utilizará GitHub Actions

### _Deployment_
- Desplegaremos la página usando [Railway](https://railway.com)