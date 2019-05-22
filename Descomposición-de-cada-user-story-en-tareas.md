# Yo como usuario quiero que el servidor implemente una librería que utilice un controlador RAID 5 para el almacenamiento de mis imágenes.

   -Implementar la estructura basica de un RAID 5.

   -Implementar los discos virtuales y la forma en la que se van a almacenar los datos en los mismos.

   -Hacer pruebas de almacenamiento de datos en el RAID 5 y pruebas de edición y eliminación de metadata.

   -Integrar el RAID 5 al servidor.

# Yo como usuario quiero que el controlador sea capaz de reponerse de fallos para mantener los datos íntegros.

   -Determinar la información mínima requerida para restaurar la información en caso de un fallo.

   -Implementar los algortimos que permitan recuperar la informacion en caso de la perdida de un disco.

   -Determinar el alcance de recuperacion de los algoritmos y en cuales casos no es posible recuperar la información.

   -Aplicar casos de prueba para determinar el buen funcionamiento de los algoritmos implementados.

# Yo como usuario quiero que el controlador utilice algoritmos de compresión para mantener los datos almacenados en la menor cantidad de espacio. 

   -Implementar el algoritmo de compresión Huffman Code.

   -Aplicar casos de prueba en los que se comprima una imagen a partir del algoritmo y determinar en cuantos bits se 
    redujo la misma.

# Yo como usuario quiero que se pueda agregar metadata para poder modificar la información de mis imágenes.

   -Implementar un sistema que permita modificar los datos de metadata localmente.

   -Implementar un sistema que permita modificar la metadata de  las imagenes que ya están almacenadas en el servidor.