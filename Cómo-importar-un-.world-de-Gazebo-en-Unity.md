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