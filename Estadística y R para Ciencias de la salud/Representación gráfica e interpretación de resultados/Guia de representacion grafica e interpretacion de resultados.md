### En esta actividad se realizarán una serie de ejercicios entorno a la representación gráfica de los resultados obtenidos a partir de una base de datos de Excel (archivo .csv). Dicho dataset contiene información de la expresión de 40 genes en 65 pacientes con cáncer de mama, cada uno con distintos tipos de tratamiento y características tumorales. Además, se hará una interpretación de los resultados tras la representación de los mismos.

### Para realizar estos ejercicios se usarán las siguentes librerías: ggplot2, patchwork, pheatmap, ComplexHeatmap, dplyr. Se usará el siguiente código para llamarlas:

    En el caso de que las librerías no estén instaladas anteriormente se usará el siguiente código, el cual no tiene ninguna repercusión si las librerías han sido instaladas con anterioridad. 
    
    "requireNamespace" sirve para cargar o descargar los nombres de los objetos, o en este caso librerías. Si la librería no se encuentra se instalará el paquete o librería correspondiente.

    "ggplot2" nos permite realizar representaciones gráficas de los datos con amplia variedad de opciones.

if (!requireNamespace("ggplot2", quietly = TRUE))
  install.packages("ggplot2")
  
    "patchwork" nos permite juntar varios gráficos hechos mediante la librería "ggplot2" y juntarlos para mostrar diferencias entre los diferentes gráficos.

if (!requireNamespace("patchwork", quietly = TRUE))
  install.packages("patchwork")

    "pheatmap" nos permite hacer heatmaps.

if (!requireNamespace("pheatmap", quietly = TRUE))
  install.packages("pheatmap")

    Entre las librerías de "BiocManager", nosotros usaremos "ComplexHeatmap", el cual también nos permite hacer heatmaps de forma diferente a como se nos mostraría con la librería "pheatmap".

if (!requireNamespace("BiocManager", quietly = TRUE))
  install.packages("BiocManager")
  BiocManager::install("ComplexHeatmap")

    "dplyr" por otra parte nos permite trabajar con dataframes para extraer los datos que buscamos.

if (!requireNamespace("dplyr", quietly = TRUE))
  install.packages("dplyr")

    Una vez instalados los diferentes paquetes y librerías, las llamaremos para usarlas con el comando "library".

library(ggplot2)
library(patchwork)
library(pheatmap)
library(ComplexHeatmap)
library(dplyr)

    Para trabajar con nuestro dataset primero debemos movernos al directorio de trabajo donde está el dataset, esto se hace con "setwd"

setwd("C:/Users/chema/Desktop/Master bioinformatica/Estadística y R para Ciencias de la Salud/mubio02_act1 (2)/")

    Luego podemos leer nuestro dataset .csv con "read.csv", el separador es por defecto una coma, por lo que con otro tipo de csv tendremos que tener en cuenta que tipo de separador se usa. Se meterá el dataset en la variable "df".

df <- read.csv("MUBioinfo_dataset_genes_oct2025.csv")

### 1.	Ten en cuenta los siguientes genes: "AQ_ESR1", "AQ_HER2", "AQ_BRCA1", "AQ_BRCA2", "AQ_MKI67", "AQ_GATA3", "AQ_FOXA1", "AQ_CCND1", "AQ_CDH1", "AQ_TP53":
### •	Para responder este ejercicio, apóyate en un diagrama de cajas en el que visualices por cada expresión de gen 2 cajas: 1 para trata y otro para tratB.

    Para este ejercicio usaremos el dataset y haremos diagramas de cajas de cada uno de los genes, en nuestro caso en el eje x tendremos en cuenta el tratamiento, que será fármaco y placebo, y se diferenciará en función de estos. A cada uno de las opciones que queramos añadir al "ggplot" se le pondrá un símbolo de suma, ya que de normal se hace un gráfico de puntos.

