Falta de ; en el struct:

A la hora de generar un struct, el programa no verifica si al final de struct hay un ";", puede recorrer sin necesitad de escribirlo, no detecta el error.

Problemas con sockets:

Con el tema de los sockets, puede que el socket de cliente no cierre o inicie correctamente, entonces a la hora de mandar un dato o una instrucción el programa puede estar comprendido, además de no estar recibiendo la información por parte del servidor. También si se envían los datos rápidamente puede haber un problema donde se combine la información o puede que se caiga la conexión.

Operaciones:

Al realizar las operaciones entre floats y doubles puede haber pérdida de datos, esto por un error de pasar el string a double o float. Esto se debe un problema de la biblioteca de Qt, al cual fue empleada para realizar la interfaz.

Ram View:

Al resetear la ram view, se borran los datos pero no las filas, además desaparecen los labels, de "dirección, valor, etiqueta y referencias".