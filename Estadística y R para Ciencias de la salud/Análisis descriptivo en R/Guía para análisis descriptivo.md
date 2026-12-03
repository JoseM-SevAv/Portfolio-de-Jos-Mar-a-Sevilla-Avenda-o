### En esta actividad se aplicarán los conceptos aprendidos sobre bioestadística descriptiva. Utilizarás un dataset que contiene información de la expresión de 40 genes en 65 pacientes, cada uno con distintos tipos de tratamiento y características tumorales. El objetivo principal, en primer lugar, se pretende comprobar la normalidad de la distribución de la expresión de los genes para asegurar los supuestos estadísticos necesarios. Luego, se calcularán los descriptivos de la base de datos (variables bioquímicas, síntomas, variables sociodemográficas y de los genes) en: 1) función del tratamiento y del tipo de extensión tumoral; 2) según la edad categorizando por la mediana. En la tabla descriptiva, tendrás que reflejar las medias y desviaciones estándar en caso de ser datos paramétricos o medianas y rangos intercuartílicos si son datos no paramétricos. Por último, en la tabla se tendrá que reflejar el valor P que hace referencia al contraste de hipótesis correspondiente a cada una de las variables de la tabla descriptiva para determinar si existen diferencias significativas entre el tratamiento y de la extensión tumoral.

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

#################################################################
##                   Test Shapiro-Wilk n<=30                   ##
#################################################################

    Ya que estamos trabajando con 30 genes, podemos usar el test Saphiro-Wilk para datasets con 30 muestras o menos. Ya que, tras el test de Saphiro-Wilk podemos obtener muchos datos, crearemos una serie de listas vacias en las que luego meteremos nuestos datos obtenidos del test.

Gen <- c()
estadistica <- c()
p_valor <- c()
Método <- c()
Interpretación <- c()

# Creamos una serie de vectores vacios y los introducimos en variables que usaremos mas tarde

for (i in 1:length(genes.names)){
  
  # Hacemos un bucle for con la longitud de los nombre de los genes (1:30)
  
  genes.shapiro <- shapiro.test(genes[[genes.names[i]]])
  genes.shapiro$data.name <- genes.names[i]
  Gen[genes.names[i]] <- genes.shapiro$data.name
  p_valor[genes.names[i]] <- genes.shapiro$p.value
  Método <- genes.shapiro$method
  
  # Hacemos un test de normalidad de shapiro-Wilk con el data.frame de los genes.
  # Cambiamos los nombres de los resultados del test shapiro por los nombre de los genes,
  # Introducimos cada una de las variables del test en los vectores que hemos creado previamente.
  
  if (p_valor[genes.names[i]] < 0.05) {
    Interpretación[genes.names[i]] <- "No paramétrico"
  }
  if (p_valor[genes.names[i]] > 0.05) {
    Interpretación[genes.names[i]] <- "Paramétrico"
  }
}

# Interpretamos los resultados en función de si son o no paramétricos, y para ello usamos el p_value.

Shap <- data.frame(Gen, Método, p_valor, Interpretación)

# Metemos nuestras variables en un data.frame de nombre Shap

Shap  %>% gt() %>%

# Con la librería gt creamos una tabla a partir del data.frame obtenido

  tab_footnote(
  footnote = "Método de normalización usado", 
  locations = cells_column_labels(columns = Método)) %>%
  tab_footnote(footnote = "Según el p_valor obtenido en la prueba de Shapiro-Wilk, interpretamos si la variable es parámetrica o no paramétrica", 
               locations = cells_column_labels(columns = Interpretación))

# Especificamos los pies de tabla con tab_footnote, que nos permite etiquetar con un número 
# algunos datos de nuestro data.frame, y poner un pie de tabla abajo explicando dichas etiquetas.

#################################################################
##           Test Anderson-Darling para n>20, n<1000           ##
#################################################################

Gen <- c()
Método <- c()
p_valor <- c()
Interpretación <- c()


for (i in 1:length(genes.names)){
  
  # Hacemos un bucle for con la longitud de los nombre de los genes (1:30)
  
  genes.ad <- ad.test(genes[[genes.names[i]]])
  genes.ad$data.name <- genes.names[i]
  Gen[genes.names[i]] <- genes.ad$data.name
  estadistica[genes.names[i]] <- genes.ad$statistic
  p_valor[genes.names[i]] <- genes.ad$p.value
  Método <- genes.ad$method
  
  # Hacemos un test de normalidad de shapiro-Wilk con el data.frame de los genes.
  # Cambiamos los nombres de los resultados del test shapiro por los nombre de los genes,
  # Introducimos cada una de las variables del test en los vectores que hemos creado previamente.
  
  if (p_valor[genes.names[i]] < 0.05) {
    Interpretación[genes.names[i]] <- "No paramétrica"
  }
  if (p_valor[genes.names[i]] > 0.05) {
    Interpretación[genes.names[i]] <- "Variable paramétrica"
  }
}

# Interpretamos los resultados en función de si son o no paramétricos, y para ello usamos el p_value.

ad <- data.frame(Gen, Método, p_valor, Interpretación)

# Metemos nuestras variables en un data.frame de nombre ad

ad %>% gt() %>%

# Con la librería gt creamos una tabla a partir del data.frame obtenido

tab_footnote(
  footnote = "Método de normalización usado", 
  locations = cells_column_labels(columns = Método)) %>%
  tab_footnote(footnote = "Según el p_valor obtenido en la prueba de Shapiro-Wilk, interpretamos si la variable es parámetrica o no paramétrica", 
               locations = cells_column_labels(columns = Interpretación))

# Especificamos los pies de tabla con tab_footnote, que nos permite etiquetar con un número 
# algunos datos de nuestro data.frame, y poner un pie de tabla abajo explicando dichas etiquetas.
