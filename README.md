# Análisis de componentes principales: cereales y estudiantes

Hicimos en R un análisis de componentes principales (ACP) completo sobre dos bases: 77 cereales con 12 variables nutricionales y 2,000 estudiantes con 9 variables de hábitos y calificaciones. Antes del ACP revisamos datos faltantes, correlaciones, problemas de escala, atípicos multivariados y si los datos son adecuados para el ACP (pruebas de Bartlett y KMO).

Proyecto de Análisis Multivariado · Facultad de Ciencias, UNAM · 2026 · Carlos Alberto Crispin Montes y Paulina Alba Pérez

📄 **[Reporte completo (PDF, 36 páginas)](analisis-multivariado.pdf)**

![Biplot de las dos primeras componentes de los cereales](figs/biplot-cereales.png)

## Cereales: qué hicimos

1. **Datos faltantes.** Había 4 de 924 valores faltantes (0.43%) en 3 cereales. Comparamos la imputación por media, mediana y moda, y elegimos la mediana.
2. **Correlación.** Encontramos que `rating` es una combinación lineal exacta de 9 variables nutricionales (R² = 1.0000 en los datos completos), lo que hace singular la matriz de correlaciones. La sacamos del análisis y la usamos solo para interpretar.
3. **Escala.** Sodio y potasio, medidos en miligramos, concentraban el 92.8% de la varianza total, así que estandarizamos (ACP sobre la matriz de correlaciones).
4. **Atípicos.** Con la distancia de Mahalanobis y el umbral χ²₁₁ al 97.5%, 8 de los 77 cereales resultaron atípicos, contra 1.9 esperados por azar.
5. **Adecuación.** Bartlett confirmó que hay correlación, pero el KMO era de 0.49 (inaceptable). Quitamos las variables redundantes (`sugars` y `weight`) con el eigenvector del eigenvalor más chico de la matriz de correlaciones, y el KMO subió a 0.65.
6. **ACP.** Conservamos 4 componentes, que explican el 80.7% de la varianza.

## Cereales: resultados

- **CP1 (36.2%), fibra contra volumen:** fibra, potasio y proteína de un lado; tazas por porción y carbohidratos del otro. Separa los cereales de salvado de los inflados.
- **CP2 (21.6%), energía y sodio:** calorías, sodio, grasa y vitaminas van juntas.
- **CP3 (14.5%)** contrapone grasa y carbohidratos, y **CP4 (8.4%)** la dominan las vitaminas.
- Los cereales mejor calificados son los de más fibra y menos calorías y sodio.

![Distancia de Mahalanobis de cada cereal y umbral de atipicidad](figs/atipicos-mahalanobis.png)

## Estudiantes

Seguimos el mismo proceso. La base no tiene faltantes y las correlaciones son débiles (la mayor es de 0.39, entre horas de estudio y matemáticas). La distancia de Mahalanobis marcó 54 de los 2,000 estudiantes (2.7%), cerca del 2.5% esperado por azar. El KMO fue de 0.72, así que conservamos las 9 variables.

Con el criterio de Kaiser conservamos 3 componentes, que explican el 46.6% de la varianza. La CP1 (23.4%) resume dedicación y rendimiento: más horas de estudio y mejores calificaciones, menos ausencias. Las demás son contrastes débiles entre materias. A diferencia de los cereales, aquí el ACP reduce poco la dimensión porque las variables comparten poca información.

![Biplot de las dos primeras componentes de los estudiantes](figs/biplot-estudiantes.png)

## Herramientas

R con tidyverse, psych (KMO), corrplot, ggrepel, aplpack y kableExtra, y el reporte en R Markdown con bookdown. Además de los gráficos del ACP, el reporte incluye caras de Chernoff, gráficas de estrellas y curvas de Andrews programadas a mano.

## Cómo reproducirlo

1. Instala los paquetes:
   ```r
   install.packages(c("tidyverse", "psych", "corrplot", "ggrepel", "aplpack",
                      "kableExtra", "knitr", "bookdown", "tinytex"))
   tinytex::install_tinytex()   # solo si no tienes LaTeX
   ```
2. Abre `analisis-multivariado.Rmd` en RStudio y presiona **Knit**. Lee los datos de la misma carpeta y genera el PDF con XeLaTeX.

## Estructura

```
├── analisis-multivariado.Rmd   reporte con todo el código
├── analisis-multivariado.pdf   reporte compilado
├── Cereals.csv                 77 cereales, 16 variables
├── student-scores.csv          2,000 estudiantes ficticios, 17 variables
└── figs/                       gráficas de este README
```

## Datos

- **Cereals:** base *Healthy Breakfast* de DASL (Data and Story Library), también conocida como *80 Cereals*.
- **Student Scores:** datos de muestra de Sling Academy sobre estudiantes de una preparatoria ficticia; los nombres y correos no son de personas reales.
