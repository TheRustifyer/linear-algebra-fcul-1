---
title: Determinantes — Resumen ALGA I
aliases:
  - Resumen determinantes
tipo:
  - resumen
  - preparatoria
nivel: universitario-introductorio
capa: curricular
fsrs_goal: Elige entre Sarrus, Laplace y triangularización, controla los cambios del determinante y relaciona cofactores, rango, invertibilidad y sistemas.
tags:
  - universidad/alga
  - algebra-lineal
  - determinantes
---

# Determinantes — Resumen de ALGA I

> [!info] Referencias y alcance
> **FCUL · Álgebra Linear e Geometria Analítica · Mário Branco · 2026/2027.**  
> Basado en las **aulas teóricas 13–15** y los **ejercicios 41–57** del enunciado oficial. El ejercicio **58** y la regla de Cramer pertenecen a la **aula 16** y se incluyen únicamente como conexión final.

Para el desarrollo completo: [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/01 Definición y cálculo de determinantes|definición y cálculo]] y [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/02 Propiedades y aplicaciones|propiedades y aplicaciones]].[^desarrollo]

## I. Resumen teórico

### 1. Definición y propósito

El [[Matemáticas/Álgebra lineal/Determinantes|determinante]] es un **escalar** asociado a una [[Matemáticas/Álgebra lineal/Matrices|matriz cuadrada]]. Trabajamos con $K=\mathbb R$ o $K=\mathbb C$ y $n\ge1$:

$$
\det:M_n(K)\longrightarrow K,\qquad A\longmapsto\det(A).
$$

