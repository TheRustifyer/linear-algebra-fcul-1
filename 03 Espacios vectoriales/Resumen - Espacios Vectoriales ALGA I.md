---
title: Espacios vectoriales — Resumen ALGA I
aliases:
  - Resumen espacios vectoriales
tipo:
  - resumen
  - preparatoria
nivel: universitario-introductorio
capa: curricular
fsrs_goal: Reconoce espacios y subespacios, decide pertenencia e independencia, obtiene bases y coordenadas y calcula dimensiones, sumas e intersecciones fijando el cuerpo de escalares.
tags:
  - universidad/alga
  - algebra-lineal
  - espacios-vectoriales
---

# Espacios vectoriales — Resumen de ALGA I

> [!info] Referencias y alcance
> FCUL · Álgebra Linear e Geometria Analítica · Mário Branco · 2026/2027.
> Síntesis de espacios vectoriales para repasar los [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/ejercicios/00 Índice de ejercicios|ejercicios 59–90]]. Las aulas 17–20 introducen los axiomas, subespacios y sistemas generadores; las referencias generales del final respaldan también bases, dimensión y suma de subespacios.[^aulas][^ist]

Desarrollo completo: [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/01 Espacios vectoriales y axiomas|axiomas]], [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/03 Subespacios y espacio generado|subespacios y espacio generado]] y [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/04 Independencia, bases y coordenadas|bases y dimensión]].

## I. Resumen teórico universitario

### 1. Espacio vectorial (espaço vectorial)

Sea $K$ un [[Matemáticas/Estructuras algebraicas/Cuerpos|cuerpo]], habitualmente $\mathbb R$ o $\mathbb C$. Un [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas|espacio vectorial sobre]] $K$ es un conjunto no vacío $V$ con una suma interna y un producto por escalares:

$$
+:V\times V\to V,\qquad \cdot:K\times V\to V.
$$

El [[Matemáticas/Estructuras algebraicas/Operaciones algebraicas#2. Cerradura y operaciones externas|cierre]] exige que ambas operaciones den vectores de $V$. Los axiomas son los siguientes; $u,v,w\in V$ y $\alpha,\beta\in K$, salvo los cuantificadores explícitos:

| Axioma | Expresión |
|---|---|
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas\|Asociatividad de la suma]] | $(u+v)+w=u+(v+w)$ |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas\|Conmutatividad de la suma]] | $u+v=v+u$ |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas#Unicidad del vector nulo y del opuesto\|Neutro aditivo]] | $\exists 0_V\in V\ \forall u\in V:\ u+0_V=u$ |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas#Unicidad del vector nulo y del opuesto\|Opuesto aditivo]] | $\forall u\ \exists(-u)\in V:\ u+(-u)=0_V$ |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas\|Distributividad sobre vectores]] | $\alpha(u+v)=\alpha u+\alpha v$ |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas\|Distributividad sobre escalares]] | $(\alpha+\beta)u=\alpha u+\beta u$ |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas\|Asociatividad del producto por escalares]] | $\alpha(\beta u)=(\alpha\beta)u$ |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas\|Unidad escalar]] | $1_Ku=u$ |

