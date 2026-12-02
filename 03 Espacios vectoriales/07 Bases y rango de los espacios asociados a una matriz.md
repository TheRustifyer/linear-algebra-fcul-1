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
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz|Espacios asociados a una matriz]]"
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia, bases y coordenadas|Independencia, bases y coordenadas]]"
desbloquea:
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/08 Sumas de subespacios y suma directa|Sumas de subespacios y suma directa]]"
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/09 Cuatro subespacios fundamentales|Cuatro subespacios fundamentales]]"
relacionado:
  - "[[Matemáticas/Álgebra lineal/Espacios vectoriales/07 Núcleo, imagen, rango y nulidad|Núcleo, imagen, rango y nulidad]]"
fsrs_goal: Justifica la igualdad de los rangos fila y columna y obtiene bases del núcleo, del espacio fila y del espacio columna mediante reducción, distinguiendo columnas originales y filas reducidas.
tags:
  - matematicas
  - algebra-lineal
  - espacios-vectoriales
  - fcul
  - leccion
---

# Bases y rango de los espacios asociados a una matriz

Para $A\in M_{m\times n}(K)$, el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Espacio fila|espacio fila]] está contenido en $K^n$ y el [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Espacio columna|espacio columna]], en $K^m$. Sus dimensiones coinciden, aunque los subespacios puedan ser distintos. La reducción permite calcular bases de ambos y del núcleo.

## Rango y bases

### Rango

El [[Matemáticas/Álgebra lineal/Rango de una matriz|rango]] $r(A)$ cuenta los pivotes de una [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/04 Eliminación de Gauss y Gauss-Jordan|forma escalonada]] de $A$. Cada pivote permite elegir un vector para la base del espacio fila y otro para la del espacio columna.[^a23-bases]

### Filas no nulas de una matriz escalonada

#### Propiedad

> [!propiedad] Base del espacio fila de una escalonada
> Si $R$ está en forma escalonada, sus filas no nulas forman una base de $L(R)$.[^a23-tpc-filas]

#### Demostración

> [!demostracion] Demostración · TPC resuelto
> Sean $f_1,\ldots,f_r$ las filas no nulas y $j_1<\cdots<j_r$ sus columnas pivote. Estas filas generan $L(R)$, pues las filas que se omiten son nulas.
>
> Si hubiese una relación no trivial $\sum_{i=1}^{r}\alpha_if_i=0_{K^n}$, sea $k$ el primer índice con $\alpha_k\ne0_K$. Para $i<k$, el coeficiente $\alpha_i$ es cero. Para $i>k$, la entrada $(f_i)_{j_k}$ es cero porque el pivote de esa fila queda a la derecha. La componente $j_k$ de la relación da
>
> $$
> 0_K=\sum_{i=1}^{r}\alpha_i(f_i)_{j_k}
>     =\alpha_k(f_k)_{j_k}.
> $$
>
> Como $(f_k)_{j_k}\ne0_K$, se sigue que $\alpha_k=0_K$, en contradicción con su elección. Las filas son independientes. Si $r=0$, la base es la lista vacía. $\blacksquare$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> ¿Por qué las filas no nulas de una escalonada son linealmente independientes?
===
> [!important] Respuesta
> En una relación no trivial, el pivote de la primera fila con coeficiente no nulo dejaría una componente no nula. Las filas posteriores tienen cero en esa columna.
```

### Bases por reducción

#### Propiedad

> [!propiedad] Qué filas y columnas se toman
> Sea $R$ una forma escalonada obtenida de $A$ por filas.[^a23-bases][^rango]
>
> - Para una base de $L(A)$, tomamos las filas no nulas **de $R$**.
> - Para una base de $C(A)$, localizamos los pivotes en $R$ y tomamos las columnas correspondientes **de $A$**.

#### Demostración

> [!demostracion] Demostración
> **Filas.** Las [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Operaciones elementales y conservación de espacios|operaciones por filas conservan el espacio fila]]. Aplicamos a $R$ el resultado anterior.
>
> **Columnas de $R$.** Si hay $r$ pivotes, todas las columnas son cero de la fila $r+1$ en adelante. Al restringir las $r$ columnas pivote a las primeras $r$ filas, obtenemos una matriz triangular superior con diagonal no nula. Por tanto, en esas $r$ componentes hay solución única para expresar cualquier columna de $R$ como combinación de las columnas pivote. Las demás componentes valen cero en ambos miembros. Si $r=0$, todas las columnas son nulas y la base es vacía.
>
> **Columnas de $A$.** Existe una matriz invertible $Q$ con $R=QA$. Si $a_j$ es la columna $j$ de $A$, la columna correspondiente de $R$ es $Qa_j$. Para cualesquiera coeficientes,
>
> $$
> \sum_j\alpha_j Qa_j=0_{K^m}
> \quad\Longleftrightarrow\quad
> \sum_j\alpha_j a_j=0_{K^m}.
> $$
>
> Aplicamos $Q^{-1}$ para volver de una relación entre columnas de $R$ a la misma relación entre columnas de $A$. Eso conserva tanto la independencia de las elegidas como la posibilidad de escribir las demás mediante ellas. $\blacksquare$

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> ¿De qué matriz se toman las columnas y las filas al calcular bases mediante Gauss?
===
> [!important] Respuesta
> Las columnas pivote se toman de la original; para el espacio fila se toman las filas no nulas de una forma escalonada.
```

