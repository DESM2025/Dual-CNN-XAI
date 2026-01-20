Este proyecto implementa una Red Neuronal Convolucional (CNN) de doble flujo para clasificar movimientos articulatorios. 
Se compara el metodo EEMD+HHT por Espectrogramas de Mel.

tambien se utilizó Grad-CAM para identificar articuladores clave en la decisión del modelo

Instrucciones para replicar el entorno conda usado en este proyecto.

1.Debe abrir su terminal conda, navegar hasta la carpeta donde descargo la carpeta proyecto y ejecutar el siguiente comando(esto creara el nuevo entorno)

    conda env create -f environment.yml

2.luego debe activar el entorno creado 
       
  conda activate proyecto_ts

Por ultimo recomiendo usar python 3.10.18 