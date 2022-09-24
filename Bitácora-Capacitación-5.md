En la capacitación pasada alcanzamos a terminar lo que comenzamos la capacitación anterior. Esto fue programar un detector de patos mediante su color, aplicarle una máscara y finalmente dibujar un rectángulo que reconozca al pato. En la capacitación anterior, habíamos utilizado unos rangos de color amarillo que no detectaban solamente al pato ya que que no sabíamos que los rangos, por ejemplo para la saturación, no llegaban hasta 100 sino que a 250 en el espacio de color HSV. Luego de corregir esto, aplicamos una máscara a la imagen y realizamos erode y dilate con 3 repeticiones cada una para eliminar el ruido y que se detecten sólo los patos. Por último, dibujamos un rectángulo al rededor del pato detectado. 
Lo más complejo fue al momento de realizar el rectángulo ya que nos costó darnos cuenta que el rectángulo que estábamos dibujando lo hacía sobre la máscara y no sobre la imagen original. Además nos costó desplazar los bordes del rectángulo hasta justo el borde del pato. Todo lo anterior pudimos resolverlo analizando cada parte del código y su función.

En la clase aprendimos sobre las cámaras y cómo funcionan con el objetivo de estimar las distancias a la que están los patos en duckietown.
En lo personal, con respecto a los conceptos vistos en clases los encontré más complejos que los anteriores pero en la capacitación no alcanzamos a aplicarlos por lo que no sabemos cómo utilizarlos ni la dificultad de la aplicación de éstos. Lo que más me cuesta entender son las matrices utilizadas y las operaciones entre ellas pero espero aprenderlo la capacitación siguiente al aplicarlo.

En el siguiente link se encuentra lo realizado en la capacitación:
https://github.com/Pichiuwu/bitacoras-2022/blob/main/C%C3%B3digo%20Capacitaciones/Resultados%20clase%205

Para finalizar, me sirvió mucho la capacitación para practicar cómo abrir la cámara y nuestro espacio dónde está el código fácilmente.
Aquí va una foto de que funciona:
![b13e3d0f-3a25-45fc-8a4b-153c146aa398](https://user-images.githubusercontent.com/111795826/192115771-dd993b2c-5dc0-4b67-8d08-798c60500b2f.jpg)