PA <- ggplot(df, aes(x = tratamiento, y = AQ_esr1, fill = tratamiento)) + 
  
    Seleccionamos que queremos hacer un diagrama de cajas con "geom_boxplot", y pintaremos los outliers de negro y les damos un tamaño con "outlier.size" y "outlier.color" respectivamente.

  geom_boxplot(outlier.color = "black", outlier.size = 1) + 
  
    Podemos nombrar tanto el título del gráfico como los ejes con "labs".
  
  labs(title = "Expresión génica del gen AQ_ESR1", 
       x = "Tratamiento", y="Expresión génica") +
  
     Añadimos una escala continua al eje Y en todos los gráficos con scale_y_continuous, ya que el máximo será 1 y el mínimo 0.
  
  scale_y_continuous(breaks = c(0,0.5,1)) + 
  
    Le damos un estilo sencillo "theme_minimal"
  
  theme_minimal() +
  
    Ajustamos el tamaño de letra del título con "theme(title = element_text", ejes x e y con "theme(axis.title = element_text", y también retiramos la leyenda con "legend.position = "none"". En una imagen donde tenemos que juntar varios gráficos la leyenda solo nos quita espacio.
  
  theme(axis.title = element_text(size = 6,
                                  color = "black",
                                  face = "bold"),
        title = element_text(size = 6,
                             color = "black",
                             face = "bold"),
        legend.position = "none") +
        
    Pintamos de forma manual ambos resultados (placebo y fármaco) con "scale_color_manual", los "values" deben ser una lista de colores.

  scale_color_manual(values = c("pink", "blue")) + 
  
    Añadimos una línea visual al límite de cada bigote con "stat_boxplot(geom = "errorbar"".
  
  stat_boxplot(geom = "errorbar", width = 0.25) 

    Para ver el resultado de todo el código, puesto que todo esto lo hemos guardado en la variable "PA", solo tenemos que escribir "PA" (sin comillas) en el terminal y pulsar Enter.

    Haremos la misma representación gráfica para cada uno de los genes.

PB <- ggplot(df, aes(x = tratamiento, y = AQ_her2, fill = tratamiento)) +
  geom_boxplot(outlier.color = "black", outlier.size = 1) +
  labs(title = "Expresión génica del gen AQ_HER2", x = "Tratamiento", y="Expresión génica") +
  theme_minimal() +
  scale_y_continuous(breaks = c(0,0.5,1)) +
  theme(axis.title = element_text(size = 6,
                                  color = "black",
                                  face = "bold"),
        title = element_text(size = 6,
                             color = "black",
                             face = "bold"),,
        legend.position = "none") +
  scale_color_manual(values = c("pink", "blue")) +
  stat_boxplot(geom = "errorbar", width = 0.25)
  
PC <- ggplot(df, aes(x = tratamiento, y = AQ_brca1, fill = tratamiento)) +
  geom_boxplot(outlier.color = "black", outlier.size = 1) +
  labs(title = "Expresión génica del gen AQ_BRCA1", x = "Tratamiento", y="Expresión génica") +
  scale_y_continuous(breaks = c(0,0.5,1)) +
  theme_minimal() +
  theme(axis.title = element_text(size = 6,
                                  color = "black",
                                  face = "bold"),
        title = element_text(size = 6,
                             color = "black",
                             face = "bold"),,
        legend.position = "none") +
  scale_color_manual(values = c("pink", "blue")) +
  stat_boxplot(geom = "errorbar", width = 0.25)
  
PD <- ggplot(df, aes(x = tratamiento, y = AQ_brca2, fill = tratamiento)) +
  geom_boxplot(outlier.color = "black", outlier.size = 1) +
  labs(title = "Expresión génica del gen AQ_BRCA2", x = "Tratamiento", y="Expresión génica") +
  scale_y_continuous(breaks = c(0,0.5,1)) +
  theme_minimal() +
  theme(axis.title = element_text(size = 6,
                                  color = "black",
                                  face = "bold"),
        title = element_text(size = 6,
                             color = "black",
                             face = "bold"),,
        legend.position = "none") +
  scale_color_manual(values = c("pink", "blue")) +
  stat_boxplot(geom = "errorbar", width = 0.25)
  
PE <- ggplot(df, aes(x = tratamiento, y = AQ_mki67, fill = tratamiento)) +
  geom_boxplot(outlier.color = "black", outlier.size = 1) +
  labs(title = "Expresión génica del gen AQ_MKI67", x = "Tratamiento", y="Expresión génica") +
  scale_y_continuous(breaks = c(0,0.5,1)) +
  theme_minimal() +
  theme(axis.title = element_text(size = 6,
                                  color = "black",
                                  face = "bold"),
        title = element_text(size = 6,
                             color = "black",
                             face = "bold"),,
        legend.position = "none") +
  scale_color_manual(values = c("pink", "blue")) +
  stat_boxplot(geom = "errorbar", width = 0.25)
  
