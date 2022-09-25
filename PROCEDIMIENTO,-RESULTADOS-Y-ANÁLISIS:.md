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
Se configuraron las interfaces de red ya mencionadas como los son el router, los switches y los PC’s, tanto a los switch como al router se le realizaron las configuraciones básicas que se encuentran en las lecturas del curso: (Juan M. Aranda. Cisco Switch - Basic configuration. Slides.). Como se muestra en la imagen son unos pocos comandos que se usaron en su momento en la Command Line Interface del router, precisamente para su configuración.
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
