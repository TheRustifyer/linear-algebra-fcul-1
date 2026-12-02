---
schema: nabla-phi-note/v1
title: Espacios asociados a una matriz
aliases:
  - Espacios fila y columna
asignatura: Álgebra Lineal y Geometría Analítica
rama:
  - Álgebra lineal
tipo:
  - lección
  - definición
nivel: universitario-introductorio
estado: borrador
capa: curricular
requiere:
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios vectoriales|Subespacios vectoriales]]"
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado|Combinaciones lineales y espacio generado]]"
desbloquea:
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/06 Independencia, bases y coordenadas|Independencia, bases y coordenadas]]"
  - "[[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases y rango de los espacios asociados a una matriz|Bases y rango de los espacios asociados a una matriz]]"
relacionado:
  - "[[Matemáticas/Álgebra lineal/Matrices|Matrices]]"
  - "[[Matemáticas/Álgebra lineal/Espacios vectoriales/07 Núcleo, imagen, rango y nulidad|Núcleo, imagen, rango y nulidad]]"
fsrs_goal: Calcula el núcleo de una matriz rectangular, identifica los generadores de los espacios fila y columna y justifica qué generado conserva cada operación elemental.
tags:
  - matematicas
  - algebra-lineal
  - espacios-vectoriales
  - fcul
  - leccion
---

# Espacios asociados a una matriz

Resolver $Ax=b$ permite averiguar [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Combinación lineal y compatibilidad|qué coeficientes producen el vector]] $b$ al combinar las columnas de $A$. Si tomamos $b=0$, buscamos todas las elecciones de coeficientes para las que la combinación vale cero.

## Del sistema homogéneo a la matriz