PF <- ggplot(df, aes(x = tratamiento, y = AQ_gata3, fill = tratamiento)) +
  geom_boxplot(outlier.color = "black", outlier.size = 1) +
  labs(title = "Expresión génica del gen AQ_GATA3", x = "Tratamiento", y="Expresión génica") +
  scale_y_continuous(breaks = c(0,0.5,1)) +
  theme_minimal() +
  theme(axis.title = element_text(size = 6,
                                  color = "black",
                                  face = "bold"),
        title = element_text(size = 6,
                             color = "black",
                             face = "bold"),,
        legend.position = "none") +
  scale_color_manual(values = c("pink", "blue")) +
  stat_boxplot(geom = "errorbar", width = 0.25)
  
PG <- ggplot(df, aes(x = tratamiento, y = AQ_foxa1, fill = tratamiento)) +
  geom_boxplot(outlier.color = "black", outlier.size = 1) +
  labs(title = "Expresión génica del gen AQ_FOXA1", x = "Tratamiento", y="Expresión génica") +
  scale_y_continuous(breaks = c(0,0.5,1)) +
  theme_minimal() +
  theme(axis.title = element_text(size = 6,
                                  color = "black",
                                  face = "bold"),
        title = element_text(size = 6,
                             color = "black",
                             face = "bold"),,
        legend.position = "none") +
  scale_color_manual(values = c("pink", "blue")) +
  stat_boxplot(geom = "errorbar", width = 0.25)
  
PH <- ggplot(df, aes(x = tratamiento, y = AQ_ccnd1, fill = tratamiento)) +
  geom_boxplot(outlier.color = "black", outlier.size = 1) +
  labs(title = "Expresión génica del gen AQ_CCND1", x = "Tratamiento", y="Expresión génica") +
  scale_y_continuous(breaks = c(0,0.5,1)) +
  theme_minimal() +
  theme(axis.title = element_text(size = 6,
                                  color = "black",
                                  face = "bold"),
        title = element_text(size = 6,
                             color = "black",
                             face = "bold"),,
        legend.position = "none") +
  scale_color_manual(values = c("pink", "blue")) +
  stat_boxplot(geom = "errorbar", width = 0.25)
  
PI <- ggplot(df, aes(x = tratamiento, y = AQ_cdh1, fill = tratamiento)) +
  geom_boxplot(outlier.color = "black", outlier.size = 1) +
  labs(title = "Expresión génica del gen AQ_CDH1", x = "Tratamiento", y="Expresión génica") +
  scale_y_continuous(breaks = c(0,0.5,1)) +
  theme_minimal() +
  theme(axis.title = element_text(size = 6,
                                  color = "black",
                                  face = "bold"),
        title = element_text(size = 6,
                             color = "black",
                             face = "bold"),,
        legend.position = "none") +
  scale_color_manual(values = c("pink", "blue")) +
  stat_boxplot(geom = "errorbar", width = 0.25)
  
PJ <- ggplot(df, aes(x = tratamiento, y = AQ_tp53, fill = tratamiento)) +
  geom_boxplot(outlier.color = "black", outlier.size = 1) +
  labs(title = "Expresión génica del gen AQ_TP53", x = "Tratamiento", y="Expresión génica") +
  scale_y_continuous(breaks = c(0,0.5,1)) +
  theme_minimal() +
  theme(axis.title = element_text(size = 6,
                                  color = "black",
                                  face = "bold"),
        title = element_text(size = 6,
                             color = "black",
                             face = "bold"),
        axis.text.x = element_text(size = 6,
                                   color = "black",
                                   face = "bold"),
        axis.text.y = element_text(size = 6,
                                   color = "black",
                                   face = "bold"),
        legend.position = "none") +
  scale_color_manual(values = c("pink", "blue")) +
  stat_boxplot(geom = "errorbar", width = 0.25)

    Una vez tengamos los diferentes gráficos los unimos todos en uno solo con la librería "patchwork". Podemos configurar como queremos que se vean nuestros gráficos con "plot_layout".

PlotS <- PA + PB + PC + PD + PE + PF + PG + PH + PI + PJ + plot_layout(nrow =4, ncol=3)

    Por último llamamos a la variable PlotS para ver el resultado.
    
PlotS

<img src=https://github.com/JoseM-SevAv/Portfolio-de-Jos-Mar-a-Sevilla-Avenda-o/blob/main/images/expresion%20genica.png>

###  1.1 ¿Qué interpretación sacas de la distribución de la expresión de los genes cuando los comparamos por tipo de tratamiento? (mínimo 150 palabras de extensión).

