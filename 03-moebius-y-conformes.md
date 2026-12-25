---
titulo: "Transformaciones de Möbius y representación conforme"
curso: "Variable compleja"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Transformaciones de Möbius y representación conforme

*Una función holomorfa con derivada distinta de cero no solo deforma el plano: lo deforma conservando los ángulos, como un mapa que cambia la escala y gira pero nunca tuerce una esquina. Este capítulo parte de esa propiedad (conformidad, conformality) y estudia la familia más rica de transformaciones conformes de toda la esfera de Riemann: las homografías o transformaciones de Möbius (Möbius transformations). Forman un grupo, quedan determinadas por la imagen de tres puntos, conservan la razón cruzada (cross-ratio) y mandan círculos y rectas a círculos y rectas. Con ellas se leen las rotaciones de la esfera, los automorfismos del disco y la geometría del disco de Poincaré (Poincaré disk), donde hay infinitas paralelas y los triángulos tienen menos de 180 grados. El capítulo termina con la tecnología: cómo una transformación conforme convierte un problema de electrostática o de flujo de fluido en otro que ya se sabe resolver.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [capítulo 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html) se vio que derivar en ℂ es, de cerca, girar y cambiar de escala. Ahora se saca la consecuencia geométrica y se estudia una familia concreta de funciones, las más sencillas después de los polinomios: los cocientes de dos funciones de grado uno. El coloreado de dominio se explicó a fondo en el [capítulo 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html): el tono es el argumento de $f(z)$ y el brillo, en anillos, el módulo.

## Representación conforme: las funciones holomorfas conservan los ángulos

> **Imagínalo así.** Un mapa de una ciudad dibujado sobre una hoja de goma que se estira distinto en cada lugar: si un cruce en forma de «T» sigue siendo una «T» en todos los puntos, aunque las calles se curven y los tamaños cambien, el estiramiento es **conforme** (*conformal*). Lo prohibido es que un ángulo recto se vuelva agudo en un lado y obtuso en el otro. Eso es justamente lo que una función derivable en ℂ no puede hacer: cerca de cada punto solo gira y cambia de escala, igual en todas las direcciones.

Sea $\gamma:(-\varepsilon,\varepsilon)\to\mathbb C$ una curva de clase $C^1$ con $\gamma(0)=z_0$ y $\gamma'(0)\ne0$. El número $\gamma'(0)$ es su **vector tangente** (*tangent vector*), y el **ángulo** entre dos curvas $\gamma_1,\gamma_2$ que se cortan en $z_0$ es el ángulo orientado $\arg\big(\gamma_2'(0)/\gamma_1'(0)\big)$ del primer vector al segundo.

**Definición 3.1** (aplicación conforme). Una función $f:\Omega\to\mathbb C$ definida en un abierto es **conforme** (*conformal*) en $z_0$ si es diferenciable en el sentido real y, para todo par de curvas $C^1$ que se cortan en $z_0$ con tangentes no nulas, las curvas imagen $f\circ\gamma_1$, $f\circ\gamma_2$ tienen tangentes no nulas en $f(z_0)$ y forman el mismo ángulo **orientado** que $\gamma_1,\gamma_2$. Es conforme en $\Omega$ si lo es en cada punto.

**Teorema 3.2** (holomorfa con derivada no nula es conforme). Si $f$ es holomorfa en $\Omega$ y $f'(z_0)\ne0$, entonces $f$ es conforme en $z_0$. Más aún, el vector tangente de cada curva se multiplica por el mismo número complejo $f'(z_0)$: $\lvert f'(z_0)\rvert$ es el factor local de escala y $\arg f'(z_0)$ el giro local.

**Demostración · [Teorema 3.2](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-holo-conforme).** Por la regla de la cadena para funciones derivables en ℂ, $(f\circ\gamma)'(0)=f'(\gamma(0))\,\gamma'(0)=f'(z_0)\,\gamma'(0)$, que no es cero porque ni $f'(z_0)$ ni $\gamma'(0)$ lo son. Así, para dos curvas, el cociente de las tangentes imagen es

$$
\frac{f'(z_0)\,\gamma_2'(0)}{f'(z_0)\,\gamma_1'(0)}=\frac{\gamma_2'(0)}{\gamma_1'(0)},\tag{3.1}
$$

y el factor $f'(z_0)$ se cancela: el argumento del cociente, que es el ángulo orientado, no cambia. $\blacksquare$

∎

*Diagrama: **Dos rectas y sus imágenes por $z^2$.** A la izquierda, en el plano $z$, dos rectas por $z_0=1+0{,}5i$ con direcciones de $15^\circ$ y $75^\circ$ (ángulo de $60^\circ$ entre ellas). A la derecha, sus imágenes por $f(z)=z^2$: dos parábolas que se cortan en $f(z_0)=0{,}75+i$ con tangentes que también forman $60^\circ$. Las dos flechas giran el mismo ángulo $\arg f'(z_0)$, y por eso el ángulo no cambia.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#03-diagrama-1))

La recíproca también vale, y explica por qué «conforme» y «holomorfa» son casi lo mismo.

**Proposición 3.3** (conforme implica holomorfa). Sea $f=u+iv$ diferenciable en el sentido real en $z_0$ con diferencial invertible. Si $f$ conserva los ángulos orientados en $z_0$, entonces $f$ es derivable en ℂ en $z_0$ (cumple las ecuaciones de Cauchy-Riemann del capítulo 2) y $f'(z_0)\ne0$.

**Demostración · [Proposición 3.3](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-conforme-holo).** El diferencial de $f$ en $z_0$ es una aplicación $\mathbb R$-lineal $L:\mathbb C\to\mathbb C$, que siempre se escribe $L(v)=\alpha v+\beta\bar v$ con $\alpha,\beta\in\mathbb C$ ($\alpha=\partial_zf$, $\beta=\partial_{\bar z}f$). Las curvas $t\mapsto z_0+tv$ y $t\mapsto z_0+t\,iv$ forman un ángulo recto orientado, y sus imágenes tienen tangentes $L(v)$ y $L(iv)=i(\alpha v-\beta\bar v)$. Conservar el ángulo pide que $L(iv)/L(v)$ sea $i$ por un número real positivo, es decir, que

$$
\frac{\alpha v-\beta\bar v}{\alpha v+\beta\bar v}=\frac{1-q}{1+q}>0,\qquad q=\frac{\beta\bar v}{\alpha v}=\frac\beta\alpha\,e^{-2i\theta}\quad(v=\lvert v\rvert e^{i\theta}),\tag{3.2}
$$

para todo $\theta$ (nótese que $\alpha\ne0$: si no, $L(v)=\beta\bar v$ invertiría la orientación y el ángulo se invertiría). Ahora $(1-q)/(1+q)$ real exige que $q$ sea real, y $q=(\beta/\alpha)e^{-2i\theta}$ recorre un círculo de radio $\lvert\beta/\alpha\rvert$ al variar $\theta$: solo es siempre real si $\beta=0$. Entonces $L(v)=\alpha v$ es la multiplicación por un complejo, $\partial_{\bar z}f(z_0)=0$ (Cauchy-Riemann en forma de Wirtinger) y $f'(z_0)=\alpha\ne0$. $\blacksquare$

∎

**Observación 3.4** (La galería). $z^2$ entró en el [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html) y aquí vuelve como ejemplo de lo que la conformidad prohíbe y permite: $f'(z)=2z$ solo se anula en $0$, así que $z^2$ es conforme en $\mathbb C\setminus\{0\}$ y en $0$ **dobla** los ángulos. Más adelante, en el [cap. 11](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html), cubrirá dos veces el plano.

En $z_0=0$ un rayo de ángulo $\theta$ va a un rayo de ángulo $2\theta$: dos rayos que formaban $30^\circ$ forman $60^\circ$ (figura siguiente, panel derecho). En general, si $f'(z_0)=\dots=f^{(m-1)}(z_0)=0$ y $f^{(m)}(z_0)\ne0$, los ángulos se multiplican por $m$ (con $z^3$ se triplican). Por la [factorización del cap. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html#vc04-ceros), $f(z)-f(z_0)=(z-z_0)^mg(z)$ con $g(z_0)\ne0$; si $\gamma(0)=z_0$ y $\gamma'(0)=v\ne0$, $\dfrac{f(\gamma(t))-f(z_0)}{t^m}\to v^mg(z_0)$, de modo que la curva imagen sale con dirección $m\arg v+\arg g(z_0)$ y el ángulo entre dos curvas queda multiplicado por $m$.

