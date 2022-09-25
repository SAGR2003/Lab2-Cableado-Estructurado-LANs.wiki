# Paso 1:
**_1. Monte la topología lógica en la sala de redes emulado (topología física) en CISCO Packet Tracer. Utilice los modelos de Switch CISCO Serie 2960 y Router Cisco 2811._** <br><br>
Como se comenta en dicho paso, se realizó el montaje de la topología de red LAN usando únicamente la topología física del programa Cisco Packet Tracer. La cual en la vista lógica luce como en la siguiente imagen: <br><br>
![image](https://user-images.githubusercontent.com/105022476/192126936-c49b171a-2669-41cc-b53e-99fc2801ffb3.png)<br><br>
Agregar que los dispositivos que la conforman son:
* 1 Router Cisco serie 2811.
* 3 Switch Cisco serie 2960.
* 6 PC.<br><br>
Por la parte física podemos evidenciar el wiring closet, en el cual se buscó manejar distintos colores de cable, con el fin de hacer más sencilla su comprensión, adicionalmente de los dispositivos que ya observamos en la vista lógica, podemos ver los patch panel de interconexión y los respectivos power distribution por rack.
En cuanto al color de los cables, se tiene que los de color verde oscuro, son las respectivas conexiones del switch 1, (PC1-3), con respecto al verde más claro, corresponden a las conexiones necesarias para hacer las interconexiones entre switches y del switch 2 al router, y finalmente están los rojos, los cuales son las conexiones al switch 3 de los PC’s asignados en la topología (PC4-6).<br><br>
![image](https://user-images.githubusercontent.com/105022476/192127066-e558ec4b-494a-4adc-8b04-855eddc5c5fc.png)<br><br>
Adicionalmente, por la vista física cabe aclarar que se realizó el respectivo cableado estructurado con sus respectivos “bend points”, con el fin de que se vea organizado y simular como si fuera ambientado en una edificación real.<br><br>
![image](https://user-images.githubusercontent.com/105022476/192127121-1675316d-11c8-4122-85cf-360df86a3279.png)

# Paso 2:
**_2. Realice la configuración básica de los switches y router CISCO de acuerdo con el procedimiento o lista de pasos propuestos en las lecturas recomendadas. Asigne manualmente a cada una de las interfaces de red las direcciones IP mostradas en la Tabla 1._** <br><br>
Se configuraron las interfaces de red ya mencionadas como los son el router, los switches y los PC’s, tanto a los switch como al router se le realizaron las configuraciones básicas que se encuentran en las lecturas del curso: (Juan M. Aranda. Cisco Switch - Basic configuration. Slides.). Como se muestra en la imagen son unos pocos comandos que se usaron en su momento en la Command Line Interface del router, precisamente para su configuración._ (Como aclaración, las contraseñas que se usaron para todas las configuraciones, fue cisco123)_<br><br>
![image](https://user-images.githubusercontent.com/105022476/192127330-6a8d2388-3b60-44a9-9bd4-118b6acd072d.png)<br><br>
De igual forma se realizó la respectiva configuración para cada uno de los switches, en la imagen se muestra un poco de la configuración básica del switch 2.<br><br>
![image](https://user-images.githubusercontent.com/105022476/192127378-62d638a1-5f21-4571-b08e-0844b4fc7d4c.png)<br><br>
A los PC’s se les asignó las IP, mascará de subred, y default gateway, basados en la siguiente tabla, considerando que el valor de nuestra x será 10.<br><br>
![image](https://user-images.githubusercontent.com/105022476/192127411-bf379578-de40-4d49-b306-08e847bff96b.png)<br><br>
Todas estas asignaciones, se realizaron mediante la aplicación de IP configuration que se encuentra en el desktop de cada pc. <br><br>
![image](https://user-images.githubusercontent.com/105022476/192127426-ab6fd9b9-891a-4ac0-b749-6dd5f796bbd3.png)
# Paso 3:
**_3. Verifique que se haya asignado correctamente las direcciones IP a cada una de las interfaces NIC de los PCs. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada._**<br><br>
Con el fin de responder la pregunta y verificar que se hayan asignado correctamente las direcciones IP, la máscara de subred y la default gateway usamos el comando **ipconfig** el cual nos muestra la configuración del PC, como los que precisamente se querían revisar, además de otra información que para este momento nos es irrelevante como IPv6 o la bluetooth connection. A continuación, está la verificación en el PC1, más sin embargo, cabe aclarar que realicé la misma comprobación para cada uno de los PC.<br><br>
![image](https://user-images.githubusercontent.com/105022476/192127556-36c4dcc7-b50f-4e9c-a63a-0fa6e6792160.png)
# Paso 4:
**_4. Cree y configure las VLANs de acuerdo con el procedimiento desarrollado en clase y según la asignación de VLAN mostrada en la Tabla 2._**<br><br>
Para este paso se crearon las respectivas VLANs usando como base y guía tanto las lecturas de clase "(Juan M. Aranda. Cisco Switch - Basic configuration. Slides).", como el módulo de grupo 5 de netacad "Networking Essentials. Module Group 5." , a continuación, puede observar la asignación de los puertos a sus respectivas VLANs.<br><br>
![image](https://user-images.githubusercontent.com/105022476/192127740-0fda477d-e629-4b0c-967a-b24691e42d5b.png)
# Paso 5:
**_5. Verifique que se hayan creado y configurado correctamente las VLANs. ¿Qué comando CISCO debe utilizar? Capture la verificación realizada._**<br><br>
En esta ocasión el comando que más se adapta es sin duda el de **show vlan brief**, ya que no solo nos muestra las VLAN existentes, además nos muestra que puertos tiene asignados, como se muestra en la imagen, esta fue la configuración para el switch 2.<br><br>
![image](https://user-images.githubusercontent.com/105022476/192127897-20a013ee-2437-4757-ac8e-4c50c55ce52c.png)
# Paso 6:
**_6. Verifique que haya conectividad entre las PCs pertenecientes a la misma VLAN. ¿Qué comandos TCP/IP debe utilizar? ¿Los PCs tienen conectividad con su puerta de enlace? ¿Por qué? ¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué? Capture la verificación realizada._**<br><br>
Para este paso se realizaron las comprobaciones por partes para que se viera aún más ordenado y claro.
Primeramente, para comprobar que haya conectividad entre las PCs pertenecientes a la misma VLAN se ejecutó el comando de ping junto a la dirección correspondiente al otro PC, a continuación, puede observar cómo se realizó dicho procedimiento desde el PC1 probando conexión al PC4, ya que ambos pertenecen a la misma VLAN, (VLAN 30: Tecnología).<br><br>
![image](https://user-images.githubusercontent.com/105022476/192128063-c0c74cb4-38b3-4119-9507-79776b52a40e.png)<br><br>
Ahora, ¿Los PCs tienen conectividad con su puerta de enlace? ¿Por qué? Pues para resolver esta pregunta, nuevamente se usó el comando de ping, pero esta vez acompañado de la default gateway, la cual en nuestro caso es la 10.10.30.1 para el PC1 y a continuación se muestra dicha comprobación.<br><br>
![image](https://user-images.githubusercontent.com/105022476/192128129-86b63b47-5224-4ae1-9b44-5c7e6ec038b4.png)<br><br>
Como podemos observar en la prueba, arrojo que los 4 paquetes enviados, fueron correctamente entregados, lo que nos dice que, en efecto, si hay conectividad con la puerta de enlace, pero porque?, bueno al momento de configurar las PC, se le asignó manualmente esta gateway a los PC y adicionalmente en el router podemos ver que también se realizó la las subinterfaces del Router1.<br><br>
![image](https://user-images.githubusercontent.com/105022476/192128179-4af36833-1419-411d-830c-6c86a6dd089f.png)<br><br>
Para finalizar este punto, ¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué? Con el fin de resolver esta pregunta, se usó el comando ping del PC1, el cual pertenece a la VLAN 30, junto con la dirección IP del PC2 y PC3, los cuales corresponden a la VLAN 15 y a la VLAN 10, sucesivamente, en la imagen puede observar dicha comprobación.<br><br>
![image](https://user-images.githubusercontent.com/105022476/192128217-64b1af81-eee8-4e04-9027-f12695391a45.png)<br><br>
Como podemos observar, hay conectividad con ambos PC, sin importar que todos pertenezcan a una VLAN distinta, como apunte adicional, aclarar que para el ping con el PC3 se pierde el primer paquete, pero es a causa del protocolo ARP. ¿Por qué? Bueno, esto es a causa de que en todos los switches se realizó la configuración de puertos troncales, además se configuró la interfaz del router donde se conecta el puerto trunk del switch definiendo las subinterfaces de cada una de las VLANs (las que vimos unas imágenes atrás), teniendo en cuenta que cada subinterfaz tendrá una dirección IP de la subred de la VLAN a la que pertenece, y finalmente se habilitó el encapsulamiento usando el comando encapsulation dot1q <núm vlan>. Esta configuración se sacó de la lectura 4.3 de (Juan M. Aranda. Cisco Switch - Basic configuration. Slides).
# Paso 7:
**_7. Si en el punto 6 encuentra problema(s) de conectividad, proponga y configure una solución al problema(s) identificado(s). Realice nuevamente las pruebas de conectividad para verificar su configuración. Capture la verificación realizada._**<br><br>
Puesto que no se encontraron problemas de conectividad, sencillamente se omitió este paso.
# Paso 8:
**_8. Verifique que el protocolo STP esté configurado. ¿Qué comando CISCO debe utilizar? ¿Cuál Switch fue asignado como puente raíz? ¿Por qué? Capture la verificación realizada._**<br><br>

Primeramente, en la vista lógica se puede observar que ya está activo este protocolo, puesto que como se puede ver en las conexiones de los switches, no todas se encuentran señaladas con el color verde, pero como esto no nos brinda la información suficiente, según el documento ("Configure STP Settings on a Switch through the CLI". Cisco.https://www.cisco.com/c/en/us/support/docs/smb/switches/cisco-small-business-300-series-managed-switches/smb5760-configure-stp-settings-on-a-switch-through-the-cli.html.) Para mostrar los parámetros STP en el switch, introduzca lo siguiente: **show spanning-tree**, a continuación puede ver dicho comando ejecutado desde el Switch2.<br><br>
![image](https://user-images.githubusercontent.com/105022476/192156040-cfbbb2cc-8bcf-456f-ab36-99b0e310e7e1.png)<br><br>
Ahora, ¿Cuál Switch fue asignado como puente raíz? Y ¿Por qué?, bueno en la vista lógica podemos observar que el Switch3 es el puente raíz, puesto que sus conexiones todas están designadas, teniendo en cuenta que según la lectura 4.3 de (Juan M. Aranda. Cisco Switch - Basic configuration. Slides), “los puertos que no son raíz compiten por la función de designado o no designado”, lo que significa que la raíz no puede tener puertos no designados, ¿Por qué? Puesto que según la misma lectura ya referenciada en este párrafo, este puente raíz, el cual es el switch con el menor BID dentro del dominio de difusión, se escoge a través del intercambio de BPDU entre switches adyacentes. Más, sin embargo, cabe aclarar que este puente raíz puede configurarse manualmente desde el modo EXEC privilegiado del switch. A continuación puede observar que el switch 3 es la raíz, esto usando el comando **show spanning-tree** en dicho switch.<br><br>
![image](https://user-images.githubusercontent.com/105022476/192158972-6e9641a7-66c6-4106-a003-e36f6c21d064.png)
# Paso 9:
**_9. Verifique que sea posible hacer Telnet desde un PC a los demás switches y al router R1. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada._** <br><br>
![image](https://user-images.githubusercontent.com/105022476/192159494-f7ce9c85-04cb-431d-ad6e-2c61c4ea37f4.png)<br><br>
Como puede observar esta imagen muestra la verificación realizada desde el PC1, usando el comando **telnet** acompañado de las direcciones IP de:
* El Switch1 el cual se encuentra resaltado en amarillo.
* El Switch2 el cual se encuentra resaltado en verde.
* El Switch3 el cual se encuentra resaltado en azul.
* El Router1 el cual se encuentra resaltado en naranja.
# Paso 10:
**_10. Analice el tráfico generado en la LAN al verificar la conectividad de un PC a otro y de un PC al gateway. Adicionalmente, entre dos PCs pertenecientes a VLANs distintas. Justifique su análisis utilizando capturas con el simulador de Cisco Packet Tracer (vista simulación)._**
<br><br>
Al realizar el primer análisis desde el PC1 haciendo ping a la default gateway, podemos observar que con el primer paquete realizó el siguiente recorrido: (Como anotación aclarar que en las imágenes del recorrido se omitieron los patch panel de interconexión y los wall mount).<br>
Primeramente, el PC1 genero el paquete.<br><br>
 
![image](https://user-images.githubusercontent.com/105022476/192165223-46204510-6b1b-4564-b83b-8cee23df3ff3.png)

El paquete viaja al Switch1.<br><br>
 
![image](https://user-images.githubusercontent.com/105022476/192165235-44767e27-841f-4b23-adf8-9477e1777948.png)

Desde el Switch1 viaja al Switch3 (El switch raíz).<br><br>
 
![image](https://user-images.githubusercontent.com/105022476/192165237-1a27690a-e2fe-4d04-8d15-e61a21d7388d.png)

Una vez allí es dirigido al Switch2. <br><br>
 
![image](https://user-images.githubusercontent.com/105022476/192165239-7ee02fd6-7cef-4cfd-9e03-41fe9c8a748e.png)

Y para llegar a la default Gateway va hacia el Router1.<br><br>
 
![image](https://user-images.githubusercontent.com/105022476/192165321-b9db5c28-8205-4c9e-b052-b7763b331d45.png)

De esta manera ya hemos completado la primera parte del trayecto, desde el PC1 hasta el Router1, pero aún falta que el paquete regrese al PC1, el cual lo hace satisfactoriamente, continuando por el mismo camino pero inversamente, es decir con la siguiente ruta: Router1/Switch2/Switch3/Switch1/PC1. Y hasta ese momento se ve que el comando de ping arroja una respuesta satisfactoria, como puede ver en la imagen, junto a todo el trayecto de dicho paquete, esta vez incluyendo los patch panel de interconexión y los wall mount, adicionalmente una imagen de todo el trayecto del paquete visto desde la vista lógica.<br><br> 
![image](https://user-images.githubusercontent.com/105022476/192165294-30ad5a04-72e3-4a52-a285-401b1b2f64f6.png)
![image](https://user-images.githubusercontent.com/105022476/192165301-8c288c15-7e78-4b95-85fb-c383bda8121a.png)

Ahora para PC1 que pertenece a la VLAN 30 hasta el PC2 que pertenece a la VLAN 15, realiza prácticamente el mismo recorrido exceptuando que una vez llega al switch 1 por segunda vez ahora lo dirige al PC2 como puede ver en la siguiente imagen<br><br>
 
![image](https://user-images.githubusercontent.com/105022476/192165370-859d06d9-0e14-4de2-b0d1-4fefe9cb6a60.png)

Y para regresar al PC1, sencillamente realiza el mismo trayecto, pero a la inversa<br><br>
 
![image](https://user-images.githubusercontent.com/105022476/192165379-0dd2be16-4f14-4b23-9bc1-8d9b54c21b4b.png)

Y una vez ha llegado al PC1 se ve que el comando de ping arroja una respuesta satisfactoria, como puede ver en la imagen, junto a todo el trayecto de dicho paquete.<br><br>
![image](https://user-images.githubusercontent.com/105022476/192165426-1eea52eb-15e6-4ce7-ae76-c6b6248767d1.png)



