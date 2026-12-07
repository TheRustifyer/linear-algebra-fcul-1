---
schema: nabla-phi-note/v1
title: Bases y rango de los espacios asociados a una matriz
aliases: []
asignatura: Álgebra Lineal y Geometría Analítica
rama:
  - Álgebra lineal
tipo:
  - lección
  - teorema
nivel: universitario-introductorio
estado: borrador
capa: curricular
requiere:
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/04 Eliminación de Gauss y Gauss-Jordan|Eliminación de Gauss y Gauss-Jordan]]"
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz|Espacios asociados a una matriz]]"
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas|Bases, dimensión y coordenadas]]"
relacionado:
  - "[[Matemáticas/Álgebra lineal/Rango de una matriz|Rango de una matriz]]"
  - "[[Matemáticas/Álgebra lineal/Espacios vectoriales/07 Núcleo, imagen, rango y nulidad|Núcleo, imagen, rango y nulidad]]"
fsrs_goal: Calcula con una reducción por filas las bases y dimensiones del núcleo, el espacio fila y el espacio columna, justifica de qué matriz sale cada base y representa una operación por columnas como un producto por la derecha.
tags:
  - matematicas
  - algebra-lineal
  - espacios-vectoriales
  - fcul
  - leccion
---

# Bases y rango de los espacios asociados a una matriz

Sea $A\in M_{m\times n}(K)$. Recordemos que los tres [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Núcleo, filas y columnas|espacios vectoriales asociados]] a $A$ son:

- El **[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Espacio fila|espacio fila]]**: $L(A)\leq K^n$.
- El **[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Espacio columna|espacio columna]]**: $C(A)\leq K^m$.
- El **[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Núcleo o espacio nulo|núcleo]]**: $N(A)\leq K^n$.[^a20-espacios]

Hasta ahora hemos estudiado qué vectores pertenecen a cada uno de estos espacios. Nos interesa dar un paso más: encontrar una [[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión|base]] de cada uno de ellos y calcular su [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Definición de dimensión|dimensión]].

