# Algoritmo de Actualización de Lista de Permisos en Python

## Descripción del Proyecto
Este proyecto simula un control de acceso a redes. El objetivo es automatizar la actualización de una lista de direcciones IP permitidas (`allow_list.txt`), eliminando aquellas que ya no tienen autorización basándose en una lista de remoción (`remove_list`).

---

## Explicación del Algoritmo

### 1. Apertura y Lectura del Archivo
Para interactuar con el archivo de texto, utilizamos la sentencia `with` y la función `open()`.

* **`with`**: Garantiza que el archivo se cierre automáticamente después de realizar las operaciones, lo cual es una buena práctica de seguridad.
* **`open(import_file, "r")`**: Abre el archivo en modo lectura (`"r"`).
* **`.read()`**: Convierte el contenido del archivo en un solo **string** para poder manipularlo.

### 2. Procesamiento de Datos (Parsing)
* **`.split()`**: Como el contenido es un string largo, usamos `.split()` para dividirlo en una **lista** de elementos individuales (IPs). Esto facilita la iteración.

### 3. Lógica de Eliminación
Utilizamos un bucle `for` para recorrer cada IP en la lista actual:
* **Bucle `for`**: Itera sobre cada `element` en `ip_addresses`.
* **Condicional `if`**: Verifica si la IP actual se encuentra dentro de `remove_list`.
* **`.remove()`**: Si la IP coincide, se elimina de la lista de trabajo.

### 4. Actualización del Archivo
Para guardar los cambios:
* **`" ".join(ip_addresses)`**: Convierte la lista de nuevo a un string separado por espacios.
* **`open(import_file, "w")`**: Abre el archivo en modo escritura (`"w"`), lo que sobrescribe el contenido antiguo con la lista actualizada.
* **`.write()`**: Escribe el nuevo string en el archivo.

---

## Resumen Final
Este algoritmo demuestra una gestión eficiente de archivos en Python aplicada a la ciberseguridad. Al automatizar la limpieza de listas de acceso, reducimos el error humano y aseguramos que las políticas de red se mantengan al día de forma programática.