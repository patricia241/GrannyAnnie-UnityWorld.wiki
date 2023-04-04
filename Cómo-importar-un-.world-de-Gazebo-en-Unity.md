En esta wiki voy a explicar el proceso que he seguido para importar en Unity el mundo **GrannyAnnie.world** de Gazebo.  

# Paso 1: Crear un script que extraiga los modelos del **.world**

Un fichero **.world** es en realidad un fichero **sdf** que contiene varios modelos que forman el mundo. En Unity, la única herramienta existente actualmente para importar modelos es el [URDF-Importer](https://github.com/Unity-Technologies/URDF-Importer), el cuál necesita un **.urdf** para importar el modelo.  
Basándome en la issue [#141](https://github.com/siemens/ros-sharp/issues/141) del proyecto ros-sharp, me he puesto a extraer los modelos del **.world** y guardándolos en diferentes ficheros .sdf. Para ello he creado el script parser.py, el cuál recibe como argumento el path del fichero **.world**. Los ficheros **sdf** generados los guardará en una carpeta padre llamada ´/models´.

## Ejemplo de ejecución  

Una vez clonado este repositorio y dentro de la carpeta ´WorldParser/PythonScript´, ejecutamos:  
~~~
python3 parser.py ../worlds/GrannyAnnie.world
~~~
El resultado:  

![](https://github.com/patricia241/GrannyAnnie-UnityWorld/blob/main/wiki-images/parser_output.gif?raw=true)

Como vemos crea una carpeta ´/models´ en ´WorldParser´ con el nombre de modelo como nombre de fichero **sdf**.

# Paso 2: Pasar los sdf a urdf

En este paso el principal inconveniente encontrado ha sido que no he encontrado ningún proyecto que convierta un sdf a urdf actualizado. He encontrado:  
- [sdf2urdf](https://github.com/theg4sh/sdf2urdf) -> Depende de python-dotenv y este da varios errores de que no puede parsear las líneas donde aparece **<link>** entre otras etiquetas. En definitiva no me ha funcionado.
- [pysdf](https://github.com/andreasBihlmaier/pysdf) -> Solo disponible para ROS1  

Debido a que hay  [vídeos](https://www.youtube.com/watch?v=8g5nMxhi_Pw&ab_channel=TheConstruct) que afirman que el segundo proyecto funcionaba en su época, he decidido instalarme una VM con Ubuntu 20.04 Fossa e instalarme ROS Noetic para poder compilar y probar pysdf.

- ISO instalada: [https://releases.ubuntu.com/focal/](https://releases.ubuntu.com/focal/)
- Guía de instalación de ROS Noetic: [http://wiki.ros.org/noetic/Installation/Ubuntu](http://wiki.ros.org/noetic/Installation/Ubuntu)

Una vez tenemos preparado el entorno creamos el workspace:  
1. `mkdir -p catkin_ws/src`
2. `cd catkin_ws/src`
3. `git clone https://github.com/andreasBihlmaier/pysdf.git`
4. `cd .. && catkin_make`
5. Escribimos en el fichero ~/.bashrc: `source ~/catkin_ws/devel/setup.bash`

Ya tenemos el paquete pysdf, para usarlo:  
~~~
rosrun pysdf sdf2urdf.py GrannyAnnie-UnityWorld/WorldParser/models/barra.sdf GrannyAnnie-UnityWorld/WorldParser/models/urdf/barra.urdf
~~~

El principal inconveniente encontrado es que no me ha añadido el material del objeto, tras añadirlo a mano lo he importado a Unity y este ha sido el resultado:  

![](https://github.com/patricia241/GrannyAnnie-UnityWorld/blob/main/wiki-images/barra_model.png?raw=true)

La carpeta **/textures** me la he descargado de [gazebo_classic](https://github.com/gazebosim/gazebo-classic/tree/gazebo11/media/materials/textures).  
Voy a ver como puedo hacer para que el comando me introduzca los materiales y además averiguar si puedo automatizar el importar los urdf a Unity.  
Como Gazebo obtiene los materiales del script gazebo.material no he sabido como automatizar esta parte y he ido introduciendo los materiales a mano.  

# Paso 3: Importar los urdf generados a Unity  

Dentro de Assets me creo una carpeta URDF donde copio todos los urdf y la carpeta textures. Al importar el primero me he dado cuenta de que las coordenadas estaban mal, y es que:
- En Gazebo, el sistema de coordenadas es el de la mano derecha. La dirección x apunta hacia adelante, la dirección y apunta hacia la izquierda y la dirección z apunta hacia arriba.
- En Unity, el sistema de coordenadas también es el de la mano derecha. Sin embargo, la dirección x apunta hacia la derecha, la dirección y apunta hacia arriba y la dirección z apunta hacia adelante.  

Por tanto, he tenido que realizar la siguiente conversión en todas las etiquetas **<origin>** de cada urdf:  

~~~
Unity_x = -Gazebo_x
Unity_y = -Gazebo_y
Unity_z = Gazebo_z
~~~  

Una vez hecho este cambio he ido haciendo click_dcho -> Import Robot from Selected URDF file, con Axis Type: Y Axis y Mesh Descomposer: Unity.  
También, he tenido un problema concreto con el modelo **RoCKIn@Home**, el importador no era capaz de importarlo ya que tenía muchos links y ningún joint, he tenido que añadirle los joint.  
Aquí dejo el resultado del mundo Gazebo vs Unity:  

![](https://github.com/patricia241/GrannyAnnie-UnityWorld/blob/main/wiki-images/GrannyAnnie.png?raw=true)  

# Paso 4: Arreglar los componentes físicos de cada objeto del mundo  

El paquete URDF-Importer está pensado para importar robots móviles, por ello cada link tiene un componente ArticulationBody que es quien emula la física del cuarpo en el mundo. Todos los componentes importados tenían un ArticulationBody pero son objetos que a menos que sean empujados no se van a mover, por tanto, he eliminado los ArticulationBody y he añadido en su lugar RigidBody seteando la correspondiente masa y cómo Drag y AngularDrag he seteado valores entre 0.05 y 0.5. Conceptos aprendidos:  

### DIFERENCIAS ENTRE RIGIDBODY Y ARTICULATIONBODY
| RigidBody | ArticulationBody |
|------------|-----------|
| Utilizan la física clásica (Newtoniana) para simular el movimiento |  Utilizan la física articulada para simular movimientos más complejos, como los de robots. |
| Más adecuados para objetos más simples, como una pelota o un cubo, y ofrecen una simulación más clásica de la física. | Más adecuados para objetos con un alto nivel de articulación, como robots y otras estructuras articuladas |

### Propiedades de Drag y AngularDrag de un RigidBody  
Controlan cómo el objeto se ralentiza cuando se mueve a través del aire o del líquido.  
- Drag: propiedad que afecta a la velocidad lineal del objeto. Es la fuerza de fricción que se opone al movimiento del objeto a través del aire o del líquido en el que está sumergido. Un valor alto de drag hará que el objeto se ralentice más rápidamente, mientras que un valor bajo hará que el objeto se mueva más libremente.  
- AngularDrag: afecta a la velocidad de rotación del objeto. Es la fuerza de fricción que se opone al movimiento de rotación del objeto. Un valor alto de angular drag hará que el objeto se ralentice más rápidamente en su rotación, mientras que un valor bajo permitirá una rotación más libre.  

Con esto he arreglado que al dar al play lo objetos cayeran, chocaran y volaran por el mundo sin haberlos tocado. 