#### En los diferentes gráficos observamos que el fármaco disminuye la expresión de los genes problema mientras que el no-tratamiento del paciente o tratamiento con placebo no afecta a sus niveles de expresión génica, de esta forma se mantienen altos. En todos los casos tratados con fármaco podemos ver que la expresión génica está en un mínimo, sin apenas varianza, mientras que en los pacientes tratados con placebo podemos observar una varianza considerable en la expresión, la varianza del placebo se puede explicar por la diferencia de expresión génica entre diversos miembros de la población.
#### Investigando un poco más podemos ver que la función de los genes problema se relacionan con las funciones de proliferación celular, diferenciación, transcripción, regulación del ciclo celular, etc...
#### Podría decirse que las funciones están relacionadas principalmente con la proliferación celular, y que el fármaco puede tratarse de algún remedio experimental contra un cáncer, ya que a una parte de la población se le ha administrado placebo.
    
### 2.	Ten en cuenta los siguientes parámetros bioquímicos para toda la población: "glucosa", "leucocitos", "linfocitos", "neutrofilos", "chol", "hdl", "hierro", "igA", "igE", "igG", "igN", "ldl", "pcr", "transferrina", "trigliceridos", "cpk":
### •	Para responder este ejercicio, apóyate en un histograma en el que se visualice la frecuencia de cada variable, utilizando aproximadamente 30 bins (a mayor bins, mayor número de barras).

        La variable que usamos es la misma, "df". Como en este caso usamos histogramas se hacen algunas variaciones. Llamamos a la función para hacer gráficos ggplot, en este caso la única variable es glucosa.

Glu <- ggplot(df, aes(glucosa)) + 

        La opción "aes(y=..density..)" le da al histograma la posibilidad de añadir líneas de tendencia con "geom_density" que se ajusten bien a la tendencia de la gráfica. Además especificamos una anchura de banda de 5, 30 bandas, color "lightgreen" y contorno "black".
        
  geom_histogram(aes(y=..density..), binwidth = 5, bins = 30, color = "black", fill = "lightgreen") + 

        Añadimos también dos líneas, una para un límite por abajo y otro por encima, todo lo que no entre en estos límites son considerados valores de glucosa anormales.

  geom_vline(xintercept = c(70,100),
             linetype = 1,
             color = 2,
             linewidth = 1)+

        Ponemos las líneas un poco más atrás por el grosor de las mismas, parecerán que están a los valores que les corresponde.

  annotate("text", x=67, y=0.025, label="Límite bajo = 70 mg/dL", angle=90, size = 2.5)+
  annotate("text", x=97, y=0.025, label="Límite alto = 100 mg/dL", angle=90, size = 2.5)+
  
        Añadimos, como en el apartado anterior, nombre al título, eje Y, y eje X.

  labs(title = "Distribución poblacional de glucosa en sangre", x = "Glucosa (mg/dL)", y="Tendencia en la población") + 
  
        Le añadimos un estilo suave.
        
  theme_minimal() + 
  
          Por último añadimos la línea de tendencia de color azul.
  
  geom_density(aes(glucosa), color = "blue", linewidth = 1)

        Por último llamamos a la variable para ver la gráfica.

Glu

<img src=https://github.com/JoseM-SevAv/Portfolio-de-Jos-Mar-a-Sevilla-Avenda-o/blob/main/images/glucosa.png>

        Hacemos lo mismo con el resto de parámetros bioquímicos, algunos de ellos solo tendrán un límite bajo o un límite alto, pero no los dos. La mayoría tendrá ambos.

  Leu <- ggplot(df, aes(leucocitos)) +
  geom_histogram(aes(y=..density..), binwidth = 0.5, bins = 30, color = "black", fill = "lightgreen") +
  geom_vline(xintercept = c(4.5,11),
             linetype = 1,
             color = 2,
             linewidth = 1) +
  annotate("text", x=4, y=0.19, label="Límite bajo = 4.5*10^3 u/mm", angle=90, size = 2.5)+
  annotate("text", x=10.5, y=0.19, label="Límite alto = 11*10^3 u/mm3", angle=90, size = 2.5)+
  labs(title = "Distribución poblacional de leucocitos en sangre", x = "Leucocitos(u*10^3/mm3)", y="Tendencia en la población") +
  theme_minimal() +
  geom_density(aes(leucocitos),color = "blue", linewidth = 1)

Leu

