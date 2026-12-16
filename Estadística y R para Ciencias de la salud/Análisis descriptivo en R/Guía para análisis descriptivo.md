### En esta actividad aplicaremos los conceptos aprendidos sobre bioestadística descriptiva. Utilizarmos un dataset que contiene información de la expresión de 30 genes en 65 pacientes, cada uno con distintos tipos de tratamiento y características tumorales. 

### El objetivo principal, en primer lugar, se pretende comprobar la normalidad de la distribución de la expresión de los genes para asegurar los supuestos estadísticos necesarios. 

### 1.	Comprobar la normalidad de los genes y realizar una interpretación de los resultados obtenidos:

    Como en el anterior ejercicio, primero instalamos las diferentes librerias si es que no las tenemos instaladas ya.

if (!requireNamespace("dplyr", quietly = TRUE)
  {install.packages("dplyr")}
if (!requireNamespace("gtsummary", quietly = TRUE)
  {install.packages("gtsummary")}
if (!requireNamespace("gt", quietly = TRUE)
  {install.packages("gt")}
if (!requireNamespace("nortest", quietly = TRUE)
  {install.packages("nortest")}

    Llamamos a las siguientes librerias: dplyr, para poder trabajar con datasets.
    
library(dplyr)

    gtsummary, para poder trabajar y realizar tablas comparativas.
    
library(gtsummary)

    gt nos permite trabajar con tablas de forma diferente a gtsummary.

library(gt) # Tabla

    Por último, nortest nos permite aplicar el test Anderson-Darling, ya que algunos de los tests no están por defecto entre las funciones de R.

library(nortest) 

    Seteamos el directorio de trabajo, en el que tendremos nuestro dataset.

setwd("C:/Users/chema/Desktop/Master bioinformatica/Estadística y R para Ciencias de la Salud/Actividad 2/mubio02_act2")

    Leemos nuestro dataset y lo metemos en una variable

df <- read.csv("MUBioinfo_dataset_genes_oct2025.csv")

    Como solo nos hacen falta los genes, y en el dataset están llamados como "AQ_nombre_del_gen", seleccionaremos todos los genes que empiezan por "AQ", haciendo el dataset mas pequeño y centrandonos solo en los datos correspondientes a los genes.

genes <- df %>% select(starts_with("AQ"))

    Además también meteremos los nombres de los genes en una variable llamada variable genes, esto ahora es una lista que contiene todos los nombres de los genes.

genes.names <- variable.names(genes)


##                   Test Shapiro-Wilk n<=30                   


    Ya que estamos trabajando con 30 genes, podemos usar el test de normalidad de Saphiro-Wilk para datasets con 30 muestras o menos. Ya que, tras el test de Saphiro-Wilk podemos obtener muchos datos, crearemos una serie de vectores vacios en las que luego meteremos nuestos datos obtenidos del test.

Gen <- c()
p_valor <- c()
Método <- c()
Interpretación <- c()

        Hacemos un bucle for con la longitud de los nombre de los genes (1:30) y utilizamos el dataset genes para evaluar la normalidad de sus datos.

for (i in 1:length(genes.names)){

        Hacemos el test Shaphiro-Wilk sobre los genes y metemos el resultado en la variable genes.shapiro, con todos los datos que tiene.
  
  genes.shapiro <- shapiro.test(genes[[genes.names[i]]])

          Nombramos cada uno de los genes de la variable genes.shapiro con la variable de genes.names que teníamos.
          
  genes.shapiro$data.name <- genes.names[i]

        Y esos nombres los metemos en el vector Gen.
          
  Gen[genes.names[i]] <- genes.shapiro$data.name

        Además apuntamos el p_valor de cada gen.
  
  p_valor[genes.names[i]] <- genes.shapiro$p.value

        Y el método que se ha utilizado.
  
  Método <- genes.shapiro$method
  
        También apuntaremos si el test de normalidad da paramétrico o no paramétrico para cada uno de los genes atendiendo a la distribución de los mismos, se usará un p-valor de referencia de 0.05.
  
  if (p_valor[genes.names[i]] < 0.05) {
    Interpretación[genes.names[i]] <- "No paramétrico"
  }
  if (p_valor[genes.names[i]] > 0.05) {
    Interpretación[genes.names[i]] <- "Paramétrico"
  }
}

        Una vez tengamos el nombre de cada gen, el método que se ha usado, el p-valor obtenido y su interpretación, se meterá todo en un data.frame para representarlo todo en una tabla posteriormente.

Shap <- data.frame(Gen, Método, p_valor, Interpretación)

        Usamos la librería "gt" para meter representar nuestras variables del data.frame.

Shap  %>% gt() %>%

    Se pondrán además dos pies de tabla para explicar dos parámetros. Uno de ellos se usará en el método de normalización usado y el otro con la interpretación que se usará para ver si estamos ante una variable con distribución normal o no.

  tab_footnote(
  footnote = "Método de normalización usado", 
  locations = cells_column_labels(columns = Método)) %>%
  tab_footnote(footnote = "Según el p_valor obtenido en la prueba de Shapiro-Wilk, interpretamos si la variable es parámetrica o no paramétrica", 
               locations = cells_column_labels(columns = Interpretación))


<img src=https://github.com/JoseM-SevAv/Portfolio-de-Jos-Mar-a-Sevilla-Avenda-o/blob/main/images/Shapiro-Wilk.png>

        Hacemos lo mismo para el test Anderson-Darling para datasets entre 20 y 1000 variables para tener una segunda opinión

          Test Anderson-Darling para n>20, n<1000          


Gen <- c()
Método <- c()
p_valor <- c()
Interpretación <- c()


for (i in 1:length(genes.names)){
  
  genes.ad <- ad.test(genes[[genes.names[i]]])
  genes.ad$data.name <- genes.names[i]
  Gen[genes.names[i]] <- genes.ad$data.name
  estadistica[genes.names[i]] <- genes.ad$statistic
  p_valor[genes.names[i]] <- genes.ad$p.value
  Método <- genes.ad$method
  
  if (p_valor[genes.names[i]] < 0.05) {
    Interpretación[genes.names[i]] <- "No paramétrica"
  }
  if (p_valor[genes.names[i]] > 0.05) {
    Interpretación[genes.names[i]] <- "Variable paramétrica"
  }
}

ad <- data.frame(Gen, Método, p_valor, Interpretación)

ad %>% gt() %>%
tab_footnote(
  footnote = "Método de normalización usado", 
  locations = cells_column_labels(columns = Método)) %>%
  tab_footnote(footnote = "Según el p_valor obtenido en la prueba de Anderson-Darling, interpretamos si la variable es parámetrica o no paramétrica", 
               locations = cells_column_labels(columns = Interpretación))

<img src=https://github.com/JoseM-SevAv/Portfolio-de-Jos-Mar-a-Sevilla-Avenda-o/blob/main/images/anderson-darling.png>

#### En este caso podemos observar que ninguno de los genes sigue una distribución normal. 

#### Para comprobar esto, hemos usado una prueba de normalidad Anderson-Darling, la cual se recomienda usar cuando tenemos entre 20 y 1000 observaciones (65 en este caso, las cuales se corresponden con el número de pacientes). Al igual que muchas pruebas de normalidad, usamos un intervalo de confianza de 0.05 (p-value < 0.05). En todos los casos observados se ha obtenido un intervalo de confianza mucho menor a 0.05, con estos valores rechazamos la hipótesis nula de que las variables genes sigan una distribución normal.

#### Por lo tanto, se asumirá que estas variables no se ajustan a criterios paramétricos. Para realizar un estudio estadístico sobre estos datos se usarán cálculos de estadística no paramétrica. Como veremos más adelante, no se pueden usar medias como la media aritmética o la medida de la dispersión por medio de la desviación estándar, ya que las observaciones de los datos no siguen una distribución continua en forma de campana simétrica. En su lugar se usarán otro tipo de cálculos para estadística no paramétrica.

### 2.	Calcular y analizar estadísticas descriptivas de los valores sin transformar (media + desviación estándar si son paramétricas, mediana + rango intercuartílico (p25-p75) si no lo son) de las variables bioquímicas, síntomas, sociodemográficas y de los genes:

        Todas las variables a las que hace referencia este ejercicio son numéricas, por lo que cogeremos todas las variables numéricas del dataset y las metemos en una variable.

nums.df <- select_if(df, is.numeric) 

        La única variable que no hace falta analizar es el id, por lo que la eliminaremos del dataset.

nums.df$id <- NULL

        Nos prepararemos para hacer un test de normalidad de Anderson-Darling, primero apuntamos los nombres de las variables.

categorias <- variable.names(nums.df)

        Preparamos variables con listas vacías y las llenamos con los datos del test de Anderson-Darling.

df.p_val <- c()
df.mediana <- c()
df.media <- c()
df.cuartil <- c()
df.ds <- c()
cats.par <- c()
cats.nopar <- c()

        Como tenemos que calcular diferentes estadísticas descriptivas según si la variable es paramétrica o no paramétrica, se hará un bucle for y se separarán las variables en paramétricas y no paramétricas mediante el condicional if.

for (i in 1:length(categorias)){{
  df.ad <- ad.test(nums.df[[categorias[i]]])
  df.ad$data.name <- categorias[i]
  df.p_val[categorias[i]] <- df.ad$p.value
  if (df.p_val[categorias[i]] < 0.05) {
    cats.nopar[categorias[i]] <- df.ad$data.name
    df.mediana[categorias[i]] <- median(nums.df[[categorias[i]]])
    df.cuartil[categorias[i]] <- IQR(nums.df[[categorias[i]]])
  }
  if (df.p_val[categorias[i]] > 0.05) {
    cats.par[categorias[i]] <- df.ad$data.name
    df.ds[categorias[i]] <- sd(nums.df[[categorias[i]]])
    df.media[categorias[i]] <- mean(nums.df[[categorias[i]]])
  }}}

        Se separan las categorías paramétricas y no paramétricas para poder etiquetarlas después.

cat("Las variables paramétricas son:", cats.par)
cat("Las variables no paramétricas son:", cats.nopar)

<img src=https://github.com/JoseM-SevAv/Portfolio-de-Jos-Mar-a-Sevilla-Avenda-o/blob/main/images/categorias%20parametricas.png>

#### Tras ver la distribución de los datos de los genes por medio del test de normalidad de Anderson-Darling para ver si las diferentes variables son paramétricas o no, vemos que solo 6 de ellas lo son. Como hemos podido observar antes, ninguno de los genes es considerado como variable paramétrica.

### •	En función del tratamiento (1er nivel) y de la extensión tumoral (2º nivel), crea una tabla descriptiva únicamente con las variables de genes.

### Test Wilcoxon por tratamiento y extensión tumoral.

        Creamos una tabla descriptiva solo para las variables de los genes en el apartado de tratamiento y extensión, podemos usar la opción de "starts_with()" para llevarlo a cabo.

genes <- df %>% select(tratamiento, extension, starts_with("AQ"))

        Usaremos una test Wilcoxon para muestras pareadas para ver si hay diferencias en la expresión génica de los genes en función de si son tratados con el fármaco o con placebo, y según si el tumor es metastásico o localizado. Esta vez usaremos la función de "tbl_strata()" para crear la tabla, ya que los datos se separarán en función del tratamiento, y despues de la extensión. Marcamos primero la separación mediante tratamiento con "strata= tratamiento"

tabla <-  genes %>% tbl_strata(strata= tratamiento, .tbl_fun = ~.x %>%

       Después marcaremos la segunda separación, que será sobre la que se realizará el test Wilcoxon para muestras pareadas, le indicamos que solo queremos un dígito de decimales con "digits=", las funciones estadísticas que se buscan, como ya hemos dicho antes y teniendo en cuenta que tratamos con variables no paramétricas, serán la mediana y el rango intercuartílico, lo añadimos con "statistic=".
        
tbl_summary(by= extension, digits = list(all_continuous() ~ c(1,1)),statistic = all_continuous() ~"{median} ({IQR})") %>%
               
        Por último añadimos el p-valor. Por defecto este p-valor se saca en función del test Wilcoxon para muestras pareadas.
               
add_p())

        Llamamos a la tabla.

tabla


<img src=https://github.com/JoseM-SevAv/Portfolio-de-Jos-Mar-a-Sevilla-Avenda-o/blob/main/images/tabla_descriptiva.png>

#### Para hacer los cálculos bioestadísticos, como ya hemos mencionado antes, no podemos usar la media aritmética y la desviación estándar. En su lugar usaremos la mediana para ver el valor exacto al cual tienden la mayoría de observaciones, y mediremos el grado de dispersión de los datos por medio del rango intercuartílico.

#### Usaremos la prueba de hipótesis de Wilcoxon para muestras pareadas. En nuestro caso haremos 2 separaciones, las cuales serán en función del tratamiento utilizado, y dentro de esto, en función de la extensión tumoral, obteniendo de esta forma 4 clasificaciones de los datos. Para ver si estas variables pareadas siguen la misma tendencia central.

#### Aquí podemos encontrar 3 variantes en los diferentes genes:

#### - Aquellos cuya tendencia central de los datos es diferente, es decir, se rechaza la hipótesis nula de que no haya diferencias (p-value < 0.05). Esto se puede interpretar como, independientemente de que haya habido tratamiento o no, los genes se expresan diferente en función de la extensión tumoral que tenga el paciente. Aquí encontramos ACTB o B2M entre otros.
#### - Aquellos cuya tendencia central de los datos es diferente solo cuando son tratados con placebo, es decir, se rechaza la hipótesis nula de que no haya diferencias (p-value < 0.05) con el placebo, pero se acepta en caso de haber sido tratados. Esto se puede interpretar como que el tratamiento ha hecho efecto sobre estos grupos de genes. Estas similitudes en la expresión génica entre pacientes con extensión tumoral localizada y metastásica cuando los pacientes se tratan, pero que no aparecen cuando no se tratan las encontramos en los genes BRCA1 y BRCA2 entre otros.
#### - Por último encontramos aquellos genes que independientemente del tratamiento, no se observan diferencias en la tendencia central de su expresión génica en entre los pacientes con extensión tumoral localizada y metastásica, se aceptan sus hipótesis nulas de que no haya diferencias (p-value > 0.05). Sin embargo, podemos encontrar un rango intercuartílico muy alto en comparación a la mediana, mostrandonos un amplo grado de dispersión. Este problema se podría solucionar con mas observaciones en otros pacientes. Aquí encontramos AKT1 y MYC entre otros.


### •	En función de la edad en 2 categorías según la mediana (categoría 1: edad <percentil 50 de edad; categoría 2: edad >=percentil 50 de edad), crea una tabla descriptiva únicamente con las variables de genes.

### Test Wilcoxon por edad.

        Queremos ver si hay algún tipo de diferencia en la expresión de los genes en función de la edad del individuo, para ello seleccionaremos la categoría de la edad y las variables de los genes.

        Para realizar este apartado usamos las variables de los genes en la categoría de la edad edad. 

genes2 <- df %>% select(edad, starts_with("AQ"))

        Ya que queremos hacer un percentil 50, se hará en función de la mediana, se realizará la mediana con la función "median()"

edad.media <- median(genes2$edad)

        La categoría edad se dividirá en 2 con la función "mutate", de modo que si tienen una edad por encima de la mediana pertenecerán a un percentil 50 y si tienen menos al otro, estas subcategorías se llamaran "Edad_cat ≥ percentil 50" y "Edad_cat < percentil 50", esto se mete en la variable edades.

genes2 <- genes2 %>%
  mutate(edades = if_else(edad >= edad.media, "Edad_cat ≥ percentil 50", "Edad_cat < percentil 50"))

        Una vez tenemos estas sub-categorías nuevos eliminamos la categoría edad asignandole NULL.

genes2$edad <- NULL

        En este caso como solo hay que separar por la variable edades, es decir, una sola categoría, usaremos la función "tbl_summary", el resto permanecerá igual, mismos "digits=" y mismos "statistic=", se le añadirá el p-valor del test de muestras pareadas de Wilcoxon

tabla2 <-  genes2  %>% tbl_summary(by = edades, digits = list(all_continuous() ~ c(1,1)), statistic = all_continuous() ~"{median} ({IQR})") %>%
  add_p()

tabla2

<img src=https://github.com/JoseM-SevAv/Portfolio-de-Jos-Mar-a-Sevilla-Avenda-o/blob/main/images/tabla_descriptiva2.png>

#### Al igual que con la anterior tabla, aquí veremos como se comportan los genes en función de la edad de la población, separando aquello con mayor edad de aquellos con menor edad, para ver si la edad es un factor importante en la expresión génica.

#### Al igual que antes usaremos el test de Wilcoxon para muestras pareadas a partir de los cálculos estadísticos de la mediana y el rango intercuartílico. 

#### Aquí encontramos 2 tipos de resultados:
#### - Aquellos cuya tendencia central no presenta diferencias en la expresión génica en función de la edad, este tipo de resultados se encuentra en la inmensa mayoría de genes. Aquí aceptaríamos la hipótesis nula de que no hay diferencias en función de la edad (p-value > 0.05). Sin embargo, si nos fijamos en los resultados vemos que las medianas obtenidas son muy diferentes y sus rangos intercuartílicos muy altos, lo que nos muestra un rango de dispersión muy amplio en los resultados de los genes. Una medida para solucionar este error podría ser realizar el estudio con más observaciones. 
#### - Aquellos cuya tendencia central si presenta diferencias en la expresión génica en función de la edad. Aquí rechazaríamos la hipótesis nula de que no hay diferencias en función de la edad (p-value < 0.05). Aunque aquí encontramos el mismo problema que en el otro grupo: las medianas si que son diferentes, pero el rango intercuartílico es muy grande.
