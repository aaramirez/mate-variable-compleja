---
titulo: "La exponencial, el logaritmo y las ramas"
curso: "Variable compleja"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La exponencial, el logaritmo y las ramas

*En la recta real la exponencial crece sin parar y nunca repite un valor; en el plano complejo, la misma serie gira, se repite cada 2π en la dirección imaginaria y cubre todo el plano salvo el cero. Este capítulo parte de la serie de la exponencial (exponential), demuestra la ley de los exponentes y la fórmula de Euler (Euler's formula), define el ángulo (angle) sin geometría, a partir de la exponencial, y deduce que el logaritmo (logarithm) ya no es una función: cada número tiene infinitos logaritmos que difieren en múltiplos de 2πi. Elegir uno es elegir una rama (branch), y elegir una rama es cortar el plano; la superficie de Riemann (Riemann surface) es la manera de no cortar nada y ver todas las determinaciones a la vez. El coloreado de dominio del cap. 1 deja ver el corte como una línea donde los colores saltan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html) se vio que una serie de potencias es una función holomorfa dentro de su disco de convergencia. Aquí la serie protagonista es la de la exponencial, de radio infinito, y de ella sale casi todo lo elemental: las funciones trigonométricas, el ángulo, el logaritmo y las potencias. La aritmética de $\mathbb C$, la forma polar y las raíces de la unidad están en [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/11-forma-polar.html); el coloreado de dominio que se usa en las figuras y en los laboratorios está explicado en el [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html).

## La exponencial compleja y la fórmula de Euler

> **Imagínalo así.** En la recta real, caminar hacia el este multiplica por $e$ cada paso de longitud uno: la exponencial es una rampa que solo sube. En el plano, caminar hacia el este sigue multiplicando el tamaño, pero caminar hacia el norte **gira** sin cambiar el tamaño, como una manecilla de reloj. Moverse en diagonal hace las dos cosas a la vez: una espiral. Subir dos vueltas completas de altura deja la manecilla donde empezó.

**Definición 5.1** (exponencial compleja). La **exponencial compleja** (*complex exponential*) es $e^z=\exp z=\sum_{n\ge0}\dfrac{z^n}{n!}$. Por el criterio del cociente la serie converge absolutamente para todo $z\in\mathbb C$: su radio de convergencia es infinito ([cap. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html)), de modo que $\exp$ es una función entera con $(e^z)'=e^z$.

El resultado que decide todo lo demás es que la exponencial convierte sumas en productos.

**Proposición 5.2** (ley de los exponentes). Para todo $z,w\in\mathbb C$, $e^{z+w}=e^ze^w$. En consecuencia $e^z\ne0$, $e^{-z}=1/e^z$ y $e^{\bar z}=\overline{e^z}$.

La igualdad $e^{z+w}=e^ze^w$ ya está probada en el [cap. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html) (producto de dos series absolutamente convergentes y binomio de Newton); no se repite aquí. Lo que se necesita son sus consecuencias.

**Demostración · [Proposición 5.2](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#vc05-suma).** Con $w=-z$ queda $e^ze^{-z}=e^0=1$, así que $e^z\ne0$ y $e^{-z}=1/e^z$. Como los coeficientes de la serie son reales, la conjugada de cada suma parcial es la suma parcial en $\bar z$, y por continuidad $\overline{e^z}=e^{\bar z}$. $\blacksquare$

∎

Con $z=x+iy$ se tiene $e^{x+iy}=e^x e^{iy}$, y solo falta entender $e^{iy}$ con $y$ real.

**Teorema 5.3** (fórmula de Euler). Para todo $y\in\mathbb R$, $e^{iy}=\cos y+i\operatorname{sen}y$. En consecuencia $\lvert e^{iy}\rvert=1$ y, para $z=x+iy$,

$$
e^{x+iy}=e^x(\cos y+i\operatorname{sen}y),\qquad \lvert e^z\rvert=e^{\operatorname{Re}z},\qquad \arg e^z=\operatorname{Im}z .\tag{5.1}
$$

**Demostración · [Teorema 5.3](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#vc05-euler).** En la serie de $e^{iy}$, las potencias de $i$ se repiten con periodo cuatro: $i^{2m}=(-1)^m$ e $i^{2m+1}=(-1)^mi$. Separando los términos pares de los impares (se puede, porque la serie converge absolutamente),

$$
e^{iy}=\sum_{m\ge0}\frac{(-1)^my^{2m}}{(2m)!}+i\sum_{m\ge0}\frac{(-1)^my^{2m+1}}{(2m+1)!}=\cos y+i\operatorname{sen}y,
$$

porque esas son las series de Taylor de $\cos$ y $\operatorname{sen}$ reales ([Sucesiones y series, cap. 10](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html)). Como $\cos^2y+\operatorname{sen}^2y=1$, $\lvert e^{iy}\rvert=1$, y la última fórmula sale de [Proposición 5.2](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#vc05-suma). $\blacksquare$

∎

*Diagrama: **La fórmula de Euler en la circunferencia unidad.** Un punto $e^{i\theta}$ que recorre la circunferencia con sus proyecciones $\cos\theta$ y $\operatorname{sen}\theta$, y marcados los puntos $e^{i0}=1$, $e^{i\pi/2}=i$, $e^{i\pi}=-1$ y $e^{3i\pi/2}=-i$. A la derecha, la serie de $e^{i\theta}$ repartida en términos pares, que dan $\cos\theta$, e impares, que dan $i\operatorname{sen}\theta$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#05-diagrama-1))

**Observación 5.4** (La galería). $e^z$ ya apareció en el [cap. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html) como la serie de radio infinito; aquí es la protagonista. Es la función entera de periodo $2\pi i$ cuya franja de altura $2\pi$ cubre $\mathbb C\setminus\{0\}$. Con el coloreado de dominio se ve como bandas horizontales de color que se repiten cada $2\pi$, porque el color es el argumento, $\operatorname{Im}z$, y las bandas se aclaran hacia la derecha, porque el brillo marca el módulo $e^{\operatorname{Re}z}$.

*Diagrama: **La exponencial vista con el coloreado de dominio.** A la izquierda, el plano $z$ entre $\operatorname{Re}z=-2$ y $1{,}8$ y entre $\operatorname{Im}z=-7$ y $7$, coloreado con $f(z)=e^z$: bandas horizontales de color que se repiten cada $2\pi$ (el color es $\operatorname{Im}z$) y anillos de brillo que se aclaran hacia la derecha (el módulo es $e^{\operatorname{Re}z}$). Se marcan las franjas $-\pi<\operatorname{Im}z\le\pi$ y $\pi<\operatorname{Im}z\le3\pi$. A la derecha, el plano $w$ con el coloreado de la identidad: cada franja llena todo el plano salvo el origen, una vez, y el color de $z$ y el de $e^z$ coinciden.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#05-diagrama-2))

En el laboratorio se deforma una cuadrícula con $e^z$. Las rectas verticales, con $\operatorname{Re}z$ constante, van a circunferencias de radio $e^{\operatorname{Re}z}$; las horizontales, con $\operatorname{Im}z$ constante, van a rayos del ángulo $\operatorname{Im}z$. Como $\cos$ y $\operatorname{sen}$ tienen periodo $2\pi$ (la sección siguiente lo prueba sin geometría), $e^{z+2\pi i}=e^ze^{2\pi i}=e^z$ y las franjas horizontales de altura $2\pi$ se apilan sobre el mismo plano.

> **Laboratorio interactivo: Mira eᶻ deformar la cuadrícula: las rectas horizontales se vuelven rayos, las verticales círculos, y cada franja de altura 2π cubre el plano**
>
> Arrastra el punto $z$ en el plano de la izquierda y mira su imagen $w=e^z$ a la derecha: $\lvert w\rvert=e^{\operatorname{Re}z}$ y $\arg w=\operatorname{Im}z$. Arranca en $z=i\pi$, donde $e^{i\pi}=-1$. El deslizador de la franja mueve la banda de altura $2\pi$ que se resalta: sea cual sea el $y_0$, su imagen rellena todo el plano $w$ una vez, y los círculos huecos (los $z+2\pi ik$) muestran los otros puntos con la misma imagen. Activa el coloreado de dominio: $z$ y $e^z$ llevan siempre el mismo color.
>
> Arrastra el punto z (negro) en el panel de la izquierda con el ratón o el dedo, o usa los deslizadores. Los círculos huecos son z + 2πik: otros puntos con la misma imagen. El coloreado de dominio está explicado en el [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html).
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#05-lab-1

## La noción precisa de ángulo

En la escuela, un ángulo es una abertura medida con un transportador. Para que el análisis no dependa de un dibujo, aquí el ángulo se **define** con la exponencial. Lo que sigue prueba, usando solo las series, que existe $\pi$, que $t\mapsto e^{it}$ recorre la circunferencia unidad con periodo exacto $2\pi$ y que todo complejo no nulo tiene una forma polar.

**Proposición 5.5** (π y la forma polar). (a) $\cos$ tiene un menor cero positivo; se llama $\pi/2$. Entonces $e^{i\pi/2}=i$, $e^{i\pi}=-1$ y $e^{2\pi i}=1$. (b) La aplicación $t\mapsto e^{it}$ de $\mathbb R$ en la circunferencia unidad $\{\lvert w\rvert=1\}$ es sobreyectiva y $e^{it}=1$ si y solo si $t\in2\pi\mathbb Z$. (c) Todo $z\ne0$ se escribe $z=\lvert z\rvert e^{i\theta}$, y $\theta$ queda determinado salvo múltiplos enteros de $2\pi$.

**Demostración · [Proposición 5.5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#vc05-angulo).** (a) Los términos $2^{2n}/(2n)!$ de la serie de $\cos2$ son $1,\,2,\,\tfrac23,\,\tfrac4{45},\dots$ y, a partir del segundo, decrecen, así que la serie alternada cumple $\cos2\le1-2+\tfrac23=-\tfrac13<0$. Como $\cos0=1$ y $\cos$ es continua, hay un menor cero $p\in(0,2)$; se define $\pi=2p$. En $[0,p)$, $\cos>0$, luego $\operatorname{sen}'=\cos>0$ y $\operatorname{sen}>0$ en $(0,p]$; de $\operatorname{sen}^2=1-\cos^2$ sale $\operatorname{sen}p=1$, es decir, $e^{ip}=i$. Elevando, $e^{i\pi}=i^2=-1$ y $e^{2\pi i}=1$. (b) Sea $\lvert w\rvert=1$, $w=a+bi$. Multiplicando por una potencia de $i=e^{ip}$ (un giro de un cuarto de vuelta, que es $e^{ikp}$) se llega a $a,b\ge0$. En $[0,p]$, $\cos'=-\operatorname{sen}<0$ salvo en $0$, así que $\cos$ baja de forma estricta de $1$ a $0$ y toma el valor $a$ en un $t$; entonces $\operatorname{sen}t\ge0$ y $\operatorname{sen}^2t=1-a^2=b^2$ dan $\operatorname{sen}t=b$. Para la segunda afirmación, $e^{i(t+2\pi)}=e^{it}$ por la ley de exponentes y se puede suponer $t\in[0,2\pi)$; escribe $t=kp+u$ con $k\in\{0,1,2,3\}$ y $u\in[0,p)$. Si $e^{it}=1$, entonces $e^{iu}=i^{-k}$; pero $\operatorname{Re}e^{iu}=\cos u>0$ y $\operatorname{Im}e^{iu}\ge0$ obligan a $i^{-k}=1$, es decir $k=0$, y $\cos u=1$ obliga a $u=0$ por la monotonía de $\cos$. (c) Es (b) aplicado a $z/\lvert z\rvert$. Dos ángulos $\theta,\theta'$ de $z$ cumplen $e^{i(\theta-\theta')}=1$, luego difieren en $2\pi\mathbb Z$. $\blacksquare$

∎

**Definición 5.6** (argumento y argumento principal). El **argumento** (*argument*) de $z\ne0$ es el conjunto $\arg z=\{\theta\in\mathbb R:z=\lvert z\rvert e^{i\theta}\}=\theta_0+2\pi\mathbb Z$. El **argumento principal** (*principal argument*) es el único $\operatorname{Arg}z\in(-\pi,\pi]$. Un ángulo, como número, es un elemento de $\mathbb R$; como giro, un elemento de $\mathbb R/2\pi\mathbb Z$, que es la circunferencia misma.

La diferencia entre las dos lecturas es el corazón del capítulo: el argumento *como conjunto* es exacto y no tiene saltos, pero ninguna regla puede escoger de él **de forma continua** un número para todo $z$.

*Diagrama: **El ángulo como recta que se enrolla.** Arriba, la recta real con las marcas $0,2\pi,4\pi,-2\pi$ y la flecha $t\mapsto e^{it}$; abajo, la circunferencia unidad, a la que rectas punteadas llevan todas las marcas $2\pi k$ (azules) al punto $1$ y todas las marcas $\pi/2+2\pi k$ (verdes) al punto $i$. Dar una vuelta no cambia el punto, cambia el número de vueltas.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#05-diagrama-3))

**Ejemplo 5.7** (Arg no es aditivo). Sean $z=w=e^{3i\pi/4}$. Entonces $\operatorname{Arg}z+\operatorname{Arg}w=3\pi/2$, pero $zw=e^{3i\pi/2}=-i$ tiene $\operatorname{Arg}(zw)=-\pi/2$. La igualdad $\arg(zw)=\arg z+\arg w$ vale como igualdad de **conjuntos** (suma $\theta+\theta'$ con $\theta\in\arg z$, $\theta'\in\arg w$); con el principal falla por un múltiplo de $2\pi$.

## Funciones trigonométricas e hiperbólicas en ℂ

**Definición 5.8** (seno, coseno y sus hiperbólicos). Para $z\in\mathbb C$,

$$
\cos z=\frac{e^{iz}+e^{-iz}}2,\quad \operatorname{sen}z=\frac{e^{iz}-e^{-iz}}{2i},\quad \cosh z=\frac{e^{z}+e^{-z}}2,\quad \operatorname{senh}z=\frac{e^{z}-e^{-z}}{2}.\tag{5.2}
$$

Son las **funciones trigonométricas** y las **hiperbólicas** (*hyperbolic sine and cosine*). Cada una es entera. Sus series de Taylor son las de las funciones reales con $z$ en lugar de $x$, porque la de $e^{\pm iz}$ y la de $e^{\pm z}$ se combinan igual que en el caso real; en particular coinciden con $\cos x$, $\operatorname{sen}x$ en el eje real.

De la ley de exponentes salen sin esfuerzo las identidades: $\cos^2z+\operatorname{sen}^2z=1$ para **todo** $z$ (que no obliga a $\lvert\cos z\rvert\le1$), las fórmulas de la suma $\operatorname{sen}(z+w)=\operatorname{sen}z\cos w+\cos z\operatorname{sen}w$ y las que ligan los dos mundos,

$$
\cos(iy)=\cosh y,\qquad \operatorname{sen}(iy)=i\operatorname{senh}y .\tag{5.3}
$$

Cada una de las cuatro funciones es la otra con el eje girado un cuarto de vuelta: multiplicar por $i$ intercambia las trigonométricas con las hiperbólicas.

*Diagrama: **Una sola exponencial, cuatro funciones.** A la izquierda, $e^{iz}$ y $e^{-iz}$ producen $\cos z$ (media suma) y $\operatorname{sen}z$ (semidiferencia dividida por $i$); a la derecha, $e^{z}$ y $e^{-z}$ producen $\cosh z$ y $\operatorname{senh}z$. Entre los dos lados, las flechas $z\mapsto iz$: $\cos(iz)=\cosh z$, $\operatorname{sen}(iz)=i\operatorname{senh}z$. Debajo, la fila de ceros: $\operatorname{sen}$ en $k\pi$ y $\cos$ en $\pi/2+k\pi$, todos reales.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#05-diagrama-4))

En la recta real, $\lvert\operatorname{sen}x\rvert\le1$. El laboratorio muestra lo que sucede cuando $z$ sale de la recta.

> **Laboratorio interactivo: Sube z por encima del eje real y mira |sen z| crecer sin cota, al contrario que en la recta**
>
> Mueve $z=x+iy$ por el plano, que está coloreado con el coloreado de dominio de $\operatorname{sen}z$: los ceros, en $k\pi$, son los puntos donde los colores dan una vuelta. La gráfica de la derecha muestra $\lvert\operatorname{sen}(x+iy)\rvert$ contra $x$ para el $y$ elegido, junto a $\lvert\operatorname{sen}x\rvert$. Con $y=0$ nunca pasa de $1$. Sube $y$ hasta $3$ o más, y compara con las dos rectas verdes. Con el botón de $\pi/2+3i$ la lectura da el valor exacto.
>
> Arrastra el punto z (negro) en el plano, con el ratón o el dedo, o usa los deslizadores. En la gráfica, la curva punteada es |sen x| (el seno de siempre), la de color cálido es |sen(x + iy)| y las dos rectas verdes son las cotas exactas senh |y| y cosh y.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#05-lab-2

Lo que se ve tiene fórmula.

**Proposición 5.9** (módulo del seno). Para $z=x+iy$, $\operatorname{sen}z=\operatorname{sen}x\cosh y+i\cos x\operatorname{senh}y$ y

$$
\lvert\operatorname{sen}z\rvert^2=\operatorname{sen}^2x+\operatorname{senh}^2y .\tag{5.4}
$$

Por tanto $\operatorname{senh}\lvert y\rvert\le\lvert\operatorname{sen}z\rvert\le\cosh y$, $\operatorname{sen}z=0$ si y solo si $z\in\pi\mathbb Z$, y $\operatorname{sen}$ no está acotada en $\mathbb C$.

**Demostración · [Proposición 5.9](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#vc05-modulo-sen).** La fórmula de la suma con $\cos(iy)=\cosh y$ y $\operatorname{sen}(iy)=i\operatorname{senh}y$ da la parte real e imaginaria. Entonces $\lvert\operatorname{sen}z\rvert^2=\operatorname{sen}^2x\cosh^2y+\cos^2x\operatorname{senh}^2y$ y, con $\cosh^2y=1+\operatorname{senh}^2y$, queda $\operatorname{sen}^2x+(\operatorname{sen}^2x+\cos^2x)\operatorname{senh}^2y$. Las cotas salen de $0\le\operatorname{sen}^2x\le1$ y $1+\operatorname{senh}^2y=\cosh^2y$. Si $\operatorname{sen}z=0$, la suma de dos cuadrados reales es cero y $\operatorname{sen}x=0$, $\operatorname{senh}y=0$, o sea $y=0$ y $x\in\pi\mathbb Z$. Para $z=iy$, $\lvert\operatorname{sen}(iy)\rvert=\operatorname{senh}y\to\infty$. $\blacksquare$

∎

Con $\pi/2+3i$ la fórmula da $\lvert\operatorname{sen}(\pi/2+3i)\rvert=\cosh3=10{,}067662$, y $\lvert\operatorname{sen}(3i)\rvert=\operatorname{senh}3=10{,}017875$. Que esto no pueda evitarse en una función entera que no sea constante tiene una razón general, que se ve en el [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html). Aquí basta ver por dónde se escapan $\operatorname{sen}$ y $\cos$: por la dirección imaginaria.

## El logaritmo y sus infinitas determinaciones

> **Imagínalo así.** Un estacionamiento en espiral tiene infinitos pisos y, desde arriba, parece un solo círculo: si solo ves la posición en planta no sabes en qué piso estás. Subir un piso es dar una vuelta completa. El logaritmo es la pregunta «¿en qué piso?», y por eso tiene infinitas respuestas: todas las que corresponden a la misma planta.

La exponencial real es inyectiva y su inversa es el logaritmo natural. La compleja no es inyectiva (es periódica), así que su inversa no es una función. Se define como relación.

**Definición 5.10** (logaritmo). Para $z\ne0$, el **logaritmo** (*logarithm*) de $z$ es el conjunto $\log z=\{w\in\mathbb C:e^w=z\}$. Cualquier elemento es **un** logaritmo (una **determinación**) de $z$. El cero no tiene logaritmo. El **logaritmo principal** (*principal logarithm*) es $\operatorname{Log}z=\ln\lvert z\rvert+i\operatorname{Arg}z$.

**Proposición 5.11** (los valores del logaritmo). Para $z\ne0$, $\log z=\{\ln\lvert z\rvert+i\theta:\theta\in\arg z\}=\operatorname{Log}z+2\pi i\mathbb Z$. En particular $e^z$ toma todos los valores no nulos, y $e^z=e^{z'}$ si y solo si $z-z'\in2\pi i\mathbb Z$.

**Demostración · [Proposición 5.11](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#vc05-log-valores).** Sea $w=u+iv$. Por [Teorema 5.3](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#vc05-euler), $e^w=e^ue^{iv}$ tiene módulo $e^u$ y argumento $v$. Así, $e^w=z$ equivale a $e^u=\lvert z\rvert$, es decir $u=\ln\lvert z\rvert$, y a $e^{iv}=z/\lvert z\rvert$, es decir $v\in\arg z$ por [Proposición 5.5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#vc05-angulo). Como $\arg z=\operatorname{Arg}z+2\pi\mathbb Z$, queda la segunda descripción. La última afirmación aplica esto a $z=e^{z'}$. $\blacksquare$

∎

**Observación 5.12** (La galería). $\operatorname{Log}z$ y $\sqrt z$ entran en la galería con la **rama principal**: $\operatorname{Arg}\in(-\pi,\pi]$ y corte en el semieje real negativo, que es la que usan NumPy, C y casi todo el software. Vuelven en el [cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html) (el logaritmo en regiones simplemente conexas), el [cap. 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html), el [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html) (el corte de rama en las integrales reales) y el [cap. 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html). Por ejemplo, $\operatorname{Log}(1+i)=0{,}346574+0{,}785398\,i$, y $\operatorname{Log}(-1)=i\pi$.

*Diagrama: **El coloreado de dominio de Log z.** A la izquierda, $\operatorname{Log}z$ con el coloreado del cap. 1: un cero de orden uno en $z=1$ (los colores dan una vuelta antihoraria) y un salto de color a lo largo del semieje real negativo, el corte, donde la parte imaginaria cae de $\pi$ a $-\pi$. A la derecha, el plano $\operatorname{Log}z$ visto como la franja $-\pi<\operatorname{Im}<\pi$ en la que $e^w$ es biyectiva, con las dos orillas $\pm i\pi$ que se pegan al cerrar el corte.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#05-diagrama-5))

Cada elemento de $\log z$ es otra determinación del mismo punto. El logaritmo convierte productos en sumas, pero como relación entre conjuntos: $\log(zw)=\log z+\log w$ (todas las sumas posibles). Con el principal falla: con $z=w=e^{3i\pi/4}$, $\operatorname{Log}z+\operatorname{Log}w=\tfrac{3\pi}2i$ y $\operatorname{Log}(zw)=-\tfrac\pi2i$. La diferencia es $2\pi i$.

> **Laboratorio interactivo: Da vueltas alrededor del origen con log z y mira saltar de una hoja a la siguiente en la superficie de Riemann**
>
> Arrastra $z$ alrededor del origen en el plano de la izquierda. El ángulo continuo $\theta$ no se reinicia al cruzar el semieje negativo: sigue creciendo, y en la superficie de la derecha el punto sube a la hoja siguiente. $\operatorname{Log}z$, que usa solo la hoja principal, salta; $\log z=\ln r+i\theta$, no. Con los botones das una vuelta completa sin mover $z$: el punto del plano es el mismo, pero el logaritmo cambia en $2\pi i$. Gira la vista para ver cómo las hojas se apilan en una escalera de caracol. Arranca en $z=1+i$, con $\operatorname{Log}z=0{,}346574+0{,}785398i$.
>
> Arrastra el punto z en el plano de la izquierda dando vueltas alrededor del origen, con el ratón o el dedo, o usa los deslizadores y los botones. El ángulo θ no salta al cruzar el semieje negativo: sigue creciendo, y el punto sube a la hoja siguiente de la superficie. Se dibujan tres hojas (θ entre −3π y 3π).
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#05-lab-3

Ahora sí se puede ver dónde es holomorfo el logaritmo principal.

**Teorema 5.13** (Log es holomorfa fuera del corte). $\operatorname{Log}$ es holomorfa en $\mathbb C\setminus(-\infty,0]$, con $(\operatorname{Log}z)'=1/z$, y no es continua en ningún punto del semieje real negativo: allí tiene límite $\ln\lvert x\rvert+i\pi$ por arriba y $\ln\lvert x\rvert-i\pi$ por abajo.

**Demostración · [Teorema 5.13](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#vc05-log-hol).** Para $z=x+iy\notin(-\infty,0]$ se tiene $\lvert z\rvert+x>0$, y $\operatorname{Arg}z=2\arctan\dfrac y{\lvert z\rvert+x}$ (de $\tan\frac\theta2=\dfrac{\operatorname{sen}\theta}{1+\cos\theta}$), que es continua; con $\ln\lvert z\rvert$ continua, $\operatorname{Log}$ lo es en el plano cortado. Si $w=\operatorname{Log}z$ y $w'=\operatorname{Log}(z+h)$, entonces $w'\to w$ cuando $h\to0$, $w'\ne w$ si $h\ne0$ (porque $e^{w'}=z+h\ne z=e^w$) y

$$
\frac{\operatorname{Log}(z+h)-\operatorname{Log}z}{h}=\frac{w'-w}{e^{w'}-e^{w}}\longrightarrow\frac1{(e^z)'\big|_{z=w}}=\frac1{e^w}=\frac1z,
$$

porque $e^z$ es derivable con derivada $e^z\ne0$. En $x<0$, $\operatorname{Arg}(x+iy)\to\pi$ si $y\to0^+$ y $\to-\pi$ si $y\to0^-$. $\blacksquare$

∎

El corte no es un defecto de la definición: ninguna otra elección lo evita.

**Teorema 5.14** (no hay logaritmo continuo en ℂ∖{0}). No existe $L:\mathbb C\setminus\{0\}\to\mathbb C$ continua con $e^{L(z)}=z$. Tampoco existe sobre la circunferencia unidad.

La idea: si hubiera una, al dar una vuelta a la circunferencia volverías al mismo punto con un logaritmo que subió $2\pi i$, pero $L$ es una función, así que daría dos valores en un punto.

**Demostración · [Teorema 5.14](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#vc05-sin-rama).** Si $L$ existiera, sea $g(t)=L(e^{it})-it$ para $t\in[0,2\pi]$. Es continua y $e^{g(t)}=e^{L(e^{it})}e^{-it}=1$, así que $g(t)\in2\pi i\mathbb Z$ por [Proposición 5.11](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#vc05-log-valores). Una función continua de un intervalo con valores en un conjunto discreto es constante: $g(2\pi)=g(0)$. Pero $g(2\pi)=L(1)-2\pi i$ y $g(0)=L(1)$. Contradicción. $\blacksquare$

∎

*Diagrama: **Por qué no hay logaritmo continuo.** A la izquierda, la circunferencia unidad con una flecha que la recorre una vez. A la derecha, la gráfica de $t\mapsto\operatorname{Im}L(e^{it})$, que tendría que ser una curva continua contenida en una de las rectas $\operatorname{Im}=t+2\pi k$. La curva empieza en $t=0$ sobre la recta $k$ y termina en $t=2\pi$ sobre la recta $k+1$: no puede saltar de una recta a otra sin dejar de ser continua.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#05-diagrama-6))

Se llama **rama** (*branch*) del logaritmo en un abierto $U\subset\mathbb C\setminus\{0\}$ a una función continua $L:U\to\mathbb C$ con $e^{L(z)}=z$. La rama principal es una en el plano cortado. Si $L_1,L_2$ son ramas en una región $U$, $L_1-L_2$ es continua con valores en $2\pi i\mathbb Z$, luego constante por conexidad: las ramas de una región difieren en $2\pi ik$. Toda rama es holomorfa con $L'=1/z$ (misma cuenta que arriba). El capítulo [8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html) prueba que en cualquier región simplemente conexa que no contiene $0$ **sí** hay una.

## Potencias zᵃ y raíces

La potencia de exponente complejo se define con el logaritmo, igual que en el caso real $x^a=e^{a\ln x}$.

**Definición 5.15** (potencia compleja). Para $z\ne0$ y $a\in\mathbb C$, $z^a=\{e^{aw}:w\in\log z\}$, es decir, $z^a=\{e^{a(\operatorname{Log}z+2\pi ik)}:k\in\mathbb Z\}$. El **valor principal** (*principal value*) es el de $k=0$, $e^{a\operatorname{Log}z}$. El símbolo $e^z$ sin más significa siempre la exponencial de la definición [Definición 5.1](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#vc05-exp), no la potencia de base $e$.

Cada vuelta alrededor del origen cambia el logaritmo de la base en $2\pi i$ y, con él, el valor de la potencia en el factor $e^{2\pi ia}$. La pregunta es cuántos valores distintos produce eso.

> **Laboratorio interactivo: Predice cuántos valores distintos tienen iⁱ, (−1)^(1/3) y 2^√2, y compruébalo dando vueltas al origen**
>
> Elige una de las tres potencias y escribe tu predicción antes de empezar: ¿cuántos números distintos puede valer? Fija la predicción para abrir los controles. Cada vuelta alrededor del origen reemplaza $k$ por $k\pm1$ en $e^{a(\operatorname{Log}z+2\pi ik)}$. La gráfica pone los valores sobre el plano con el argumento como ángulo y el módulo comprimido; el contador dice cuántos valores distintos has visto. Da hasta 60 vueltas en cada sentido y, cuando quieras, revela la respuesta.
>
> Primero elige una potencia y escribe tu predicción: ¿cuántos números distintos puede valer? Después fíjala y da vueltas: cada vuelta alrededor del origen cambia el logaritmo de la base en ±2πi, y con ello el valor de la potencia. El radio del dibujo comprime los módulos (la circunferencia punteada es |w| = 1; el centro, 0; el borde, ∞).
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#05-lab-4

Ahora se puede contar con exactitud.

**Teorema 5.16** (cuántos valores tiene zᵃ). Sea $z\ne0$. (a) Si $a\in\mathbb Z$, $z^a$ tiene un solo valor, $z\cdots z$ ($a$ veces) o su inverso. (b) Si $a=p/q$ con $p,q$ enteros primos entre sí y $q\ge2$, tiene exactamente $q$ valores, $e^{a\operatorname{Log}z}e^{2\pi ikp/q}$, $k=0,\dots,q-1$. (c) Si $a\in\mathbb R\setminus\mathbb Q$ o si $a\notin\mathbb R$, tiene infinitos valores, todos distintos entre sí.

**Demostración · [Teorema 5.16](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#vc05-n-valores).** Los valores son $e^{a\operatorname{Log}z}\,e^{2\pi iak}$, y el primer factor no depende de $k$ ni se anula. Así, $k$ y $k'$ dan el mismo valor si y solo si $e^{2\pi ia(k-k')}=1$. Si $a$ es real, por [Proposición 5.5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#vc05-angulo) esto pasa si y solo si $a(k-k')\in\mathbb Z$. Con $a\in\mathbb Z$ siempre; con $a=p/q$ irreducible, si y solo si $q$ divide a $k-k'$ (porque $q$ divide a $p(k-k')$ y es primo con $p$), lo que da exactamente $q$ clases; con $a$ irracional, $a(k-k')\in\mathbb Z$ exige $k=k'$. Si $a=\alpha+i\beta$ con $\beta\ne0$, $\lvert e^{2\pi iak}\rvert=e^{-2\pi\beta k}$, que es distinto para cada $k$. $\blacksquare$

∎

Con esto las tres potencias del laboratorio quedan decididas. El exponente de $i^{\,i}$ no es real, así que tiene infinitos valores, $e^{-\pi/2-2\pi k}$ con $k\in\mathbb Z$: el principal es $e^{-\pi/2}=0{,}207880$ y los demás lo multiplican por $e^{-2\pi}$ cada vuelta. $(-1)^{1/3}$ tiene tres, las raíces cúbicas de $-1$: $e^{i\pi/3}$, $-1$ y $e^{-i\pi/3}$. $2^{\sqrt2}$ tiene infinitos, todos de módulo $2^{\sqrt2}=2{,}665144$ (el principal) y argumentos $2\pi\sqrt2\,k$ módulo $2\pi$ que no se repiten nunca.

*Diagrama: **Cómo calcular z^a y cuántos valores tiene.** Diagrama de flujo: ¿$z=0$? (si $a$ tiene parte real positiva, $0^a=0$; si no, no está definida); se calcula $\ln\lvert z\rvert$ y $\operatorname{Arg}z$; el valor principal es $e^{a\operatorname{Log}z}$; ¿$a$ es entero? (un valor); ¿es racional $p/q$? ($q$ valores, se multiplica por $e^{2\pi ik p/q}$); ¿es irracional o no real? (infinitos, multiplicando por $e^{2\pi ika}$).* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#05-diagrama-7))

El caso $a=1/n$ son las **raíces** (*roots*): $z^{1/n}=\{\sqrt[n]{\lvert z\rvert}\,e^{i(\operatorname{Arg}z+2\pi k)/n}:k=0,\dots,n-1\}$, las $n$ raíces de De Moivre ([Sistemas numéricos, cap. 11](https://aaramirez.github.io/mate-numeros/11-forma-polar.html)). Con $\sqrt z$ se acostumbra a escribir el valor principal, $\sqrt z=e^{\frac12\operatorname{Log}z}$, que tiene parte real $\ge0$ y que es holomorfo en el plano cortado, igual que $\operatorname{Log}$. Cualquier propiedad de «ley de exponentes» debe tomarse con cuidado, porque la propiedad $\sqrt{zw}=\sqrt z\sqrt w$ es de conjuntos, no del principal:

**Ejemplo 5.17** (la raíz cuadrada del producto). Con $z=w=-1$, $\sqrt z\sqrt w=i\cdot i=-1$ pero $\sqrt{zw}=\sqrt1=1$. Como conjuntos, $(zw)^{1/2}=\{\pm1\}$ y $z^{1/2}w^{1/2}=\{\pm i\}\{\pm i\}=\{\pm1\}$: coinciden. Por otro lado, $\sqrt{1+i}=2^{1/4}e^{i\pi/8}=1{,}098684+0{,}455090\,i$, y el otro valor es $-1{,}098684-0{,}455090\,i$.

Un último hecho que sirve en el [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html): la potencia principal es holomorfa en el plano cortado, con $(z^a)'=az^{a-1}$. Por la regla de la cadena, $(e^{a\operatorname{Log}z})'=e^{a\operatorname{Log}z}\cdot a/z=ae^{(a-1)\operatorname{Log}z}$, y es el ejercicio 9.

## Puntos de ramificación, cortes y superficies de Riemann

Cuando $z$ da una vuelta en torno al origen, $\log z$ cambia en $2\pi i$, $\sqrt z$ cambia de signo y, con otro exponente, $z^a$ se multiplica por $e^{2\pi ia}$. Cerca de $z=1$ nada de eso sucede: un lazo pequeño alrededor de $1$ devuelve el mismo valor. El origen es especial.

**Definición 5.18** (punto de ramificación). Sea $f$ una determinación de una función multivaluada ($\log z$, $z^a$, $\sqrt{z^2-1}$…) en un disco pequeño pinchado $0<\lvert z-c\rvert<\varepsilon$, elegida de forma continua a lo largo de la circunferencia $\lvert z-c\rvert=\varepsilon/2$. El punto $c$ es un **punto de ramificación** (*branch point*) si, al dar una vuelta completa, $f$ no regresa a su valor inicial. Su **orden** es el menor número de vueltas que hace falta para regresar (infinito si nunca regresa). El punto $\infty$ se trata igual, con el lazo $\lvert z\rvert=R$ grande, o con $w=1/z$.

Para $\sqrt z$, cuando $\theta$ sube en $2\pi$, $\sqrt z=\sqrt re^{i\theta/2}$ se multiplica por $e^{i\pi}=-1$: no regresa, pero tras dos vueltas sí; el origen es un punto de ramificación de orden $2$. Para $\log z$, cada vuelta suma $2\pi i$ y nunca regresa: el origen es un punto de ramificación de orden infinito (**logarítmico**). En ambos casos $\infty$ también lo es, con el lazo grande, y en ningún otro punto. Los **cortes** son lo que hace falta para obtener una función de verdad.

**Definición 5.19** (corte de rama). Un **corte de rama** (*branch cut*) es una curva que une puntos de ramificación (o uno de ellos con $\infty$) y que se retira del dominio, de modo que ningún lazo en lo que queda rodea a un solo punto de ramificación. Fuera del corte, la determinación es una función holomorfa. El corte no es único: elegirlo es elegir la rama.

En el laboratorio, el corte de $\sqrt z$ se gira alrededor del origen. La rama que se muestra es la que tiene $\theta\in(\alpha-2\pi,\alpha]$; con $\alpha=\pi$ es la rama principal.

> **Laboratorio interactivo: Mueve el corte de rama de √z y mira cambiar dónde la función es discontinua**
>
> Gira el corte con el deslizador de $\alpha$ y mira cómo el salto de color, que dice que $\sqrt z$ pasa a $-\sqrt z$, acompaña a la semirrecta cálida. Mueve $z$ por una circunferencia (arrastrándolo, o con el botón de recorrido) y mira cómo $w=\sqrt z$ recorre media circunferencia y, al cruzar el corte, salta al otro extremo. La lectura da, justo antes y justo después del corte, los dos valores y el salto $2\sqrt r\,e^{i\alpha/2}$. Con $\alpha=180^\circ$ y $r=1$, los valores son $i$ y $-i$.
>
> Gira el corte con el deslizador de α, o arrastra el punto z en el plano de la izquierda. El corte es la semirrecta de color cálido desde el origen. La rama de √z que se muestra es la que tiene el ángulo de z entre α − 2π y α; con α = 180° es la rama principal.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#05-lab-5

Cambiar el corte no cambia la función «en esencia»: cambia qué dos valores se llaman $\sqrt z$. Y hay cortes más sutiles, que unen dos puntos de ramificación.

**Ejemplo 5.20** (√(z²−1) con corte en [−1,1]). $f(z)=\sqrt{z^2-1}$ tiene como puntos de ramificación $\pm1$ y no $\infty$: un lazo grande rodea a los dos y, para $z$ grande, $f(z)\approx z$, que regresa a su valor tras una vuelta. Un corte que une $1$ y $-1$ basta. Una rama concreta es $F(z)=z\sqrt{1-1/z^2}$ con la raíz principal. $1-1/z^2\in(-\infty,0]$ equivale a $z^2\in(0,1]$, o sea $z\in[-1,1]\setminus\{0\}$, así que $F$ es holomorfa en $\mathbb C\setminus[-1,1]$, y $F^2=z^2(1-1/z^2)=z^2-1$. Por ejemplo $F(2i)=2i\sqrt{1+1/4}=2i\cdot1{,}118034=2{,}236068\,i$.

Cortar es una manera de resolver el problema; otra es **no** cortar y cambiar el dominio. La **superficie de Riemann** (*Riemann surface*) de una función multivaluada es un espacio sobre el que la función **sí** es univaluada, formado por una copia del plano (una **hoja**, *sheet*) para cada determinación, pegadas a lo largo de los cortes.

**Proposición 5.21** (las superficies de √z y de log z). (a) La superficie de $\sqrt z$ es $R_2=\{(z,w):w^2=z\}$, con $w\mapsto(w^2,w)$ biyección de $\mathbb C$ en $R_2$; la proyección $(z,w)\mapsto z$ es dos a uno salvo en $0$. (b) La de $\log z$ es $R_\infty=\{(z,w):e^w=z\}$, con $w\mapsto(e^w,w)$ biyección de $\mathbb C$ en $R_\infty$; la proyección es infinitos a uno. En ambas, la función $(z,w)\mapsto w$ es univaluada y es una coordenada.

Las dos afirmaciones se comprueban en una línea: dado $w$, el punto $(z,w)$ de $R_2$ queda determinado por $z=w^2$, y el de $R_\infty$ por $z=e^w$; y cada $(z,w)$ de $R_\infty$ viene de su $w$. Lo que importa es la geometría de cómo se pegan las hojas.

*Diagrama: **La superficie de √z: dos hojas pegadas en cruz.** Dos hojas, una sobre otra, cada una un plano cortado a lo largo del semieje real negativo. El borde superior del corte de la hoja de arriba se pega al borde inferior del corte de la hoja de abajo, y el borde superior de la de abajo al inferior de la de arriba. Una trayectoria que da una vuelta alrededor del origen empieza en una hoja y termina en la otra; con dos vueltas regresa. El origen es el único punto donde las hojas se tocan.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#05-diagrama-8))

La del logaritmo tiene tantas hojas como enteros, y como cada vuelta sube una hoja, quedan apiladas en una escalera de caracol, una **hélice** infinita sin escalones.

*Diagrama: **La superficie de Riemann de log z y la exponencial como recubrimiento (*covering*: muchas copias de la superficie caen sobre cada punto del plano).** Arriba, la hélice con las hojas $k=-1,0,1$, cada una de altura $2\pi$ (el ángulo continuo $\theta$), apiladas sobre el plano de $z$, con los cortes alineados y el eje de la hélice sobre el origen. Abajo, el plano $z$ con el punto $z_0$ y las infinitas alturas $\theta_0+2\pi k$ que caen sobre él: es el mismo punto con logaritmos $\ln r+i(\theta_0+2\pi k)$. Se señala que la proyección de la hélice al plano es $e^w$ y que la función $w=\log z$ es la altura y el módulo.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#05-diagrama-9))

La exponencial es el mapa entre esas dos descripciones: $w\mapsto e^w$ lleva la franja $\{\theta_0<\operatorname{Im}w\le\theta_0+2\pi\}$ sobre una hoja, y el plano entero $w$ sobre la superficie. Ver el logaritmo como un plano de $w$ que se enrolla sobre el plano de $z$ explica el patrón del capítulo: dar la vuelta al origen es subir de hoja. En el [cap. 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html) se retoma con la continuación analítica y la monodromía (*monodromy*: cómo cambia una determinación al recorrer un lazo cerrado).

*Diagrama: **El corte de las ramas principales y el cero con signo** (*signed zero*: en la coma flotante $+0$ y $-0$ son valores distintos). A la izquierda, el plano con el semieje real negativo como corte y el punto $-1$ ampliado: $-1+0i$ cae en la orilla de arriba, con $\operatorname{Arg}=+\pi$, y $-1-0i$ en la de abajo, con $\operatorname{Arg}=-\pi$. A la derecha, una tabla con lo que da NumPy en esos dos puntos: $\log$, $\sqrt{\ }$ y $\operatorname{angle}$, y el salto $2\pi i$ del logaritmo entre una orilla y otra.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#05-diagrama-10))

### Práctica (en la terminal): Los cortes de rama de NumPy y el cero con signo

Vas a comprobar con NumPy dónde pone el corte de rama `numpy.log` y `numpy.sqrt`, medir el salto de $2\pi i$ y ver que el cero con signo del estándar **IEEE 754** (*IEEE Standard for Floating-Point Arithmetic*, norma de aritmética de coma flotante del Instituto de Ingenieros Eléctricos y Electrónicos) decide de qué lado cae un número que está justo sobre el corte. Trabaja en la carpeta `compleja` del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), con el entorno activado:

```
# Windows
cd $HOME\compleja
.venv\Scripts\activate

# macOS y Linux
cd ~/compleja
source .venv/bin/activate
```

1. Guarda este programa como `ramas_numpy.py` y ejecútalo con `python ramas_numpy.py`.

```
"""Cortes de rama de numpy.log y numpy.sqrt, y el papel del cero con signo.

Uso: python ramas_numpy.py     (necesita coloreado.py del cap. 1 en la carpeta)
"""
import numpy as np
import matplotlib.pyplot as plt
from coloreado import colorear

eps = 1e-12
arriba = complex(-1.0, +eps)      # justo encima del semieje real negativo
abajo = complex(-1.0, -eps)       # justo debajo

print("1) Un punto justo arriba y justo debajo del corte")
for nombre, z in (("arriba", arriba), ("abajo", abajo)):
    print(f"   {nombre:6s} z = -1{z.imag:+.0e}j  log = {np.log(z):.4f}  sqrt = {np.sqrt(z):.4f}")
salto = np.log(arriba) - np.log(abajo)
print(f"   salto de log: {salto:.4f}   (2*pi*i = {2j * np.pi:.4f})")

print("2) Sobre el corte: el cero con signo decide el lado")
for im in (0.0, -0.0):
    z = complex(-1.0, im)
    w = complex(-4.0, im)
    print(f"   z = {z!r:7s} log = {np.log(z):.4f}  angle = {np.angle(z):+.4f}")
    print(f"   w = {w!r:7s} sqrt = {np.sqrt(w):.4f}")

print("3) Lejos del corte (semieje positivo) no hay salto")
d = np.log(complex(2, eps)) - np.log(complex(2, -eps))
print(f"   log(2+1e-12j) - log(2-1e-12j) = {d:.1e}")

print("4) NumPy no pasa a los complejos por su cuenta")
with np.errstate(invalid="ignore"):
    print(f"   np.log(-1.0) = {np.log(-1.0)}    np.log(-1.0+0j) = {np.log(-1.0 + 0j):.4f}")

fig, ejes = plt.subplots(1, 2, figsize=(10, 4.5))
colorear(np.log, (-3, 3), (-3, 3), ax=ejes[0], titulo="np.log: el salto de color es el corte")
colorear(np.sqrt, (-3, 3), (-3, 3), ax=ejes[1], titulo="np.sqrt: el corte está en el mismo lugar")
fig.tight_layout()
plt.savefig("ramas_numpy.png", dpi=120)
plt.show()
```

2. Mira la figura `ramas_numpy.png`. En esta máquina la salida de texto fue:

```
1) Un punto justo arriba y justo debajo del corte
   arriba z = -1+1e-12j  log = 0.0000+3.1416j  sqrt = 0.0000+1.0000j
   abajo  z = -1-1e-12j  log = 0.0000-3.1416j  sqrt = 0.0000-1.0000j
   salto de log: 0.0000+6.2832j   (2*pi*i = 0.0000+6.2832j)
2) Sobre el corte: el cero con signo decide el lado
   z = (-1+0j) log = 0.0000+3.1416j  angle = +3.1416
   w = (-4+0j) sqrt = 0.0000+2.0000j
   z = (-1-0j) log = 0.0000-3.1416j  angle = -3.1416
   w = (-4-0j) sqrt = 0.0000-2.0000j
3) Lejos del corte (semieje positivo) no hay salto
   log(2+1e-12j) - log(2-1e-12j) = 0.0e+00+1.0e-12j
4) NumPy no pasa a los complejos por su cuenta
   np.log(-1.0) = nan    np.log(-1.0+0j) = 0.0000+3.1416j
```

**Qué observar:** `numpy.log` y `numpy.sqrt` ponen el corte en el semieje real negativo y toman $\operatorname{Arg}\in(-\pi,\pi]$: justo encima, el logaritmo vale $+i\pi$ y la raíz $+i$; justo debajo, $-i\pi$ y $-i$, y la diferencia es el salto $2\pi i$ del logaritmo. Sobre el corte decide el **cero con signo**: $-1+0j$ cae del lado de arriba y $-1-0j$ del de abajo, igual que $\sqrt{-4+0j}=2j$ y $\sqrt{-4-0j}=-2j$. En el semieje positivo la diferencia es del tamaño de `eps`: no hay salto. En la figura, el salto de color sigue el semieje negativo y los ceros y polos se leen como en el cap. 1. Prueba con `eps = 1e-3` y con `eps = 1e-300` y mira cómo cambia la salida.

> **En la práctica.** **La rama principal vive en el estándar de punto flotante.** Los números de coma flotante tienen un cero con signo ($+0$ y $-0$ son distintos en el estándar [IEEE 754](https://en.wikipedia.org/wiki/IEEE_754)) y las bibliotecas de funciones elementales complejas lo usan para saber de qué lado del corte cae un número que está justo sobre él. La nota de Kahan, [«Branch cuts for complex elementary functions, or much ado about nothing's sign bit»](https://people.freebsd.org/~das/kahan86branch.pdf) (1987), muestra que, con el cero con signo, funciones como la raíz cuadrada son continuas hasta el corte por cada una de las dos orillas; sin él, una orilla tendría que ser discontinua. Eso es lo que hacen `numpy.log` y `numpy.sqrt`, `clog` y `csqrt` de `<complex.h>` en C y `cmath` en Python, todas con el corte de las ramas principales en el semieje negativo. Los sistemas de álgebra simbólica prefieren no evaluar: `sympy` mantiene $i^i$ como `I**I`, y `sympy.N(sympy.I**sympy.I)` da $0{,}207880$, igual que `mpmath.power(1j, 1j)`. En los asistentes de demostración (*proof assistants*, programas que comprueban demostraciones paso a paso) la rama principal es una definición con nombre: en Lean y su biblioteca matemática Mathlib, [`Complex.log`](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Analysis/SpecialFunctions/Complex/Log.html) toma la parte imaginaria en $(-\pi,\pi]$ y, por convención, `Complex.log 0 = 0`.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Calcula $e^{2+i\pi}$, $e^{i\pi/2}$ y $\operatorname{Log}(-e)$.

**Pista.** Usa $e^{x+iy}=e^x(\cos y+i\operatorname{sen}y)$ y $\operatorname{Log}z=\ln\lvert z\rvert+i\operatorname{Arg}z$.

**Solución.** $e^{2+i\pi}=e^2(\cos\pi+i\operatorname{sen}\pi)=-e^2=-7{,}389056$. $e^{i\pi/2}=i$. $\operatorname{Log}(-e)=\ln e+i\pi=1+i\pi$.

**Ejercicio 5.2** ★☆☆. Resuelve $e^z=1+i$ y da todas las soluciones.

**Pista.** Las soluciones son $\log(1+i)=\operatorname{Log}(1+i)+2\pi i\mathbb Z$.

**Solución.** $\lvert1+i\rvert=\sqrt2$ y $\operatorname{Arg}(1+i)=\pi/4$, así que $z=\ln\sqrt2+i(\pi/4+2\pi k)=0{,}346574+i(0{,}785398+2\pi k)$, con $k\in\mathbb Z$.

**Ejercicio 5.3** ★☆☆. Calcula $\lvert\operatorname{sen}(\pi/2+3i)\rvert$ y $\lvert\cos(2i)\rvert$, y di cuántos valores de $z$ con $\lvert\operatorname{sen}z\rvert=\cosh3$ hay en la franja $0\le\operatorname{Re}z<2\pi$ con $\operatorname{Im}z=3$.

**Pista.** $\lvert\operatorname{sen}z\rvert^2=\operatorname{sen}^2x+\operatorname{senh}^2y$ y $\cos(iy)=\cosh y$.

**Solución.** $\lvert\operatorname{sen}(\pi/2+3i)\rvert^2=1+\operatorname{senh}^23=\cosh^23$, o sea $\cosh3=10{,}067662$; $\cos(2i)=\cosh2=3{,}762196$. En $y=3$ la igualdad $\operatorname{sen}^2x+\operatorname{senh}^23=\cosh^23$ pide $\operatorname{sen}^2x=1$, es decir $x=\pi/2$ o $3\pi/2$: dos valores.

**Ejercicio 5.4** ★★☆. Demuestra que $\cos z=0$ si y solo si $z=\pi/2+k\pi$ con $k\in\mathbb Z$: el coseno complejo no tiene más ceros que los reales.

**Pista.** Calcula $\lvert\cos z\rvert^2$ con $\cos(x+iy)=\cos x\cosh y-i\operatorname{sen}x\operatorname{senh}y$.

**Solución.** $\lvert\cos z\rvert^2=\cos^2x\cosh^2y+\operatorname{sen}^2x\operatorname{senh}^2y=\cos^2x+\operatorname{senh}^2y$ (con $\cosh^2=1+\operatorname{senh}^2$). Se anula si y solo si $\cos x=0$ y $\operatorname{senh}y=0$: $y=0$ y $x\in\pi/2+\pi\mathbb Z$.

**Ejercicio 5.5** ★★☆. Demuestra que $\operatorname{Log}(zw)=\operatorname{Log}z+\operatorname{Log}w+2\pi ik$ con $k\in\{-1,0,1\}$, y que $k=0$ cuando $\operatorname{Arg}z+\operatorname{Arg}w\in(-\pi,\pi]$.

**Pista.** $\operatorname{Log}z+\operatorname{Log}w\in\log(zw)$ y $\operatorname{Arg}z+\operatorname{Arg}w\in(-2\pi,2\pi]$.

**Solución.** $e^{\operatorname{Log}z+\operatorname{Log}w}=zw$, así que $\operatorname{Log}z+\operatorname{Log}w\in\log(zw)=\operatorname{Log}(zw)+2\pi i\mathbb Z$. Las partes reales coinciden ($\ln\lvert z\rvert+\ln\lvert w\rvert=\ln\lvert zw\rvert$); las imaginarias difieren en $2\pi k$, y como $\operatorname{Arg}z+\operatorname{Arg}w\in(-2\pi,2\pi]$ y $\operatorname{Arg}(zw)\in(-\pi,\pi]$, la diferencia $\operatorname{Arg}z+\operatorname{Arg}w-\operatorname{Arg}(zw)$ está en $(-3\pi,3\pi)$ y es múltiplo de $2\pi$: $k\in\{-1,0,1\}$. Si la suma ya está en $(-\pi,\pi]$, es un argumento de $zw$ en el intervalo del principal y $k=0$.

**Ejercicio 5.6** ★★☆. Calcula todos los valores de $(1+i)^{1/2}$ y de $(-8)^{1/3}$, e indica el principal de cada uno.

**Pista.** $z^{1/n}$ tiene $n$ valores, $\sqrt[n]{\lvert z\rvert}e^{i(\operatorname{Arg}z+2\pi k)/n}$.

**Solución.** $(1+i)^{1/2}=2^{1/4}e^{i(\pi/4+2\pi k)/2}$: para $k=0$, $2^{1/4}e^{i\pi/8}=1{,}098684+0{,}455090i$ (el principal) y, para $k=1$, su opuesto. $(-8)^{1/3}=2e^{i(\pi+2\pi k)/3}$: $1+\sqrt3i$ (el principal, $k=0$), $-2$ ($k=1$) y $1-\sqrt3i$ ($k=2$).

**Ejercicio 5.7** ★★☆. Demuestra que $e^z$ aplica la franja $\{-\pi/2<\operatorname{Im}z<\pi/2\}$ de forma biyectiva sobre el semiplano $\{\operatorname{Re}w>0\}$.

**Pista.** Para $w$ con $\operatorname{Re}w>0$, $\operatorname{Arg}w\in(-\pi/2,\pi/2)$; usa $\operatorname{Log}$ como inversa.

**Solución.** Si $z=x+iy$ con $\lvert y\rvert<\pi/2$, $e^z=e^x(\cos y+i\operatorname{sen}y)$ tiene parte real $e^x\cos y>0$. Recíprocamente, dado $w$ con $\operatorname{Re}w>0$, $\operatorname{Arg}w\in(-\pi/2,\pi/2)$ y $z=\operatorname{Log}w$ está en la franja con $e^z=w$. Es única por [Proposición 5.11](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#vc05-log-valores): otra solución difiere en $2\pi ik$ y se sale de la franja, que tiene altura $\pi<2\pi$.

**Ejercicio 5.8** ★★★. Demuestra que no existe una función continua $s:\mathbb C\setminus\{0\}\to\mathbb C$ con $s(z)^2=z$ (no hay raíz cuadrada continua en todo el plano pinchado).

**Pista.** Imita [Teorema 5.14](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#vc05-sin-rama): define $g(t)=s(e^{it})e^{-it/2}$ para $t\in[0,2\pi]$ y mira sus valores posibles.

**Solución.** Si existiera, $g(t)^2=s(e^{it})^2e^{-it}=1$, así que $g(t)\in\{1,-1\}$ y $g$ continua en $[0,2\pi]$ es constante. Pero $g(2\pi)=s(1)e^{-i\pi}=-s(1)$ y $g(0)=s(1)$, con $s(1)\ne0$: contradicción, porque $-s(1)\ne s(1)$.

**Ejercicio 5.9** ★★★. Demuestra que $z\mapsto z^a=e^{a\operatorname{Log}z}$ (valor principal) es holomorfa en $\mathbb C\setminus(-\infty,0]$ y que su derivada es $az^{a-1}$, también con el valor principal. ¿Cuál es el valor de $(z^a)'$ en $z=1$?

**Pista.** Regla de la cadena con $(e^w)'=e^w$ y $(\operatorname{Log}z)'=1/z$. Después, $e^{a\operatorname{Log}z}/z=e^{(a-1)\operatorname{Log}z}$.

**Solución.** Composición de holomorfas: $(e^{a\operatorname{Log}z})'=e^{a\operatorname{Log}z}\cdot a\cdot\tfrac1z=ae^{a\operatorname{Log}z-\operatorname{Log}z}=ae^{(a-1)\operatorname{Log}z}=az^{a-1}$, porque $z=e^{\operatorname{Log}z}$. En $z=1$, $\operatorname{Log}1=0$, así que la derivada vale $a$.

**Ejercicio 5.10** ★★★. Determina el mayor abierto en el que $\sqrt{z^2-1}$ con la raíz **principal** (aplicada a $z^2-1$) es holomorfa, y compáralo con la rama $F(z)=z\sqrt{1-1/z^2}$ del ejemplo [Ejemplo 5.20](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html#vc05-raiz-z2-1). ¿Cuál tiene menos corte?

**Pista.** La raíz principal es holomorfa donde su argumento no está en $(-\infty,0]$: ¿para qué $z$ es $z^2-1\in(-\infty,0]$?

**Solución.** $z^2-1\in(-\infty,0]$ equivale a $z^2\in(-\infty,1]$. Los $z$ con $z^2\le0$ son el eje imaginario $i\mathbb R$; los de $0<z^2\le1$ son $[-1,1]\setminus\{0\}$. Así que la rama principal es holomorfa en $\mathbb C\setminus(i\mathbb R\cup[-1,1])$, con un corte que va de $-i\infty$ a $i\infty$ (más el segmento). $F$ es holomorfa en $\mathbb C\setminus[-1,1]$: tiene solo el segmento, así que el corte es más corto, y es la elección natural porque $\infty$ no es punto de ramificación.

## Con la IA

### Prompt para la IA: Ponme a prueba con logaritmos

```
Dame cinco números complejos (por ejemplo $-2$, $3i$, $1-i$, $-1-i$ y $e^{4i}$) y yo calcularé $\operatorname{Log}$ de cada uno y diré en qué hoja de la superficie de Riemann está. Corrige cada paso, sobre todo el argumento principal, y dime si me equivoco en el signo o en el $2\pi$.
```

### Prompt para la IA: Busca el error en mi identidad

```
Te voy a escribir una «demostración» de que $1=-1$ que usa $\sqrt{zw}=\sqrt z\sqrt w$ o $\operatorname{Log}(zw)=\operatorname{Log}z+\operatorname{Log}w$ con el principal. Encuentra el paso exacto donde se pasa del conjunto de valores a uno solo, y dime con qué corte habría sido cierto.
```

## La idea clave

La exponencial $e^z=\sum z^n/n!$ es entera, convierte sumas en productos y, con la fórmula de Euler, $e^{iy}=\cos y+i\operatorname{sen}y$, define el ángulo: es periódica de periodo $2\pi i$, y por eso cada franja horizontal de altura $2\pi$ cubre $\mathbb C\setminus\{0\}$ una sola vez. Las funciones trigonométricas son combinaciones de $e^{\pm iz}$ y, fuera de la recta real, no están acotadas. Su inversa, el logaritmo, no es una función: $\log z=\operatorname{Log}z+2\pi i\mathbb Z$, y ninguna elección continua es posible en todo $\mathbb C\setminus\{0\}$. Cada vuelta alrededor del origen sube una hoja de la superficie de Riemann, y las potencias $z^a$ heredan esas hojas: $q$ valores si $a=p/q$, infinitos si $a$ es irracional o no real. **El logaritmo complejo tiene infinitos valores: elegir uno es elegir un corte en el plano.**

## Pruébate

### Pruébate

- **¿Por qué $e^{z+2\pi i}=e^z$?**
  Respuesta: Porque $e^{z+2\pi i}=e^ze^{2\pi i}$ por la ley de exponentes y $e^{2\pi i}=\cos2\pi+i\operatorname{sen}2\pi=1$.
- **¿Cuánto vale $\lvert e^{x+iy}\rvert$ y cuál es su argumento?**
  Respuesta: $\lvert e^{x+iy}\rvert=e^x$ y su argumento es $y$ (módulo $2\pi$): el módulo depende solo de la parte real, el ángulo solo de la imaginaria.
- **¿Es cierto que $\lvert\operatorname{sen}z\rvert\le1$ en el plano complejo?**
  Respuesta: No. $\lvert\operatorname{sen}(x+iy)\rvert^2=\operatorname{sen}^2x+\operatorname{senh}^2y$ crece sin cota con $\lvert y\rvert$; por ejemplo $\lvert\operatorname{sen}(\pi/2+3i)\rvert=\cosh3\approx10{,}07$.
- **¿Cuál es la diferencia entre $\log z$ y $\operatorname{Log}z$?**
  Respuesta: $\log z$ es el conjunto de todos los logaritmos, $\operatorname{Log}z+2\pi i\mathbb Z$; $\operatorname{Log}z=\ln\lvert z\rvert+i\operatorname{Arg}z$ es el valor con parte imaginaria en $(-\pi,\pi]$.
- **¿Por qué no hay una rama continua del logaritmo en $\mathbb C\setminus\{0\}$?**
  Respuesta: Porque al recorrer la circunferencia unidad una vez, un logaritmo continuo subiría $2\pi i$ y volvería al mismo punto con otro valor, y una función no puede dar dos valores en un punto.
- **¿Cuántos valores tiene $z^a$ según $a$?**
  Respuesta: Uno si $a$ es entero, $q$ si $a=p/q$ irreducible con $q\ge2$, e infinitos si $a$ es irracional o no real.
- **¿Qué es un corte de rama y por qué no es único?**
  Respuesta: Una curva entre puntos de ramificación que se retira del dominio para que ningún lazo rodee uno solo de ellos; se puede elegir en otra dirección y el resultado es otra rama, con el mismo conjunto de valores.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la función $W$ de Lambert y por qué necesita dos ramas reales, $W_0$ y $W_{-1}$, y más ramas complejas?
   Pista: busca «Lambert W function branches».
2. ¿Cómo calcula una calculadora o una biblioteca de coma flotante $e^{i\theta}$, el seno y el coseno (el algoritmo CORDIC)?
   Pista: busca «CORDIC algorithm rotations».
3. ¿Qué dice el gran teorema de Picard sobre los valores que toma $e^{1/z}$ cerca del origen?
   Pista: busca «Picard's great theorem essential singularity».
4. ¿Qué es una superficie de Riemann compacta y qué es su género?
   Pista: busca «compact Riemann surface genus».
5. ¿Qué otras operaciones de coma flotante, además de los cortes de rama, dependen del signo de un cero, como `atan2` o la división por cero?
   Pista: busca «signed zero atan2 division by zero».

## Para saber más

### Para saber más

- [Euler's formula](https://en.wikipedia.org/wiki/Euler%27s_formula) · la fórmula de Euler, sus demostraciones y sus usos, en inglés
- [Complex logarithm](https://en.wikipedia.org/wiki/Complex_logarithm) · el logaritmo complejo, las ramas y la superficie de Riemann, en inglés
- [Branch point](https://en.wikipedia.org/wiki/Branch_point) · puntos de ramificación y cortes de rama, en inglés
- [Riemann surface](https://en.wikipedia.org/wiki/Riemann_surface) · superficies de Riemann, con las de la raíz cuadrada y del logaritmo, en inglés
- [Domain coloring](https://en.wikipedia.org/wiki/Domain_coloring) · el coloreado de dominio y cómo leerlo, en inglés
- [Digital Library of Mathematical Functions, §4.2](https://dlmf.nist.gov/4.2) · definición, ramas y valor principal del logaritmo en la biblioteca de referencia de funciones matemáticas, en inglés
- [IEEE 754](https://en.wikipedia.org/wiki/IEEE_754) · el estándar de coma flotante que fija el cero con signo, en inglés
- [Complex.log en Mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Analysis/SpecialFunctions/Complex/Log.html) · el logaritmo principal formalizado en Lean, en inglés
- [Signed zero](https://en.wikipedia.org/wiki/Signed_zero) · el cero con signo y su uso en los cortes de rama, en inglés
- [Kahan, «Branch cuts for complex elementary functions»](https://people.freebsd.org/~das/kahan86branch.pdf) · la nota que fija los cortes de rama con el cero con signo, en inglés
- [numpy.log](https://numpy.org/doc/stable/reference/generated/numpy.log.html) · el logaritmo natural de NumPy y su rama en el eje negativo, en inglés
- [numpy.sqrt](https://numpy.org/doc/stable/reference/generated/numpy.sqrt.html) · la raíz cuadrada de NumPy y su corte, en inglés
