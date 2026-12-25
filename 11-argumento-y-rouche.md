---
titulo: "El principio del argumento, el teorema de Rouché y la aplicación abierta"
curso: "Variable compleja"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El principio del argumento, el teorema de Rouché y la aplicación abierta

*El teorema de los residuos aplicado a f′/f cuenta ceros y polos: la integral de f′/f sobre una curva cerrada es 2πi por los ceros menos los polos que rodea, y equivale a contar cuántas vueltas da la imagen f(γ) alrededor del origen (principio del argumento, argument principle). De ahí sale una herramienta para comparar funciones: si en una curva |g| < |f|, entonces f y f + g tienen los mismos ceros adentro (teorema de Rouché, Rouché's theorem), que se explica con un perro atado a su dueño que pasea alrededor de un poste. Con él se cuentan las raíces de un polinomio en un disco, se demuestra que una función holomorfa no constante es abierta (open mapping theorem) y que un límite uniforme de funciones sin ceros no tiene ceros o es nulo (Hurwitz). El capítulo cierra con una aplicación de ingeniería: el criterio de Nyquist (Nyquist stability criterion) cuenta los polos inestables de un sistema realimentado mirando cuántas veces su curva de respuesta rodea al punto −1.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [capítulo 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html) dio el teorema de los residuos y lo usó para calcular integrales. Este capítulo lo aplica a una función muy particular, $f'/f$, y obtiene algo de otra naturaleza: un **contador**. La integral de $f'/f$ sobre una curva no calcula un número «real» sino que cuenta, y lo que cuenta se puede ver, porque son las vueltas que da la curva imagen $f(\gamma)$ alrededor del origen. Con ese contador se demuestran tres teoremas: el de Rouché (comparar funciones), el de la aplicación abierta y el de Hurwitz.

El índice es del [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html), los ciclos del [cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html) y el teorema fundamental del álgebra y el de Weierstrass del [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html): aquí se enuncian y se enlazan. Las figuras y los laboratorios usan el coloreado de dominio del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html): tono = argumento de $f(z)$, anillos de brillo = duplicar el módulo, y un cero de orden $n$ es un punto donde los colores dan $n$ vueltas antihorarias.

## El principio del argumento: ceros menos polos

> **Imagínalo así.** Párate en el centro de una plaza con una linterna y sigue con el haz a un corredor que le da una vuelta a la plaza. Si el corredor rodea tu posición, tu haz da una vuelta completa; si corre por fuera y vuelve, el haz oscila y regresa sin completar nada. Ahora el corredor es $f(\gamma(t))$, tú eres el origen y cada vuelta de la linterna cuenta un cero que la curva $\gamma$ deja adentro (o resta un polo, si el haz gira al revés).

Una función **meromorfa** (*meromorphic*) en una región $\Omega$ es holomorfa salvo en polos aislados ([cap. 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html)). Si $a$ es un cero o un polo de $f$, su **orden** (*order*) es el entero $m$ tal que $f(z)=(z-a)^mh(z)$ con $h$ holomorfa y $h(a)\ne0$: $m>0$ para un cero de orden $m$ y $m<0$ para un polo de orden $-m$. El truco es mirar la **derivada logarítmica** (*logarithmic derivative*) $f'/f$.

**Lema 11.1** (la derivada logarítmica). Si $f(z)=(z-a)^mh(z)$ con $h$ holomorfa y no nula cerca de $a$, entonces cerca de $a$

$$
\frac{f'(z)}{f(z)}=\frac{m}{z-a}+\frac{h'(z)}{h(z)},\tag{11.1}
$$

y $h'/h$ es holomorfa en $a$. En particular, $f'/f$ tiene en $a$ un polo simple con residuo $m$ (el orden del cero, o menos el orden del polo).

