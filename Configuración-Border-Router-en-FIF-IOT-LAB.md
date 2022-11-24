# Emulación y configuración de Border Router usando nodos OpenMote-b en el sitio de pruebas Strasbourg del laboratorio FIF IOT-LAB
![image](https://user-images.githubusercontent.com/59983109/203699009-000d6ea1-7ff1-48b1-9cef-bcd2b33ddfe7.png)

***

**Hardware components**
- Laptop

**Software OSs, Apps and online services**

- Maquina Virtual Linux
- FIT IOT-LAB

***

### Enlaces Útiles :

- [Información de código](https://iot-lab.github.io/docs/os/riot/)
* [Video Tutorial](https://youtu.be/R6kZJLEJBes)
### Visión General

Mi nombre es Daniel Benavides estudiante de la carrera de Ingenieria en Telecomunicaciones de la Universidad Técnica del Norte. En esta ocasión se dará a conocer un proyecto realizado para la asignatura de Internet de las Cosas . El objetivo del mismo es visualizar la emulación de una pequeña red de sensores a fin de comprender su funcionamiento y aplicación, en esta ocasión con la ayuda del laboratorio virtual FIF IOT-LAB el cual brinda una alternativa para lograr acceder a las 

configuraciones de hardware reales y lograr visualizar su funcionamiento. En la topología se plantea tres nodos de los cuales uno tomara el papel de Router de Borde y dos restantes de nodos clientes, el router de borde asignara mediante DHCP un direccionamiento a cada nodo cliente a fin de facilitar la comunicación entre estos. El hardware usado será OpenMote-b con el sistema operativo RIOT OS. A continuación se mostrara paso a paso cada una de las configuraciones y la verificación de conexión final.

### Conexión y Habilitación SSH desde la maquina virtual Debian hacia las opciones de prueba Strasbourg.
En primera instancia es necesario contar con una cuenta en un laboratorio de virtualización para el presente se ha optado por la opción de FIF IOT-LAB.

Una vez creada la cuenta se procede a generar las llaves SSH desde la terminal de comandos de la maquina Linux seleccionada en este caso (Debian). [Enlace](https://www.iot-lab.info/legacy/tutorials/ssh-access/index.html)

Lo primero es actualizar los paquetes de sistema Linux (Debian).
`you@yourpc:~$ sudo apt-get update`

![image](https://user-images.githubusercontent.com/59983109/203694027-01c3852e-182d-4b33-a34d-5d89b27ca5a6.png)

Una vez cargados los paquetes del sistema operativo se procede a generar las llaves publica y privada para la conexión SSH. Posterior a la creación de las llaves se procede a copiar la llave pública en el apartado SSH Keys del FIF IOT-LAB, finalizado este proceso se valida la conexión SSH en la maquina virtual con dirección al sitio de pruebas de Strasbourg.

```
you@yourpc:~$ ssh-keygen -t rsa
you@yourpc:~$ ls ~/.ssh/
you@yourpc:~$ cat ~/.ssh/id_rsa.pub
```
![image](https://user-images.githubusercontent.com/59983109/203695597-2f3aab35-fcde-4826-8aaa-66a016f881fc.png) 
![image](https://user-images.githubusercontent.com/59983109/203695736-c6c3f43f-2c68-4c7e-9998-c3f9ddaf9678.png)
![image](https://user-images.githubusercontent.com/59983109/203695754-8ff7531a-adfb-4312-a5aa-1367d6bf47a1.png)

Una vez generada y cargada la llave es posible establecer la conexión entre la maquina virtual y el banco de pruebas Strasbourg en FIF-IOTLAB con la ayuda del siguiente comando:

`you@yourpc:~$ ssh <login>@strasbourg.iot-lab.info # replace <login> by your iot-lab login`
![image](https://user-images.githubusercontent.com/59983109/203700713-924c7cad-2260-4e72-98c4-336f7f9855b5.png)

## Carga de elementos de iIOT-LAB banco de pruebas(Strasbourg)
Una vez establecida la conexión se procede a realizar la configuración dentro del entorno remoto, para lo cual se clona el repositorio de iot-lab , dentro del cual se encuentran varios ejemplos ya establecidos y que pueden ser ejecutados en el hardware del laboratorio, y los que nos ayudaran desarrollar el laboratorio.

```you@yourpc:~$ ssh <login>@<site>.iot-lab.info
   <login>@<site>~$ git clone https://github.com/iot-lab/iot-lab.git
   <login>@<site>~$ cd iot-lab
   <login>@<site>:~/iot-lab$ make
```

![image](https://user-images.githubusercontent.com/59983109/203701792-39bdbdf4-e527-493b-b1ec-dd4edb5a6a5f.png)

En este caso se hará uso del hardware mencionado anteriormente el OpenMote-b que se encuentra dentro de FIF IOT-LAB, el cual cumple con el estándar IEEE 802.15.4 que se esta analizando, adicional se hará uso del sistema operativo Riot OS para la compilación y que es compatible con el hardware elegido, para lo cual digitamos los siguientes comandos:

```<login>@<site>~$ make setup-riot 
   <login>@<site>~$ cd parts/RIOT/examples
   <login>@<site>~$ ls
````
![image](https://user-images.githubusercontent.com/59983109/203702227-6ab4cdba-d421-4edd-b971-9919dd4e7678.png)

## Firmware para Border Router.
Para el border router procederemos a buscar el ejemplo `gnrc_border_router`, procediendo a cargarlo y compilarlo en la placa openmote-b especificando las características de compilación: velocidad de símbolos y canal en el que trabajará. 
```
   <login>@<site>~$ cd parts/RIOT/examples/gnrc_border_router
   <login>@<site>~$ source /opt/riot.source
   <login>@<site>~$ make ETHOS_BAUDRATE=115200 DEFAULT_CHANNEL=21 
    BOARD=openmote-b clean all
```
![image](https://user-images.githubusercontent.com/59983109/203707026-9d799f47-72ea-4d3e-aee9-038a8bb1e8bf.png)

Una vez que el ejemplo ha sido compilado, se crea el archivo de extensión .elf, el mismo que es el firmware que se debe cargar en el nodo del laboratorio, por lo cual es necesario descargar este archivo en nuestro almacenamiento local, debido a que se encuentra en el almacenamiento remoto. Así, en este espacio se desarrolla dos opciones con las cuales puede descargar el firmware creado.
Para lo cual se hace uso del comando `scp` con el cual se puede copiar archivos o directorios entre sistema local y un sistema remoto, y entre dos sistemas remotos.

![image](https://user-images.githubusercontent.com/59983109/203707801-a19a562d-a1f8-494e-95d5-106a04310af2.png)

`you@yourpc:~$ scp dbenavid@strasbourg.iot-lab.info:/senslab/users/dbenavid/iot-lab/parts/RIOT/examples/gnrc_border_router/bin/openmote-b/gnrc_border_router.elf /home/daniel/Documentos/iot_prueba/gnrc_border_router.elf`
![image](https://user-images.githubusercontent.com/59983109/203709414-9604a073-f18b-439a-ab75-0bad030207ff.png)

## Firmware para nodos clientes
Ya que para el experimento se cuenta con dos nodos que actuarán como clientes, es necesario compilar el firmware que se cargará en ellos. Así para esta ocasión haremos uso del ejemplo `gnrc_networking`.
Como primer paso es necesario dirigirnos al directorio que contiene el ejemplo de la misma forma como se lo realizo para el firmware para el Border Router sin embargo en esta ocasión se seleccionara un ejemplo diferente.Lo que se mantendrá es la configuración del canal 21 igual que en el del de Router.

```
<login>@<site>~$ cd iot-lab/parts/RIOT/examples/gnrc_networking
<login>@<site>~$ source /opt/riot.source
<login>@<site>~$ make DEFAULT_CHANNEL=21 BOARD=openmote-b clean all
<login>@<site>~$ scp dbenavid@strasbourg.iot-lab.info:/senslab/users/dbenavid/iot-lab/parts/RIOT/examples/gnrc_networking/bin/openmote-b/gnrc_networking.elf /home/daniel/Documentos/iot_prueba/gnrc_networking.elf
```
![image](https://user-images.githubusercontent.com/59983109/203713708-f14ecb6e-1123-45f1-a1b0-6f5059d1a2e7.png)
![image](https://user-images.githubusercontent.com/59983109/203713801-d10c949e-9863-43d0-a74e-36487de01a3c.png)

Una vez creados los firmware tanto del Border Router como de los nodos clientes se procede a crear el laboratorio y cargarlos en los nodos creados en este.
![image](https://user-images.githubusercontent.com/59983109/203714407-92a0385f-3b8f-4dcd-a332-19c2df558241.png)

## Experimento en FIT IOT-LAB
Una vez realizadas las configuraciones y creación de los archivos firmware se procede con la creación del experimento, para ello desde el portal principal seleccionamos "Nuevo experimento", luego ubicamos el nombre y tiempo de ejecución, más adelante seleccionamos los nodos, asegurándonos que sean el hardware OpenMote-b y que se encuentren en el banco de pruebas de Strasbourg, además, se sugiere se seleccionar nodos que se encuentren libres (alive), finalmente, en visualización de experimento, identificamos el número del nodo que asignaremos como router de borde, en este caso asignaremos al nodo openmoteb-5.
![image](https://user-images.githubusercontent.com/59983109/203715230-ae991e59-575c-4000-b916-7fbdc98fbe9f.png)
![image](https://user-images.githubusercontent.com/59983109/203715403-338b4c77-c1e3-4413-8d16-fdfd6d7907f5.png)
![image](https://user-images.githubusercontent.com/59983109/203715831-646f9f09-5f50-4b44-9f56-a82214460c92.png)
![image](https://user-images.githubusercontent.com/59983109/203716039-68412c26-394a-4b16-bdfe-7f45a4c9cce1.png)
![image](https://user-images.githubusercontent.com/59983109/203716482-06560612-4d4d-4473-a980-30b13522f2a2.png)

## Configuración de red para el Border Router
Para que el border router propague el prefijo y direccionamiento IPv6 asignado, es necesario una configuración, para ello nos ubicamos en el directorio donde se encuentra el ejemplo y usamos el comando ethos_uhcpd.py para propagar el direccionamiento. Una vez que ejecute el comando, se aconseja no cerrar el terminal donde lo desarrollo, y tampoco debe cortar este proceso, de modo que para configuraciones siguientes deberá usar otro terminal y realizar el ingreso por ssh otra vez.
En el comando, al ingresar el apartado de openmoteb-5 debe ubicar el número de su nodo en la simulación. Además, en caso de que no funcione el comando, puede cambiar el puerto tap0, puede ir variando tap1, tap2, tap3, sucesivamente.
```
<login>@<site>~$ cd iot-lab/parts/RIOT/examples/gnrc_border_router
<login>@<site>~$ sudo ethos_uhcpd.py openmoteb-5 tap0 2a07:2e40:fffe:00ff::/64
```
![image](https://user-images.githubusercontent.com/59983109/203717880-0264857a-3315-4ceb-b03b-72af8db9f02c.png)

## Asignación y carga de firmware en nodos clientes y Router de Borde creados.
Una vez creados los firmware y configurada la red, se procede a cargar cada firmware en el nodo elegido para el Border Router y los nodos clientes como corresponde
* Router de Borde
![image](https://user-images.githubusercontent.com/59983109/203718482-d89c0b91-f67d-49e4-9196-613d66c2048d.png)

* Nodos cliente
Para los dos nodos de la topología, usaremos el mismo firmware, es decir el mismo archivo .elf ejecutado del ejemplo `gnrc_networking`. 
![5](https://user-images.githubusercontent.com/59983109/203723690-ee656530-0d34-41ef-8096-d03953f5ce59.png)

## Verificación y Finalización del Experimento
Una vez cargado todos los elementos y el laboratorio en marcha procedemos hacer clic en el icono de play de cada uno de los nodos, posterior a esto se abre el terminal de los nodos clientes y procedemos a reset para lograr utilizarlos.

![image](https://user-images.githubusercontent.com/59983109/203754606-9f357dae-70da-4a90-afbc-e30d15d16d40.png)

![image](https://user-images.githubusercontent.com/59983109/203754795-4b4eb500-edab-4bc4-acf8-3d669758ab27.png)


Para validar las configuraciones y el direccionamiento IPv6 se usa el comando `ifconfig 7` en cada una de las terminales cliente.

Para finalizar usamos el comando ping6 `dirección ip del otro nodo`%7 y verificamos que exista una conexión correcta mediante la visualización de envió de datos.
```
   ifconfig 7
   ping6 2a07:2e40:fffe:ff:aca8d:fee1:60ee:d2dc%7
```
![image](https://user-images.githubusercontent.com/59983109/203754071-4c4232d5-6a99-4033-8321-860c350c8099.png)
