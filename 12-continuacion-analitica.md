---
titulo: "Continuación analítica y funciones multivaluadas"
curso: "Variable compleja"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Continuación analítica y funciones multivaluadas

*Una serie de potencias solo suma dentro de su disco, pero la función que define puede vivir mucho más allá. La continuación analítica (analytic continuation) es el arte de extender una función holomorfa más allá del dominio donde se definió, y su primer resultado es de una dureza sorprendente: si se puede extender, se puede de una sola manera. Este capítulo extiende de disco en disco, a lo largo de caminos y con la ecuación funcional. Muestra por qué la serie geométrica se continúa a 1/(1 − z), por qué la convergencia en el círculo no dice dónde está la singularidad, y por qué Σ z^(2ⁿ) no puede cruzar nunca su círculo (frontera natural, natural boundary). El teorema de monodromía (monodromy theorem) dice cuándo el resultado de continuar no depende del camino, y cuando sí depende nacen las funciones multivaluadas. Al final, la función gamma y la zeta de Riemann: dos funciones que la teoría define en un semiplano y que viven en todo el plano.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html) probó el teorema de identidad y el [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html) mostró que el logaritmo no es una función en $\mathbb C\setminus\{0\}$. Aquí se juntan: la identidad dice que una extensión, si existe, es única; las ramas dicen que el camino que se sigue para extender puede cambiar el resultado. El coloreado de dominio es el del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html). El teorema de Taylor que se usa varias veces es del [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html).

## La idea: una función holomorfa se extiende de una sola manera

> **Imagínalo así.** Un tramo de río visto desde un puente: si el río obedece una ley rígida, sin saltos, ese tramo decide el cauce río arriba y río abajo, y no hay dos maneras de continuarlo. Solo puede pasar que el río termine en una cascada, donde la ley deja de servir. Una función holomorfa es ese río.

**Definición 12.1** (continuación analítica). Sea $f$ holomorfa en una región $D$ y $\Omega\supset D$ otra región. Una **continuación analítica** (*analytic continuation*) de $f$ a $\Omega$ es una $F$ holomorfa en $\Omega$ con $F=f$ en $D$.

En la recta real extender no es rígido: $g(x)=e^{-1/x}$ si $x>0$ y $g(x)=0$ si $x\le0$ es suave en $\mathbb R$, así que la función nula de $(-\infty,0)$ tiene dos extensiones suaves distintas, la nula y $g$. En $\mathbb C$ eso no pasa.

**Teorema 12.2** (unicidad de la continuación). Sean $D\subset\Omega$ regiones y $f$ holomorfa en $D$. Si $F$ y $G$ son holomorfas en $\Omega$ y coinciden con $f$ en $D$ (basta con que coincidan en un abierto no vacío de $D$, o en un conjunto con un punto de acumulación en $\Omega$), entonces $F=G$ en $\Omega$.

