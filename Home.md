

Nombre: Diana Karina Jasso Monge	
Matrícula: Al02825194 
Nombre del curso: Computación en Java 
Nombre del profesor: Prof. Lorenza Illanes Diaz Rivera 


REPOSITORIO COMPUTACION EN JAVA EVIDENCIA FINAL DIANA KARINA JASSO MONGE

INSTALACION

Instalar JDK 8 en su versión más reciente. Crear una cuenta en GitHub como usuario normal o estudiante (https://education.github.com/) con tu cuenta de correo. Instalar GitHub para Escritorio o Git en línea de comando. Instalar un IDE de acuerdo a los mencionados (Eclipse, NetBeans, IntelliJIDEA). Crear un repositorio en GitHub con tu cuenta bajo el nombre de fbcmd4j

REQUERIMIENTOS

Archivo README.md con los siguientes elementos: Instalación Uso Créditos Licencia o Archivo .gitignore para ignorar los archivos .class, .swp y los archivos de proyecto de tu IDE seleccionado. Crear un branch llamado develop donde se registrarán todos los cambios en tu código. Configurar el IDE instalado para manejar tu repositorio en GitHub.


DIAGRAMA

SE ENCUENTRA EN ISSUES DEL PROYECTO.



USO

En la linea de comando de la terminal de su equipo, ejecute el comando fbcm4j , el cual mostrara las siguientes opciones:

Obtener NewsFeed Obtener Wall Publicar estado en el Wall Publicar link en el Wall Terminar el programa Usted simplemente selecciona la opción que desea ejecutar.

CREDITOS

Ingeniero Jose Manuel Lopez Lujan

Ingeniera Lorenza Illanes Diaz Rivera

Desarrollado por Diana Karina Jasso Monge

LICENCIA

Este proyecto se apega al esquema de licenciamiento expuesto en el documento licencia de MIT

Acerca de

fbcmd4j es un cliente de Facebook en línea de comando desarrollado por Diana Karina Jasso Monge.

Utiliza la librería Facebook4J para realizar la conexión con el API de Facebook y Apache Log4j 2 para crear logs sobre los eventos de la aplicación.

PROYECTO CLASES

org.fbcmd4j.Main Clase principal la cual muestra el menú para la interacción con el usuario.

VARIABLES 
• Logger logger Instancia de la clase de Log4j2.
• String CONFIG_DIR Nombre de la carpeta de configuración. 
• String CONFIG_FILE Nombre del archivo de configuración.

METODOS • void main(String[] args) Método principal que se encarga de la interacción con el usuario. • void askToSaveFile(String fileName, ResponseList posts, Scanner scan) Método que pregunta al usuario si desea guardar los posts obtenidos así como la cantidad a guardar.

org.fbcmd4j.utils.Utils Clase encargada de llevar a cabo la conexión con el API de Facebook.

VARIABLES 
• Logger logger Instancia de la clase de Log4j2.

METODOS 
• Properties loadConfigFile(String folderName, String fileName Método que carga o inicializa las propiedades del archivo fbcmd4j.properties. • void configTokens(String folderName, String fileName, Properties props, Scanner scanner) Método encargado de obtener el 'acces_token' para permitir la conexión con Facebook.
 • void saveProperties(String folderName, String fileName, Properties props) Genera el archivo de configuración.
 • Facebook configFacebook(Properties props) Método que se encarga de inicializar la conexión con Facebook utilizando las propiedades dentro del archivo de configuración.
 • void printPost(Post p) Imprime la información de un Post.
 • void postStatus(String msg, Facebook fb) Publica un estado por parte del usuario en Facebook. • void postLink(String link, Facebook fb) Publica un link por parte del usuario en Facebook.
 • String savePostsToFile(String fileName, List posts) Guarda la información de los Posts dentro de un archivo de texto.

CLONAR REPOSITORIO A GITHUB

IMPORTAR 1.Dar clic en File Import *****Existing Projects into Workspace. 2.Seleccionar la carpeta donde se clonó el archivo

CONFIGURACION

Dentro del archivo fbcmd4j.properties se puede modificar la configuración de la conexión al API de Facebook oauth.appId Id de la aplicación, generado por Facebook. oauth.appSecret Clave secreta de la aplicación, generado por Facebook. oauth.permissions Permisos que necesita la aplicación para acceder a cierta información de Facebook. oauth.accessToken Token de acceso del usuario.

EXPORTAR ARCHIVO CREAR ARCHIVO. JAR EJECUTAR ARCHIVO

*Abrir la carpeta bin. *Abrir la terminal (utilizar privilegios de administrador en Windows). *Navegar a la carpeta fbcmd4j/bin donde se encuentra el archivo fbcmd4j.jar. *Ejecutar el comando java -jar fbcmd4j.jar.



Wiki con los repositorios solicitados https://github.com/kjasso/fbcmd4j-final/wiki