> [!warning] Las primeras filas de la matriz original pueden ser dependientes
> En un ejemplo de rango $3$, las tres primeras filas de $A$ son[^a23-ejemplo-filas]
>
> $$
> \begin{aligned}
> f_1&=(-2,5,-1,0,-3),\\
> f_2&=(0,1,3,2,0),\\
> f_3&=(4,-9,5,2,6)=-2f_1+f_2.
> \end{aligned}
> $$
>
> Esas tres filas no forman una base. La regla toma las tres filas no nulas de la escalonada, después de reducir.

Para obtener una base del [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado|subespacio generado por una lista]], también podemos poner sus vectores como filas de una matriz. La base sale de la escalonada. Si queremos **escoger vectores de la lista inicial**, los ponemos como columnas.[^a23-generadores]

### Igualdad de los rangos fila y columna

#### Propiedad

> [!corolario] Dimensiones del espacio fila y del espacio columna
> Para toda matriz $A$,[^a23-bases]
>
> $$
> \boxed{\dim_K L(A)=r(A)=\dim_K C(A).}
> $$
>
> En una forma escalonada, cada fila no nula tiene un pivote. Las dos bases construidas arriba tienen, por tanto, un vector por pivote.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> ¿Qué dimensión tiene el espacio columna de una matriz de rango $r$?
===
> [!important] Respuesta
> $r(A)=\dim C(A)$: el número de vectores de una base de su espacio columna.
```

> [!corolario] Rango de la traspuesta
> Para toda matriz $A$,[^a23-bases]
>
> $$
> \boxed{r(A^T)=r(A).}
> $$
>
> Las filas de $A$ son las columnas de su [[Matemáticas/Álgebra lineal/Transpuesta de una matriz|traspuesta]], de modo que $C(A^T)=L(A)$ al leerlas como vectores. El corolario anterior da $r(A^T)=\dim_K C(A^T)=\dim_K L(A)=r(A)$.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> ¿Qué cantidades coinciden con el rango de una matriz?
===
> [!important] Respuesta
> La dimensión del espacio columna, la del espacio fila, el número de pivotes y el rango de su traspuesta.
```


## El núcleo

### Dimensión y base del núcleo

#### Propiedad

> [!teorema] Una base del núcleo a partir de las variables libres
> Sea $A\in M_{m\times n}(K)$ y sea $r=r(A)$. Si el sistema $Ax=0$ tiene $p=n-r$ variables libres, los $p$ vectores obtenidos al tomar, sucesivamente, una de esas variables igual a $1_K$ y las demás iguales a $0_K$ forman una base de $N(A)$.[^a23-nucleo]
>
> $$
> \boxed{\dim N(A)=n-r(A).}
> $$

#### Demostración

