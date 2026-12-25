---
titulo: "El plano complejo y la esfera de Riemann"
curso: "Variable compleja"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El plano complejo y la esfera de Riemann

*Un número complejo es un punto del plano, y sumar y multiplicar tienen una forma geométrica: sumar traslada, multiplicar gira y estira. Este capítulo fija esa geometría y le agrega lo que el curso necesita: las desigualdades triangular y de Cauchy, la topología del plano (discos, abiertos, regiones, conexidad), un punto del infinito que convierte el plano en una esfera, la proyección estereográfica que lleva círculos a círculos y la distancia cordal. Termina con el recurso que recorre todo el curso, el coloreado de dominio: el tono pinta el argumento de f(z) y el brillo su módulo, y con él se ven a simple vista los ceros (*zeros*) y los polos (*poles*). La práctica crea la carpeta de trabajo del curso y programa el coloreado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html.

El material de Matemática está en proceso de curado: puede tener errores.

Una función real se dibuja con una curva: la entrada va en el eje horizontal y la salida en el vertical. Una función de ℂ en ℂ tiene una entrada con dos coordenadas y una salida con dos más, y no cabe en el papel. Todo este curso se apoya en resolver ese problema con la geometría del plano y con un truco visual, el **coloreado de dominio** (*domain coloring*) de la última sección. El álgebra de ℂ (suma, producto, cociente, forma polar y raíces de la unidad) es de [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/10-complejos.html), con la [forma polar y De Moivre](https://aaramirez.github.io/mate-numeros/11-forma-polar.html); aquí se usa y se le agrega geometría. Se supone cálculo en una y varias variables (véanse [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html) y [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/temario.html)).

## ℂ como plano: módulo, argumento y la geometría de las operaciones (el álgebra de ℂ está en Sistemas numéricos)

> **Imagínalo así.** Piensa en un mapa con un origen marcado. Un número complejo es una instrucción de viaje: «avanza 3 al este y 2 al norte». Sumar dos instrucciones es hacerlas una tras otra. Multiplicar es distinto: es un cambio de escala y de orientación, como pasar de un mapa a otro con más zoom y girado. La instrucción «multiplica por $1+i$» dice «gira la mirada 45° a la izquierda y agranda $\sqrt2$ veces».

**Definición 1.1** (el plano complejo). Se identifica $z=x+iy\in\mathbb C$ con el punto $(x,y)\in\mathbb R^2$. El eje horizontal es el **eje real** (*real axis*) y el vertical el **eje imaginario** (*imaginary axis*); $x=\operatorname{Re}z$ e $y=\operatorname{Im}z$. El **conjugado** (*complex conjugate*) es $\bar z=x-iy$, el reflejo de $z$ respecto del eje real. El **módulo** (*modulus*) es $\lvert z\rvert=\sqrt{x^2+y^2}$, la distancia al origen. Si $z\ne0$, un **argumento** (*argument*) es un ángulo $\theta$ con $z=\lvert z\rvert(\cos\theta+i\operatorname{sen}\theta)=\lvert z\rvert e^{i\theta}$. El conjunto $\arg z$ de todos los argumentos tiene la forma $\{\theta_0+2\pi k:k\in\mathbb Z\}$ (**multivaluado**, *multivalued*); el **argumento principal** (*principal argument*) $\operatorname{Arg}z$ es el que está en $(-\pi,\pi]$. El cero no tiene argumento.

*Diagrama: **Módulo, argumento y conjugado.** El punto $z=3+2i$ con su vector desde el origen, las proyecciones sobre los ejes ($\operatorname{Re}z=3$, $\operatorname{Im}z=2$), el módulo $\sqrt{13}\approx3{,}6056$, el ángulo $\theta\approx0{,}5880$ rad y su reflejo $\bar z=3-2i$. A la derecha, las fórmulas (forma cartesiana, módulo, argumento, forma polar, conjugado) y un recuadro que recuerda que el argumento es multivaluado.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#01-diagrama-1))

Con $\lvert z\rvert=\sqrt{z\bar z}$ y $\lvert\bar z\rvert=\lvert z\rvert$, la distancia entre dos puntos es $\lvert z-w\rvert$, y $\mathbb C$ con esa distancia es exactamente $\mathbb R^2$ con la euclidiana. Lo nuevo es el producto, y su geometría cabe en una proposición.

**Proposición 1.2** (el producto gira y estira). Para $z,w\in\mathbb C$: $\lvert zw\rvert=\lvert z\rvert\,\lvert w\rvert$, y si $z,w\ne0$, $\arg(zw)=\arg z+\arg w$ (como conjuntos: sumando un argumento de cada uno se obtiene un argumento del producto). Además, $\lvert z^n\rvert=\lvert z\rvert^n$ y $\arg z^n\ni n\theta$ si $\theta\in\arg z$.

**Demostración · [Proposición 1.2](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#vc01-producto).** Como $\overline{zw}=\bar z\bar w$, $\lvert zw\rvert^2=zw\,\bar z\bar w=(z\bar z)(w\bar w)=\lvert z\rvert^2\lvert w\rvert^2$. Para los argumentos, si $z=re^{ia}$ y $w=se^{ib}$ con $e^{it}=\cos t+i\operatorname{sen}t$, entonces

$$
zw=rs\,\big[(\cos a\cos b-\operatorname{sen}a\operatorname{sen}b)+i(\operatorname{sen}a\cos b+\cos a\operatorname{sen}b)\big]=rs\,\big[\cos(a+b)+i\operatorname{sen}(a+b)\big]\tag{1.1}
$$

por las fórmulas del seno y el coseno de una suma. Las potencias salen por inducción. $\blacksquare$

∎

*Diagrama: **Sumar y multiplicar.** A la izquierda, $z=2+i$ y $w=1+2i$ forman un paralelogramo cuya diagonal es $z+w=3+3i$. A la derecha, $z=1+i$ (módulo $\sqrt2$, ángulo $\pi/4$) y $w=2i$ (módulo 2, ángulo $\pi/2$) dan $zw=-2+2i$, de módulo $2\sqrt2$ y ángulo $3\pi/4=\pi/4+\pi/2$, con los tres arcos dibujados.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#01-diagrama-2))

> **Laboratorio interactivo: Arrastra z y w: el producto gira por la suma de los argumentos y se estira por el producto de los módulos**
>
> Mueve $z$ (azul) y $w$ (verde) en el plano, con el dedo o con los deslizadores. El punto negro es $zw$; los tres arcos miden el argumento de cada uno desde el eje real. La lectura compara $\lvert z\rvert\lvert w\rvert$ con $\lvert zw\rvert$ y $\arg z+\arg w$ con $\arg zw$. Arranca en $z=1+i$, $w=2i$, donde $zw=-2+2i$, $\lvert zw\rvert=2\sqrt2\approx2{,}8284$ y el argumento es $3\pi/4$.
>
> Arrastra z (azul) y w (verde) con el ratón o el dedo, o usa los deslizadores. El punto negro es el producto zw: su ángulo es la suma de los ángulos y su distancia al origen es el producto de las distancias.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#01-lab-1

Dos consecuencias fijan la intuición del curso. Multiplicar por $e^{i\varphi}$ es **girar** un ángulo $\varphi$ alrededor del origen, y multiplicar por un número real positivo $r$ es **estirar** con razón $r$; todo $z\ne0$ es un giro seguido de un estiramiento. Y sumar $c$ es **trasladar** por $c$. Estas tres piezas (traslación, giro, estiramiento) ya generan las transformaciones $z\mapsto az+b$ del [cap. 3](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html).

**Observación 1.3** (La galería). **Las potencias $z^n$, en especial $z^2$** (entran aquí; vuelven en el [cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html), en el [cap. 3](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html), donde se verá que son conformes salvo en 0, y en el [cap. 11](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html), donde cubren el plano dos veces). Por la proposición anterior, $z^n$ multiplica por $n$ los ángulos y eleva a la $n$ los módulos; en particular $z^2$ **dobla los ángulos** en el origen.

Una advertencia que se repetirá en el [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html): $\operatorname{Arg}$ no es continuo. Al cruzar el semieje real negativo pasa de cerca de $\pi$ a cerca de $-\pi$, y en $\operatorname{Arg}(zw)=\operatorname{Arg}z+\operatorname{Arg}w$ puede faltar un $\pm2\pi$: por eso el laboratorio muestra por separado la suma de argumentos y el argumento del producto. NumPy calcula el argumento principal con `numpy.angle` y el módulo con `numpy.abs`, sobre el tipo `complex128` (dos `float64`); el lenguaje C lo hace con `carg` y `cabs` de `<complex.h>`.

## Las desigualdades triangular y de Cauchy

> **Imagínalo así.** Ir de tu casa a la panadería por el camino directo nunca es más largo que pasar antes por la farmacia. Solo es igual si la farmacia está exactamente en el camino. La desigualdad triangular dice eso con números complejos, y la de Cauchy es su versión para muchas coordenadas a la vez.

**Teorema 1.4** (desigualdad triangular). Para $z,w\in\mathbb C$, $\lvert z+w\rvert\le\lvert z\rvert+\lvert w\rvert$. Hay igualdad si y solo si $z\bar w$ es real y $\ge0$, es decir, si uno de los dos es cero o ambos apuntan en el mismo sentido ($w=\lambda z$ con $\lambda\ge0$, o $z=0$). En general, $\big\lvert\lvert z\rvert-\lvert w\rvert\big\rvert\le\lvert z-w\rvert$.

**Demostración · [Teorema 1.4](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#vc01-triangular).** Desarrollando $\lvert z+w\rvert^2=(z+w)(\bar z+\bar w)=\lvert z\rvert^2+z\bar w+\bar zw+\lvert w\rvert^2$, y como $\bar zw=\overline{z\bar w}$, la suma de los dos términos del medio es $2\operatorname{Re}(z\bar w)$:

$$
\lvert z+w\rvert^2=\lvert z\rvert^2+2\operatorname{Re}(z\bar w)+\lvert w\rvert^2 .\tag{1.2}
$$

Para cualquier $u\in\mathbb C$, $\operatorname{Re}u\le\lvert u\rvert$ (la parte real de un vector no pasa de su longitud), con igualdad si y solo si $u$ es real y $\ge0$. Con $u=z\bar w$ y $\lvert z\bar w\rvert=\lvert z\rvert\lvert w\rvert$:

$$
\lvert z+w\rvert^2\le\lvert z\rvert^2+2\lvert z\rvert\lvert w\rvert+\lvert w\rvert^2=(\lvert z\rvert+\lvert w\rvert)^2 ,
$$

y se saca raíz (ambos lados son $\ge0$). La igualdad ocurre exactamente cuando la de $\operatorname{Re}u\le\lvert u\rvert$ es igualdad. Para la inversa: $\lvert z\rvert=\lvert(z-w)+w\rvert\le\lvert z-w\rvert+\lvert w\rvert$ da $\lvert z\rvert-\lvert w\rvert\le\lvert z-w\rvert$, y intercambiando $z$ y $w$ queda la otra cota. $\blacksquare$

∎

Por inducción, $\big\lvert\sum_{k=1}^nz_k\big\rvert\le\sum_{k=1}^n\lvert z_k\rvert$: es la que usarán las series de potencias del [cap. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html) y, con integrales, la estimación $\big\lvert\int_\gamma f\,dz\big\rvert\le\max\lvert f\rvert\cdot L(\gamma)$ del [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html).

> **Laboratorio interactivo: Mueve z y w y mira el triángulo de |z + w| ≤ |z| + |w|, con igualdad solo cuando están alineados**
>
> Mueve $z$ y $w$ (el vector $w$ se traslada a la punta de $z$). El lado directo mide $\lvert z+w\rvert$ y los otros dos suman $\lvert z\rvert+\lvert w\rvert$; las dos barras de abajo comparan ambos caminos y la franja naranja es la holgura. Los botones alinean $w$ con $z$ (holgura 0) o lo ponen en sentido opuesto (la desigualdad inversa). Arranca en $z=3+i$, $w=1+2i$, donde $\lvert z+w\rvert=5\le5{,}398346$.
>
> Arrastra z y w. El camino directo de 0 a z + w nunca es más largo que el desvío por z. Solo son iguales cuando z y w apuntan en el mismo sentido: prueba los botones.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#01-lab-2

*Diagrama: **La desigualdad triangular, con números.** El triángulo de vértices $0$, $z=3+i$ y $z+w=4+3i$ (lados $\sqrt{10}$, $\sqrt5$ y $5$), con las tres líneas de la demostración: el desarrollo de $\lvert z+w\rvert^2$, la cota $\operatorname{Re}(z\bar w)\le\lvert z\bar w\rvert$ ($5\le7{,}07$) y la conclusión $25\le29{,}14$. Abajo, la desigualdad de Cauchy.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#01-diagrama-3))

La otra desigualdad habla de $n$ pares de números. Para $a,b\in\mathbb C^n$ conviene el **producto** $\sum_ka_k\bar b_k$ y las **normas** $\lVert a\rVert^2=\sum_k\lvert a_k\rvert^2$.

**Teorema 1.5** (desigualdad de Cauchy). Para $a_1,\dots,a_n,b_1,\dots,b_n\in\mathbb C$,

$$
\Big\lvert\sum_{k=1}^na_k\bar b_k\Big\rvert^2\le\Big(\sum_{k=1}^n\lvert a_k\rvert^2\Big)\Big(\sum_{k=1}^n\lvert b_k\rvert^2\Big),\tag{1.3}
$$

con igualdad si y solo si los vectores $a$ y $b$ son proporcionales (uno es múltiplo del otro).

**Demostración · [Teorema 1.5](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#vc01-cauchy).** Sean $A=\sum\lvert a_k\rvert^2$, $B=\sum\lvert b_k\rvert^2$ y $S=\sum a_k\bar b_k$. Si $B=0$, todos los $b_k$ son cero y ambos lados valen $0$. Si $B>0$, sea $\lambda=S/B$. Entonces

$$
0\le\sum_k\lvert a_k-\lambda b_k\rvert^2=A-2\operatorname{Re}\big(\bar\lambda S\big)+\lvert\lambda\rvert^2B=A-\frac{2\lvert S\rvert^2}{B}+\frac{\lvert S\rvert^2}{B}=A-\frac{\lvert S\rvert^2}{B},
$$

que es $\lvert S\rvert^2\le AB$. La igualdad vale si y solo si todos los $a_k-\lambda b_k$ son cero, es decir, $a=\lambda b$. Si $B=0$ y hay igualdad, $b=0$ es múltiplo de $a$. $\blacksquare$

∎

Con $b_k=1$ queda $\lvert\sum z_k\rvert^2\le n\sum\lvert z_k\rvert^2$ (el ejercicio 8). La misma desigualdad, con integrales o sumas infinitas, es la de Cauchy-Schwarz de los espacios de Hilbert ([Análisis funcional, cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html)), y la triangular es el primer axioma de toda **norma** (*norm*) ([cap. 1 de Análisis funcional](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html)): el módulo es la norma de $\mathbb C$.

## Topología del plano complejo: discos, abiertos, regiones y conexidad

> **Imagínalo así.** Un punto del interior de una isla tiene tierra firme en todas las direcciones; uno de la orilla tiene mar cerca. Y la isla es «de una pieza» si se puede caminar de cualquier punto a cualquier otro sin mojarse. Casi todo lo que sigue pone esas ideas en matemática: disco (¿hay tierra alrededor?), abierto y cerrado (¿cuenta la orilla?) y conexo (¿una pieza o varias?).

Las ideas de espacio métrico de [Topología](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html) valen en $\mathbb C$ con la distancia $\lvert z-w\rvert$. Se escriben aquí en el lenguaje del curso.

**Definición 1.6** (discos, abiertos y cerrados). El **disco abierto** (*open disk*) de centro $a$ y radio $r>0$ es $D(a,r)=\{z:\lvert z-a\rvert<r\}$; el **disco cerrado** es $\overline D(a,r)=\{z:\lvert z-a\rvert\le r\}$ y $\mathbb D=D(0,1)$. Un conjunto $U\subset\mathbb C$ es **abierto** (*open*) si cada punto $a\in U$ tiene un disco $D(a,r)\subset U$; es **cerrado** (*closed*) si su complemento es abierto. La **frontera** $\partial U$ son los puntos cuyo disco, por pequeño que sea, toca a $U$ y a su complemento. $U$ es **acotado** (*bounded*) si $U\subset D(0,R)$ para algún $R$.

**Proposición 1.7** (el disco abierto es abierto). $D(a,r)$ es abierto, $\overline D(a,r)$ es cerrado, y la frontera de ambos es la circunferencia $\lvert z-a\rvert=r$.

**Demostración · [Proposición 1.7](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#vc01-disco-abierto).** Si $\lvert z_0-a\rvert<r$, sea $\rho=r-\lvert z_0-a\rvert>0$. Si $\lvert z-z_0\rvert<\rho$, la desigualdad triangular da $\lvert z-a\rvert\le\lvert z-z_0\rvert+\lvert z_0-a\rvert<\rho+\lvert z_0-a\rvert=r$: $D(z_0,\rho)\subset D(a,r)$. Para el cerrado, si $\lvert z_0-a\rvert>r$ el mismo argumento con $\rho=\lvert z_0-a\rvert-r$ y la triangular inversa da $D(z_0,\rho)\cap\overline D(a,r)=\emptyset$. En un punto con $\lvert z_0-a\rvert=r$, todo disco $D(z_0,\epsilon)$ contiene puntos dentro (acercándose hacia $a$) y fuera (alejándose). $\blacksquare$

∎

Un punto $a$ es **límite** de una sucesión $(z_n)$ si $\lvert z_n-a\rvert\to0$. Como $\lvert\operatorname{Re}z\rvert,\lvert\operatorname{Im}z\rvert\le\lvert z\rvert\le\lvert\operatorname{Re}z\rvert+\lvert\operatorname{Im}z\rvert$, una sucesión compleja converge (o es de Cauchy) si y solo si lo hacen sus partes real e imaginaria: **$\mathbb C$ es completo** (*complete*) porque $\mathbb R$ lo es ([Topología, cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html)), y un conjunto es cerrado si y solo si contiene los límites de sus sucesiones. Un subconjunto de $\mathbb C$ es **compacto** (*compact*) si y solo si es cerrado y acotado (Heine-Borel, [Topología, cap. 3](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html), porque $\mathbb C=\mathbb R^2$).

Falta la idea de «una sola pieza».

**Definición 1.8** (conexo, región). Un abierto $U$ es **conexo** (*connected*) si no se puede escribir como unión de dos abiertos disjuntos no vacíos. Una **región** (*region* o *domain*) es un abierto conexo no vacío. Una **poligonal** (*polygonal path*) en $U$ es una cadena finita de segmentos, cada uno dentro de $U$, que une dos puntos.

La definición es abstracta, pero en un abierto equivale a algo que se ve: poder ir de un punto a otro sin salir.

**Teorema 1.9** (conexo equivale a unido por poligonales). Un abierto $U\ne\emptyset$ es conexo si y solo si cualquier par de puntos de $U$ se une por una poligonal contenida en $U$.

**Demostración · [Teorema 1.9](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#vc01-conexo-poligonal).** (⇐) Supongamos $U=A\cup B$ con $A,B$ abiertos disjuntos no vacíos, y sean $p\in A$, $q\in B$ unidos por una poligonal en $U$, parametrizada por una $\gamma:[0,1]\to U$ continua con $\gamma(0)=p$ y $\gamma(1)=q$. Sea $t^*=\sup\{t:\gamma([0,t])\subset A\}$. Si $\gamma(t^*)\in A$, por ser $A$ abierto y $\gamma$ continua, $\gamma$ sigue en $A$ un poco más allá de $t^*$, lo que contradice el supremo, salvo que $t^*=1$, y entonces $q\in A$, absurdo. Si $\gamma(t^*)\in B$, por ser $B$ abierto, $\gamma(t)\in B$ para $t$ cerca de $t^*$; pero hay $t<t^*$ arbitrariamente cerca con $\gamma(t)\in A$ (si $t^*=0$, $\gamma(0)=p\in A$), y $A\cap B=\emptyset$: absurdo. Como $U=A\cup B$, no hay otra posibilidad.

(⇒) Fijamos $a\in U$ y sea $A$ el conjunto de puntos de $U$ que se unen con $a$ por una poligonal en $U$. $A$ es abierto: si $p\in A$, un disco $D(p,r)\subset U$ se une a $p$ por segmentos, luego está en $A$. $U\setminus A$ también es abierto: si $p\in U\setminus A$ y $D(p,r)\subset U$ contuviera un punto de $A$, uniendo ese punto con $p$ por un segmento del disco $p$ estaría en $A$. Como $a\in A$, $A\ne\emptyset$, y por la conexidad $U\setminus A=\emptyset$: $A=U$. $\blacksquare$

∎

*Diagrama: **Cuatro ideas de topología.** Cuatro tarjetas: el disco abierto $D(a,r)$ (con su borde punteado, que no le pertenece); un abierto, con un disquito dentro del conjunto alrededor de un punto interior y un punto del borde al que todo disco se le sale; un conexo, con una poligonal que une $p$ y $q$ sin salir; y dos discos disjuntos, abierto pero no conexo. Una franja resume: región = abierto + conexo.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#01-diagrama-4))

Ejemplos: el semiplano $\{\operatorname{Re}z>0\}$, el anillo $\{1<\lvert z\rvert<2\}$ y $\mathbb C\setminus\{0\}$ son regiones; $\overline D(0,1)$ no es abierto, y $D(0,1)\cup D(3,1)$ es abierto pero no conexo. En un abierto cada punto tiene su disco, y eso permitirá derivar en el [cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html): se puede acercar al punto por todas las direcciones. Para conexidad en general véase [Topología, cap. 7](https://aaramirez.github.io/mate-topologia/07-conexidad.html).

## El punto del infinito y la proyección estereográfica

> **Imagínalo así.** Un mapa plano del mundo no muestra el polo norte como un punto: lo estira en toda una línea. En el globo, el polo es un lugar más. El plano complejo tiene «infinitos» en todas las direcciones, pero al envolverlo en una esfera todos se juntan en un único punto, el polo norte.

Una sucesión $z_n$ «se va al infinito» si $\lvert z_n\rvert\to\infty$, sin importar en qué dirección. Eso sugiere un solo punto $\infty$ cuyos **entornos** (*neighborhoods*) sean las regiones $\{\lvert z\rvert>R\}$.

**Definición 1.10** (el plano ampliado). El **plano complejo ampliado** (*extended complex plane*) es $\hat{\mathbb C}=\mathbb C\cup\{\infty\}$. Un entorno de $\infty$ es un conjunto que contiene a algún $\{\lvert z\rvert>R\}\cup\{\infty\}$; así, $z_n\to\infty$ si y solo si $\lvert z_n\rvert\to\infty$. Se conviene que $a/0=\infty$ para $a\ne0$, $a/\infty=0$ y $a+\infty=\infty$ para todo $a\in\mathbb C$, y $a\cdot\infty=\infty$ para $a\ne0$. Quedan **sin definir** $\infty-\infty$, $0\cdot\infty$, $0/0$ y $\infty/\infty$.

Para ver $\hat{\mathbb C}$ como una superficie se usa la esfera unitaria $S^2=\{(X,Y,Z)\in\mathbb R^3:X^2+Y^2+Z^2=1\}$ y su **polo norte** (*north pole*) $N=(0,0,1)$. La recta que sale de $N$ y pasa por un punto $P\ne N$ de la esfera corta el plano $Z=0$ (identificado con $\mathbb C$) en un único punto $z$: es la **proyección estereográfica** (*stereographic projection*).

**Proposición 1.11** (las fórmulas de la proyección estereográfica). La proyección $\sigma:S^2\setminus\{N\}\to\mathbb C$, $\sigma(X,Y,Z)=\dfrac{X+iY}{1-Z}$, es una biyección, con inversa

$$
\pi(z)=\Big(\frac{2x}{\lvert z\rvert^2+1},\ \frac{2y}{\lvert z\rvert^2+1},\ \frac{\lvert z\rvert^2-1}{\lvert z\rvert^2+1}\Big),\qquad z=x+iy.\tag{1.4}
$$

Si se define $\sigma(N)=\infty$, $\sigma$ es una biyección $S^2\to\hat{\mathbb C}$.

**Demostración · [Proposición 1.11](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#vc01-estereografica).** La recta por $N$ y $(x,y,0)$ es $t\mapsto(tx,ty,1-t)$. Está sobre la esfera si $t^2\lvert z\rvert^2+(1-t)^2=1$, es decir $t\big(t(\lvert z\rvert^2+1)-2\big)=0$. La solución $t=0$ es $N$ y la otra, $t=2/(\lvert z\rvert^2+1)$, da el punto $\pi(z)=(tx,ty,1-t)$ de [(1.4)](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#eq:vc01-inversa), cuya tercera coordenada es $1-\frac{2}{\lvert z\rvert^2+1}=\frac{\lvert z\rvert^2-1}{\lvert z\rvert^2+1}$. Así a cada $z$ le toca exactamente un punto $\ne N$. Recíprocamente, de $P=(X,Y,Z)=(tx,ty,1-t)$ se despeja $t=1-Z$ y $x+iy=(X+iY)/(1-Z)$, que es $\sigma$; como $Z<1$ en $S^2\setminus\{N\}$ la fórmula está bien definida. Ambas composiciones son la identidad por construcción. $\blacksquare$

∎

Casos que se calculan a mano: $\pi(0)=(0,0,-1)=S$ (el **polo sur**), $\pi(1)=(1,0,0)$, $\pi(i)=(0,1,0)$, y toda $z$ con $\lvert z\rvert=1$ cae en el **ecuador** ($Z=0$); los $z$ con $\lvert z\rvert<1$ van al hemisferio sur y los de $\lvert z\rvert>1$ al norte. Para $z=3+4i$, $\lvert z\rvert^2=25$ y $\pi(z)=(6,8,24)/26=(0{,}230769;\ 0{,}307692;\ 0{,}923077)$, muy cerca del polo norte. Si $z_n\to\infty$, la tercera coordenada tiende a $1$ y $\pi(z_n)\to N$; la topología de $\hat{\mathbb C}$ es la que hace de $\pi$ un **homeomorfismo** (*homeomorphism*) con la esfera, y por eso $\hat{\mathbb C}$ es **compacto**: es la compactificación por un punto de $\mathbb C$ ([Topología, cap. 8](https://aaramirez.github.io/mate-topologia/08-compacidad.html)). Se la llama **esfera de Riemann** (*Riemann sphere*).

*Diagrama: **La proyección, vista de perfil.** Un corte por el plano que contiene el eje real y el eje vertical: la circunferencia unitaria es la esfera, el eje horizontal es $\mathbb C$ y $N$ está arriba. La recta de $N$ a $z=3$ corta la esfera en $(0{,}6;\ 0{,}8)$; la de $N$ a $z=\tfrac12$, en $(0{,}8;\ -0{,}6)$. El punto $z=1$ queda fijo en el ecuador y $z=0$ va al polo sur. A la derecha, las fórmulas directa e inversa y el ejemplo $3+4i$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#01-diagrama-5))

> **Laboratorio interactivo: Mueve un punto en el plano y mira su imagen en la esfera de Riemann; aléjalo y mira acercarse al polo norte**
>
> Arrastra $z$ en el plano o usa el deslizador de distancia, que llega hasta $\lvert z\rvert=1000$ en escala logarítmica. En la esfera, la recta desde $N$ hasta $z$ corta la superficie en $P$. Gira la esfera con el tercer deslizador (los puntos del lado oculto se dibujan huecos); los botones multiplican o dividen $\lvert z\rvert$ por 10. La lectura da las tres coordenadas de $P$ y su distancia a $N$. Arranca en $z=3+4i$, donde $P=(0{,}230769;\ 0{,}307692;\ 0{,}923077)$.
>
> Arrastra z en el plano (izquierda) o usa los deslizadores (el de distancia llega hasta |z| = 1000). A la derecha, la recta desde el polo norte N hasta z corta la esfera en P, la imagen de z. Los puntos del lado oculto se dibujan huecos.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#01-lab-3

En el plano hay circunferencias y rectas, que se comportan distinto; en la esfera, todas son círculos. Una **circunferencia generalizada** (*generalized circle*) de $\hat{\mathbb C}$ es una circunferencia de $\mathbb C$ o una recta a la que se agrega $\infty$.

**Teorema 1.12** (la proyección lleva círculos a círculos). $\pi$ lleva las circunferencias generalizadas de $\hat{\mathbb C}$ exactamente en los círculos de $S^2$ (las intersecciones de $S^2$ con planos). Las que son rectas (con $\infty$) van a los círculos que pasan por $N$.

**Demostración · [Teorema 1.12](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#vc01-circulos).** Un círculo de $S^2$ es el conjunto de puntos de la esfera con $aX+bY+cZ=d$, donde $(a,b,c)\ne0$ y $\lvert d\rvert<\sqrt{a^2+b^2+c^2}$ (el plano corta la esfera). Sustituyendo $(X,Y,Z)=\pi(z)$ y multiplicando por $\lvert z\rvert^2+1$:

$$
2ax+2by+c(\lvert z\rvert^2-1)=d(\lvert z\rvert^2+1)\iff(c-d)(x^2+y^2)+2ax+2by-(c+d)=0 .\tag{1.5}
$$

Si $c\ne d$, dividiendo por $c-d$ se completan cuadrados: es la circunferencia de centro $\big(-\tfrac a{c-d},-\tfrac b{c-d}\big)$ y radio al cuadrado $\dfrac{a^2+b^2+c^2-d^2}{(c-d)^2}>0$. Si $c=d$ (el plano pasa por $N=(0,0,1)$, porque $aX+bY+cZ=c$ se cumple en $N$) la ecuación es $ax+by=c$, con $(a,b)\ne0$ (si $a=b=0$ sería $c=d$ y $\lvert d\rvert<\lvert c\rvert$, absurdo): una recta. Al revés, una circunferencia o recta es $A(x^2+y^2)+Bx+Cy+D=0$ con $B^2+C^2>4AD$; tomando $a=B/2$, $b=C/2$, $c=(A-D)/2$, $d=-(A+D)/2$ se obtiene [(1.5)](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#eq:vc01-plano-circulo) y $a^2+b^2+c^2-d^2=(B^2+C^2-4AD)/4>0$, así que ese plano corta la esfera. $\blacksquare$

∎

*Diagrama: **Círculos del plano, círculos de la esfera.** A la izquierda, el plano con las circunferencias $\lvert z\rvert=\tfrac12,1,2,4$ (azul) y ocho rayos desde el origen (naranja). A la derecha, la esfera vista desde arriba del ecuador: las circunferencias son los paralelos (el de radio 1 es el ecuador, los menores están al sur, los mayores al norte) y los rayos son meridianos que unen el polo sur ($0$) con el norte ($\infty$).* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#01-diagrama-6))

La proyección también conserva los ángulos entre curvas (es **conforme**, *conformal*), hecho que se demuestra en el [cap. 3](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-pi-conforme) y que explica por qué los paralelos y los meridianos de la figura se cortan en ángulo recto.

## La esfera de Riemann y la distancia cordal

> **Imagínalo así.** Entre dos ciudades se mide el trayecto por la superficie o la línea recta que atraviesa la Tierra, la cuerda. La distancia cordal es la cuerda. En $\hat{\mathbb C}$ la cuerda de dos puntos muy lejanos del plano es chica: los dos quedan pegados cerca del polo norte.

**Definición 1.13** (distancia cordal). La **distancia cordal** (*chordal distance*) entre $z,w\in\hat{\mathbb C}$ es la distancia euclidiana en $\mathbb R^3$ entre sus imágenes: $d(z,w)=\lVert\pi(z)-\pi(w)\rVert$, con $\pi(\infty)=N$.

**Teorema 1.14** (fórmula de la distancia cordal). Para $z,w\in\mathbb C$,

$$
d(z,w)=\frac{2\lvert z-w\rvert}{\sqrt{(1+\lvert z\rvert^2)(1+\lvert w\rvert^2)}},\qquad d(z,\infty)=\frac2{\sqrt{1+\lvert z\rvert^2}} .\tag{1.6}
$$

Es una métrica en $\hat{\mathbb C}$, con $d\le2$, y $z_n\to z$ en $d$ si y solo si $z_n\to z$ en el sentido de $\hat{\mathbb C}$ (incluido el caso $z=\infty$).

**Demostración · [Teorema 1.14](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#vc01-formula-cordal).** Como $\pi(z),\pi(w)$ son unitarios, $\lVert\pi(z)-\pi(w)\rVert^2=2-2\,\pi(z)\cdot\pi(w)$. Con $\rho=\lvert z\rvert^2$, $\tau=\lvert w\rvert^2$ y $x x'+yy'=\operatorname{Re}(z\bar w)$,

$$
\pi(z)\cdot\pi(w)=\frac{4\operatorname{Re}(z\bar w)+(\rho-1)(\tau-1)}{(\rho+1)(\tau+1)},
$$

y usando $(\rho+1)(\tau+1)-(\rho-1)(\tau-1)=2\rho+2\tau$,

$$
2-2\,\pi(z)\cdot\pi(w)=\frac{2(2\rho+2\tau)-8\operatorname{Re}(z\bar w)}{(\rho+1)(\tau+1)}=\frac{4\big(\lvert z\rvert^2+\lvert w\rvert^2-2\operatorname{Re}(z\bar w)\big)}{(\rho+1)(\tau+1)}=\frac{4\lvert z-w\rvert^2}{(\rho+1)(\tau+1)} .
$$

Sacando raíz sale la primera fórmula; $d(z,\infty)$ es el límite $w\to\infty$ (con $\lvert w\rvert\to\infty$ el cociente $2\lvert z-w\rvert/\sqrt{1+\lvert w\rvert^2}\to2$, y queda $2/\sqrt{1+\lvert z\rvert^2}$), o la cuenta directa $\lVert\pi(z)-N\rVert^2=2-2Z=4/(\lvert z\rvert^2+1)$. Es una métrica porque es la distancia de $\mathbb R^3$ restringida al subconjunto $S^2$ y $\pi$ es inyectiva; vale $\le2$ por ser el diámetro de la esfera. La equivalencia de convergencias es que $\pi$ es un homeomorfismo y la distancia euclidiana de $S^2$ define su topología. $\blacksquare$

∎

Los valores muestran el contraste. Cerca del origen ambas distancias se parecen ($d\approx2\lvert z-w\rvert$), y lejos del origen se separan:

| Puntos | Distancia en el plano $\lvert z-w\rvert$ | Distancia cordal $d(z,w)$ |
|---|---|---|
| $3+4i$ y $-3+4i$ | 6 | 0,461538 |
| $10$ y $-10$ | 20 | 0,396040 |
| $100$ y $100i$ | 141,421356 | 0,028281 |
| $\tfrac12$ y $-\tfrac12$ | 1 | 1,6 |

> **Laboratorio interactivo: Mueve dos puntos lejanos y compara su distancia en el plano con la distancia cordal en la esfera de Riemann**
>
> Arrastra $z$ y $w$ en el plano, o usa los deslizadores (en escala logarítmica, hasta $\lvert z\rvert=1000$) para llevarlos muy lejos. En la esfera aparece la cuerda que los une. La lectura da $\lvert z-w\rvert$, $d(z,w)$ y las distancias al infinito; los botones cargan las cuatro parejas de la tabla. Arranca en $z=3+4i$, $w=-3+4i$, donde la distancia en el plano es $6$ y la cordal $0{,}461538$.
>
> Arrastra z (azul) y w (verde) en el plano, o usa los deslizadores para llevarlos muy lejos del origen: las barras de escala logarítmica llegan hasta |z| = 1000. En el plano miden lo que mide el segmento; en la esfera, lo que mide la cuerda, que nunca pasa de 2.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#01-lab-4

*Diagrama: **Plano contra esfera.** Cuatro filas, una por pareja de puntos de la tabla, con dos barras: la distancia en el plano (azul, que llega a 141,4) y la cordal (naranja, que nunca pasa de 2). Abajo, las fórmulas de $d(z,w)$ y $d(z,\infty)$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#01-diagrama-7))

La inversión $z\mapsto1/z$, que aparece una y otra vez en el curso, es una **isometría** (*isometry*) de la esfera.

**Proposición 1.15** (1/z es un giro de la esfera). Para $z\ne0,\infty$, $\pi(1/z)=(X,-Y,-Z)$ si $\pi(z)=(X,Y,Z)$: $z\mapsto1/z$ es el giro de media vuelta alrededor del eje que pasa por $\pm1$, y conserva la distancia cordal.

**Demostración · [Proposición 1.15](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#vc01-inversion).** $1/z=\bar z/\lvert z\rvert^2$ tiene módulo al cuadrado $1/\lvert z\rvert^2$ y partes $x/\lvert z\rvert^2$, $-y/\lvert z\rvert^2$. Con $\rho=\lvert z\rvert^2$, $\pi(1/z)=\dfrac{(2x/\rho,\,-2y/\rho,\,1/\rho-1)}{1/\rho+1}=\dfrac{(2x,\,-2y,\,1-\rho)}{1+\rho}=(X,-Y,-Z)$. Un giro conserva distancias. Además lleva $0=\pi^{-1}(S)$ a $\infty=\pi^{-1}(N)$, de modo que $1/0=\infty$ y $1/\infty=0$ son consistentes con la convención de $\hat{\mathbb C}$. $\blacksquare$

∎

> **En la práctica.** **La esfera de Riemann vive en la física y en los mapas.** El estado de un cúbit (un sistema cuántico de dos niveles) es un punto de la esfera de Bloch (*Bloch sphere*), que es la esfera de Riemann: el cociente $\alpha/\beta$ de las dos amplitudes complejas es el número $z$ que la proyección manda a la esfera. En cartografía, la proyección estereográfica polar es la de los mapas de regiones polares y conserva los ángulos. En el código, `numpy.abs` y `numpy.angle` dan módulo y argumento; con la fórmula [(1.6)](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#eq:vc01-cordal) la distancia cordal se calcula sin pasar por la esfera (el caso $\infty$ se trata aparte).

## El coloreado de dominio: cómo se ve una función de ℂ en ℂ

> **Imagínalo así.** Un mapa de calor pinta cada punto según un número. Una función compleja entrega dos números por punto, así que el mapa tiene dos canales: la **dirección** del valor se pinta con el color, como los rumbos de una brújula en una rueda de colores, y su **tamaño** con la luz, como las curvas de nivel de un mapa topográfico. Quien aprende a leerlo ve de un vistazo dónde la función se anula, dónde explota y cómo gira.

**Definición 1.16** (coloreado de dominio). El **coloreado de dominio** de $f$ pinta cada punto $z$ del dominio con un color HSV (*hue, saturation, value*: tono, saturación, brillo, que luego se pasa a **RGB**, *red, green, blue*: rojo, verde, azul) que depende de $w=f(z)$: - **tono** = argumento de $w$: rojo si $\arg w=0$ y, al girar en sentido antihorario, amarillo ($\pi/3$), verde ($2\pi/3$), cian ($\pi$), azul ($-2\pi/3$) y magenta ($-\pi/3$); - **brillo** = $0{,}62+0{,}38\,\{\log_2\lvert w\rvert\}$, donde $\{\cdot\}$ es la parte fraccionaria; - **saturación** = 1. Si $w=0$ se pinta negro, y si $w=\infty$, blanco. Esta convención es **la del curso entero**: todo coloreado, en figuras y laboratorios, se lee igual.

*Diagrama: **La leyenda del coloreado.** A la izquierda, la rueda de colores con los argumentos $0$, $\pi/3$, $2\pi/3$, $\pi$, $-2\pi/3$, $-\pi/3$ y sus nombres (rojo, amarillo, verde, cian, azul, magenta), con una flecha antihoraria. A la derecha, una franja de tono rojo fijo con el brillo que cambia por anillos: sube de $0{,}62$ a $1$ mientras $\lvert w\rvert$ se duplica y vuelve de golpe a $0{,}62$ en $1$, $2$, $4$, $8$; debajo, la gráfica diente de sierra de la fórmula.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#01-diagrama-8))

El tono responde a la pregunta «¿hacia dónde apunta $f(z)$?» y el brillo a «¿qué tan grande es?». Como el brillo depende de $\log_2\lvert w\rvert$, cada anillo (de un salto a otro) es una **duplicación** del módulo: los saltos bruscos ocurren sobre las curvas $\lvert f\rvert=1,2,4,\dots$ y $\lvert f\rvert=\tfrac12,\tfrac14,\dots$, que son curvas de nivel de $\lvert f\rvert$. Muchos anillos apretados indican que $\lvert f\rvert$ cambia rápido. El laboratorio muestra el caso más simple, $f(z)=z^n$.

> **Laboratorio interactivo: Coloreado de dominio de zⁿ: sube n y cuenta cuántas veces da la vuelta cada color alrededor del origen**
>
> Mueve $n$ de $-6$ a $8$. El cuadrado es $[-2,2]^2$; el círculo blanco y negro tiene el radio que elijas y los puntos marcan donde el argumento de $f$ vale $0$ (rojo). Cuenta cuántas veces se repite la rueda de colores al dar una vuelta alrededor del origen, y en qué sentido, y compara con $n$. La rueda de referencia está a la derecha. Marca «Mostrar la cuenta» solo después de contar. Arranca en $n=2$.
>
> Sube n y cuenta cuántas veces aparece el rojo (o cuántas veces se repite toda la rueda) al dar una vuelta alrededor del origen. Con n negativo la función es 1/zᵐ: el origen es un polo y los colores giran al revés. A la derecha, la rueda de colores de referencia.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#01-lab-5

La cuenta del laboratorio es un teorema, que además dice cómo leer cualquier coloreado. Para $f(z)=z^n$ cada vuelta de $z$ alrededor del origen produce $n$ vueltas de $\arg f=n\arg z$, y con $n<0$ la dirección se invierte. En general:

**Proposición 1.17** (cómo se lee un cero y un polo). Sea $f(z)=(z-a)^n g(z)$ con $n\in\mathbb Z\setminus\{0\}$, $g$ continua en un entorno de $a$ y $g(a)\ne0$. Al recorrer una vez en sentido antihorario una circunferencia $\lvert z-a\rvert=\epsilon$ suficientemente pequeña, el argumento de $f$ da exactamente $n$ vueltas completas: $n$ antihorarias si $n>0$ (un **cero de orden $n$**, *zero*) y $\lvert n\rvert$ horarias si $n<0$ (un **polo de orden $\lvert n\rvert$**, *pole*). Los colores recorren la rueda $\lvert n\rvert$ veces en ese sentido.

**Demostración · [Proposición 1.17](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#vc01-lectura).** Sea $\delta=\lvert g(a)\rvert/2$. Por la continuidad de $g$ existe $\epsilon_0$ tal que $\lvert g(z)-g(a)\rvert<\delta$ si $\lvert z-a\rvert<\epsilon_0$. Para esos $z$, $g(z)$ está en el disco $D(g(a),\delta)$, que no contiene al $0$ y sobre el cual hay una determinación continua del argumento, que no varía al volver al punto de partida. Parametrizando $z=a+\epsilon e^{it}$, $t\in[0,2\pi]$, el argumento de $f$ es $nt+\arg g(z(t))$ módulo $2\pi$ (con $\arg g$ continuo, porque $g(z)/g(a)$ queda en $D(1,\tfrac12)$, donde el argumento principal es continuo): el primer sumando crece $2\pi n$ y el segundo vuelve al valor inicial, así que la variación total es $2\pi n$. Un argumento que crece da el sentido antihorario sobre la rueda (rojo, amarillo, verde); si decrece, el horario (rojo, magenta, azul). $\blacksquare$

∎

Se ve así: una vuelta de la rueda en sentido antihorario es un cero, una en sentido horario es un polo, y el número de vueltas es el orden. Que toda función holomorfa no nula tenga esa forma local lo probarán el [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) y el [cap. 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html); el principio del argumento del [cap. 11](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html) convierte este conteo visual en un teorema para contornos grandes.

*Diagrama: **$z$, $z^2$, $z^3$ y $1/z$ coloreados.** Cuatro cuadrados $[-2,2]^2$ con el origen marcado: un cero simple (los colores dan una vuelta antihoraria), uno doble (dos vueltas), uno triple (tres), y el polo simple de $1/z$ (una vuelta, pero en sentido horario). Bajo cada uno, el orden y el sentido; los anillos de brillo se aprietan hacia el cero y hacia el polo.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#01-diagrama-9))

*Diagrama: **Cómo leer un coloreado de dominio.** Un diagrama de flujo: se busca un punto donde se junten todos los colores; si no hay, la función no tiene ceros ni polos en la zona y solo se ven anillos de brillo. Si lo hay, se da una vuelta pequeña en sentido antihorario: rojo, amarillo, verde es un cero; rojo, magenta, azul es un polo. Se cuentan las veces que sale el rojo en la vuelta, y ese número es el orden.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#01-diagrama-10))

**Observación 1.18** (La galería). **$1/z$ y $T(z)=(z-1)/(z+1)$** (entran aquí; $1/z$ vuelve en los [cap. 3](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html), [6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html), [9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html) y [10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html), y $T$ en el [cap. 3](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html)). $1/z$ es la función con un polo simple en $0$; se verá que $\oint_{\lvert z\rvert=r}dz/z=2\pi i$. $T$ tiene un cero simple en $1$, un polo simple en $-1$ y $\lvert T\rvert=1$ sobre el eje imaginario (ahí $\lvert z-1\rvert=\lvert z+1\rvert$): es una transformación de Möbius.

### Práctica (en la terminal): Programa el coloreado de dominio y aplícalo a z², 1/z y (z − 1)/(z + 1)

Vas a crear la carpeta de prácticas del curso, `compleja`, con su entorno virtual, y a programar el coloreado de dominio con NumPy y Matplotlib. Necesitas Python 3.10 o más reciente. Todas las prácticas del curso usan esta misma carpeta: estos comandos la crean e instalan NumPy, SciPy, Matplotlib, SymPy y mpmath, que usarán los capítulos siguientes.

```
# Windows
mkdir $HOME\compleja
cd $HOME\compleja
python -m venv .venv
.venv\Scripts\activate
pip install numpy scipy matplotlib sympy mpmath

# macOS y Linux
mkdir -p ~/compleja
cd ~/compleja
python3 -m venv .venv
source .venv/bin/activate
pip install numpy scipy matplotlib sympy mpmath
```

1. Guarda este programa como `coloreado.py` dentro de `compleja` y ejecútalo con `python coloreado.py`. Es un módulo: los capítulos siguientes lo reutilizan con `from coloreado import colorear`. El tono es el argumento (`hsv_to_rgb` con saturación 1) y el brillo, el módulo en anillos.

```
"""Coloreado de dominio del curso «Variable compleja».

Tono = argumento de f(z) (rojo en arg 0, antihorario: amarillo, verde, cian, azul, magenta).
Brillo = 0.62 + 0.38 * parte fraccionaria de log2|f(z)|: cada anillo duplica el módulo.

Uso como módulo:  from coloreado import colorear
Uso directo:      python coloreado.py   (dibuja z^2, 1/z y (z - 1)/(z + 1))
"""
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.colors import hsv_to_rgb

def rgb_de(w):
    """Colores RGB (n x n x 3) para una matriz de valores complejos w."""
    with np.errstate(divide="ignore", invalid="ignore"):
        tono = (np.angle(w) / (2 * np.pi)) % 1.0
        l = np.log2(np.abs(w))
        brillo = 0.62 + 0.38 * (l - np.floor(l))
    brillo = np.where(np.isfinite(brillo), brillo, 1.0)
    tono = np.where(np.isfinite(tono), tono, 0.0)
    hsv = np.stack([tono, np.ones_like(tono), brillo], axis=-1)
    rgb = hsv_to_rgb(hsv)
    rgb[w == 0] = 0.0                  # un cero exacto: negro
    rgb[~np.isfinite(np.abs(w))] = 1.0  # un polo exacto (inf o nan): blanco
    return rgb

def colorear(f, xlim=(-2, 2), ylim=(-2, 2), n=600, ax=None, titulo=None):
    """Dibuja el coloreado de dominio de f en el rectángulo xlim x ylim."""
    x = np.linspace(*xlim, n)
    y = np.linspace(*ylim, n)
    X, Y = np.meshgrid(x, y)
    with np.errstate(divide="ignore", invalid="ignore"):
        W = f(X + 1j * Y)
    if ax is None:
        ax = plt.gca()
    ax.imshow(rgb_de(W), origin="lower", extent=(*xlim, *ylim))
    ax.set_xlabel("Re z")
    ax.set_ylabel("Im z")
    if titulo:
        ax.set_title(titulo)
    return ax

if __name__ == "__main__":
    fig, ejes = plt.subplots(1, 3, figsize=(12, 4))
    colorear(lambda z: z**2, ax=ejes[0], titulo="z²")
    colorear(lambda z: 1 / z, ax=ejes[1], titulo="1/z")
    colorear(lambda z: (z - 1) / (z + 1), ax=ejes[2], titulo="(z − 1)/(z + 1)")
    fig.tight_layout()
    plt.savefig("coloreado.png", dpi=120)
    plt.show()
```

2. Se abre una ventana con tres imágenes y se guarda `coloreado.png`. Prueba otras funciones, en el mismo archivo o en una consola de Python con `from coloreado import colorear`: por ejemplo `colorear(lambda z: z**3 - 1)` o `colorear(lambda z: (z - 1)**2 / (z + 1j))`, seguida de `import matplotlib.pyplot as plt` y `plt.show()`.

3. Para contar las vueltas con números, y no a ojo, guarda este programa como `vueltas.py` y ejecútalo con `python vueltas.py`. Suma las variaciones del argumento de $f$ sobre una circunferencia pequeña alrededor de un punto.

```
"""Cuenta las vueltas del argumento de f sobre una circunferencia pequeña alrededor de un punto.

Uso: python vueltas.py
"""
import numpy as np

def vueltas(f, centro, radio=0.1, n=2000):
    """Variación total del argumento de f sobre |z - centro| = radio, dividida entre 2*pi."""
    t = np.linspace(0, 2 * np.pi, n + 1)
    w = f(centro + radio * np.exp(1j * t))
    saltos = np.angle(w[1:] / w[:-1])   # cada paso, entre -pi y pi
    return saltos.sum() / (2 * np.pi)

casos = [
    ("z^2 en 0", lambda z: z**2, 0),
    ("1/z en 0", lambda z: 1 / z, 0),
    ("(z-1)/(z+1) en 1", lambda z: (z - 1) / (z + 1), 1),
    ("(z-1)/(z+1) en -1", lambda z: (z - 1) / (z + 1), -1),
    ("(z-1)/(z+1) en 3", lambda z: (z - 1) / (z + 1), 3),
]
print("caso                 vueltas")
for nombre, f, c in casos:
    print(f"{nombre:<20} {round(vueltas(f, c)):+d}")
```

En esta máquina, la salida fue:

```
caso                 vueltas
z^2 en 0             +2
1/z en 0             -1
(z-1)/(z+1) en 1     +1
(z-1)/(z+1) en -1    -1
(z-1)/(z+1) en 3     +0
```

**Qué observar:** en la imagen de $z^2$ el rojo aparece dos veces alrededor del origen y los colores giran en sentido antihorario (cero doble); en la de $1/z$ el rojo aparece una vez y los colores giran al revés (polo simple); en la de $(z-1)/(z+1)$ hay un cero en $1$ (rojo, amarillo, verde en sentido antihorario) y un polo en $-1$ (al revés), y una raya vertical sobre el eje imaginario, donde $\lvert T\rvert=1$ y el brillo salta. El programa de las vueltas confirma los signos: $+2$, $-1$, $+1$ y $-1$, y $0$ en un punto sin cero ni polo. Los ceros y los polos se distinguen por el sentido en que giran los colores.

> **En la práctica.** **Qué herramientas lo hacen.** Cualquier biblioteca con aritmética compleja basta: `numpy.angle`, `numpy.abs` y `matplotlib.colors.hsv_to_rgb` (el programa de arriba), o el módulo `cmath` de Python punto por punto. Los complejos son un tipo básico de C (`<complex.h>`) y los de coma flotante siguen la norma **IEEE 754** (*Institute of Electrical and Electronics Engineers*, la norma de aritmética de coma flotante), cuyos ceros con signo ($+0$ y $-0$) dejan que NumPy y C distingan los dos lados de un corte de rama: la nota de Kahan es la referencia y se verá en el [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html). El libro «Visual Complex Functions» de Elias Wegert recoge otras paletas; la de este curso es fija para que todos los capítulos se lean igual.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Para $z=-1+i\sqrt3$ calcula $\lvert z\rvert$, $\operatorname{Arg}z$ y $z^3$.

**Pista.** Escribe $z=r e^{i\theta}$ y usa $z^3=r^3e^{3i\theta}$.

**Solución.** $\lvert z\rvert=\sqrt{1+3}=2$ y $\tan\theta=-\sqrt3$ en el segundo cuadrante: $\operatorname{Arg}z=2\pi/3$. Entonces $z^3=8e^{2\pi i}=8$.

**Ejercicio 1.2** ★☆☆. Calcula $\pi(1+i)$, di en qué hemisferio cae y halla su distancia cordal a $\infty$.

**Pista.** $\lvert z\rvert^2=2$. Usa [(1.4)](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#eq:vc01-inversa) y $d(z,\infty)=2/\sqrt{1+\lvert z\rvert^2}$.

**Solución.** $\pi(1+i)=\frac{(2,2,1)}3=(0{,}666667;\ 0{,}666667;\ 0{,}333333)$, con $Z>0$: hemisferio norte (como $\lvert z\rvert>1$). $d(1+i,\infty)=2/\sqrt3=1{,}154701$.

**Ejercicio 1.3** ★☆☆. Decide cuáles son regiones: (a) $\{\operatorname{Re}z>0\}$; (b) $D(0,1)\cup D(3,1)$; (c) $\{1<\lvert z\rvert<2\}$; (d) $\overline D(0,1)$.

**Pista.** Una región es un abierto conexo: comprueba las dos condiciones por separado.

**Solución.** (a) Sí: abierto y se unen dos puntos por un segmento. (b) No: es abierto, pero no conexo (dos discos disjuntos). (c) Sí: abierto y conexo (dos puntos se unen por un arco de circunferencia aproximado por una poligonal que no toque el disco central). (d) No: no es abierto, los puntos con $\lvert z\rvert=1$ no tienen un disco dentro.

**Ejercicio 1.4** ★★☆. Demuestra la **ley del paralelogramo**: $\lvert z+w\rvert^2+\lvert z-w\rvert^2=2\lvert z\rvert^2+2\lvert w\rvert^2$.

**Pista.** Usa [(1.2)](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#eq:vc01-cuadrado) para $z+w$ y para $z-w$ y suma.

**Solución.** $\lvert z\pm w\rvert^2=\lvert z\rvert^2\pm2\operatorname{Re}(z\bar w)+\lvert w\rvert^2$. Al sumar, los términos con $\operatorname{Re}$ se cancelan. Geométricamente: la suma de los cuadrados de las diagonales de un paralelogramo es la suma de los cuadrados de sus cuatro lados.

**Ejercicio 1.5** ★★☆. Demuestra que para $\lvert z\rvert\le1$ y $\lvert w\rvert\le1$ se cumple $\lvert z-w\rvert\le\lvert1-\bar zw\rvert$, desarrollando $\lvert1-\bar zw\rvert^2-\lvert z-w\rvert^2$.

**Pista.** Desarrolla ambos cuadrados con [(1.2)](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#eq:vc01-cuadrado) y factoriza el resultado.

**Solución.** $\lvert1-\bar zw\rvert^2=1-2\operatorname{Re}(\bar zw)+\lvert z\rvert^2\lvert w\rvert^2$ y $\lvert z-w\rvert^2=\lvert z\rvert^2-2\operatorname{Re}(z\bar w)+\lvert w\rvert^2$. Como $\operatorname{Re}(\bar zw)=\operatorname{Re}(z\bar w)$, la diferencia es $1+\lvert z\rvert^2\lvert w\rvert^2-\lvert z\rvert^2-\lvert w\rvert^2=(1-\lvert z\rvert^2)(1-\lvert w\rvert^2)\ge0$. Esta identidad reaparece con el lema de Schwarz.

**Ejercicio 1.6** ★★☆. Halla el plano $aX+bY+cZ=d$ que contiene la imagen de la recta $\operatorname{Re}z=1$ por $\pi$, y comprueba que pasa por $N$.

**Pista.** Los puntos de la recta son $1+iy$; calcula $\pi(1+iy)$ y busca una combinación lineal constante de sus coordenadas.

**Solución.** $\pi(1+iy)=\frac{(2,\,2y,\,y^2)}{y^2+2}$, así que $X+Z=\frac{2+y^2}{y^2+2}=1$ para todo $y$: el plano es $X+Z=1$ ($a=1$, $b=0$, $c=d=1$). Pasa por $N=(0,0,1)$ porque $0+1=1$, como exige el teorema para las rectas.

**Ejercicio 1.7** ★★☆. Demuestra que $\pi(-1/\bar z)=-\pi(z)$ (puntos **antípodas**) y deduce que $d(z,-1/\bar z)=2$.

**Pista.** Si $z=x+iy$, $-1/\bar z=-z/\lvert z\rvert^2$. Calcula con $\rho=\lvert z\rvert^2$ como en la prueba de $1/z$.

**Solución.** $z'=-z/\rho$ tiene $\lvert z'\rvert^2=1/\rho$ y partes $-x/\rho$, $-y/\rho$. Entonces $\pi(z')=\dfrac{(-2x/\rho,\,-2y/\rho,\,1/\rho-1)}{1/\rho+1}=\dfrac{(-2x,\,-2y,\,1-\rho)}{1+\rho}=-\pi(z)$. Dos puntos antípodas están a distancia $2$ (el diámetro), luego $d(z,-1/\bar z)=2$. Por ejemplo, $0$ y $\infty$ ($-1/\bar 0$) son $S$ y $N$.

**Ejercicio 1.8** ★★★. Demuestra que para $z_1,\dots,z_n\in\mathbb C$, $\lvert\sum z_k\rvert^2\le n\sum\lvert z_k\rvert^2$, con igualdad si y solo si todos los $z_k$ son iguales. Luego prueba que el **círculo de Apolonio** $\{z:\lvert z-a\rvert=k\lvert z-b\rvert\}$ ($k>0$, $a\ne b$) es una circunferencia si $k\ne1$ y una recta si $k=1$.

**Pista.** Primera parte: Cauchy con $b_k=1$. Segunda: eleva al cuadrado y usa [(1.2)](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#eq:vc01-cuadrado).

**Solución.** Con $b_k=1$, [(1.3)](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#eq:vc01-cauchy) da $\lvert\sum z_k\rvert^2\le n\sum\lvert z_k\rvert^2$, con igualdad si $(z_k)$ es proporcional a $(1,\dots,1)$, es decir, si los $z_k$ son todos iguales. Para el círculo, $\lvert z-a\rvert^2=k^2\lvert z-b\rvert^2$ equivale a $(1-k^2)\lvert z\rvert^2-2\operatorname{Re}\big(z(\bar a-k^2\bar b)\big)+\lvert a\rvert^2-k^2\lvert b\rvert^2=0$. Si $k=1$ es $\operatorname{Re}\big(z(\bar a-\bar b)\big)=\tfrac12(\lvert a\rvert^2-\lvert b\rvert^2)$: una recta (la mediatriz de $a$ y $b$). Si $k\ne1$, completando cuadrados es la circunferencia de centro $\frac{a-k^2b}{1-k^2}$ y radio $\frac{k\lvert a-b\rvert}{\lvert1-k^2\rvert}$.

**Ejercicio 1.9** ★★☆. Sin calcular el valor de $f(z)=\dfrac{(z-1)^2}{z+i}$ en ningún punto, di cuántas vueltas y en qué sentido dan los colores del coloreado de dominio alrededor de $1$, de $-i$ y de $2$.

**Pista.** Mira el factor que se anula o explota en cada punto y usa la proposición de lectura con $g$ el resto.

**Solución.** Alrededor de $1$, $f=(z-1)^2g$ con $g(1)=1/(1+i)\ne0$: cero doble, dos vueltas antihorarias. Alrededor de $-i$, $f=(z+i)^{-1}g$ con $g(-i)=(-i-1)^2\ne0$: polo simple, una vuelta horaria. Alrededor de $2$, $f$ es continua y no se anula: cero vueltas.

## Con la IA

### Prompt para la IA: Ponme a prueba con la geometría de los complejos

```
Dame dos números complejos concretos y pídeme que calcule, sin calculadora, el módulo y el argumento de su producto y de su suma, y que dibuje en palabras el triángulo de la desigualdad triangular. Corrige mis cuentas, y si me equivoco en un argumento dime si fue el cuadrante o un múltiplo de $2\pi$.
```

### Prompt para la IA: Revisa mi lectura de un coloreado de dominio

```
Te voy a describir qué colores veo girando alrededor de un punto de un coloreado de dominio (el orden de los colores, el sentido y cuántas veces se repite el rojo) y los anillos de brillo cerca. Dime si es un cero o un polo, de qué orden, y qué función sencilla podría ser, y pregúntame lo que haga falta para decidir entre dos posibilidades.
```

## La idea clave

El plano complejo es el plano de siempre con un producto que gira y estira, y sus desigualdades (la triangular y la de Cauchy) son las de la distancia euclidiana. Sus abiertos, sus regiones y su conexidad dicen dónde se puede derivar y mover. Y el plano se completa con un solo punto del infinito: la proyección estereográfica lo lleva a la esfera de Riemann, donde rectas y circunferencias son el mismo objeto y $z\mapsto1/z$ es un giro. El coloreado de dominio es la manera de ver una función en esa geometría: el tono cuenta el argumento, el brillo cuenta el módulo en anillos, y un cero o un polo de orden $n$ se lee como $n$ vueltas de los colores, antihorarias o horarias. **Agregar un punto en el infinito convierte el plano en una esfera, donde el infinito es un punto más.**

## Pruébate

### Pruébate

- **¿Qué hace multiplicar por un número complejo, geométricamente?**
  Respuesta: Gira por la suma de los argumentos y estira por el producto de los módulos: $\lvert zw\rvert=\lvert z\rvert\lvert w\rvert$, $\arg zw=\arg z+\arg w$.
- **¿Cuándo es igual $\lvert z+w\rvert$ a $\lvert z\rvert+\lvert w\rvert$?**
  Respuesta: Cuando uno es cero o ambos apuntan en el mismo sentido, es decir, cuando $z\bar w$ es real y no negativo.
- **¿Qué es una región?**
  Respuesta: Un abierto conexo no vacío: cada punto tiene un disco dentro y dos puntos se unen por una poligonal que no sale.
- **¿A dónde manda la proyección estereográfica el origen, el círculo unitario y el infinito?**
  Respuesta: Al polo sur, al ecuador y al polo norte.
- **¿Por qué decimos que la proyección lleva círculos a círculos?**
  Respuesta: Una circunferencia o recta es el conjunto $A\lvert z\rvert^2+Bx+Cy+D=0$, que se convierte en un plano $aX+bY+cZ=d$ al sustituir $\pi(z)$; las rectas dan los planos que pasan por $N$.
- **¿Cuánto vale la distancia cordal entre $3+4i$ y $-3+4i$, y por qué es tan chica frente a 6?**
  Respuesta: $0{,}461538$: son puntos lejanos del origen, cuyas imágenes están cerca del polo norte.
- **En un coloreado de dominio, ¿cómo se distingue un cero de un polo?**
  Respuesta: Por el sentido en que giran los colores alrededor del punto: antihorario (rojo, amarillo, verde) es un cero, horario es un polo; el número de vueltas es el orden.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué funciones complejas estándar de C99 (anexo G) y de NumPy dependen del signo del cero, y cómo se comportan `numpy.sqrt` y `numpy.arcsin` justo sobre sus cortes?
   Pista: busca «Kahan branch cuts for complex elementary functions».
2. ¿Qué es el espacio proyectivo complejo $\mathbb{CP}^1$ y por qué es la esfera de Riemann?
   Pista: busca «Riemann sphere complex projective line».
3. ¿Cómo se define la medida de un ángulo entre dos curvas en el plano y por qué la proyección estereográfica la conserva?
   Pista: busca «stereographic projection conformal map angles».
4. ¿Qué operaciones sobre un cúbit (puertas de un cúbit) son transformaciones de Möbius de la esfera de Riemann, y cuáles son giros?
   Pista: busca «single qubit gates Möbius transformations Bloch sphere».
5. ¿Cómo se pasa del color RGB al HSV y por qué se usa HSV para dibujar el argumento?
   Pista: busca «HSV color space hue saturation value conversion».

## Para saber más

### Para saber más

- [Complex plane](https://en.wikipedia.org/wiki/Complex_plane) · el plano complejo, el módulo, el argumento y la forma polar, en inglés
- [Riemann sphere](https://en.wikipedia.org/wiki/Riemann_sphere) · el plano ampliado, la proyección y las transformaciones de la esfera, en inglés
- [Stereographic projection](https://en.wikipedia.org/wiki/Stereographic_projection) · la proyección estereográfica, con sus propiedades y usos en cartografía, en inglés
- [Domain coloring](https://en.wikipedia.org/wiki/Domain_coloring) · variantes de coloreado de dominio con ejemplos, en inglés
- [Triangle inequality](https://en.wikipedia.org/wiki/Triangle_inequality) · la desigualdad triangular en normas y espacios métricos, en inglés
- [Cauchy–Schwarz inequality](https://en.wikipedia.org/wiki/Cauchy%E2%80%93Schwarz_inequality) · distintas demostraciones y generalizaciones de la desigualdad de Cauchy, en inglés
- [Connected space](https://en.wikipedia.org/wiki/Connected_space) · conexidad y conexidad por caminos, en inglés
- [Bloch sphere](https://en.wikipedia.org/wiki/Bloch_sphere) · la esfera de Riemann como espacio de estados de un cúbit, en inglés
- [cmath](https://docs.python.org/3/library/cmath.html) · funciones matemáticas con números complejos en la biblioteca estándar de Python, en inglés
- [numpy.angle](https://numpy.org/doc/stable/reference/generated/numpy.angle.html) · el argumento principal de un arreglo complejo en NumPy, en inglés
- [hsv_to_rgb](https://matplotlib.org/stable/api/_as_gen/matplotlib.colors.hsv_to_rgb.html) · la conversión de tono, saturación y brillo a RGB usada en el coloreado, en inglés
- [Branch Cuts for Complex Elementary Functions](https://people.freebsd.org/~das/kahan86branch.pdf) · la nota de Kahan sobre ceros con signo y cortes de rama, en inglés