La [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/04 Eliminación de Gauss y Gauss-Jordan#Método de Gauss|eliminación de Gauss]] nos permitirá resolver los tres problemas. Sin embargo, tendremos que interpretar de manera distinta la información que obtenemos de una [[Matemáticas/Álgebra lineal/Forma escalonada#Definición por pivotes|matriz escalonada]], dependiendo del espacio cuya base queramos construir.

## Base y dimensión del núcleo

### El conjunto de soluciones de un sistema homogéneo

Recordemos que, si $A\in M_{m\times n}(K)$, el núcleo de $A$ está formado por todas las soluciones del [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#El conjunto solución de un sistema homogéneo|sistema homogéneo]] asociado a la matriz:

$$
N(A)=\{X\in K^n:AX=0_{K^m}\}.
$$

Ya sabemos que este conjunto es un [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios vectoriales#Subespacio vectorial|subespacio]] de $K^n$. También sabemos que, después de escalonar $A$, podemos expresar todas las soluciones del sistema en función de [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/04 Eliminación de Gauss y Gauss-Jordan#Variable libre|sus variables libres]]. Si $r(A)=r$, el sistema tiene $n-r$ variables libres: su **grado de indeterminación**. La solución general se expresa como [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Combinación lineal|combinación lineal]] de tantos vectores como variables libres.^[Aula 20, diap. 6; Aula 23, 2.ª parte, diap. 2, proposición.]

### Dimensión del núcleo

#### Propiedad

> [!proposicion] Dimensión del conjunto de soluciones de un sistema homogéneo
> Sea $(S)$ un sistema de ecuaciones lineales homogéneo con $n$ incógnitas sobre $K$.
>
> La dimensión de su conjunto de soluciones es igual al grado de indeterminación del sistema.^[Aula 23, 2.ª parte, diap. 3, proposición.]

Como el núcleo de una matriz es precisamente el conjunto de soluciones de su sistema homogéneo asociado, podemos expresar esta proposición en términos del [[Matemáticas/Álgebra lineal/Rango de una matriz#Definición operativa y significado|rango]].

> [!proposicion] Dimensión del núcleo de una matriz
> Sea $A\in M_{m\times n}(K)$. Entonces,
>
> $$
> \boxed{\dim_K N(A)=n-r(A)}.
> $$
>
> La dimensión del núcleo coincide con el número de variables libres del sistema homogéneo $AX=0_{K^m}$.^[Aula 23, 2.ª parte, diap. 3, proposición.]

#### Demostración

> [!demostracion] Cada variable libre determina un vector de la base
> Sea $p=n-r(A)$ el número de variables libres del sistema homogéneo. Denotemos estas variables por $t_1,\ldots,t_p$.[^a23-base-nucleo]
>
> Una vez escalonada la matriz, podemos expresar las [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/04 Eliminación de Gauss y Gauss-Jordan#Variable pivote|variables principales]] en función de las libres. Como el sistema es homogéneo, estas expresiones son combinaciones lineales de $t_1,\ldots,t_p$.
>
> Al agrupar los términos que multiplican a cada parámetro, la solución general toma la forma
>
> $$
> X=t_1v_1+\cdots+t_pv_p,
> \qquad t_1,\ldots,t_p\in K.
> $$
>
> Los vectores $v_1,\ldots,v_p\in K^n$ son fijos. Por ejemplo, $v_1$ es la solución que obtenemos al tomar $t_1=1_K$ y todos los demás parámetros iguales a cero.
>
> **1. [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Sistema de vectores generador|Generación]].** Toda solución de $AX=0_{K^m}$ puede expresarse de esta manera. Por tanto,
>
> $$
> N(A)=\langle v_1,\ldots,v_p\rangle.
> $$
>
> **2. [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#Independencia lineal|Independencia lineal]].** Supongamos que
>
> $$
> \alpha_1v_1+\cdots+\alpha_pv_p=0_{K^n}.
> $$
>
> Si examinamos las componentes correspondientes a las variables libres, los coeficientes aparecen directamente en ellas: el valor de la primera variable libre es $\alpha_1$, el de la segunda es $\alpha_2$, y así sucesivamente.
>
> Como el vector de la derecha es nulo, todas esas componentes deben ser cero:
>
> $$
> \alpha_1=\cdots=\alpha_p=0_K.
> $$
>
> Los vectores son linealmente independientes y, como además generan $N(A)$, [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Base|constituyen una base]].
>
> La base contiene $p=n-r(A)$ vectores, de modo que
>
> $$
> \boxed{\dim_K N(A)=n-r(A)}.
> $$
>
> Si $p=0$, el sistema admite únicamente la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#La solución trivial|solución trivial]]. En ese caso $N(A)=\{0_{K^n}\}$ y su base es el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#La base del espacio nulo|sistema vacío]].

### Cómo obtener una base del núcleo

Si la solución general de un sistema homogéneo está expresada como combinación lineal de exactamente $p=n-r(A)$ vectores fijos, estos vectores constituyen una base de $N(A)$. En efecto, [[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión#Criterios rápidos en dimensión $n$|generan un espacio]] de dimensión $p$ y son precisamente $p$ generadores.^[Aula 23, 2.ª parte, diap. 4, observación.]

Tampoco podemos describir todas las soluciones mediante combinaciones lineales de menos de $p$ vectores fijos: estaríamos intentando generar un espacio de dimensión $p$ con [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Cuántos vectores hacen falta|un número inferior de generadores]].[^a23-base-nucleo]

> [!important] Cálculo de una base de $N(A)$
> 1. Escalonamos $A$ mediante [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/03 Matrices elementales y operaciones elementales#Operaciones elementales por filas|transformaciones elementales por filas]].
> 2. Resolvemos el sistema homogéneo $AX=0_{K^m}$, expresando las variables principales en función de las libres.
> 3. Escribimos la solución general como combinación lineal de vectores fijos, tomando las variables libres como coeficientes.
>
> Los vectores que acompañan a los parámetros constituyen una base del núcleo. Su número debe coincidir con $n-r(A)$.

#### Ejemplo

> [!ejemplo] Dos variables libres y un núcleo de dimensión dos
> Consideremos la matriz
>
> $$
> A=\begin{pmatrix}1&2&-1&0\\2&4&1&3\end{pmatrix}\in M_{2\times4}(\mathbb R).
> $$
>
> Aplicamos la eliminación de Gauss:
>
> $$
> \begin{pmatrix}1&2&-1&0\\2&4&1&3\end{pmatrix}
> \xrightarrow{L_2\leftarrow L_2-2L_1}
> \begin{pmatrix}1&2&-1&0\\0&0&3&3\end{pmatrix}.
> $$
>
> Los [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/04 Eliminación de Gauss y Gauss-Jordan#Pivote|pivotes]] están en las columnas primera y tercera. Por tanto, las variables principales son $x_1$ y $x_3$, mientras que $x_2$ y $x_4$ quedan libres.
>
> El sistema homogéneo asociado es
>
> $$
> \begin{cases}x_1+2x_2-x_3=0,\\3x_3+3x_4=0.\end{cases}
> $$
>
> Tomando $x_2=s$ y $x_4=t$, obtenemos
>
> $$
> \begin{cases}x_1=-2s-t,\\x_2=s,\\x_3=-t,\\x_4=t.\end{cases}
> $$
>
> La solución general es
>
> $$
> \begin{aligned}
> X&=(-2s-t,s,-t,t)\\
> &=s(-2,1,0,0)+t(-1,0,-1,1).
> \end{aligned}
> $$
>
> De aquí obtenemos directamente una [[#Cómo obtener una base del núcleo|base del núcleo]]:
>
> $$
> \boxed{B_{N(A)}=((-2,1,0,0),(-1,0,-1,1))}.
> $$
>
> Como $A$ tiene cuatro columnas y dos pivotes,
>
> $$
> \dim_{\mathbb R}N(A)=4-2=2.
> $$

> [!idea] El rango y las variables libres
> Al resolver un sistema homogéneo $AX=0$, los pivotes nos permiten distinguir las incógnitas cuyo valor depende de otras de aquellas a las que podemos asignar libremente cualquier valor del cuerpo $K$.

Si la matriz $A$ tiene $n$ columnas y su rango es $r(A)$, tendremos $r(A)$ variables principales y $n-r(A)$ variables libres.

Cada variable libre introduce un parámetro en la solución general del sistema. Al expresar esta solución como combinación lineal, obtenemos un vector de la base del núcleo por cada uno de estos parámetros.

De ahí que

$$
\boxed{\dim_K N(A)=n-r(A)}.
$$

Observa que partimos del número de columnas de la matriz, no del número de filas. Lo que nos interesa es cuántas incógnitas quedan libres una vez resuelto el sistema, independientemente del número de ecuaciones que lo componen.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - dimension
  - nucleo
---
> [!note] Pregunta
> Una matriz $A\in M_{3\times5}(\mathbb R)$ tiene rango 2. ¿Cuántas variables libres tiene el sistema homogéneo $AX=0$ y cuál es la dimensión de su núcleo?
===
> [!important] Respuesta
> El sistema tiene cinco incógnitas, pues $A$ tiene cinco columnas, y dos pivotes. Por tanto, tiene $5-2=3$ variables libres.
>
> Cada variable libre proporciona un vector de la base del núcleo al expresar la solución general.
>
> $$\dim_{\mathbb R}N(A)=5-2=3.$$
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - nucleo
---
> [!note] Pregunta
> Al resolver un sistema homogéneo obtenemos $X=s(-2,1,0,0)+t(-1,0,-1,1)$, con $s,t\in\mathbb R$ libres. ¿Cuál es una base del núcleo y por qué?
===
> [!important] Respuesta
> $$B=((-2,1,0,0),(-1,0,-1,1)).$$
>
> Los dos vectores generan todas las soluciones. Además, una combinación de ellos solo puede dar el vector nulo si $s=t=0$, como se deduce de la segunda y la cuarta componente, respectivamente.
>
> Son linealmente independientes y forman una base de dimensión dos.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - nucleo
---
> [!note] Pregunta
> Si $\dim_K N(A)=p$, ¿por qué no basta una lista de $p-1$ vectores para parametrizar todas las soluciones de $AX=0$?
===
> [!important] Respuesta
> Los vectores de la parametrización deben generar $N(A)$, y un espacio de dimensión $p$ necesita al menos $p$ generadores.
```

## Rango y bases

### Relación entre el rango y los pivotes

Recordemos que el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/04 Eliminación de Gauss y Gauss-Jordan#Rango de una matriz|rango de una matriz]] $A$ es el número de pivotes de cualquiera de sus [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/04 Eliminación de Gauss y Gauss-Jordan#Forma escalonada por filas|formas escalonadas]].[^rango-pivotes]

Hasta ahora hemos utilizado el rango principalmente para estudiar la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/06 Compatibilidad y clasificación de sistemas#Criterio de compatibilidad|compatibilidad de sistemas de ecuaciones]] y la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#Decidir con una matriz|independencia lineal de sistemas de vectores]]. Vamos a utilizar esos mismos resultados para construir bases de los espacios fila y columna.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> ¿Cómo se lee $r(A)$ de una forma escalonada de $A$ obtenida por operaciones por filas?
===
> [!important] Respuesta
> Se cuentan sus pivotes. Cada fila no nula contiene exactamente uno, así que también se pueden contar las filas no nulas.
```

### Resultados que necesitaremos

Sea $B=[v_1\ \cdots\ v_p]\in M_{m\times p}(K)$ una matriz cuyas columnas son los vectores $v_1,\ldots,v_p\in K^m$.

El [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Combinación lineal y compatibilidad|criterio matricial de pertenencia a un subespacio generado]] nos dice que, dado $w\in K^m$,[^a20-combinacion]

$$
w\in\langle v_1,\ldots,v_p\rangle
\iff BX=w\text{ es compatible}
\iff r(B)=r([B\mid w]).
$$

Por otra parte, el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#Decidir con una matriz|criterio matricial de independencia lineal]] establece que[^a21-independencia]

$$
(v_1,\ldots,v_p)\text{ es LI}
\iff BX=0_{K^m}\text{ es determinado}
\iff r(B)=p.
$$

El primero nos permite saber si un vector puede expresarse como combinación lineal de otros; el segundo, si estos vectores son independientes. Juntos nos permiten determinar si un sistema de columnas constituye una base.^[Aula 23, 2.ª parte, diap. 5, recapitulación de las proposiciones de las aulas 20 y 21.]

Recordemos también que las [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Transformaciones que conservan el generado|tres transformaciones elementales de un sistema de vectores]] (intercambio, multiplicación por un escalar no nulo y suma de un múltiplo de otro vector) conservan el subespacio generado. En particular, las transformaciones elementales por filas [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Operaciones elementales y conservación de espacios|conservan el espacio fila]], mientras que las transformaciones elementales por columnas [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Operaciones elementales y conservación de espacios|conservan el espacio columna]].^[Aula 23, 2.ª parte, diap. 6, recapitulación de las proposiciones del Aula 20.]

### Filas no nulas de una matriz escalonada

#### Propiedad

> [!lema] Base del espacio fila de una matriz escalonada
> Sea $R\in M_{m\times n}(K)$ una matriz en forma escalonada y sean $f_1,\ldots,f_r$ sus filas no nulas.
>
> El sistema $(f_1,\ldots,f_r)$ constituye una base del espacio fila $L(R)$.[^a23-tpc-filas]
>
> Es decir, las filas que contienen un pivote forman una base de $L(R)$.^[Aula 23, 2.ª parte, diap. 7, primera afirmación del lema y TPC.]

#### Demostración

> [!demostracion] Los pivotes obligan a que todos los coeficientes sean nulos
> Para demostrar que las filas no nulas de $R$ forman una base de $L(R)$, debemos comprobar que generan el espacio y que son linealmente independientes.
>
> **1. Generación.** Por definición, $L(R)$ es el subespacio generado por todas las filas de $R$. Como [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Eliminar un generador redundante|eliminar vectores nulos de un sistema generador]] no modifica el subespacio generado, podemos prescindir de las filas nulas:
>
> $$
> L(R)=\langle f_1,\ldots,f_r\rangle.
> $$
>
> **2. Independencia lineal.** Sean $j_1,\ldots,j_r$ las [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/04 Eliminación de Gauss y Gauss-Jordan#Posición pivote|columnas en las que se encuentran los pivotes]] de las filas $f_1,\ldots,f_r$, respectivamente. Como $R$ está escalonada,
>
> $$
> j_1<j_2<\cdots<j_r.
> $$
>
> Planteamos la ecuación
>
> $$
> \alpha_1f_1+\cdots+\alpha_rf_r=0_{K^n}.
> $$
>
> Examinemos la componente $j_1$, correspondiente al pivote de la primera fila. Las filas posteriores tienen un cero en esa posición, por lo que la ecuación se reduce a
>
> $$
> \alpha_1(f_1)_{j_1}=0_K.
> $$
>
> Como $(f_1)_{j_1}\neq0_K$, la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/02 Propiedades derivadas de los axiomas#Condición de producto nulo|propiedad del producto nulo]] nos obliga a tomar $\alpha_1=0_K$.
>
> Pasamos ahora a la columna $j_2$. La primera fila ya no contribuye a la combinación lineal porque su coeficiente es cero. Las filas posteriores a la segunda también tienen un cero en esa columna. Por tanto,
>
> $$
> \alpha_2(f_2)_{j_2}=0_K\implies\alpha_2=0_K.
> $$
>
> En general, si ya hemos obtenido $\alpha_1=\cdots=\alpha_{i-1}=0_K$, al examinar la columna $j_i$ queda únicamente
>
> $$
> \alpha_i(f_i)_{j_i}=0_K\implies\alpha_i=0_K.
> $$
>
> Repitiendo este razonamiento para cada pivote, concluimos que
>
> $$
> \boxed{\alpha_1=\cdots=\alpha_r=0_K}.
> $$
>
> La única solución es la trivial. Las filas no nulas son linealmente independientes y, como además generan $L(R)$, constituyen una base de dicho espacio.
>
> Si $R$ es la [[Matemáticas/Álgebra lineal/Matriz nula#Definición y notación|matriz nula]], la base de su espacio fila es el sistema vacío.

#### Ejemplo

> [!ejemplo] Una matriz escalonada con tres pivotes
> Consideremos la matriz
>
> $$
> R=\begin{pmatrix}
> \color{red}{2}&3&1&4\\
> 0&\color{red}{5}&2&1\\
> 0&0&0&\color{red}{3}\\
> 0&0&0&0
> \end{pmatrix}\in M_{4\times4}(\mathbb R).
> $$
>
> Sus tres filas no nulas son
>
> - $f_1=(2,3,1,4)$.
> - $f_2=(0,5,2,1)$.
> - $f_3=(0,0,0,3)$.
>
> Si planteamos $\alpha_1f_1+\alpha_2f_2+\alpha_3f_3=0_{\mathbb R^4}$, podemos estudiar directamente las componentes correspondientes a los pivotes:
>
> $$
> \begin{aligned}
> 2\alpha_1=0&\implies\alpha_1=0,\\[4pt]
> 3\alpha_1+5\alpha_2=0&\implies\alpha_2=0,\\[4pt]
> 4\alpha_1+\alpha_2+3\alpha_3=0&\implies\alpha_3=0.
> \end{aligned}
> $$
>
> Los tres vectores son linealmente independientes. Como son las filas no nulas de $R$, constituyen una base de su espacio fila:
>
> $$
> B_{L(R)}=((2,3,1,4),(0,5,2,1),(0,0,0,3)).
> $$
>
> Por tanto, $\dim_{\mathbb R}L(R)=3$.

Observa que la matriz tiene tres filas no nulas, pero cuatro columnas no nulas. No obstante, solamente tres columnas contienen pivotes. Para construir una base del espacio columna necesitaremos [[#Columnas pivote de una matriz escalonada|distinguir unas de otras]].

### Columnas pivote de una matriz escalonada

#### Propiedad

> [!lema] Base del espacio columna de una matriz escalonada
> Sea $R\in M_{m\times n}(K)$ una matriz en forma escalonada. Sean $j_1<\cdots<j_r$ los índices de sus columnas pivote y denotemos sus columnas por $c_1,\ldots,c_n\in K^m$.
>
> El sistema formado por las columnas que contienen un pivote,
>
> $$
> B=(c_{j_1},\ldots,c_{j_r}),
> $$
>
> constituye una base de $C(R)$.^[Aula 23, 2.ª parte, diaps. 7–8, segunda afirmación del lema.]

#### Demostración

> [!demostracion] Las columnas pivote son independientes y generan las demás columnas
> Construimos una matriz $P$ seleccionando únicamente las [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/04 Eliminación de Gauss y Gauss-Jordan#Posición pivote|columnas pivote]] de $R$ y conservando su orden:[^a23-lema-columnas]
>
> $$
> P=[c_{j_1}\ \cdots\ c_{j_r}]\in M_{m\times r}(K).
> $$
>
> **1. Independencia lineal.** La matriz $P$ sigue estando en forma escalonada. Al retirar las columnas sin pivote, cada fila no nula conserva su pivote y estos siguen apareciendo en columnas diferentes.
>
> Como $P$ tiene $r$ columnas y $r$ pivotes,
>
> $$
> r(P)=r.
> $$
>
> Por el [[#Resultados que necesitaremos|criterio matricial de independencia lineal]], $(c_{j_1},\ldots,c_{j_r})$ es un sistema linealmente independiente.
>
> **2. Generación.** Falta demostrar que no necesitamos las columnas sin pivote para generar $C(R)$.
>
> Sea $w$ cualquiera de las columnas de $R$ que no contienen un pivote. Consideremos la [[Matemáticas/Álgebra lineal/Matriz ampliada#Construcción desde $A\mathbf x=\mathbf b$|matriz ampliada]]
>
> $$
> [P\mid w]=[c_{j_1}\ \cdots\ c_{j_r}\ w].
> $$
>
> Al añadir $w$ a la derecha de $P$, no modificamos los pivotes existentes. Además, todas las filas situadas por debajo de la última fila pivote de $R$ son nulas, incluida su entrada en la columna $w$. No aparece ningún pivote nuevo.
>
> Por tanto,
>
> $$
> r(P)=r([P\mid w])=r.
> $$
>
> Aplicando el [[#Resultados que necesitaremos|criterio matricial de pertenencia a un subespacio generado]],
>
> $$
> w\in\langle c_{j_1},\ldots,c_{j_r}\rangle.
> $$
>
> Así, todas las columnas sin pivote pueden expresarse como combinación lineal de las columnas pivote. Como estas últimas son columnas de $R$, concluimos que
>
> $$
> C(R)=\langle c_{j_1},\ldots,c_{j_r}\rangle.
> $$
>
> Las columnas pivote generan $C(R)$ y son linealmente independientes. Por tanto, constituyen una base de dicho espacio.
>
> Si $r=0$, todas las columnas son nulas y la base de $C(R)$ es el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#La base del espacio nulo|sistema vacío]].

#### Ejemplo

> [!ejemplo] Una columna no nula que no aporta un pivote
> Volvamos a la matriz escalonada del ejemplo anterior:
>
> $$
> R=\begin{pmatrix}
> \color{red}{2}&3&1&4\\
> 0&\color{red}{5}&2&1\\
> 0&0&0&\color{red}{3}\\
> 0&0&0&0
> \end{pmatrix}.
> $$
>
> Las columnas pivote son la primera, la segunda y la cuarta:
>
> - $c_1=(2,0,0,0)$.
> - $c_2=(3,5,0,0)$.
> - $c_4=(4,1,3,0)$.
>
> La tercera columna, $c_3=(1,2,0,0)$, no es nula, pero no contiene un pivote. Por el [[#Columnas pivote de una matriz escalonada|lema]], podemos prescindir de ella al construir una base.
>
> Podemos comprobarlo buscando los coeficientes de una combinación lineal de las columnas pivote que produzca $c_3$:
>
> $$
> a(2,0,0,0)+b(3,5,0,0)+c(4,1,3,0)=(1,2,0,0).
> $$
>
> De la tercera componente obtenemos $c=0$. De la segunda, $b=2/5$, y de la primera, $a=-1/10$.
>
> Por tanto,
>
> $$
> c_3=-\frac{1}{10}c_1+\frac{2}{5}c_2.
> $$
>
> La tercera columna ya pertenece al [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Subespacio vectorial generado|subespacio generado]] por las columnas pivote. Una base del espacio columna es
>
> $$
> B_{C(R)}=((2,0,0,0),(3,5,0,0),(4,1,3,0)).
> $$

> [!advertencia] Filas no nulas y columnas no nulas
> En una matriz escalonada, toda fila no nula contiene exactamente un pivote. Sin embargo, una columna puede ser no nula sin contener ningún pivote.
>
> Para obtener una base del espacio fila seleccionamos las filas no nulas. Para obtener una base del espacio columna seleccionamos las columnas pivote, no todas las columnas no nulas.^[Aula 23, 2.ª parte, diap. 8, advertencia.]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> ¿Por qué las filas no nulas de una matriz escalonada forman una base de su espacio fila?
===
> [!important] Respuesta
> Generan el espacio fila porque eliminar las filas nulas no cambia el subespacio generado.
>
> Son linealmente independientes porque, al igualar una combinación lineal de las filas al vector nulo, la primera columna pivote obliga a que el primer coeficiente sea cero; la segunda obliga a que el segundo sea cero, y así sucesivamente.
>
> Como todos los coeficientes deben ser nulos, las filas forman una base.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> Una matriz escalonada tiene tres pivotes situados en las columnas 1, 2 y 4, pero sus cinco columnas son no nulas. ¿Qué columnas forman una base de su espacio columna? ¿Por qué no necesitamos las demás?
===
> [!important] Respuesta
> Las columnas 1, 2 y 4.
>
> La matriz formada por estas tres columnas conserva los tres pivotes, por lo que las columnas son linealmente independientes. Añadir cualquiera de las otras columnas no aumenta el rango; por tanto, cada columna sin pivote es combinación lineal de las columnas pivote.
>
> Las tres columnas son independientes y generan todo el espacio columna.
```

## Bases de los espacios fila y columna de cualquier matriz

Hasta ahora hemos trabajado con matrices que ya estaban escalonadas. Si partimos de una matriz cualquiera $A$, podemos llevarla a una [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/04 Eliminación de Gauss y Gauss-Jordan#Forma escalonada por filas|forma escalonada]] $R$ mediante transformaciones elementales por filas.

Sabemos que $L(A)=L(R)$, pero no podemos afirmar lo mismo de sus espacios columna. Las [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/03 Matrices elementales y operaciones elementales#Operaciones elementales por filas|operaciones que hemos realizado sobre las filas]] pueden modificar las columnas y el subespacio que generan.[^a23-conservacion]

Aun así, hay información sobre las columnas originales que sí se conserva: las relaciones lineales entre ellas.

### Independencia de las columnas correspondientes

#### Propiedad

> [!proposicion] Conservación de la independencia de las columnas mediante operaciones por filas
> Sean $A,B\in M_{m\times n}(K)$, donde $B$ se obtiene de $A$ mediante un número finito de transformaciones elementales por filas.
>
> Denotemos las columnas de ambas matrices por
>
> $$
> A=[a_1\ \cdots\ a_n],\qquad B=[b_1\ \cdots\ b_n].
> $$
>
> Para cualquier selección de índices $j_1,\ldots,j_p\in\{1,\ldots,n\}$, distintos entre sí, se cumple:
>
> **1. Conservación de la independencia lineal.**
>
> $$
> (a_{j_1},\ldots,a_{j_p})\text{ es LI}
> \iff (b_{j_1},\ldots,b_{j_p})\text{ es LI}.
> $$
>
> **2. Correspondencia entre bases.**
>
> $$
> \begin{aligned}
> &(a_{j_1},\ldots,a_{j_p})\text{ es base de }C(A)\\
> &\iff (b_{j_1},\ldots,b_{j_p})\text{ es base de }C(B).
> \end{aligned}
> $$
>
> Las columnas correspondientes son las que ocupan las mismas posiciones en ambas matrices, no necesariamente las que tienen las mismas entradas.^[Aula 23, 2.ª parte, diap. 9, proposición.]

#### Demostración

> [!demostracion] Las operaciones por filas conservan las relaciones lineales entre columnas
> **1. Independencia lineal.** Consideremos las submatrices
>
> $$
> A_J=[a_{j_1}\ \cdots\ a_{j_p}],\qquad
> B_J=[b_{j_1}\ \cdots\ b_{j_p}].
> $$
>
> Cada transformación elemental que realizamos sobre las filas de $A$ se realiza también sobre las filas de la submatriz $A_J$. Por tanto, $B_J$ se obtiene de $A_J$ mediante las mismas transformaciones elementales por filas.
>
> Estas transformaciones [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Operaciones elementales y conservación de espacios|conservan el conjunto de soluciones de un sistema homogéneo]]. En particular,
>
> $$
> A_JX=0_{K^m}\iff B_JX=0_{K^m}.
> $$
>
> Si el primer sistema admite únicamente la solución trivial, el segundo también, y viceversa. Por el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#Decidir con una matriz|criterio matricial de independencia lineal]],
>
> $$
> (a_{j_1},\ldots,a_{j_p})\text{ es LI}
> \iff(b_{j_1},\ldots,b_{j_p})\text{ es LI}.
> $$
>
> **2. Generación.** Supongamos que las columnas seleccionadas de $A$ generan $C(A)$. Entonces, cualquier otra columna $a_k$ de $A$ puede expresarse como combinación lineal de ellas:
>
> $$
> a_k=\alpha_1a_{j_1}+\cdots+\alpha_pa_{j_p}.
> $$
>
> Esto equivale a afirmar que el vector de coeficientes $(\alpha_1,\ldots,\alpha_p,-1_K)^T$ es solución del sistema homogéneo cuya [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Del sistema homogéneo a la matriz|matriz de coeficientes]] es $[A_J\mid a_k]$.
>
> Al aplicar las mismas transformaciones elementales por filas a esta matriz, obtenemos $[B_J\mid b_k]$. El vector de coeficientes sigue siendo solución del sistema homogéneo, por lo que
>
> $$
> b_k=\alpha_1b_{j_1}+\cdots+\alpha_pb_{j_p}.
> $$
>
> Así, las columnas seleccionadas de $B$ generan $C(B)$. La implicación recíproca se obtiene aplicando las [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/03 Matrices elementales y operaciones elementales#Reversibilidad de las operaciones|transformaciones elementales inversas]].
>
> Como se conservan tanto la independencia lineal como la condición de generar el espacio columna correspondiente, el sistema seleccionado de $A$ es una base de $C(A)$ si y solo si el sistema correspondiente de $B$ es una base de $C(B)$.

> [!advertencia] Conservar las relaciones lineales no equivale a conservar el subespacio generado
> En general, si $B$ se obtiene de $A$ mediante transformaciones elementales por filas,
>
> $$
> C(A)\neq C(B).
> $$
>
> Sin embargo, si una columna de $A$ es [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Combinación lineal|combinación lineal de otras columnas]] de $A$, la columna correspondiente de $B$ será combinación lineal de las correspondientes columnas de $B$, con los mismos coeficientes.
>
> Las relaciones se conservan, aunque los vectores que intervienen en ellas hayan cambiado.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> ¿Por qué las mismas columnas de dos matrices equivalentes por filas son independientes o dependientes a la vez?
===
> [!important] Respuesta
> Las submatrices de las columnas elegidas también son equivalentes por filas. Sus sistemas homogéneos tienen las mismas soluciones y, por tanto, las mismas relaciones lineales entre esas columnas.
```

### Cálculo de bases mediante eliminación de Gauss

Ya tenemos todos los resultados necesarios para construir bases de los espacios fila y columna de una matriz cualquiera. Basta con escalonarla y estudiar sus posiciones pivote.

#### Propiedad

> [!proposicion] Bases de los espacios fila y columna de una matriz
> Sea $A\in M_{m\times n}(K)$ y sea $R$ una matriz en forma escalonada obtenida de $A$ mediante transformaciones elementales por filas.
>
> Sean $j_1<\cdots<j_r$ los índices de las columnas pivote de $R$ y sean $f_1,\ldots,f_r$ sus filas no nulas.
>
> **1. Base del espacio fila.** Las filas no nulas de la matriz escalonada $R$ forman una base de $L(A)$:
>
> $$
> \boxed{B_{L(A)}=(f_1,\ldots,f_r)}.
> $$
>
> **2. Base del espacio columna.** Las columnas de la matriz original $A$ correspondientes a las columnas pivote de $R$ forman una base de $C(A)$:
>
> $$
> \boxed{B_{C(A)}=(a_{j_1},\ldots,a_{j_r})}.
> $$
>
> Para el espacio fila elegimos los vectores de la matriz escalonada. Para el espacio columna utilizamos los índices de sus pivotes, pero elegimos los vectores de la matriz original.^[Aula 23, 2.ª parte, diap. 10, proposición.]

#### Demostración

> [!demostracion] Aplicación de los resultados anteriores
> **Espacio fila.** Las transformaciones elementales por filas conservan el espacio fila, por lo que $L(A)=L(R)$. Como las [[#Filas no nulas de una matriz escalonada|filas no nulas]] de $R$ forman una base de $L(R)$, forman también una base de $L(A)$.
>
> **Espacio columna.** Las [[#Columnas pivote de una matriz escalonada|columnas pivote]] de $R$ forman una base de $C(R)$. Por la [[#Independencia de las columnas correspondientes|propiedad de correspondencia entre bases]], las columnas situadas en esas mismas posiciones en $A$ constituyen una base de $C(A)$.
>
> No necesitamos que $C(A)=C(R)$ para aplicar este resultado. Es suficiente saber que las relaciones lineales entre columnas correspondientes se conservan.

> [!important] Qué matriz debemos utilizar para seleccionar los vectores
> | Espacio | Cómo identificamos los vectores de la base | De dónde los tomamos |
> | --- | --- | --- |
> | $L(A)$ | Filas no nulas | Matriz escalonada $R$ |
> | $C(A)$ | Índices de las columnas pivote de $R$ | Matriz original $A$ |
> | $N(A)$ | Vectores que acompañan a las variables libres | Solución general de $AX=0$ |
>
> En ninguno de los tres casos es necesario llegar a la [[Matemáticas/Álgebra lineal/Forma escalonada reducida#La condición adicional|forma escalonada reducida]]. Una forma escalonada es suficiente.

### Ejemplo: bases de los espacios asociados a una matriz

> [!ejemplo] Una matriz de cuatro filas y cinco columnas
> Consideremos la matriz^[Aula 23, 2.ª parte, diap. 11, ejemplo.]
>
> $$
> A=\begin{pmatrix}
> -2&5&-1&0&-3\\
> 0&1&3&2&0\\
> 4&-9&5&2&6\\
> 2&-3&7&8&-4
> \end{pmatrix}\in M_{4\times5}(\mathbb R).
> $$
>
> Las filas de $A$ pertenecen a $\mathbb R^5$ y las columnas pertenecen a $\mathbb R^4$. Queremos encontrar una base de cada uno de los subespacios que generan.

#### Escalonamiento de la matriz

Comenzamos utilizando el pivote de la primera fila para anular los elementos que quedan por debajo de él en la primera columna.

$$
\begin{pmatrix}
-2&5&-1&0&-3\\
0&1&3&2&0\\
4&-9&5&2&6\\
2&-3&7&8&-4
\end{pmatrix}
\xrightarrow{L_3\leftarrow L_3+2L_1}
\begin{pmatrix}
-2&5&-1&0&-3\\
0&1&3&2&0\\
0&1&3&2&0\\
2&-3&7&8&-4
\end{pmatrix}.
$$

$$
\xrightarrow{L_4\leftarrow L_4+L_1}
\begin{pmatrix}
-2&5&-1&0&-3\\
0&1&3&2&0\\
0&1&3&2&0\\
0&2&6&8&-7
\end{pmatrix}.
$$

La tercera fila coincide ahora con la segunda. Al restar ambas, obtenemos una fila nula. Utilizamos también el pivote de la segunda fila para anular la segunda entrada de la cuarta.

$$
\xrightarrow{L_3\leftarrow L_3-L_2}
\begin{pmatrix}
-2&5&-1&0&-3\\
0&1&3&2&0\\
0&0&0&0&0\\
0&2&6&8&-7
\end{pmatrix}
\xrightarrow{L_4\leftarrow L_4-2L_2}
\begin{pmatrix}
-2&5&-1&0&-3\\
0&1&3&2&0\\
0&0&0&0&0\\
0&0&0&4&-7
\end{pmatrix}.
$$

Intercambiamos las dos últimas filas para situar la fila nula al final:

$$
\xrightarrow{L_3\leftrightarrow L_4}
R=\begin{pmatrix}
\color{red}{-2}&5&-1&0&-3\\
0&\color{red}{1}&3&2&0\\
0&0&0&\color{red}{4}&-7\\
0&0&0&0&0
\end{pmatrix}.
$$

Hemos obtenido tres pivotes, situados en las columnas primera, segunda y cuarta. Por tanto,

$$
r(A)=3.
$$

#### Base del espacio fila

Como $L(A)=L(R)$, seleccionamos directamente las tres filas no nulas de $R$:

$$
\boxed{
B_{L(A)}=((-2,5,-1,0,-3),(0,1,3,2,0),(0,0,0,4,-7))
}.
$$

Esta base está formada por tres vectores de $\mathbb R^5$ y, en consecuencia,

$$
\dim_{\mathbb R}L(A)=3.
$$

#### Base del espacio columna

Los pivotes de $R$ nos indican que debemos seleccionar las [[#Cálculo de bases mediante eliminación de Gauss|columnas primera, segunda y cuarta]]. Pero los vectores los tomamos de $A$, no de $R$:

$$
A=\begin{pmatrix}
\color{blue}{-2}&\color{orange}{5}&-1&\color{green}{0}&-3\\
\color{blue}{0}&\color{orange}{1}&3&\color{green}{2}&0\\
\color{blue}{4}&\color{orange}{-9}&5&\color{green}{2}&6\\
\color{blue}{2}&\color{orange}{-3}&7&\color{green}{8}&-4
\end{pmatrix}.
$$

Obtenemos así la base

$$
\boxed{B_{C(A)}=((-2,0,4,2),(5,1,-9,-3),(0,2,2,8))}.
$$

En este caso la base contiene tres vectores de $\mathbb R^4$, de modo que

$$
\dim_{\mathbb R}C(A)=3.
$$

> [!advertencia] ¿Qué ocurriría si seleccionásemos las columnas de $R$?
> La primera, la segunda y la cuarta columna de $R$ forman una base de $C(R)$, pero no necesariamente de $C(A)$.
>
> De hecho, en este ejemplo todos los vectores de $C(R)$ tienen su cuarta componente igual a cero, pues la última fila de $R$ es nula.
>
> La primera columna de $A$, en cambio, es $(-2,0,4,2)$, cuya cuarta componente es distinta de cero. Este vector pertenece a $C(A)$, pero no pertenece a $C(R)$.
>
> Por tanto, en este ejemplo se cumple
>
> $$
> L(A)=L(R),\qquad C(A)\neq C(R).
> $$

#### ¿Podríamos elegir las tres primeras filas de la matriz original?

La matriz $A$ tiene rango tres, pero esto no implica que cualquier elección de tres de sus filas constituya una base. Denotemos las filas originales por $u_1,u_2,u_3,u_4$.

Durante el escalonamiento observamos que, al sumar $2u_1$ a la tercera fila, obtuvimos exactamente la segunda. Es decir,

$$
u_3+2u_1=u_2.
$$

Por tanto,

$$
2u_1-u_2+u_3=0_{\mathbb R^5}.
$$

Hemos encontrado una [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#Dependencia lineal|relación lineal no trivial]] entre las tres primeras filas. El sistema $(u_1,u_2,u_3)$ es linealmente dependiente y no puede constituir una base de $L(A)$.[^a23-ejemplo-filas]

#### Base del núcleo de la misma matriz

Podemos aprovechar el escalonamiento que ya hemos realizado para resolver también $AX=0_{\mathbb R^4}$. La matriz tiene cinco columnas y tres pivotes, de modo que esperamos obtener una [[#Cómo obtener una base del núcleo|base del núcleo]] formada por dos vectores.[^a23-nucleo-del-ejemplo]

El sistema homogéneo asociado a $R$ es

$$
\begin{cases}
-2x_1+5x_2-x_3-3x_5=0,\\
x_2+3x_3+2x_4=0,\\
4x_4-7x_5=0.
\end{cases}
$$

Como las columnas tercera y quinta no contienen pivotes, tomamos $x_3=s$ y $x_5=t$. De la última ecuación obtenemos $x_4=7t/4$, y de la segunda,

$$
x_2=-3s-\frac72t.
$$

Sustituyendo en la primera ecuación,

$$
\begin{aligned}
-2x_1+5\left(-3s-\frac72t\right)-s-3t&=0\\
-2x_1-16s-\frac{41}{2}t&=0\\
x_1&=-8s-\frac{41}{4}t.
\end{aligned}
$$

La solución general se puede escribir como

$$
\begin{aligned}
X&=\left(-8s-\frac{41}{4}t,-3s-\frac72t,s,\frac74t,t\right)\\[4pt]
&=s(-8,-3,1,0,0)+t\left(-\frac{41}{4},-\frac72,0,\frac74,1\right).
\end{aligned}
$$

Para evitar fracciones podemos multiplicar el segundo vector por cuatro, lo que [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Transformaciones que conservan el generado|no altera la independencia ni el espacio generado]]. Una base del núcleo es, por tanto,

$$
\boxed{B_{N(A)}=((-8,-3,1,0,0),(-41,-14,0,7,4))}.
$$

El núcleo tiene dimensión dos, como esperábamos:

$$
\dim_{\mathbb R}N(A)=5-3=2.
$$

> [!idea] Tres espacios, una sola reducción de Gauss
> El mismo escalonamiento nos ha permitido obtener tres bases distintas. Los resultados del ejemplo pueden resumirse así:
>
> | Espacio | Espacio que lo contiene | Dimensión |
> | --- | --- | --- |
> | $L(A)$ | $\mathbb R^5$ | $3$ |
> | $C(A)$ | $\mathbb R^4$ | $3$ |
> | $N(A)$ | $\mathbb R^5$ | $2$ |
>
> El número de componentes de los vectores de una base depende del espacio en el que viven. El número de vectores de esa base determina la dimensión del subespacio que generan.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
  - bases
---
> [!note] Pregunta
> Escalonamos una matriz $A$ mediante operaciones por filas y obtenemos $R$, con pivotes en las columnas 1, 3 y 5. ¿De qué matriz tomamos los vectores para obtener una base de $L(A)$ y de $C(A)$?
===
> [!important] Respuesta
> - Para $L(A)$, tomamos las tres filas no nulas de $R$, porque las operaciones por filas conservan el espacio fila.
> - Para $C(A)$, tomamos las columnas 1, 3 y 5 de $A$, porque las operaciones por filas conservan las relaciones lineales entre columnas correspondientes, pero no necesariamente el espacio columna.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> ¿Por qué una columna de la matriz escalonada puede no pertenecer al espacio columna de la matriz original?
===
> [!important] Respuesta
> Las operaciones por filas modifican las componentes de las columnas. Aunque conservan sus relaciones lineales, pueden cambiar el subespacio que generan.
>
> Por ejemplo, si la última fila de la matriz escalonada es nula, todas sus columnas tienen la última componente igual a cero. Las columnas de la matriz original pueden tener una última componente distinta de cero.
>
> Por eso debemos seleccionar las columnas pivote de la matriz original para obtener una base de su espacio columna.
```

## Construcción de bases de subespacios de $K^n$

Los procedimientos anteriores no sirven únicamente para estudiar matrices. También podemos utilizarlos cuando el problema consiste en encontrar una base de un subespacio del que ya conocemos un [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Sistema de vectores generador|sistema generador]].

Sea

$$
V=\langle v_1,\ldots,v_p\rangle\leq K^n.
$$

Podemos disponer los generadores como filas o como columnas de una matriz. Ambas opciones son válidas, pero hay una diferencia importante entre las bases que obtenemos.

### Generadores dispuestos como filas

> [!ejemplo] Construir una base de un subespacio de $\mathbb R^5$
> Consideremos el subespacio^[Aula 23, 2.ª parte, diap. 12, ejemplo.]
>
> $$
> \begin{aligned}
> V=\langle&(-2,5,-1,0,-3),\ (0,1,3,2,0),\\
> &(4,-9,5,2,6),\ (2,-3,7,8,-4)\rangle.
> \end{aligned}
> $$
>
> Denotemos estos cuatro generadores por $u_1,u_2,u_3,u_4$.
>
> Si disponemos los generadores como filas de una matriz $A$, el subespacio $V$ coincide con su [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Espacio fila|espacio fila]]:
>
> $$
> A=\begin{pmatrix}
> -2&5&-1&0&-3\\
> 0&1&3&2&0\\
> 4&-9&5&2&6\\
> 2&-3&7&8&-4
> \end{pmatrix},\qquad V=L(A).
> $$
>
> Es precisamente la [[#Escalonamiento de la matriz|matriz que acabamos de escalonar]]. Ya sabemos que
>
> $$
> R=\begin{pmatrix}
> -2&5&-1&0&-3\\
> 0&1&3&2&0\\
> 0&0&0&4&-7\\
> 0&0&0&0&0
> \end{pmatrix}
> $$
>
> tiene el mismo espacio fila que $A$.
>
> Como $V=L(A)=L(R)$, las filas no nulas de $R$ forman una base de $V$:
>
> $$
> \boxed{B_1=((-2,5,-1,0,-3),(0,1,3,2,0),(0,0,0,4,-7))}.
> $$
>
> En consecuencia, $\dim_{\mathbb R}V=3$.

Observa que el tercer vector de la base no pertenece al sistema generador original. Es un vector nuevo que hemos construido mediante las transformaciones elementales, pero que sigue perteneciendo a $V$.

Si el ejercicio nos pide simplemente encontrar una base de $V$, este procedimiento es suficiente. Si, en cambio, nos pide [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Extraer una base de generadores|extraer una base]] formada exclusivamente por vectores del sistema generador original, necesitamos seleccionar cuáles de ellos conservar.

### Generadores dispuestos como columnas

> [!ejemplo] Extraer una base del sistema generador original
> Consideremos de nuevo el mismo subespacio de $\mathbb R^5$, pero dispongamos ahora [[#Cálculo de bases mediante eliminación de Gauss|sus generadores como columnas]] de una matriz $B$.^[Aula 23, 2.ª parte, diap. 13, ejemplo.]
>
> $$
> B=\begin{pmatrix}
> -2&0&4&2\\
> 5&1&-9&-3\\
> -1&3&5&7\\
> 0&2&2&8\\
> -3&0&6&-4
> \end{pmatrix}.
> $$
>
> En este caso, $V=C(B)$.
>
> Si escalonamos $B$ y seleccionamos sus columnas pivote, podremos identificar qué vectores del sistema generador original forman una base de $V$.

#### Escalonamiento

Dividimos la primera fila por dos para obtener el primer pivote de la forma escalonada utilizada en el ejemplo:

$$
\begin{pmatrix}
-2&0&4&2\\
5&1&-9&-3\\
-1&3&5&7\\
0&2&2&8\\
-3&0&6&-4
\end{pmatrix}
\xrightarrow{L_1\leftarrow\frac12 L_1}
\begin{pmatrix}
-1&0&2&1\\
5&1&-9&-3\\
-1&3&5&7\\
0&2&2&8\\
-3&0&6&-4
\end{pmatrix}.
$$

Anulamos los elementos que quedan por debajo del primer pivote:

$$
\xrightarrow{L_2\leftarrow L_2+5L_1}
\begin{pmatrix}
-1&0&2&1\\
0&1&1&2\\
-1&3&5&7\\
0&2&2&8\\
-3&0&6&-4
\end{pmatrix}
\xrightarrow{L_3\leftarrow L_3-L_1}
\begin{pmatrix}
-1&0&2&1\\
0&1&1&2\\
0&3&3&6\\
0&2&2&8\\
-3&0&6&-4
\end{pmatrix}.
$$

$$
\xrightarrow{L_5\leftarrow L_5-3L_1}
\begin{pmatrix}
-1&0&2&1\\
0&1&1&2\\
0&3&3&6\\
0&2&2&8\\
0&0&0&-7
\end{pmatrix}.
$$

Utilizamos ahora el pivote de la segunda fila:

$$
\xrightarrow{L_3\leftarrow L_3-3L_2}
\begin{pmatrix}
-1&0&2&1\\
0&1&1&2\\
0&0&0&0\\
0&2&2&8\\
0&0&0&-7
\end{pmatrix}
\xrightarrow{L_4\leftarrow L_4-2L_2}
\begin{pmatrix}
-1&0&2&1\\
0&1&1&2\\
0&0&0&0\\
0&0&0&4\\
0&0&0&-7
\end{pmatrix}.
$$

Intercambiamos las filas tercera y cuarta y normalizamos el nuevo pivote:

$$
\xrightarrow{L_3\leftrightarrow L_4}
\begin{pmatrix}
-1&0&2&1\\
0&1&1&2\\
0&0&0&4\\
0&0&0&0\\
0&0&0&-7
\end{pmatrix}
\xrightarrow{L_3\leftarrow\frac14 L_3}
\begin{pmatrix}
-1&0&2&1\\
0&1&1&2\\
0&0&0&1\\
0&0&0&0\\
0&0&0&-7
\end{pmatrix}.
$$

Finalmente, anulamos la última entrada de la quinta fila:

$$
\xrightarrow{L_5\leftarrow L_5+7L_3}
R_B=\begin{pmatrix}
\color{red}{-1}&0&2&1\\
0&\color{red}{1}&1&2\\
0&0&0&\color{red}{1}\\
0&0&0&0\\
0&0&0&0
\end{pmatrix}.
$$

#### Selección de la base

Los pivotes se encuentran en las columnas primera, segunda y cuarta. Seleccionamos, por tanto, las columnas correspondientes de $B$, que son los generadores originales $u_1,u_2,u_4$:

$$
\boxed{B_2=((-2,5,-1,0,-3),(0,1,3,2,0),(2,-3,7,8,-4))}.
$$

El vector $u_3$ no ha sido seleccionado porque es [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia y dependencia lineal#Dependencia y generadores redundantes|redundante]]. De hecho, ya habíamos deducido la relación

$$
u_3=u_2-2u_1.
$$

La eliminación de Gauss ha permitido identificar una base del subespacio sin modificar los vectores que la forman: los tres pertenecen al sistema generador original.

> [!idea] Dos procedimientos, dos bases del mismo subespacio
> Si disponemos los generadores como filas, podemos obtener una base formada por vectores nuevos, construidos mediante combinaciones lineales de los originales.
>
> Si los disponemos como columnas, podemos extraer una base formada por algunos de los generadores originales.
>
> | | Generadores como filas | Generadores como columnas |
> | --- | --- | --- |
> | Identificación del subespacio | $V=L(A)$ | $V=C(B)$ |
> | Vectores que seleccionamos | Filas no nulas de la escalonada | Columnas originales correspondientes a los pivotes |
> | ¿La base está formada necesariamente por generadores originales? | No | Sí |
>
> En ambos casos obtenemos una base de $V$. Las bases pueden estar formadas por vectores distintos, pero [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Todas las bases tienen el mismo número de vectores|contienen el mismo número de vectores]]: $\dim_K V$.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - bases
---
> [!note] Pregunta
> Tenemos cinco generadores de un subespacio de $\mathbb R^6$ y el ejercicio pide extraer una base formada exclusivamente por algunos de esos cinco vectores. ¿Cómo debemos construir la matriz y qué vectores seleccionamos?
===
> [!important] Respuesta
> Disponemos los cinco generadores como columnas de una matriz $A$ de tamaño $6\times5$.
>
> Escalonamos $A$ por filas e identificamos las posiciones de las columnas pivote. Seleccionamos los generadores originales que ocupaban esas posiciones, es decir, las columnas correspondientes de $A$ antes de escalonar.
>
> Así obtenemos una base formada únicamente por vectores del sistema generador original.
```

## Rango y dimensión de los espacios asociados a una matriz

### Igualdad entre las dimensiones del espacio fila y columna

Podemos retomar ahora la relación entre el rango de una matriz y la dimensión de sus espacios asociados.

#### Propiedad

> [!corolario] El rango como dimensión del espacio fila y del espacio columna
> Para toda matriz $A\in M_{m\times n}(K)$ se cumple que^[Aula 23, 2.ª parte, diap. 14, primer corolario.]
>
> $$
> \boxed{\dim_K L(A)=r(A)=\dim_K C(A)}.
> $$

#### Demostración

> [!demostracion] Un pivote por cada vector de las bases
> Sea $R$ una forma escalonada obtenida de $A$ por operaciones elementales sobre filas. Denotemos por $r$ el número de pivotes de $R$.
>
> Para construir una base de $L(A)$ seleccionamos las [[#Cálculo de bases mediante eliminación de Gauss|filas no nulas]] de $R$. Como cada una contiene exactamente un pivote, la base está formada por $r$ vectores.
>
> Para construir una base de $C(A)$ seleccionamos las columnas de $A$ correspondientes a los pivotes de $R$. Como los $r$ pivotes ocupan columnas distintas, obtenemos también $r$ vectores.
>
> En consecuencia,
>
> $$
> \dim_K L(A)=r=\dim_K C(A).
> $$
>
> Por [[#Relación entre el rango y los pivotes|definición del rango]], $r=r(A)$. Queda demostrado que
>
> $$
> \boxed{\dim_K L(A)=r(A)=\dim_K C(A)}.
> $$

> [!advertencia] Misma dimensión no significa mismo espacio
> Si $A$ es de tamaño $m\times n$, sus espacios fila y columna están contenidos en $K^n$ y $K^m$, respectivamente.
>
> Aunque sus [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases, dimensión y coordenadas#Relación entre dimensión e inclusión|dimensiones coinciden]], no tienen por qué ser iguales. Ni siquiera cuando $m=n$ podemos asegurar esa igualdad.
>
> Por ejemplo, la matriz
>
> $$
> A=\begin{pmatrix}1&0\\1&0\end{pmatrix}
> $$
>
> tiene rango uno y sus espacios fila y columna son
>
> $$
> L(A)=\langle(1,0)\rangle,\qquad C(A)=\langle(1,1)\rangle.
> $$
>
> Son dos rectas distintas de $K^2$, aunque ambas tienen dimensión uno.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> ¿Qué recuento explica que $\dim_K L(A)=\dim_K C(A)$ para cualquier matriz $A$?
===
> [!important] Respuesta
> Cada pivote da una fila no nula de la escalonada y selecciona una columna de la matriz original. Ambas bases tienen $r(A)$ vectores.
```

### Rango de una matriz y su transpuesta

#### Propiedad

> [!corolario] Invariancia del rango bajo transposición
> Para toda matriz $A\in M_{m\times n}(K)$ se cumple que^[Aula 23, 2.ª parte, diap. 14, segundo corolario.]
>
> $$
> \boxed{r(A)=r(A^T)}.
> $$

#### Demostración

> [!demostracion] Las filas de $A$ son las columnas de $A^T$
> Al [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/01 Matrices#Transpuesta|transponer una matriz]], sus filas pasan a ser columnas y sus columnas pasan a ser filas. Por tanto,[^a23-rango-transpuesta]
>
> $$
> L(A)=C(A^T).
> $$
>
> Aplicando el [[#Igualdad entre las dimensiones del espacio fila y columna|corolario anterior]],
>
> $$
> \begin{aligned}
> r(A)&=\dim_K L(A)\\
> &=\dim_K C(A^T)\\
> &=r(A^T).
> \end{aligned}
> $$
>
> Transponer una matriz intercambia el papel de sus espacios fila y columna, pero ambos tienen la misma dimensión. El rango permanece inalterado.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> ¿Por qué una matriz $A$ y su transpuesta $A^T$ tienen el mismo rango, aunque sus tamaños puedan ser distintos?
===
> [!important] Respuesta
> Porque las filas de $A$ son las columnas de $A^T$. En consecuencia, $L(A)=C(A^T)$.
>
> Como el rango de una matriz coincide con la dimensión de su espacio fila y de su espacio columna,
>
> $$r(A)=\dim_K L(A)=\dim_K C(A^T)=r(A^T).$$
```

### Relación entre el rango y la dimensión del núcleo

Si reunimos los resultados obtenidos para los tres espacios asociados a $A\in M_{m\times n}(K)$, tenemos

$$
\boxed{
\begin{aligned}
\dim_K L(A)&=r(A),\\
\dim_K C(A)&=r(A),\\
\dim_K N(A)&=n-r(A).
\end{aligned}
}
$$

En particular,

$$
\dim_K N(A)+\dim_K C(A)=n.
$$

El número total de incógnitas se reparte entre las variables principales, cuyo número coincide con el rango, y las variables libres, cuyo número coincide con la [[#Dimensión del núcleo|dimensión del núcleo]]. [[Matemáticas/Álgebra lineal/Espacios vectoriales/07 Núcleo, imagen, rango y nulidad#El teorema rango-nulidad|Esta igualdad]] se deduce directamente de las dos fórmulas de dimensión anteriores.[^a23-dimensiones]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
  - dimension
---
> [!note] Pregunta
> Sea $A\in M_{4\times7}(K)$ con $r(A)=3$. ¿Cuál es la dimensión de cada uno de sus espacios asociados y a qué espacio pertenece cada uno?
===
> [!important] Respuesta
> $$\begin{aligned}\dim_K L(A)&=3,& L(A)&\leq K^7,\\\dim_K C(A)&=3,& C(A)&\leq K^4,\\\dim_K N(A)&=7-3=4,& N(A)&\leq K^7.\end{aligned}$$
>
> El rango determina las dimensiones del espacio fila y del espacio columna. Para el núcleo debemos restar el rango al número de columnas, que es el número de incógnitas.
```

## Transformaciones elementales por columnas

Ya sabemos que una transformación elemental por filas puede expresarse mediante la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/03 Matrices elementales y operaciones elementales#Multiplicación por la izquierda y operaciones elementales|multiplicación de una matriz]] $A$ por una matriz elemental a su izquierda. Podemos describir de manera análoga las transformaciones elementales por columnas, pero esta vez la multiplicación se realiza a la derecha.[^a5-matrices-elementales]

### Multiplicación por una matriz elemental a la derecha

#### Propiedad

> [!proposicion] Transformaciones elementales por columnas y producto matricial
> Sean $A,B\in M_{m\times n}(K)$.
>
> La matriz $B$ se obtiene de $A$ mediante una transformación elemental por columnas si y solo si existe una [[Matemáticas/Álgebra lineal/Matriz elemental#De la identidad a la operación|matriz elemental]] $E\in M_n(K)$ tal que^[Aula 23, 2.ª parte, diap. 15, proposición y TPC.]
>
> $$
> \boxed{B=AE}.
> $$

#### Demostración

> [!demostracion]- El producto matricial como combinación lineal de columnas
> Escribamos $A$ mediante sus columnas:[^a23-tpc-columnas]
>
> $$
> A=[a_1\ \cdots\ a_n].
> $$
>
> Si $E=[e_{ij}]\in M_n(K)$, la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/02 Operaciones#Lectura por columnas y filas|columna]] $j$ del producto $AE$ es la combinación lineal
>
> $$
> (AE)_j=\sum_{i=1}^{n}e_{ij}a_i.
> $$
>
> La columna $j$ de $E$ determina, por tanto, los coeficientes con los que debemos combinar las columnas de $A$ para obtener la columna $j$ del producto.
>
> Una matriz elemental se obtiene de la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/01 Matrices#Matriz identidad|identidad]] mediante una única transformación elemental por filas. También puede obtenerse mediante una única transformación elemental por columnas: para los intercambios y las multiplicaciones por un escalar esto es inmediato; para las sumas de múltiplos de otra fila basta intercambiar el papel de los índices.
>
> Examinemos las tres posibles transformaciones por columnas.
>
> **1. Intercambio de dos columnas.** Si $E$ se obtiene de $I_n$ intercambiando sus columnas $i$ y $j$, sus columnas coinciden con las de la identidad salvo en esas dos posiciones.
>
> Al multiplicar $A$ por $E$, se intercambian $a_i$ y $a_j$ y las restantes columnas no cambian.
>
> **2. Multiplicación de una columna por un escalar no nulo.** Si $E$ se obtiene de $I_n$ multiplicando su columna $j$ por $\lambda\in K\setminus\{0_K\}$, la columna $j$ de $AE$ es $\lambda a_j$ y las restantes columnas coinciden con las de $A$.
>
> **3. Suma de un múltiplo de otra columna.** Supongamos que queremos sustituir la columna $j$ de $A$ por $a_j+\lambda a_i$, con $i\neq j$.
>
> Sea $E_{ij}$ la matriz de tamaño $n\times n$ con un $1_K$ en la posición $(i,j)$ y ceros en las demás entradas. Consideremos la matriz elemental
>
> $$
> E=I_n+\lambda E_{ij}.
> $$
>
> La columna $j$ de $E$ contiene un $1_K$ en la posición $j$ y un $\lambda$ en la posición $i$. Las restantes columnas coinciden con las de la identidad.
>
> Por tanto, la columna $j$ de $AE$ es
>
> $$
> (AE)_j=a_j+\lambda a_i,
> $$
>
> y las demás columnas no cambian. Hemos realizado exactamente la transformación deseada.
>
> En los tres casos podemos representar la transformación elemental por columnas mediante una matriz elemental multiplicada a la derecha de $A$.
>
> Recíprocamente, toda matriz elemental corresponde a una de estas tres operaciones. Por ello, si $B=AE$ con $E$ elemental, $B$ se obtiene de $A$ mediante la transformación elemental por columnas correspondiente.

#### Ejemplo

> [!ejemplo] Sumar a una columna un múltiplo de otra mediante un producto matricial
> Consideremos
>
> $$
> A=\begin{pmatrix}1&2&3\\4&5&6\end{pmatrix}.
> $$
>
> Queremos realizar la transformación $C_2\leftarrow C_2+3C_1$.
>
> Construimos una matriz elemental de tamaño $3\times3$ a partir de la identidad, realizando esa misma operación por columnas:
>
> $$
> I_3=\begin{pmatrix}1&0&0\\0&1&0\\0&0&1\end{pmatrix}
> \xrightarrow{C_2\leftarrow C_2+3C_1}
> E=\begin{pmatrix}1&3&0\\0&1&0\\0&0&1\end{pmatrix}.
> $$
>
> Multiplicamos $A$ por $E$ a la derecha:
>
> $$
> \begin{aligned}
> AE&=\begin{pmatrix}1&2&3\\4&5&6\end{pmatrix}
> \begin{pmatrix}1&3&0\\0&1&0\\0&0&1\end{pmatrix}\\[4pt]
> &=\begin{pmatrix}1&5&3\\4&17&6\end{pmatrix}.
> \end{aligned}
> $$
>
> La primera y la tercera columna no han cambiado. La segunda es ahora
>
> $$
> \begin{pmatrix}2\\5\end{pmatrix}+3\begin{pmatrix}1\\4\end{pmatrix}
> =\begin{pmatrix}5\\17\end{pmatrix},
> $$
>
> tal como queríamos.

> [!important] Izquierda para filas, derecha para columnas
> Sea $A\in M_{m\times n}(K)$.
>
> | Transformación | Producto matricial | Tamaño de la matriz elemental |
> | --- | --- | --- |
> | Por filas | $EA$ | $E\in M_m(K)$ |
> | Por columnas | $AE$ | $E\in M_n(K)$ |
>
> La multiplicación por la izquierda permite combinar las filas de $A$. La multiplicación por la derecha permite combinar sus columnas.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - matrices
---
> [!note] Pregunta
> Sea $A$ una matriz de tamaño $4\times6$. ¿Cómo representamos una transformación elemental por columnas mediante un producto matricial? ¿De qué tamaño debe ser la matriz elemental?
===
> [!important] Respuesta
> Multiplicamos $A$ por una matriz elemental $E$ a su derecha:
>
> $$B=AE.$$
>
> Como $A$ tiene seis columnas, necesitamos una matriz elemental de tamaño $6\times6$.
>
> Podemos construirla aplicando la transformación por columnas deseada a $I_6$.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - matrices
---
> [!note] Pregunta
> Queremos realizar la operación $C_3\leftarrow C_3+2C_1$ sobre una matriz $A$ con tres columnas. ¿Qué matriz elemental debemos multiplicar por la derecha?
===
> [!important] Respuesta
> Aplicamos esa misma operación por columnas a $I_3$:
>
> $$E=\begin{pmatrix}1&0&2\\0&1&0\\0&0&1\end{pmatrix}.$$
>
> El producto $AE$ conserva las dos primeras columnas y sustituye la tercera por $a_3+2a_1$.
```

## Síntesis

> [!idea] Lo que podemos deducir de una matriz escalonada
> Sea $A\in M_{m\times n}(K)$ y sea $R$ una forma escalonada obtenida mediante transformaciones elementales por filas.
>
> El [[#Relación entre el rango y los pivotes|rango]] $r(A)$ es el número de pivotes de $R$.
>
> - Las [[#Cálculo de bases mediante eliminación de Gauss|filas no nulas]] de $R$ forman una base de $L(A)$.
> - Las [[#Independencia de las columnas correspondientes|columnas originales]] de $A$ que corresponden a los pivotes de $R$ forman una base de $C(A)$.
> - Los [[#Cómo obtener una base del núcleo|vectores asociados a las variables libres]] en la solución de $AX=0$ forman una base de $N(A)$.
>
> $$
> \boxed{\dim_K L(A)=\dim_K C(A)=r(A),\qquad\dim_K N(A)=n-r(A)}.
> $$
>
> Si queremos encontrar una base de un subespacio generado por vectores de $K^n$, podemos disponerlos como filas de una matriz. Si necesitamos que la base esté formada por vectores del sistema original, los disponemos como columnas y seleccionamos las correspondientes a los pivotes.

## Casos límite y comprobación

> [!recuerda] Rango completo por filas o por columnas
> Para $A\in M_{m\times n}(K)$, el [[Matemáticas/Álgebra lineal/Rango de una matriz#Cotas y casos extremos|rango]] cumple $0\le r(A)\le\min(m,n)$.
>
> - Si $r(A)=0$, la matriz es nula. Los espacios fila y columna tienen base vacía, y $N(A)=K^n$.
> - Si $r(A)=n$, hay un pivote por incógnita y $N(A)=\{0_{K^n}\}$.
> - Si $r(A)=m$, el espacio columna es todo $K^m$. El núcleo todavía tiene dimensión $n-m$, que puede ser positiva.

![Matriz de tres filas y cuatro columnas, con una fila de cuatro componentes y una columna de tres.](assets/05-espacios-asociados-matriz.svg)

*Las filas de esta matriz tienen cuatro componentes. Los vectores del núcleo también tienen cuatro, una por incógnita. Las columnas, en cambio, tienen tres.* [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/assets/05-espacios-asociados-matriz.excalidraw|Dibujo editable]].

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - nucleo
---
> [!note] Pregunta
> Una matriz $A\in M_{3\times5}(K)$ tiene rango $3$. ¿Puede su núcleo ser trivial?
===
> [!important] Respuesta
> No. Tiene un pivote por fila, pero todavía quedan dos incógnitas libres. Por tanto, $\dim_K N(A)=5-3=2$.
```

## Práctica graduada del boletín

### Bases por reducción

#### Ejercicio 79(b) — Extraer una base de una lista de generadores

En el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/ejercicios/03 Independencia, bases y coordenadas — ejercicios 78–88#Ejercicio 79 · Bases mediante filas y mediante columnas 🤖|ejercicio 79(b)]], se pide hallar una base de $W$ por los dos métodos. En el segundo, indica qué vector de la lista original queda fuera y por qué.[^boletin-bases]

> [!resolucion]- Resolución abreviada
> Llamemos $v_1,\ldots,v_4$ a los generadores del enunciado, en ese orden. Al colocarlos como filas, una forma escalonada es
>
> $$
> \begin{pmatrix}
> 2&-2&4&2\\
> 0&6&6&3\\
> 0&0&4&1\\
> 0&0&0&0
> \end{pmatrix}.
> $$
>
> Para obtenerla, sumamos la primera fila a la segunda y la mitad de la primera a la tercera. Restamos dos tercios de la segunda a la cuarta e intercambiamos las dos últimas. Las tres filas no nulas forman una base de $W$.
>
> Al colocar los generadores como columnas, los pivotes están en las posiciones $1,2,4$. La base que extraemos de la lista original es $(v_1,v_2,v_4)$. La tercera columna queda fuera porque $v_3=-\frac12v_1$. Ambos métodos dan $\dim W=3$.

#### Ejercicio 84(a–b) — Leer un núcleo y un espacio columna de la misma matriz

En el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/ejercicios/03 Independencia, bases y coordenadas — ejercicios 78–88#Ejercicio 84 · Ecuaciones, imágenes, filas y columnas 🤖|ejercicio 84(a–b)]], identifica qué espacio se pide en cada apartado antes de calcular sus bases.[^boletin-bases]

> [!resolucion]- Resolución abreviada
> En (a) se buscan soluciones de $Hx=0$. En (b) se buscan todos los resultados $Hx$. Es la misma matriz de coeficientes $H$, así que podemos escalonarla una sola vez. Su forma reducida es
>
> $$
> \begin{pmatrix}
> 1&0&1&0\\
> 0&1&-1&2\\
> 0&0&0&0\\
> 0&0&0&0
> \end{pmatrix}.
> $$
>
> Para el núcleo, la tercera y la cuarta incógnitas quedan libres. Tomarlas de una en una con valor $1$ da la base $((-1,1,1,0),(0,-2,0,1))$. Para el espacio columna se toman las dos primeras columnas **de $H$**, que dan la base $((1,2,2,-1),(1,1,3,0))$. El rango es $2$ y aquí ambos espacios tienen dimensión $2$.

## 📚 Fuentes

### Material base

Mário Branco, Faculdade de Ciências da Universidade de Lisboa, *Álgebra Linear e Geometria Analítica*, 2026/27.

- **Aula 5 · Transformações elementares**, diapositivas 2, 4 y 6–8. Operaciones por filas, reversibilidad, matrices elementales y producto por la izquierda. Archivo «ALGA-2026-27-AulasTeo-slides-aula5-TransfElem-impressao-1.pdf».
- **Aula 6 · Característica e matrizes invertíveis**, diapositivas 2–3. Invariancia del número de pivotes y definición de rango. Archivo «ALGA-2026-27-AulasTeo-slides-aula6-CaractMatrizesInv-impressao.pdf».
- **Aula 20 · Subespaços de $K^n$**, diapositivas 2–3, 5–11 y 14. Generadores y operaciones que conservan el generado, sistemas homogéneos, espacios de una matriz y criterio de pertenencia. Archivo «Aula 20 - Sub Kn.pdf».
- **Aula 21 · Independência linear e base**, diapositiva 6. Criterio matricial de independencia. Archivo «Aula 21 - Independencia Linear y Bases.pdf».
- **Aula 23, segunda parte · Subespaços de $K^n$**, diapositivas 2–15. Dimensión y base del núcleo (2–4), resultados previos (5–6), lemas y cálculo de bases (7–10), ejemplos (11–13), rangos de $A$ y $A^T$ (14) y operaciones por columnas (15). Archivo «Aula 23 - Subespaços de Kn.pdf».

[^a20-espacios]: Aula 20, diapositivas 8–9. Definiciones de espacio fila, espacio columna y núcleo, con sus espacios ambiente.
[^a23-base-nucleo]: Aula 23, segunda parte, diapositivas 3–4. La primera enuncia la dimensión y la segunda pide justificar que los vectores asociados a los parámetros forman una base. También explica por qué no bastan menos generadores.
[^rango-pivotes]: Aula 6, diapositivas 2–3. Invariancia del número de pivotes y definición de la característica de una matriz. Aula 23, segunda parte, diapositivas 7–8 y 14, aplicación a los espacios fila y columna.
[^a20-combinacion]: Aula 20, diapositiva 14. Equivalencia entre pertenencia al generado, compatibilidad e igualdad de rangos. Se recupera en el Aula 23, segunda parte, diapositiva 5.
[^a21-independencia]: Aula 21, diapositiva 6. Equivalencia entre independencia de las columnas, solución única del homogéneo y rango igual al número de columnas. Se recupera en el Aula 23, segunda parte, diapositiva 5.
[^a23-tpc-filas]: Aula 23, segunda parte, diapositiva 7, primer apartado del lema. La demostración sobre las filas no nulas está asignada como TPC.
[^a23-lema-columnas]: Aula 23, segunda parte, diapositivas 7–8. Demostración del segundo apartado del lema, sobre independencia y generación de las columnas pivote.
[^a23-conservacion]: Aula 20, diapositiva 11, conservación de los espacios por sus operaciones respectivas. Aula 23, segunda parte, diapositivas 9–10, correspondencia entre columnas y advertencia de que el espacio columna puede cambiar al reducir por filas.
[^a23-ejemplo-filas]: Aula 23, segunda parte, diapositiva 11. El ejemplo pide justificar por qué las tres primeras filas de la matriz original no forman una base.
[^a23-nucleo-del-ejemplo]: Aula 23, segunda parte, diapositiva 11, matriz y forma escalonada. El cálculo del núcleo aplica a esa matriz el método de las diapositivas 3–4.
[^a23-rango-transpuesta]: Aula 23, segunda parte, diapositiva 14. Demostración de la invariancia del rango mediante $L(A)=C(A^T)$.
[^a23-dimensiones]: Aula 23, segunda parte, diapositivas 3 y 14. Dimensión del núcleo e igualdad de los rangos fila y columna, de las que se deduce la identidad.
[^a5-matrices-elementales]: Aula 5, diapositivas 6 y 8. Construcción de una matriz elemental a partir de la identidad y producto por la izquierda para efectuar una operación por filas.
[^a23-tpc-columnas]: Aula 23, segunda parte, diapositiva 15. El TPC pide demostrar la equivalencia entre una operación elemental por columnas y el producto por una matriz elemental a la derecha.

### Contraste académico

- Instituto Superior Técnico, ULisboa, [*Álgebra Linear*](https://fenix.tecnico.ulisboa.pt/downloadFile/563568428979297/ApontamentosInteg.pdf), §§3.18–3.24, pp. 43–46. Espacios asociados a una matriz y conservación del espacio fila por reducción.
- Dan Margalit y Joseph Rabinoff, [*Interactive Linear Algebra*, §2.7 «Basis and Dimension»](https://textbooks.math.gatech.edu/ila/dimension.html). Selección de columnas de la matriz original y construcción de una base del núcleo mediante las variables libres.

[^boletin-bases]: FCUL, *ALGA 2026/27 — Exercícios: Enunciados para as aulas teórico-práticas*, fascículo 1–90, p. 21, ejercicios 79 y 84(a–b). Las resoluciones abreviadas siguen los enunciados y desarrollos enlazados del boletín de la asignatura.

## 🧑‍🏫 Prompt para tutor conversacional

Actúa como un tutor de Álgebra Lineal de primer curso univeresitario, en español. Trabaja sobre un cuerpo $K$, normalmente $\mathbb R$ o $\mathbb C$. Da por estudiadas la eliminación de Gauss, las combinaciones lineales y la definición de base. Haz una pregunta cada vez, espera la respuesta y ofrece una pista antes de mostrar la solución. Distingue entre una cuenta equivocada, una columna tomada de la matriz equivocada y una confusión entre dimensión y número de componentes.

Usa el ejemplo de la nota con filas $(1,2,-1,0)$ y $(2,4,1,3)$. Al restar dos veces la primera fila a la segunda se obtiene $(0,0,3,3)$, de modo que los pivotes quedan en las columnas primera y tercera. Deja que el estudiante deduzca qué vectores elegir. Para comprobar sus resultados, la base de $L(A)$ usa las dos filas escalonadas. La de $C(A)$ usa las columnas originales $(1,2)$ y $(-1,1)$. Las incógnitas libres $x_2$ y $x_4$ dan la base $((-2,1,0,0),(-1,0,-1,1))$ de $N(A)$. Los tres espacios tienen dimensión $2$ en este ejemplo, con $L(A),N(A)\leq\mathbb R^4$ y $C(A)\leq\mathbb R^2$.

Pide después justificar por qué los $r(A)$ pivotes dan $\dim L(A)=\dim C(A)=r(A)$ y dejan $n-r(A)$ variables libres para $N(A)$. Para repasar el producto por la derecha, recupera el ejemplo $C_2\leftarrow C_2+3C_1$: la operación se aplica a la identidad del orden de las columnas y la matriz elemental resultante multiplica a $A$ por la derecha. Si hace falta practicar, usa los apartados enlazados de los ejercicios 79 y 84 del boletín.