**Demostración · [Lema 11.1](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#vc11-logder).** Derivar el producto da $f'=m(z-a)^{m-1}h+(z-a)^mh'$. Se divide entre $f=(z-a)^mh$. Como $h(a)\ne0$, el cociente $h'/h$ es holomorfo cerca de $a$, así que el único término singular es $m/(z-a)$. $\blacksquare$

∎

**Teorema 11.2** (principio del argumento). Sea $f$ meromorfa y no idénticamente nula en una región $\Omega$, y sea $\gamma$ un camino cerrado en $\Omega$ que no pasa por ningún cero ni polo de $f$ y con $n(\gamma,w)=0$ para todo $w\notin\Omega$. Entonces solo un número finito de ceros $a_j$ (de orden $m_j$) y de polos $b_k$ (de orden $p_k$) tienen índice no nulo, y

$$
\frac1{2\pi i}\oint_\gamma\frac{f'(z)}{f(z)}\,dz=\sum_jn(\gamma,a_j)\,m_j-\sum_kn(\gamma,b_k)\,p_k .\tag{11.2}
$$

Si $\gamma$ es simple y antihoraria, esto es $N-P$: el número de ceros menos el número de polos dentro de $\gamma$, contados con multiplicidad.

**Demostración · [Teorema 11.2](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#vc11-pa).** Los ceros y polos de $f$ forman un conjunto cerrado y discreto en $\Omega$. Los puntos con $n(\gamma,\cdot)\ne0$ están en una parte compacta de $\Omega$ (el índice es $0$ fuera de $\Omega$ y localmente constante, [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html)), así que son un número finito $A$. Sea $\Omega'$ la región que queda al quitar a $\Omega$ los demás ceros y polos, que son un conjunto discreto y cerrado, y todos tienen índice $0$. Entonces $f'/f$ es holomorfa en $\Omega'\setminus A$ y $\gamma$ es homólogo a $0$ en $\Omega'$. Por el lema, en cada punto de $A$ el residuo de $f'/f$ es $m_j$ o $-p_k$. El teorema de los residuos del [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html) da [(11.2)](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#eq:vc11-pa). $\blacksquare$

∎

*Diagrama: **El principio del argumento.** A la izquierda, una curva $\gamma$ antihoraria con adentro un cero doble $a_1$, un cero simple $a_2$ y un polo $b$, y afuera un cero $c$ y un polo $d$ que no cuentan. A la derecha, la imagen $f(\gamma)$, que rodea el origen dos veces en sentido antihorario: $3-1=2$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#11-diagrama-1))

La integral es abstracta, pero la imagen no. Si $\gamma(t)$ recorre la curva, $f'(\gamma)\gamma'/f(\gamma)$ es la derivada de $\log f(\gamma(t))$, y la integral se reescribe sobre la curva imagen.

**Corolario 11.3** (las vueltas de f(γ) cuentan N − P). En las condiciones del teorema, con $\gamma$ simple y antihoraria, la curva cerrada $f\circ\gamma$ no pasa por $0$ y su índice respecto del origen es

$$
n(f\circ\gamma,0)=\frac1{2\pi}\,\Delta_\gamma\arg f=N-P,\tag{11.3}
$$

donde $\Delta_\gamma\arg f$ es la **variación del argumento** (*change of argument*): lo que cambia un argumento continuo de $f(\gamma(t))$ al recorrer $\gamma$ una vez.

**Demostración · [Corolario 11.3](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#vc11-vueltas).** Con $w(t)=f(\gamma(t))$ se tiene $w'(t)=f'(\gamma(t))\gamma'(t)$, así que

$$
\oint_\gamma\frac{f'}{f}\,dz=\int_a^b\frac{w'(t)}{w(t)}\,dt=\oint_{f\circ\gamma}\frac{dw}{w}=2\pi i\,n(f\circ\gamma,0).
$$

El índice es entero ([cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html)), y vale $\frac1{2\pi}\Delta\arg f$ porque, escribiendo $\log w=\ln\lvert w\rvert+i\arg w$ a lo largo de la curva, $\ln\lvert w\rvert$ vuelve a su valor inicial y solo queda $i\,\Delta\arg f$. Con [(11.2)](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#eq:vc11-pa) se llega a [(11.3)](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#eq:vc11-vueltas). $\blacksquare$

∎

*Diagrama: **Se ve en el coloreado.** Coloreado de dominio de $f(z)=(z+1{,}2)^3/(z-1{,}2)^2$: alrededor del cero de orden 3 los colores dan tres vueltas antihorarias, y alrededor del polo de orden 2 dan dos vueltas horarias. Un contorno de radio 2 que rodea a los dos cuenta $3-2=1$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#11-diagrama-2))

> **Laboratorio interactivo: Recorre una curva y mira girar la imagen f(z) alrededor del origen: el número de vueltas cuenta los ceros encerrados**
>
> Elige una función de la galería, mueve el centro y el radio del contorno $\gamma$ y recórrelo con el botón o con el deslizador de posición. A la derecha se dibuja $f(\gamma(t))$ con el origen marcado; la lectura compara las vueltas de esa curva con $N-P$ contados a partir de los ceros y polos de la izquierda. Arranca en $f=z^2$ y $\gamma$ la circunferencia unidad: $2$ vueltas, $N-P=2$. Prueba $1/z$ ($-1$), la de Cayley $(z-i)/(z+i)$ con un contorno que rodea solo a $i$ ($+1$) o a los dos ($0$), $1/(z(z-2))$ con $\gamma$ de centro $1$ y radio $3$ ($-2$) y $1/(1+z^2)$ con un contorno que rodea a uno de sus polos $\pm i$ o a los dos ($-1$ y $-2$).
>
> A la izquierda, el plano z con el coloreado del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html) (tono = argumento, anillos de brillo = duplicar el módulo): los ceros son círculos blancos y los polos, cruces. Arrastra el centro del contorno (o usa los deslizadores) y pulsa «Recorrer la curva»: a la derecha, f(γ(t)) gira alrededor del origen y la lectura cuenta las vueltas. Arranca en f = z² y γ = la circunferencia unidad, donde f(γ) da 2 vueltas: N − P = 2 − 0.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#11-lab-1

**Ejemplo 11.4** (tres funciones de la galería). Sobre la circunferencia unidad: $f=z^2$ tiene un cero doble en $0$, y $f(\gamma)=e^{2it}$ da $2$ vueltas. $f=1/z$ tiene un polo simple y $f(\gamma)=e^{-it}$ da $-1$ vuelta (horaria). Para $C(z)=(z-i)/(z+i)$ con $\gamma$ de radio $2$, el cero $i$ y el polo $-i$ quedan adentro: $N-P=0$. Con un círculo pequeño alrededor de $i$, $+1$.

**Observación 11.5** (La galería). $z^2$ (entró en el [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html)) y $1/z$ (también) vuelven aquí como los dos ejemplos más simples del contador: $z^2$ dobla los ángulos en $0$ y por eso su imagen da dos vueltas; $1/z$ las da en sentido contrario. Y la de Cayley $C(z)=(z-i)/(z+i)$, del [cap. 3](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html), tiene un cero en $i$ y un polo en $-i$.

**Observación 11.6** (el contador con pesos). La misma demostración, con una función holomorfa $g$ dentro de $\gamma$, da $\frac1{2\pi i}\oint_\gamma g\,\frac{f'}{f}\,dz=\sum_jm_jg(a_j)-\sum_kp_kg(b_k)$: el residuo de $g\,f'/f$ en un cero o polo es $g$ evaluado allí por el orden. Con $g(z)=z$ se suman las raíces de un polinomio que están dentro de una curva.

## El perro y el dueño: el teorema de Rouché

> **Imagínalo así.** Una persona pasea alrededor de un poste de luz con su perro, atado a una correa. Si la correa es siempre más corta que la distancia de la persona al poste, el perro no puede llegar al poste ni enredarse en él, y por eso, cuando la persona termina de rodearlo, el perro también ha dado exactamente las mismas vueltas. El dueño es $f(\gamma)$, el poste es el origen, el perro es $(f+g)(\gamma)$ y la correa es $g(\gamma)$: la condición «correa más corta que la distancia al poste» es $\lvert g\rvert<\lvert f\rvert$.

**Teorema 11.7** (teorema de Rouché). Sean $f$ y $g$ holomorfas en una región $\Omega$, y sea $\gamma$ un camino cerrado simple y antihorario en $\Omega$ cuyo interior también está en $\Omega$. Si

$$
\lvert g(z)\rvert<\lvert f(z)\rvert\qquad\text{para todo }z\text{ en }\gamma ,\tag{11.4}
$$

entonces $f$ y $f+g$ no se anulan sobre $\gamma$ y tienen el mismo número de ceros dentro de $\gamma$, contados con multiplicidad.

*Diagrama: **El perro y el dueño.** En el plano $w$, el dueño $f(\gamma)$ (azul) y el perro $(f+g)(\gamma)$ (verde) para $f=z^3$, $g=z+1$ y $\gamma$ la circunferencia de radio $1{,}5$. La correa $\lvert g\rvert\le2{,}5$ es siempre menor que la distancia $\lvert f\rvert=3{,}375$ al poste: el círculo punteado de radio $\lvert g\rvert$ alrededor del dueño nunca contiene al origen.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#11-diagrama-3))

**Demostración · [Teorema 11.7](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#vc11-rouche).** Sobre $\gamma$, $\lvert f+tg\rvert\ge\lvert f\rvert-t\lvert g\rvert\ge\lvert f\rvert-\lvert g\rvert>0$ para todo $t\in[0,1]$. En particular $f$ y $f+g$ no se anulan en $\gamma$, y $\mu=\min_\gamma(\lvert f\rvert-\lvert g\rvert)>0$ por la compacidad. Para cada $t$, $f+tg$ es holomorfa y no se anula en $\gamma$, así que por el principio del argumento

$$
N(t)=\frac1{2\pi i}\oint_\gamma\frac{f'+tg'}{f+tg}\,dz\tag{11.5}
$$

es un entero: el número de ceros de $f+tg$ dentro de $\gamma$. La función $(t,z)\mapsto(f'+tg')/(f+tg)$ es continua en el compacto $[0,1]\times\gamma$ (el denominador es mayor o igual que $\mu$), luego uniformemente continua, y por eso $N(t)$ es continua en $t$. Una función continua de $[0,1]$ en los enteros es constante: $N(0)=N(1)$, es decir, $f$ y $f+g$ tienen los mismos ceros dentro. $\blacksquare$

∎

Hay una segunda demostración, que es el perro y el dueño literalmente. La función $h=(f+g)/f=1+g/f$ es meromorfa, y [(11.4)](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#eq:vc11-rouche) dice $\lvert h-1\rvert<1$ sobre $\gamma$: la curva $h(\gamma)$ queda en el disco $D(1,1)$, que no contiene al origen. En ese disco hay un logaritmo continuo ($\operatorname{Log}$ de la rama principal, [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html)), así que el argumento de $h(\gamma(t))$ vuelve al valor de partida: $\Delta_\gamma\arg h=0$. Por el corolario, $N(f+g)-N(f)=\frac1{2\pi}\Delta_\gamma\arg h=0$, porque $h'/h=(f+g)'/(f+g)-f'/f$.

*Diagrama: **La segunda demostración de Rouché.** Cinco cajas en cadena: $\lvert g\rvert<\lvert f\rvert$ en $\gamma$; $h(\gamma)\subset D(1,1)$; el disco no contiene al $0$ y allí hay logaritmo; la variación de $\arg h$ es cero; $N(f+g)=N(f)$. A la izquierda, la curva $1+g/f$ de la figura anterior, dentro de $D(1,1)$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#11-diagrama-4))

**Observación 11.8** (suficiente, no necesaria). La condición [(11.4)](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#eq:vc11-rouche) es suficiente. No es necesaria: $f=z$ y $g=2z$ no la cumplen ($\lvert g\rvert=2\lvert f\rvert$) y aun así $f$ y $f+g=3z$ tienen un cero cada uno. Y cuando se rompe, el conteo puede cambiar: con $f=z^2$ y $g=c$ una constante, $z^2+c$ tiene sus dos raíces en $\lvert z\rvert=\sqrt{\lvert c\rvert}$, así que dentro del disco unidad hay dos mientras $\lvert c\rvert<1$ (la condición se cumple) y ninguna cuando $\lvert c\rvert>1$. Existe también una versión simétrica, con $\lvert f-g\rvert<\lvert f\rvert+\lvert g\rvert$ (ejercicio 9).

> **Laboratorio interactivo: Rouché en vivo: pasea al perro g alrededor del dueño f y mira si la correa alcanza a dar la vuelta al poste**
>
> Elige el par (dueño $f$, perro $g=c\,h$), el radio $R$ del contorno $\lvert z\rvert=R$, el largo $\lvert c\rvert$ de la correa y su dirección. A la derecha, el dueño (azul) y el perro (verde si $\lvert g\rvert<\lvert f\rvert$ en todo el contorno, naranja si no) caminan alrededor del poste; la correa y el círculo punteado de radio $\lvert g\rvert$ muestran en cada punto si el poste queda adentro. La lectura cuenta las vueltas de cada uno. Arranca con $f=z^2$, $g=c$, $R=1$ y $\lvert c\rvert=0{,}5$: los dos dan $2$ vueltas. Sube $\lvert c\rvert$ hacia $1$ y pásalo: el perro pierde las dos vueltas de golpe, justo cuando la correa alcanza el poste. Prueba también $f=z^3$ con $h=z+1$ y $R=1{,}5$.
>
> El dueño f(γ) camina alrededor del poste (el origen) y el perro (f + g)(γ) va atado a él con una correa de largo |g|. Si la correa es siempre más corta que la distancia del dueño al poste, |g| < |f|, el círculo punteado nunca contiene al poste y el perro da las mismas vueltas que el dueño. Sube |c| hasta que el círculo punteado alcance el poste y mira qué le pasa al perro. Arranca con f = z², R = 1 y |c| = 0,5.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#11-lab-2

## Contar las raíces de un polinomio en un disco

La aplicación más directa de Rouché es contar raíces sin calcularlas. Un polinomio $p(z)=a_nz^n+\dots+a_0$ se parte en un término y el resto, y lo que importa es qué término manda sobre una circunferencia.

**Proposición 11.9** (el término dominante). Sea $p(z)=\sum_{j=0}^na_jz^j$ y $\rho>0$. Si para algún $k$

$$
\lvert a_k\rvert\rho^k>\sum_{j\ne k}\lvert a_j\rvert\rho^j ,\tag{11.6}
$$

entonces $p$ no tiene raíces sobre $\lvert z\rvert=\rho$ y tiene exactamente $k$ raíces (con multiplicidad) en $\lvert z\rvert<\rho$.

**Demostración · [Proposición 11.9](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#vc11-termino).** Sea $f(z)=a_kz^k$ y $g=p-f$. Sobre $\lvert z\rvert=\rho$, por la desigualdad triangular $\lvert g(z)\rvert\le\sum_{j\ne k}\lvert a_j\rvert\rho^j<\lvert a_k\rvert\rho^k=\lvert f(z)\rvert$. Por Rouché, $p$ tiene tantos ceros dentro como $a_kz^k$, que tiene uno de orden $k$ en el origen. Sobre la circunferencia, $\lvert p\rvert\ge\lvert f\rvert-\lvert g\rvert>0$. $\blacksquare$

∎

Con $k=0$ domina el término constante y no hay raíces en el disco. Con $k=n$ y $\rho$ grande domina el de mayor grado, y se recupera el teorema fundamental del álgebra del [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html). Ahora te toca a ti.

> **Laboratorio interactivo: Predice cuántas raíces de un polinomio hay en un disco y compruébalo con Rouché, comparando con el término dominante**
>
> Elige un polinomio y el radio $\rho$ del disco, mira cómo mandan sus términos sobre la circunferencia $\lvert z\rvert=\rho$ y elige cuántas raíces crees que hay dentro. Al pulsar «Comprobar» aparecen las raíces calculadas, la variación del argumento de $p$ sobre el borde, el tamaño de cada término $\lvert a_k\rvert\rho^k$ y si alguno domina. El deslizador de $\rho$ va de $0{,}1$ a $3$. Arranca con $z^4+6z+10$ y $\rho=1{,}5$, un radio donde ningún término manda, así que hay que contar de otra manera; «Otro ejercicio» cambia el polinomio y el radio. Algunos radios no tienen término dominante.
>
> Antes de comprobar, mira el polinomio y el radio y piensa qué término manda sobre la circunferencia |z| = ρ. Elige tu número, pulsa «Comprobar» y compara con lo que dicen el principio del argumento (las vueltas de p(γ)), las raíces calculadas y el método del término dominante. Con el deslizador llegas de un disco vacío a uno que lo contiene todo. «Otro ejercicio» cambia el polinomio y el radio.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#11-lab-3

*Diagrama: **Cómo contar ceros con Rouché.** Diagrama de flujo: fijar el disco $\lvert z\rvert<\rho$; separar $p=f+g$ con $f$ el término que manda; acotar $\lvert g\rvert$ por la desigualdad triangular; decidir si $\lvert g\rvert<\lvert f\rvert$ en toda la circunferencia. Si sí: $p$ y $f$ tienen los mismos ceros (si $f=a_kz^k$, son $k$) y con dos radios se cuentan los de una **corona** (*annulus*, región entre dos circunferencias). Si no: cambiar el reparto o el radio, o contar con la variación del argumento de $p$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#11-diagrama-5))

**Ejemplo 11.10** (z⁵ + 3z + 1 en dos discos). Sea $p(z)=z^5+3z+1$. *En $\lvert z\rvert<1$:* con $f=3z$ y $g=z^5+1$, sobre $\lvert z\rvert=1$ se tiene $\lvert g\rvert\le2<3=\lvert f\rvert$, así que $p$ tiene tantas raíces como $3z$ en el disco unidad: **una**. *En $\lvert z\rvert<2$:* con $f=z^5$ y $g=3z+1$, $\lvert g\rvert\le7<32=\lvert f\rvert$ sobre $\lvert z\rvert=2$: las **cinco**. Entonces en la corona $1<\lvert z\rvert<2$ hay cuatro raíces, y no hay ninguna sobre las dos circunferencias (ahí $\lvert p\rvert\ge1$ y $\lvert p\rvert\ge25$ respectivamente). `numpy.roots` lo confirma: la raíz real $-0{,}331989$, y los pares $-0{,}839072\pm0{,}943852i$ (módulo $1{,}2629$) y $1{,}005067\pm0{,}937259i$ (módulo $1{,}3743$).

**Observación 11.11** (La galería). $p(z)=z^5+3z+1$ entró en el [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) como el polinomio que el teorema fundamental del álgebra deja sin resolver, y aquí se le ponen cifras. Con $\rho=1{,}3$ ningún término domina (el mayor es $3\rho=3{,}9$, y los otros suman $1+1{,}3^5=4{,}71$), pero la variación del argumento sobre $\lvert z\rvert=1{,}3$ da exactamente $3$ vueltas: las raíces de módulo $0{,}3320$, $1{,}2629$ y $1{,}2629$ están adentro y las de $1{,}3743$ afuera.

*Diagrama: **Las vueltas de $p(\gamma)$.** La imagen de $\lvert z\rvert=1$ por $p(z)=z^5+3z+1$ rodea el origen una vez (variación del argumento exactamente $2\pi$); la de $\lvert z\rvert=2$ lo rodea cinco veces ($10\pi$). Son los dos recuentos del ejemplo, vistos como una curva.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#11-diagrama-6))

Rouché necesita un término que mande. Cuando ninguno manda, se cuenta con el principio del argumento directamente: se recorre la circunferencia, se mide cuánto gira $p(z)$ y se divide entre $2\pi$. Es lo que hace el laboratorio 1 y lo que programa la práctica. Un caso donde Rouché falla de verdad es $p(z)=z^2+2z+2$ sobre $\lvert z\rvert=1$: los términos pesan $1$, $2$ y $2$, ninguno domina, y sin embargo no hay raíces dentro del disco, porque están en $-1\pm i$, de módulo $\sqrt2$.

### Práctica (en la terminal): Cuenta con el principio del argumento los ceros de z⁵ + 3z + 1 y compáralos con numpy.roots

Vas a medir cuánto gira $p(z)=z^5+3z+1$ al recorrer circunferencias de varios radios, a dividir esa variación del argumento entre $2\pi$ y a compararla con el número de raíces que da `numpy.roots`. Trabaja en la carpeta `compleja` del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), con el entorno activado:

```
# Windows
cd $HOME\compleja
.venv\Scripts\activate

# macOS y Linux
cd ~/compleja
source .venv/bin/activate
```

1. Guarda este programa como `contar_ceros.py` (usa `coloreado.py` del cap. 1) y ejecútalo con `python contar_ceros.py`.

```
"""Cuenta ceros con el principio del argumento: variación de arg p(γ) / 2π.

Uso: python contar_ceros.py
"""
import numpy as np
import matplotlib.pyplot as plt
from coloreado import colorear

def p(z):
    return z**5 + 3 * z + 1

def vueltas(f, radio, centro=0.0, n=20000):
    """Variación del argumento de f sobre |z - centro| = radio, dividida por 2π."""
    t = np.linspace(0, 2 * np.pi, n + 1)
    w = f(centro + radio * np.exp(1j * t))
    arg = np.unwrap(np.angle(w))  # argumento continuo a lo largo de la curva
    return (arg[-1] - arg[0]) / (2 * np.pi)

raices = np.roots([1, 0, 0, 0, 3, 1])
print("raíces de p, de menor a mayor módulo:")
for r in sorted(raices, key=abs):
    print(f"  {r.real:+.6f} {r.imag:+.6f}i   |z| = {abs(r):.4f}")

print("\n  rho    vueltas de p(gamma)   raíces con |z| < rho")
for rho in (0.2, 0.5, 1.0, 1.2, 1.3, 1.5, 2.0):
    print(f"{rho:5.2f}   {round(vueltas(p, rho), 6) + 0.0:+17.6f}   {np.sum(abs(raices) < rho):18d}")

# El conteo salta justo en el módulo de cada raíz
radios = np.linspace(0.05, 2.2, 431)
conteo = np.array([round(vueltas(p, r)) for r in radios])
print("\nel conteo cambia en estos radios:")
for i in np.nonzero(np.diff(conteo))[0]:
    print(f"  entre rho = {radios[i]:.3f} y rho = {radios[i + 1]:.3f}: de {conteo[i]} a {conteo[i + 1]}")

fig, ejes = plt.subplots(1, 2, figsize=(11, 4.5))
colorear(p, (-2, 2), (-2, 2), 500, ax=ejes[0], titulo="p(z) = z⁵ + 3z + 1")
th = np.linspace(0, 2 * np.pi, 400)
for rho in (1, 2):
    ejes[0].plot(rho * np.cos(th), rho * np.sin(th), "k", lw=1.5)
ejes[0].plot(raices.real, raices.imag, "wo", mec="k")
ejes[1].step(radios, conteo, where="post")
for m in sorted(abs(raices))[::2]:
    ejes[1].axvline(m, ls="--", c="gray", lw=0.8)
ejes[1].set_xlabel("radio ρ")
ejes[1].set_ylabel("vueltas de p(γ) = raíces dentro")
fig.tight_layout()
plt.savefig("contar_ceros.png", dpi=120)
plt.show()
```

2. Cambia `p` por otro polinomio (por ejemplo `z**4 + 6*z + 10`) y la lista de radios, y observa dónde salta el conteo.

**Qué observar:** la variación del argumento dividida entre $2\pi$ sale entera y coincide con las raíces dentro del disco (una en $\lvert z\rvert<1$, tres en $\lvert z\rvert<1{,}3$, cinco en $\lvert z\rvert<1{,}5$). El barrido muestra que el conteo cambia justo cuando el radio pasa por el módulo de una raíz: $0{,}3320$, $1{,}2629$ (dos raíces a la vez) y $1{,}3743$ (otras dos). `numpy.unwrap` corrige los saltos de $\pm2\pi$ de `numpy.angle`; con un radio muy cercano al módulo de una raíz hacen falta más puntos.

## El teorema de la aplicación abierta

En los reales, una función derivable puede aplastar un intervalo abierto contra un borde: $x\mapsto x^2$ manda $\mathbb R$ a $[0,\infty)$, que no es abierto. En $\mathbb C$ eso no pasa. Una función holomorfa no puede aplastar nada contra un borde: manda abiertos en abiertos.

**Teorema 11.12** (aplicación abierta). Sea $f$ holomorfa y no constante en una región $\Omega$. Entonces $f(U)$ es abierto para todo abierto $U\subset\Omega$.

*Diagrama: **Dos discos pequeños, dos imágenes.** Para $f=z^2$: alrededor de $z_0=1$ ($f'=2\ne0$) la imagen cubre una vez y el disco verde de radio $\delta=0{,}75$ cabe dentro; alrededor de $z_0=0$ ($f'=0$) la imagen es el disco de radio $0{,}25=\delta$, recorrido dos veces. Se muestran las cuadrículas polares del disco y su imagen.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#11-diagrama-7))

**Demostración · [Teorema 11.12](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#vc11-abierta).** Sea $z_0\in U$ y $w_0=f(z_0)$. Como $\Omega$ es conexa y $f$ no es constante, $f-w_0$ no es idénticamente cero (teorema de identidad, [cap. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html)) y sus ceros son aislados. Elige $r>0$ con $\overline D(z_0,r)\subset U$ y $f(z)\ne w_0$ en $0<\lvert z-z_0\rvert\le r$. Sea

$$
\delta=\min_{\lvert z-z_0\rvert=r}\lvert f(z)-w_0\rvert>0 .\tag{11.7}
$$

Para $w$ con $\lvert w-w_0\rvert<\delta$, escribe $f(z)-w=(f(z)-w_0)+(w_0-w)$. Sobre $\lvert z-z_0\rvert=r$, la parte «perro» cumple $\lvert w_0-w\rvert<\delta\le\lvert f(z)-w_0\rvert$, que es la hipótesis de Rouché con dueño $f-w_0$ y perro la constante $w_0-w$. Entonces $f-w$ tiene en $D(z_0,r)$ tantos ceros como $f-w_0$, que tiene al menos uno (en $z_0$). Así existe $z\in D(z_0,r)$ con $f(z)=w$, es decir, $D(w_0,\delta)\subset f(D(z_0,r))\subset f(U)$. $\blacksquare$

∎

La demostración dice más: cuenta cuántas veces se cubre el entorno de $w_0$.

**Teorema 11.13** (forma local). Si $f(z)-f(z_0)$ tiene en $z_0$ un cero de orden $m\ge1$, existen $r,\delta>0$ tales que todo $w$ con $0<\lvert w-f(z_0)\rvert<\delta$ tiene exactamente $m$ preimágenes en $D(z_0,r)$, todas simples. En particular $f$ es inyectiva cerca de $z_0$ si y solo si $f'(z_0)\ne0$.

**Demostración · [Teorema 11.13](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#vc11-local).** Como $f'$ no es idénticamente cero, sus ceros son aislados: elige $r$ de la demostración anterior con $f'\ne0$ en $0<\lvert z-z_0\rvert\le r$. Con el mismo $\delta$, para $0<\lvert w-w_0\rvert<\delta$ Rouché da que $f-w$ tiene en $D(z_0,r)$ exactamente $m$ ceros (los de $f-w_0$, que son $m$ en $z_0$ y ninguno más). Ninguno es $z_0$ (ahí $f=w_0\ne w$), así que están en la zona donde $f'\ne0$, y son simples. La última afirmación es el caso $m=1\iff f'(z_0)\ne0$. $\blacksquare$

∎

> **Laboratorio interactivo: Mira la imagen de un disco pequeño alrededor de z₀: siempre contiene un disco alrededor de f(z₀), y lo cubre dos veces donde f′ se anula**
>
> Arrastra $z_0$ por el plano $z$ (los rombos son los ceros de $f'$, que atraen al punto) y cambia el radio $\rho$ del disco. A la derecha, la imagen de su cuadrícula polar, el borde de la imagen y el disco verde $D(f(z_0),\delta)$ con $\delta=\min\lvert f-f(z_0)\rvert$ sobre el borde: siempre cabe dentro de la imagen. Arrastra también el punto $w$ de la derecha: los puntos de la izquierda son sus preimágenes, y la lectura cuenta cuántas hay con las vueltas de la imagen del borde. Arranca en $f=z^2$, $z_0=0$, $\rho=0{,}5$: la imagen es el disco de radio $0{,}25$ recorrido dos veces. Con $z^5+3z+1$ ve a un punto crítico y a uno que no lo es.
>
> Izquierda: el disco D(z₀, ρ) con su cuadrícula polar; derecha: su imagen por f. El disco verde, de radio δ = mín |f(z) − f(z₀)| sobre el borde, siempre cabe dentro de la imagen (es el corazón de la demostración). Arrastra z₀ por la izquierda (los rombos son los ceros de f′: el imán los atrapa) y arrastra el punto w por la derecha: los puntos de la izquierda son sus preimágenes y la lectura cuenta cuántas hay. Arranca en f = z², z₀ = 0, ρ = 0,5: la imagen es el disco de radio 0,25 cubierto dos veces.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#11-lab-4

**Corolario 11.14** (la inversa de una función inyectiva). Si $f$ es holomorfa e inyectiva en una región $\Omega$, entonces $f'(z)\ne0$ para todo $z\in\Omega$, $f(\Omega)$ es abierto y $f^{-1}:f(\Omega)\to\Omega$ es holomorfa con $(f^{-1})'(w)=1/f'(f^{-1}(w))$.

**Demostración · [Corolario 11.14](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#vc11-inversa).** Si $f'(z_0)=0$, el cero de $f-f(z_0)$ tiene orden $m\ge2$ y por la forma local hay $w$ con $m\ge2$ preimágenes: $f$ no sería inyectiva. Por el teorema, $f(\Omega)$ es abierto, y $f^{-1}$ es continua porque la preimagen de un abierto $V\subset\Omega$ por $f^{-1}$ es $f(V)$, abierto. Si $w=f(z)$ y $w_0=f(z_0)$, con $z=f^{-1}(w)\to z_0$ cuando $w\to w_0$,

$$
\frac{f^{-1}(w)-f^{-1}(w_0)}{w-w_0}=\frac{z-z_0}{f(z)-f(z_0)}\longrightarrow\frac1{f'(z_0)} .\ \blacksquare
$$

∎

**Corolario 11.15** (módulo máximo, otra vez). Si $f$ es holomorfa y no constante en una región, $\lvert f\rvert$ no tiene máximo local en ningún punto. Si $\operatorname{Re}f$ o $\lvert f\rvert$ es constante en una región, $f$ es constante.

**Demostración · [Corolario 11.15](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#vc11-max).** Si $\lvert f\rvert$ tuviera un máximo local en $z_0$, la imagen de un disco pequeño estaría contenida en el disco cerrado de radio $\lvert f(z_0)\rvert$, y $f(z_0)$ estaría en su borde, sin ningún entorno abierto dentro de la imagen: contradice la aplicación abierta. Y si $\operatorname{Re}f$ o $\lvert f\rvert$ es constante, $f(\Omega)$ está en una recta o en una circunferencia, que no tienen puntos interiores: $f(\Omega)$ no sería abierto. $\blacksquare$

∎

Es la segunda demostración del módulo máximo del [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html).

## Hurwitz: los ceros se conservan en el límite

Weierstrass ([cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html)) dice que un límite uniforme sobre compactos de funciones holomorfas es holomorfo. ¿Qué pasa con los ceros? Los ceros de los $f_n$ no pueden desaparecer ni aparecer de la nada: tienen que ir a parar a los ceros del límite.

**Teorema 11.16** (teorema de Hurwitz). Sea $\Omega$ una región y $f_n$ holomorfas en $\Omega$ con $f_n\to f$ uniformemente sobre compactos, $f\not\equiv0$. Si $\overline D(z_0,r)\subset\Omega$ y $f$ no se anula sobre $\lvert z-z_0\rvert=r$, entonces existe $n_0$ tal que para $n\ge n_0$, $f_n$ y $f$ tienen el mismo número de ceros en $D(z_0,r)$, contados con multiplicidad.

**Demostración · [Teorema 11.16](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#vc11-hurwitz).** Sea $\mu=\min_{\lvert z-z_0\rvert=r}\lvert f\rvert>0$. Por la convergencia uniforme sobre la circunferencia (un compacto), existe $n_0$ con $\lvert f_n-f\rvert<\mu\le\lvert f\rvert$ sobre ella para $n\ge n_0$. Se aplica Rouché con dueño $f$ y perro $g=f_n-f$: $f+g=f_n$ tiene en $D(z_0,r)$ tantos ceros como $f$. $\blacksquare$

∎

*Diagrama: **Hurwitz con dos sucesiones.** A la izquierda, $f_n=z^2+1/n\to z^2$: los dos ceros $\pm i/\sqrt n$ se acercan al cero doble de $z^2$ y en cada disco pequeño alrededor del $0$ hay exactamente dos. A la derecha, $f_n=1+z/n\to1$, que no tiene ceros: el cero $-n$ de $f_n$ se aleja y desde $n=3$ el disco $\lvert z\rvert<2$ queda sin ceros.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#11-diagrama-8))

**Corolario 11.17** (límites sin ceros y límites inyectivos). Sea $f_n\to f$ uniformemente sobre compactos en una región $\Omega$. (a) Si ninguna $f_n$ se anula en $\Omega$, entonces $f\equiv0$ o $f$ no se anula nunca. (b) Si todas las $f_n$ son inyectivas, entonces $f$ es constante o inyectiva.

**Demostración · [Corolario 11.17](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#vc11-hurwitz-cor).** (a) Si $f\not\equiv0$ y $f(z_0)=0$, los ceros de $f$ son aislados: hay una circunferencia alrededor de $z_0$ donde $f\ne0$. Por Hurwitz, $f_n$ tiene al menos un cero en su interior para $n$ grande: contradicción. (b) Supón $f$ no constante y $f(z_1)=f(z_2)=w$ con $z_1\ne z_2$. Las funciones $f_n-w$ convergen a $f-w\not\equiv0$, que tiene ceros en $z_1$ y $z_2$. Toma dos discos disjuntos alrededor de $z_1$ y $z_2$ con $f\ne w$ sobre sus bordes. Por Hurwitz, para $n$ grande $f_n-w$ se anula en cada disco: hay $a\ne b$ con $f_n(a)=f_n(b)=w$, y $f_n$ no sería inyectiva. $\blacksquare$

∎

Con polinomios, es la continuidad de las raíces respecto de los coeficientes. El criterio de estabilidad de Routh-Hurwitz (*Routh-Hurwitz stability criterion*, que decide la estabilidad sin calcular raíces), que se menciona en la última sección, lleva el nombre del mismo Adolf Hurwitz.

## Estabilidad de sistemas: el criterio de Nyquist como aplicación

> **Imagínalo así.** Cuando un micrófono se acerca al altavoz que lo amplifica, el sonido da una vuelta: sale del altavoz, entra al micrófono, se amplifica otra vez. Si en cada vuelta el sonido regresa más fuerte y exactamente en fase, crece sin límite y el altavoz chilla. Si regresa más débil, se apaga. El criterio de Nyquist mira cuánto y con qué desfase regresa el sonido en cada frecuencia, y dice, sin resolver ninguna ecuación, si el sistema entero chillará.

Un sistema lineal con **función de transferencia** (*transfer function*) $G(s)$ racional, realimentado de manera unitaria, tiene como función de transferencia en lazo cerrado $G/(1+G)$. Sus **polos del lazo cerrado** (*closed-loop poles*) son los ceros de $1+G$, y el sistema es **estable** (*stable*) cuando todos tienen parte real negativa: la respuesta es una suma de exponenciales $e^{st}$, que decaen si $\operatorname{Re}s<0$ (la **transformada de Laplace**, *Laplace transform*, está en [Ecuaciones diferenciales ordinarias](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html) y se usa en el [cap. 13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html)). Contar los polos de $1+G$ con el principio del argumento es más fácil que hallarlos.

**Teorema 11.18** (criterio de Nyquist). Sea $G$ una función racional estrictamente propia (grado del numerador menor que el del denominador) y escrita en forma irreducible (numerador y denominador sin factores comunes), sin polos sobre el eje imaginario, y tal que $1+G$ no se anula sobre él. Sea $P$ el número de polos de $G$ con $\operatorname{Re}s>0$, y $N$ el número de vueltas **horarias** que da la curva $G(i\omega)$, con $\omega$ de $-\infty$ a $+\infty$, alrededor del punto $-1$. Entonces el lazo cerrado tiene exactamente

$$
Z=N+P\tag{11.8}
$$

polos con $\operatorname{Re}s>0$, y es estable si y solo si $Z=0$.

**Demostración · [Teorema 11.18](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#vc11-nyquist).** Sea $L=1+G$, cuyos ceros son los polos del lazo cerrado y cuyos polos son los de $G$. Ambos conjuntos son finitos en $\operatorname{Re}s\ge0$, y ninguno está sobre el eje imaginario. Toma $R$ tan grande que $D_R$ (el segmento de $-iR$ a $iR$ y la semicircunferencia de radio $R$ en $\operatorname{Re}s\ge0$ que cierra desde $iR$ hasta $-iR$) deje adentro todos los ceros y polos de $L$ con $\operatorname{Re}s>0$. Este contorno se recorre en sentido **horario**: el semiplano derecho queda a la derecha al subir por el eje. Por el principio del argumento aplicado al camino antihorario $-D_R$, $\frac1{2\pi i}\oint_{-D_R}L'/L\,dz=Z-P$, luego el índice de $L\circ D_R$ respecto del origen, que es $\frac1{2\pi i}\oint_{D_R}L'/L\,dz$, vale $-(Z-P)$: $L\circ D_R$ da $Z-P$ vueltas horarias alrededor de $0$.

Como $G$ es estrictamente propia, existe $C$ con $\lvert G(z)\rvert\le C/\lvert z\rvert$ para $\lvert z\rvert$ grande. Sobre la semicircunferencia, $L=1+G$ queda entonces en $D(1,C/R)$, y el argumento de $L$ varía a lo sumo $2\arcsin(C/R)$, que tiende a $0$ cuando $R\to\infty$. Sea $V_R$ la variación del argumento de $L(i\omega)$ para $\omega\in[-R,R]$ y $A_R$ la del arco. Entonces $V_R+A_R=-2\pi(Z-P)$ y $A_R\to0$. Además $G(i\omega)\to0$ cuando $\lvert\omega\rvert\to\infty$, así que la curva $L(i\omega)$, $\omega\in\mathbb R$, se cierra en el punto $1$ en los dos extremos y $V_R$ tiende a la variación total $V_\infty$ de esa curva cerrada. Resulta $V_\infty=-2\pi(Z-P)$. Pero $V_\infty=-2\pi N$: son las vueltas horarias de $1+G(i\omega)$ alrededor de $0$, es decir, las de $G(i\omega)$ alrededor de $-1$. Luego $Z-P=N$. $\blacksquare$

∎

*Diagrama: **Cómo se usa el criterio de Nyquist.** A la izquierda, el contorno $D_R$ en el plano $s$: sube por el eje imaginario de $-iR$ a $iR$ y vuelve por una semicircunferencia de radio $R$, en sentido horario; adentro cuentan un polo de $G$ y dos ceros de $1+G$ (polos del lazo cerrado inestables). A la derecha, los cuatro pasos: contar $P$ con $G$ irreducible, trazar $G(i\omega)$ (el arco grande cae en $0$), contar las vueltas horarias $N$ alrededor de $-1$ y obtener $Z=N+P$. Si $Z=0$, estable; si no, hay $Z$ polos a la derecha.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#11-diagrama-9))

*Diagrama: **Nyquist para $G(s)=K/(s+1)^3$.** Las curvas $G(i\omega)$ con $K=4$, $8$ y $10$; a la izquierda completas, a la derecha ampliadas cerca del origen, donde cruzan el eje real negativo en $-K/8$: $-0{,}5$, $-1$ y $-1{,}25$. Con $K=4$ no rodean a $-1$ (lazo estable); con $K=10$ lo rodean dos veces en sentido horario (dos polos inestables).* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#11-diagrama-10))

**Ejemplo 11.19** (G(s) = K/(s + 1)³). Aquí $P=0$ (el único polo, $-1$, es estable). Además $G(i\omega)=K(1-i\omega)^3/(1+\omega^2)^3$, y $\operatorname{Im}(1-i\omega)^3=\omega(\omega^2-3)$, que se anula en $\omega=0$ y en $\omega=\pm\sqrt3$. En $\omega=\sqrt3$ la parte real es $K(1-3\omega^2)/(1+\omega^2)^3=K(-8)/64=-K/8$. Entonces el diagrama corta el eje real negativo solo en $-K/8$ (dos veces, con $\omega=\pm\sqrt3$) y, si $K<8$, queda a la derecha de $-1$: **no rodea** a $-1$, $N=0$, estable. Si $K>8$, el corte está a la izquierda de $-1$ y los dos cruces, en $\omega=\pm\sqrt3$, van hacia arriba del lado izquierdo del punto, es decir, en sentido horario: $N=2$ y $Z=2$, **inestable**. Con $K=4$ el cruce está en $-0{,}5$ y con $K=10$ en $-1{,}25$, como en la figura. La comprobación directa: los polos del lazo cerrado son las raíces de $(s+1)^3+K=0$, esto es $s=-1+\sqrt[3]{K}\,e^{i\pi(2j+1)/3}$, con parte real $-1+\sqrt[3]K/2$ en el par complejo, que cruza el eje imaginario justo en $K=8$ (con $K=8$ los polos son $-3$ y $\pm i\sqrt3$, porque $(s+1)^3+8=(s+3)(s^2+3)$). Y el criterio de Routh-Hurwitz para $s^3+3s^2+3s+(1+K)$ pide $3\cdot3>1+K$, otra vez $K<8$.

**Observación 11.20** (La galería). $G(s)=K/(s+1)^3$ entra aquí y vuelve en el [cap. 13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html), con la transformada de Laplace. El número $8/K$ es el **margen de ganancia** (*gain margin*): por cuánto se puede multiplicar la ganancia antes de que el sistema se vuelva inestable. Con $K=4$ es $2$, unos $6{,}02$ dB.

> **Laboratorio interactivo: Mueve la ganancia de un sistema y mira la curva de Nyquist rodear o no el punto −1**
>
> Mueve $K$ de $0$ a $12$ y mira el diagrama de Nyquist de $G(s)=K/(s+1)^3$ (la mitad $\omega<0$, punteada, es el reflejo de la otra). El punto $-1$ está marcado, y también el cruce en $-K/8$. A la derecha están los tres polos del lazo cerrado, las raíces de $(s+1)^3+K=0$: los del semiplano izquierdo son estables. La lectura cuenta las vueltas horarias alrededor de $-1$ y los polos inestables. Arranca con $K=4$ (cruce en $-0{,}5$, estable); salta a $K=10$ (cruce en $-1{,}25$, rodea dos veces: dos polos a la derecha) y mira que el cambio ocurre justo en $K=8$.
>
> Izquierda: el diagrama de Nyquist, la imagen del eje imaginario por G(s) = K/(s + 1)³ (la mitad ω > 0 en trazo continuo, la mitad ω < 0 es su reflejo). El criterio de Nyquist cuenta cuántas veces rodea esa curva, en sentido horario, al punto −1: ese número es la cantidad de polos del lazo cerrado en el semiplano derecho (como G no tiene polos allí). Derecha: los polos del lazo cerrado, las raíces de (s + 1)³ + K = 0. Sube K de 4 a 10 y mira la curva cruzar −1 al mismo tiempo que dos polos cruzan el eje imaginario.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html#11-lab-5

### Práctica (en la terminal): Cuenta las vueltas de Nyquist con scipy.signal y python-control

Vas a calcular $G(i\omega)$ con `scipy.signal`, contar las vueltas horarias alrededor de $-1$ con la variación del argumento de $1+G$, compararlas con los polos del lazo cerrado y con el recuento de la biblioteca **python-control** (*Python Control Systems Library*). Trabaja en la carpeta `compleja` del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), con el entorno activado, e instala la biblioteca:

```
pip install control
```

1. Guarda este programa como `nyquist.py` y ejecútalo con `python nyquist.py`.

```
"""Criterio de Nyquist para G(s) = K/(s+1)^3 con scipy.signal y python-control.

Uso: python nyquist.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy import signal
import control as ct

def vueltas_horarias(K, n=200001):
    """Vueltas horarias de G(iω) alrededor de -1, con ω de casi -∞ a casi +∞."""
    G = signal.TransferFunction([K], [1, 3, 3, 1])
    w = np.tan(np.linspace(-np.pi / 2 + 1e-4, np.pi / 2 - 1e-4, n))
    _, H = signal.freqresp(G, w)
    arg = np.unwrap(np.angle(1 + H))
    return -(arg[-1] - arg[0]) / (2 * np.pi)

print("   K   cruce -K/8   vueltas N   polos inestables   parte real max   python-control")
for K in (4, 7, 9, 10, 12):
    G = signal.TransferFunction([K], [1, 3, 3, 1])
    _, H = signal.freqresp(G, np.array([np.sqrt(3)]))
    polos = np.roots([1, 3, 3, 1 + K])
    cuenta = ct.nyquist_response(ct.tf([K], [1, 3, 3, 1])).count
    print(f"{K:4d}   {H[0].real:+9.4f}   {round(vueltas_horarias(K), 4) + 0.0:9.4f}   {np.sum(polos.real > 0):16d}   "
          f"{polos.real.max():+14.4f}   {cuenta:14d}")

ct.nyquist_plot(ct.tf([10], [1, 3, 3, 1]))
plt.plot([-1], [0], "rx")
plt.savefig("nyquist.png", dpi=120)
plt.show()
```

2. Cambia la función de transferencia por `[K]` y `np.polymul(np.polymul([1, 1], [1, 2]), [1, 3])` y busca con qué $K$ deja de ser estable (ejercicio 8).

**Qué observar:** en cada fila, las vueltas horarias alrededor de $-1$ coinciden con los polos del lazo cerrado en el semiplano derecho ($0$ para $K<8$, $2$ para $K>8$) y con el recuento de python-control. El cruce con el eje real es siempre $-K/8$, y la parte real máxima de los polos, $-1+\sqrt[3]K/2$, cambia de signo entre $K=7$ y $K=9$.

> **En la práctica.** **El criterio de Nyquist es una herramienta de todos los días en control.** Un amplificador realimentado o el lazo de control de un motor se analizan con el diagrama de Nyquist de su **lazo abierto** (*open loop*: solo $G$, sin cerrar la realimentación) y el **diagrama de Bode** (*Bode plot*: el mismo $G(i\omega)$ con módulo y fase en dos gráficas), de donde salen el margen de ganancia y el **margen de fase** (*phase margin*). En Python, `scipy.signal` calcula la respuesta en frecuencia (`freqresp`, `TransferFunction`, `tf2zpk` para ceros y polos) y **python-control** (*Python Control Systems Library*, una biblioteca de análisis y diseño de sistemas de control) la dibuja y la cuenta con `nyquist_plot` y `nyquist_response`. En procesamiento de señales digitales, el mismo razonamiento con el círculo unidad en lugar del eje imaginario dice cuándo un filtro es estable: sus polos deben quedar dentro del círculo.

## Ejercicios

**Ejercicio 11.1** ★☆☆. Sea $f(z)=\dfrac{z^2(z-2)}{(z+1)^3}$. Calcula $N-P$ sobre las circunferencias $\lvert z\rvert=0{,}5$, $\lvert z\rvert=1{,}5$ y $\lvert z\rvert=3$, y di cuántas vueltas da $f(\gamma)$ alrededor del origen en cada una.

**Pista.** Ceros: $0$ (doble) y $2$. Polo: $-1$ (triple).

**Solución.** En $\lvert z\rvert=0{,}5$ solo cae el cero doble en $0$: $N-P=2$, dos vueltas antihorarias. En $\lvert z\rvert=1{,}5$ están el cero doble y el polo triple ($2$ no): $N-P=2-3=-1$, una vuelta horaria. En $\lvert z\rvert=3$ están los tres puntos: $N=3$ (el $2$ cuenta uno), $P=3$, $N-P=0$.

**Ejercicio 11.2** ★☆☆. Demuestra que $p(z)=z^4+6z+3$ tiene exactamente una raíz en $\lvert z\rvert<1$ y exactamente cuatro en $\lvert z\rvert<2$. ¿Cuántas hay en la corona $1<\lvert z\rvert<2$?

**Pista.** En $\lvert z\rvert=1$ domina $6z$; en $\lvert z\rvert=2$ domina $z^4$. Compara $6$ con $1+3$ y $16$ con $12+3$.

**Solución.** En $\lvert z\rvert=1$: $\lvert 6z\rvert=6>\lvert z^4\rvert+3=4$, así que hay $1$ raíz. En $\lvert z\rvert=2$: $\lvert z^4\rvert=16>15\ge\lvert6z+3\rvert$, así que hay $4$. En la corona hay $4-1=3$.

**Ejercicio 11.3** ★★☆. Demuestra que la ecuación $e^z=3z$ tiene exactamente una solución en $\lvert z\rvert<1$ y que es real.

**Pista.** Dueño $f=-3z$, perro $g=e^z$. Sobre $\lvert z\rvert=1$, $\lvert e^z\rvert=e^{\operatorname{Re}z}\le e$. Para que sea real, usa que las soluciones vienen en pares conjugados.

**Solución.** Sobre $\lvert z\rvert=1$, $\lvert e^z\rvert\le e<3=\lvert3z\rvert$. Por Rouché, $3z-e^z$ tiene tantos ceros en el disco como $3z$: uno. Como $\overline{e^z-3z}=e^{\bar z}-3\bar z$, si $z$ es solución también lo es $\bar z$; siendo única, $z=\bar z$ es real. Resolviendo $e^x=3x$ se obtiene $x=0{,}619061$.

**Ejercicio 11.4** ★★☆. Demuestra que todas las raíces de $z^n+a_{n-1}z^{n-1}+\dots+a_0$ cumplen $\lvert z\rvert<1+M$, con $M=\max_k\lvert a_k\rvert$.

**Pista.** Usa $\rho=1+M$ y suma la serie geométrica de los términos restantes.

**Solución.** Con $\rho=1+M$, sobre $\lvert z\rvert=\rho$ se tiene $\lvert a_{n-1}z^{n-1}+\dots+a_0\rvert\le M(\rho^{n-1}+\dots+1)=M\,\dfrac{\rho^n-1}{\rho-1}=\rho^n-1<\rho^n=\lvert z^n\rvert$, porque $\rho-1=M$. Por Rouché (la proposición del término dominante) el polinomio tiene $n$ raíces en $\lvert z\rvert<\rho$: todas.

**Ejercicio 11.5** ★★☆. Sea $f$ holomorfa en un entorno de $\overline{\mathbb D}$ con $\lvert f(z)\rvert<1$ para $\lvert z\rvert=1$. Demuestra que $f$ tiene exactamente un punto fijo en $\mathbb D$.

**Pista.** Un punto fijo es un cero de $z-f(z)$. Dueño: $-z$.

**Solución.** Sea $F(z)=-z$ y $g=f$. Sobre $\lvert z\rvert=1$, $\lvert g\rvert<1=\lvert F\rvert$. Por Rouché, $F+g=f(z)-z$ tiene tantos ceros en $\mathbb D$ como $F=-z$, que tiene uno. Así hay exactamente un $z$ con $f(z)=z$, contado con multiplicidad.

**Ejercicio 11.6** ★★☆. Sea $s_n(z)=\sum_{k=0}^nz^k/k!$ la suma parcial de $e^z$. Demuestra que, para cada $R>0$, $s_n$ no tiene ceros en $\lvert z\rvert<R$ si $n$ es grande, y compáralo con el menor módulo de un cero de $s_n$ para $n=5,10,20,40$.

**Pista.** $s_n\to e^z$ uniformemente sobre compactos y $e^z$ no se anula. Aplica el corolario de Hurwitz con los discos $D(0,R)$.

**Solución.** Fija $R$. La función $f=e^z$ no se anula, así que sobre $\lvert z\rvert=R$ no se anula y tiene $0$ ceros en $D(0,R)$. Como $s_n\to e^z$ uniformemente sobre compactos, el teorema de Hurwitz da $n_0$ tal que para $n\ge n_0$, $s_n$ también tiene $0$ ceros en $D(0,R)$. Numéricamente, el menor módulo de un cero de $s_n$ es $2{,}1806$; $3{,}6405$; $6{,}4703$ y $12{,}0973$ para $n=5,10,20,40$: los ceros se alejan del origen.

**Ejercicio 11.7** ★★★. Demuestra con la aplicación abierta que si $f$ es holomorfa en una región $\Omega$ y $\lvert f\rvert$ es constante, entonces $f$ es constante. ¿Dónde falla el argumento si $\Omega$ no es conexa?

**Pista.** Si $\lvert f\rvert=c$, la imagen está en la circunferencia $\lvert w\rvert=c$. ¿Tiene interior? Para el final, mira una unión de dos discos.

**Solución.** Si $f$ no fuera constante, $f(\Omega)$ sería abierto y no vacío; pero está contenido en la circunferencia $\lvert w\rvert=c$ (o en $\{0\}$ si $c=0$), que no contiene ningún abierto: contradicción. Si $\Omega$ no es conexa, $f$ es constante en cada componente, pero puede valer $1$ en un disco y $i$ en otro.

**Ejercicio 11.8** ★★★. Sea $G(s)=\dfrac{K}{(s+1)(s+2)(s+3)}$ con $K>0$. Halla el punto donde $G(i\omega)$ corta el eje real negativo, el rango de $K$ para el que el lazo cerrado es estable y, para $K=100$, el número de polos inestables.

**Pista.** El denominador es $s^3+6s^2+11s+6$. $G(i\omega)$ es real cuando la parte imaginaria de $(i\omega)^3+6(i\omega)^2+11(i\omega)+6$ se anula.

**Solución.** El denominador en $s=i\omega$ es $(6-6\omega^2)+i(11\omega-\omega^3)$. Su parte imaginaria se anula en $\omega=0$ y $\omega^2=11$; allí vale $6-66=-60$ y $G(i\sqrt{11})=-K/60$. Como $P=0$, el lazo es estable si $-K/60>-1$: $K<60$ (el criterio de Routh-Hurwitz da $6\cdot11>6+K$, lo mismo). Para $K=100$ el cruce está en $-5/3<-1$, el diagrama rodea a $-1$ dos veces en sentido horario (el mismo argumento de las direcciones de cruce que en el ejemplo): $N=2$, $Z=2$ polos inestables.

**Ejercicio 11.9** ★★★. **Rouché simétrico.** Demuestra que si $f$ y $g$ son holomorfas en una región que contiene a $\gamma$ y su interior y $\lvert f-g\rvert<\lvert f\rvert+\lvert g\rvert$ sobre $\gamma$, entonces $f$ y $g$ tienen el mismo número de ceros dentro de $\gamma$.

**Pista.** La hipótesis impide que $f$ y $g$ se anulen y que $g/f$ sea un real negativo. Así $g/f$ queda en $\mathbb C\setminus(-\infty,0]$, donde hay un logaritmo continuo.

**Solución.** Sobre $\gamma$, si $f(z)=0$ la hipótesis daría $\lvert g\rvert<\lvert g\rvert$, y si $g(z)=0$ daría $\lvert f\rvert<\lvert f\rvert$: ninguna se anula. Sea $h=g/f$ sobre $\gamma$. Si $h$ fuera real $\le0$, $\lvert h-1\rvert=1+\lvert h\rvert$, es decir $\lvert g-f\rvert=\lvert f\rvert+\lvert g\rvert$, lo que la hipótesis excluye. Así $h(\gamma)\subset\mathbb C\setminus(-\infty,0]$, donde $\operatorname{Log}$ es continuo: $\Delta_\gamma\arg h=0$. Como $h'/h=g'/g-f'/f$, $N(g)-N(f)=\frac1{2\pi}\Delta_\gamma\arg h=0$.

## Con la IA

### Prompt para la IA: Ponme a prueba con Rouché

```
Dame un polinomio de grado 5 a 7 y un radio, y yo te diré qué término domina, cuántas raíces hay dentro y qué cota lo prueba. Corrige cada paso y no me des el resultado hasta que yo lo intente.
```

### Prompt para la IA: Revisa mi demostración de la aplicación abierta

```
Te voy a pasar mi demostración de que una función holomorfa no constante es abierta. Revisa que justifique que los ceros de $f-w_0$ son aislados, que defina bien $\delta$ y que aplique Rouché sobre la circunferencia correcta. Señala el primer fallo sin escribirme la demostración.
```

## La idea clave

El teorema de los residuos aplicado a $f'/f$ convierte una integral en un contador: la integral de $f'/f$ sobre una curva cerrada vale $2\pi i$ por los ceros menos los polos que rodea, y equivale a las vueltas que da $f(\gamma)$ alrededor del origen. Comparar dos funciones sobre una curva con $\lvert g\rvert<\lvert f\rvert$ (Rouché) da que $f$ y $f+g$ tienen los mismos ceros, y de ahí salen el conteo de raíces de un polinomio, la aplicación abierta (que una función holomorfa no constante manda abiertos en abiertos y cubre $m$ veces donde $f'$ se anula con orden $m-1$), el teorema de Hurwitz (los ceros pasan al límite) y el criterio de Nyquist, que cuenta los polos inestables de un sistema realimentado. **El número de vueltas que da la imagen de un contorno cuenta los ceros menos los polos encerrados.**

## Pruébate

### Pruébate

- **¿Qué dice el principio del argumento?**
  Respuesta: Que $\frac1{2\pi i}\oint_\gamma f'/f\,dz=N-P$, ceros menos polos dentro de $\gamma$ con multiplicidad, y que equivale a las vueltas de $f(\gamma)$ alrededor del origen.
- **¿Por qué $f'/f$ tiene residuo $m$ en un cero de orden $m$?**
  Respuesta: Porque $f=(z-a)^mh$ da $f'/f=m/(z-a)+h'/h$, con $h'/h$ holomorfa en $a$.
- **¿Cuál es la hipótesis de Rouché y qué concluye?**
  Respuesta: $\lvert g\rvert<\lvert f\rvert$ sobre $\gamma$; $f$ y $f+g$ tienen los mismos ceros dentro de $\gamma$.
- **¿Cuántas raíces de $z^5+3z+1$ hay en $\lvert z\rvert<1$ y cómo se prueba?**
  Respuesta: Una; con $f=3z$ y $g=z^5+1$, $\lvert g\rvert\le2<3=\lvert f\rvert$ sobre $\lvert z\rvert=1$.
- **¿Por qué una función holomorfa no constante es abierta?**
  Respuesta: Porque $\delta=\min\lvert f-f(z_0)\rvert$ sobre una circunferencia pequeña es positivo y, para $\lvert w-f(z_0)\rvert<\delta$, Rouché da un cero de $f-w$ adentro.
- **¿Cuándo es estable $K/(s+1)^3$ en lazo cerrado?**
  Respuesta: Cuando $K<8$: el diagrama corta el eje real en $-K/8$ y rodea a $-1$ solo si $K>8$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se lee el margen de fase sobre la curva de Nyquist (en qué punto se mide) y qué relación tiene con la sobreoscilación de la respuesta a un escalón?
   Pista: busca «phase margin Nyquist plot unit circle overshoot».
2. ¿Qué pasa con el criterio de Nyquist si $G$ tiene un polo en el origen, como un integrador, y cómo se modifica el contorno?
   Pista: busca «Nyquist contour indentation pole at origin».
3. ¿Cómo localiza un algoritmo numérico todos los ceros de una función analítica dentro de una curva usando el principio del argumento y los momentos $\oint z^kf'/f$?
   Pista: busca «Delves Lyness zeros of analytic function contour integral».

## Para saber más

### Para saber más

- [Argument principle](https://en.wikipedia.org/wiki/Argument_principle) · el principio y su relación con los residuos, en inglés
- [Rouché's theorem](https://en.wikipedia.org/wiki/Rouch%C3%A9%27s_theorem) · enunciado, la versión simétrica y ejemplos, en inglés
- [Open mapping theorem (complex analysis)](https://en.wikipedia.org/wiki/Open_mapping_theorem_%28complex_analysis%29) · la aplicación abierta y sus consecuencias, en inglés
- [Hurwitz's theorem (complex analysis)](https://en.wikipedia.org/wiki/Hurwitz%27s_theorem_%28complex_analysis%29) · los ceros en el límite, en inglés
- [Nyquist stability criterion](https://en.wikipedia.org/wiki/Nyquist_stability_criterion) · el criterio, el contorno y los márgenes, en inglés
- [Routh–Hurwitz stability criterion](https://en.wikipedia.org/wiki/Routh%E2%80%93Hurwitz_stability_criterion) · estabilidad sin calcular las raíces, en inglés
- [Gain margin](https://en.wikipedia.org/wiki/Gain_margin) · el margen de ganancia, en inglés
- [Domain coloring](https://en.wikipedia.org/wiki/Domain_coloring) · el coloreado de dominio, en inglés
- [scipy.signal.freqresp](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.freqresp.html) · respuesta en frecuencia de un sistema lineal, en inglés
- [scipy.signal.TransferFunction](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.TransferFunction.html) · función de transferencia en SciPy, en inglés
- [python-control: nyquist_response](https://python-control.readthedocs.io/en/latest/generated/control.nyquist_response.html) · el recuento de vueltas de Nyquist, en inglés
- [python-control: nyquist_plot](https://python-control.readthedocs.io/en/latest/generated/control.nyquist_plot.html) · el diagrama de Nyquist, en inglés
- [numpy.unwrap](https://numpy.org/doc/stable/reference/generated/numpy.unwrap.html) · argumento continuo a lo largo de una curva, en inglés
- [numpy.roots](https://numpy.org/doc/stable/reference/generated/numpy.roots.html) · raíces de un polinomio, en inglés