Consideremos este [[Matemáticas/Álgebra/Sistemas de ecuaciones lineales#8. Sistemas homogéneos|sistema homogéneo]] sobre $\mathbb R$:[^sistema]

$$
\begin{cases}
x_1-2x_2-x_4=0,\\
-3x_1+4x_2-2x_3-x_4=0,\\
-x_1-2x_3-3x_4=0.
\end{cases}
$$

Al escribir los coeficientes de cada ecuación en el orden $x_1,x_2,x_3,x_4$, obtenemos una fila. Los coeficientes de las incógnitas que no aparecen son cero. Así, la primera fila es $(1,-2,0,-1)$ y la [[Matemáticas/Álgebra lineal/Matriz ampliada#Construcción desde $A\mathbf x=\mathbf b$|matriz de coeficientes]] es

$$
A=\begin{bmatrix}
1&-2&0&-1\\
-3&4&-2&-1\\
-1&0&-2&-3
\end{bmatrix}.
$$

El sistema se escribe $Ax=0_{\mathbb R^3}$, con $x=(x_1,x_2,x_3,x_4)^T$ y tres ceros en el segundo miembro, uno por ecuación. Cuando trabajamos con la [[Matemáticas/Álgebra lineal/Matriz ampliada|matriz ampliada]] $[A\mid 0_{\mathbb R^3}]$, esa última columna permanece nula durante la reducción. Para resolver el homogéneo basta operar sobre $A$.

![Una fila de A tiene cuatro componentes y una columna tiene tres. La figura señala la primera fila y la primera columna.](assets/05-espacios-asociados-matriz.svg)

*La primera fila reúne los coeficientes de una ecuación. La primera columna reúne los coeficientes de $x_1$ en las tres ecuaciones.* [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/assets/05-espacios-asociados-matriz.excalidraw|Dibujo editable]].

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> Si $A$ tiene $m$ filas y $n$ columnas, ¿cuántas componentes tienen la incógnita $x$ y el segundo miembro de $Ax=0$?
===
> [!important] Respuesta
> $x$ tiene $n$ componentes, una por incógnita. El segundo miembro es $0_{K^m}$, con una componente por ecuación.
```

## Núcleo, filas y columnas

### Núcleo o espacio nulo

> [!definicion] Núcleo de una matriz
> Sea $A\in M_{m\times n}(K)$. El **[[Matemáticas/Álgebra lineal/Espacios vectoriales/07 Núcleo, imagen, rango y nulidad|núcleo o espacio nulo]]** $N(A)$ es el conjunto solución del sistema homogéneo cuya matriz de coeficientes es $A$.[^matrices]
>
> $$
> N(A)=\left\{(a_1,\ldots,a_n)\in K^n:
> A\begin{bmatrix}a_1\\a_2\\\vdots\\a_n\end{bmatrix}=0_{K^m}\right\}.
> $$

Si escribimos $x\in K^n$ como columna al multiplicar, la misma definición queda

$$
N(A)=\ker A=\operatorname{Nul}(A)=\{x\in K^n:Ax=0_{K^m}\}.
$$

El cero de la derecha tiene $m$ componentes. Los elementos del núcleo son los propios valores de las **$n$ incógnitas**, por lo que $N(A)$ es un subespacio de $K^n$ sobre $K$.

#### Ejemplo — Resolver el sistema de cuatro incógnitas

Sumamos a $L_2$ tres veces $L_1$, y a $L_3$ una vez $L_1$. Las dos últimas filas coinciden. Al restar $L_2$ de $L_3$ aparece una fila nula:

$$
A\xrightarrow[L_3\gets L_3+L_1]{L_2\gets L_2+3L_1}
\begin{bmatrix}
1&-2&0&-1\\
0&-2&-2&-4\\
0&-2&-2&-4
\end{bmatrix}
\xrightarrow{L_3\gets L_3-L_2}
\begin{bmatrix}
1&-2&0&-1\\
0&-2&-2&-4\\
0&0&0&0
\end{bmatrix}.
$$

Dividimos $L_2$ por $-2$. Con la nueva segunda fila hacemos $L_1\gets L_1+2L_2$ para anular el $-2$ que queda sobre el pivote. El resultado es la [[Matemáticas/Álgebra lineal/Forma escalonada reducida|forma escalonada reducida]] de $A$:

$$
R=\begin{bmatrix}
1&0&2&3\\
0&1&1&2\\
0&0&0&0
\end{bmatrix}.
$$

Como las operaciones por filas son reversibles, $Rx=0$ tiene las mismas soluciones que $Ax=0$. En la forma reducida quedan libres $x_3$ y $x_4$. Tomamos $x_3=\alpha$ y $x_4=\beta$, con $\alpha,\beta\in\mathbb R$. Las dos primeras filas dan $x_1=-2\alpha-3\beta$ y $x_2=-\alpha-2\beta$:

$$
\begin{aligned}
(x_1,x_2,x_3,x_4)
&=(-2\alpha-3\beta,-\alpha-2\beta,\alpha,\beta)\\
&=\alpha(-2,-1,1,0)+\beta(-3,-2,0,1).
\end{aligned}
$$

Las dos primeras componentes se obtienen de las ecuaciones. Las otras dos pueden tomar cualquier valor real. La expresión abarca así todas las soluciones, y el núcleo es

$$
\boxed{N(A)=\langle(-2,-1,1,0),\,(-3,-2,0,1)\rangle\le\mathbb R^4.}
$$

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> ¿Qué soluciones forman el núcleo de una matriz $A$ de tamaño $m\times n$?
===
> [!important] Respuesta
> Las soluciones del sistema homogéneo que tiene a $A$ como matriz de coeficientes. $N(A)=\{x\in K^n:Ax=0_{K^m}\}$ es un subespacio de $K^n$.
```

### El conjunto solución de un sistema homogéneo

#### Propiedad

> [!teorema] Un generador por variable libre
> El conjunto solución de un sistema lineal homogéneo de $n$ incógnitas sobre $K$ es un subespacio de $K^n$ sobre $K$. Si el sistema tiene $p$ [[Matemáticas/Álgebra lineal/Forma escalonada reducida|variables libres]], su **grado de indeterminación** es $p$ y se obtiene una lista de $p$ generadores del conjunto solución.[^sistema]

#### Demostración

> [!demostracion] Demostración
> Sea $A\in M_{m\times n}(K)$ la matriz de coeficientes. El vector $0_{K^n}$ es solución, ya que $A0_{K^n}=0_{K^m}$.
>
> Si $u,v$ son soluciones y $\alpha,\beta\in K$, las [[Matemáticas/Álgebra lineal/Producto matricial|propiedades del producto matricial]] dan
>
> $$
> \begin{aligned}
> A(\alpha u+\beta v)
> &=\alpha Au+\beta Av\\
> &=\alpha 0_{K^m}+\beta 0_{K^m}\\
> &=0_{K^m}.
> \end{aligned}
> $$
>
> Por el [[Matemáticas/Álgebra lineal/Espacios vectoriales/02 Subespacios vectoriales#El criterio de subespacio|criterio de subespacio]], las soluciones forman un subespacio de $K^n$.
>
> Al reducir el sistema, las incógnitas con pivote se escriben como combinaciones lineales de las $p$ variables libres. Si estas toman los valores $t_1,\ldots,t_p$, la solución se puede agrupar así:
>
> $$
> x=t_1w_1+\cdots+t_pw_p,
> $$
>
> donde $w_j$ es la solución que resulta al tomar $t_j=1_K$ y las demás variables libres iguales a $0_K$. Cualquier elección de los parámetros da una solución, de modo que esos $p$ vectores generan todo el conjunto. Si $p=0$, solo queda $0_{K^n}$, que es lo que genera la lista vacía. $\blacksquare$

#### Ejemplos — Reconocer un subespacio por sus ecuaciones

> [!ejemplo] Dos ecuaciones en tres incógnitas y una ecuación en cuatro
> El conjunto $F=\{(x,y,z)\in\mathbb R^3:x+y=0,\ y+2z=0\}$ ya se comprobó [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios vectoriales#Un sistema homogéneo|mediante el criterio de subespacio]]. Aquí basta reconocer que sus dos ecuaciones son lineales y homogéneas. Por tanto, $F\le\mathbb R^3$.
>
> Para $G=\{(x_1,x_2,x_3,x_4)\in\mathbb R^4:3x_1-5x_2+x_3-8x_4=0\}$ basta el mismo argumento. Hay una sola ecuación, pero sus soluciones tienen cuatro componentes. Por tanto, $G\le\mathbb R^4$.[^sistema]

> [!warning] El término independiente importa
> Si $b\ne 0_{K^m}$, el vector $0_{K^n}$ no resuelve $Ax=b$. Aunque el sistema sea compatible, sus soluciones no forman un subespacio de $K^n$.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> ¿Por qué una combinación lineal de soluciones de $Ax=0$ vuelve a resolver el sistema?
===
> [!important] Respuesta
> Si $Au=Av=0$, entonces $A(\alpha u+\beta v)=\alpha Au+\beta Av=0$.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> Si un sistema homogéneo tiene $p$ variables libres, ¿cómo obtienes $p$ generadores de su conjunto solución?
===
> [!important] Respuesta
> Pon cada variable libre a uno y las demás a cero, por turnos. Las $p$ soluciones resultantes generan el conjunto solución. Si no hay variables libres, el núcleo solo contiene al cero.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> Si $Ax=b$ es compatible y $b\ne 0$, ¿por qué sus soluciones no forman un subespacio?
===
> [!important] Respuesta
> Falta el vector nulo: $A0_{K^n}=0_{K^m}\ne b$.
```

### Espacio fila

> [!definicion] Espacio fila
> Sea $A\in M_{m\times n}(K)$ y sean $f_1,\ldots,f_m$ sus filas, leídas como vectores de $K^n$. El **espacio fila** es el [[Matemáticas/Álgebra lineal/Espacios vectoriales/03 Combinaciones lineales y espacio generado|subespacio que generan]] sobre $K$.[^matrices]
>
> $$
> L(A)=\operatorname{Row}(A)=\langle f_1,\ldots,f_m\rangle\le K^n.
> $$
>
> Otra notación para el mismo espacio es $R(A)$.

En el sistema de cuatro incógnitas, cada fila reúne cuatro coeficientes. Las tres filas de la matriz **original** dan directamente

$$
L(A)=\langle(1,-2,0,-1),\,(-3,4,-2,-1),\,(-1,0,-2,-3)\rangle\le\mathbb R^4.
$$

Tanto $L(A)$ como $N(A)$ están en $\mathbb R^4$. El primero reúne combinaciones de las filas de coeficientes. El segundo reúne valores de las incógnitas que satisfacen todas las ecuaciones.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> ¿Qué es el espacio fila de una matriz $m\times n$?
===
> [!important] Respuesta
> El subespacio de $K^n$ generado por sus $m$ filas, cada una leída como un vector de $n$ componentes.
```

Al [[Matemáticas/Álgebra lineal/Transpuesta de una matriz|trasponer]] $A$, sus filas pasan a ser las columnas de $A^T$. Leídas como vectores de $K^n$, son los mismos generadores:

$$
L(A)=C(A^T).
$$

Esta igualdad permite comparar ambos rangos una vez que sepamos [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/07 Bases y rango de los espacios asociados a una matriz#Igualdad de los rangos fila y columna|cómo se calculan las bases de los espacios fila y columna]].[^a23-traspuesta]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - cuatro-subespacios
---
> [!note] Pregunta
> ¿Cómo se relaciona el espacio fila de $A$ con su traspuesta?
===
> [!important] Respuesta
> $\operatorname{Row}(A)=\operatorname{Col}(A^T)\le\mathbb R^n$.
```

### Espacio columna

> [!definicion] Espacio columna
> Sea $A\in M_{m\times n}(K)$ y sean $c_1,\ldots,c_n$ sus columnas, leídas como vectores de $K^m$. El **espacio columna** es el subespacio que generan sobre $K$.[^matrices]
>
> $$
> C(A)=\operatorname{Col}(A)=\langle c_1,\ldots,c_n\rangle\le K^m.
> $$

Si leemos la misma matriz $A$ de arriba abajo, obtenemos cuatro columnas de tres componentes:

$$
C(A)=\langle(1,-3,-1),\,(-2,4,0),\,(0,-2,-2),\,(-1,-1,-3)\rangle\le\mathbb R^3.
$$

Al hacer el [[Matemáticas/Álgebra lineal/Producto matricial#Lectura por columnas y propiedades|producto por una columna]] $x=(x_1,\ldots,x_n)^T$, cada $x_j$ multiplica a la columna $c_j$ de $A$:

$$
Ax=x_1c_1+\cdots+x_nc_n.
$$

Así, $C(A)$ reúne todos los vectores que puede producir el producto $Ax$. Para decidir si una columna dada $b\in K^m$ pertenece a $C(A)$, buscamos los coeficientes que la producen. Son las incógnitas del sistema $Ax=b$.[^pertenencia]

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> ¿Qué es el espacio columna de una matriz $m\times n$?
===
> [!important] Respuesta
> El subespacio de $K^m$ generado por sus $n$ columnas, cada una leída como un vector de $m$ componentes.
```

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> ¿Para qué segundos miembros $b$ es compatible el sistema $Ax=b$?
===
> [!important] Respuesta
> Exactamente para $b\in C(A)$. Resolver el sistema equivale a encontrar coeficientes que produzcan $b$ a partir de las columnas.
```

### Núcleo izquierdo

> [!ampliacion]- Ampliación del MIT · Relaciones entre filas
> Si $A\in M_{m\times n}(K)$, el **núcleo izquierdo** es el núcleo de su [[Matemáticas/Álgebra lineal/Transpuesta de una matriz|traspuesta]]. Sus vectores tienen $m$ componentes, una por fila de $A$.[^mit-nucleo-izquierdo]
>
> $$
> \boxed{N(A^T)=\{y\in K^m:A^Ty=0_{K^n}\}=\{y\in K^m:y^TA=0\}.}
> $$
>
> En la segunda escritura, $y^T$ es una fila que multiplica a $A$ por la izquierda. Si las filas de $A$ son $f_1,\ldots,f_m$, el producto es $y^TA=y_1f_1+\cdots+y_mf_m$. Así, cada vector del núcleo izquierdo da los coeficientes de una relación entre las filas.
>
> En la matriz de cuatro incógnitas, la tercera fila es $2f_1+f_2$. La relación $2f_1+f_2-f_3=0$ da, por ejemplo, el vector $y=(2,1,-1)^T$ del núcleo izquierdo.
>
> ![[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/assets/anki/ALGA — Tarjetas de ampliación#^nucleo-izquierdo]]

## Qué conserva cada operación

### Operaciones elementales y conservación de espacios

Las [[Matemáticas/Álgebra lineal/Operaciones elementales por filas|operaciones elementales por filas]] tienen su versión por columnas: intercambiar dos columnas, multiplicar una por un escalar no nulo o sumarle un múltiplo de otra.

#### Propiedad

> [!teorema] Conservación del espacio fila y del espacio columna
> Sean $A,B\in M_{m\times n}(K)$.[^operaciones]
>
> **Por filas.** Si $B$ se obtiene de $A$ con una sucesión finita de operaciones elementales por filas, entonces
>
> $$
> \boxed{L(A)=L(B)}.
> $$
>
> **Por columnas.** Si la sucesión actúa sobre columnas, entonces
>
> $$
> \boxed{C(A)=C(B)}.
> $$

#### Demostración

> [!demostracion] Demostración
> Para $L(A)$, los generadores son las filas; para $C(A)$, son las columnas. En el caso correspondiente, cada operación matricial es una de las [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Transformaciones que conservan el generado|tres transformaciones de una lista de generadores]]:
>
> $$
> v_i\leftrightarrow v_j,\qquad
> v_i\gets\lambda v_i\ \ (\lambda\ne0_K),\qquad
> v_i\gets v_i+\lambda v_j\ \ (i\ne j).
> $$
>
> En cada caso, los generadores nuevos son combinaciones de los anteriores. La operación inversa permite recuperar los anteriores a partir de los nuevos. Hay inclusión en los dos sentidos, así que el generado se conserva en cada paso y en toda sucesión finita. $\blacksquare$

#### Ejemplo — Una operación sobre cada lista

En ambos cálculos partimos de la misma matriz $D$.[^operaciones-ejemplo]

$$
D=\begin{bmatrix}
-2&-8&1&3\\
1&2&0&-1\\
3&-3&1&3
\end{bmatrix}.
$$

Al aplicar $L_1\gets L_1+7L_2$ cambia solo la primera fila:

$$
D\xrightarrow{L_1\gets L_1+7L_2}
D_f=\begin{bmatrix}
5&6&1&-4\\
1&2&0&-1\\
3&-3&1&3
\end{bmatrix}.
$$

La fila $(5,6,1,-4)$ se obtiene de las originales, y al restarle siete veces la segunda volvemos a $(-2,-8,1,3)$. De ahí $L(D_f)=L(D)$.

Si aplicamos $C_4\gets C_4+C_2$ a $D$, cambia solo la cuarta columna:

$$
D\xrightarrow{C_4\gets C_4+C_2}
D_c=\begin{bmatrix}
-2&-8&1&-5\\
1&2&0&1\\
3&-3&1&0
\end{bmatrix}.
$$

Restar la segunda columna a $(-5,1,0)^T$ devuelve la cuarta original, $(3,-1,3)^T$. De ahí $C(D_c)=C(D)$.

> [!warning] Contraejemplo — el espacio columna puede cambiar al operar por filas
> En la reducción del ejemplo inicial, la última fila de $R$ es nula. Por tanto, todos los vectores de $C(R)$ tienen tercera componente cero. En cambio, la primera columna de $A$, $(1,-3,-1)^T$, pertenece a $C(A)$ y su tercera componente es $-1$. En este caso $C(R)\ne C(A)$.

```anki
deck: Física::Álgebra Lineal::Espacios vectoriales
tags:
  - matematicas
  - algebra-lineal
  - rango
---
> [!note] Pregunta
> ¿Qué espacio generado conserva una operación elemental según actúe por filas o por columnas?
===
> [!important] Respuesta
> Las operaciones por filas conservan $L(A)$ y las operaciones por columnas conservan $C(A)$. Las operaciones por filas pueden cambiar el espacio columna.
```

## Práctica con el boletín

El [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/ejercicios/02 Combinaciones lineales y espacio generado — ejercicios 66–77#Ejercicio 73 · Espacio columna y espacio fila 🤖|ejercicio 73]] pide escribir un mismo subespacio como espacio columna de una matriz y como espacio fila de otra. Después se comprueba la pertenencia de dos vectores a ese subespacio.

> [!resolucion]- La construcción del apartado a)
> Los tres generadores tienen cuatro componentes. Si los ponemos como columnas de $P$, obtenemos una matriz de tamaño $4\times3$. Las filas de $P^T$ son esos mismos generadores, así que ambas lecturas dan el espacio pedido:
>
> $$
> C(P)=\langle(3,0,-2,1),\,(0,-2,1,0),\,(2,-3,0,2)\rangle=L(P^T)\le\mathbb R^4.
> $$

## 📚 Fuentes

[^a23-traspuesta]: FCUL, *ALGA 2026/27*, Aula 23, segunda parte, diapositiva 14: identidad $L(A)=C(A^T)$ usada para comparar los rangos. [Aula 23 (2.ª parte), diap. 14](../course-docs/Aula%2023%20-%20Subespac%CC%A7os%20de%20Kn.pdf#page=14).

[^sistema]: FCUL, *ALGA 2026/27*, Aula 20, «Subespaços de $K^n$», 02/11/2026, diapositivas 5–7: ejemplo del sistema de cuatro incógnitas, proposición sobre el grado de indeterminación y ejemplos $F$ y $G$. La prueba explicita la comprobación de subespacio y la lectura de los parámetros. [Aula 20, diap. 5](../course-docs/Aula%2020%20-%20Sub%20Kn.pdf#page=5).
[^matrices]: Misma fuente, diapositivas 8–10: definiciones, escritura del núcleo por componentes, espacios ambientes y cálculo con la matriz de tres filas y cuatro columnas. Contraste con [Instituto Superior Técnico, *Álgebra Linear*](https://fenix.tecnico.ulisboa.pt/downloadFile/563568428979297/ApontamentosInteg.pdf), §§3.8, 3.13 y 3.18, y con [Margalit y Rabinoff, *Interactive Linear Algebra*, §2.6](https://textbooks.math.gatech.edu/ila/subspaces.html), subespacios, núcleo y espacio columna. [Aula 20, diap. 8](../course-docs/Aula%2020%20-%20Sub%20Kn.pdf#page=8) · [Aula 20, diap. 10](../course-docs/Aula%2020%20-%20Sub%20Kn.pdf#page=10).
[^pertenencia]: FCUL, *ALGA 2026/27*, Aula 20, diapositiva 14: equivalencia entre pertenencia al espacio columna, compatibilidad e igualdad de rangos. El criterio por rangos se demuestra en [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Combinaciones lineales y espacio generado#Combinación lineal y compatibilidad|Combinación lineal y compatibilidad]]. [Aula 20, diap. 14](../course-docs/Aula%2020%20-%20Sub%20Kn.pdf#page=14).
[^operaciones]: Misma fuente, diapositiva 11: invariancia del espacio fila o columna bajo las operaciones correspondientes. La demostración aplica el criterio de igualdad de espacios generados. [Aula 20, diap. 11](../course-docs/Aula%2020%20-%20Sub%20Kn.pdf#page=11).
[^operaciones-ejemplo]: Misma fuente, diapositiva 12. En la matriz resultante de $L_1\gets L_1+7L_2$ aparece $+1$ en la última entrada de la segunda fila. Se conserva $-1$, como en la matriz inicial y en la igualdad de generados de la propia diapositiva: la operación solo cambia la primera fila. [Aula 20, diap. 12](../course-docs/Aula%2020%20-%20Sub%20Kn.pdf#page=12).

[^mit-nucleo-izquierdo]: Gilbert Strang, MIT OpenCourseWare, [*The Four Fundamental Subspaces*, sesión 10](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/62a9db9eeab190694d40afe4734068ca_MIT18_06SCF11_Ses1.10sum.pdf), pp. 1–2: definición de núcleo izquierdo y lectura como relación entre filas. El ejemplo usa la matriz del Aula 20.

## 🧑‍🏫 Prompt para tutor conversacional

Actúa como tutor universitario en español. Pregunta una sola cosa por turno y espera un intento antes de ofrecer pistas. Da por conocidas la reducción por filas y las combinaciones lineales. Usa la matriz de coeficientes $A=\begin{bmatrix}1&-2&0&-1\\-3&4&-2&-1\\-1&0&-2&-3\end{bmatrix}$. Pide distinguir las cuatro incógnitas de los tres términos independientes y escribir $Ax=0_{\mathbb R^3}$ con $x$ como columna. Su solución es $\alpha(-2,-1,1,0)+\beta(-3,-2,0,1)$, con $x_3=\alpha$ y $x_4=\beta$ reales. Haz explicar cómo se obtiene un generador por variable libre. El núcleo y el generado de las filas pertenecen a $\mathbb R^4$; el generado de las columnas pertenece a $\mathbb R^3$ y contiene exactamente los $b$ compatibles con $Ax=b$. Comprueba que sabe distinguir qué generado conserva una operación según actúe por filas o por columnas. Si hace falta otra aplicación, utiliza el ejercicio 73 del boletín. Trabaja con generadores y soluciones, sin exigir bases ni dimensiones ni generar ejercicios nuevos.
