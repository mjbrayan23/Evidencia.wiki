Pasos para configurar, ejecutar el programa, y crear un JAR ejecutable desde el código almacenado en el repositorio.

### Configuración

Instrucciones para configurar la aplicación en un entorno local.

### Ejecución del programa

Para ejecutar el programa, sigue estos pasos:
1. Abre la terminal o línea de comandos.
2. Navega hasta la carpeta del proyecto.
3. Ejecuta el comando: `java -jar untitled-1.0-SNAPSHOT.jar`.

### Crear un JAR ejecutable

Si deseas crear un archivo JAR ejecutable a partir del código fuente de tu repositorio en IntelliJ IDEA, sigue los siguientes pasos:

### 1. Configuración inicial de Maven
Antes de comenzar, asegúrate de tener un proyecto correctamente configurado con Maven. Esto implica tener un archivo pom.xml en la raíz de tu proyecto.

### 2. Configura la clase principal
Abre tu archivo pom.xml.

Asegúrate de que el plugin maven-jar-plugin esté configurado con tu clase principal. Esta es la clase que tiene el método public static void main(String[] args).

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-jar-plugin</artifactId>
            <version>3.2.0</version>
            <configuration>
                <archive>
                    <manifest>
                        <mainClass>tupackage.tuClasePrincipal</mainClass>
                    </manifest>
                </archive>
            </configuration>
        </plugin>
    </plugins>
</build>

### 3. Compilación y empaquetado
En la interfaz de IntelliJ IDEA, localiza y haz clic derecho en tu archivo pom.xml, que se encuentra en la vista de Project (usualmente en el lado izquierdo de la pantalla).
Selecciona Maven > Reload Project.
Una vez recargado, haz clic derecho nuevamente en pom.xml.
Ve a Maven > Lifecycle > clean. Esto limpiará cualquier compilación anterior.
A continuación, selecciona Maven > Lifecycle > package. Esto empaquetará tu proyecto en un archivo JAR.

### 4. Localización del archivo JAR
Después de empaquetar tu aplicación, encontrarás el archivo JAR en el directorio target de tu proyecto. Busca un archivo con un nombre parecido a nombreDelProyecto-version.jar (ej., miapp-1.0-SNAPSHOT.jar).

### 5. Ejecución del archivo JAR
Para ejecutar tu archivo JAR:

Abre una terminal o línea de comandos.

Dirígete al directorio donde está tu archivo JAR.

Utiliza el siguiente comando para ejecutarlo:
java -jar nombreDelProyecto-version.jar