> [!demostracion] Demostración
> Esos vectores ya [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#El conjunto solución de un sistema homogéneo|generan todas las soluciones]]. Queda comprobar que son independientes.
>
> Llamemos $w_j$ al vector obtenido al poner a uno la variable libre $j$. Entre las componentes libres de $w_j$, solo la $j$ vale $1_K$. Por tanto, en una relación
>
> $$
> \alpha_1w_1+\cdots+\alpha_pw_p=0_{K^n},
> $$
>
> la componente que corresponde a la variable libre $j$ es $\alpha_j$. Todas esas componentes son cero, luego todos los coeficientes son cero. Hay $p$ vectores independientes que generan el núcleo. Si $p=0$, solo queda la solución nula y la base es vacía. $\blacksquare$

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> ¿Cómo se construye una base del núcleo desde las variables libres?
===
> [!important] Respuesta
> Se escribe la solución homogénea como combinación de parámetros. Para cada variable libre se toma el vector obtenido al darle valor uno y a las demás cero.
```

> [!definicion] Nulidad
> La [[Matemáticas/Álgebra lineal/Espacios vectoriales/07 Núcleo, imagen, rango y nulidad#El teorema rango-nulidad|nulidad]] de $A$, escrita $\operatorname{nul}(A)$, es la dimensión de $N(A)$.

Así, el número de pivotes más el número de variables libres es $r(A)+\operatorname{nul}(A)=n$.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - cuatro-subespacios
---
> [!note] Pregunta
> ¿Cuánto vale la nulidad de una matriz con $n$ columnas y rango $r$?
===
> [!important] Respuesta
> $\operatorname{nul}(A)=n-r$. En el recuento interviene el número de columnas de $A$.
```

> [!corolario] Número mínimo de generadores del núcleo
> Toda lista que genere $N(A)$ tiene al menos $n-r(A)$ vectores. Se alcanza ese mínimo con una base, por la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia, bases y coordenadas#Criterios en dimensión $n$|cota para listas generadoras]].[^a23-nucleo]


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> ¿Cuántos vectores hacen falta como mínimo para generar el núcleo de una matriz de $n$ columnas y rango $r$?
===
> [!important] Respuesta
> Hacen falta $n-r$. Es la dimensión del núcleo y el número de vectores de cualquiera de sus bases.
```

## Ejemplos y casos límite

### Ejemplo — filas y columnas que generan el mismo plano

Sea

$$
A=\begin{pmatrix}1&0&1\\0&1&1\\1&1&2\end{pmatrix}.
$$

La tercera fila es suma de las primeras dos, y lo mismo ocurre con las columnas. Las dos primeras son independientes en ambos casos, por sus dos primeras componentes. Por tanto $r(A)=2$ y

$$
C(A)=L(A)=\langle(1,0,1),(0,1,1)\rangle=\{(x,y,z):z=x+y\}.
$$

En esta matriz simétrica coinciden como subespacios de $\mathbb R^3$. Esa igualdad concreta no se deduce sólo de tener la misma dimensión y no ocurre para toda matriz cuadrada.

### Ejemplo — los tres espacios de una matriz rectangular

Recuperemos la matriz $A$ y su forma escalonada reducida $R$ del [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Espacios asociados a una matriz#Ejemplo — Resolver el sistema de cuatro incógnitas|sistema de cuatro incógnitas]]. La reducción deja los pivotes en las columnas $1$ y $2$. Esas posiciones se usan de dos maneras distintas:[^ejemplo-rectangular]

- **Para $L(A)$**, tomamos las dos filas no nulas de la **reducida** $R$. La base es $\big((1,0,2,3),(0,1,1,2)\big)$.
- **Para $C(A)$**, volvemos a la **original** $A$ y tomamos sus columnas $1$ y $2$. La base es $\big((1,-3,-1),(-2,4,0)\big)$.
- **Para $N(A)$**, usamos los generadores del sistema resuelto en la 05. En las componentes libres $(x_3,x_4)$, el primer vector tiene $(1,0)$ y el segundo $(0,1)$. Por el criterio anterior, esos dos generadores forman una base.

Las tres bases tienen dos vectores. Para el núcleo son $4-2=2$ porque hay cuatro incógnitas y dos pivotes.



```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> ¿En qué espacios viven el espacio fila y el espacio columna de $A\in M_{m\times n}(K)$?
===
> [!important] Respuesta
> $\operatorname{Row}(A)\subseteq K^n$ y $\operatorname{Col}(A)\subseteq K^m$; ambos tienen dimensión igual al rango de $A$.
```

> [!warning] Misma dimensión no implica mismo subespacio
> Dos rectas distintas tienen dimensión uno. Del mismo modo, $\dim L(A)=\dim C(A)$ no afirma que sus vectores coincidan. Para una matriz rectangular ni siquiera viven en el mismo espacio coordenado.

El núcleo se compara con el espacio fila dentro de $K^n$, mientras que el núcleo de la traspuesta se compara con el espacio columna dentro de $K^m$. La [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/09 Cuatro subespacios fundamentales|nota de ortogonalidad]] estudia estas relaciones geométricas sobre $\mathbb R$.

### Las cuatro dimensiones

> [!ampliacion]- Ampliación del MIT · Dos pares de subespacios
> Si $r=r(A)$, el núcleo izquierdo se calcula con $A^T$. La traspuesta tiene $m$ columnas y [[#Igualdad de los rangos fila y columna|rango $r$]], así que el [[#Dimensión y base del núcleo|mismo recuento de variables libres]] da $\dim N(A^T)=m-r$.[^mit-cuatro-dimensiones]
>
> | Subespacio | Ambiente | Dimensión |
> |---|---|---|
> | $L(A)$ | $K^n$ | $r$ |
> | $N(A)$ | $K^n$ | $n-r$ |
> | $C(A)$ | $K^m$ | $r$ |
> | $N(A^T)$ | $K^m$ | $m-r$ |
>
> En cada ambiente, las dimensiones del par suman la dimensión del espacio. Para concluir que los sumandos son complementarios todavía habría que comprobar su intersección.
>
> ![[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/assets/anki/ALGA — Tarjetas de ampliación#^cuatro-dimensiones]]

## Operaciones elementales por columnas

### Multiplicación por la derecha

#### Propiedad

> [!propiedad] Una matriz elemental actúa sobre columnas
> Sean $A,B\in M_{m\times n}(K)$. Si $t$ es una operación elemental por columnas, aplicarla a $I_n$ da su matriz elemental $E$.[^a23-tpc-columnas]
>
> $$
> I_n\xrightarrow{t}E,\qquad
> \boxed{A\xrightarrow{t}B\quad\Longleftrightarrow\quad B=AE.}
> $$
>
> Por tanto, $B$ se obtiene de $A$ mediante una operación elemental por columnas si y solo si $B=AE$ para alguna matriz elemental $E\in M_n(K)$.

#### Demostración

> [!demostracion] Demostración · TPC resuelto
> Llamemos $t'$ a la operación por filas que corresponde a $t$ al [[Matemáticas/Álgebra lineal/Transpuesta de una matriz|trasponer]]. Por ejemplo, $C_j\leftarrow C_j+\lambda C_i$ en $A$ pasa a ser $L_j\leftarrow L_j+\lambda L_i$ en $A^T$.
>
> Aplicar $t'$ a $I_n$ da $E^T$. Por la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/01 Matrices y sistemas/03 Matrices elementales y operaciones elementales#Multiplicación por la izquierda y operaciones elementales|regla de multiplicación por la izquierda]],
>
> $$
> A\xrightarrow{t}B
> \quad\Longleftrightarrow\quad
> A^T\xrightarrow{t'}B^T
> \quad\Longleftrightarrow\quad
> B^T=E^TA^T
> \quad\Longleftrightarrow\quad
> B=AE.
> $$
>
> El intercambio y el escalado de la identidad dan matrices simétricas. En el reemplazo, trasponer cambia de lugar la única entrada añadida fuera de la diagonal. Así, la traspuesta de una matriz elemental es elemental y toda matriz elemental puede obtenerse haciendo una operación por columnas sobre $I_n$. $\blacksquare$


```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - matrices-elementales
---
> [!note] Pregunta
> Si $E$ se obtiene aplicando una operación elemental por columnas a $I_n$, ¿qué producto aplica esa misma operación a $A\in M_{m\times n}(K)$?
===
> [!important] Respuesta
> El producto $AE$. La matriz elemental tiene orden $n$, el número de columnas de $A$.
```

## 📚 Fuentes

### Material base

FCUL, *ALGA 2026/27*, Aula 23, segunda parte, «Subespaços de $K^n$», 09/11/2026.

[^a23-nucleo]: Aula 23, segunda parte, diapositivas 3–4. La primera enuncia la dimensión del núcleo y la segunda pide justificar que los generadores de las variables libres forman una base, cuyo tamaño es mínimo. [Aula 23 (2.ª parte), diap. 3](../course-docs/Aula%2023%20-%20Subespac%CC%A7os%20de%20Kn.pdf#page=3) · [diap. 4](../course-docs/Aula%2023%20-%20Subespac%CC%A7os%20de%20Kn.pdf#page=4).
[^a23-bases]: Misma fuente, diapositivas 7–10: bases por reducción, y diapositiva 14: igualdad de rangos. [Aula 23 (2.ª parte), diap. 7](../course-docs/Aula%2023%20-%20Subespac%CC%A7os%20de%20Kn.pdf#page=7) · [Aula 23 (2.ª parte), diap. 14](../course-docs/Aula%2023%20-%20Subespac%CC%A7os%20de%20Kn.pdf#page=14).

[^a23-tpc-filas]: Aula 23, segunda parte, diapositiva 7. El TPC corresponde al primer punto del lema, sobre las filas no nulas. Las columnas pivote se justifican en las diapositivas 7–8. [Aula 23 (2.ª parte), diap. 7](../course-docs/Aula%2023%20-%20Subespac%CC%A7os%20de%20Kn.pdf#page=7).
[^a23-ejemplo-filas]: Aula 23, segunda parte, diapositiva 11. El ejemplo pide justificar por qué las tres primeras filas originales son dependientes. [Aula 23 (2.ª parte), diap. 11](../course-docs/Aula%2023%20-%20Subespac%CC%A7os%20de%20Kn.pdf#page=11).
[^a23-generadores]: Aula 23, segunda parte, diapositivas 12–13. Dos modos de extraer una base del generado de una lista de vectores. [Aula 23 (2.ª parte), diap. 12](../course-docs/Aula%2023%20-%20Subespac%CC%A7os%20de%20Kn.pdf#page=12).
[^a23-tpc-columnas]: Aula 23, segunda parte, diapositiva 15. La equivalencia entre una operación elemental por columnas y el producto por la derecha se deja como TPC. [Aula 23 (2.ª parte), diap. 15](../course-docs/Aula%2023%20-%20Subespac%CC%A7os%20de%20Kn.pdf#page=15).

[^ejemplo-rectangular]: FCUL, *ALGA 2026/27*, Aula 20, diapositivas 5 y 10: matriz rectangular y reducción del sistema. Aplicación de los criterios de bases del Aula 23, segunda parte, diapositivas 3–4 y 9–10. [Aula 20, diap. 5](../course-docs/Aula%2020%20-%20Sub%20Kn.pdf#page=5) · [Aula 20, diap. 10](../course-docs/Aula%2020%20-%20Sub%20Kn.pdf#page=10) · [Aula 23 (2.ª parte), diap. 10](../course-docs/Aula%2023%20-%20Subespac%CC%A7os%20de%20Kn.pdf#page=10).

### Desarrollo académico del programa

Instituto Superior Técnico, ULisboa, [*Álgebra Linear*](https://fenix.tecnico.ulisboa.pt/downloadFile/563568428979297/ApontamentosInteg.pdf).

[^rango]: Misma fuente, §§3.18–3.23, pp. 43–46: espacios asociados y bases de filas escalonadas. [Margalit y Rabinoff, *Interactive Linear Algebra*, §6.2](https://textbooks.math.gatech.edu/ila/orthogonal-complements.html), igualdad de rangos fila y columna; [§2.7](https://textbooks.math.gatech.edu/ila/dimension.html), recetas de bases. La prueba incluida usa eliminación e invertibilidad de operaciones elementales, y se presenta como desarrollo de ese argumento, no como transcripción de la prueba por complementos ortogonales del §6.2.

[^mit-cuatro-dimensiones]: Gilbert Strang, MIT OpenCourseWare, [*The Four Fundamental Subspaces*, sesión 10](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/62a9db9eeab190694d40afe4734068ca_MIT18_06SCF11_Ses1.10sum.pdf), pp. 1–2: tabla de dimensiones y recuento para la traspuesta.

## 🧑‍🏫 Prompt para tutor conversacional

Actúa como tutor universitario en español. Pregunta una sola cosa cada vez y espera. Pide justificar la igualdad de los rangos fila y columna y distinguir las columnas de la matriz original de las filas de su forma escalonada al calcular bases. Usa los dos ejemplos existentes, en particular la matriz con filas $(1,-2,0,-1)$, $(-3,4,-2,-1)$ y $(-1,0,-2,-3)$: su forma reducida tiene filas $(1,0,2,3)$, $(0,1,1,2)$ y $0$; el núcleo está generado por $(-2,-1,1,0)$ y $(-3,-2,0,1)$. Pide comprobar las bases, sus dimensiones y su espacio coordenado. Ofrece pistas graduadas; no generes ejercicios nuevos.