Lin <- ggplot(df, aes(linfocitos)) +
  geom_histogram(aes(y=..density..), binwidth = 0.1, bins = 30, color = "black", fill = "lightgreen") +
  geom_vline(xintercept = c(1,4),
             linetype = 1,
             color = 2,
             linewidth = 1) +
  annotate("text", x=0.9, y=0.7, label="Límite bajo = 1*10^3 u/mm3", angle=90, size = 2.5)+
  annotate("text", x=3.9, y=0.7, label="Límite alto = 4*10^3 u/mm3", angle=90, size = 2.5)+
  labs(title = "Distribución poblacional de linfocitos en sangre", x = "Linfocitos(u*10^3/mm3)", y="Tendencia en la población") +
  theme_minimal() +
  geom_density(aes(linfocitos),color = "blue", linewidth = 1)

Lin

Neu <- ggplot(df, aes(neutrofilos)) +
  geom_histogram(aes(y=..density..), binwidth = 0.5, bins = 30, color = "black", fill = "lightgreen") +
  geom_vline(xintercept = c(2,7.5),
             linetype = 1,
             color = 2,
             linewidth = 1) +
  annotate("text", x=1.7, y=0.26, label="Límite bajo = 2*10^3 u/mm3", angle=90, size = 2.5)+
  annotate("text", x=7.2, y=0.26, label="Límite alto = 7.5*10^3 u/mm3", angle=90, size = 2.5)+
  labs(title = "Distribución poblacional de neutrofilos en sangre", x = "Neutrofilos (u*10^3/mm3", y="Tendencia en la población") +
  theme_minimal() +
  geom_density(aes(neutrofilos),color = "blue", linewidth = 1)

Neu

Cho <- ggplot(df, aes(chol)) +
  geom_histogram(aes(y=..density..), binwidth = 5, bins = 30, color = "black", fill = "lightgreen") +
  geom_vline(xintercept = 200, 
             linetype = 1,
             color = 2,
             linewidth = 1) +
  annotate("text", x=195, y=0.015, label="Límite alto = 200 mg/dL", angle=90, size = 2.5)+
  labs(title = "Distribución poblacional de colesterol en sangre", x = "colesterol (mg/dL)", y="Tendencia en la población") +
  theme_minimal() +
  geom_density(aes(chol),color = "blue", linewidth = 1)

Cho

Hd <- ggplot(df, aes(hdl)) +
  geom_histogram(aes(y=..density..), binwidth = 4, bins = 30, color = "black", fill = "lightgreen") +
  geom_vline(xintercept = 35, 
             linetype = 1,
             color = 2,
             linewidth = 1) +
  annotate("text", x=33, y=0.03, label="Límite alto = 35 mg/dL", angle=90, size = 2.5)+
  labs(title = "Distribución poblacional de Hdl en sangre", x = "Hdl (mg/dL)", y="Tendencia en la población") +
  theme_minimal() +
  geom_density(aes(hdl),color = "blue", linewidth = 1)

Hd

Fe <- ggplot(df, aes(hierro)) +
  geom_histogram(aes(y=..density..), binwidth = 5, bins = 30, color = "black", fill = "lightgreen") +
  geom_vline(xintercept = c(37,145), 
             linetype = 1,
             color = 2,
             linewidth = 1) +
  annotate("text", x=34, y=0.026, label="Límite bajo = 37 ug/dL", angle=90, size = 2.5)+
  annotate("text", x=142, y=0.026, label="Límite alto = 145 ug/dL", angle=90, size = 2.5)+
  labs(title = "Distribución poblacional de hierro en sangre", x = "Hierro (ug/dL)", y="Tendencia en la población") +
  theme_minimal() +
  geom_density(aes(hierro),color = "blue", linewidth = 1)

Fe

ingA <- ggplot(df, aes(iga)) +
  geom_histogram(aes(y=..density..), binwidth = 10, bins = 30, color = "black", fill = "lightgreen") +
  geom_vline(xintercept = c(76,390), 
             linetype = 1,
             color = 2,
             linewidth = 1) +
  annotate("text", x=66, y=0.006, label="Límite bajo = 76 mg/dL", angle=90, size = 2.5)+
  annotate("text", x=380, y=0.006, label="Límite alto = 390 mg/dL", angle=90, size = 2.5)+
  labs(title = "Distribución poblacional de inmunoglobulina A en sangre", x = "igA (mg/dL)", y="Tendencia en la población") +
  theme_minimal() +
  geom_density(aes(iga),color = "blue", linewidth = 1)

ingA

