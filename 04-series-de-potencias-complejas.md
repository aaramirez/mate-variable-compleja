---
titulo: "Series de potencias en el plano complejo"
curso: "Variable compleja"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Series de potencias en el plano complejo

*Una serie de potencias es un polinomio con infinitos términos, y en el plano complejo se comporta con una limpieza que en la recta real no se ve: converge exactamente dentro de un disco, y ese disco llega hasta la primera singularidad, aunque esté fuera de la recta real. Este capítulo prueba la fórmula de Cauchy-Hadamard (Cauchy-Hadamard formula) para el radio, que toda serie de potencias es una función holomorfa que se deriva y se integra término a término, que sus coeficientes son las derivadas divididas entre n factorial y el teorema de identidad (identity theorem): una serie no nula tiene ceros aislados. Después se multiplican, invierten y componen series, y se explica por qué 1/(1 + x²), tan inofensiva en la recta real, tiene radio 1: sus polos (poles) en ±i.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [capítulo anterior](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html) las funciones eran cocientes de polinomios. Aquí aparecen las que se escriben con infinitos términos, que son casi todas las del curso: $e^z$, $\operatorname{sen}z$, y después todas las holomorfas. La teoría de convergencia de series de potencias reales (criterios de la raíz y del cociente, convergencia uniforme, derivar término a término) está en [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html); aquí se rehace lo imprescindible con $z\in\mathbb C$ y se trabaja lo propio del plano. Los coloreados siguen la convención del [capítulo 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#vc01-coloreado): tono = argumento, brillo = módulo.

## El disco de convergencia (la teoría real está en Sucesiones y series)

> **Imagínalo así.** Una serie de potencias es una linterna fija en el centro $a$: ilumina un disco entero y no un pedazo. Dentro del disco las sumas parciales se acercan a un valor; fuera, se desbocan; en el borde del haz, depende del punto. El radio del haz lo decide lo más cercano que obstruya la luz, y ese obstáculo puede estar fuera de la recta real, en el plano.

**Definición 4.1** (serie de potencias). Una **serie de potencias** (*power series*) con centro $a\in\mathbb C$ y coeficientes $c_n\in\mathbb C$ es $\sum_{n\ge0}c_n(z-a)^n$. Su **radio de convergencia** (*radius of convergence*) es $R=\sup\{r\ge0:\ \lvert c_n\rvert r^n\text{ está acotada}\}\in[0,\infty]$, y su **disco de convergencia** es $D(a,R)$.

*Diagrama: **El disco de convergencia.** A la izquierda, el plano con el centro $a$ y un círculo de radio $R$: dentro, $\lvert z-a\rvert<R$, la serie converge **absolutamente** (*absolutely*: la serie de los módulos converge); fuera, diverge porque los términos no tienden a $0$; sobre el círculo no hay regla general. A la derecha, la fórmula $R=1/\limsup\lvert c_n\rvert^{1/n}$ y cuatro ejemplos: $\sum z^n$ ($R=1$), $\sum z^n/n!$ ($R=\infty$), $\sum n!\,z^n$ ($R=0$) y $\sum 2^nz^n$ ($R=1/2$).* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#04-diagrama-1))

El primer paso es una comparación con la **serie geométrica** (*geometric series*) $\sum q^n$.

**Lema 4.2** (lema de Abel). Si $\lvert c_n\rvert\rho^n\le M$ para todo $n$, entonces $\sum c_n(z-a)^n$ converge absolutamente para $\lvert z-a\rvert<\rho$.

**Demostración · [Lema 4.2](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-abel).** Con $q=\lvert z-a\rvert/\rho<1$, $\lvert c_n(z-a)^n\rvert=\lvert c_n\rvert\rho^nq^n\le Mq^n$, y $\sum Mq^n$ converge. $\blacksquare$

∎

**Teorema 4.3** (Cauchy-Hadamard). Sea $L=\limsup_{n}\lvert c_n\rvert^{1/n}\in[0,\infty]$ (el **límite superior**, *limit superior*) y $R=1/L$ (con $1/0=\infty$ y $1/\infty=0$). Si $\lvert z-a\rvert<R$, la serie converge absolutamente; si $\lvert z-a\rvert>R$, diverge. Además converge **uniformemente** (*uniformly*) en cada disco cerrado $\overline D(a,r)$ con $r<R$, y su suma es continua en $D(a,R)$.

$$
R=\frac1{\limsup_{n\to\infty}\lvert c_n\rvert^{1/n}} .\tag{4.1}
$$

La idea: el límite superior dice cuántos términos son «grandes», y basta comparar con una geométrica por dentro y mostrar que el término general no se anula por fuera.

**Demostración · [Teorema 4.3](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-hadamard).** *Dentro.* Sea $\lvert z-a\rvert<R$, es decir $\lvert z-a\rvert L<1$. Elige $q$ con $\lvert z-a\rvert L<q<1$. Por definición de límite superior, para $n$ grande $\lvert c_n\rvert^{1/n}<q/\lvert z-a\rvert$, o sea $\lvert c_n(z-a)^n\rvert<q^n$, y se compara con $\sum q^n$.

*Fuera.* Si $\lvert z-a\rvert>R$, entonces $\lvert z-a\rvert L>1$, y por la misma definición $\lvert c_n\rvert^{1/n}>1/\lvert z-a\rvert$ para infinitos $n$: allí $\lvert c_n(z-a)^n\rvert>1$. El término general no tiende a $0$ y la serie diverge.

*Uniformidad.* Si $r<R$, la serie $\sum\lvert c_n\rvert r^n$ converge (es el caso «dentro» en un punto con $\lvert z-a\rvert=r$). Como $\lvert c_n(z-a)^n\rvert\le\lvert c_n\rvert r^n$ en $\overline D(a,r)$, el criterio M de Weierstrass da convergencia uniforme ([Sucesiones y series, cap. 7](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html)), y un límite uniforme de polinomios continuos es continuo. $\blacksquare$

∎

Los dos «$R$» son el mismo número. Si $\lvert c_n\rvert r^n\le M$ para todo $n$, entonces $\lvert c_n\rvert^{1/n}\le M^{1/n}/r\to1/r$, así que $L\le1/r$; y si $r<1/L$, elegido $q$ con $rL<q<1$, $\lvert c_n\rvert r^n<q^n\le1$ para $n$ grande, con lo que está acotada. Por eso el supremo de la definición es $1/L$.

*Diagrama: **La demostración de Cauchy-Hadamard.** Siete cajas en columna: las definiciones de $L$ y $R$; el caso de dentro, con $q$ entre $\lvert z-a\rvert L$ y $1$; el término acotado por $q^n$; la comparación con la geométrica (converge); el caso de fuera con infinitos $n$ donde el término pasa de $1$; la divergencia; y la conclusión.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#04-diagrama-2))

**Ejemplo 4.4** (cuatro radios). Con la fórmula [(4.1)](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#eq:vc04-hadamard): $\sum z^n$ tiene $\lvert c_n\rvert^{1/n}=1$ y $R=1$. Para $\sum z^n/n!$, $(n!)^{-1/n}\to0$ y $R=\infty$. Para $\sum n!\,z^n$, $(n!)^{1/n}\to\infty$ y $R=0$ (converge solo en $a$). Para $\sum2^nz^n$, $R=1/2$. Cuando existe $\lim\lvert c_{n+1}/c_n\rvert=L$, ese mismo $L$ es el límite superior de la raíz, y $R=1/L$ (criterio del cociente, de Sucesiones y series).

Con los datos en la mano, hallar un radio es una decisión.

*Diagrama: **Cómo hallar el radio de convergencia.** Si la serie es el desarrollo de una función conocida, el radio es al menos la distancia a la singularidad más cercana, y exactamente esa si la función es $1/q$. Si no, ¿existe $\lim\lvert c_{n+1}/c_n\rvert$? Entonces $R=1/L$. Si faltan coeficientes, se sustituye $w=z^k$ y se vuelve a $z$ con $R=R_w^{1/k}$. Si nada de eso, Cauchy-Hadamard con el límite superior. Al final, se comprueba con un punto dentro y otro fuera.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#04-diagrama-3))

La fórmula manda sobre el disco, pero el borde se queda sin decidir, y ahí viven los problemas finos que el [cap. 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html) retoma: con el mismo $R=1$, $\sum z^n$ no converge en ningún punto del círculo, y $\sum z^n/n^2$ converge en todos.

**Observación 4.5** (La galería). Entra aquí $\dfrac1{1+z^2}$, con **polos** (*poles*) simples en $\pm i$. Su serie en $0$ es la geométrica $\sum(-1)^nz^{2n}$, de radio $1$, aunque en la recta real sea lisa. El laboratorio siguiente la usa con las sumas parciales, y la sección 6 explica por qué.

> **Laboratorio interactivo: Sumas parciales de 1/(1 + z²) en el plano: mira el disco de convergencia chocar con las singularidades en ±i**
>
> Sube $N$ y arrastra $z$. A la izquierda, el coloreado de dominio de la suma parcial $S_N(z)=\sum_{k\le N}(-z^2)^k$; a la derecha, el de $1/(1+z^2)$; abajo, el logaritmo del error en $z$ contra $N$. Con $z=0{,}9$ el error es $0{,}156$, $0{,}0544$ y $0{,}00662$ para $N=5,10,20$. Busca dónde cambia el comportamiento, y mira qué hay en los puntos $\pm i$.
>
> Arrastra el punto z con el ratón o el dedo en cualquiera de los dos cuadros, o usa los deslizadores. El coloreado es el del [capítulo 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html): el tono es el argumento y el brillo, el módulo. La suma parcial llega hasta z^2N.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#04-lab-1

*Diagrama: **La función y dos de sus sumas parciales.** De izquierda a derecha: $1/(1+z^2)$, $S_5$ (hasta $z^{10}$) y $S_{20}$ (hasta $z^{40}$), en el cuadrado $[-2,2]^2$ con el círculo unidad punteado y los polos $\pm i$ en naranja. Dentro del círculo las tres imágenes coinciden; fuera, los polinomios se llenan de ceros y anillos falsos.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#04-diagrama-4))

## Funciones definidas por series de potencias son holomorfas

Lo que ahora importa es que la suma de una serie de potencias es *derivable en $\mathbb C$*, no solo continua. Se necesita que derivar no cambie el radio.

**Lema 4.6** (la derivada y la primitiva no cambian el radio). Las series $\sum c_n(z-a)^n$, $\ \sum n\,c_n(z-a)^{n-1}$ y $\ \sum\frac{c_n}{n+1}(z-a)^{n+1}$ tienen el mismo radio de convergencia (la última es una **primitiva**, *antiderivative*, de la serie).

**Demostración · [Lema 4.6](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-radio-derivada).** Para $z\ne a$, $\sum n c_n(z-a)^{n-1}$ converge si y solo si $\sum nc_n(z-a)^n$ converge (se multiplica por la constante $(z-a)$), y esta última tiene coeficientes $nc_n$. Como $n^{1/n}\to1$, $\limsup\lvert nc_n\rvert^{1/n}=\limsup n^{1/n}\lvert c_n\rvert^{1/n}=\limsup\lvert c_n\rvert^{1/n}$: un factor que tiende a $1$ no cambia el límite superior, finito o infinito. El mismo argumento vale con $1/(n+1)$, pues $(n+1)^{-1/n}\to1$. $\blacksquare$

∎

**Teorema 4.7** (una serie de potencias es holomorfa). Si $f(z)=\sum c_n(z-a)^n$ tiene radio $R>0$, entonces $f$ es holomorfa en $D(a,R)$ y $f'(z)=\sum_{n\ge1}n\,c_n(z-a)^{n-1}$ en todo el disco.

La idea: el cociente incremental de la serie es la serie de los cocientes incrementales de cada término; una cola pequeña uniforme y una parte finita (un polinomio) dan la derivada.

**Demostración · [Teorema 4.7](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-holomorfa).** Se puede suponer $a=0$ (trasladar no cambia la derivabilidad). Fija $z_0$ con $\lvert z_0\rvert<R$ y $r$ con $\lvert z_0\rvert<r<R$. Para $\lvert z\rvert<r$, $z\ne z_0$, sea $q_n(z)=\dfrac{z^n-z_0^n}{z-z_0}=\sum_{k=0}^{n-1}z^kz_0^{n-1-k}$, que cumple $\lvert q_n(z)\rvert\le nr^{n-1}$ y $q_n(z_0)=nz_0^{n-1}$. Entonces

$$
\frac{f(z)-f(z_0)}{z-z_0}-\sum_{n\ge1}n\,c_nz_0^{n-1}=\sum_{n\ge1}c_n\big(q_n(z)-nz_0^{n-1}\big),\tag{4.2}
$$

y cada sumando está acotado por $2n\lvert c_n\rvert r^{n-1}$. Por el [Lema 4.6](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-radio-derivada), $\sum n\lvert c_n\rvert r^{n-1}$ converge ($r<R$): dado $\varepsilon>0$ hay $N$ con $\sum_{n>N}2n\lvert c_n\rvert r^{n-1}<\varepsilon/2$. La parte $n\le N$ de [(4.2)](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#eq:vc04-cociente) es una suma finita de funciones continuas de $z$ que se anula en $z=z_0$ (porque $q_n(z_0)=nz_0^{n-1}$): hay $\delta>0$ con valor absoluto menor que $\varepsilon/2$ si $\lvert z-z_0\rvert<\delta$. Así el lado izquierdo de [(4.2)](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#eq:vc04-cociente) es menor que $\varepsilon$, y $f'(z_0)=\sum nc_nz_0^{n-1}$. $\blacksquare$

∎

*Diagrama: **La demostración de que una serie es holomorfa.** Siete cajas: el punto $z_0$ y el disco de trabajo $r$; la serie derivada con el mismo radio; la cota $\lvert q_n\rvert\le nr^{n-1}$; la cola menor que $\varepsilon/2$ (aquí se usa que la serie derivada converge en $r$); la parte finita (un polinomio, derivable); la suma de las dos partes; y $f'(z_0)=\sum nc_nz_0^{n-1}$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#04-diagrama-5))

**Observación 4.8** (La galería). Entra aquí $e^z=\sum z^n/n!$, que por el [Ejemplo 4.4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-radios) tiene radio $\infty$: es **entera** (*entire*), holomorfa en todo $\mathbb C$, y por el teorema su derivada es $\sum nz^{n-1}/n!=e^z$. Lo mismo vale para $\operatorname{sen}z=\sum(-1)^nz^{2n+1}/(2n+1)!$ y $\cos z=\sum(-1)^nz^{2n}/(2n)!$. Su periodo $2\pi i$ y su geometría son del [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html).

Una serie de potencias convergente es, por lo tanto, una función holomorfa. El recíproco es un teorema profundo: **toda función holomorfa en un disco es igual a su serie de Taylor** en ese disco, y se prueba en el [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) con la fórmula integral de Cauchy. Hasta entonces se llama **analítica** (*analytic*) a una función igual localmente a una serie de potencias, y se distingue de «holomorfa»: lo de este capítulo es la dirección «analítica $\Rightarrow$ holomorfa».

*Diagrama: **Quién prueba qué.** Arriba, la cadena del curso: Goursat y Cauchy en un disco (cap. 6), la fórmula integral (cap. 7), las derivadas de todos los órdenes y Taylor (cap. 7). En el centro, dos flechas entre «serie de potencias convergente» y «función holomorfa en un disco»: la de ida (derivar término a término) es de este capítulo, y la de vuelta (la función es su serie de Taylor) es del cap. 7. Abajo, la consecuencia: las dos clases coinciden.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#04-diagrama-6))

## Diferenciación término a término y la serie de Taylor

Si la suma es holomorfa, su derivada es otra serie con el mismo radio (el [Lema 4.6](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-radio-derivada)), y se puede volver a derivar. De ahí salen todos los coeficientes.

**Corolario 4.9** (los coeficientes son las derivadas). Si $f(z)=\sum c_n(z-a)^n$ en $D(a,R)$, entonces $f$ tiene derivadas de todos los órdenes en el disco, dadas por la derivación término a término, y

$$
c_k=\frac{f^{(k)}(a)}{k!}\qquad(k\ge0).\tag{4.3}
$$

En particular, dos series con el mismo centro que dan la misma función en un entorno de $a$ tienen los mismos coeficientes.

**Demostración · [Corolario 4.9](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-taylor).** Por el [Teorema 4.7](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-holomorfa), $f'$ es la serie $\sum nc_n(z-a)^{n-1}$, que tiene radio $R$ y a la que se aplica de nuevo el teorema; por inducción, $f^{(k)}(z)=\sum_{n\ge k}n(n-1)\cdots(n-k+1)\,c_n(z-a)^{n-k}$. En $z=a$ solo sobrevive $n=k$: $f^{(k)}(a)=k!\,c_k$. Si dos series coinciden cerca de $a$, tienen las mismas derivadas en $a$ y por [(4.3)](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#eq:vc04-coef) los mismos coeficientes. $\blacksquare$

∎

Por eso a $\sum\frac{f^{(n)}(a)}{n!}(z-a)^n$ se la llama **serie de Taylor** (*Taylor series*) de $f$ en $a$. También se integra término a término.

**Proposición 4.10** (la primitiva de una serie). Si $f=\sum c_n(z-a)^n$ en $D(a,R)$, la serie $F(z)=\sum\frac{c_n}{n+1}(z-a)^{n+1}$ tiene radio $R$ y $F'=f$ en $D(a,R)$.

**Demostración · [Proposición 4.10](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-primitiva).** El radio es $R$ por el [Lema 4.6](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-radio-derivada), y $F'=\sum c_n(z-a)^n=f$ por el [Teorema 4.7](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-holomorfa). $\blacksquare$

∎

**Ejemplo 4.11** (dos series que salen de la geométrica). Derivando $\dfrac1{1-z}=\sum z^n$ ($\lvert z\rvert<1$) se obtiene $\dfrac1{(1-z)^2}=\sum(n+1)z^n$, también de radio $1$. Integrando $\dfrac1{1+z^2}=\sum(-1)^nz^{2n}$ se obtiene

$$
F(z)=\sum_{n\ge0}\frac{(-1)^nz^{2n+1}}{2n+1}=z-\frac{z^3}3+\frac{z^5}5-\cdots,\tag{4.4}
$$

con $F'=1/(1+z^2)$ y $F(0)=0$. En la recta real $F$ y $\arctan x$ tienen la misma derivada y el mismo valor en $0$, así que coinciden; por ejemplo $F(0{,}5)=0{,}463648=\arctan0{,}5$.

> **Laboratorio interactivo: Deriva término a término una serie en el plano y mira que el disco de convergencia no cambia**
>
> Elige una serie, pulsa «Derivar» y sube $N$. A la izquierda, el coloreado de la suma parcial de la serie derivada con el círculo de radio $R$; a la derecha, $\lvert c_n\rvert^{1/n}$ para la original (gris) y la derivada (azul): las dos curvas buscan el mismo límite $1/R$, por eso el radio no cambia. Con $\sum z^n/n^2$ mira también qué le pasa al borde.
>
> Cada pulsación de «Derivar» aplica d/dz a cada término. A la izquierda, la suma parcial en el plano; a la derecha, |cₙ|^1/n, de cuyo límite superior sale el radio.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#04-lab-2

Derivar conserva el disco, pero no todo el borde: $\sum z^n/n^2$ converge en todo el círculo unidad y su derivada $\sum z^{n-1}/n$ no converge en $z=1$ (es la serie armónica).

## El teorema de identidad: una serie queda determinada por pocos valores

En la recta real, una función derivable puede anularse en infinitos puntos que se acumulan y no ser la función nula: $x^2\operatorname{sen}(1/x)$ se anula en cada $1/(n\pi)$. ¿Puede pasar lo mismo con series de potencias complejas? El laboratorio siguiente lo prueba.

> **Laboratorio interactivo: Pon ceros en 1/n y mira que la única holomorfa que se anula ahí es la nula; sen(π/z) escapa porque no es holomorfa en 0**
>
> Elige una candidata $f$ y mira en cuáles de los puntos $1,\tfrac12,\tfrac13,\dots$ se anula. Con el polinomio, marca los ceros que quieras (de $1/1$ a $1/8$) y acércate al origen con el zoom: ¿hay alguna candidata holomorfa en $0$, no nula, que se anule en todos?
>
> Los anillos blancos son los puntos 1, 1/2, 1/3, … del eje real. Marca o desmarca los ceros del polinomio, cambia de candidata y acércate al origen con el zoom.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#04-lab-3

**Lema 4.12** (ceros aislados). Sea $f=\sum c_n(z-a)^n$ con radio $R>0$ y no todos los $c_n$ nulos, y sea $m$ el menor índice con $c_m\ne0$. Entonces $f(z)=(z-a)^mg(z)$ con $g$ una serie de radio $R$ y $g(a)=c_m\ne0$, y existe $\rho>0$ tal que $f(z)\ne0$ para $0<\lvert z-a\rvert<\rho$: el cero $a$ es **aislado** (*isolated zero*).

**Demostración · [Lema 4.12](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-ceros).** $g(z)=\sum_{n\ge m}c_n(z-a)^{n-m}$ tiene el mismo radio (se divide por una potencia de $z-a$) y es continua por el [Teorema 4.3](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-hadamard). Como $g(a)=c_m\ne0$, $g\ne0$ en un disco $D(a,\rho)$, y en él $f(z)=(z-a)^mg(z)\ne0$ si $z\ne a$. $\blacksquare$

∎

**Teorema 4.13** (identidad para series). Si $f=\sum c_n(z-a)^n$ tiene radio $R>0$ y existe una sucesión $z_k\to a$, con $z_k\ne a$ y $f(z_k)=0$ para todo $k$, entonces todos los $c_n$ son $0$ y $f\equiv0$ en $D(a,R)$.

**Demostración · [Teorema 4.13](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-identidad-local).** Si algún $c_n\ne0$, el [Lema 4.12](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-ceros) da un disco perforado alrededor de $a$ sin ceros, y los $z_k$ terminarían dentro de él. Contradicción: todos los $c_n$ son nulos. $\blacksquare$

∎

*Diagrama: **El teorema de identidad.** A la izquierda, la recta real con los puntos $1,\frac12,\frac13,\dots$ que se amontonan en $0$ y el resumen: si $f(1/n)=0$ para todo $n$, la serie es nula. A la derecha, la demostración en cinco cajas: tomar el primer coeficiente no nulo $c_m$; $f=z^mg$ con $g(0)\ne0$; $g\ne0$ cerca de $0$; entonces $f(z_k)\ne0$ para $k$ grande; contradicción.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#04-diagrama-7))

El teorema local es sobre un disco pequeño. Para llevarlo a todo el disco de convergencia hace falta que una serie se pueda **recentrar**: si converge en $D(a,R)$, en cada punto $b$ de ese disco también es una serie de potencias.

**Proposición 4.14** (recentrar una serie). Sea $f=\sum c_n(z-a)^n$ con radio $R$ y $b\in D(a,R)$. Entonces $f(z)=\sum_{k\ge0}d_k(z-b)^k$ para $\lvert z-b\rvert<R-\lvert b-a\rvert$, con $d_k=\sum_{n\ge k}\binom nk c_n(b-a)^{n-k}$.

**Demostración · [Proposición 4.14](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-recentrado).** Escribe $(z-a)^n=\big((z-b)+(b-a)\big)^n=\sum_{k\le n}\binom nk(z-b)^k(b-a)^{n-k}$. La serie doble $\sum_n\sum_{k\le n}\lvert c_n\rvert\binom nk\lvert z-b\rvert^k\lvert b-a\rvert^{n-k}=\sum_n\lvert c_n\rvert(\lvert z-b\rvert+\lvert b-a\rvert)^n$ converge porque $\lvert z-b\rvert+\lvert b-a\rvert<R$. Una serie doble absolutamente convergente se suma en cualquier orden: agrupar por potencias de $z-b$ da los $d_k$ y su suma es $f(z)$. $\blacksquare$

∎

**Teorema 4.15** (teorema de identidad en el disco). Sea $f=\sum c_n(z-a)^n$ con radio $R>0$. Si los ceros de $f$ en $D(a,R)$ tienen un punto de acumulación $w^*\in D(a,R)$ (hay ceros distintos $w_k\to w^*$), entonces $f\equiv0$ en $D(a,R)$.

La idea: el conjunto de puntos donde $f$ es «nula hasta el infinito» es abierto (por recentrar) y cerrado (por continuidad), y un disco es conexo.

**Demostración · [Teorema 4.15](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-identidad).** Sea $D=D(a,R)$ y $A=\{b\in D:\ f^{(k)}(b)=0\text{ para todo }k\ge0\}$.

*$A$ es cerrado en $D$:* es la intersección de los conjuntos $\{f^{(k)}=0\}$, cerrados porque cada $f^{(k)}$ es continua (el [Corolario 4.9](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-taylor)).

*$A$ es abierto:* si $b\in A$, por el [Proposición 4.14](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-recentrado) $f=\sum d_k(z-b)^k$ cerca de $b$, y por [(4.3)](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#eq:vc04-coef) $d_k=f^{(k)}(b)/k!=0$: $f\equiv0$ en un disco alrededor de $b$, y todos los puntos de ese disco están en $A$.

*$A\ne\emptyset$:* por continuidad $f(w^*)=0$; recentrada en $w^*$, $f$ es una serie con ceros $w_k\to w^*$, $w_k\ne w^*$ (se descartan los $w_k$ iguales a $w^*$), y por el [Teorema 4.13](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-identidad-local) todos sus coeficientes son $0$, es decir $w^*\in A$.

Como $D$ es convexo y por tanto conexo, un subconjunto abierto, cerrado y no vacío es todo $D$. Así $f^{(k)}(b)=0$ en todo punto, y $f\equiv0$. $\blacksquare$

∎

**Ejemplo 4.16** (una función queda fijada por sus valores en 1/n). Si una serie $f$ de radio positivo en $0$ cumple $f(1/n)=\dfrac{n^2}{n^2+1}$ para todo $n$ grande, entonces $f(z)=\dfrac1{1+z^2}$ cerca de $0$: la diferencia de las dos series se anula en $1/n\to0$. En cambio no existe ninguna serie de radio positivo con $f(1/n)=(-1)^n/n$: por los $n$ pares se obtendría $f(z)=z$, y por los impares $f(z)=-z$.

La función $\operatorname{sen}(\pi/z)$ se anula en todos los $1/n$ y no es nula: el teorema no se contradice, porque no es una serie de potencias en $0$ (no tiene siquiera límite allí; es una **singularidad esencial** (*essential singularity*), del [cap. 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html)).

**Observación 4.17** (de la recta real a ℂ). Una identidad entre series que vale en un intervalo real vale en todo el disco: $\operatorname{sen}^2z+\cos^2z-1$ es una serie de potencias (por el producto de la sección siguiente) que se anula en todo $\mathbb R$, luego es la serie nula, y la identidad $\operatorname{sen}^2z+\cos^2z=1$ se cumple en todo $\mathbb C$ (ejercicio 8). Es el uso más frecuente del teorema.

## Producto, composición e inversa de series

Las series se suman término a término. Multiplicarlas es otro asunto, y todo depende de la convergencia absoluta.

**Teorema 4.18** (producto de Cauchy). Si $f=\sum a_nz^n$ y $g=\sum b_nz^n$ tienen radios $R_f$ y $R_g$, entonces $fg=\sum c_nz^n$ con $c_n=\sum_{k=0}^na_kb_{n-k}$ para $\lvert z\rvert<\min(R_f,R_g)$, y ese $\min$ es una cota inferior del radio de $fg$.

**Demostración · [Teorema 4.18](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-producto).** Sea $\lvert z\rvert<\min(R_f,R_g)$. Ambas series convergen absolutamente, así que $\sum_n\sum_{k\le n}\lvert a_k\rvert\lvert b_{n-k}\rvert\lvert z\rvert^n=\big(\sum\lvert a_k\rvert\lvert z\rvert^k\big)\big(\sum\lvert b_j\rvert\lvert z\rvert^j\big)<\infty$. La serie doble $\sum_{k,j}a_kb_jz^{k+j}$ converge absolutamente y se puede sumar por filas o agrupar según $n=k+j$: lo primero da $f(z)g(z)$ y lo segundo $\sum c_nz^n$. $\blacksquare$

∎

**Proposición 4.19** (la exponencial convierte sumas en productos). Con $e^z=\sum_{n\ge0}z^n/n!$, para todos $z,w\in\mathbb C$ vale $e^{z+w}=e^ze^w$.

**Demostración · [Proposición 4.19](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-exp-suma).** Las series de $e^z$ y $e^w$ tienen radio $\infty$ (por Cauchy-Hadamard, $(n!)^{-1/n}\to0$), así que convergen absolutamente y el [Teorema 4.18](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-producto) da $e^ze^w=\sum_n\sum_{k\le n}\dfrac{z^k}{k!}\dfrac{w^{n-k}}{(n-k)!}=\sum_n\dfrac1{n!}\sum_{k\le n}\binom nkz^kw^{n-k}=\sum_n\dfrac{(z+w)^n}{n!}=e^{z+w}$, por el binomio de Newton. $\blacksquare$

∎

El [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html) usa esta identidad para $e^{x+iy}=e^x(\cos y+i\operatorname{sen}y)$.

Invertir una serie también es posible, con tal de que no se anule en el centro.

**Teorema 4.20** (el inverso de una serie). Si $f=\sum c_nz^n$ tiene radio positivo y $c_0\ne0$, entonces $1/f=\sum b_nz^n$ en un disco $D(0,r_0)$, con $b_0=1/c_0$ y $b_n=-\dfrac1{c_0}\sum_{k=1}^nc_kb_{n-k}$.

**Demostración · [Teorema 4.20](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-inversa).** Dividiendo por $c_0$ se puede suponer $c_0=1$. Define los $b_n$ con la recurrencia, que dice justamente que los coeficientes de $f\cdot\sum b_nz^n$ son $1,0,0,\dots$. Falta ver que $\sum b_nz^n$ converge. Sea $h(r)=\sum_{n\ge1}\lvert c_n\rvert r^n$, continua y creciente en $[0,R)$, con $h(0)=0$: elige $r_0$ con $h(r_0)<1$. Sea $\beta_0=1$, $\beta_n=\sum_{k=1}^n\lvert c_k\rvert\beta_{n-k}$; por inducción $\lvert b_n\rvert\le\beta_n$. Para $r\le r_0$ y $S_N=\sum_{n\le N}\beta_nr^n$ se tiene $S_N=1+\sum_{n=1}^N\sum_{k=1}^n\lvert c_k\rvert r^k\beta_{n-k}r^{n-k}\le1+h(r)S_N$, es decir $S_N\le1/(1-h(r))$: las sumas parciales están acotadas, $\sum\beta_nr_0^n$ converge, y por comparación $\sum b_nz^n$ converge en $D(0,r_0)$. Por el [Teorema 4.18](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-producto), $f\cdot\sum b_nz^n=1$ allí. $\blacksquare$

∎

**Teorema 4.21** (composición de series). Sean $g(w)=\sum b_kw^k$ de radio $\rho>0$ y $f(z)=\sum_{n\ge1}c_nz^n$ de radio positivo, con $f(0)=0$. Entonces $g(f(z))$ es una serie de potencias en $z$ en un disco pequeño: se obtiene desarrollando cada $f(z)^k$ y juntando las potencias iguales de $z$.

**Demostración · [Teorema 4.21](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-composicion).** Sea $h(r)=\sum_{n\ge1}\lvert c_n\rvert r^n$: continua con $h(0)=0$, existe $r$ con $h(r)<\rho$. Para $\lvert z\rvert\le r$, cada $f(z)^k$ es, por el producto, una serie cuyos coeficientes están acotados en módulo por los de $\big(\sum\lvert c_n\rvert z^n\big)^k$, y $\sum_k\lvert b_k\rvert h(r)^k<\infty$. La serie doble en $(k,n)$ converge absolutamente y se puede reagrupar por potencias de $z$. $\blacksquare$

∎

**Ejemplo 4.22** (1/cos z y tan z). Como $\cos z=1-\frac{z^2}2+\frac{z^4}{24}-\cdots$ tiene $c_0=1$, el [Teorema 4.20](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-inversa) da la serie de $\sec z=1/\cos z$ con $s_0=1$ y $s_m=-\sum_{j=1}^mc_{2j}s_{m-j}$. El primer paso es $s_1=-c_2s_0=\tfrac12$, y el segundo, $s_2=-(c_2s_1+c_4s_0)=-(-\tfrac14+\tfrac1{24})=\tfrac5{24}$. Siguen $\tfrac{61}{720}$ y $\tfrac{277}{8064}$:

$$
\sec z=1+\tfrac12z^2+\tfrac5{24}z^4+\tfrac{61}{720}z^6+\tfrac{277}{8064}z^8+\cdots,\qquad
\tan z=\operatorname{sen}z\cdot\sec z=z+\tfrac13z^3+\tfrac2{15}z^5+\tfrac{17}{315}z^7+\cdots\tag{4.5}
$$

Los cocientes de coeficientes consecutivos dan una pista del radio: $\sqrt{s_{m-1}/s_m}$ vale $1{,}414214$; $1{,}549193$; $1{,}568125$; $1{,}570486$ y tiende a $\pi/2=1{,}570796$.

> **Laboratorio interactivo: Calcula paso a paso los coeficientes de 1/cos z y mira el radio quedar limitado por el cero en π/2**
>
> Sube $M$ y pulsa «Calcular el siguiente coeficiente»: cada coeficiente sale de la recurrencia que impone $\cos z\cdot(1/\cos z)=1$, con fracciones exactas. El polinomio resultante, a la izquierda, se parece a $1/\cos z$ (a la derecha) dentro del círculo de radio $\pi/2$ y se aleja fuera. Abajo, la raíz del cociente de coeficientes consecutivos va hacia $\pi/2=1{,}570796$.
>
> El polinomio se parece a 1/cos z dentro del círculo punteado y se aleja fuera. Los puntos naranja son los ceros del coseno, donde 1/cos z tiene polos.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#04-lab-4

*Diagrama: **Los coeficientes de $1/\cos z$ y de $\tan z$.** A la izquierda, una tabla con los de $\sec z$ en $z^0,\dots,z^8$ ($1$, $\tfrac12$, $\tfrac5{24}$, $\tfrac{61}{720}$, $\tfrac{277}{8064}$) y los de $\tan z$ en $z^1,\dots,z^9$ ($1$, $\tfrac13$, $\tfrac2{15}$, $\tfrac{17}{315}$, $\tfrac{62}{2835}$). A la derecha, los siete primeros valores de $\sqrt{s_{m-1}/s_m}$ acercándose a la línea $\pi/2$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#04-diagrama-8))

## Por qué 1/(1 + x²) tiene radio 1: la singularidad que se esconde en ±i

La función $\dfrac1{1+x^2}$ es lisa y positiva en toda la recta real. Su serie $1-x^2+x^4-\cdots$ converge solo para $\lvert x\rvert<1$, y en la recta real no hay nada que lo explique: no hay un punto donde la función «explote». El plano lo explica. Primero, un cero del denominador manda sobre el radio.

**Proposición 4.23** (un cero del denominador limita el radio). Sea $f=\sum c_n(z-a)^n$ con radio $R$ y sea $q$ una función continua en $D(a,R)$ con $q(z)f(z)=1$ para todo $z\in D(a,R)$. Entonces $q$ no se anula en $D(a,R)$: si $p$ es un cero de $q$, $R\le\lvert p-a\rvert$.

**Demostración · [Proposición 4.23](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-denominador).** Si $q(p)=0$ con $p\in D(a,R)$, entonces $q(p)f(p)=0\ne1$. $\blacksquare$

∎

La condición $q\,f=1$ en todo el disco se cumple si $q$ es un polinomio y $f$ es la serie de $1/q$ que da el [Teorema 4.20](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-inversa): los coeficientes del producto $q\,f$ (producto de series) son $1,0,0,\dots$ por construcción, así que $qf=1$ en cada punto del disco de convergencia de $f$. El radio de $\dfrac1{1+z^2}$ en cualquier centro es ahora exacto.

**Proposición 4.24** (el radio de 1/(1+z²) en cada centro). La serie de Taylor de $\dfrac1{1+z^2}$ en un centro $a\in\mathbb C\setminus\{\pm i\}$ tiene radio $\min(\lvert a-i\rvert,\lvert a+i\rvert)$. En particular, en $a=x_0$ real el radio es $\sqrt{1+x_0^2}$.

**Demostración · [Proposición 4.24](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-radio-1).** Por fracciones simples ([cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html)), $\dfrac1{1+z^2}=\dfrac1{2i}\Big(\dfrac1{z-i}-\dfrac1{z+i}\Big)$. Para $p=\pm i$, $\dfrac1{z-p}=-\dfrac1{p-a}\cdot\dfrac1{1-\frac{z-a}{p-a}}=-\sum_n\dfrac{(z-a)^n}{(p-a)^{n+1}}$, una geométrica de radio $\lvert p-a\rvert$ (por la unicidad de coeficientes del [Corolario 4.9](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-taylor), la suma de estas series es la serie de Taylor de $1/(1+z^2)$ en $a$). Si $\lvert a-i\rvert\ne\lvert a+i\rvert$, la suma de las dos series tiene el menor de los dos radios (una converge y la otra diverge fuera del menor). Si son iguales, el radio es al menos ese valor común, y por la [Proposición 4.23](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-denominador) con $q=1+z^2$, que se anula en $\pm i$, no puede ser mayor. Con $a=x_0$ real, $\lvert x_0\mp i\rvert=\sqrt{1+x_0^2}$. $\blacksquare$

∎

Los radios $1$; $1{,}118034$; $1{,}414214$ y $2{,}236068$ en $x_0=0;\ 0{,}5;\ 1;\ 2$ son, en cada caso, la distancia desde el centro a $\pm i$.

*Diagrama: **El radio según el centro.** El plano con $\pm i$ en naranja y, sobre el eje real, los centros $0$, $0{,}5$, $1$ y $2$ con sus círculos de convergencia punteados, todos tocando a $\pm i$. A la derecha, la tabla de radios $\sqrt{1+x_0^2}$: $1$, $1{,}118034$, $1{,}414214$, $2{,}236068$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#04-diagrama-9))

> **Laboratorio interactivo: Mueve el centro del desarrollo y mira el radio crecer o achicarse según la singularidad más cercana**
>
> Arrastra el centro $a$ por el plano. El círculo blanco es el disco de convergencia de la serie de $1/(1+z^2)$ en potencias de $z-a$; la gráfica de la derecha muestra $\log_{10}\lvert c_n\rvert$, que baja con pendiente $-\log_{10}R$. Parte de $a=0{,}5$, con $R=1{,}118034$, y acércate a $i$ para ver el radio ir a $0$.
>
> Arrastra el centro a con el ratón o el dedo, o usa los deslizadores. El círculo blanco es el disco donde converge la serie de potencias de 1/(1 + z²) en potencias de (z − a).
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#04-lab-5

Falta la otra desigualdad en general. Que el radio *no sea menor* que la distancia a la singularidad más cercana es un teorema profundo, que no se prueba aquí; con él, el radio de $1/q$ queda exacto.

**Teorema 4.25** (el radio de la serie de Taylor (cap. 7)). Si $f$ es holomorfa en $D(a,\rho)$, su serie de Taylor en $a$ converge a $f$ en todo $D(a,\rho)$. Por tanto, su radio es al menos la distancia $d$ de $a$ a la singularidad más cercana: $R\ge d$. Si además $f=1/q$ con $q$ continua en $D(a,R)$ (un polinomio, $\cos z$, …), la [Proposición 4.23](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-denominador) da $R\le\lvert p-a\rvert$ para cada cero $p$ de $q$, y entonces $R=d$ exactamente: el radio de $1/q$ es la distancia al cero de $q$ más cercano.

La primera parte se prueba en el [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html). Con ella, el radio de $\sec z$ y de $\tan z$ es $\pi/2$: $\cos z$ se anula en $\pm\pi/2$, $\pm3\pi/2$, …, y en ningún otro punto, porque $\lvert\cos(x+iy)\rvert^2=\cos^2x+\operatorname{senh}^2y$ solo vale $0$ con $\operatorname{senh}y=0$ y $\cos x=0$. Esa igualdad sale de $\cos z=\tfrac12(e^{iz}+e^{-iz})$ y de la [Proposición 4.19](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-exp-suma): $e^{i(x+iy)}=e^{-y}e^{ix}$, de donde $\cos(x+iy)=\cos x\cosh y-i\operatorname{sen}x\operatorname{senh}y$ y $\lvert\cos(x+iy)\rvert^2=\cos^2x\cosh^2y+\operatorname{sen}^2x\operatorname{senh}^2y=\cos^2x+\operatorname{senh}^2y$. La [Proposición 4.23](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-denominador) con $q=\cos z$ da $R\le\pi/2$, y el cap. 7 da $R\ge\pi/2$.

*Diagrama: **La tangente y su polinomio de Taylor.** Dos coloreados en el rectángulo $[-5,5]\times[-3,3]$ con el círculo $\lvert z\rvert=\pi/2$ punteado y los polos $\pm\pi/2$, $\pm3\pi/2$ en naranja: a la izquierda, $\tan z$; a la derecha, su polinomio de Taylor de grado $13$. Dentro del círculo coinciden; fuera, el polinomio se llena de colores falsos.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#04-diagrama-10))

### Práctica (en la terminal): Serie de tan z con SymPy y su radio con el coloreado de dominio

Vas a calcular la serie de $\tan z$ con `sympy.series`, estimar su radio con cocientes de coeficientes y ubicar los polos sobre el coloreado de dominio del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html). Trabaja en la carpeta `compleja` del cap. 1, con el entorno activado, y con `coloreado.py` en ella:

```
# Windows
cd $HOME\compleja
.venv\Scripts\activate

# macOS y Linux
cd ~/compleja
source .venv/bin/activate
```

1. Guarda este programa como `serie_tan.py` y ejecútalo con `python serie_tan.py`.

```
"""Serie de Taylor de tan z con SymPy, su radio y el coloreado de dominio con sus singularidades.

Necesita coloreado.py (el del capítulo 1) en la misma carpeta.
Uso: python serie_tan.py
"""
import numpy as np
import sympy as sp
import matplotlib.pyplot as plt
from coloreado import colorear

z = sp.symbols("z")
N = 21                                             # grado máximo de la serie
serie = sp.series(sp.tan(z), z, 0, N + 1).removeO()
coef = {k: serie.coeff(z, k) for k in range(1, N + 1, 2)}

print("tan z =", sp.series(sp.tan(z), z, 0, 10))
print("\nk    c_k             sqrt(c_k / c_(k+2))")
for k in range(1, N - 1, 2):
    razon = float(sp.sqrt(coef[k] / coef[k + 2]))
    print(f"{k:<4d} {str(coef[k]):<15s} {razon:.6f}")
print("\npi/2 =", f"{np.pi / 2:.6f}")
print("ceros de cos z (SymPy):", sp.solve(sp.cos(z), z))

# coloreado de dominio: tan z y su polinomio de Taylor de grado 13
poli = sp.lambdify(z, sp.series(sp.tan(z), z, 0, 14).removeO(), "numpy")
fig, ejes = plt.subplots(1, 2, figsize=(11, 4))
t = np.linspace(0, 2 * np.pi, 400)
for ax, f, titulo in [(ejes[0], np.tan, "tan z"), (ejes[1], poli, "polinomio de Taylor de grado 13")]:
    colorear(f, xlim=(-5, 5), ylim=(-3, 3), n=500, ax=ax, titulo=titulo)
    ax.plot(np.pi / 2 * np.cos(t), np.pi / 2 * np.sin(t), "w--", lw=1.5)          # círculo |z| = pi/2
    ax.plot([np.pi / 2, -np.pi / 2, 3 * np.pi / 2, -3 * np.pi / 2], [0, 0, 0, 0], "o", color="orange", mec="white")
fig.tight_layout()
plt.savefig("serie_tan.png", dpi=120)
plt.show()
```

2. Cambia `N` a `31` y vuelve a correrlo para ver más cocientes. En esta máquina, con `N = 21`, la salida fue:

```
tan z = z + z**3/3 + 2*z**5/15 + 17*z**7/315 + 62*z**9/2835 + O(z**10)

k    c_k             sqrt(c_k / c_(k+2))
1    1               1.732051
3    1/3             1.581139
5    2/15            1.571810
7    17/315          1.570905
9    62/2835         1.570808
11   1382/155925     1.570798
13   21844/6081075   1.570796
15   929569/638512875 1.570796
17   6404582/10854718875 1.570796
19   443861162/1856156927625 1.570796

pi/2 = 1.570796
ceros de cos z (SymPy): [pi/2, 3*pi/2]
```

**Qué observar:** los coeficientes de la tangente son todos positivos y la raíz del cociente de coeficientes consecutivos baja hacia $1{,}570796=\pi/2$: ese es el radio. En el coloreado de $\tan z$ (archivo `serie_tan.png`), los polos son los puntos donde los colores giran en sentido horario; el más cercano al origen está a distancia $\pi/2$, y el polinomio de Taylor, a la derecha, coincide con la función dentro del círculo punteado y se llena de colores falsos fuera. `sp.solve` devuelve solo $\pi/2$ y $3\pi/2$ (no todos los ceros de $\cos z$), porque SymPy da un representante de cada familia.

> **En la práctica.** **Las series de potencias son la forma en que las máquinas calculan con funciones.** SymPy calcula desarrollos con `series` (como en la práctica), `mpmath.taylor` los obtiene numéricamente para una función analítica, y `numpy.polynomial.polynomial.polymul` multiplica series truncadas con exactamente el producto de Cauchy de este capítulo. La diferenciación automática en modo Taylor (por ejemplo `jax.experimental.jet` en **JAX**, una biblioteca de cálculo numérico con diferenciación automática) propaga los coeficientes de una serie a través de un programa usando las reglas de producto, inversa y composición de la sección 5. En procesamiento de señales, la **transformada $Z$** (*Z-transform*) de una señal causal es una serie en $z^{-1}$ y su **región de convergencia** (*region of convergence*) es el exterior del círculo que pasa por el polo más lejano: el argumento de este capítulo con $z\mapsto1/z$, y por eso un filtro digital es estable cuando sus polos caen dentro del círculo unidad. En combinatoria, el radio de una **función generadora** (*generating function*) controla el crecimiento de sus coeficientes: el de $1/(1-z-z^2)$ es $0{,}618034$ y por eso los números de Fibonacci crecen como $1{,}618034^n$ (ejercicio 6). Y en el asistente de demostración Lean, la biblioteca `mathlib` formaliza estas ideas con `FormalMultilinearSeries.radius`, `HasFPowerSeriesOnBall` y `AnalyticAt`.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Halla el radio de convergencia de $\sum3^nz^n$, de $\sum\dfrac{n!}{n^n}z^n$ y de $\sum z^{n!}$.

**Pista.** Para la segunda usa el cociente $c_{n+1}/c_n$ y $(1+1/n)^n\to e$. Para la tercera, los coeficientes son $1$ en los lugares $k=n!$ y $0$ en los demás.

**Solución.** La primera es una geométrica de razón $3z$: $R=1/3$. En la segunda, $\dfrac{c_{n+1}}{c_n}=\dfrac{(n+1)!}{(n+1)^{n+1}}\cdot\dfrac{n^n}{n!}=\Big(\dfrac n{n+1}\Big)^n\to e^{-1}$, así que $R=e=2{,}718282$. En la tercera, $c_k=1$ si $k=n!$ y $0$ si no, así que $\limsup\lvert c_k\rvert^{1/k}=1$ (el valor $1$ se alcanza infinitas veces) y $R=1$.

**Ejercicio 4.2** ★☆☆. Halla el radio de la serie de Taylor de $\dfrac1{z^2-2z+5}$ en $a=0$ y en $a=1$.

**Pista.** Las raíces del denominador son $1\pm2i$. El radio es la distancia del centro a la raíz más cercana, por el mismo argumento de la [Proposición 4.24](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-radio-1) (fracciones simples y geométricas).

**Solución.** $z^2-2z+5=(z-1)^2+4$ se anula en $1\pm2i$. En $a=0$ la distancia a ambas es $\lvert1\pm2i\rvert=\sqrt5$, así que $R=\sqrt5=2{,}236068$. En $a=1$ la distancia es $\lvert\pm2i\rvert=2$ y $R=2$. En el segundo caso la serie es $\dfrac1{4+(z-1)^2}=\dfrac14\sum(-1)^n\dfrac{(z-1)^{2n}}{4^n}$, geométrica en $w=-(z-1)^2/4$, con $\lvert z-1\rvert<2$.

**Ejercicio 4.3** ★☆☆. Una serie $f$ de radio positivo en $0$ cumple $f(1/n)=\dfrac{n^2}{n^2+1}$ para todo $n$ grande. ¿Qué es $f$?

**Pista.** $\dfrac{n^2}{n^2+1}=\dfrac1{1+(1/n)^2}$. Compara con la serie de $1/(1+z^2)$.

**Solución.** $g(z)=1/(1+z^2)$ es una serie de radio $1$ en $0$ y $g(1/n)=f(1/n)$. La diferencia $f-g$ es una serie de radio positivo que se anula en $1/n\to0$, así que es nula por el [Teorema 4.13](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-identidad-local): $f=g$ en el disco de convergencia común.

**Ejercicio 4.4** ★★☆. Demuestra que $\sum c_nz^{2n}$ tiene radio $\sqrt R$, donde $R$ es el radio de $\sum c_nz^n$.

**Pista.** Escribe $\sum c_nz^{2n}=\sum d_kz^k$ con $d_{2n}=c_n$ y $d_{2n+1}=0$, y calcula el límite superior de $\lvert d_k\rvert^{1/k}$.

**Solución.** Los únicos $d_k$ no nulos son $d_{2n}=c_n$ y $\lvert d_{2n}\rvert^{1/2n}=(\lvert c_n\rvert^{1/n})^{1/2}$. Entonces $\limsup_k\lvert d_k\rvert^{1/k}=\big(\limsup_n\lvert c_n\rvert^{1/n}\big)^{1/2}=L^{1/2}$, y el radio es $1/\sqrt L=\sqrt R$. Con $c_n=(-1)^n$, $R=1$, y $\sum(-1)^nz^{2n}$ tiene radio $1=\sqrt1$.

**Ejercicio 4.5** ★★☆. Calcula los primeros cuatro coeficientes de $\dfrac{e^z}{1-z}$ y su radio de convergencia.

**Pista.** Producto de Cauchy de $\sum z^n/n!$ con la geométrica. Para el radio, usa una cota inferior del producto y la [Proposición 4.23](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-denominador).

**Solución.** $c_n=\sum_{k\le n}1/k!$: $1$, $2$, $\tfrac52=2{,}5$, $\tfrac83=2{,}666667$, y tienden a $e$. Por el [Teorema 4.18](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-producto), $R\ge\min(\infty,1)=1$. Para $q(z)=(1-z)e^{-z}$ (continua) se tiene $q\,f=1$ en el disco, y $q(1)=0$, así que $R\le1$. Entonces $R=1$.

**Ejercicio 4.6** ★★☆. Prueba que $\dfrac1{1-z-z^2}=\sum F_{n+1}z^n$, con $F_1=F_2=1$ y $F_{n+1}=F_n+F_{n-1}$ (los números de Fibonacci), y halla su radio.

**Pista.** Si $f=\sum c_nz^n$, el producto $(1-z-z^2)f$ debe tener coeficientes $1,0,0,\dots$. Las raíces de $1-z-z^2$ son $(-1\pm\sqrt5)/2$.

**Solución.** El coeficiente de $z^n$ de $(1-z-z^2)f$ es $c_n-c_{n-1}-c_{n-2}$ (con $c_{-1}=c_{-2}=0$), que debe valer $1$ si $n=0$ y $0$ si no: $c_0=1$, $c_1=1$ y $c_n=c_{n-1}+c_{n-2}$. Son $1,1,2,3,5,8,\dots=F_{n+1}$. Las raíces de $1-z-z^2$ son $\tfrac{-1\pm\sqrt5}2$ y la de menor módulo es $\tfrac{\sqrt5-1}2=0{,}618034$. Como en la [Proposición 4.24](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-radio-1), el radio es $0{,}618034$ (y $1/0{,}618034=1{,}618034$ es el límite de $F_{n+1}/F_n$).

**Ejercicio 4.7** ★★★. Sea $f=\sum c_nz^n$ de radio positivo con $f(x)\in\mathbb R$ para todo $x$ real en un intervalo $(-\varepsilon,\varepsilon)$. Demuestra que todos los $c_n$ son reales.

**Pista.** Compara $f$ con $g(z)=\sum\overline{c_n}z^n$ en el intervalo, y usa el [Teorema 4.13](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-identidad-local).

**Solución.** $g$ tiene el mismo radio que $f$, porque $\lvert\overline{c_n}\rvert=\lvert c_n\rvert$. Para $x$ real, $g(x)=\overline{\sum c_nx^n}=\overline{f(x)}=f(x)$ porque $f(x)$ es real. Así $f-g$ es una serie de radio positivo que se anula en $1/k$ ($k$ grande), y por el [Teorema 4.13](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-identidad-local) todos sus coeficientes son nulos: $c_n=\overline{c_n}$.

**Ejercicio 4.8** ★★★. Define $\operatorname{sen}z$ y $\cos z$ por sus series. Demuestra que $\operatorname{sen}^2z+\cos^2z=1$ para todo $z\in\mathbb C$, usando que vale en $\mathbb R$.

**Pista.** $h(z)=\operatorname{sen}^2z+\cos^2z-1$ es una serie de radio infinito (productos y sumas). ¿Dónde se anula?

**Solución.** Por el [Teorema 4.18](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-producto), $h$ es una serie de potencias en $0$ de radio $\infty$. En la recta real, $h(x)=0$ (identidad que se sabe en $\mathbb R$), en particular $h(1/n)=0$ para todo $n$. Por el [Teorema 4.13](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-identidad-local), todos los coeficientes de $h$ son nulos, y $h\equiv0$ en $\mathbb C$.

**Ejercicio 4.9** ★★☆. Demuestra que el radio de $fg$ puede ser estrictamente mayor que $\min(R_f,R_g)$, con un ejemplo.

**Pista.** Busca $f$ con una singularidad que $g$ cancele.

**Solución.** $f=\dfrac1{1-z}$ tiene $R_f=1$ y $g=1-z$ (un polinomio) tiene $R_g=\infty$, pero $fg=1$ tiene radio $\infty>1=\min(R_f,R_g)$. El [Teorema 4.18](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-producto) solo da una cota inferior.

**Ejercicio 4.10** ★★☆. Demuestra que no existe una serie $f$ de radio positivo en $0$ con $f(1/n)=(-1)^n/n$ para todo $n\ge1$.

**Pista.** Mira por separado los $n$ pares y los impares, y usa el teorema de identidad con $f(z)-z$ y $f(z)+z$.

**Solución.** Si $n=2k$, $f(1/2k)=1/2k$, así que $f(z)-z$ es una serie de radio positivo que se anula en $1/2k\to0$ y por el [Teorema 4.13](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-identidad-local) $f(z)=z$ en su disco. Pero entonces $f(1/(2k+1))=1/(2k+1)\ne-1/(2k+1)$, contra la hipótesis para los $n$ impares.

## Con la IA

### Prompt para la IA: Ponme a prueba con radios

```
Dame una serie de potencias concreta (con factoriales, potencias pares, un cociente de polinomios) y yo diré su radio de convergencia y por qué. Corrige cada paso, dime si me faltó una singularidad fuera de la recta real y, si usé una fórmula, pídeme una prueba con un punto dentro y otro fuera.
```

### Prompt para la IA: Revisa mi demostración del teorema de identidad

```
Te voy a pasar mi demostración de que una serie de potencias que se anula en $1/n$ es nula. Revisa que use el primer coeficiente no nulo, que diga dónde entra la continuidad de la serie factorizada y que no suponga ya el teorema que se quiere probar. Señala el primer error sin darme la demostración.
```

## La idea clave

Una serie de potencias complejas converge dentro de un disco, y fuera diverge: el radio sale de la fórmula de Cauchy-Hadamard. La suma es holomorfa, se deriva y se integra término a término sin cambiar el radio, y sus coeficientes son las derivadas divididas entre $n!$, de modo que una serie queda determinada por sus valores en una sucesión que se acumula (teorema de identidad). Series se multiplican, se invierten y se componen. Y el radio de una función como $1/(1+x^2)$ se explica en el plano: choca con la singularidad más cercana, aunque esté fuera de la recta real. **El radio de convergencia es al menos la distancia a la singularidad más cercana, y exactamente esa distancia para $1/q$, aunque la singularidad esté fuera de la recta real.**

## Pruébate

### Pruébate

- **¿Qué dice la fórmula de Cauchy-Hadamard?**
  Respuesta: Que el radio de $\sum c_n(z-a)^n$ es $R=1/\limsup\lvert c_n\rvert^{1/n}$: dentro de $D(a,R)$ la serie converge absolutamente y fuera diverge.
- **¿Por qué derivar término a término no cambia el radio?**
  Respuesta: Porque los coeficientes pasan de $c_n$ a $nc_n$ y $n^{1/n}\to1$, de modo que el límite superior de la raíz $n$-ésima es el mismo.
- **¿Qué dice el teorema de identidad para series de potencias?**
  Respuesta: Que si una serie se anula en una sucesión $z_k\to a$ con $z_k\ne a$, es la serie nula; un ejemplo es una serie con ceros en $1/n$.
- **¿Por qué $\operatorname{sen}(\pi/z)$ no contradice el teorema de identidad?**
  Respuesta: Porque se anula en todos los $1/n$ pero no es una serie de potencias en $0$: no está definida ni tiene límite allí.
- **¿Por qué la serie de $1/(1+x^2)$ en $0$ tiene radio $1$ si la función es lisa en $\mathbb R$?**
  Respuesta: Porque la función tiene polos en $\pm i$, a distancia $1$ del origen, y el radio es la distancia a la singularidad más cercana en el plano.
- **¿Qué dice la proposición del denominador?**
  Respuesta: Que si $q\,f=1$ en el disco de convergencia de $f$, el disco no puede contener ningún cero de $q$, y por eso el radio de $1/q$ no pasa del primer cero de $q$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de Abel sobre el valor de una serie de potencias en un punto del círculo de convergencia donde la serie converge?
   Pista: busca «Abel's theorem power series boundary».
2. ¿Qué es una serie formal de potencias y cómo se define su inversa sin hablar de convergencia?
   Pista: busca «formal power series ring inverse».
3. ¿Por qué aparecen los números de Euler y de Bernoulli en los coeficientes de $\sec z$ y $\tan z$?
   Pista: busca «Euler numbers secant tangent numbers series».
4. ¿Qué dice la fórmula de Faà di Bruno sobre las derivadas de una composición y qué relación tiene con la composición de series?
   Pista: busca «Faà di Bruno formula Bell polynomials».
5. ¿Qué dice el teorema de Pringsheim sobre una serie con coeficientes reales no negativos y el punto $z=R$?
   Pista: busca «Pringsheim theorem singularity positive real axis».

## Para saber más

### Para saber más

- [Radius of convergence](https://en.wikipedia.org/wiki/Radius_of_convergence) · el radio de una serie de potencias y sus fórmulas, en inglés
- [Cauchy–Hadamard theorem](https://en.wikipedia.org/wiki/Cauchy%E2%80%93Hadamard_theorem) · la fórmula del radio con el límite superior, en inglés
- [Power series](https://en.wikipedia.org/wiki/Power_series) · definición, operaciones y ejemplos, en inglés
- [Identity theorem](https://en.wikipedia.org/wiki/Identity_theorem) · el teorema de identidad para funciones analíticas, en inglés
- [Domain coloring](https://en.wikipedia.org/wiki/Domain_coloring) · el coloreado de dominio que se usa en todo el curso, en inglés
- [Series de potencias](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html) · la teoría real, en Sucesiones y series
- [Euler number](https://en.wikipedia.org/wiki/Euler_number) · los números de los coeficientes de \sec z, en inglés
- [Z-transform](https://en.wikipedia.org/wiki/Z-transform) · la región de convergencia de una serie en z^{-1}, en inglés
- [SymPy: series](https://docs.sympy.org/latest/modules/series/series.html) · desarrollos de funciones en SymPy, en inglés
- [mpmath: derivadas y series de Taylor](https://mpmath.org/doc/current/calculus/differentiation.html) · mpmath.taylor, en inglés
- [NumPy: polinomios](https://numpy.org/doc/stable/reference/routines.polynomials.html) · aritmética de polinomios y series truncadas, en inglés