El producto por escalares es una [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas#La estructura: un grupo, un cuerpo y una ley externa|operación externa]]: recibe un escalar de $K$ y un vector de $V$. No es un producto interno entre dos vectores.

**Comprobación:** verificar el cierre y los [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas|axiomas]], justificando los que se hereden de operaciones conocidas. Un solo contraejemplo basta para refutar un axioma. Si se definen $\oplus$ y $\otimes$, hay que usar esas operaciones: el [[Matemáticas/Estructuras algebraicas/Operaciones algebraicas#Elemento neutro|neutro]] se obtiene de $u\oplus e=u$; no tiene por qué ser el número cero.

### 2. Propiedades deducidas de los axiomas

Para $u,v,w\in V$ y $\alpha,\beta\in K$, estas [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas#Propiedades deducidas de los axiomas|consecuencias de los axiomas]] se justifican así:

- **[[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas#Unicidad del vector nulo y del opuesto|Unicidad del neutro]].** Si $e,e'$ son neutros, $e=e+e'=e'$: en cada igualdad se usa la neutralidad de uno de ellos.

- **[[Matemáticas/Estructuras algebraicas/Operaciones algebraicas#6. Cancelación|Cancelación aditiva]].** De $u+w=v+w$, sumamos $-w$ a ambos lados. Por asociatividad, $(u+w)+(-w)=u+(w-w)=u$; el otro lado se reduce a $v$. Luego $u=v$.

- **[[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas#Unicidad del vector nulo y del opuesto|Unicidad del opuesto]].** Si $u+a=u+b=0_V$, cancelamos $u$ y obtenemos $a=b$; la conmutatividad permite aplicar la cancelación anterior.

- **Multiplicar por el escalar cero:** $0_Ku=0_V$. Por neutralidad y distributividad, $0_Ku+0_V=(0_K+0_K)u=0_Ku+0_Ku$. Cancelando el sumando común $0_Ku$, queda $0_V=0_Ku$.

- **Multiplicar el vector nulo:** $\alpha0_V=0_V$. Análogamente, $\alpha0_V+0_V=\alpha(0_V+0_V)=\alpha0_V+\alpha0_V$. Cancelamos $\alpha0_V$ y queda $0_V=\alpha0_V$.

- **Multiplicar por menos uno:** $(-1)u=-u$. La distributividad da $u+(-1)u=(1_K+(-1_K))u=0_Ku=0_V$. Por la unicidad del opuesto, $(-1)u=-u$.

- **[[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas#Propiedades deducidas de los axiomas|Producto nulo]]:** $\alpha u=0_V\iff\alpha=0_K$ o $u=0_V$. Si $\alpha u=0_V$ y $\alpha\ne0_K$, entonces $u=\alpha^{-1}(\alpha u)=\alpha^{-1}0_V=0_V$. Recíprocamente, cualquiera de las dos condiciones da producto cero por las identidades anteriores.

- **Cancelar un escalar no nulo.** Si $\alpha u=\alpha v$ y $\alpha\ne0_K$, la asociatividad del producto por escalares permite escribir $u=\alpha^{-1}(\alpha u)=\alpha^{-1}(\alpha v)=v$.

- **Cancelar un vector no nulo.** Si $\alpha u=\beta u$ y $u\ne0_V$, la distributividad da $(\alpha-\beta)u=0_V$. Por la propiedad del producto nulo, $\alpha-\beta=0_K$, es decir, $\alpha=\beta$.

### 3. Ejemplos de espacios vectoriales

Con las operaciones usuales de cada conjunto:

| Espacio sobre $K$ | Vectores | Neutro |
|---|---|---|
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas\|Tuplas]] $K^n$ | Tuplas de $n$ escalares | $(0,\ldots,0)$ |
| [[Matemáticas/Álgebra lineal/Matrices\|Matrices]] $M_{m\times n}(K)$ | Matrices de tamaño fijo | Matriz nula |
| [[Matemáticas/Álgebra lineal/Matrices\|Matrices cuadradas]] $M_n(K)$ | Matrices cuadradas de orden $n$ | Matriz nula |
| [[#3. Ejemplos de espacios vectoriales\|Polinomios]] $\mathbb R_n[x]$ sobre $\mathbb R$ | Polinomios de grado a lo sumo $n$, incluido el nulo | Polinomio nulo |
| [[#3. Ejemplos de espacios vectoriales\|Funciones]] $F(\mathbb R)$ sobre $\mathbb R$ | Funciones $f:\mathbb R\to\mathbb R$ | Función idénticamente nula |
| [[#3. Ejemplos de espacios vectoriales\|Sucesiones]] $\mathbb R^{\mathbb N}$ sobre $\mathbb R$ | Sucesiones reales | Sucesión de ceros |

En [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas|funciones y sucesiones]], las operaciones son punto a punto. En polinomios se comparan los coeficientes de cada potencia, completando con ceros; en [[Matemáticas/Álgebra lineal/Matrices|matrices]], las entradas de cada posición.

### 4. Subespacio vectorial (subespaço vectorial)

Un [[Matemáticas/Álgebra lineal/Espacios vectoriales/02 Subespacios vectoriales|subespacio]] $W\subseteq V$ es un espacio vectorial con el mismo cuerpo y las operaciones heredadas de $V$.

**[[Matemáticas/Álgebra lineal/Espacios vectoriales/02 Subespacios vectoriales#El criterio de subespacio|Criterio de subespacio]]:**

$$
\boxed{W\subseteq V,\quad 0_V\in W,\quad \forall u,v\in W,\ \forall\alpha,\beta\in K:\ \alpha u+\beta v\in W.}
$$

Equivalentemente: $W$ es no vacío, cerrado bajo suma y cerrado bajo multiplicación escalar. Si no es vacío y es cerrado bajo combinaciones de dos vectores, el cero se obtiene tomando coeficientes nulos. Los demás axiomas se heredan del espacio ambiente.

#### Ejemplo: un plano por el origen

Sea $W=\{(x,y,z)\in\mathbb R^3:x+z=0\}$. Comprobamos el criterio:

> [!demostracion] Cierre bajo combinaciones lineales
> El vector nulo pertenece a $W$. Para $u=(a,b,c),v=(d,e,f)\in W$ y $\alpha,\beta\in\mathbb R$,
>
> $$
> \begin{aligned}
> a+c&=0,\qquad d+f=0,\\
> (\alpha a+\beta d)+(\alpha c+\beta f)
> &=\alpha(a+c)+\beta(d+f)=0.
> \end{aligned}
> $$
>
> Por tanto, $\alpha u+\beta v\in W$ y $W$ es subespacio.

**Contraejemplos:** $T=\{(x,y)\in\mathbb R^2:x+y=1\}$ no contiene al cero. La [[Matemáticas/Álgebra lineal/Espacios vectoriales/08 Suma, intersección y suma directa|unión de los ejes coordenados]] sí lo contiene, pero no contiene $(1,0)+(0,1)=(1,1)$.

En matrices se comprueba el cierre entrada a entrada. La [[Matemáticas/Álgebra lineal/Conjugada de una matriz|conjugación]] cumple $\overline{\alpha A}=\overline\alpha\,\overline A$: una condición cerrada para escalares reales puede no serlo para complejos. En funciones, las igualdades se exigen para todo argumento. La [[Matemáticas/Álgebra lineal/Espacios vectoriales/09 Aplicaciones lineales|derivación es lineal]] cuando existen las derivadas: $(\alpha f+\beta g)'=\alpha f'+\beta g'$.

### 5. Sistemas homogéneos y subespacios

Para $A\in M_{m\times n}(K)$, el conjunto solución del [[Matemáticas/Álgebra/Sistemas de ecuaciones lineales|sistema homogéneo]] es $S_0=\{x\in K^n:Ax=0\}$. Es el [[Matemáticas/Álgebra lineal/Espacios vectoriales/07 Núcleo, imagen, rango y nulidad|núcleo de]] $A$ y es subespacio de $K^n$: contiene $0$ y

$$
A(\alpha u+\beta v)=\alpha Au+\beta Av=0
$$

si $Au=Av=0$. En cambio, si $b\ne0$, el conjunto solución de $Ax=b$ no es subespacio: no contiene al cero (y puede ser vacío).

Si el sistema no homogéneo es compatible y $x_p$ es una solución particular,

$$
\{x:Ax=b\}=x_p+S_0=\{x_p+z:z\in S_0\}.
$$

> [!demostracion] Particular más solución homogénea
> Para cualquier solución $x$ y cualquier $z\in S_0$,
>
> $$
> \begin{aligned}
> Ax=b&\quad\Longrightarrow\quad A(x-x_p)=b-b=0
> &&\Longrightarrow\quad x-x_p\in S_0,\\
> A(x_p+z)&=Ax_p+Az=b+0=b.
> \end{aligned}
> $$
>
> La primera igualdad incluye toda solución en $x_p+S_0$; la segunda comprueba que todos sus vectores resuelven el sistema.

Otra [[Matemáticas/Álgebra/Sistemas de ecuaciones lineales|solución particular]] describe el mismo conjunto. Conviene distinguir el vector $x_p$, el subespacio $S_0$ y el conjunto trasladado $x_p+S_0$.

### 6. Combinación lineal y espacio generado

Sean $v_1,\ldots,v_k\in V$. Una [[Matemáticas/Álgebra lineal/Espacios vectoriales/03 Combinaciones lineales y espacio generado|combinación lineal]] es un vector $\alpha_1v_1+\cdots+\alpha_kv_k$, con $\alpha_i\in K$.

Su [[Matemáticas/Álgebra lineal/Espacios vectoriales/03 Combinaciones lineales y espacio generado|espacio generado]] (*subespaço gerado*) reúne **todas** las combinaciones:

$$
\boxed{\langle v_1,\ldots,v_k\rangle=\left\{\sum_{i=1}^k\alpha_i v_i:\alpha_1,\ldots,\alpha_k\in K\right\}.}
$$

Es subespacio: contiene al cero y, si $u=\sum a_iv_i$ y $w=\sum b_iv_i$, entonces $\alpha u+\beta w=\sum(\alpha a_i+\beta b_i)v_i$. Es el menor subespacio que contiene a todos los generadores: cualquier subespacio que los contenga contiene sus combinaciones lineales.

Un [[Matemáticas/Álgebra lineal/Espacios vectoriales/03 Combinaciones lineales y espacio generado|sistema generador]] de $W$ satisface $W=\langle v_1,\ldots,v_k\rangle$. Puede tener [[Matemáticas/Álgebra lineal/Espacios vectoriales/03 Combinaciones lineales y espacio generado#Operaciones que no cambian el generado|vectores redundantes]]. La lista de generadores y el conjunto de todas sus combinaciones son objetos distintos.

**[[Matemáticas/Álgebra lineal/Espacios vectoriales/03 Combinaciones lineales y espacio generado#Decidir la pertenencia a un generado|Pertenencia]]:** $w\in\langle v_1,\ldots,v_k\rangle$ si y solo si $\sum\alpha_iv_i=w$ tiene solución. En $K^n$, ponemos los generadores como columnas de $A$ y aplicamos el [[Matemáticas/Álgebra lineal/Teorema de Rouché-Capelli|criterio de compatibilidad]]:

$$
w\in C(A)\iff A\alpha=w\text{ es compatible}\iff r(A)=r([A\mid w]).
$$

Aquí $C(A)$ es el [[#7. Espacios de filas y columnas|espacio generado por las columnas]] y $r(A)$, el [[Matemáticas/Álgebra lineal/Rango de una matriz|rango]].

Para polinomios, igualar coeficientes; para matrices, igualar entradas; para funciones, exigir igualdad para todo argumento. Evaluar funciones en unos pocos puntos puede demostrar incompatibilidad, pero una coincidencia en esos puntos no demuestra por sí sola la identidad funcional.

**[[Matemáticas/Álgebra lineal/Espacios vectoriales/03 Combinaciones lineales y espacio generado#Operaciones que no cambian el generado|Igualdad de generados]]:** probar que cada generador de un lado pertenece al espacio generado por el otro, y recíprocamente. Así se obtienen las dos inclusiones.

**Geometría:** un vector no nulo genera una recta por el origen; dos vectores independientes en $\mathbb R^3$ generan un plano por el origen; dos proporcionales, con alguno no nulo, generan una sola recta. El vector nulo solo genera $\{0\}$.

### 7. Espacios de filas y columnas

Sea $A\in M_{m\times n}(K)$, con filas $l_i$ y columnas $c_j$.

$$
L(A)=\langle l_1,\ldots,l_m\rangle\subseteq K^n,\qquad C(A)=\langle c_1,\ldots,c_n\rangle\subseteq K^m.
$$

Si $R$ es una [[Matemáticas/Álgebra lineal/Forma escalonada|forma escalonada]] obtenida mediante [[Matemáticas/Álgebra lineal/Operaciones elementales por filas|operaciones elementales por filas]], entonces $L(A)=L(R)$: las nuevas filas son combinaciones de las anteriores y las operaciones son reversibles. Sus filas no nulas son [[#9. Independencia y dependencia lineales|independientes]], pues los [[Matemáticas/Álgebra lineal/Forma escalonada|pivotes]] obligan a anular sucesivamente los coeficientes de una combinación nula. Forman una [[#10. Bases y coordenadas|base]] de $L(A)$.[^gatech]

Para una [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Sumas y espacios asociados a una matriz#Bases por reducción|base de]] $C(A)$, se seleccionan **las columnas de la matriz original $A$** correspondientes a las columnas pivote de $R$. Las operaciones por filas preservan las relaciones entre columnas:

$$
Ax=0\iff Rx=0.
$$

Las columnas pivote de $R$ son independientes y generan las demás; esas relaciones se trasladan a las columnas correspondientes de $A$.[^gatech]

> [!important] Las columnas se recuperan de la matriz original
> En general $C(A)\ne C(R)$. Las operaciones de fila conservan las relaciones entre columnas, no necesariamente su espacio generado concreto. Sí conservan $L(A)$.

Ambos espacios tienen [[#11. Dimensión|dimensión]] $r(A)$, el número de pivotes. Tener la misma dimensión no implica ser el mismo subespacio.

### 8. Descripciones paramétricas e implícitas

Una [[Matemáticas/Álgebra lineal/Espacios vectoriales/03 Combinaciones lineales y espacio generado#Las dos descripciones de un subespacio|descripción paramétrica]] expresa $w=\sum\alpha_iv_i$. Una descripción **implícita** da las ecuaciones homogéneas que deben cumplir sus componentes.

**De parámetros a ecuaciones:** formar la [[Matemáticas/Álgebra lineal/Matriz ampliada|matriz ampliada]] $[A\mid w]$ y [[Matemáticas/Álgebra lineal/Eliminación de Gauss|reducir por filas]], manteniendo $w$ simbólico. Donde los coeficientes quedan nulos, el término independiente debe ser cero: son las condiciones de [[Matemáticas/Álgebra lineal/Teorema de Rouché-Capelli|compatibilidad]].

**De ecuaciones a parámetros:** resolver $Ax=0$, expresar las componentes mediante las [[Matemáticas/Álgebra lineal/Forma escalonada reducida|variables libres]] y separar sus coeficientes como combinaciones lineales.

#### Ejemplo: eliminar los parámetros de un plano

$$
\begin{aligned}
W&=\langle(1,0,2),(0,1,-1)\rangle\\
&=\{(s,t,2s-t):s,t\in\mathbb R\}\\
&=\{(x,y,z)\in\mathbb R^3:2x-y-z=0\}.
\end{aligned}
$$

En la segunda línea, $x=s$, $y=t$ y $z=2s-t$; de ahí $2x-y-z=0$. Recíprocamente, esta ecuación da $(x,y,z)=x(1,0,2)+y(0,1,-1)$.

### 9. Independencia y dependencia lineales

El sistema $(v_1,\ldots,v_k)$ es [[Matemáticas/Álgebra lineal/Espacios vectoriales/04 Dependencia e independencia lineal|linealmente independiente (LI)]] si

$$
\boxed{\sum_{i=1}^k\alpha_iv_i=0_V\Longrightarrow\alpha_1=\cdots=\alpha_k=0_K.}
$$

Es [[Matemáticas/Álgebra lineal/Espacios vectoriales/04 Dependencia e independencia lineal#Las dos lecturas y su equivalencia|linealmente dependiente (LD)]] si existe una combinación nula con algún coeficiente no nulo. Para un sistema finito no vacío, esto equivale a que un vector sea combinación de los demás:

$$
\sum_{i=1}^k\alpha_iv_i=0_V,\quad\alpha_j\ne0
\quad\Longrightarrow\quad
v_j=-\sum_{i\ne j}\frac{\alpha_i}{\alpha_j}v_i.
$$

Recíprocamente, pasar los términos de esa representación al mismo lado produce una combinación nula no trivial.

**[[Matemáticas/Álgebra lineal/Espacios vectoriales/04 Dependencia e independencia lineal#Consecuencias inmediatas|Consecuencias]]:** incluir el vector nulo hace dependiente al sistema; un único vector no nulo es independiente; dos vectores son dependientes si uno es múltiplo del otro o alguno es nulo. Con tres o más vectores, comprobar parejas no basta.

En $K^n$, si $A$ contiene los $k$ vectores como columnas,

$$
(v_1,\ldots,v_k)\text{ LI}\iff Ax=0\text{ solo tiene solución nula}\iff r(A)=k.
$$

Si $k=n$, también equivale a $\det(A)\ne0$. Si $k>n$, hay dependencia necesariamente. El [[Matemáticas/Álgebra lineal/Determinantes|determinante]] requiere una matriz cuadrada.

Ejemplo: $(1,0),(0,1),(1,1)$ genera $\mathbb R^2$ pero es dependiente, aunque ninguna pareja de estos vectores sea proporcional.

### 10. Bases y coordenadas

Una [[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión|base]] de $V$ es un sistema de vectores que genera $V$ y es linealmente independiente.

$$
\boxed{B=(v_1,\ldots,v_n)\text{ base de }V\iff V=\langle v_1,\ldots,v_n\rangle\text{ y }B\text{ es LI}.}
$$

Para la base **ordenada** $B=(v_1,\ldots,v_n)$, las [[Matemáticas/Álgebra lineal/Espacios vectoriales/06 Coordenadas y cambio de base#La aplicación de coordenadas|coordenadas]] de $v$ son los coeficientes de su representación:

$$
v=\sum_{i=1}^n\alpha_i v_i,
\qquad
\boxed{[v]_B=(\alpha_1,\ldots,\alpha_n).}
$$

La representación existe porque $B$ genera $V$. Es [[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión#Representación única|única]]: si $\sum\alpha_i v_i=\sum\beta_i v_i$, entonces $\sum(\alpha_i-\beta_i)v_i=0_V$ y la independencia obliga a $\alpha_i=\beta_i$ para cada $i$.

**[[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión#Existencia y construcción de bases|Construir una base]]:** de un sistema generador finito, eliminar vectores que sean combinación de otros hasta obtener independencia, sin cambiar el generado. En $K^n$ sirven los [[#7. Espacios de filas y columnas|métodos de filas y columnas]]. Si se parte de $Ax=0$, se asigna $1$ a una variable libre y $0$ a las otras, por turnos: los vectores obtenidos generan las soluciones y son independientes por sus componentes libres.[^gatech]

#### Ejemplo: coordenadas en una base no canónica

Para $B=((1,1),(1,-1))$ y $u=(4,2)$,

$$
u=3(1,1)+(1,-1)=(4,2),
\qquad [u]_B=(3,1).
$$

Las coordenadas usuales de $u$ son $(4,2)$; los números $(3,1)$ indican cuánto multiplica a cada vector de $B$.

![La base C está formada por (1,1) y (1,-1); el vector v=(3,1) se descompone como dos veces el primer vector más una vez el segundo.](assets/04-bases-y-coordenadas.svg)

*La figura usa la misma pareja ordenada, llamada $C$, para otro vector: $v=(3,1)=2(1,1)+(1,-1)$, de modo que $[v]_C=(2,1)$.* [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/assets/04-bases-y-coordenadas.excalidraw|Dibujo editable]].

### 11. Dimensión

Un espacio es de [[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión#La dimensión está bien definida|dimensión finita]] si admite un sistema generador finito. Todas sus bases tienen el mismo número de elementos: su dimensión. El [[Matemáticas/Álgebra lineal/Espacios vectoriales/02 Subespacios vectoriales#Subespacios triviales y primeros ejemplos|espacio nulo]] tiene base vacía y dimensión cero.[^ist]

**[[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión#El teorema de intercambio de Steinitz|Argumento de intercambio]]:** al incorporar un vector independiente a un sistema generador, se puede sustituir un generador antiguo cuyo coeficiente sea no nulo. Debe existir uno: de lo contrario, el nuevo vector sería combinación de los independientes ya incorporados. Cada sustitución conserva el generado. Así,

$$
\underbrace{k}_{\text{vectores independientes}}
\le\underbrace{n}_{\text{vectores del generador}}.
$$

Aplicado a dos bases $B,B'$, da $|B|\le|B'|$ y $|B'|\le|B|$; por tanto, $|B|=|B'|$.[^ist]

Si $\dim V=n$, todo sistema independiente de $n$ vectores es base, todo sistema generador de $n$ vectores es base y todo subespacio $W\subseteq V$ satisface $\dim W\le\dim V$ (igualdad si y solo si $W=V$). Estas afirmaciones requieren dimensión finita. Una base de $W$ se puede completar a una de $V$ añadiendo vectores fuera del espacio generado hasta alcanzar dimensión $n$.

| Espacio | Base usual | Dimensión sobre el cuerpo indicado |
|---|---|---|
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas\|Tuplas]] $K^n$ | $e_1,\ldots,e_n$ | $n$ sobre $K$ |
| [[Matemáticas/Álgebra lineal/Matrices\|Matrices]] $M_{m\times n}(K)$ | Matrices $E_{ij}$: un $1$ en $(i,j)$ y ceros en las demás posiciones | $mn$ sobre $K$ |
| [[#3. Ejemplos de espacios vectoriales\|Polinomios]] $\mathbb R_n[x]$ | $(1,x,\ldots,x^n)$ | $n+1$ sobre $\mathbb R$ |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/02 Subespacios vectoriales#Subespacios triviales y primeros ejemplos\|Subespacio nulo]] $\{0\}$ | Vacía | $0$ |

**[[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas#El cuerpo de escalares|La dimensión depende del cuerpo]].** Para $e_1=(1,0)$ y $e_2=(0,1)$,

$$
\begin{array}{c|c|c}
\text{Espacio}&\text{Base}&\text{Dimensión}\\\hline
\mathbb C^2\text{ sobre }\mathbb C&(e_1,e_2)&2\\
\mathbb C^2\text{ sobre }\mathbb R&(e_1,ie_1,e_2,ie_2)&4
\end{array}
$$

En efecto, $(a+bi,c+di)=ae_1+b(ie_1)+ce_2+d(ie_2)$, con $a,b,c,d\in\mathbb R$.[^aulas]

Los espacios de todas las funciones y de todas las sucesiones no son de dimensión finita: contienen sistemas independientes de tamaño arbitrario (monomios distintos y sucesiones que valen 1 en una única posición, respectivamente).

### 12. Rango, dimensión y parámetros

El [[Matemáticas/Álgebra lineal/Espacios vectoriales/07 Núcleo, imagen, rango y nulidad#El teorema rango-nulidad|teorema rango-nulidad]] y la [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Sumas y espacios asociados a una matriz#Igualdad de los rangos fila y columna|igualdad de los rangos fila y columna]] dan, para $A\in M_{m\times n}(K)$,

$$
\dim L(A)=\dim C(A)=r(A),\qquad \dim S_0=n-r(A).
$$

Hay $n-r(A)$ [[Matemáticas/Álgebra lineal/Forma escalonada reducida|variables libres]] en $Ax=0$; sus vectores paramétricos forman una base de $S_0$. Si $Ax=b$ es compatible, tiene ese mismo número de parámetros libres. Cuando $b\ne0$, su conjunto solución no es un espacio vectorial.

**Con parámetros:** formar la matriz de generadores y calcular su [[Matemáticas/Álgebra lineal/Rango de una matriz|rango]] según $\lambda$. Separar los valores que anulan un pivote antes de dividir. Si la matriz es cuadrada, $\det(A)\ne0$ garantiza rango máximo; donde $\det(A)=0$, hay que calcular cuánto disminuye.

### 13. Suma e intersección de subespacios

Sean $F,G\subseteq V$ subespacios sobre el mismo cuerpo $K$. Su [[Matemáticas/Álgebra lineal/Espacios vectoriales/08 Suma, intersección y suma directa#La intersección siempre funciona|intersección]] y su [[Matemáticas/Álgebra lineal/Espacios vectoriales/08 Suma, intersección y suma directa#La suma repara el fallo|suma]] son

$$
\begin{aligned}
F\cap G&=\{v\in V:v\in F\text{ y }v\in G\},\\
F+G&=\{f+g:f\in F,\ g\in G\}.
\end{aligned}
$$

Ambos son subespacios. En la intersección, cualquier combinación de vectores comunes sigue perteneciendo a $F$ y a $G$. En la suma, para $f_1,f_2\in F$, $g_1,g_2\in G$ y $\alpha,\beta\in K$,

$$
\alpha(f_1+g_1)+\beta(f_2+g_2)
=\underbrace{(\alpha f_1+\beta f_2)}_{\in F}
+\underbrace{(\alpha g_1+\beta g_2)}_{\in G}.
$$

La suma es el menor subespacio que contiene a $F$ y $G$. Si $F=\langle f_1,\ldots,f_p\rangle$ y $G=\langle g_1,\ldots,g_q\rangle$, entonces $F+G=\langle f_1,\ldots,f_p,g_1,\ldots,g_q\rangle$. Para la intersección, combinar las ecuaciones homogéneas de ambos o resolver $\sum a_if_i=\sum b_jg_j$ y obtener los vectores comunes, eliminando redundancias si hace falta.

La [[Matemáticas/Álgebra lineal/Espacios vectoriales/08 Suma, intersección y suma directa#La fórmula de Grassmann|fórmula de Grassmann]] vale para subespacios de dimensión finita:[^grassmann]

$$
\boxed{\dim(F+G)=\dim F+\dim G-\dim(F\cap G).}
$$

> [!demostracion] Ampliar una base de la intersección
> Sea $H=(h_1,\ldots,h_r)$ una base de $F\cap G$. Se amplía a bases $B_F=(H,f_1,\ldots,f_p)$ y $B_G=(H,g_1,\ldots,g_q)$. Su familia conjunta $(H,f_1,\ldots,f_p,g_1,\ldots,g_q)$ genera $F+G$.
>
> Para probar su independencia, suponemos
>
> $$
> \sum_i a_i h_i+\sum_j b_j f_j+\sum_k c_k g_k=0.
> $$
>
> Entonces $\sum_k c_k g_k=-\sum_i a_i h_i-\sum_j b_j f_j\in F\cap G$. Al escribir este vector en la base $H$, la independencia de $B_G$ exige $c_k=0$ para todo $k$; la de $B_F$ exige después $a_i=b_j=0$ para todos $i,j$. La familia es una base y
>
> $$
> \dim(F+G)=r+p+q=(r+p)+(r+q)-r.
> $$

Ejemplo: en $\mathbb R^3$, los planos $xy$ y $xz$ se cortan en el eje $x$ y suman todo $\mathbb R^3$: $2+2-1=3$.

## II. Síntesis de bolsillo

| Concepto / símbolo | Definición o criterio |
|---|---|
| [[Matemáticas/Estructuras algebraicas/Cuerpos\|Cuerpo]] $K$ | Cuerpo de escalares, habitualmente $\mathbb R$ o $\mathbb C$. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas\|Espacio vectorial]] $V$ | Espacio vectorial: conjunto con suma y producto por escalares que cumplen los axiomas. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas#La estructura: un grupo, un cuerpo y una ley externa\|Operaciones]] $\oplus,\otimes$ | Operaciones definidas expresamente; pueden diferir de las usuales. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas#Unicidad del vector nulo y del opuesto\|Vector nulo]] $0_V$ | Neutro de la suma vectorial: $v+0_V=v$. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas#Unicidad del vector nulo y del opuesto\|Opuesto]] $-v$ | Opuesto aditivo: $v+(-v)=0_V$. |
| [[Matemáticas/Estructuras algebraicas/Cuerpos\|Neutros del cuerpo]] $0_K$, $1_K$ | Neutro aditivo y unidad multiplicativa del cuerpo. |
| [[Matemáticas/Estructuras algebraicas/Operaciones algebraicas#2. Cerradura y operaciones externas\|Cierre]] | La suma y el producto por escalares no salen del conjunto. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas\|Asociatividad]] | $(u+v)+w=u+(v+w)$; $\alpha(\beta u)=(\alpha\beta)u$. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas\|Conmutatividad]] | $u+v=v+u$. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas\|Distributividad]] | $\alpha(u+v)=\alpha u+\alpha v$; $(\alpha+\beta)u=\alpha u+\beta u$. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas\|Unidad escalar]] | $1_Kv=v$. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas#Propiedades deducidas de los axiomas\|Producto nulo]] | $\alpha v=0_V\iff\alpha=0_K$ o $v=0_V$. |
| [[Matemáticas/Estructuras algebraicas/Operaciones algebraicas#6. Cancelación\|Cancelación]] | $u+w=v+w\Rightarrow u=v$; cancelar escalares exige que sean no nulos. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas\|Tuplas]] $K^n$ | Tuplas de $n$ componentes en $K$. |
| [[Matemáticas/Álgebra lineal/Matrices\|Matrices]] $M_n(K)$, $M_{m\times n}(K)$ | Espacios de matrices cuadradas o rectangulares de tamaño fijo. |
| [[#3. Ejemplos de espacios vectoriales\|Polinomios]] $\mathbb R_n[x]$ | Polinomios reales de grado a lo sumo $n$, incluido el nulo. |
| [[#3. Ejemplos de espacios vectoriales\|Funciones]] $F(\mathbb R)$ | Funciones reales definidas en todo $\mathbb R$. |
| [[#3. Ejemplos de espacios vectoriales\|Sucesiones]] $\mathbb R^{\mathbb N}$ | Sucesiones de números reales. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/02 Subespacios vectoriales\|Subconjunto]] $W\subseteq V$ | Inclusión de conjuntos, no garantiza subespacio. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/02 Subespacios vectoriales\|Subespacio]] | Subconjunto con las operaciones y cuerpo heredados que es espacio vectorial. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/02 Subespacios vectoriales#El criterio de subespacio\|Criterio de subespacio]] | Contiene cero y es cerrado bajo suma y producto por escalares. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/02 Subespacios vectoriales#Subespacios triviales y primeros ejemplos\|Subespacio nulo]] | $\{0_V\}$, de dimensión cero. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/03 Combinaciones lineales y espacio generado\|Combinación lineal]] | $\sum_i\alpha_iv_i$ con $\alpha_i\in K$. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/03 Combinaciones lineales y espacio generado\|Espacio generado]] $\langle v_1,\ldots,v_k\rangle$ | Conjunto de todas las combinaciones lineales de esos vectores. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/03 Combinaciones lineales y espacio generado\|Sistema generador]] | Sistema cuyo espacio generado es el espacio considerado. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/03 Combinaciones lineales y espacio generado#Decidir la pertenencia a un generado\|Pertenencia]] $w\in\langle v_i\rangle$ | Existe solución de $A\alpha=w$, con generadores como columnas. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/03 Combinaciones lineales y espacio generado#Operaciones que no cambian el generado\|Igualdad de espacios generados]] | Probar las dos inclusiones verificando los generadores. |
| [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Sumas y espacios asociados a una matriz#Espacio fila\|Espacio fila]] $L(A)$ | Espacio generado por las filas de $A$; vive en $K^n$. |
| [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/05 Sumas y espacios asociados a una matriz#Espacio columna\|Espacio columna]] $C(A)$ | Espacio generado por las columnas de $A$; vive en $K^m$. |
| [[#7. Espacios de filas y columnas\|Base de]] $L(A)$ | Filas no nulas de una forma escalonada por filas. |
| [[#7. Espacios de filas y columnas\|Base de]] $C(A)$ | Columnas de $A$ original correspondientes a los pivotes. |
| [[Matemáticas/Álgebra lineal/Rango de una matriz\|Rango]] $r(A)$ | Rango o característica: número de pivotes, dimensión de $L(A)$ y $C(A)$. |
| [[Matemáticas/Álgebra lineal/Matriz ampliada\|Matriz ampliada]] $[A\mid b]$ | Matriz ampliada; compatibilidad si $r(A)=r([A\mid b])$. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/07 Núcleo, imagen, rango y nulidad\|Soluciones homogéneas]] $S_0$ | Conjunto solución del sistema homogéneo $Ax=0$. |
| [[#5. Sistemas homogéneos y subespacios\|Soluciones del sistema]] $x_p+S_0$ | Solución general de un sistema compatible $Ax=b$. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/03 Combinaciones lineales y espacio generado#Las dos descripciones de un subespacio\|Descripción paramétrica]] | Expresa los vectores como combinaciones de generadores. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/03 Combinaciones lineales y espacio generado#Las dos descripciones de un subespacio\|Descripción implícita]] | Expresa restricciones mediante ecuaciones, homogéneas para subespacios. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/04 Dependencia e independencia lineal\|Independencia lineal (LI)]] | Solo los coeficientes nulos producen el vector nulo. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/04 Dependencia e independencia lineal\|Dependencia lineal (LD)]] | Existe combinación nula no trivial; algún vector es redundante. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/04 Dependencia e independencia lineal#Método matricial de decisión\|Criterio matricial LI]] | $r(A)=k$ para $k$ vectores colocados en las columnas. |
| [[Matemáticas/Álgebra lineal/Determinantes\|Criterio por determinante]] | Los $n$ vectores de $K^n$ colocados como columnas de $A$ son LI si y solo si $\det(A)\ne0$. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión\|Base]] $B$ | Sistema generador y linealmente independiente. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/06 Coordenadas y cambio de base#La aplicación de coordenadas\|Coordenadas]] $[v]_B$ | Coeficientes únicos de $v$ en la base ordenada $B$. |
| [[#11. Dimensión\|Base canónica]] | Vectores coordenados $e_i$, matrices $E_{ij}$ o monomios, según el espacio. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/05 Bases y dimensión#La dimensión está bien definida\|Dimensión]] $\dim V$ | Número de vectores de cualquier base finita de $V$. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/07 Núcleo, imagen, rango y nulidad#El teorema rango-nulidad\|Dimensión del homogéneo]] | $n-r(A)$ si $A$ tiene $n$ columnas. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/08 Suma, intersección y suma directa#La intersección siempre funciona\|Intersección]] $F\cap G$ | Vectores que pertenecen a los dos subespacios. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/08 Suma, intersección y suma directa#La suma repara el fallo\|Suma]] $F+G$ | Todas las sumas $f+g$ con $f\in F$ y $g\in G$. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/08 Suma, intersección y suma directa#La fórmula de Grassmann\|Fórmula de dimensiones]] | $\dim(F+G)=\dim F+\dim G-\dim(F\cap G)$ en dimensión finita. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/08 Suma, intersección y suma directa\|Unión]] $F\cup G$ | Unión de conjuntos; no es necesariamente subespacio. |
| [[Matemáticas/Álgebra lineal/Espacios vectoriales/01 Espacios vectoriales — definición y axiomas#El cuerpo de escalares\|Cuerpo de escalares]] | Debe fijarse antes de comprobar cierre, independencia, base o dimensión. |

## III. Mapa de ejercicios oficiales

| Ejercicios | Qué comprobar o calcular |
|---|---|
| 59 | [[#1. Espacio vectorial (espaço vectorial)\|Axiomas]], operaciones no usuales y sucesiones. |
| 60 | [[#2. Propiedades deducidas de los axiomas\|Cancelación y consecuencias de los axiomas]]. |
| 61–63 | [[#4. Subespacio vectorial (subespaço vectorial)\|Subespacios de tuplas y matrices]]; fijar el cuerpo. |
| 64–65 | Subespacios de [[#3. Ejemplos de espacios vectoriales\|polinomios y funciones]]; condiciones lineales. |
| 66–69 | [[#6. Combinación lineal y espacio generado\|Combinaciones lineales]] y sistemas de coeficientes. |
| 70–71 | [[#6. Combinación lineal y espacio generado\|Pertenencia, igualdad e inclusión de generados]]. |
| 72–73 | Geometría y [[#7. Espacios de filas y columnas\|espacios de filas y columnas]]. |
| 74–75 | [[#12. Rango, dimensión y parámetros\|Pertenencia con parámetros]]. |
| 76–77 | [[#8. Descripciones paramétricas e implícitas\|Ecuaciones implícitas]] e intersecciones. |
| 78–79 | [[#9. Independencia y dependencia lineales\|Independencia]], redundancia y [[#7. Espacios de filas y columnas\|bases por reducción]]. |
| 80–84 | [[#10. Bases y coordenadas\|Bases de subespacios y comprobación de bases]]. |
| 85 | Base de matrices y [[#10. Bases y coordenadas\|coordenadas]]. |
| 86 | [[#6. Combinación lineal y espacio generado\|Espacios generados por funciones]]. |
| 87–88 | [[#11. Dimensión\|Dimensión real y compleja]]; operaciones no usuales. |
| 89 | [[#12. Rango, dimensión y parámetros\|Dimensión según un parámetro]]. |
| 90 | [[#13. Suma e intersección de subespacios\|Bases y dimensiones de suma e intersección]]. |

## IV. Errores frecuentes

- En axiomas, el neutro y el opuesto dependen de las operaciones; no se presuponen.
- En subespacios, comprobar pertenencia al espacio ambiente, cero y cierres; un solo contraejemplo refuta, varios ejemplos positivos no demuestran.
- No confundir un vector, una lista de generadores, una base y un espacio generado.
- Probar igualdad de subespacios con doble inclusión; igual dimensión solo basta si ya existe inclusión y la dimensión es finita.
- Para independencia, la combinación es igual a cero y se estudian todos los coeficientes; para pertenencia, se iguala al vector objetivo.
- No confundir solución particular con solución general ni un sistema homogéneo con uno no homogéneo.
- Al usar pivotes de columnas, recuperar las columnas originales; al usar filas, las filas escalonadas no nulas.
- Para funciones, una igualdad se exige para todo argumento; para polinomios, comparar todos los coeficientes.
- Antes de dividir por un parámetro, distinguir el caso en que es cero.
- Fijar siempre el cuerpo de escalares; no usar determinantes de matrices rectangulares ni fórmulas de dimensión finita sin sus hipótesis.
- Una suma de subespacios no es su unión; una intersección requiere pertenencia simultánea.

## 📚 Fuentes

[^aulas]: Mário Branco, FCUL, *Álgebra Linear e Geometria Analítica*, aulas 17–20, 2026/2027: Aula 17, pp. 2–3 y 20, tuplas, axiomas y funciones; Aula 18, pp. 2–3 y 14, consecuencias de los axiomas e intersección; Aula 19, pp. 2 y 13, sistemas ordenados y elección del cuerpo; Aula 20, pp. 2–3 y 13, generadores y sistemas de coeficientes. El [[Física/Grado/1º/Álgebra Lineal y Geometría Analítica/03 Espacios vectoriales/ejercicios/00 Índice de ejercicios|índice de ejercicios 59–90]] organiza los enunciados correspondientes.
[^ist]: ULisboa, Instituto Superior Técnico, *Álgebra Linear*, [apuntes integrados](https://fenix.tecnico.ulisboa.pt/downloadFile/563568428979297/ApontamentosInteg.pdf), p. 37, definición 3.1; pp. 46–50, bases, coordenadas, intercambio y dimensión. Respaldo de las definiciones y del argumento de invariancia del número de vectores de una base.
[^gatech]: Georgia Institute of Technology, *Interactive Linear Algebra*, [§2.7, «Basis and Dimension»](https://textbooks.math.gatech.edu/ila/dimension.html): bases, dimensión y métodos de cálculo mediante reducción.
[^grassmann]: ULisboa, IST, *Álgebra Linear*, mismos apuntes, p. 239, ejercicio 3.51.21(c): fórmula de dimensiones de la suma, mediante ampliación de una base de la intersección. Se conserva aquí el argumento en forma abreviada.