ingE <- ggplot(df, aes(ige)) +
  geom_histogram(aes(y=..density..), binwidth = 7.5, bins = 30, color = "black", fill = "lightgreen") +
  geom_vline(xintercept = c(0,380), 
             linetype = 1,
             color = 2,
             linewidth = 1) +
  annotate("text", x=-10, y=0.01, label="Límite bajo = 0*10^3 u/mL", angle=90, size = 2.5)+
  annotate("text", x=370, y=0.01, label="Límite alto = 380*10^3 u/mL", angle=90, size = 2.5)+
  labs(title = "Distribución poblacional de inmunoglobulina E en sangre", x = "igE (U/dL)", y="Tendencia en la población") +
  theme_minimal() +
  geom_density(aes(ige),color = "blue", linewidth = 1)

ingE

ingG <- ggplot(df, aes(igg)) +
  geom_histogram(aes(y=..density..), binwidth = 25, bins = 30, color = "black", fill = "lightgreen") +
  geom_vline(xintercept = c(650,1500), 
             linetype = 1,
             color = 2,
             linewidth = 1) +
  annotate("text", x=630, y=0.0025, label="Límite bajo = 650 mg/dL", angle=90, size = 2.5)+
  annotate("text", x=1480, y=0.0025, label="Límite alto = 1500 mg/dL", angle=90, size = 2.5)+
  labs(title = "Distribución poblacional de inmunoglobulina G en sangre", x = "igG (mg/dL)", y="Tendencia en la población") +
  theme_minimal() +
  geom_density(aes(igg),color = "blue", linewidth = 1)

ingG

igM <- ggplot(df, aes(ign)) +
  geom_histogram(aes(y=..density..), binwidth = 5, bins = 30, color = "black", fill = "lightgreen") +
  geom_vline(xintercept = c(50,300), 
             linetype = 1,
             color = 2,
             linewidth = 1) +
  annotate("text", x=45, y=0.015, label="Límite bajo = 50 mg/dL", angle=90, size = 2.5)+
  annotate("text", x=295, y=0.015, label="Límite alto = 300 mg/dL", angle=90, size = 2.5)+
  labs(title = "Distribución poblacional de inmunoglobulina N en sangre", x = "igM (mg/dL)", y="Tendencia en la población") +
  theme_minimal() +
  geom_density(aes(ign),color = "blue", linewidth = 1)

ingM

ld <- ggplot(df, aes(ldl)) +
  geom_histogram(aes(y=..density..), binwidth = 10, bins = 30, color = "black", fill = "lightgreen") +
  geom_vline(xintercept = 100, 
             linetype = 1,
             color = 2,
             linewidth = 1) +
  annotate("text", x=95, y=0.01, label="Límite alto = 100 mg/dL", angle=90, size = 2.5)+
  labs(title = "Distribución poblacional de ldl en sangre", x = "Ldl (mg/dL)", y="Tendencia en la población") +
  theme_minimal() +
  geom_density(aes(ldl),color = "blue", linewidth = 1)

ld

Pc <- ggplot(df, aes(pcr)) +
  geom_histogram(aes(y=..density..), binwidth = 5, bins = 30, color = "black", fill = "lightgreen") +
  geom_vline(xintercept = 5, 
             linetype = 1,
             color = 2,
             linewidth = 1) +
  annotate("text", x=10, y=0.05, label="Límite alto = 5 mg/L", angle=90, size = 2.5)+
  labs(title = "Distribución poblacional de proteína C reactiva en sangre", x = "PCR (mg/L)", y="Tendencia en la población") +
  theme_minimal() +
  geom_density(aes(pcr),color = "blue", linewidth = 1)

Pc

Tra <- ggplot(df, aes(transferrina)) +
  geom_histogram(aes(y=..density..), binwidth = 5, bins = 30, color = "black", fill = "lightgreen") +
  geom_vline(xintercept = c(200, 400),
             linetype = 1,
             color = 2,
             linewidth = 1) +
  annotate("text", x=195, y=0.01, label="Límite bajo = 200 mg/dL", angle=90, size = 2.5)+
  annotate("text", x=395, y=0.01, label="Límite alto = 400 mg/dL", angle=90, size = 2.5)+
  labs(title = "Distribución poblacional de transferrina en sangre", x = "Transferrina (mg/dL)", y="Tendencia en la población") +
  theme_minimal() +
  geom_density(aes(transferrina),color = "blue", linewidth = 1)

Tra