**Demostración · [Teorema 12.2](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#vc12-unicidad).** Se pasa del disco (cap. 4) a la región con el argumento de abierto y cerrado. Sea $A=\{w\in\Omega:\ F^{(k)}(w)=G^{(k)}(w)\ \forall k\ge0\}$. Es **cerrado** (intersección de conjuntos cerrados, porque las derivadas son continuas). Es **abierto**: si $w\in A$ y $D(w,r)\subset\Omega$, por el teorema de Taylor del [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) $F$ y $G$ son iguales en $D(w,r)$ a series con los mismos coeficientes, luego $F=G$ ahí y todo el disco está en $A$. Es **no vacío**: en el abierto (o en el punto de acumulación, por la identidad en el disco) donde $F=G$ coinciden todas las derivadas. Como $\Omega$ es conexa, $A=\Omega$. $\blacksquare$

∎

La consecuencia es que la fórmula con que se *presenta* una función no es la función. Lo que la define es el conjunto de sus valores cerca de un solo punto.

**Ejemplo 12.3** (la geométrica se continúa a 1/(1 − z)). La serie $\sum_{n\ge0}z^n$ suma $1/(1-z)$ en $D(0,1)$ y diverge fuera (sus términos no tienden a $0$). Pero $1/(1-z)$ es holomorfa en la región $\mathbb C\setminus\{1\}$ y coincide con la serie en el disco: por el [Teorema 12.2](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#vc12-unicidad), es **la** única continuación. Así $F(2)=-1$ es el único valor posible en $z=2$: no es la «suma» de $1+2+4+8+\dots$, que diverge, sino el valor de la continuación.

*Diagrama: **La geométrica y su continuación.** A la izquierda, la suma parcial $1+z+\dots+z^{30}$ con el coloreado de dominio del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), en el cuadrado $[-2{,}2;\,2{,}2]^2$: dentro del círculo unidad (punteado) es casi $1/(1-z)$, y fuera se llena de anillos que crecen. A la derecha, $1/(1-z)$, con su polo en $z=1$ (los colores dan una vuelta en sentido horario) y definida en todo el plano; la parte que la serie no alcanza se ve atenuada. La flecha dice que la segunda es la continuación analítica de la primera.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#12-diagrama-1))

En el laboratorio se ve la misma comparación con una suma parcial que se puede alargar.

> **Laboratorio interactivo: Σ zⁿ y 1/(1 − z) coinciden en el disco unidad: mira la segunda extender a la primera a todo el plano menos el 1**
>
> Sube $N$ y mira cómo la suma parcial $1+z+\dots+z^N$ (a la izquierda) se parece a $1/(1-z)$ (a la derecha) solo dentro del círculo punteado. Arrastra $z$: dentro, el error $\lvert z\rvert^{N+1}/\lvert1-z\rvert$ baja con $N$; fuera, la suma parcial crece como $\lvert z\rvert^N$ y no suma nada, pero $1/(1-z)$ vale lo que vale. Arranca en $z=0{,}5$ con $N=10$: la suma da $1{,}999023$ y la función, $2$. Con el botón $z=2$ la continuación da $-1$.
>
> Arrastra el punto z con el ratón o el dedo en cualquiera de los dos cuadros, o usa los deslizadores. El coloreado es el del [capítulo 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html): el tono es el argumento y el brillo, el módulo. A la izquierda, la suma parcial 1 + z + … + z^N; a la derecha, la función 1/(1 − z).
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#12-lab-1

## Continuación por cadenas de discos

El teorema de unicidad dice cuántas extensiones hay; falta construirlas. Se usa solo que una función holomorfa es su serie de Taylor en cada disco contenido en su dominio, y que la serie se puede **recentrar** (cap. 4).

**Definición 12.4** (elemento de función y continuación directa). Un **elemento** (*function element*) es un par $(f,D)$ con $D$ un disco abierto y $f$ holomorfa en $D$. Dos elementos son **continuación directa** (*direct continuation*) uno del otro si $D_0\cap D_1\ne\emptyset$ y $f_0=f_1$ en $D_0\cap D_1$. Una **cadena** es una sucesión de elementos, cada uno continuación directa del anterior.

La intersección de dos discos es convexa: basta que $f_0=f_1$ en un abierto no vacío de ella, y por la identidad coinciden en toda. Dado $(f_0,D_0)$ y $D_1$, hay a lo sumo un $f_1$.

**Proposición 12.5** (un paso de la cadena). Sea $f$ holomorfa en $D(a,R)$ y $b\in D(a,R)$. La serie de Taylor de $f$ en $b$ tiene radio $R_b\ge R-\lvert b-a\rvert$ y suma $f$ en $D(b,R_b)\cap D(a,R)$. Si $R_b>R-\lvert b-a\rvert$, el disco $D(b,R_b)$ sale de $D(a,R)$ y la serie en $b$ **extiende** a $f$ a la unión de los dos discos.

**Demostración · [Proposición 12.5](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#vc12-paso).** El disco $D(b,R-\lvert b-a\rvert)$ está en $D(a,R)$, donde $f$ es holomorfa, y por el teorema de Taylor ([cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html)) la serie en $b$ converge a $f$ en él: $R_b\ge R-\lvert b-a\rvert$. En $D(b,R_b)\cap D(a,R)$, convexo, la suma de la serie y $f$ coinciden cerca de $b$ y por tanto en toda la intersección; así quedan pegadas en la unión. $\blacksquare$

∎

El radio lo manda la singularidad más cercana ([cap. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html)): con una sola singularidad en $s$, la serie en $z_k$ tiene radio $\lvert z_k-s\rvert$, y **la circunferencia de cada disco pasa por $s$**.

*Diagrama: **Una cadena de discos alrededor de un punto singular.** Cuatro centros $z_0,\dots,z_3$ sobre un arco, cada uno con su disco de radio $\lvert z_k-s\rvert$ (todos los bordes pasan por $s$). Cada centro cae dentro del disco anterior: el valor de la serie en $z_1$ es el término constante de la serie recentrada en $z_1$, y las dos coinciden donde los discos se traslapan. Debajo: serie en $z_0$, evaluarla en $z_1$, recentrar.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#12-diagrama-2))

**Ejemplo 12.6** (la serie del logaritmo en cada centro). Sea $a\ne0$ y $\ell$ con $e^\ell=a$. La serie

$$
g_a(z)=\ell+\sum_{n\ge1}\frac{(-1)^{n+1}}{n}\Bigl(\frac{z-a}{a}\Bigr)^n\tag{12.1}
$$

tiene radio $\lvert a\rvert$ y cumple $e^{g_a(z)}=z$ en $D(a,\lvert a\rvert)$: derivando, $g_a'(z)=\frac1a\cdot\frac1{1+(z-a)/a}=\frac1z$, luego $(ze^{-g_a})'=e^{-g_a}(1-zg_a')=0$ y $ze^{-g_a(z)}$ es constante, igual a $ae^{-\ell}=1$. Es una rama del logaritmo (cap. 5) en el disco.

Con esto se continúa el logaritmo sin hablar del argumento: se toman centros $z_k$ sobre una circunferencia, se evalúa la serie del disco $k$ en $z_{k+1}$ y ese número es el término constante del disco siguiente. Igual para $\sqrt z$ (serie binomial) y para $1/(1-z)$ (geométrica recentrada).

*Diagrama: **Cómo se continúa una función por discos a lo largo de un camino $\gamma$.** Se parte de la serie $f_0$ en $z_0$ con radio $R_0>0$. Si $\gamma$ termina dentro del disco actual, el valor final es el de la serie. Si no, se toma el punto $z_1$ de $\gamma$ más avanzado que aún cae dentro, se recentra la serie ($b_n=f_0^{(n)}(z_1)/n!$) y se calcula su radio. Si el radio es positivo, el nuevo centro pasa a ser el actual y se repite; si es $0$, hay una singularidad sobre el camino y no hay continuación.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#12-diagrama-3))

> **Laboratorio interactivo: Encadena discos de convergencia a lo largo de un camino y mira la función extenderse, o volver distinta tras dar la vuelta**
>
> Elige $\operatorname{Log}z$, $\sqrt z$ o $1/(1-z)$, y la circunferencia que recorre la cadena (centro $c$ y radio $\rho$). Cada disco lleva la serie de Taylor de la función en su centro, con radio igual a la distancia al punto singular (el $0$, o el $1$ para $1/(1-z)$, en naranja); el valor de la serie en el centro siguiente es el valor inicial de la serie siguiente. A la derecha, el valor que la continuación toma en cada centro. Con $\operatorname{Log}z$, $c=0$, $\rho=1$ y $12$ discos, la cadena parte de $\operatorname{Log}1=0$ y vuelve a $1$ con el valor $2\pi i=6{,}283185\,i$. Muévelo para que el recorrido deje al $0$ afuera (por ejemplo $c=1{,}5$ y $\rho=0{,}5$) y compara con $1/(1-z)$, que vuelve siempre igual.
>
> Cada disco lleva la serie de Taylor de la función en su centro, con radio igual a la distancia al punto singular. El valor de la serie en el centro siguiente es el valor inicial de la serie siguiente: así se continúa de disco en disco, sin usar ninguna fórmula global. Mueve el centro y el radio del recorrido para que rodee o no al punto singular (el 0 o el 1, en naranja).
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#12-lab-2

Al regresar al punto de partida la cadena se **traslapa consigo misma**, y ahí las dos series pueden no coincidir: es el tema de la sección «Continuación a lo largo de caminos y el teorema de monodromía».

## El comportamiento de una serie en su círculo de convergencia

El cap. 4 dijo que sobre el círculo de convergencia «no hay regla general». La continuación permite ser preciso.

**Definición 12.7** (punto regular y punto singular del círculo). Sea $f(z)=\sum a_nz^n$ con radio $R\in(0,\infty)$ y sea $\lvert b\rvert=R$. El punto $b$ es **regular** (*regular point*) si existen un disco $D(b,r)$ y una función $g$ holomorfa en $D(b,r)$ con $g=f$ en $D(b,r)\cap D(0,R)$. Si no, $b$ es **singular** (*singular point*).

**Teorema 12.8** (en el círculo hay una singularidad). Si $f=\sum a_nz^n$ tiene radio $R\in(0,\infty)$, al menos un punto de $\lvert z\rvert=R$ es singular.

**Demostración · [Teorema 12.8](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#vc12-singular-existe).** Si todo $b$ fuera regular, por compacidad el círculo se cubre con finitos discos $D_j=D(b_j,r_j)$, con $g_j$ como en la definición.

*Las $g_j$ se pegan.* Sean $D_i\cap D_j\ne\emptyset$ y $p$ un punto de la intersección. La proyección sobre el disco cerrado $\overline D(0,R)$ no aumenta las distancias y deja fijos $b_i$ y $b_j$ (están en el círculo), así que la proyección $p'$ de $p$ sobre $\lvert z\rvert=R$ (o $p$ mismo, si ya está dentro) cumple $\lvert p'-b_i\rvert\le\lvert p-b_i\rvert$ y lo mismo con $b_j$: está en $D_i\cap D_j$. Esta intersección es abierta, luego contiene puntos con $\lvert z\rvert<R$ cerca de $p'$. En el abierto no vacío $D_i\cap D_j\cap D(0,R)$, $g_i=f=g_j$, y como $D_i\cap D_j$ es convexo, la identidad da $g_i=g_j$ en todo $D_i\cap D_j$.

Se define entonces $F=f$ en $D(0,R)$ y $F=g_j$ en $D_j$: queda bien definida y holomorfa en el abierto $U=D(0,R)\cup D_1\cup\dots\cup D_m$. Como $U$ contiene el compacto $\overline D(0,R)$, contiene un disco $D(0,R+\varepsilon)$. Por el teorema de Taylor del [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html), la serie de Taylor de $F$ en $0$, que es $\sum a_nz^n$, converge en $D(0,R+\varepsilon)$: el radio sería $\ge R+\varepsilon$, y contradice que sea $R$. $\blacksquare$

∎

¿Qué relación hay entre *dónde converge* la serie en el círculo y *dónde es singular*? Ninguna, como muestran tres series.

**Proposición 12.9** (tres series con el mismo radio y la misma singularidad). Las series $\sum_{n\ge0}z^n$, $\ \sum_{n\ge1}z^n/n$ y $\sum_{n\ge1}z^n/n^2$ tienen radio $1$ y en $\lvert z\rvert=1$ se comportan así: la primera no converge en ningún punto; la segunda converge en todos salvo en $z=1$; la tercera converge absolutamente en todos. En las tres, $z=1$ es un punto singular.

**Demostración · [Proposición 12.9](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#vc12-tres-series).** *Convergencia.* Los términos de la primera tienen módulo $1$. La segunda en $z=1$ es la serie armónica. Para $z\ne1$ en el círculo sea $s_n=\sum_{k=1}^nz^k=z\frac{1-z^n}{1-z}$, con $\lvert s_n\rvert\le\frac2{\lvert1-z\rvert}$. Sumando por partes,

$$
\sum_{n=1}^N\frac{z^n}{n}=\frac{s_N}{N}+\sum_{n=1}^{N-1}s_n\Bigl(\frac1n-\frac1{n+1}\Bigr),\tag{12.2}
$$

y el primer término tiende a $0$ mientras la serie converge absolutamente (la dominan $\frac2{\lvert1-z\rvert}\sum(\frac1n-\frac1{n+1})$). La tercera tiene términos de módulo $1/n^2$.

*Singularidad en $1$.* En $D(0,1)$ las sumas son $f_1=\frac1{1-z}$ y $f_2=-\operatorname{Log}(1-z)$ (ambas tienen derivada $\frac1{1-z}$, como las series, y se anulan en $0$). Si $g$ extendiera $f_1$ o $f_2$ a $D(1,r)$, sería continua y acotada cerca de $1$; pero $f_1(x)=\frac1{1-x}$ y $f_2(x)=-\ln(1-x)$ no lo están cuando $x\to1^-$. Para la tercera, $f_3'(z)=\sum z^{n-1}/n=-\operatorname{Log}(1-z)/z$ no es acotada cuando $x\to1^-$, y una extensión $g$ tendría $g'=f_3'$ continua, luego acotada, cerca de $1$. $\blacksquare$

∎

En $z=1$ las tres se portan distinto y la singularidad es la misma; y en $z\ne1$ la primera diverge aunque esos puntos son regulares. Mirar dónde converge una serie no dice dónde se acaba la función.

*Diagrama: **Tres series, un solo radio, tres comportamientos en $\lvert z\rvert=1$.** Tabla con una fila por serie: $\sum z^n$ (las sumas parciales en $z=e^{2\pi i/5}$ dan vueltas alrededor de $1/(1-z)$ sin acercarse), $\sum z^n/n$ (espiral que converge a $-\operatorname{Log}(1-z)$) y $\sum z^n/n^2$ (converge enseguida). Para cada una: dónde converge en el círculo, la función que suma y su singularidad, que es siempre $z=1$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#12-diagrama-4))

> **Laboratorio interactivo: Lado a lado, Σ zⁿ, Σ zⁿ/n y Σ zⁿ/n² sobre |z| = 1: mira dónde converge cada una y dónde está la singularidad**
>
> Mueve $z$ sobre el círculo y sube $N$. Cada cuadro dibuja el camino de las sumas parciales $S_0,S_1,\dots,S_N$ en el plano: en la primera serie dan vueltas alrededor de $1/(1-z)$ (el círculo verde) sin converger a nada; en la segunda, una espiral que converge a $-\operatorname{Log}(1-z)$ lentamente; en la tercera, converge pronto. Con $z=-1$ los límites son $-\ln2=-0{,}693147$ y $-\pi^2/12=-0{,}822467$. Con el botón $z=1$ la segunda es la serie armónica, que crece como $\ln N$, y las tres funciones son singulares allí aunque la tercera converja.
>
> Mueve el punto z sobre la circunferencia |z| = 1 y sube N. Cada cuadro dibuja las sumas parciales S_0, S_1, …, S_N de una serie en ese punto. En verde, el valor al que tienden (si lo hacen) o el centro de la circunferencia que recorren; la función 1/(1 − z) y sus integrales sucesivas −Log(1 − z) y Li_2(z) valen eso en todo punto z ≠ 1 de la circunferencia.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#12-lab-3

### Frontera natural: cuando el círculo entero bloquea

A veces el círculo entero es una barrera.

**Definición 12.10** (frontera natural). La circunferencia $\lvert z\rvert=R$ es la **frontera natural** (*natural boundary*) de $f=\sum a_nz^n$ si todos sus puntos son singulares.

Entonces $f$ no se extiende a ninguna región $\Omega\supsetneq D(0,R)$: una región conexa así contiene un punto del círculo (si no, $\Omega\cap D(0,R)$ y $\Omega\setminus\overline D(0,R)$ la separarían), y ese punto sería regular. Tampoco se sale a lo largo de un camino: la cadena de discos se detiene en el círculo. Los ejemplos típicos son las **series lacunares** (*lacunary series*), con casi todos los coeficientes nulos.

**Teorema 12.11** (Hadamard sobre las lagunas (se enuncia)). Si $f(z)=\sum_{k\ge0}c_kz^{n_k}$ tiene radio $1$ y existe $q>1$ con $n_{k+1}/n_k\ge q$ para todo $k$, entonces la circunferencia $\lvert z\rvert=1$ es la frontera natural de $f$.

Es el teorema de las lagunas de Hadamard (1892); la [entrada de Wikipedia](https://en.wikipedia.org/wiki/Lacunary_function) da referencias. El caso más simple se demuestra en un párrafo.

**Proposición 12.12** (Σ z^(2ⁿ) tiene frontera natural). La serie $f(z)=\sum_{n\ge0}z^{2^n}$ tiene radio $1$ y la circunferencia unidad es su frontera natural.

**Demostración · [Proposición 12.12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#vc12-2n).** Los coeficientes son $0$ o $1$, infinitos iguales a $1$: por Cauchy-Hadamard, $R=1$. Para $0<r<1$, $f(r)$ tiene términos positivos y, fijo $N$, $f(r)\ge\sum_{n<N}r^{2^n}\to N$ cuando $r\to1^-$: **$f(r)\to+\infty$**.

Sea $\zeta^{2^m}=1$. Para $n\ge m$, $\zeta^{2^n}=1$ y

$$
f(\rho\zeta)=\sum_{n<m}(\rho\zeta)^{2^n}+\sum_{n\ge m}\rho^{2^n}=S_m(\rho\zeta)+f\bigl(\rho^{2^m}\bigr),\tag{12.3}
$$

con $S_m$ una suma finita, acotada. Como $\rho^{2^m}\to1^-$, $\lvert f(\rho\zeta)\rvert\to\infty$. Si $\zeta$ fuera regular, con $g$ holomorfa en $D(\zeta,r)$, $g$ sería acotada cerca de $\zeta$ y también $f(\rho\zeta)=g(\rho\zeta)$: contradicción. El conjunto de los puntos regulares es abierto, así que el de los singulares es cerrado; contiene las raíces de orden $2^m$ (los ángulos $2\pi j/2^m$), que son densas, y es todo el círculo. $\blacksquare$

∎

*Diagrama: **La frontera natural de $\sum z^{2^n}$.** A la izquierda, el disco unidad con el coloreado de dominio de la suma de $26$ términos: cerca del borde los colores se vuelven caóticos, y fuera del círculo no hay nada porque la serie no converge. A la derecha, $f(\rho)$ sobre el radio real en escala de $1-\rho=10^{-x}$: $3{,}02$ con $\rho=0{,}9$, $12{,}95$ con $0{,}9999$ y $19{,}60$ con $0{,}999999$; cada vez que $1-\rho$ se divide entre $10$, $f$ crece unos $3{,}3$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#12-diagrama-5))

> **Laboratorio interactivo: La serie Σ z^(2ⁿ) en su círculo: mira la frontera natural que no se puede cruzar**
>
> Elige una dirección $\zeta=e^{i\theta}$ con $\theta=2\pi j/256$ y acerca el punto $\rho\zeta$ al círculo con el deslizador de $x$ ($1-\rho=10^{-x}$). A la izquierda, el disco coloreado; a la derecha, $\lvert f(\rho\zeta)\rvert$: crece sin cota en toda dirección, como dice la ecuación [(12.3)](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#eq:vc12-2n), con la cola $f(\rho^{2^m})$ separada en la lectura. Con $\zeta=1$ y $\rho=0{,}9999$, $f=12{,}954995$. Como las direcciones con $\zeta^{2^m}=1$ son densas, no hay arco por donde salir.
>
> Elige una dirección ζ = e^iθ y acerca el punto ρζ al círculo. En las direcciones θ = 2πj/256 (raíces 2^m-ésimas de la unidad) el módulo de f crece sin cota: ahí f no puede extenderse. Las direcciones así son densas en el círculo, y por eso no hay arco por donde salir.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#12-lab-4

## Continuación a lo largo de caminos y el teorema de monodromía

Un camino continuo $\gamma:[0,1]\to\mathbb C$ marca por dónde se avanza.

**Definición 12.13** (continuación a lo largo de un camino). Sea $(f_0,D_0)$ un elemento con $D_0$ centrado en $\gamma(0)$. Una **continuación a lo largo de $\gamma$** es una familia $(f_t,D_t)_{t\in[0,1]}$, con $D_t$ un disco centrado en $\gamma(t)$ y $f_t$ holomorfa en $D_t$, tal que (i) el elemento en $t=0$ es el dado y (ii) para cada $t_0$ existe $\delta>0$ con: si $\lvert t-t_0\rvert<\delta$, entonces $\gamma(t)\in D_{t_0}$ y $f_t=f_{t_0}$ en $D_t\cap D_{t_0}$.

La condición (ii) dice que cada elemento es continuación directa de sus vecinos; una cadena de discos es una discretización (y viceversa, por compacidad). Hay a lo sumo una.

**Teorema 12.14** (unicidad a lo largo de un camino). Si $(f_t,D_t)$ y $(g_t,E_t)$ son dos continuaciones a lo largo de $\gamma$ del mismo elemento inicial, entonces para todo $t$ se cumple $f_t=g_t$ en un entorno de $\gamma(t)$.

**Demostración · [Teorema 12.14](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#vc12-unicidad-camino).** Sea $T$ el conjunto de $t$ con $f_t=g_t$ en un entorno de $\gamma(t)$. $0\in T$ por hipótesis.

*Abierto.* Sea $t_0\in T$, con $f_{t_0}=g_{t_0}$ en un disco $U$ alrededor de $\gamma(t_0)$. Con el $\delta$ de (ii) para las dos familias y $\gamma(t)\in U$, el abierto $D_t\cap D_{t_0}\cap E_t\cap E_{t_0}\cap U$ contiene a $\gamma(t)$ y ahí $f_t=f_{t_0}=g_{t_0}=g_t$.

*Cerrado.* Sea $t_n\in T$, $t_n\to t_0$. Para $n$ grande, $\gamma(t_n)\in D_{t_0}\cap E_{t_0}$, $f_{t_n}=f_{t_0}$ y $g_{t_n}=g_{t_0}$ en las intersecciones, y $f_{t_n}=g_{t_n}$ cerca de $\gamma(t_n)$: luego $f_{t_0}=g_{t_0}$ en un abierto no vacío del convexo $D_{t_0}\cap E_{t_0}$, y por la identidad en todo él, entorno de $\gamma(t_0)$.

Como $[0,1]$ es conexo, $T=[0,1]$. $\blacksquare$

∎

Existir es otra cosa: puede romperse (una singularidad sobre el camino, una frontera natural). Y aunque exista, dos caminos con los mismos extremos pueden llegar a elementos distintos. ¿Cuándo no?

**Definición 12.15** (caminos homótopos). Dos caminos $\gamma_0,\gamma_1:[0,1]\to\Omega$ con los mismos extremos $a$ y $b$ son **homótopos** (*homotopic*) en $\Omega$ si existe $H:[0,1]^2\to\Omega$ continua con $H(0,\cdot)=\gamma_0$, $H(1,\cdot)=\gamma_1$, $H(s,0)=a$ y $H(s,1)=b$: una deformación sin soltar los extremos ni salirse de $\Omega$. Cada $\gamma_s=H(s,\cdot)$ es un camino de $a$ a $b$.

*Diagrama: **Homótopos y no homótopos.** A la izquierda, una región sin agujeros: los caminos $\gamma_0$ (arriba) y $\gamma_1$ (abajo) se deforman uno en otro por los caminos punteados $\gamma_s$, y la continuación da el mismo elemento en $b$. A la derecha, la región tiene un agujero (una singularidad $s$): los caminos que pasan por un lado y por el otro no se deforman sin cruzar el agujero, y la continuación puede dar dos elementos distintos en $b$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#12-diagrama-6))

**Teorema 12.16** (teorema de monodromía). Sea $\Omega$ abierto, $(f,D)$ un elemento centrado en $a\in\Omega$ y $H$ una homotopía en $\Omega$ entre $\gamma_0$ y $\gamma_1$, de $a$ a $b$. Si $f$ admite continuación a lo largo de **cada** camino $\gamma_s$, entonces las continuaciones a lo largo de $\gamma_0$ y de $\gamma_1$ terminan con la misma función cerca de $b$.

La idea: si se deforma un poquito el camino, los mismos discos siguen sirviendo y el resultado no cambia; y lo que no cambia localmente en $s$ no cambia en $[0,1]$, que es conexo.

*Diagrama: **El esquema de la demostración de monodromía,** en cinco pasos: (1) la homotopía $\gamma_s$ y la existencia de la continuación en cada una; (2) una cadena finita de discos a lo largo de $\gamma_{s_0}$, por compacidad; (3) para $s$ cercano a $s_0$, $\gamma_s$ cabe en los mismos discos; (4) la misma cadena continúa $f$ a lo largo de $\gamma_s$ y, por unicidad, es *la* continuación: mismo elemento final; (5) el elemento final es localmente constante en $s$, luego constante. A la derecha, dos caminos cercanos dentro de una cadena.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#12-diagrama-7))

**Demostración · [Teorema 12.16](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#vc12-monodromia).** Sea $e(s)$ la función con que termina, cerca de $b$, la continuación a lo largo de $\gamma_s$ (única por el [Teorema 12.14](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#vc12-unicidad-camino)). Se prueba que $e$ es localmente constante.

*Una cadena para $\gamma_{s_0}$.* Por (ii) y la compacidad de $[0,1]$ (número de Lebesgue) hay una partición $0=t_0<\dots<t_n=1$ y elementos $(g_j,E_j)$ de la continuación con $\gamma_{s_0}([t_{j-1},t_j])\subset E_j$. Cada $g_j$ y $g_{j+1}$ coinciden cerca de $\gamma_{s_0}(t_j)$, luego en todo el convexo $E_j\cap E_{j+1}$, y $g_1=f$ cerca de $a$.

*Los mismos discos sirven para $\gamma_s$ cercano.* Cada $\gamma_{s_0}([t_{j-1},t_j])$ es compacto dentro del abierto $E_j$, a distancia $\eta_j>0$ de su complemento. Como $H$ es uniformemente continua, existe $\varepsilon>0$ tal que $\lvert s-s_0\rvert<\varepsilon$ da $\gamma_s([t_{j-1},t_j])\subset E_j$ para todo $j$.

*La misma cadena continúa $f$ a lo largo de $\gamma_s$.* Los elementos $(g_j,\,D'_t)$, con $D'_t\subset E_j$ un disco centrado en $\gamma_s(t)$ para $t\in[t_{j-1},t_j]$, cumplen la definición (porque $g_j=g_{j+1}$ en $E_j\cap E_{j+1}$) y parten de $f$. Por unicidad son *la* continuación, y terminan en $g_n$, que no depende de $s$. Luego $e(s)=g_n$ si $\lvert s-s_0\rvert<\varepsilon$.

Una función localmente constante en $[0,1]$ es constante: $e(0)=e(1)$. $\blacksquare$

∎

De aquí sale la afirmación que se esperaba: en una región sin agujeros no hay ambigüedad.

**Corolario 12.17** (una función continuable sin obstáculos es univaluada). Si $\Omega$ es **simplemente conexa** (*simply connected*: dos caminos cualesquiera con los mismos extremos son homótopos; el [cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html) lo relaciona con la homología) y $f$ se puede continuar a lo largo de todo camino de $\Omega$ que parte de $a$, existe **una** función holomorfa $F$ en $\Omega$ que coincide con $f$ cerca de $a$.

Se define $F(b)$ como el valor de la continuación a lo largo de cualquier camino de $a$ a $b$ (bien definido por la monodromía); es holomorfa porque cerca de cada $b$ coincide con un elemento de la cadena. El caso contrario es el logaritmo: $\mathbb C\setminus\{0\}$ tiene un agujero y el camino que lo rodea cambia el valor. Se calcula exacto: con $\gamma(t)=e^{2\pi it}$ y el elemento $(\operatorname{Log},D(1,1))$ en $t=0$, los elementos

$$
f_t(z)=2\pi it+\operatorname{Log}\bigl(z\,e^{-2\pi it}\bigr),\qquad z\in D(e^{2\pi it},1),\tag{12.4}
$$

forman una continuación a lo largo de $\gamma$ (el cociente $ze^{-2\pi it}$ cae en $D(1,1)$, donde $\operatorname{Log}$ es holomorfa) que en $t=1$ es $\operatorname{Log}z+2\pi i$: el valor $\operatorname{Log}1=0$ pasó a $2\pi i$, como en el laboratorio 2.

## Funciones multivaluadas, puntos y líneas de ramificación

El cap. 5 elegía un corte y obtenía una función. Con la continuación se define *multivaluada* sin cortes.

**Definición 12.18** (función analítica completa y función multivaluada). La **función analítica completa** (*complete analytic function*, de Weierstrass) generada por un elemento $(f,D)$ es el conjunto de todos los elementos que se obtienen continuando $f$ a lo largo de todos los caminos posibles. Es **multivaluada** (*multivalued*) cuando la continuación a lo largo de algún lazo cerrado (que vuelve al punto de partida) regresa con un elemento distinto: la **monodromía** de ese lazo.

Los puntos y los cortes son los del [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html); aquí se leen con la monodromía. Un **punto de ramificación** (*branch point*, [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#vc05-ramif)) es un $c$ tal que un lazo pequeño alrededor tiene monodromía no trivial; una **línea de ramificación** o corte (*branch cut*, [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#vc05-corte)) es una curva que se retira para que ningún lazo del resto rodee a un solo punto de ramificación. Una regla calcula la monodromía de cualquier lazo.

**Proposición 12.19** (monodromía por índices). Sean $c_1,\dots,c_m$ puntos distintos y $\lambda$ un lazo cerrado en $\mathbb C\setminus\{c_1,\dots,c_m\}$ con índices $n_j=n(\lambda,c_j)$ ([cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html)). La continuación a lo largo de $\lambda$ de un elemento de $\sum_j\alpha_j\log(z-c_j)$ le **suma** $2\pi i\sum_j\alpha_jn_j$, y la de un elemento de $\prod_j(z-c_j)^{\beta_j}=\exp\bigl(\sum_j\beta_j\log(z-c_j)\bigr)$ lo **multiplica** por $\exp\bigl(2\pi i\sum_j\beta_jn_j\bigr)$.

**Demostración · [Proposición 12.19](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#vc12-regla).** Basta un logaritmo $\log(z-c)$ y un lazo $\lambda:[0,1]\to\mathbb C\setminus\{c\}$; el resto es suma y exponencial. Existe $\theta(t)$ continua con $\lambda(t)-c=\lvert\lambda(t)-c\rvert e^{i\theta(t)}$ (se levanta el argumento trozo a trozo). Con $L=\ln\lvert\lambda-c\rvert+i\theta$ se tiene $e^L=\lambda-c$, $L'=\lambda'/(\lambda-c)$ y $n(\lambda,c)=\frac1{2\pi i}\oint_\lambda\frac{dz}{z-c}=\frac{L(1)-L(0)}{2\pi i}$. Los elementos

$$
f_t(z)=L(t)+\operatorname{Log}\frac{z-c}{\lambda(t)-c},\qquad z\in D\bigl(\lambda(t),\lvert\lambda(t)-c\rvert\bigr),
$$

son una continuación a lo largo de $\lambda$ (el cociente cae en $D(1,1)$) que empieza en una determinación de $\log(z-c)$ y termina en esa más $L(1)-L(0)=2\pi i\,n$. Para el producto se exponencia. $\blacksquare$

∎

La [(12.4)](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#eq:vc12-log-vuelta) es el caso $c=0$, $n=1$.

**Ejemplo 12.20** (√(z(z−1)) y Log(z/(z−1))). Para $F=\sqrt{z(z-1)}=z^{1/2}(z-1)^{1/2}$ la regla da el factor $(-1)^{n_0+n_1}$: un lazo alrededor de uno solo cambia el signo; alrededor de los dos, no. Para $G=\operatorname{Log}z-\operatorname{Log}(z-1)$, un lazo alrededor de $0$ suma $2\pi i$, alrededor de $1$ resta $2\pi i$ y alrededor de ambos suma $0$. Entonces **ambas son univaluadas en $\mathbb C\setminus[0,1]$**: un lazo que no corta a $[0,1]$ tiene el mismo índice respecto a $0$ y a $1$ (el índice es constante sobre el conexo $[0,1]$ que no corta al lazo, [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html)), así que $n_0=n_1$. Una rama de $F$ es $z\sqrt{1-1/z}$ con la raíz principal, que vale $\sqrt2=1{,}414214$ en $z=2$.

*Diagrama: **Tabla de monodromía.** Los tres lazos $\lambda_0$, $\lambda_1$ (alrededor de $0$ y de $1$) y $\lambda_{01}$ (alrededor de los dos), y cinco funciones: $\operatorname{Log}z$ ($+2\pi i$ en $0$, nada en $1$, $+2\pi i$ en ambos), $\sqrt z$ (signo en $0$), $\sqrt{z(z-1)}$ (signo en cada punto, nada en ambos), $\operatorname{Log}\frac z{z-1}$ ($+2\pi i$, $-2\pi i$ y $0$) y $e^{1/z}$ (nunca cambia). Las celdas donde el valor cambia, en naranja.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#12-diagrama-8))

**Observación 12.21** (La galería). $\operatorname{Log}z$ y $\sqrt z$ (rama principal, cap. 5) vuelven como los ejemplos de monodromía $+2\pi i$ y $-1$. $e^{1/z}$ (cap. 9) es el contraste: singularidad esencial en $0$ y univaluada en $\mathbb C\setminus\{0\}$, así que el origen **no** es de ramificación. Fallar en un punto y cambiar de valor al rodearlo son fenómenos distintos.

La **superficie de Riemann** (*Riemann surface*) del [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html) tiene así una definición intrínseca: el espacio de los elementos de la función analítica completa, donde la función es una sola.

## La función gamma en todo el plano y la zeta de Riemann (enunciado)

La gamma y la zeta de Riemann se definen en un semiplano, y casi todo lo que se hace con ellas ocurre donde esa definición no existe.

**Definición 12.22** (la función gamma). Para $\operatorname{Re}z>0$, la **función gamma** (*gamma function*) de Euler es

$$
\Gamma(z)=\int_0^\infty t^{z-1}e^{-t}\,dt,\qquad t^{z-1}=e^{(z-1)\ln t}.\tag{12.5}
$$

Converge absolutamente ($\lvert t^{z-1}e^{-t}\rvert=t^{x-1}e^{-t}$, integrable en $0$ si $x>0$) y es holomorfa: es el límite uniforme sobre compactos de las $\Gamma_n(z)=\int_{1/n}^nt^{z-1}e^{-t}dt$, enteras, y vale el teorema de Weierstrass del [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html). El [cap. 13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html) lo trata en general. Su propiedad central es una **ecuación funcional** (*functional equation*): una relación entre los valores de la función en puntos distintos.

**Proposición 12.23** (ecuación funcional). Para $\operatorname{Re}z>0$, $\Gamma(z+1)=z\,\Gamma(z)$. Como $\Gamma(1)=\int_0^\infty e^{-t}dt=1$, queda $\Gamma(n+1)=n!$ para $n\in\mathbb N$.

**Demostración · [Proposición 12.23](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#vc12-ec-funcional).** Por partes en $[\epsilon,T]$: $\int_\epsilon^Tt^ze^{-t}dt=\bigl[-t^ze^{-t}\bigr]_\epsilon^T+z\int_\epsilon^Tt^{z-1}e^{-t}dt$. Los términos de borde tienden a $0$ cuando $\epsilon\to0$, $T\to\infty$ ($\lvert t^ze^{-t}\rvert=t^xe^{-t}$, $x>0$) y queda $\Gamma(z+1)=z\Gamma(z)$. Para $n$ entero, $\Gamma(n+1)=n\Gamma(n)=\dots=n!\,\Gamma(1)$. $\blacksquare$

∎

La ecuación $\Gamma(z)=\Gamma(z+1)/z$ no necesita la integral: *define* $\Gamma$ a la izquierda, franja a franja.

**Teorema 12.24** (continuación de Γ y sus polos). $\Gamma$ se extiende a una función holomorfa en $\mathbb C\setminus\{0,-1,-2,\dots\}$, de manera única, con $\Gamma(z+1)=z\Gamma(z)$ en todo punto. Tiene un polo simple en cada $-n$ ($n=0,1,2,\dots$) con residuo $(-1)^n/n!$. No tiene otros polos.

**Demostración · [Teorema 12.24](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#vc12-gamma-continuacion).** Para $k\ge1$ se define, en la región $U_k=\{\operatorname{Re}z>-k\}\setminus\{0,-1,\dots,-(k-1)\}$,

$$
\Gamma_k(z)=\frac{\Gamma(z+k)}{z(z+1)\cdots(z+k-1)}.\tag{12.6}
$$

Como $\operatorname{Re}(z+k)>0$, el numerador es holomorfo, y el denominador solo se anula en los puntos quitados: $\Gamma_k$ es holomorfa en $U_k$. En $\operatorname{Re}z>0$, aplicar $k$ veces la ecuación funcional da $\Gamma(z+k)=z(z+1)\cdots(z+k-1)\Gamma(z)$, es decir $\Gamma_k=\Gamma$: cada $\Gamma_k$ es una continuación de la integral. Dos de ellas, $\Gamma_k$ y $\Gamma_{k+1}$, son holomorfas en la región $U_k\subset U_{k+1}$ y coinciden en $\operatorname{Re}z>0$; por el [Teorema 12.2](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#vc12-unicidad) coinciden en todo $U_k$. Así las $\Gamma_k$ se pegan en una sola función holomorfa en $\mathbb C\setminus\{0,-1,-2,\dots\}$, que es una región (el plano sin un conjunto discreto y cerrado), y la unicidad de la extensión es otra vez el [Teorema 12.2](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#vc12-unicidad). La ecuación funcional vale en todo punto: $\Gamma(z+1)$ y $z\Gamma(z)$ son holomorfas en esa región y coinciden en $\operatorname{Re}z>0$.

*Polos.* Cerca de $z=-n$, $\Gamma(z)=\Gamma(z+n+1)/[z(z+1)\cdots(z+n)]$: el numerador vale $\Gamma(1)=1$ en $-n$ y el denominador tiene un cero simple con el factor restante $(-n)(-n+1)\cdots(-1)=(-1)^nn!$. Luego $(z+n)\Gamma(z)\to(-1)^n/n!$. $\blacksquare$

∎

Con esto se calculan valores fuera del semiplano. $\Gamma(\tfrac12)=2\int_0^\infty e^{-u^2}du=\sqrt\pi=1{,}772454$ (integral gaussiana, de [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html)), y por $\Gamma(z)=\Gamma(z+1)/z$,

$$
\Gamma\bigl(-\tfrac12\bigr)=\frac{\Gamma(\frac12)}{-\frac12}=-2\sqrt\pi=-3{,}544908,\qquad \Gamma\bigl(-\tfrac32\bigr)=\frac{\Gamma(-\frac12)}{-\frac32}=\frac{4\sqrt\pi}{3}=2{,}363272.\tag{12.7}
$$

**Observación 12.25** (La galería). $\Gamma(z)$ entra aquí: polos simples en $0,-1,-2,\dots$ con residuo $(-1)^n/n!$ y ninguna otra singularidad. Vuelve en el [cap. 13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html) (integral de contorno) y en el [cap. 14](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html) (Stirling).

*Diagrama: **$\Gamma$ franja a franja.** El coloreado de dominio de $\Gamma$ entre $\operatorname{Re}z=-5$ y $3$ y $\operatorname{Im}z=\pm3$. La franja $0$ ($\operatorname{Re}z>0$) es donde vale la integral de Euler; cada franja de ancho $1$ a su izquierda se obtiene de la anterior con $\Gamma(z)=\Gamma(z+1)/z$. Los polos $0,-1,-2,-3,-4$ (círculos naranjas) y sus residuos $1,-1,\tfrac12,-\tfrac16,\tfrac1{24}$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#12-diagrama-9))

> **Laboratorio interactivo: Extiende Γ franja a franja con Γ(z) = Γ(z + 1)/z y mira aparecer los polos en 0, −1, −2…**
>
> Con $k=0$ solo está pintada la franja $\operatorname{Re}z>0$, donde $\Gamma$ es la integral de Euler (el resto está en gris, sin definir). Cada unidad que subes a $k$ extiende una franja a la izquierda con la ecuación funcional, y en el eje real la gráfica de la parte nueva aparece con su polo. Arrastra $z$ por el plano: la lectura dice en qué franja está, cuántas veces hubo que dividir y cuánto vale $\Gamma$. Con $z=-\tfrac12$ y $k=1$, $\Gamma=-3{,}544908$; con $z=-\tfrac32$ hace falta $k=2$ y da $2{,}363272$. Con $z=i$, $\lvert\Gamma(i)\rvert^2=0{,}272029$.
>
> La integral de Euler define Γ solo con Re z > 0 (franja 0). Cada franja nueva se obtiene de la anterior con Γ(z) = Γ(z + 1)/z: sube k para extender. Arrastra el punto z, o usa los deslizadores, y mira en la lectura cuántas veces hubo que dividir.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#12-lab-5

Se enuncia además la **fórmula de reflexión** $\Gamma(z)\Gamma(1-z)=\pi/\operatorname{sen}\pi z$, válida en todo el plano; se demuestra en el [cap. 13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-reflexion) con la función beta y el ojo de cerradura del [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html). Da $\lvert\Gamma(i)\rvert^2=\pi/\operatorname{senh}\pi=0{,}272029$ (ejercicio 8).

### La zeta de Riemann (se enuncia)

La **función zeta de Riemann** (*Riemann zeta function*) es, para $\operatorname{Re}s>1$,

$$
\zeta(s)=\sum_{n\ge1}\frac1{n^s}=\sum_{n\ge1}e^{-s\ln n},\tag{12.8}
$$

una **serie de Dirichlet** (*Dirichlet series*, una suma de términos $a_n\,n^{-s}$) que converge absolutamente y es holomorfa en el semiplano (Weierstrass). El resultado central se enuncia con referencia; su estudio es de [Teoría de números analítica](https://aaramirez.github.io/mate-teoria-de-numeros-analitica/temario.html), que explica por qué esta función gobierna a los primos.

**Teorema 12.26** (continuación de ζ (se enuncia)). $\zeta$ se extiende a una función holomorfa en $\mathbb C\setminus\{1\}$, con un polo simple en $s=1$ de residuo $1$, y cumple la ecuación funcional $\zeta(s)=2^s\pi^{s-1}\operatorname{sen}(\pi s/2)\,\Gamma(1-s)\,\zeta(1-s)$ (Riemann, 1859).

Las demostraciones están en los libros de Titchmarsh y de Edwards sobre la zeta y en la DLMF (*Digital Library of Mathematical Functions*, biblioteca digital de funciones matemáticas), [§25.5](https://dlmf.nist.gov/25.5). La idea: para $\operatorname{Re}s>1$,

$$
\zeta(s)=\frac s{s-1}-s\int_1^\infty\frac{\{x\}}{x^{s+1}}\,dx,\tag{12.9}
$$

con $\{x\}$ la parte fraccionaria; la integral es holomorfa para $\operatorname{Re}s>0$, lo que extiende $\zeta$ ahí con el polo de $s/(s-1)$ (ejercicio 7). El resto sale de la ecuación funcional.

Los valores son a veces inesperados: $\zeta(0)=-\tfrac12$, $\zeta(-1)=-\tfrac1{12}$, $\zeta(-2)=0$ (los ceros **triviales**, *trivial zeros*, están en $-2,-4,-6,\dots$). Los **no triviales** (*non-trivial*) están en $0<\operatorname{Re}s<1$; el primero es $\tfrac12+14{,}134725\,i$. La **hipótesis de Riemann** (*Riemann hypothesis*) afirma que todos tienen $\operatorname{Re}s=\tfrac12$; sigue sin demostrar. Y «$1+2+3+\dots=-\tfrac1{12}$» es un abuso: esa serie diverge; lo que vale $-\tfrac1{12}$ es $\zeta(-1)$, el valor de la continuación.

*Diagrama: **Mapa de $\zeta$.** El plano $s$ en tres regiones y una recta: $\operatorname{Re}s>1$ (la serie de Dirichlet converge), la franja crítica $0<\operatorname{Re}s<1$ (solo la continuación; los ceros no triviales, el primero en $\tfrac12+14{,}134725i$), la recta $\operatorname{Re}s=1$, aparte, que contiene el polo $s=1$, y $\operatorname{Re}s\le0$ (la ecuación funcional relaciona $s$ con $1-s$; ceros triviales en $-2,-4,-6$ y los valores $\zeta(0)=-\tfrac12$, $\zeta(-1)=-\tfrac1{12}$).* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#12-diagrama-10))

### Práctica (en la terminal): Γ y ζ donde no converge su definición

Vas a evaluar $\Gamma$ y $\zeta$ con `mpmath` donde la integral de Euler y la serie de Dirichlet no existen, y a dibujar su coloreado de dominio con `coloreado.py`. Trabaja en la carpeta `compleja` del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), con el entorno activado:

```
# Windows
cd $HOME\compleja
.venv\Scripts\activate

# macOS y Linux
cd ~/compleja
source .venv/bin/activate
```

1. Guarda este programa como `gamma_zeta.py` y ejecútalo con `python gamma_zeta.py`. Tarda unos veinte segundos porque `mpmath` evalúa punto por punto.

```
"""Gamma y zeta fuera de donde converge su definicion, y su coloreado de dominio.

Uso: python gamma_zeta.py     (necesita coloreado.py del cap. 1 en la carpeta)
"""
import numpy as np
import matplotlib.pyplot as plt
import mpmath as mp
from coloreado import colorear

mp.mp.dps = 20

print("1) Gamma donde la integral de Euler no existe (Re z <= 0)")
for z in (0.5, -0.5, -1.5, 1j):
    print(f"   Gamma({z}) = {mp.nstr(mp.gamma(z), 10)}")
print(f"   |Gamma(i)|^2 = {mp.nstr(abs(mp.gamma(1j))**2, 8)}   pi/senh(pi) = {mp.nstr(mp.pi / mp.sinh(mp.pi), 8)}")

print("2) Residuos de Gamma en los polos: (z + n)*Gamma(z) cuando z -> -n")
for n in range(4):
    eps = mp.mpf(10) ** -12
    print(f"   n = {n}:  {mp.nstr(eps * mp.gamma(-n + eps), 8)}   (-1)^n/n! = {mp.nstr((-1)**n / mp.factorial(n), 8)}")

print("3) zeta(s): la serie de Dirichlet contra el valor de la continuacion")
parcial = sum(n ** 1.0 for n in range(1, 1001))
print(f"   suma de n, n <= 1000: {parcial:.0f}        zeta(-1) = {mp.nstr(mp.zeta(-1), 10)}")
for s in (2, 0, -1, -2):
    print(f"   zeta({s}) = {mp.nstr(mp.zeta(s), 10)}")
print(f"   zeta(1 + 1e-9) = {mp.nstr(mp.zeta(1 + mp.mpf(10) ** -9), 10)}   (el polo en 1, con residuo 1)")
print(f"   zeta(1/2 + 14.134725i) = {mp.nstr(mp.zeta(mp.mpc(0.5, 14.134725)), 5)}   (casi cero)")
for k in (1, 2, 3):
    print(f"   cero {k}: {mp.nstr(mp.zetazero(k), 12)}")

def vect(g):
    def h(z):
        try:
            return complex(g(complex(z)))
        except (ZeroDivisionError, ValueError):
            return complex("nan")
    return np.vectorize(h, otypes=[complex])

fig, ejes = plt.subplots(1, 2, figsize=(11, 5.2))
colorear(vect(mp.gamma), (-5, 3), (-3, 3), n=120, ax=ejes[0], titulo="Γ(z): polos en 0, −1, −2, …")
colorear(vect(mp.zeta), (-6, 3), (-1, 18), n=70, ax=ejes[1], titulo="ζ(s): un polo en 1")
fig.tight_layout()
plt.savefig("gamma_zeta.png", dpi=120)
plt.show()
```

2. Mira la figura `gamma_zeta.png`. En esta máquina la salida de texto fue:

```
1) Gamma donde la integral de Euler no existe (Re z <= 0)
   Gamma(0.5) = 1.772453851
   Gamma(-0.5) = -3.544907702
   Gamma(-1.5) = 2.363271801
   Gamma(1j) = (-0.1549498283 - 0.4980156681j)
   |Gamma(i)|^2 = 0.27202905   pi/senh(pi) = 0.27202905
2) Residuos de Gamma en los polos: (z + n)*Gamma(z) cuando z -> -n
   n = 0:  1.0   (-1)^n/n! = 1.0
   n = 1:  -1.0   (-1)^n/n! = -1.0
   n = 2:  0.5   (-1)^n/n! = 0.5
   n = 3:  -0.16666667   (-1)^n/n! = -0.16666667
3) zeta(s): la serie de Dirichlet contra el valor de la continuacion
   suma de n, n <= 1000: 500500        zeta(-1) = -0.08333333333
   zeta(2) = 1.644934067
   zeta(0) = -0.5
   zeta(-1) = -0.08333333333
   zeta(-2) = 0.0
   zeta(1 + 1e-9) = 1000000001.0   (el polo en 1, con residuo 1)
   zeta(1/2 + 14.134725i) = (1.7674e-8 - 1.1102e-7j)   (casi cero)
   cero 1: (0.5 + 14.1347251417j)
   cero 2: (0.5 + 21.0220396388j)
   cero 3: (0.5 + 25.0108575801j)
```

**Qué observar:** `mpmath.gamma` da valores finitos en $-\tfrac12$, $-\tfrac32$ e $i$, donde la integral no converge: coinciden con los de la ecuación funcional ($-2\sqrt\pi$, $\tfrac43\sqrt\pi$), y los residuos con $(-1)^n/n!$. `mpmath.zeta` da $-\tfrac1{12}$ en $-1$ mientras la suma $1+2+\dots+1000$ da $500500$: la serie y la continuación no tienen que ver fuera de $\operatorname{Re}s>1$. Cerca de $s=1$ el valor crece como $1/(s-1)$ ($10^9$ con $1+10^{-9}$) y en $\tfrac12+14{,}134725i$ es casi $0$. En la figura, los polos de $\Gamma$ se leen como los de $1/z$ (una vuelta horaria de colores); en la de $\zeta$, el polo en $1$, el cero cerca de la altura $14{,}13$ y los ceros triviales sobre el eje negativo. Prueba `n=140` en la segunda llamada a `colorear`: sale más fina y tarda más.

> **En la práctica.** **Dónde vive la continuación analítica.** Las bibliotecas numéricas no calculan $\Gamma(z)$ con la integral de Euler: usan la ecuación funcional y la reflexión para llevar el argumento a una zona cómoda y ahí aproximan con series (Lanczos, Stirling). `scipy.special.gamma` y `loggamma` aceptan argumentos complejos; `mpmath.gamma`, `mpmath.zeta` y `mpmath.zetazero` dan precisión arbitraria en todo el plano, y la LMFDB (*L-functions and Modular Forms Database*, base de datos de funciones L y formas modulares) [publica los ceros de la zeta](https://www.lmfdb.org/zeros/zeta/). En física, la **regularización dimensional** (*dimensional regularization*) extiende la dimensión del espacio a un número complejo apoyándose en $\Gamma$ continuada, y el **efecto Casimir** (*Casimir effect*) usa el valor continuado de la zeta. En Lean (*Lean*, un asistente de pruebas: un programa que verifica demostraciones matemáticas paso a paso), `Complex.Gamma` se define con la integral y se extiende por la ecuación funcional ([Mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Analysis/SpecialFunctions/Gamma/Basic.html), la biblioteca de matemáticas de Lean); la zeta es [`riemannZeta`](https://leanprover-community.github.io/mathlib4_docs/Mathlib/NumberTheory/LSeries/RiemannZeta.html).

## Ejercicios

**Ejercicio 12.1** ★☆☆. Calcula $\Gamma(\tfrac72)$ y $\Gamma(-\tfrac52)$ con la ecuación funcional, a partir de $\Gamma(\tfrac12)=\sqrt\pi$.

**Pista.** Sube con $\Gamma(z+1)=z\Gamma(z)$ desde $\tfrac12$; baja con $\Gamma(z)=\Gamma(z+1)/z$ desde $-\tfrac32$ (ver [(12.7)](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#eq:vc12-valores)).

**Solución.** $\Gamma(\tfrac72)=\tfrac52\cdot\tfrac32\cdot\tfrac12\sqrt\pi=\tfrac{15}8\sqrt\pi=3{,}323351$. $\Gamma(-\tfrac52)=\Gamma(-\tfrac32)/(-\tfrac52)=-\tfrac{8\sqrt\pi}{15}=-0{,}945309$.

**Ejercicio 12.2** ★☆☆. Escribe la serie de Taylor de $1/(1-z)$ en $a=-1$, da su radio y úsala para hallar el valor de la continuación en $z=-2$.

**Pista.** $\frac1{1-z}=\frac1{2-(z+1)}=\frac12\cdot\frac1{1-(z+1)/2}$.

**Solución.** $\frac1{1-z}=\sum_{n\ge0}\frac{(z+1)^n}{2^{n+1}}$, con radio $2$ (distancia de $-1$ al polo $1$). El disco $D(-1,2)$ sale de $\mathbb D$: contiene $-2{,}5$, donde la geométrica diverge. En $z=-2$ la serie vale $\sum(-1)^n/2^{n+1}=\tfrac13=\frac1{1-(-2)}$.

**Ejercicio 12.3** ★☆☆. Di cuánto cambia la continuación de $\operatorname{Log}z$ y de $z^{1/3}$ al recorrer una vez, en sentido antihorario, (a) $\lvert z-2\rvert=1$ y (b) $\lvert z-1\rvert=2$.

**Pista.** Usa [Proposición 12.19](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#vc12-regla): ¿cuál es el índice de cada circunferencia respecto a $0$?

**Solución.** (a) No rodea al $0$ ($\lvert0-2\rvert=2>1$): índice $0$ y nada cambia. (b) Rodea al $0$ ($\lvert0-1\rvert=1<2$): índice $1$; $\operatorname{Log}z$ suma $2\pi i$ y $z^{1/3}$ se multiplica por $e^{2\pi i/3}$.

**Ejercicio 12.4** ★★☆. Demuestra que $f(z)=\sum_{n\ge1}z^{n!}$ tiene radio $1$ y que el círculo unidad es su frontera natural. Sigue la demostración de [Proposición 12.12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#vc12-2n).

**Pista.** Si $\zeta^q=1$, entonces $\zeta^{n!}=1$ para todo $n\ge q$.

**Solución.** Los coeficientes son $0$ o $1$, infinitos iguales a $1$: radio $1$. Si $\zeta^q=1$, para $n\ge q$ se tiene $\zeta^{n!}=1$ y $f(\rho\zeta)=\sum_{n<q}(\rho\zeta)^{n!}+\sum_{n\ge q}\rho^{n!}$: una suma acotada más una serie positiva que tiende a $\infty$ cuando $\rho\to1^-$. Como en [Proposición 12.12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#vc12-2n), esos $\zeta$ son singulares; son densos y los singulares forman un cerrado: todo el círculo.

**Ejercicio 12.5** ★★☆. Sea $f(z)=\sum_{n\ge1}\frac{z^n}{n(n+1)}=1+\frac{1-z}z\operatorname{Log}(1-z)$. Demuestra que $z=1$ es singular aunque $f$ sea acotada y continua en el disco cerrado.

**Pista.** Mira $f'$ cerca de $1$: $\frac1{n(n+1)}=\frac1n-\frac1{n+1}$.

**Solución.** Los términos son $\le1/n^2$, así que $\lvert f\rvert\le1$ y la serie converge en el círculo. Derivando la forma cerrada, $f'(z)=\frac{-\operatorname{Log}(1-z)-z}{z^2}$, no acotada cuando $x\to1^-$. Una extensión $g$ a $D(1,r)$ tendría $g'=f'$ en $D(1,r)\cap\mathbb D$ y $g'$ continua en $1$, luego acotada: contradicción.

**Ejercicio 12.6** ★★★. Demuestra que $F(z)=z\sqrt{1-1/z}$ (raíz principal) es holomorfa en $\mathbb C\setminus[0,1]$, que $F^2=z(z-1)$, y calcula $F(2)$ y $F(-1)$. Halla el corte de la raíz principal de $z(z-1)$ aplicada directamente y compáralo.

**Pista.** La raíz principal es holomorfa donde su argumento no está en $(-\infty,0]$. Para la segunda parte, escribe $\operatorname{Im}(z^2-z)$ con $z=x+iy$.

**Solución.** $1-1/z\in(-\infty,0]$ equivale a $z\in(0,1]$, así que $F$ es holomorfa fuera de $[0,1]$, y $F^2=z^2(1-1/z)=z^2-z$. $F(2)=\sqrt2=1{,}414214$ y $F(-1)=-\sqrt2$. La raíz principal de $w=z^2-z$ falla donde $w\in(-\infty,0]$: $\operatorname{Im}w=y(2x-1)=0$ da $y=0$ (con $w=x^2-x\le0$ en $[0,1]$) o $x=\tfrac12$ (con $w=-\tfrac14-y^2<0$). El corte es $[0,1]$ **más toda la recta** $\operatorname{Re}z=\tfrac12$, mucho más largo que el de $F$, porque $\infty$ no es de ramificación.

**Ejercicio 12.7** ★★★. Demuestra [(12.9)](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#eq:vc12-zeta-int) para $\operatorname{Re}s>1$ y deduce que $\zeta$ se extiende a $\operatorname{Re}s>0$ con un polo simple en $s=1$ de residuo $1$.

**Pista.** $n^{-s}=s\int_n^\infty x^{-s-1}dx$. Suma sobre $n$ e intercambia: ¿cuántos $n$ cumplen $n\le x$?

**Solución.** Para $\operatorname{Re}s>1$, $\zeta(s)=s\sum_n\int_n^\infty x^{-s-1}dx=s\int_1^\infty\lfloor x\rfloor x^{-s-1}dx$ (Tonelli, todo converge absolutamente). Con $\lfloor x\rfloor=x-\{x\}$, $s\int_1^\infty x^{-s}dx=\frac s{s-1}$, y queda [(12.9)](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#eq:vc12-zeta-int). La integral de $\{x\}x^{-s-1}$ converge para $\operatorname{Re}s>0$ y es holomorfa por Weierstrass; $\frac s{s-1}=1+\frac1{s-1}$ aporta el polo simple de residuo $1$.

**Ejercicio 12.8** ★★☆. Con la reflexión $\Gamma(z)\Gamma(1-z)=\pi/\operatorname{sen}\pi z$, demuestra que $\lvert\Gamma(i)\rvert^2=\pi/\operatorname{senh}\pi$.

**Pista.** Evalúa en $z=i$ y usa $\Gamma(1-i)=-i\,\Gamma(-i)$ y $\Gamma(\bar z)=\overline{\Gamma(z)}$.

**Solución.** $\operatorname{sen}(\pi i)=i\operatorname{senh}\pi$, luego $\Gamma(i)\Gamma(1-i)=\frac\pi{i\operatorname{senh}\pi}$. Con $\Gamma(1-i)=-i\,\overline{\Gamma(i)}$ queda $-i\lvert\Gamma(i)\rvert^2=\frac\pi{i\operatorname{senh}\pi}$, es decir $\lvert\Gamma(i)\rvert^2=\frac\pi{\operatorname{senh}\pi}=0{,}272029$.

## Con la IA

### Prompt para la IA: Ponme a prueba con continuaciones

```
Dame una serie de potencias (por ejemplo $\sum z^n/n$ o $\sum z^{n!}$) y yo diré cuál es su radio, qué función suma dentro del disco y si hay puntos del círculo por donde se pueda continuar. Corrige cada paso y dime si confundo «la serie converge en este punto» con «la función es holomorfa en este punto».
```

### Prompt para la IA: Calcula la monodromía conmigo

```
Elige una función multivaluada con dos o tres puntos de ramificación, como $\sqrt{(z-1)(z-2)(z-3)}$ o $\operatorname{Log}\frac{z-1}{z-2}$, y un lazo dibujado con palabras. Yo calcularé los índices respecto a cada punto y lo que cambia la función; tú me dices si el resultado se contradice con un corte posible.
```

## La idea clave

Una función holomorfa en una región queda determinada por sus valores en un abierto: la continuación analítica, si existe, es **única**. Se construye de disco en disco y se rompe en una singularidad o en una **frontera natural**, como la de $\sum z^{2^n}$. La serie en su círculo no dice dónde está la singularidad: $\sum z^n$, $\sum z^n/n$ y $\sum z^n/n^2$ convergen distinto y son singulares en el mismo punto. A lo largo de caminos la continuación es única y el **teorema de monodromía** dice que caminos homótopos dan lo mismo; en una región con agujeros, cada lazo tiene una monodromía que se calcula con los índices. Con eso $\Gamma(z)=\Gamma(z+1)/z$ vive en todo el plano, con polos en $0,-1,-2,\dots$, y $\zeta$ también, con un polo en $1$. **Una función analítica sabe más que su fórmula: sus valores en un pedazo la determinan en todo su dominio.**

## Pruébate

### Pruébate

- **¿Cuántas continuaciones analíticas puede tener una función a una región mayor?**
  Respuesta: A lo sumo una: dos extensiones holomorfas que coinciden en un abierto coinciden en toda la región, por la identidad.
- **¿Por qué $F(2)=-1$ para $1/(1-z)$ no es una suma de $1+2+4+\dots$?**
  Respuesta: Esa serie diverge; $-1$ es el valor de la única continuación holomorfa de la geométrica a $\mathbb C\setminus\{1\}$.
- **¿Dónde converge $\sum z^n/n$ en $\lvert z\rvert=1$ y dónde es singular su suma?**
  Respuesta: Converge salvo en $z=1$; su suma $-\operatorname{Log}(1-z)$ es singular solo en $z=1$.
- **¿Por qué el círculo es la frontera natural de $\sum z^{2^n}$?**
  Respuesta: En cada raíz de la unidad de orden potencia de $2$ la serie no está acotada al acercarse radialmente, esas raíces son densas y los singulares forman un cerrado.
- **¿Qué dice el teorema de monodromía?**
  Respuesta: Si $f$ se continúa a lo largo de todos los caminos de una homotopía con extremos fijos, los dos caminos extremos dan la misma función en $b$.
- **¿Cuánto cambian $\operatorname{Log}z$ y $\sqrt z$ al rodear el origen $n$ veces?**
  Respuesta: $\operatorname{Log}z$ suma $2\pi i\,n$ y $\sqrt z$ se multiplica por $(-1)^n$.
- **¿Cuánto vale $\Gamma(-\tfrac12)$ y qué residuo tiene $\Gamma$ en $-3$?**
  Respuesta: $-2\sqrt\pi=-3{,}544908$ y $(-1)^3/3!=-\tfrac16$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la suma de Abel de una serie divergente como $1-1+1-\dots$ y cómo se relaciona con la continuación analítica?
   Pista: busca «Abel summation» y mira qué da $\lim_{x\to1^-}\sum a_nx^n$.
2. ¿Qué es el producto de Euler de $\zeta(s)$ y qué dice sobre los números primos?
   Pista: busca «Euler product Riemann zeta».
3. ¿Cómo se calcula $\zeta$ a gran altura, por ejemplo cerca de $\tfrac12+10^6i$?
   Pista: busca «Riemann-Siegel formula».
4. ¿Qué es la abscisa de convergencia de una serie de Dirichlet general $\sum a_nn^{-s}$ y por qué la región de convergencia es un semiplano?
   Pista: busca «abscissa of convergence Dirichlet series half-plane».
5. ¿Cómo se construye la superficie de Riemann de $\sqrt z$ pegando dos copias del plano cortado, y qué cambia con $\log z$?
   Pista: busca «Riemann surface square root two sheets gluing branch cut».

## Para saber más

### Para saber más

- [Analytic continuation](https://en.wikipedia.org/wiki/Analytic_continuation) · el tema completo, con la gamma y la zeta, en inglés
- [Monodromy theorem](https://en.wikipedia.org/wiki/Monodromy_theorem) · el teorema y su relación con las regiones simplemente conexas, en inglés
- [Natural boundary](https://en.wikipedia.org/wiki/Natural_boundary) · fronteras naturales y ejemplos, en inglés
- [Lacunary function](https://en.wikipedia.org/wiki/Lacunary_function) · series lacunares y el teorema de Hadamard, en inglés
- [Gamma function](https://en.wikipedia.org/wiki/Gamma_function) · propiedades y continuación de la gamma, en inglés
- [Riemann zeta function](https://en.wikipedia.org/wiki/Riemann_zeta_function) · la zeta, su ecuación funcional y sus ceros, en inglés
- [DLMF §5.4, la función gamma](https://dlmf.nist.gov/5.4) · fórmulas de la gamma en la biblioteca de referencia, en inglés
- [DLMF §25.5, la zeta de Riemann](https://dlmf.nist.gov/25.5) · la zeta y su continuación, en inglés
- [mpmath: gamma](https://mpmath.org/doc/current/functions/gamma.html) · la gamma de precisión arbitraria de la práctica, en inglés
- [mpmath: zeta](https://mpmath.org/doc/current/functions/zeta.html) · la zeta, sus ceros y derivadas, en inglés
- [scipy.special.gamma](https://docs.scipy.org/doc/scipy/reference/generated/scipy.special.gamma.html) · la gamma de SciPy con argumentos complejos, en inglés
- [Summation by parts](https://en.wikipedia.org/wiki/Summation_by_parts) · la sumación por partes de la demostración del círculo, en inglés
