##  1. Conceptos básicos:
## * ¿Qué es stata?
Es un software estadístico que permite gestionar datos, realizar análisis estadístico, trazar gráficos, y realizar simulaciones. 
## *¿Cuáles son los tipos de archivos que utiliza stata?
Stata utiliza archivos con extensión .do (do-file), .smcl (archivos tipo log) y .dta (bases de datos).
## *¿Qué es un do-file?
Es un archivo de texto en el cual se pueden escribir las instrucciones y comandos que se ejecutaran en stata.
## *¿Qué es un archivo Log?
Los archivos tipo log muestran en texto todos los outputs que ejecuta stata.
## *¿Qué es un archivo dta?
Las bases de datos que guarda stata utilizan la extensión “. dta”.
## *¿Cuáles son los tipos de variables que usa stata?
|**Texto**|||
|-------|--------------------------------|-|
|str(n)	|Texto de máximo (n) carácter(es)|n|
|**Numérico**|
|byte	|Entero	|entre -127 - 100|
|int	|Entero	|entre -32.767 - 32.740|
|long	|Entero	|entre -2,147,483,647 - 2,147,483,620|
|float	|Real	|8 dígitos de precisión|
|double|Real	|17 dígitos de precisión|

## 2. Interfaz de stata.
Stata utiliza cinco ventanas que nos permiten obtener información y realizar operaciones. En la Figura 1, se muestran las ventanas de stata y la barra de herramientas. En la ventana de variables, stata mostrara la lista de variables que contiene la base de datos; en la ventana de propiedades, stata muestra una descripción detallada de las propiedades de las variables y una descripción general de las propiedades de la base de datos; en la ventana de comandos, se escriben los comandos que stata va a ejecutar; en la ventana de revisión, stata enumera y guarda los comandos utilizados anteriormente; por último en la ventana de resultados, stata muestra las salidas de los comandos que se han ejecutado.

En la barra de herramientas se encuentran algunos accesos rápidos que nos permiten abrir archivos do-file, log y dta, también permite abrir una ventana para explorar o editar la base que se encuentra cargada.