*Diagrama: **La cuadrícula, deformada por $z^2$.** A la izquierda, rectas horizontales (naranja) y verticales (azul) del primer cuadrante. En el centro, su imagen por $w=z^2$: dos familias de parábolas que siguen cortándose en ángulo recto, porque la función es conforme allí. A la derecha, el comportamiento en $z=0$ (donde $f'(0)=0$): dos rayos separados $30^\circ$ van a dos rayos separados $60^\circ$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#03-diagrama-2))

> **Laboratorio interactivo: Mueve dos curvas que se cortan y mira sus imágenes por z² y por eᶻ: el ángulo se conserva salvo donde la derivada se anula**
>
> Elige la función, arrastra $z_0$ en el plano de la izquierda y cambia los ángulos de las dos rectas. La lectura da el ángulo en $z$, el ángulo entre las imágenes y $\lvert f'(z_0)\rvert$. Con $z^2$ en $z_0=1+0{,}5i$ y rectas a $15^\circ$ y $75^\circ$, los dos ángulos valen $60^\circ$; con el botón «Llevar $z_0$ al origen», el de la imagen pasa a $120^\circ$. Con $e^z$ nunca ocurre, porque $e^z\ne0$ ($e^z$ se estudia en el [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html): aquí basta saber que $e^{x+iy}=e^x(\cos y+i\operatorname{sen}y)$ y que es su propia derivada).
>
> Arrastra el punto z₀ en el plano z (ratón o dedo) o usa los deslizadores. Las dos curvas son rectas que pasan por z₀ con los ángulos de los deslizadores; a la derecha, sus imágenes.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#03-lab-1

## Homografías y su estructura de grupo

**Definición 3.5** (transformación de Möbius (homografía)). Una **transformación de Möbius** u **homografía** (*Möbius transformation*, *linear fractional transformation*) es una función

$$
M(z)=\frac{az+b}{cz+d},\qquad a,b,c,d\in\mathbb C,\quad ad-bc\ne0 ,\tag{3.3}
$$

definida en la esfera de Riemann $\hat{\mathbb C}=\mathbb C\cup\{\infty\}$ con $M(-d/c)=\infty$ y $M(\infty)=a/c$ si $c\ne0$, y $M(\infty)=\infty$ si $c=0$.

La condición $ad-bc\ne0$ excluye lo degenerado: si $ad-bc=0$ el numerador es un múltiplo del denominador y $M$ es constante. Además, $M'(z)=\dfrac{ad-bc}{(cz+d)^2}\ne0$, así que por el [Teorema 3.2](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-holo-conforme) **toda homografía es conforme** en cada punto del plano donde es finita.

**Teorema 3.6** (las homografías forman un grupo). La composición de dos homografías es una homografía, la inversa de una homografía lo es, y la identidad $z$ lo es. La homografía de matriz $\begin{pmatrix}a&b\\c&d\end{pmatrix}$ compuesta con la de matriz $\begin{pmatrix}a'&b'\\c'&d'\end{pmatrix}$ tiene como matriz el producto de las dos. Dos matrices dan la misma homografía si y solo si una es múltiplo de la otra, de modo que el grupo es $\mathrm{GL}_2(\mathbb C)$ módulo los escalares, es decir, $\mathrm{PSL}_2(\mathbb C)$.

**Demostración · [Teorema 3.6](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-grupo).** Sean $M(z)=\frac{az+b}{cz+d}$ y $N(z)=\frac{a'z+b'}{c'z+d'}$. Entonces

$$
(N\circ M)(z)=\frac{a'\frac{az+b}{cz+d}+b'}{c'\frac{az+b}{cz+d}+d'}=\frac{(a'a+b'c)\,z+(a'b+b'd)}{(c'a+d'c)\,z+(c'b+d'd)},\tag{3.4}
$$

que es el producto de matrices $\begin{pmatrix}a'&b'\\c'&d'\end{pmatrix}\begin{pmatrix}a&b\\c&d\end{pmatrix}$ y tiene determinante $(a'd'-b'c')(ad-bc)\ne0$ (el determinante del producto es el producto de los determinantes); los casos $z=\infty$ y $z=-d/c$ se comprueban con los mismos cálculos, tomando límites. La identidad tiene matriz $I$. La inversa de $M$ se obtiene despejando $w=\frac{az+b}{cz+d}$: $z=\frac{dw-b}{-cw+a}$, de matriz $\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$, con determinante $ad-bc\ne0$. Finalmente, si $\lambda\ne0$, la matriz $\lambda\begin{pmatrix}a&b\\c&d\end{pmatrix}$ da la misma función. Recíprocamente, si dos matrices $A$ y $A'$ dan la misma $M$, entonces $A'^{-1}A$ (cuya homografía es $M^{-1}\circ M$ por la regla del producto) es la identidad: si $\frac{\alpha z+\beta}{\gamma z+\delta}=z$ para todo $z$, entonces $\gamma z^2+(\delta-\alpha)z-\beta=0$ para infinitos $z$, luego $\gamma=\beta=0$ y $\alpha=\delta$, es decir, $A'^{-1}A=\lambda I$ y $A=\lambda A'$. $\blacksquare$

∎

Una homografía tiene una descomposición que explica su geometría.

**Proposición 3.7** (descomposición en movimientos simples). Si $c=0$, $M(z)=\frac ad z+\frac bd$ es un giro con cambio de escala seguido de una traslación. Si $c\ne0$,

$$
M(z)=\frac ac-\frac{ad-bc}{c^2}\cdot\frac1{z+d/c},\tag{3.5}
$$

es decir, una traslación, una **inversión** (*inversion*) $z\mapsto1/z$, un giro con cambio de escala y otra traslación.

**Demostración · [Proposición 3.7](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-descomposicion).** El caso $c=0$ es inmediato ($d\ne0$ porque $ad\ne0$). Si $c\ne0$, se divide: $az+b=\frac ac(cz+d)+\big(b-\frac{ad}c\big)$, luego $M(z)=\frac ac+\frac{b-ad/c}{cz+d}=\frac ac-\frac{ad-bc}{c}\cdot\frac1{cz+d}$, y se saca $c$ del denominador. $\blacksquare$

∎

**Observación 3.8** (La galería). Tres homografías con nombre. $T(z)=\dfrac{z-1}{z+1}$ viene del cap. 1 (matriz $\bigl(\begin{smallmatrix}1&-1\\1&1\end{smallmatrix}\bigr)$). La **transformación de Cayley** (*Cayley transform*) $C(z)=\dfrac{z-i}{z+i}$ entra aquí: $C(i)=0$, $C(0)=-1$, $C(\infty)=1$, $C(1)=-i$, $C(-1)=i$, y lleva el semiplano superior $\mathbb H$ al disco $\mathbb D$: como $\lvert z-i\rvert^2-\lvert z+i\rvert^2=-4\operatorname{Im}z$, se tiene $\lvert C(z)\rvert<1$ si y solo si $\operatorname{Im}z>0$, y $\lvert C(z)\rvert=1$ si y solo si $z\in\mathbb R\cup\{\infty\}$; siendo $C$ biyectiva, $C(\mathbb H)=\mathbb D$ y $C(\mathbb R\cup\{\infty\})=\partial\mathbb D$. Y $M_3(z)=\dfrac{-i(z-1)}{z+1}$ lleva los puntos $1,i,-1$ a $0,1,\infty$ (comprobación: $M_3(i)=1$, $M_3(0)=i$, $M_3(-i)=-1$), y el círculo unitario a la recta real. $1/z$ vuelve del cap. 1 como la inversión de la descomposición.

*Diagrama: **Cayley en coloreado de dominio.** A la izquierda, $C(z)=(z-i)/(z+i)$ coloreada: un **cero** en $i$ (los colores rojo, amarillo, verde dan una vuelta antihoraria) y un **polo** en $-i$ (la vuelta es horaria). El brillo salta a lo largo del eje real, donde $\lvert C\rvert=1$. A la derecha, el esquema: $\mathbb H$ va al disco unidad, el eje real al círculo unidad, $i$ al centro, $0$ a $-1$ y $\infty$ a $1$. La leyenda del coloreado está en el [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html).* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#03-diagrama-3))

> **Laboratorio interactivo: Arrastra los coeficientes de una transformación de Möbius y mira una cuadrícula polar deformarse, con círculos que siguen siendo círculos**
>
> Mueve los ocho deslizadores (partes real e imaginaria de $a,b,c,d$) o toca un botón de la galería. A la izquierda, círculos $\lvert z\rvert=r$ y rayos del plano $z$; a la derecha, sus imágenes. El círculo de prueba (naranja) tiene centro y radio ajustables: la lectura da el centro y el radio de su imagen, o dice «recta». Al cargar el laboratorio está $C(z)=(z-i)/(z+i)$, con $C(i)=0$, $C(0)=-1$ y el círculo unidad yendo a una recta. Si marcas la casilla, el plano $z$ se pinta con el coloreado de dominio de $M(z)$, y el cero y el polo aparecen como los puntos donde los colores giran.
>
> Mueve los ocho deslizadores (las partes real e imaginaria de a, b, c, d) o toca un botón de la galería. Círculos azules y rayos verdes en z; en w, sus imágenes. El círculo de prueba es el naranja.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#03-lab-2

## La razón cruzada y su invariancia

Cada homografía tiene cuatro números libres (tres, por el escalar), y por eso se puede fijar con tres puntos. Para probarlo hace falta un lema pequeño.

**Lema 3.9** (tres puntos fijos). Si una homografía $M$ fija tres puntos distintos de $\hat{\mathbb C}$, entonces $M(z)=z$ para todo $z$.

**Demostración · [Lema 3.9](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-tres-fijos).** Primero, si ninguno de los tres puntos fijos es $\infty$, la ecuación $M(z)=z$ equivale a $cz^2+(d-a)z-b=0$, un polinomio de grado $\le2$ con tres raíces distintas, así que todos sus coeficientes son nulos: $c=0$, $a=d$, $b=0$ y $M(z)=z$. Si uno de los tres puntos es $\infty$, $M(\infty)=\infty$ obliga a $c=0$; entonces $M(z)=\frac ad z+\frac bd$ y los otros dos puntos fijos dan $(a-d)z=-b$ con dos soluciones, es decir, $a=d$ y $b=0$. $\blacksquare$

∎

Para construir la homografía hace falta una pieza: llevar tres puntos dados a $0,1,\infty$.

**Definición 3.10** (razón cruzada). La **razón cruzada** (*cross-ratio*) de cuatro puntos $z_1,z_2,z_3,z_4$ de $\hat{\mathbb C}$ (con $z_2,z_3,z_4$ distintos entre sí) es

$$
(z_1,z_2;z_3,z_4)=\frac{(z_1-z_3)(z_2-z_4)}{(z_1-z_4)(z_2-z_3)} ,\tag{3.6}
$$

y si uno de los puntos es $\infty$, se borran los dos factores donde aparece.

Para tres puntos distintos $p,q,r$, la función $N(z)=(z,q;p,r)=\dfrac{(z-p)(q-r)}{(z-r)(q-p)}$ es una homografía (su determinante es $(q-r)(q-p)(p-r)\ne0$), y cumple $N(p)=0$, $N(q)=1$, $N(r)=\infty$. Tiene además la forma que anuncia el atajo de la figura: es **la** homografía que lleva $p,q,r$ a $0,1,\infty$.

**Teorema 3.11** (existencia y unicidad por tres puntos). Dados tres puntos distintos $z_1,z_2,z_3$ y otros tres distintos $w_1,w_2,w_3$ de $\hat{\mathbb C}$, existe una única homografía $M$ con $M(z_k)=w_k$ para $k=1,2,3$.

**Demostración · [Teorema 3.11](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-tres-puntos).** *Existencia.* Sea $N_z$ la homografía que lleva $z_1,z_2,z_3$ a $0,1,\infty$ y $N_w$ la que lleva $w_1,w_2,w_3$ a $0,1,\infty$ (las del párrafo anterior). Entonces $M=N_w^{-1}\circ N_z$ es una homografía por el [Teorema 3.6](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-grupo) y $M(z_k)=N_w^{-1}(N_z(z_k))=w_k$. *Unicidad.* Si $M$ y $M'$ cumplen lo mismo, $M^{-1}\circ M'$ es una homografía que fija $z_1,z_2,z_3$, y por el [Lema 3.9](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-tres-fijos) es la identidad: $M'=M$. $\blacksquare$

∎

En la práctica se plantea la igualdad $(z,z_1;z_2,z_3)=(w,w_1;w_2,w_3)$ y se despeja $w$; el diagrama de flujo siguiente muestra el procedimiento con sus comprobaciones.

*Diagrama: **Construir la Möbius que lleva tres puntos a otros tres.** Entrada: $z_1,z_2,z_3$ y $w_1,w_2,w_3$. Se comprueba que cada terna tenga puntos distintos (si no, no hay homografía). Se plantea $(z,z_1;z_2,z_3)=(w,w_1;w_2,w_3)$, borrando los factores donde aparezca $\infty$. Se despeja $w$ como cociente de dos polinomios de grado uno. Se verifica $M(z_k)=w_k$ y $ad-bc\ne0$. Salida: la única $M$. Abajo, el atajo con $w=0,1,\infty$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#03-diagrama-4))

**Ejemplo 3.12** (la M₃ de la galería). Para llevar $z_1=1$, $z_2=i$, $z_3=-1$ a $0,1,\infty$ se usa $N(z)=\frac{(z-1)(i+1)}{(z+1)(i-1)}$. Como $\frac{i+1}{i-1}=\frac{(i+1)(-i-1)}{(i-1)(-i-1)}=\frac{-2i}{2}=-i$, queda $M_3(z)=\dfrac{-i(z-1)}{z+1}$, la de la galería.

Falta la propiedad que da su nombre a la sección.

**Teorema 3.13** (invariancia de la razón cruzada). Si $M$ es una homografía y $z_1,\dots,z_4$ son puntos de $\hat{\mathbb C}$ con $z_2,z_3,z_4$ distintos, entonces $(Mz_1,Mz_2;Mz_3,Mz_4)=(z_1,z_2;z_3,z_4)$.

La idea: la razón cruzada es el valor, en $z_1$, de la homografía que manda $z_3,z_4,z_2$ a $0,\infty,1$; componer con $M$ no cambia el resultado porque esa homografía está determinada por tres puntos.

**Demostración · [Teorema 3.13](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-invariancia).** Sea $N(z)=(z,z_2;z_3,z_4)$, la homografía con $N(z_3)=0$, $N(z_4)=\infty$, $N(z_2)=1$, de modo que $(z_1,z_2;z_3,z_4)=N(z_1)$. La función $N\circ M^{-1}$ es una homografía que lleva $Mz_3,Mz_4,Mz_2$ a $0,\infty,1$. Pero la homografía $N'(w)=(w,Mz_2;Mz_3,Mz_4)$ también los lleva ahí, y por la unicidad del [Teorema 3.11](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-tres-puntos) $N\circ M^{-1}=N'$. Evaluando en $Mz_1$: $N(z_1)=N'(Mz_1)=(Mz_1,Mz_2;Mz_3,Mz_4)$. $\blacksquare$

∎

**Ejemplo 3.14** (cuatro puntos y una homografía). Para $0,1,i,2+i$, $(0,1;i,2+i)=\dfrac{(0-i)(1-2-i)}{(0-2-i)(1-i)}=\dfrac{-1+i}{-3+i}=0{,}4-0{,}2i$. Tras $M(z)=\frac{2z+1}{z+3}$, los puntos van a $\frac13$, $\frac34$, $\frac12+\frac12i$ y $\frac{27+5i}{26}$, y la razón cruzada de las imágenes vuelve a ser $0{,}4-0{,}2i$.

*Diagrama: **La razón cruzada no cambia.** A la izquierda, los puntos $z_1=0$, $z_2=1$, $z_3=i$ y $z_4=2+i$. A la derecha, sus imágenes por $w=(2z+1)/(z+3)$. Las posiciones relativas son muy distintas (los cuatro puntos se juntan), pero la razón cruzada vale $0{,}4-0{,}2i$ en los dos planos.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#03-diagrama-5))

> **Laboratorio interactivo: Mueve cuatro puntos, aplícales una homografía y mira que la razón cruzada no cambia**
>
> Arrastra cualquiera de los cuatro puntos del plano $z$ (o usa el selector y los deslizadores) y elige una homografía. La lectura da la razón cruzada de $z_1,\dots,z_4$ y la de sus imágenes, con su diferencia. Al cargar, los puntos son $0,1,i,2+i$ y $M=(2z+1)/(z+3)$, y las dos razones valen $0{,}4-0{,}2i$. El botón «Poner los cuatro en una circunferencia» deja la parte imaginaria de la razón cruzada en cero; la sección siguiente explica por qué.
>
> Arrastra los puntos de la izquierda (el más cercano al dedo se mueve) o usa los deslizadores. Los puntos coloreados de la derecha son sus imágenes, con el mismo color.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#03-lab-3

> **Laboratorio interactivo: Elige tres puntos y sus imágenes y mira construirse la única transformación de Möbius que los lleva**
>
> Arrastra $z_1,z_2,z_3$ (plano izquierdo) y $w_1,w_2,w_3$ (plano derecho). El programa reconstruye la única $M$ con $M(z_k)=w_k$, dibuja la imagen de la cuadrícula y da sus coeficientes normalizados con $ad-bc=1$. Con la casilla «$w_3=\infty$» empieza en la galería: $1,i,-1\mapsto0,1,\infty$, es decir, $M_3$. Mueve un solo punto de llegada: toda la transformación cambia, porque tres puntos la fijan.
>
> Arrastra los puntos de cualquiera de los dos planos: el más cercano al dedo se mueve. A la derecha se dibuja la imagen de la cuadrícula por la única homografía M con M(zₖ) = wₖ.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#03-lab-4

## Círculos y rectas van a círculos y rectas

En la esfera de Riemann una recta es un círculo que pasa por $\infty$. Se dice entonces **círculo generalizado** (*generalized circle*) a un círculo o a una recta (esta última completada con $\infty$).

Todos los círculos generalizados son los conjuntos de soluciones de

$$
A\lvert z\rvert^2+2\operatorname{Re}(\bar\beta z)+B=0,\qquad A,B\in\mathbb R,\ \beta\in\mathbb C,\ \lvert\beta\rvert^2>AB,\tag{3.7}
$$

que es un círculo si $A\ne0$ (de centro $-\beta/A$ y radio $\sqrt{\lvert\beta\rvert^2-AB}/\lvert A\rvert$) y una recta si $A=0$ (entonces $\beta\ne0$).

**Teorema 3.15** (las homografías mandan círculos generalizados en círculos generalizados). Si $M$ es una homografía y $\Gamma$ un círculo generalizado, $M(\Gamma)$ es un círculo generalizado.

**Demostración · [Teorema 3.15](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-circulos).** Por la descomposición [Proposición 3.7](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-descomposicion) basta probarlo para $z\mapsto\lambda z+\mu$ y para $z\mapsto1/z$. Para $w=\lambda z+\mu$ con $\lambda\ne0$, sustituir $z=(w-\mu)/\lambda$ en [(3.7)](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#eq:vc03-circ) da otra ecuación de la misma forma, con $A'=A/\lvert\lambda\rvert^2$ y otra $\beta'$, $B'$ reales (un giro con escala y una traslación llevan círculos a círculos y rectas a rectas). Para $w=1/z$, se sustituye $z=1/w$ en [(3.7)](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#eq:vc03-circ), se usa $1/w=\bar w/\lvert w\rvert^2$ y se multiplica por $\lvert w\rvert^2$:

$$
A+2\operatorname{Re}(\bar\beta\,\bar w)+B\lvert w\rvert^2=0 \iff B\lvert w\rvert^2+2\operatorname{Re}(\beta\,w)+A=0 ,\tag{3.8}
$$

porque $\operatorname{Re}(\bar\beta\bar w)=\operatorname{Re}(\beta w)$. Es la ecuación [(3.7)](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#eq:vc03-circ) con los coeficientes $(A,\beta,B)$ cambiados por $(B,\bar\beta,A)$, que cumple la misma condición $\lvert\beta\rvert^2>AB$. Así la imagen de un círculo generalizado es un círculo generalizado, y el punto $0$ (que es el que se manda a $\infty$) entra en la cuenta tomando $z=0$ en el lugar de la ecuación original: una recta o círculo pasa por $0$ si y solo si $B=0$, y su imagen es una recta ($A'=B=0$). $\blacksquare$

∎

La cuenta da más: un círculo por el polo se vuelve recta, una recta que no pasa por el polo se vuelve un círculo que pasa por el origen, y los demás círculos siguen siendo círculos.

*Diagrama: **La inversión $w=1/z$.** A la izquierda, en el plano $z$: el círculo $\lvert z-1\rvert=1$ (que pasa por $0$), el círculo $\lvert z-2\rvert=0{,}6$ y la recta $\operatorname{Im}z=0{,}9$. A la derecha, sus imágenes: una recta ($\operatorname{Re}w=\tfrac12$), un círculo de centro $\tfrac{2}{3{,}64}$ y radio $\tfrac{0{,}6}{3{,}64}$, y un círculo que pasa por $0$. El centro del círculo original **no** va al centro del círculo imagen.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#03-diagrama-6))

**Corolario 3.16** (razón cruzada real ⇔ cuatro puntos en un círculo generalizado). Sean $z_1,z_2,z_3,z_4$ cuatro puntos distintos de $\hat{\mathbb C}$. La razón cruzada $(z_1,z_2;z_3,z_4)$ es real si y solo si los cuatro puntos están en un mismo círculo generalizado.

**Demostración · [Corolario 3.16](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-concic).** Sea $N(z)=(z,z_2;z_3,z_4)$, que lleva $z_3,z_4,z_2$ a $0,\infty,1$. Por el [Teorema 3.15](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-circulos), $N$ manda el círculo generalizado $\Gamma$ que pasa por $z_2,z_3,z_4$ (existe y es único: tres puntos determinan un círculo generalizado) a un círculo generalizado que contiene $0,1,\infty$, es decir, a $\mathbb R\cup\{\infty\}$. Entonces $z_1\in\Gamma$ si y solo si $N(z_1)=(z_1,z_2;z_3,z_4)$ es real, porque $N$ es biyectiva y $N(\Gamma)=\mathbb R\cup\{\infty\}$. $\blacksquare$

∎

### Práctica (en el navegador): Construye en GeoGebra la homografía que lleva tres puntos a 0, 1 y ∞ y aplícala a varias circunferencias

Vas a ver el [Teorema 3.15](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-circulos). Abre [GeoGebra Clásico](https://www.geogebra.org/classic) en el navegador y escribe cada línea en la barra de «Entrada», con Intro. La letra `i` es la unidad imaginaria.

1. Los tres puntos de partida (arrastrables), uno por línea:

```
A=1+0i
B=0+1i
C=-1+0i
```

2. Una circunferencia que **no** pasa por $C$, un punto $P$ que se mueve sobre ella, su imagen $Q$ por la homografía $z\mapsto\frac{(z-A)(B-C)}{(z-C)(B-A)}$ (la que lleva $A,B,C$ a $0,1,\infty$) y el lugar geométrico que dibuja $Q$:

```
c=Circle((0,0),2)
P=Point(c)
Q=(P-A)*(B-C)/((P-C)*(B-A))
l=Locus(Q,P)
```

3. Una circunferencia que **sí** pasa por $C$ (centro $(1,0)$, radio $2$) y su imagen:

```
d=Circle((1,0),2)
R=Point(d)
S=(R-A)*(B-C)/((R-C)*(B-A))
m=Locus(S,R)
```

4. Arrastra $A$, $B$ o $C$ y mueve $P$ y $R$ sobre sus circunferencias.

**Qué observar:** que la imagen de la circunferencia que no pasa por $C$ es otra circunferencia, y que la de la que pasa por $C$ (el punto que va a $\infty$) es una recta. Con $A=1$, $B=i$, $C=-1$ la función es la $M_3$ de la galería.

## Rotaciones de la esfera y homografías que dejan fijo el disco unitario

La proyección estereográfica del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html) identifica $\hat{\mathbb C}$ con la esfera de Riemann, y las homografías con transformaciones de la esfera. Algunas son rotaciones rígidas.

**Proposición 3.17** (la proyección estereográfica conserva los ángulos). La aplicación $\pi:\mathbb C\to S^2$ del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#vc01-estereografica) conserva el ángulo (no orientado) entre dos curvas $C^1$ que se cortan en un punto.

**Demostración · [Proposición 3.17](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-pi-conforme).** Sea $\gamma$ una curva con $\gamma(0)=z$ y $\gamma'(0)=v\ne0$. Por la fórmula cordal [(1.6)](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#eq:vc01-cordal), $\lVert\pi(\gamma(t))-\pi(z)\rVert=d(\gamma(t),z)$, y dividiendo entre $\lvert t\rvert$ con $t\to0$ la curva $\pi\circ\gamma$ tiene velocidad de módulo $\lambda\lvert v\rvert$, con $\lambda=2/(1+\lvert z\rvert^2)$ que no depende de la dirección de $v$: el diferencial $d\pi_z$, lineal, multiplica por $\lambda$ la longitud de **todo** vector. Por la identidad de polarización, $\langle d\pi_zu,d\pi_zv\rangle=\tfrac14\big(\lVert d\pi_z(u+v)\rVert^2-\lVert d\pi_z(u-v)\rVert^2\big)=\lambda^2\langle u,v\rangle$, y el coseno del ángulo entre las tangentes no cambia. $\blacksquare$

∎

Algunas homografías son rotaciones rígidas de la esfera.

*Diagrama: **Rotar la esfera es una Möbius.** A la izquierda, un corte vertical de la esfera: el polo norte $N=(0,0,1)$, el plano complejo como la recta horizontal por el centro y el punto $P$ de la esfera sobre el rayo de $N$ a $z$. Los círculos de la esfera aparecen como círculos o rectas del plano. A la derecha, una rotación de la esfera alrededor de un eje inclinado, que corresponde a una homografía de la forma $(az+b)/(-\bar bz+\bar a)$ con $\lvert a\rvert^2+\lvert b\rvert^2=1$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#03-diagrama-7))

**Proposición 3.18** (homografías que conservan la distancia cordal). Si $\lvert a\rvert^2+\lvert b\rvert^2=1$, la homografía $\rho(z)=\dfrac{az+b}{-\bar bz+\bar a}$ conserva la distancia cordal del cap. 1: $d(\rho z,\rho w)=d(z,w)$, con $d(z,w)=\dfrac{2\lvert z-w\rvert}{\sqrt{(1+\lvert z\rvert^2)(1+\lvert w\rvert^2)}}$. Es, por tanto, una rotación de la esfera de Riemann. Ejemplos: $z\mapsto e^{i\theta}z$ (rotación de ángulo $\theta$ alrededor del eje que une $0$ con $\infty$) y $z\mapsto-1/z$ (un giro de $\pi$ alrededor del eje que une $i$ con $-i$).

**Demostración · [Proposición 3.18](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-rotaciones).** El determinante de $\rho$ es $\bar a a+b\bar b=1$. Con $c=-\bar b$ y $d=\bar a$, para cualquier $z$ vale

$$
\rho(z)-\rho(w)=\frac{(az+b)(cw+d)-(aw+b)(cz+d)}{(cz+d)(cw+d)}=\frac{z-w}{(cz+d)(cw+d)},\tag{3.9}
$$

(el numerador es $(ad-bc)(z-w)$ con $ad-bc=1$). Además

$$
\lvert az+b\rvert^2+\lvert\bar bz-\bar a\rvert^2=(\lvert a\rvert^2+\lvert b\rvert^2)(\lvert z\rvert^2+1)=\lvert z\rvert^2+1,\tag{3.10}
$$

pues los dobles productos $2\operatorname{Re}(az\bar b)$ y $-2\operatorname{Re}(\bar bz\,a)$ se cancelan. Como $\lvert\bar bz-\bar a\rvert=\lvert cz+d\rvert$, de [(3.10)](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#eq:vc03-norma) sale $1+\lvert\rho z\rvert^2=\dfrac{\lvert z\rvert^2+1}{\lvert cz+d\rvert^2}$. Sustituyendo en la distancia cordal, los factores $\lvert cz+d\rvert\lvert cw+d\rvert$ se cancelan y queda $d(\rho z,\rho w)=d(z,w)$. Los casos con $\infty$ son límites. $\blacksquare$

∎

Estas homografías son **todas** las rotaciones de la esfera (es el hecho $\mathrm{SU}(2)\to\mathrm{SO}(3)$ de grupos de Lie, que aquí no se prueba). Lo que sí se prueba completo es el caso del disco.

**Proposición 3.19** (las homografías que mandan el disco en el disco). Para $a\in\mathbb D$, la homografía $\varphi_a(z)=\dfrac{z-a}{1-\bar az}$ lleva $\mathbb D$ en $\mathbb D$ de manera biyectiva, con inversa $\varphi_{-a}$, $\varphi_a(a)=0$ y $\varphi_a(\partial\mathbb D)=\partial\mathbb D$. Recíprocamente, toda homografía $M$ con $M(\mathbb D)=\mathbb D$ es de la forma $M(z)=e^{i\theta}\varphi_a(z)$ con $a\in\mathbb D$ y $\theta\in\mathbb R$.

**Demostración · [Proposición 3.19](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-disco).** $\varphi_a$ es una homografía (su determinante es $1-\lvert a\rvert^2\ne0$) y tiene su polo en $1/\bar a$, fuera de $\overline{\mathbb D}$. Para $\lvert z\rvert=1$, $\lvert1-\bar az\rvert=\lvert z\rvert\,\lvert\bar z-\bar a\rvert=\lvert z-a\rvert$, de modo que $\lvert\varphi_a(z)\rvert=1$: la circunferencia va a la circunferencia, y como $\varphi_a$ es biyectiva en $\hat{\mathbb C}$, va **sobre** ella. Entonces manda $\hat{\mathbb C}\setminus\partial\mathbb D$ (que tiene dos componentes: $\mathbb D$ y el exterior) a sí mismo componente a componente, y como $\varphi_a(a)=0\in\mathbb D$, manda $\mathbb D$ en $\mathbb D$. La inversa se comprueba por composición: $\varphi_{-a}\circ\varphi_a=\mathrm{id}$.

Recíprocamente, sea $M(\mathbb D)=\mathbb D$ y $a=M^{-1}(0)\in\mathbb D$. La homografía $M_1=M\circ\varphi_{-a}$ cumple $M_1(\mathbb D)=\mathbb D$ y $M_1(0)=M(a)=0$, así que $M_1(z)=\dfrac{\alpha z}{\gamma z+\delta}$. Como $M_1$ manda la circunferencia unidad a sí misma, $\lvert\alpha\rvert=\lvert\gamma z+\delta\rvert$ para todo $\lvert z\rvert=1$, y $\lvert\gamma z+\delta\rvert^2=\lvert\gamma\rvert^2+\lvert\delta\rvert^2+2\operatorname{Re}(\gamma\bar\delta z)$ es constante en la circunferencia solo si $\gamma\bar\delta=0$. Si $\delta=0$, $M_1$ sería constante ($\alpha/\gamma$), lo cual no es una homografía; luego $\gamma=0$ y $M_1(z)=(\alpha/\delta)z$ con $\lvert\alpha/\delta\rvert=1$, es decir, $M_1(z)=e^{i\theta}z$. Así $M=M_1\circ\varphi_a=e^{i\theta}\varphi_a$. $\blacksquare$

∎

**Observación 3.20** (todos los automorfismos del disco). Se llama **automorfismo del disco** (*disk automorphism*) a una biyección holomorfa $\mathbb D\to\mathbb D$. La proposición anterior los encuentra entre las homografías; que **no hay otros**, aunque no se suponga que $f$ es una homografía, es una consecuencia del lema de Schwarz que se demuestra en el [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html). Con la transformación de Cayley $C^{-1}(w)=i\dfrac{1+w}{1-w}$, que lleva el disco al semiplano superior, los automorfismos de $\mathbb H$ que son homografías son exactamente las $z\mapsto\dfrac{az+b}{cz+d}$ con $a,b,c,d$ reales y $ad-bc>0$. Recíprocamente, una homografía con $M(\mathbb H)=\mathbb H$ manda $\mathbb R\cup\{\infty\}$ en sí mismo y, construida con la razón cruzada a partir de las imágenes reales de $0,1,\infty$, tiene coeficientes reales; la fórmula del ejercicio 3 obliga a $ad-bc>0$.

Por ejemplo, $\varphi_{1/2}(\tfrac12)=0$ y $\varphi_{1/2}(0)=-\tfrac12$.

## El disco de Poincaré y la distancia hiperbólica

En el disco $\mathbb D$ se cambia la regla de medir: un camino cerca del borde «cuesta más» que cerca del centro.

> **Imagínalo así.** Un lago helado cuyo hielo se vuelve más pegajoso hacia la orilla: el mismo paso cuesta más cuanto más cerca se está del borde. Para quien camina por dentro, el borde está a distancia infinita, aunque desde arriba se vea a un paso.

**Definición 3.21** (métrica de Poincaré). La **métrica hiperbólica de Poincaré** (*Poincaré metric*) de $\mathbb D$ asigna a un camino $\gamma:[0,1]\to\mathbb D$ de clase $C^1$ la longitud

$$
L_h(\gamma)=\int_0^1\frac{2\,\lvert\gamma'(t)\rvert}{1-\lvert\gamma(t)\rvert^2}\,dt ,\tag{3.11}
$$

y la **distancia** $d(z,w)$ es el ínfimo de $L_h$ sobre los caminos de $z$ a $w$. Las **rectas hiperbólicas** (geodésicas, *geodesics*) son los caminos que realizan esa distancia.

**Teorema 3.22** (los automorfismos son isometrías). Cada $\varphi_a$ y cada giro $z\mapsto e^{i\theta}z$ conservan la longitud $L_h$ y, por tanto, la distancia: $L_h(\varphi_a\circ\gamma)=L_h(\gamma)$. Una transformación que conserva la distancia es una **isometría** (*isometry*).

**Demostración · [Teorema 3.22](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-isometrias).** Para el giro es inmediato ($\lvert e^{i\theta}\rvert=1$). Para $\varphi_a$, $\varphi_a'(z)=\dfrac{1-\lvert a\rvert^2}{(1-\bar az)^2}$ y

$$
1-\lvert\varphi_a(z)\rvert^2=\frac{\lvert1-\bar az\rvert^2-\lvert z-a\rvert^2}{\lvert1-\bar az\rvert^2}=\frac{(1-\lvert a\rvert^2)(1-\lvert z\rvert^2)}{\lvert1-\bar az\rvert^2}\tag{3.12}
$$

(el numerador se desarrolla: $1+\lvert a\rvert^2\lvert z\rvert^2-\lvert z\rvert^2-\lvert a\rvert^2$). Entonces

$$
\frac{\lvert\varphi_a'(z)\rvert}{1-\lvert\varphi_a(z)\rvert^2}=\frac{(1-\lvert a\rvert^2)/\lvert1-\bar az\rvert^2}{(1-\lvert a\rvert^2)(1-\lvert z\rvert^2)/\lvert1-\bar az\rvert^2}=\frac1{1-\lvert z\rvert^2},
$$

y como $\lvert(\varphi_a\circ\gamma)'\rvert=\lvert\varphi_a'(\gamma)\rvert\lvert\gamma'\rvert$, el integrando de [(3.11)](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#eq:vc03-long) para $\varphi_a\circ\gamma$ es el de $\gamma$. $\blacksquare$

∎

**Proposición 3.23** (distancia hiperbólica). Con $0\le r<1$, $d(0,r)=\ln\dfrac{1+r}{1-r}$, y el segmento radial es el único camino más corto. En general,

$$
d(z,w)=\ln\frac{1+\lvert\varphi_w(z)\rvert}{1-\lvert\varphi_w(z)\rvert}=2\operatorname{artanh}\left\lvert\frac{z-w}{1-\bar wz}\right\rvert .\tag{3.13}
$$

**Demostración · [Proposición 3.23](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-distancia).** Sea $\gamma$ un camino de $0$ a $r$, y $\rho(t)=\lvert\gamma(t)\rvert$. Como $\lvert\gamma'\rvert\ge\lvert\rho'\rvert$ (la derivada del módulo no puede ser mayor que la del vector), $L_h(\gamma)\ge\int\frac{2\lvert\rho'\rvert}{1-\rho^2}dt\ge\int_0^r\frac{2\,d\rho}{1-\rho^2}=\ln\frac{1+r}{1-r}$, con igualdad si y solo si $\gamma$ es radial y monótono: el segmento. Para el caso general, $\varphi_w$ es una isometría (teorema anterior) que lleva $w$ a $0$ y $z$ a $\varphi_w(z)$, así que $d(z,w)=d(\varphi_w(z),0)=\ln\frac{1+\lvert\varphi_w(z)\rvert}{1-\lvert\varphi_w(z)\rvert}$; la segunda igualdad es $\operatorname{artanh}x=\frac12\ln\frac{1+x}{1-x}$. $\blacksquare$

∎

Valores: $d(0,0{,}5)=1{,}098612$, $d(0,0{,}9)=2{,}944439$ y $d(0,0{,}99)=5{,}293305$.

**Corolario 3.24** (las rectas del disco). Las rectas hiperbólicas del disco son los diámetros y los arcos de circunferencia ortogonales al borde $\partial\mathbb D$.

**Demostración · [Corolario 3.24](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-geodesicas).** Por el [Proposición 3.23](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-distancia), los diámetros que pasan por $0$ son geodésicas (la ruta radial es la más corta). Dos puntos cualesquiera $z,w$ se llevan por una isometría $\varphi_w$ a $0$ y a $\varphi_w(z)$, y de ahí por un giro al eje real positivo. La geodésica que une $z$ con $w$ es entonces la imagen del segmento $[0,r]$ por la inversa de esa isometría, que es una homografía. Como el diámetro es ortogonal a $\partial\mathbb D$ y las homografías son conformes (conservan ángulos, y mandan $\partial\mathbb D$ en $\partial\mathbb D$ por el [Proposición 3.19](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-disco)), su imagen es un círculo generalizado ortogonal a $\partial\mathbb D$: un arco de circunferencia perpendicular al borde, o un diámetro. $\blacksquare$

∎

*Diagrama: **Triángulo y paralelas en el disco de Poincaré.** A la izquierda, el triángulo de vértices $0$, $\tfrac12$ y $\tfrac12i$: dos lados son diámetros y el tercero un arco ortogonal al borde. Sus ángulos son $90^\circ$ y dos de $31^\circ$ (en radianes, $\tfrac\pi2$, $0{,}540420$ y $0{,}540420$). A la derecha, una recta $L$ y un punto $P$ fuera de ella: dos paralelas límite (naranja), rectas que ni siquiera tocan a $L$ (verde) y una que la corta (gris). Por $P$ pasan infinitas rectas que no cortan a $L$, contra el quinto postulado de Euclides.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#03-diagrama-8))

En ese modelo valen los axiomas de Euclides **menos** el de las paralelas: por un punto exterior a una recta pasan infinitas paralelas. La medida del área es $\dfrac{4\,dx\,dy}{(1-\lvert z\rvert^2)^2}$ y la geometría tiene **curvatura** (*curvature*) constante $-1$: para un triángulo hiperbólico de ángulos $\alpha,\beta,\gamma$ resulta (teorema de Gauss-Bonnet, que no se prueba aquí) que el **área** es $\pi-(\alpha+\beta+\gamma)$, así que **la suma de los ángulos es siempre menor que $\pi$**. Para el triángulo de la galería, con vértices $0$, $0{,}5$, $0{,}5i$, la suma vale $2{,}651635$ y el área $\pi-2{,}651635=0{,}489957$, que una integración numérica de $4/(1-\lvert z\rvert^2)^2$ confirma.

> **Laboratorio interactivo: El disco de Poincaré: traza rectas hiperbólicas entre dos puntos y mira la suma de ángulos de un triángulo**
>
> Arrastra los tres vértices A, B y C. Los lados son rectas hiperbólicas (diámetros y arcos ortogonales al borde). La lectura da los tres ángulos, su suma, el defecto $\pi-\text{suma}$ y los lados medidos con [(3.13)](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#eq:vc03-dist). Al cargar, el triángulo es $0,\tfrac12,\tfrac12i$ con la suma $2{,}651635$. Acerca los vértices al borde: la suma tiende a cero y el área hacia $\pi$, el máximo posible. La casilla «prolongar» dibuja las rectas completas y la otra muestra, para comparar, el triángulo de lados rectos.
>
> Arrastra los vértices A, B y C (el más cercano al dedo se mueve) o usa los deslizadores. Las rectas del disco son diámetros y arcos de circunferencia que cortan el borde en ángulo recto.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#03-lab-5

## El campo electrostático en el plano: llevar un problema difícil a uno simple con una transformación conforme

Una región sin cargas entre conductores tiene un **potencial** (*potential*) $V$ que cumple la **ecuación de Laplace** (*Laplace equation*) $\Delta V=\partial_x^2V+\partial_y^2V=0$, y cada conductor es una curva donde $V$ es constante; el campo es $E=-\nabla V$. Lo mismo describe el flujo plano de un fluido ideal, con velocidad $\nabla V$. El [capítulo 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html) mostró que las funciones armónicas son las partes reales de las holomorfas.

**Proposición 3.25** (las transformaciones conformes conservan lo armónico). Si $f:\Omega\to\Omega'$ es holomorfa y $V$ es armónica de clase $C^2$ en $\Omega'$, entonces $V\circ f$ es armónica en $\Omega$ y $\Delta(V\circ f)=\lvert f'\rvert^2\,(\Delta V)\circ f$.

**Demostración · [Proposición 3.25](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-armonica).** Con las derivadas de Wirtinger, $\Delta=4\partial_z\partial_{\bar z}$ y $\partial_{\bar z}(V\circ f)=(\partial_{\bar w}V)\circ f\cdot\overline{f'}$, porque $f$ es holomorfa ($\partial_{\bar z}f=0$) y $\partial_{\bar z}\bar f=\overline{f'}$. Se deriva respecto de $z$: $\overline{f'}$ es antiholomorfa, así que $\partial_z\overline{f'}=0$, y queda $\partial_z\partial_{\bar z}(V\circ f)=(\partial_w\partial_{\bar w}V)\circ f\cdot f'\overline{f'}=\lvert f'\rvert^2(\partial_w\partial_{\bar w}V)\circ f$. Se multiplica por $4$. $\blacksquare$

∎

Se lleva la región a otra donde la respuesta se conoce, y la solución vuelve con la inversa.

**Ejemplo 3.26** (dos conductores cilíndricos no concéntricos). Entre dos cilindros **concéntricos** de radios $r<1$, con $V=0$ en el exterior y $V=1$ en el interior, la solución es $V(w)=\dfrac{\ln\lvert w\rvert}{\ln r}$ (es la parte real de $\ln w/\ln r$, armónica, y vale $0$ en $\lvert w\rvert=1$ y $1$ en $\lvert w\rvert=r$); la **capacitancia** (*capacitance*) por unidad de longitud es $K=2\pi\varepsilon_0/\ln(1/r)$ (con $\varepsilon_0$ la permitividad del vacío, en el sistema internacional). Si **no son concéntricos**, la cuenta directa es difícil. Sea el círculo $\lvert z\rvert=1$ y, dentro, el círculo $\lvert z-0{,}3\rvert=0{,}4$.

Se busca un número real $a\in(0,1)$ para el cual $w=\varphi_a(z)=\dfrac{z-a}{1-az}$ (un automorfismo del disco, que lleva el círculo grande a sí mismo) mande el círculo pequeño a un círculo **centrado en $0$**. La imagen es un círculo (por el [Teorema 3.15](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-circulos)) simétrico respecto del eje real (el pequeño lo es y $\varphi_a$ tiene coeficientes reales), y corta ese eje en $\varphi_a(0{,}7)$ y $\varphi_a(-0{,}1)$; estará centrado en $0$ exactamente cuando esos dos valores sean opuestos: $\dfrac{0{,}7-a}{1-0{,}7a}=\dfrac{0{,}1+a}{1+0{,}1a}$, que se reduce a $a^2-3{,}1a+1=0$, es decir, $a+1/a=\dfrac{1+0{,}3^2-0{,}4^2}{0{,}3}=3{,}1$, y $a=0{,}365728$. Con ese $a$, $\varphi_a(0{,}7)=0{,}449296$ y $\varphi_a(-0{,}1)=-0{,}449296$. En el plano $w$ los cilindros son concéntricos de radios $1$ y $r=0{,}449296$, así que

$$
V(z)=\frac{\ln\lvert\varphi_a(z)\rvert}{\ln0{,}449296},\qquad K=\frac{2\pi\varepsilon_0}{\ln(1/0{,}449296)}=\frac{2\pi\varepsilon_0}{0{,}800073}\approx7{,}8533\,\varepsilon_0 .\tag{3.14}
$$

Con la fórmula clásica de dos cilindros excéntricos, $K=2\pi\varepsilon_0/\operatorname{arccosh}\frac{R^2+\rho^2-d^2}{2R\rho}$, con $R=1$, $\rho=0{,}4$, $d=0{,}3$: $\operatorname{arccosh}(1{,}3375)=0{,}800073$. Coincide.

*Diagrama: **Dos cilindros excéntricos pasan a coaxiales.** A la izquierda, el problema original: el círculo unidad y el de centro $0{,}3$ y radio $0{,}4$, con equipotenciales (azul, círculos) y líneas de campo (naranja) calculadas por la homografía inversa. A la derecha, en el plano $w=(z-a)/(1-az)$ con $a=0{,}3657$: los círculos de radios $1$ y $0{,}4493$ son concéntricos, las equipotenciales son círculos y las líneas de campo, radios.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#03-diagrama-9))

El mismo mecanismo sirve para el flujo alrededor de un perfil de ala (*airfoil*). Se parte de una transformación conforme concreta, la de Joukowski.

**Definición 3.27** (transformación de Joukowski). La **transformación de Joukowski** (*Joukowsky transform*) es $J(z)=z+\dfrac1z$. Su derivada $J'(z)=1-\dfrac1{z^2}$ solo se anula en $z=\pm1$, de modo que $J$ es conforme fuera de esos dos puntos. Lleva el círculo $\lvert z\rvert=1$ al segmento $[-2,2]$, y un círculo que pasa por $z=1$ y contiene a $-1$ en su interior a una curva con un borde de salida afilado: un **perfil de Joukowski**.

Para un fluido ideal que llega con velocidad $U$ formando un ángulo $\alpha$ con el eje real, el flujo alrededor de un cilindro circular de centro $c$ y radio $a$ tiene el **potencial complejo** (la parte imaginaria de $W$ es constante a lo largo de las líneas de corriente, y $\Lambda>0$ es la **circulación** (*circulation*) en sentido horario)

$$
W(z)=U\Big[e^{-i\alpha}(z-c)+\frac{a^2e^{i\alpha}}{z-c}\Big]+\frac{i\Lambda}{2\pi}\ln(z-c),\tag{3.15}
$$

con $\Lambda$ la circulación (el giro neto alrededor del cuerpo). Cualquier valor de $\Lambda$ da un flujo válido, y cada uno deja el cilindro como una línea de corriente. La **condición de Kutta** (*Kutta condition*) elige uno solo: pide que la velocidad $W'(z)$ se anule en el punto $z=1$ que se vuelve el borde de salida del perfil, para que el flujo no dé la vuelta a una arista aguda. Con $c=-0{,}12+0{,}12i$, el círculo $\lvert z-c\rvert=a=\lvert1-c\rvert=1{,}126410$ pasa por $z=1$; con $\alpha=8^\circ$ y $U=1$, la condición $W'(1)=0$ da $\Lambda=3{,}4521$, la fórmula clásica $\Lambda=4\pi Ua\operatorname{sen}(\alpha+\beta)$ con $\beta=6{,}12^\circ$ la elevación del centro. La **sustentación** (*lift*) por unidad de envergadura es $\rho U\Lambda$ ($\rho$, la densidad del fluido): es el teorema de Kutta-Joukowski.

*Diagrama: **Flujo potencial y Joukowski.** A la izquierda, en el plano $z$, las líneas de corriente alrededor de un cilindro (círculo naranja) que pasa por $z=1$, con la circulación de Kutta ($\Lambda=3{,}4521$, $\alpha=8^\circ$). A la derecha, las mismas líneas por $J(z)=z+1/z$: el círculo se vuelve un perfil con arista en $w=2$ y las líneas de corriente envuelven el perfil. El flujo alrededor del perfil no se resolvió: se llevó desde el plano donde ya estaba resuelto.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#03-diagrama-10))

> **En la práctica.** **Dónde vive esto hoy.** *Aerodinámica.* La transformación de Joukowski fue uno de los primeros modelos analíticos de un ala; la condición de Kutta sigue en el centro de los métodos de paneles actuales. *Radiofrecuencia.* La carta de Smith es la transformación $\Gamma_{\mathrm R}=(z-1)/(z+1)$, nuestra $T$: lleva la impedancia normalizada $z$ al coeficiente de reflexión $\Gamma_{\mathrm R}$, y el semiplano $\operatorname{Re}z>0$ al disco unidad ($z=1+i$ va a $0{,}2+0{,}4i$ y el cortocircuito $z=0$ a $-1$). *Capacidades.* Las capacidades en 2D se calculan con transformaciones conformes; los mapas de Schwarz-Christoffel (de un semiplano a un polígono) tienen programas como el Toolbox de Driscoll para MATLAB. *Aprendizaje automático.* Los «Poincaré embeddings» colocan jerarquías en el disco de Poincaré, donde el volumen crece como en un árbol.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Calcula $C(i)$, $C(0)$, $C(\infty)$, $C(1)$ y $C(-1)$ para $C(z)=\dfrac{z-i}{z+i}$ y comprueba cuáles de esos valores están en el círculo unitario.

**Pista.** Sustituye uno a uno. Para $\infty$ usa $a/c$. Mira el módulo de cada resultado.

**Solución.** $C(i)=0$, $C(0)=-i/i=-1$, $C(\infty)=a/c=1$, $C(1)=\frac{1-i}{1+i}=\frac{(1-i)^2}{2}=-i$, $C(-1)=\frac{-1-i}{-1+i}=i$. Salvo $C(i)=0$ (el centro), los otros cuatro tienen módulo $1$: el eje real y el $\infty$ van al círculo unitario.

**Ejercicio 3.2** ★☆☆. Halla la homografía que lleva $0,1,\infty$ a $1,\infty,0$.

**Pista.** Escribe $M(z)=(az+b)/(cz+d)$ y traduce cada condición: $M(\infty)=a/c=0$, $M(1)=\infty$ y $M(0)=1$.

**Solución.** $a=0$; $M(1)=\infty$ da $c+d=0$; $M(0)=b/d=1$ da $b=d$. Entonces $M(z)=\dfrac{d}{-dz+d}=\dfrac1{1-z}$. Comprobación: $M(0)=1$, $M(1)=\infty$, $M(\infty)=0$.

**Ejercicio 3.3** ★★☆. Prueba que si $a,b,c,d$ son reales y $ad-bc>0$, entonces $\operatorname{Im}M(z)=\dfrac{(ad-bc)\operatorname{Im}z}{\lvert cz+d\rvert^2}$ y $M$ lleva el semiplano superior $\mathbb H$ en sí mismo.

**Pista.** Multiplica numerador y denominador por el conjugado del denominador.

**Solución.** $M(z)=\dfrac{(az+b)(c\bar z+d)}{\lvert cz+d\rvert^2}$ y el numerador es $ac\lvert z\rvert^2+ad\,z+bc\,\bar z+bd$, cuya parte imaginaria (con $a,b,c,d$ reales) es $ad\operatorname{Im}z-bc\operatorname{Im}z$. Si $\operatorname{Im}z>0$ y $ad-bc>0$, el resultado es positivo. Además la inversa, de matriz $\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$, también tiene coeficientes reales y determinante $ad-bc>0$, así que manda $\mathbb H$ en $\mathbb H$ y $M(\mathbb H)=\mathbb H$.

**Ejercicio 3.4** ★★☆. Demuestra que cambiar $z_1\leftrightarrow z_2$ invierte la razón cruzada: $(z_2,z_1;z_3,z_4)=1/(z_1,z_2;z_3,z_4)$. Para $0,1,i,2+i$, ¿cuánto vale la razón cruzada con $z_1$ y $z_2$ intercambiados?

**Pista.** Escribe las dos fracciones con la definición [(3.6)](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#eq:vc03-razon) y compáralas.

**Solución.** $(z_2,z_1;z_3,z_4)=\dfrac{(z_2-z_3)(z_1-z_4)}{(z_2-z_4)(z_1-z_3)}$, que es el recíproco de $\dfrac{(z_1-z_3)(z_2-z_4)}{(z_1-z_4)(z_2-z_3)}$. Con $0{,}4-0{,}2i$: $\dfrac1{0{,}4-0{,}2i}=\dfrac{0{,}4+0{,}2i}{0{,}2}=2+i$.

**Ejercicio 3.5** ★★☆. Calcula la distancia hiperbólica $d(\tfrac12,\tfrac12i)$ con [(3.13)](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#eq:vc03-dist) y compárala con $d(0,\tfrac12)$.

**Pista.** $z-w=\tfrac12-\tfrac12i$ y $1-\bar wz=1+\tfrac14i$.

**Solución.** $\lvert z-w\rvert=\tfrac{\sqrt2}2=0{,}707107$, $\lvert1-\bar wz\rvert=\sqrt{1+\tfrac1{16}}=1{,}030776$, cociente $q=0{,}685994$. Entonces $d=\ln\dfrac{1+q}{1-q}=\ln5{,}369\ldots=1{,}680700$, que es mayor que $d(0,\tfrac12)=1{,}098612$. El cociente de distancias es $1{,}68/1{,}10\approx1{,}53$ en la métrica de Poincaré y $0{,}7071/0{,}5\approx1{,}41$ en la euclidiana: lejos del centro, el mismo paso cuesta más.

**Ejercicio 3.6** ★★☆. Demuestra que $T(z)=\dfrac{z-1}{z+1}$ es una rotación de la esfera, que fija $i$ y $-i$, y que $T^4=\mathrm{id}$.

**Pista.** Normaliza la matriz dividiéndola entre $\sqrt2$ y compárala con la forma de [Proposición 3.18](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-rotaciones). Calcula $T\circ T$.

**Solución.** La matriz $\begin{pmatrix}1&-1\\1&1\end{pmatrix}$ tiene determinante $2$; dividida entre $\sqrt2$ es $\begin{pmatrix}a&b\\-\bar b&\bar a\end{pmatrix}$ con $a=\frac1{\sqrt2}$ y $b=-\frac1{\sqrt2}$ ($\lvert a\rvert^2+\lvert b\rvert^2=1$), así que $T$ es una rotación. $T(z)=z\iff z^2+1=0\iff z=\pm i$. $T(T(z))=\dfrac{\frac{z-1}{z+1}-1}{\frac{z-1}{z+1}+1}=\dfrac{-2}{2z}=-\dfrac1z$ y $T^4=(-1/z)\circ(-1/z)=z$. Es una rotación de $90^\circ$ alrededor del eje $i$–$(-i)$.

**Ejercicio 3.7** ★★★. Dados dos puntos $z,w\in\mathbb D$ y otros dos $z',w'\in\mathbb D$ con $d(z,w)=d(z',w')$, prueba que existe un automorfismo del disco (de la forma $e^{i\theta}\varphi_a$) que lleva $z$ a $z'$ y $w$ a $w'$.

**Pista.** Lleva $z$ a $0$ con $\varphi_z$ y mira dónde cae $w$. Gira para que quede en el eje real positivo. Haz lo mismo con $z',w'$ y compón.

**Solución.** Con $\sigma=\varphi_z$ y $\sigma'=\varphi_{z'}$, los puntos $\sigma(w)$ y $\sigma'(w')$ tienen el mismo módulo $r$, porque por [(3.13)](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#eq:vc03-dist) $d(0,\lvert\sigma(w)\rvert)=d(z,w)=d(z',w')=d(0,\lvert\sigma'(w')\rvert)$ y $d(0,\cdot)$ es creciente e inyectiva. Se toma el giro $R(\zeta)=e^{i\theta}\zeta$ con $e^{i\theta}=\sigma'(w')/\sigma(w)$ (si $r=0$, no hay nada que girar). Entonces $M=\sigma'^{-1}\circ R\circ\sigma$ cumple $M(z)=z'$ y $M(w)=w'$.

**Ejercicio 3.8** ★★★. Repite el cálculo del ejemplo de los cilindros con el círculo grande $\lvert z\rvert=1$ y el pequeño $\lvert z-0{,}5\rvert=0{,}3$. Halla $a$, el radio $r$ del círculo imagen y la capacitancia por unidad de longitud, y compárala con la fórmula del $\operatorname{arccosh}$.

**Pista.** $a+1/a=(1+c^2-\rho^2)/c$ con $c=0{,}5$, $\rho=0{,}3$. El radio imagen es $\varphi_a(c+\rho)$.

**Solución.** $a+1/a=\dfrac{1+0{,}25-0{,}09}{0{,}5}=2{,}32$, $a=0{,}572122$. El radio imagen es $\varphi_a(0{,}8)=\dfrac{0{,}8-0{,}572122}{1-0{,}572122\cdot0{,}8}=0{,}420204$ (y $\varphi_a(0{,}2)=-0{,}420204$). Entonces $\ln(1/r)=0{,}867015$ y $K=2\pi\varepsilon_0/0{,}867015=7{,}2469\,\varepsilon_0$. La fórmula clásica: $\operatorname{arccosh}\dfrac{1+0{,}09-0{,}25}{0{,}6}=\operatorname{arccosh}1{,}4=0{,}867015$. Coincide.

## Con la IA

### Prompt para la IA: Ponme a prueba con Möbius

```
Dame tres puntos y tres imágenes (por ejemplo $0,1,i\mapsto1,\infty,0$) y yo escribiré la homografía con el procedimiento de la razón cruzada. Corrige cada paso, pídeme la verificación con los tres puntos y, si hay errores, dime solo el primero.
```

### Prompt para la IA: Revisa mi demostración

```
Te paso mi demostración de que las homografías llevan círculos generalizados a círculos generalizados con la descomposición en traslación, giro con escala e inversión. Revisa que trate el círculo que pasa por el polo y señala el primer hueco sin darme la solución.
```

## La idea clave

Una homografía $z\mapsto(az+b)/(cz+d)$ queda determinada por la imagen de tres puntos, y por eso se construye con la razón cruzada. Es una transformación conforme de toda la esfera de Riemann, forma un grupo, conserva la razón cruzada y lleva círculos y rectas a círculos y rectas. Las rotaciones de la esfera y los automorfismos $e^{i\theta}\varphi_a$ del disco son casos especiales; estos últimos son las isometrías del disco de Poincaré, donde las rectas son arcos ortogonales al borde y los triángulos suman menos de $\pi$. En la práctica, una transformación conforme lleva un problema de potencial a otro cuya solución se conoce. **Una transformación de Möbius queda determinada por la imagen de tres puntos.**

## Pruébate

### Pruébate

- **¿Qué significa que $f$ sea conforme en $z_0$ y cuándo lo es una función holomorfa?**
  Respuesta: Que conserva los ángulos orientados entre curvas que se cortan en $z_0$; una holomorfa lo es donde $f'(z_0)\ne0$, porque multiplica cada tangente por $f'(z_0)$.
- **¿Por qué $z^2$ dobla los ángulos en $0$?**
  Respuesta: Porque $f'(0)=0$: cerca de $0$ se comporta como $z^2$ y manda rayos de ángulo $\theta$ a rayos de ángulo $2\theta$.
- **¿Cuántos puntos y qué datos determinan una homografía?**
  Respuesta: Tres puntos distintos y sus imágenes: existe una única, que se construye con las que llevan cada terna a $0,1,\infty$.
- **¿Qué es invariante bajo cualquier homografía y para qué sirve?**
  Respuesta: La razón cruzada de cuatro puntos; es real exactamente cuando los cuatro puntos están en un mismo círculo o recta.
- **¿Por qué una circunferencia que pasa por el polo se vuelve recta?**
  Respuesta: Porque pasar por el polo es $B=0$, y la inversión cambia $(A,\beta,B)$ por $(B,\bar\beta,A)$, que anula el coeficiente de $\lvert w\rvert^2$.
- **¿Cómo se mide la distancia en el disco de Poincaré y por qué el borde queda a distancia infinita?**
  Respuesta: Con $2\lvert dz\rvert/(1-\lvert z\rvert^2)$; $d(0,r)=\ln\frac{1+r}{1-r}\to\infty$ cuando $r\to1$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el grupo $\mathrm{PSL}_2(\mathbb C)$ y por qué es isomorfo al grupo de Lorentz restringido?
   Pista: busca «Möbius group Lorentz group celestial sphere».
2. ¿Qué dice el teorema de la aplicación de Riemann (*Riemann mapping theorem*) y por qué no existe una transformación conforme de ℂ a $\mathbb D$?
   Pista: busca «Riemann mapping theorem simply connected conformal disk».
3. ¿Qué es una transformación de Schwarz-Christoffel y cómo se aplica un semiplano a un polígono?
   Pista: busca «Schwarz-Christoffel mapping polygon half-plane».
4. ¿Qué es la curvatura de Gauss y por qué el teorema de Gauss-Bonnet da el área $\pi-(\alpha+\beta+\gamma)$ de un triángulo hiperbólico?
   Pista: busca «Gauss-Bonnet hyperbolic triangle area».
5. ¿Cómo se forma el vórtice de arranque cuando un ala empieza a moverse y por qué su circulación es opuesta a la que queda alrededor del ala?
   Pista: busca «starting vortex Kelvin circulation theorem airfoil».

## Para saber más

### Para saber más

- [Möbius transformation](https://en.wikipedia.org/wiki/M%C3%B6bius_transformation) · definición, grupo y acción sobre la esfera, en inglés
- [Cross-ratio](https://en.wikipedia.org/wiki/Cross-ratio) · la razón cruzada y sus invariancias, en inglés
- [Conformal map](https://en.wikipedia.org/wiki/Conformal_map) · transformaciones conformes y ejemplos, en inglés
- [Poincaré disk model](https://en.wikipedia.org/wiki/Poincar%C3%A9_disk_model) · el disco de Poincaré, sus rectas y su métrica, en inglés
- [Hyperbolic triangle](https://en.wikipedia.org/wiki/Hyperbolic_triangle) · área y suma de ángulos, en inglés
- [Joukowsky transform](https://en.wikipedia.org/wiki/Joukowsky_transform) · la transformación de Joukowski y los perfiles, en inglés
- [Kutta condition](https://en.wikipedia.org/wiki/Kutta_condition) · la condición de Kutta, en inglés
- [Smith chart](https://en.wikipedia.org/wiki/Smith_chart) · la carta de Smith como una homografía, en inglés
- [Stereographic projection](https://en.wikipedia.org/wiki/Stereographic_projection) · la proyección estereográfica y las rotaciones de la esfera, en inglés
- [Schwarz-Christoffel mapping](https://en.wikipedia.org/wiki/Schwarz%E2%80%93Christoffel_mapping) · de un semiplano a un polígono, en inglés
- [Poincaré Embeddings for Learning Hierarchical Representations](https://arxiv.org/abs/1705.08039) · jerarquías en el disco de Poincaré, en inglés
- [Schwarz-Christoffel Toolbox](https://tobydriscoll.net/project/sc-toolbox/) · programas de mapas de Schwarz-Christoffel de Driscoll, en inglés
- [GeoGebra Clásico](https://www.geogebra.org/classic) · la herramienta de la práctica, sin cuenta