Trigl <- ggplot(df, aes(trigliceridos)) +
  geom_histogram(aes(y=..density..), binwidth = 10, bins = 30, color = "black", fill = "lightgreen") +
  geom_vline(xintercept = c(30, 200),
             linetype = 1,
             color = 2,
             linewidth = 1) +
  annotate("text", x=20, y=0.007, label="Límite bajo = 30 mg/dL", angle=90, size = 2.5)+
  annotate("text", x=190, y=0.007, label="Límite alto = 200 mg/dL", angle=90, size = 2.5)+
  labs(title = "Distribución poblacional de trigliceridos en sangre", x = "Trigliceridos (mg/dL)", y="Tendencia en la población") +
  theme_minimal() +
  geom_density(aes(trigliceridos),color = "blue", linewidth = 1)

Trigl

crea <- ggplot(df, aes(cpk)) +
  geom_histogram(aes(y=..density..), binwidth = 5, bins = 30, color = "black", fill = "lightgreen") +
  geom_vline(xintercept = c(30, 200),
             linetype = 1,
             color = 2,
             linewidth = 1) +
  annotate("text", x=25, y=0.017, label="Límite bajo = 30 U/L", angle=90, size = 2.5)+
  annotate("text", x=195, y=0.017, label="Límite alto = 200 U/L", angle=90, size = 2.5)+
  labs(title = "Distribución poblacional de creatinfosfoquinasa en sangre", x = "CPK (mg/dL)", y="Tendencia en la población") +
  theme_minimal() +
  geom_density(aes(cpk),color = "blue", linewidth = 1)

crea

### 2.1 ¿Qué interpretación sacas de la distribución de los datos de las variables bioquímicas en toda la población? 

#### Hay diferencias entre los distintos integrantes de la población, en el resultado de la glucosa podemos observar que sobre el 50% de la población o más tiene resultados que superan límites de glucosa en ayunas, lo cual daría lugar a enfermedades como diabetes en los pacientes que superasen por mucho el límite de 100 mg/dL.
#### En la mayoría de parámetros bioquímicos podemos ver que la mayoría de la población tienen niveles que se encuentran entre los límites recomendados con algunas excepciones esperables. En el caso del colesterol Ldl encontramos un gran desajuste en la mayoría de la población, ya que la gran mayoría exceden el límite de 100 mg/dL, teniendo en cuenta otros parámetros una hipótesis puede ser que las medidas para el parametro de ldl sean erróneos.

### 2.2 ¿Crees que sigue una distribución normal o simétrica en la que se visualiza una distribución parecida a una campana de Gauss? 

#### En líneas generales, los parámetros bioquímicos dan lugar a una curva de Gauss, en la que la mayoría de los pacientes tienen valores similares que suelen encontrarse entre los límites bajo y alto mientras que hay algunos integrantes que se pueden encontrar traspasando dichos límites, aunque suelen ser una excepción. 
#### Por supuesto hay excepciones en algunos de los parámetros, un ejemplo de ello es la proteína C reactiva, en la que encontramos una mayoría de la población que tiene valores de proteína cercanos a cero, lo cual es esperable ya que su límite es muy bajo (5 mg/L) y va disminuyendo la cantidad de gente que tiene este valor bajo conforme vamos superando dicho límite, ya que lo esperable es tener una cantidad de proteína menor. 

### 3.	Mapea todos los valores de expresión de genes para poder visualizar posibles patrones entre los datos de los pacientes:
### •	Para responder esta pregunta, apóyate en un heatmap en el que visualices los datos crudos de todas las variables AQ (expresión de genes).

        Ya que el heatmap puede variar de su distribución y color en función de variables aleatorias, para este ejercicio usaremos una seed. Una seed reduce las variaciones de las variables mientras la seed sea igual, permitiendo que los resultados sean reproducibles.

set.seed(1995)

    En este caso, los genes quee buscamos empiezan por "AQ", por lo que seleccionamos todos las variables que contengan genes, en este ejercicio empiezan por "AQ". Esto se puede hacer con "select(starts_with("AQ"))".

genes <- df %>% select(starts_with("AQ"))

        Normalizamos el conjunto de variables, de forma que su media sea 0 y su desviación estandar 1, así todas las variables contribuiran equitativamente al análisis. Trataremos la variable genes como un dataframe con "as.data.frame", y normalizaremos con "scale"

stangenes <- as.data.frame(scale(genes, center = TRUE, scale = TRUE))

        Algunos mapas de calor requieren que se trabajen con matrices númericas, podemos cambiarlas con el comando "as.matrix"