### Figura 1. Interfaz de stata.
![Video 1 - Interfaz de stata](https://github.com/juancpenaurbina/SDP/blob/master/Github/Interfaz.png)

[Video 1 - Interfaz de stata](https://youtu.be/BmBX1YgWPzc)

## 3. Comandos Básicos

Stata contiene una ayuda que explica como se deben usar los comandos y que opciones soportan. Esta ayuda se obtiene mediante el comando `help`. Escribiendo `help` y el comando del que se desea tener información:

> [help display](https://www.stata.com/manuals13/pdisplay.pdf)

ejecutando la anterior linea de código en stata, se crea una ventana emergente en donde se encuentra la definición del comando, la sintaxis, la manera en que se puede ejecutar el comando desde la barra de herramientas, la descripción, ejemplos, entre otras.

[Video 2 - Comandos Basicos](https://youtu.be/-Ta1pZzTeWw)

En la siguiente tabla se muestran otros comandos básicos

|Comando	|Descripción	|Ejemplo|
|---------------|---------------|-------|
|[help](https://www.stata.com/manuals13/rhelp.pdf)	|Abre una ventana emergente con la ayuda de un comando.	| `help summarize`
|[display](https://www.stata.com/manuals13/pdisplay.pdf)	|Muestra cadenas de texto o expresiones de escalares.	|`display “Hola mundo”`
|[pwd](https://www.stata.com/manuals/dcd.pdf)	|Muestra la ruta del directorio actual.	| `pwd`
|[cd](https://www.stata.com/manuals/dcd.pdf)	|Se utiliza para cambiar el directorio.	| `cd “C:\Users\juanc\Documents\Proyectos”`
|[browse](https://www.stata.com/manuals13/dedit.pdf)|Abre la base de datos en modo lectura.	| `browse`
|[edit](https://www.stata.com/manuals13/dedit.pdf)|Abre la base de datos en modo edición.	| `edit`
|[summarize](https://www.stata.com/manuals13/rsummarize.pdf)|Muestra estadísticas descriptivas de una o varias variables	| `summarize price mpg`
|[tabulate](https://www.stata.com/manuals13/rtabulateoneway.pdf)|Muestra una tabla de frecuencias 	| `tab foreign`
|[use](https://www.stata.com/manuals/duse.pdf)|Abre una base de datos con extensión .dta	| `use “C:\Users\juanc\Documents\Proyectos\auto.dta”`   en este caso se esta indicando que la base se encuentra en la carpeta **proyectos**.
|[keep](https://www.stata.com/manuals13/ddrop.pdf) |Es utilizado para mantener variables u observaciones de interés, eliminando el resto de variables. | `keep mpg weight foreign`
|[generate](https://www.stata.com/manuals13/dgenerate.pdf)|Se utiliza para crear una variable |`generate weight2 = weight^2`
|[replace](https://www.stata.com/manuals13/dgenerate.pdf)| Se utiliza para remplazar contenidos de las variables existentes | `replace rep78 = 0 if rep78 == .`
|[collapse](https://www.stata.com/manuals13/dcollapse.pdf)|crea una base de datos con estadísticas descriptivas a partir de la base de datos cargada actualmente| `collapse (mean) length (sum) weight, by(foreign)` En este caso, genera una base con la media de **length** y la suma de **weight** para los dos grupos de la variable foreign (Domestic, Foreign).
 
## 3. Combinando bases de datos
 
Existen dos tipos de combinaciones en las bases de datos: por un lado, se tiene la unión de dos bases de datos, por ejemplo, cuando se tiene una base de datos con características de las personas y se desea unir las características del hogar al que pertenecen. La segunda combinación se utiliza para añadir observaciones de las mismas variables. Siguiendo el ejemplo anterior, este procedimiento se aplicaría cuando se tienen dos bases de personas de dos ciudades distintas con las mismas variables y se desea obtener de esas dos bases, una sola. En stata estas combinaciones se realizan mediante los comandos merge y append, respectivamente.

[Video 3 - Combinando bases de datos en stata](https://youtu.be/2jT-0UxizgU)

|Comando	|Sintaxis	|Descripción|
|---------------|---------------|-----------|
|[merge](https://www.stata.com/manuals13/dmerge.pdf)|`merge 1:1 variable llave using base de datos` 	|Se utiliza cuando la variable llave es un identificador único en la base master y en la base using|
|[merge](https://www.stata.com/manuals13/dmerge.pdf)	|`merge m:1 variable llave using base de datos`	|Se utiliza cuando la variable llave es un identificador único en la base using, pero no en la master.|
|[merge](https://www.stata.com/manuals13/dmerge.pdf)	|`merge 1:m variable llave using base de datos`	|Se utiliza cuando la variable llave es un identificador único en la base master, pero no en la base using.|
|[merge](https://www.stata.com/manuals13/dmerge.pdf)	|`merge m:m variable llave using base de datos`	|Se utiliza cuando la llave no es un identificador único en ninguna de las dos bases.|
|[append](https://www.stata.com/manuals13/dappend.pdf)|`append using base de datos`	|se utiliza cuando se quiere pegar observaciones de dos bases en las que coinciden las variables. 

## Correlación

Para conocer si dos variables tienen una relación lineal utilizamos el comando `correlate` el cual muestra una matriz de correlaciones para un grupo de variables, en el siguiente ejemplo se muestra la correlación lineal entre las variables **mpg**, **weight**, **price** de la base de datos auto.

`sysuse auto`

`correlate mpg weight price`

|	|mpg |weight|price|
|-------|----|------|------|			
|mpg	|1.0000|               |
|weight	|-0.8072|	1.0000 |
|price	|-0.4686|	0.5386 |	1.0000|

[correlate-stata](https://www.stata.com/manuals13/rcorrelate.pdf)

El coeficiente de correlación oscila entre -1 y 1. El signo negativo indica una relación lineal inversa, por ejemplo la relación entre la variable mpg y weight, entre más pesado sea un vehículo (weight), menor es la distancia que alcanza a recorrer por galón (mpg). por otro lado, un signo positivo representa una relación lineal positiva, esto es, cuando aumenta la variable weight, la variable price también aumenta.  

Mediante un gráfico de dispersión podríamos observar esta relación.

`twoway (scatter mpg weight)`

![scatter mpg weight](https://github.com/juancpenaurbina/SDP/blob/master/Github/scatter%20mpg%20weight.png)

## Regresión lineal

Al tener conocimiento de la relación lineal tan fuerte que presentan las variables mpg y weight (-0.81) y viendo la gráfica anterior, quisiéramos comprobar si existe causalidad. Para esto usamos la regresión lineal para predecir los valores de mpg mediante la variable weight. 

> [help regress](https://www.stata.com/manuals13/rregress.pdf)

`regress mpg weight`


|mpg |Coef. | Std. Err.|t| P>t |[95% Conf. Interval]|
|-------------|-------------|-------------|------|----------|---------------------- |
|      weight |  -.0060087  |   .0005179  |-11.60|  0.000   | -.0070411   -.0049763 |
|       _cons |   39.44028  |  1.614003   | 24.44| 0.000    |  36.22283    42.65774 |

para predecir los valores de mpg explicado por la regresión usamos el comando `predict`

> predict mpg_hat, xb

Para comparar graficamos mpg_hat y mpg contra weight y adicionalmente dibujamos la linea de ajuste:

> twoway (scatter mpg_hat weight, sort) (scatter mpg weight) (lfit mpg weight)

![mpg mpg_hat lfit](https://github.com/juancpenaurbina/SDP/blob/master/Github/grafica%20mpg%20mpg_hat.png)