El [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/02 Propiedades y aplicaciones#Criterio determinantal|criterio determinantal]] relaciona la [[Matemáticas/Álgebra lineal/Matriz inversa|invertibilidad]] con el [[Matemáticas/Álgebra lineal/Rango de una matriz|rango]]:

$$
\boxed{\det(A)\neq0\iff A\text{ es invertible}\iff r(A)=n.}
$$

En un [[Matemáticas/Álgebra/Sistemas de ecuaciones lineales|sistema de dos ecuaciones y dos incógnitas]], la [[Matemáticas/Álgebra lineal/Matriz ampliada|matriz de coeficientes]] $\begin{pmatrix}a&b\\c&d\end{pmatrix}$ tiene rango $2$ exactamente cuando $ad-bc\ne0$. Ése es su determinante.

### 2. Definición recursiva

La [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/01 Definición y cálculo de determinantes#Definición recursiva|definición recursiva]] parte de $\det([a])=a$. Para $A=[a_{ij}]\in M_n(K)$, con $n\ge2$, utiliza la primera fila:

$$
\boxed{\det(A)=\sum_{j=1}^{n}a_{1j}(-1)^{1+j}\det(A(1\mid j)).}
$$

**$A(i\mid j)$:** [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/01 Definición y cálculo de determinantes#Suprimir una fila y una columna|submatriz]] que resulta al **suprimir la fila $i$ y la columna $j$** de $A$; su orden es $n-1$.

#### Menor relativo

El [[Matemáticas/Álgebra lineal/Menor de una matriz#El menor asociado a una entrada|menor relativo]] a $(i,j)$ es el **número**

$$
\det(A(i\mid j)).
$$

#### Cofactor o complemento algebraico

El [[Matemáticas/Álgebra lineal/Cofactor de una matriz|cofactor]] incorpora el signo de la posición:

$$
\boxed{\widehat A_{ij}=(-1)^{i+j}\det(A(i\mid j)).}
$$

#### Ejemplo
Para la matriz $A\in M_3(K)$,

$$
A=\begin{bmatrix}1&2&3\\4&5&6\\7&8&9\end{bmatrix},
\qquad A(2\mid3)=\begin{bmatrix}1&2\\7&8\end{bmatrix}.
$$

El [[#Menor relativo|menor relativo]] a $(2,3)$ es $1\cdot8-2\cdot7=-6$; el [[#Cofactor o complemento algebraico|cofactor]] es $\widehat A_{23}=(-1)^5(-6)=6$.

### 3. Órdenes 2 y 3: fórmulas de cálculo

Para una matriz $2\times2$:

$$
\boxed{\det\begin{bmatrix}a&b\\c&d\end{bmatrix}=ad-bc.}
$$

Para una matriz $3\times3$, el desarrollo por la primera fila es

$$
\begin{aligned}
\det\begin{bmatrix}a&b&c\\d&e&f\\g&h&i\end{bmatrix}
&=a(ei-fh)-b(di-fg)+c(dh-eg)\\
&=aei+bfg+cdh-afh-bdi-ceg.
\end{aligned}
$$

### 4. Regla de Sarrus

La [[Matemáticas/Álgebra lineal/Regla de Sarrus|regla de Sarrus]] organiza los seis productos anteriores. A la derecha de la matriz se repiten sus dos primeras columnas:

$$
\begin{array}{ccc|cc}
a&b&c&a&b\\
d&e&f&d&e\\
g&h&i&g&h
\end{array}
$$

Se **suman** los productos de las tres diagonales descendentes y se **restan** los de las tres ascendentes:[^sarrus]

$$
\boxed{\det(A)=\underbrace{aei+bfg+cdh}_{\text{descendentes }\searrow}
-\underbrace{(ceg+afh+bdi)}_{\text{ascendentes }\nearrow}.}
$$

![Regla de Sarrus: se repiten las dos primeras columnas; las diagonales descendentes dan los tres productos que se suman y las ascendentes los tres que se restan.](assets/01-sarrus.svg)

*Las columnas repetidas sólo sirven para leer las diagonales: la matriz sigue siendo $3\times3$. [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/assets/01-sarrus.excalidraw|Dibujo editable]].*

#### Ejemplo: cálculo del determinante mediante el desarrollo de Sarrus

Para la matriz $A$ del [[#Ejemplo|ejemplo de menor y cofactor]],

$$
\begin{aligned}
\det(A)&=(1\cdot5\cdot9+2\cdot6\cdot7+3\cdot4\cdot8)\\
&\quad-(3\cdot5\cdot7+1\cdot6\cdot8+2\cdot4\cdot9)\\
&=225-225=0.
\end{aligned}
$$

> [!warning] Sólo para orden tres
> Sarrus **sólo es válida para matrices $3\times3$**. Repetir columnas en una matriz de orden superior no da una fórmula para su determinante.

### 5. Teorema de Laplace

El [[Matemáticas/Álgebra lineal/Desarrollo de Laplace|teorema de Laplace]] permite desarrollar un determinante por **cualquier fila $k$** o **cualquier columna $k$**:

$$
\boxed{\det(A)=\sum_{j=1}^{n}a_{kj}\widehat A_{kj}}
\qquad\text{(fila }k\text{)},
$$

$$
\boxed{\det(A)=\sum_{i=1}^{n}a_{ik}\widehat A_{ik}}
\qquad\text{(columna }k\text{)}.
$$

El patrón de signos de los cofactores es

$$
\begin{bmatrix}
+&-&+&\cdots\\
-&+&-&\cdots\\
+&-&+&\cdots\\
\vdots&\vdots&\vdots&\ddots
\end{bmatrix}
$$

**Estrategia:** escoger una fila o columna con tantos ceros como sea posible. Si una fila o columna es nula, $\det(A)=0$.

### 6. Matrices triangulares

Si $A$ es [[Matemáticas/Álgebra lineal/Matriz triangular superior|triangular superior]] o [[Matemáticas/Álgebra lineal/Matriz triangular inferior|inferior]], su determinante es el **producto de la [[Matemáticas/Álgebra lineal/Matrices#Diagonal principal|diagonal principal]]**:

$$
\boxed{\det(A)=a_{11}a_{22}\cdots a_{nn}.}
$$

En particular, la [[Matemáticas/Álgebra lineal/Matriz identidad|identidad]] cumple $\det(I_n)=1$. Para calcular por [[Matemáticas/Álgebra lineal/Eliminación de Gauss|triangularización de Gauss]], hay que registrar cómo cambia el determinante en cada [[Matemáticas/Álgebra lineal/Operaciones elementales por filas|operación elemental]].

### 7. Operaciones elementales y determinantes

Sean $A$ la matriz inicial y $B$ la resultante. Denotamos sus filas por $R_i$. Los [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/02 Propiedades y aplicaciones#Efecto de las operaciones elementales|efectos de las operaciones elementales]] son:

| Operación sobre filas | Efecto sobre el determinante |
|---|---|
| $R_i\leftrightarrow R_j$, $i\ne j$ | $\det(B)=-\det(A)$ |
| $R_i\leftarrow\lambda R_i$, $\lambda\ne0$ | $\det(B)=\lambda\det(A)$ |
| $R_i\leftarrow R_i+\lambda R_j$, $i\neq j$ | $\det(B)=\det(A)$ |

Los mismos efectos se aplican a las operaciones con **columnas**.

> [!warning] Escalar una fila o toda la matriz
> Multiplicar **una fila** por $\lambda$ multiplica el determinante por $\lambda$. Multiplicar **toda una matriz de orden $n$** por $\lambda$ lo multiplica por $\lambda^n$:
> $$\boxed{\det(\lambda A)=\lambda^n\det(A).}$$

Si dos filas (o columnas) son [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/02 Propiedades y aplicaciones#Determinante con dos filas iguales|iguales]] o [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/02 Propiedades y aplicaciones#Filas proporcionales|proporcionales]], entonces $\det(A)=0$.

**Procedimiento con Gauss:** triangulariza usando preferentemente operaciones $R_i\leftarrow R_i+\lambda R_j$; registra cada intercambio (cambia el signo) y cada escalado (introduce un factor), y calcula el producto diagonal al final.

### 8. Linealidad por filas o columnas

El determinante es [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/02 Propiedades y aplicaciones#Linealidad por filas y columnas|lineal en cada fila por separado]], manteniendo fijas las otras filas; lo mismo vale para cada columna. Para dos filas $R_i,S_i\in K^n$ y $\lambda\in K$:

$$
\det(\ldots,R_i+S_i,\ldots)
=\det(\ldots,R_i,\ldots)+\det(\ldots,S_i,\ldots).
$$

$$
\det(\ldots,\lambda R_i,\ldots)=\lambda\det(\ldots,R_i,\ldots).
$$

Esto **no** significa que el determinante sea lineal como función de la matriz completa:

$$
\boxed{\det(A+B)\neq\det(A)+\det(B)\quad\text{en general}.}
$$

Ejemplo: $\det(I_2+I_2)=\det(2I_2)=4$, mientras que $\det(I_2)+\det(I_2)=2$.

### 9. Propiedades algebraicas esenciales

Para matrices $A,B\in M_n(K)$, el determinante se conserva al [[Matemáticas/Álgebra lineal/Transpuesta de una matriz|transponer]] y es [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/02 Propiedades y aplicaciones#Multiplicatividad del determinante|multiplicativo]] respecto del [[Matemáticas/Álgebra lineal/Producto matricial|producto matricial]]:

$$
\boxed{\det(A^T)=\det(A)}
$$

$$
\boxed{\det(AB)=\det(A)\det(B)}
$$

$$
\boxed{\det(A^p)=\det(A)^p\quad(p\in\mathbb N,\ p\ge1)}
$$

$$
\boxed{\det(AB)=\det(BA)}
$$

Para la [[Matemáticas/Álgebra lineal/Matriz inversa|inversa]],

$$
\boxed{\det(A^{-1})=\frac1{\det(A)}\quad\text{si }A\text{ es invertible}.}
$$

La [[Matemáticas/Álgebra lineal/Conjugada de una matriz|conjugación de las entradas]] conjuga también el determinante:

$$
\det(\overline A)=\overline{\det(A)}.
$$

> [!warning] Hipótesis del producto
> La igualdad $\det(AB)=\det(BA)$ anterior se ha establecido para $A,B$ **cuadradas del mismo orden**. Si $A$ es $m\times n$ y $B$ es $n\times m$, ambos productos son cuadrados, pero **no** tienen por qué tener el mismo determinante cuando $m\neq n$ (ejercicio 53).

### 10. Determinante, rango y sistemas lineales

Para $A\in M_n(K)$:

$$
\boxed{\det(A)\neq0\iff r(A)=n\iff A\text{ es invertible}.}
$$

En un [[Matemáticas/Álgebra/Sistemas de ecuaciones lineales|sistema]] $AX=B$ con $n$ ecuaciones y $n$ incógnitas, $X\in K^n$ es la columna de incógnitas y $B\in K^n$, la de términos independientes:

- Si $\det(A)\neq0$, el sistema es [[Matemáticas/Álgebra lineal/Teorema de Rouché-Capelli|compatible determinado (SCD)]] para cualquier $B$.
- Si $\det(A)=0$, no puede ser SCD: será [[Matemáticas/Álgebra lineal/Teorema de Rouché-Capelli|compatible indeterminado (SCI) o incompatible (SI)]], según la [[Matemáticas/Álgebra lineal/Matriz ampliada|matriz ampliada]].
- Si además es [[Matemáticas/Álgebra/Sistemas de ecuaciones lineales|homogéneo]] ($AX=0$), $\det(A)=0$ implica que es SCI, con soluciones no nulas.

**Parámetros:** si $A=A_k$, calcula $\det(A_k)$ y estudia por separado los valores de $k$ que lo anulan. El determinante decide la invertibilidad, pero no siempre la compatibilidad de $AX=B$.

### 11. Matriz de cofactores, adjunta e inversa

Para $A\in M_n(K)$, con $n\ge2$, la [[Matemáticas/Álgebra lineal/Matriz adjunta clásica#Construcción|matriz de cofactores]] reúne todos los complementos algebraicos:

$$
\boxed{\widehat A=[\widehat A_{ij}]_{n\times n}.}
$$

La [[Matemáticas/Álgebra lineal/Matriz adjunta clásica|matriz adjunta clásica]] es su [[Matemáticas/Álgebra lineal/Transpuesta de una matriz|transpuesta]]:

$$
\boxed{\operatorname{adj}(A)=\widehat A^T.}
$$

La [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/02 Propiedades y aplicaciones#Identidad de la adjunta|identidad de la adjunta]] es

$$
\boxed{A\operatorname{adj}(A)=\operatorname{adj}(A)A=\det(A)I_n.}
$$

Si $\det(A)\neq0$, de ella obtenemos

$$
\boxed{A^{-1}=\frac1{\det(A)}\operatorname{adj}(A)
=\frac1{\det(A)}\widehat A^T.}
$$

Para calcular **una sola entrada** de la inversa no necesitamos construir toda la matriz:

$$
\boxed{(A^{-1})_{ij}=\frac{\widehat A_{ji}}{\det(A)}.}
$$

**Atención a los índices:** la entrada $(i,j)$ de $A^{-1}$ utiliza el **cofactor $(j,i)$** de $A$, debido a la transposición.

### 12. Conexión posterior: sistemas de Cramer

Un [[Matemáticas/Álgebra lineal/Regla de Cramer|sistema de Cramer]] tiene tantas ecuaciones como incógnitas y es compatible determinado; su matriz $A$ satisface $\det(A)\neq0$. Si $A_j$ se obtiene sustituyendo la columna $j$ de $A$ por $B$, la **regla de Cramer** da

$$
x_j=\frac{\det(A_j)}{\det(A)}.
$$

El [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/ejercicios/03 Cofactores, adjunta y Cramer — ejercicios 55–58|ejercicio 58]] aplica esta regla.

---

## II. Síntesis de bolsillo — dos líneas por concepto

| Concepto / símbolo | Definición o regla esencial |
|---|---|
| [[Matemáticas/Álgebra lineal/Determinantes\|Determinante]] $\det(A)$, $\lvert A\rvert$ | Escalar asociado a una **matriz cuadrada** $A$. No es una matriz. |
| [[Matemáticas/Álgebra lineal/Matrices\|Matriz cuadrada]] $A\in M_n(K)$ | Matriz cuadrada de orden $n$ con entradas en $K$. |
| [[#2. Definición recursiva\|Submatriz]] $A(i\mid j)$ | **Submatriz:** suprimir la fila $i$ y la columna $j$ de $A$; resulta una matriz de orden $n-1$. |
| [[#Ejemplo\|Ejemplo de submatriz]] $A(2\mid3)$ | Se **eliminan la segunda fila y la tercera columna** (no se seleccionan). |
| [[Matemáticas/Álgebra lineal/Menor de una matriz\|Menor en]] $(i,j)$ | Número $\det(A(i\mid j))$, sin incorporar el signo del cofactor. |
| [[Matemáticas/Álgebra lineal/Cofactor de una matriz\|Cofactor]] $\widehat A_{ij}$ | **Cofactor / complemento algebraico:** $(-1)^{i+j}\det(A(i\mid j))$. |
| [[#Cofactor o complemento algebraico\|Signo del cofactor]] $(-1)^{i+j}$ | Signo del cofactor: $+$ si $i+j$ es par y $-$ si es impar. |
| [[Matemáticas/Álgebra lineal/Matriz adjunta clásica#Construcción\|Matriz de cofactores]] $\widehat A$ | **Matriz de cofactores:** cada entrada es $\widehat A_{ij}$. No confundir con un cofactor individual. |
| [[Matemáticas/Álgebra lineal/Matriz adjunta clásica\|Adjunta]] $\operatorname{adj}(A)$ | **Matriz adjunta:** $\operatorname{adj}(A)=\widehat A^T$. |
| [[#2. Definición recursiva\|Definición recursiva]] | El determinante de orden $n$ se calcula mediante determinantes de orden $n-1$; parte de $\det([a])=a$. |
| [[#3. Órdenes 2 y 3: fórmulas de cálculo\|Determinante]] $2\times2$ | $\det\!\begin{bmatrix}a&b\\c&d\end{bmatrix}=ad-bc$. |
| [[Matemáticas/Álgebra lineal/Regla de Sarrus\|Regla de Sarrus]] | Suma de tres productos diagonales menos otros tres. **Exclusiva de $3\times3$**. |
| [[Matemáticas/Álgebra lineal/Desarrollo de Laplace\|Desarrollo de Laplace]] | Expansión por una fila $k$: $\det(A)=\sum_j a_{kj}\widehat A_{kj}$; también puede hacerse por una columna. |
| [[#5. Teorema de Laplace\|Fila/columna nula]] | Si existe una fila o columna compuesta enteramente de ceros, $\det(A)=0$. |
| [[#6. Matrices triangulares\|Matriz triangular]] | Determinante igual al producto de los elementos diagonales: $\prod_i a_{ii}$. |
| [[Matemáticas/Álgebra lineal/Matriz identidad\|Determinante de la identidad]] $\det(I_n)$ | Vale $1$. |
| [[Matemáticas/Álgebra lineal/Operaciones elementales por filas\|Intercambio]] $R_i\leftrightarrow R_j$ | Intercambiar dos filas **cambia el signo** del determinante. |
| [[#7. Operaciones elementales y determinantes\|Escalado de una fila]] $R_i\leftarrow\lambda R_i$ | Multiplicar una fila por $\lambda\ne0$ **multiplica el determinante** por $\lambda$. |
| [[#7. Operaciones elementales y determinantes\|Reemplazo de una fila]] $R_i\leftarrow R_i+\lambda R_j$ | Sumar un múltiplo de otra fila **no modifica** el determinante ($i\neq j$). |
| [[#7. Operaciones elementales y determinantes\|Operaciones con columnas]] | Tienen los mismos efectos sobre el determinante que las operaciones correspondientes con filas. |
| [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/02 Propiedades y aplicaciones#Determinante con dos filas iguales\|Filas/columnas iguales]] | Dos filas o columnas iguales implican $\det(A)=0$. |
| [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/02 Propiedades y aplicaciones#Filas proporcionales\|Filas/columnas proporcionales]] | Dos filas o columnas proporcionales implican $\det(A)=0$. |
| [[#8. Linealidad por filas o columnas\|Linealidad por filas]] | El determinante es lineal en **una fila cada vez**, manteniendo las demás fijas; análogamente por columnas. |
| [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/02 Propiedades y aplicaciones#Escalar una matriz completa\|Escala global]] $\det(\lambda A)$ | Si $A$ es de orden $n$, $\det(\lambda A)=\lambda^n\det(A)$. |
| [[#8. Linealidad por filas o columnas\|Suma de matrices]] $\det(A+B)$ | **No** es igual a $\det(A)+\det(B)$, en general. |
| [[Matemáticas/Álgebra lineal/Transpuesta de una matriz\|Traspuesta]] $\det(A^T)$ | $\det(A^T)=\det(A)$. |
| [[Matemáticas/Álgebra lineal/Conjugada de una matriz\|Conjugada]] $\det(\overline A)$ | $\det(\overline A)=\overline{\det(A)}$ (entradas complejas). |
| [[Matemáticas/Álgebra lineal/Producto matricial\|Producto]] $\det(AB)$ | $\det(AB)=\det(A)\det(B)$ para matrices cuadradas del mismo orden. |
| [[#9. Propiedades algebraicas esenciales\|Orden de los factores]] $\det(AB)$ frente a $\det(BA)$ | Son iguales si $A,B\in M_n(K)$; **no es un teorema general para matrices rectangulares**. |
| [[Matemáticas/Álgebra lineal/Potencia de una matriz\|Potencia]] $\det(A^p)$ | $\det(A^p)=\det(A)^p$ para $p\in\mathbb N$, $p\ge1$. |
| [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/02 Propiedades y aplicaciones#Determinante de la inversa\|Inversa]] $\det(A^{-1})$ | $\det(A^{-1})=1/\det(A)$ si $A$ es invertible. |
| [[Matemáticas/Álgebra lineal/Matriz inversa\|Invertibilidad]] | $A$ invertible $\iff\det(A)\neq0\iff r(A)=n$. |
| [[Matemáticas/Álgebra lineal/Rango de una matriz\|Matriz singular]] $\det(A)=0$ | $A$ es singular / no invertible y $r(A)<n$. |
| [[Matemáticas/Álgebra/Sistemas de ecuaciones lineales\|Sistema homogéneo]] $AX=0$ | Si $\det(A)\neq0$, solo solución nula (SCD); si $\det(A)=0$, SCI con soluciones no nulas. |
| [[Matemáticas/Álgebra lineal/Teorema de Rouché-Capelli\|Sistema general]] $AX=B$ | Si $\det(A)\neq0$, SCD; si vale cero, puede ser SCI o SI. |
| [[#10. Determinante, rango y sistemas lineales\|Parámetros]] | Resolver $\det(A_k)=0$ localiza valores de $k$ en los que la matriz no es invertible. |
| [[#11. Matriz de cofactores, adjunta e inversa\|Identidad de la adjunta]] | $A\operatorname{adj}(A)=\operatorname{adj}(A)A=\det(A)I_n$. |
| [[Matemáticas/Álgebra lineal/Matriz adjunta clásica\|Inversa por adjunta]] | $A^{-1}=\operatorname{adj}(A)/\det(A)$, únicamente si $\det(A)\neq0$. |
| [[#11. Matriz de cofactores, adjunta e inversa\|Entrada de la inversa]] | $(A^{-1})_{ij}=\widehat A_{ji}/\det(A)$: los índices aparecen **intercambiados**. |
| [[Matemáticas/Álgebra lineal/Regla de Cramer\|Sistema de Cramer]] | Sistema cuadrado SCD; $x_j=\det(A_j)/\det(A)$ con $\det(A)\neq0$ (aula 16). |

---

## III. Qué herramienta usar en cada ejercicio

| Ejercicios | Herramienta principal |
|---|---|
| **41** | Determinantes de [[#3. Órdenes 2 y 3: fórmulas de cálculo\|órdenes dos y tres]]; [[#4. Regla de Sarrus\|Sarrus]]. |
| **42** | Comparar [[Matemáticas/Álgebra lineal/Regla de Sarrus\|Sarrus]] con [[Matemáticas/Álgebra lineal/Desarrollo de Laplace\|Laplace]] por fila y por columna. |
| **43** | Detectar [[#6. Matrices triangulares\|matrices triangulares]] y [[#5. Teorema de Laplace\|filas o columnas nulas]]. |
| **44–45** | [[#7. Operaciones elementales y determinantes\|Operaciones elementales]], elección de fila en [[#5. Teorema de Laplace\|Laplace]] y [[Matemáticas/Álgebra lineal/Eliminación de Gauss\|triangularización]]. |
| **46–48** | [[#7. Operaciones elementales y determinantes\|Intercambios y escalados]]; [[#8. Linealidad por filas o columnas\|linealidad en una fila o columna]]. |
| **49–50** | [[#9. Propiedades algebraicas esenciales\|Propiedades algebraicas]]: producto, potencias, transpuestas, inversas y escalares. |
| **51** | Discutir [[Matemáticas/Álgebra lineal/Matriz inversa\|invertibilidad]] y [[#10. Determinante, rango y sistemas lineales\|sistemas homogéneos con un parámetro]]. |
| **52–54** | Demostraciones y contraejemplos; respetar hipótesis y relacionar con el [[Matemáticas/Álgebra lineal/Rango de una matriz\|rango]]. |
| **55** | Construir $\widehat A$ y obtener $A^{-1}$ mediante la [[Matemáticas/Álgebra lineal/Matriz adjunta clásica\|adjunta clásica]]. |
| **56** | Calcular [[#11. Matriz de cofactores, adjunta e inversa\|entradas concretas de la inversa]] mediante cofactores. |
| **57** | Demostrar propiedades de la [[Matemáticas/Álgebra lineal/Matriz adjunta clásica\|adjunta]] cuando $A$ es invertible. |
| **58** | [[Matemáticas/Álgebra lineal/Regla de Cramer\|Regla de Cramer]]: **bloque posterior**, aula 16. |

## IV. Errores que evitar

1. Confundir $A(i\mid j)$ (**submatriz**) con $\det(A(i\mid j))$ (**[[Matemáticas/Álgebra lineal/Menor de una matriz|menor]], escalar**) o con $\widehat A_{ij}$ (**[[Matemáticas/Álgebra lineal/Cofactor de una matriz|cofactor]], escalar**).
2. Olvidar el signo $(-1)^{i+j}$ del [[#Cofactor o complemento algebraico|cofactor]].
3. Confundir la [[Matemáticas/Álgebra lineal/Matriz adjunta clásica#Construcción|matriz de cofactores]] $\widehat A$ con la [[Matemáticas/Álgebra lineal/Matriz adjunta clásica|adjunta]] $\widehat A^T$.
4. Aplicar [[#4. Regla de Sarrus|Sarrus]] a matrices que no son de orden $3$.
5. Tratar un intercambio o un escalado de filas como si [[#7. Operaciones elementales y determinantes|conservara el determinante]].
6. Usar $\det(\lambda A)=\lambda\det(A)$ en lugar de $\lambda^n\det(A)$ ([[#7. Operaciones elementales y determinantes|escala global]]).
7. Suponer que $\det(A+B)=\det(A)+\det(B)$ por confundir la [[#8. Linealidad por filas o columnas|linealidad en una fila]] con la linealidad en toda la matriz.
8. Concluir que $\det(A)=0$ implica que **todo** sistema $AX=B$ es SCI; podría ser [[Matemáticas/Álgebra lineal/Teorema de Rouché-Capelli|incompatible]].
9. Aplicar $\det(AB)=\det(BA)$ ([[#9. Propiedades algebraicas esenciales|hipótesis del producto]]) sin verificar que $A$ y $B$ son cuadradas del mismo orden.
10. Calcular $(A^{-1})_{ij}$ con $\widehat A_{ij}$ en lugar de $\widehat A_{ji}$ ([[#11. Matriz de cofactores, adjunta e inversa|índices de la inversa]]).

## 📚 Fuentes

[^desarrollo]: [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/01 Definición y cálculo de determinantes|Definición y cálculo de determinantes]] y [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/02 Propiedades y aplicaciones|Propiedades y aplicaciones]]: desarrollo de las definiciones, identidades y procedimientos de esta síntesis, con las referencias docentes de FCUL de las aulas 13–16. La correspondencia de problemas se recoge en el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/02 Determinantes/ejercicios/00 Índice de ejercicios|índice de ejercicios 41–58]].
[^sarrus]: W. Keith Nicholson, *Linear Algebra with Applications*, [§3.1, «The Cofactor Expansion»](https://math.libretexts.org/Bookshelves/Linear_Algebra/Linear_Algebra_with_Applications_%28Nicholson%29/03%3A_Determinants_and_Diagonalization/3.01%3A_The_Cofactor_Expansion), nota 2 al final de la sección: repetición de las dos primeras columnas, seis productos y restricción a orden tres. El cálculo numérico reutiliza la matriz del ejemplo de menor y cofactor.
