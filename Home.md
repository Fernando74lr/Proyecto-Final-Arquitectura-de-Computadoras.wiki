# Arquitectura de Computadoras.
## Proyecto final.
### [Video demostrativo](https://youtu.be/LEcl5_Vx6CY)
### Este es un programa hecho en varios archivos de Python y ejecutado en una Raspberry Pi con 3 distintos sensores, este proyecto contiene los siguientes puntos:

### 1.- Lectura de 3 variables físicas diferentes.
   - Los sensores se comunican por las conexiones GPIO y la pantalla OLED por el protocolo I2C. Las variables a medir son: humedad, temperatura y luminosidad.

### 2.- Lecturas de los sensores.
   - La lectura de cada sensor aparece en una pantalla OLED, además de en la interfaz propia del proyecto y en las gráficas publicadas en la plataforma de WIA (punto 4).

### 3.- Interfaz gráfica.
   - Se incluye una interfaz gráfica para la selección del sensor. Cada elemento gráfico de los sensores (display o barra de progreso) se actualiza constantemente y se muestra el **valor del sensor** y el **día y la hora de la medición**.

### 4.- WIA.
   - Todos los valores son publicados en una aplicación dentro de WIA (wia.io) y se actualizan cada 10 segundos en un elemento gráfico.

## Diagrama de conexiones empleado.
![diagrama](https://raw.githubusercontent.com/Fernando74lr/Proyecto-Final-Arquitectura-de-Computadoras/main/fotos-de-evidencia/diagrama.jpeg)

## Capturas del funcionamiento y conexiones físicas.

### Conexión física.
Raspberry Pi 4, protoboard, sensor de temperatura y humedad (DHT11), sensor de luminosidad (LDR) y pantalla OLED.

![conexion-fisica](https://raw.githubusercontent.com/Fernando74lr/Proyecto-Final-Arquitectura-de-Computadoras/main/fotos-de-evidencia/conexion-fisica-2.jpeg)

### Interfaz gráfica (luz encendida).
![interfaz-1](https://raw.githubusercontent.com/Fernando74lr/Proyecto-Final-Arquitectura-de-Computadoras/main/fotos-de-evidencia/interfaz.PNG)

### Interfaz gráfica (luz apagada).
![interfaz-2](https://raw.githubusercontent.com/Fernando74lr/Proyecto-Final-Arquitectura-de-Computadoras/main/fotos-de-evidencia/interfaz-2.PNG)

### Pantalla OLED
Se muestran los mismos datos que en la interfaz gráfica: luminosidad (sí/no), temperatura (°C) y humedad (%).

![pantalla-oled](https://raw.githubusercontent.com/Fernando74lr/Proyecto-Final-Arquitectura-de-Computadoras/main/fotos-de-evidencia/pantalla-oled.PNG)

### Gráfico de luminosidad.
![grafico-luminosidad](https://raw.githubusercontent.com/Fernando74lr/Proyecto-Final-Arquitectura-de-Computadoras/main/fotos-de-evidencia/grafico-luminosidad.PNG)

### Gráfico de temperatura.
![grafico-temperatura](https://raw.githubusercontent.com/Fernando74lr/Proyecto-Final-Arquitectura-de-Computadoras/main/fotos-de-evidencia/grafico-temperatura.PNG)

### Gráfico de humedad.
![grafico-humedad](https://raw.githubusercontent.com/Fernando74lr/Proyecto-Final-Arquitectura-de-Computadoras/main/fotos-de-evidencia/grafico-humedad.PNG)