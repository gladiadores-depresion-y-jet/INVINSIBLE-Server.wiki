Welcome to the INVINSIBLE-Server wiki!MyInvencibleLibrary consiste en un sistema cliente/servidor que permite el almacenamiento de galerías de
imágenes con posibilidad de reponerse a fallos. El sistema cuenta con los siguientes elementos:

- ServerLibrary: Permite a múltiples clientes acceder a la información de MyInvincibleLibrary.
- RAID Library: permite el almacenamiento de las galerías y brinda redundancia al sistema.
- Metadata DB: base de datos NoSQL para el almacenamiento de la metadata de las imágenes.
- MyIDE: permite a los múltiples clientes gestionar la metadata de las galerías de imágenes.

Una galería está conformada por un conjunto de imágenes. El sistema puede estar conformado por un
conjunto de galerías.
RAID Library
Se debe implementar una biblioteca que funcione como controlador de RAID 5. Esta biblioteca debe
implementar al menos las funciones:

- Read.
- Write.
- Seek.

Dichas funciones deben comportarse similar a las funciones tradicionales para leer/escribir/desplazarse en
archivos. El controlador se encarga de gestionar los discos virtuales. Cada disco virtual es una única
carpeta en el sistema de archivos donde se encuentran los bloques de cada archivo.

Por ejemplo, suponga que se guarda una imagen de n bytes. El controlador recibe la llamada a write, divide
el archivo en bloques y para cada bloque crea un archivo en las carpetas de los discos virtuales.
Adicionalmente calcula el bloque de paridad.
El controlador debe mantener cualquier información adicional para poder encontrar cada uno de los
bloques del archivo y para poder recuperar datos en caso de perder alguno de los discos virtuales.
Metadata DB
Es una base de datos NoSQL. La información debe almacenarse en archivos JSON o XML. Cada grupo debe
definir la estructura de los archivos y la base de datos como tal. Para las imágenes es necesario, como
mínimo, gestionar la siguiente información:

- Nombre de la imagen.
- Autor.
- Año de creación.
- Tamaño.
- Descripción.

ServerLibrary
Permite la comunicación entre los múltiples clientes y MyInvencibleLibrary. Queda a criterio de cada grupo
la implementación de este servidor. Pueden considerar hacerlo mediante sockets, REST API o algún otro
que considere oportuno.
MyIDE
Consiste en una aplicación que se instala en el cliente y sirve para poder acceder al servicio de
MyInvencible. Debe ser implementado en C++ para Linux y además debe permitir las siguientes
operaciones:

- Agregar metadata.
- Consultar metadata.
- Eliminar metadata (al eliminar la metadata debe eliminarse también la imagen asociada a esta
metadata).
- Modificar metadata.

Estas cuatro operaciones deben realizar siguiendo la sintaxis de SQL (INSERT, SELECT, DELETE y UPDATE).
Las consultas en el IDE, además de devolver la metadata seleccionada debe agregar una opción para abrir
la imagen asociada a la metadata que se despliegue después de ejecutar la consulta.
Adicionalmente el IDE debe proveer la posibilidad de agregar galerías o imágenes. Esta funcionalidad no
debe ser implementada mediante scripts.