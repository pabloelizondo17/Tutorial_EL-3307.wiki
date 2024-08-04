Para la segunda etapa, realicé lo siguiente:

# Clonar el repositorio
Primero seleccioné la dirección web del repositorio y luego lo guardé en mi computadora para poder abrirlo en Visual

![image](https://github.com/user-attachments/assets/355a1b2d-2c54-4e67-95ed-3c57f07bc680)

# Iniciar terminar del Toolchain
Luego, seguí los pasos como seleccionar el FPGA Toolchain y luego abrir la terminal. Para luego ejecutar el comando yosys

![image](https://github.com/user-attachments/assets/0f250a5f-7d65-49ef-bc5e-c9c94c01b6b7)

En este momento tuve varios intentos fallidos pues me tiraba errores al momento de ejecutar el comando "make test", pero tras hacer algunos cambios y cambiar los directorios de las carpetas, pude ejecutar el comando correctamente:

![image](https://github.com/user-attachments/assets/047858f8-f7e8-473f-82ad-cb63009e9542)

Seguidamente, ejecuté el comando "make wv" y se abrió la ventana para visualizar los datos:

![image](https://github.com/user-attachments/assets/493ebe8c-974d-4327-b5e4-8918fbffdf01)
![image](https://github.com/user-attachments/assets/65f19d44-1f1d-402c-89d8-973d0ba0bfc8)


Luego, ejecuté los comandos "make pnr", "make bitstream" y "make load". Generando así los siguientes archivos en el build:

![image](https://github.com/user-attachments/assets/52bcbeff-0b48-430e-b08d-e9168a395c51)

Nuevamente, como no puedo hacer la implementación física con la FPGA, no es posible ejecutar los comandos "make load" y aquellos que requieran de esta implementación.

Luego, implementé los pasos anteriores en el ejemplo del lcd_spi:

![image](https://github.com/user-attachments/assets/6d9a902f-8df7-4ec3-89fd-587693398ef0)

Obteniendo las siguientes carpetas en el build del lcd_spi:

![image](https://github.com/user-attachments/assets/c461eac8-4e95-4d89-90fa-74acf668ce17)