stangenes <- as.matrix(stangenes)

        Translocamos las filas y las columnas del mapa de calor para que los genes nos queden en las filas y los pacientes en las columnas, usamos el comando "t".

stangenes <- t(stangenes)

        Por último realizamos el heatmap, podemos guardarlo en una variable o no hacerlo como en este caso.
        
Heatmap(stangenes, 

        Separación del mapa de calor en cuadros visualmente independientes, 3 filas con "row_km" y 8 columnas con "column_km".
        
   row_km = 3, column_km = 8, 

        Color del conjunto de datos teniendo en cuenta su escala númerica, azul para los genes poco expresados, blanco para valores normales, rojo para sobreexpresados.

   col = circlize::colorRamp2(c(-2, 0, 2), c("blue", "white", "red")), 

        Nombre de las columnas.
        
   column_title = "Pacientes",

        tamaño de letras de columnas.

   column_title_gp = grid::gpar(fontsize = 14),

        Nombre de las filas.

   row_title = "Genes", 

        Tamaño de letras de filas.

   row_title_gp = grid::gpar(fontsize = 14), 

        Nombre de la leyenda.

   name  = "Expresión génica", 

        Distancia de separación entre las columnas hechas con column_km.

   column_gap = unit(1, "mm"), 

        Tamaño de letras de columnas.

   column_names_gp = grid::gpar(fontsize = 7), 

        Distancia de separación entre las filas hechas con row_km.

   row_gap = unit(2, "mm"), 

        Tamaño de letras de los genes.

   row_names_gp = grid::gpar(fontsize = 7), 

        Para crear los bordes blancos entre cuadros.

   rect_gp = gpar(col = "white", lwd = 0.5), 

        Para crear bordes de separación negros entre agrupaciones hechas con "row_km" y "column_km".

   border = TRUE)

<img src=https://github.com/JoseM-SevAv/Portfolio-de-Jos-Mar-a-Sevilla-Avenda-o/blob/main/images/heatmap.png>

### 3.1 ¿Hay algún tipo de patrón de pacientes que tiene la expresión de genes similar o diferenciada? ¿Hay grupos de genes con patrones de expresión similares o diferenciadas? 

#### En el mapa de calor se pueden reconocer 3 patrones en cuanto a genes se refiere. La función mayoritaria de uno de los grupos de genes, el que contiene el gen TP53, es la proliferación celular. Aquí encontramos 2 grupos de pacientes, aquellos cuyos genes tienen una expresión génica alta y otros que tienen la expresión génica baja. Este grupo de genes se corresponde con los genes problema de la primera pregunta.

#### Las funciones del segundo grupo de genes, el que contiene el gen b2m, están relacionadas con diferentes funciones, tales como la neurogénesis, la proliferación de células gliales, proliferación de células de tejido muscular liso, etc... Por lo que los pacientes con una alta expresión en estos genes pueden ser deportistas ya que el ejercicio físico estimula la neurogenesis.

#### Las funciones del tercer grupo de genes, el que contiene el gen CASP3, están relacionadas con la apoptosis. Aquí encontramos algunos grupos de pacientes que tienen una gran expresión en dichos genes, quizás debido a un gran daño en el ADN.

#### Podemos encontrar varios tipos de pacientes según su expresión génica:

#### - Aquellos cuya expresión génica en las 3 agrupaciones de genes es mínima, en este grupo podríamos encontrar a paciente que no hacen ejercicio físico y no presentan dolencias relacionadas con la apoptosis.
#### - Aquellos que tienen los genes de la proliferación celular sobreexpresados pero la expresión de los demás genes es mínima.
#### - Aquellos que tienen sobreexpresados los genes relacionados con la neurogénesis y tejido muscular liso, pero ningún otro grupo de genes. Podrían considerarse deportistas sin ningún tipo de dolencia relacionada con la apoptosis.
#### - Aquellos que solo tienen sobreexpresados los genes relacionados con la apoptosis, posiblemente con alguna dolencia relacionada con esta.
#### - Aquellos con los grupos de genes de neurogénesis y proliferación celular.
#### - Unos con los genes de la proliferación celular y la apoptosis sobreexpresados, aquí podrían encontrarse posibles pacientes de cáncer.
#### - Un pequeño grupo con los genes de la neurogénesis y la apoptosis sobreexpresados.
#### - Un pequeña proporción de pacientes con los todos los genes sobreexpresados.
