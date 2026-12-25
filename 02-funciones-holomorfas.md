---
titulo: "Derivar en ℂ: las ecuaciones de Cauchy-Riemann"
curso: "Variable compleja"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Derivar en ℂ: las ecuaciones de Cauchy-Riemann

*En la recta, una función derivable puede ser casi cualquier cosa. En el plano complejo, derivar exige que el cociente incremental tenga el mismo límite por infinitas direcciones, y esa exigencia lo cambia todo: la derivada resulta ser una rotación con cambio de escala, y la función, un objeto rígido. Este capítulo define la derivada compleja y las funciones holomorfas (holomorphic functions), demuestra las ecuaciones de Cauchy-Riemann (Cauchy-Riemann equations) como condición necesaria y, con parciales continuas, suficiente, introduce las derivadas de Wirtinger (Wirtinger derivatives), prueba que las partes real e imaginaria son armónicas y construye la conjugada armónica (harmonic conjugate) en un disco, y termina con las funciones racionales, sus ceros y polos, y las fracciones simples (partial fractions).*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html) dejó el plano complejo como una geometría y el coloreado de dominio como la forma de ver una función de ℂ en ℂ (el álgebra de ℂ está en [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/10-complejos.html)). Ahora se pregunta qué significa **derivar** una de esas funciones. La respuesta parece una copia de la de primer semestre y no lo es: el cambio de una palabra, «$h$ tiende a cero» en ℂ y no en ℝ, vuelve rígida a la función. Todo el resto del curso sale de esa rigidez.

## La derivada compleja y por qué es más exigente que la real

> **Imagínalo así.** Derivar una función real es medir la pendiente de una calle: te acercas al punto por la izquierda o por la derecha, y si las dos pendientes coinciden, la calle es suave ahí. En el plano complejo no hay una calle sino una plaza: puedes acercarte al punto desde cualquier ángulo, por una espiral o por una recta. La derivada existe solo si **todos** los caminos leen la misma pendiente, y esa «pendiente» es un número complejo, es decir, un giro y un estiramiento.

**Definición 2.1** (derivada compleja y función holomorfa). Sea $\Omega\subseteq\mathbb C$ abierto, $f:\Omega\to\mathbb C$ y $z_0\in\Omega$. La función es **derivable** (*differentiable*) en $z_0$ si existe el límite, con $h$ complejo,

$$
f'(z_0)=\lim_{h\to0}\frac{f(z_0+h)-f(z_0)}{h}.\tag{2.1}
$$

Es **holomorfa** (*holomorphic*) en $\Omega$ si es derivable en todo punto de $\Omega$. Una función **entera** (*entire*) es una holomorfa en todo ℂ. «Existe el límite» significa que el cociente $Q(h)$ se acerca al mismo número $f'(z_0)$ cuando $h\to0$ por **cualquier** camino, no solo por el eje real.

En ℝ solo hay dos maneras de acercarse a un punto. En ℂ hay una circunferencia entera de direcciones, $h=te^{i\varphi}$ con $\varphi\in[0,2\pi)$, y además caminos curvos.

*Diagrama: **Dos direcciones contra infinitas.** A la izquierda, en la recta real, $x_0$ se alcanza desde la izquierda ($h\to0^-$) y desde la derecha ($h\to0^+$): basta que los dos límites coincidan. A la derecha, en el plano, $z_0$ se alcanza desde dieciséis direcciones (y desde todas las demás): el cociente $Q(h)$ debe tender al mismo $f'(z_0)$ por todas.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#02-diagrama-1))

**Ejemplo 2.2** (z² es derivable en todo ℂ). Con $f(z)=z^2$: $\dfrac{(z_0+h)^2-z_0^2}{h}=2z_0+h\to2z_0$, sin importar cómo $h$ se acerque a $0$. Así $(z^2)'=2z$ y $z^2$ es entera. El mismo cálculo da $(z^n)'=nz^{n-1}$ con el binomio, y $(1/z)'=-1/z^2$ para $z\ne0$ (ejercicio 1).

**Ejemplo 2.3** (z̄ no es derivable en ningún punto). Con $f(z)=\bar z$ y $h=te^{i\varphi}$ con $t>0$:

$$
\frac{\overline{z_0+h}-\overline{z_0}}{h}=\frac{\bar h}{h}=\frac{te^{-i\varphi}}{te^{i\varphi}}=e^{-2i\varphi}.\tag{2.2}
$$

El cociente **no depende de $t$ ni de $z_0$**, solo de la dirección: vale $1$ si $\varphi=0$ y $-1$ si $\varphi=\pi/2$. Por dos caminos distintos hay dos límites distintos, así que no hay límite, en ningún $z_0$. $\blacksquare$

**Observación 2.4** (La galería). $\bar z$ entra aquí como **el contraejemplo** de la galería: no es holomorfa en ningún punto y $\oint_{\lvert z\rvert=1}\bar z\,dz=2\pi i$ (se calcula en el cap. 6; el cap. 7 la usa para mostrar que el teorema de Morera falla sin la hipótesis de holomorfía). $z^2$ y $1/z$ ya entraron en el [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html); $e^z$ se estudia a fondo en los [caps. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html) y [5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html), y aquí solo se usa su fórmula $e^x(\cos y+i\operatorname{sen}y)$.

> **Laboratorio interactivo: Acerca h a cero desde distintas direcciones y mira coincidir el cociente incremental para z² y no para z̄**
>
> Elige $f$ y el punto $z_0$ (por defecto, $z^2$ en $z_0=1$). El panel izquierdo es el plano de $h$: doce puntos de colores sobre la circunferencia $\lvert h\rvert=t$, uno por dirección. El derecho es el plano del cociente $Q(h)$, con un punto del mismo color por dirección. Achica $\lvert h\rvert$ con el deslizador (o pulsa «Acercar h a 0»). Con $z^2$, los doce puntos se juntan en $f'(1)=2$; con $\bar z$ se quedan separados en la circunferencia unitaria, en $e^{-2i\varphi}$; con $\lvert z\rvert^2$ solo se juntan si pones $z_0=0$.
>
> Mueve el deslizador de |h| hacia la derecha, o pulsa «Acercar h a 0», y mira los doce puntos de la derecha. Cada color es una dirección de aproximación. El punto negro es la dirección φ que elegiste.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#02-lab-1

Un límite que existe por todos los caminos tiene una consecuencia inmediata, la misma que en ℝ.

**Proposición 2.5** (continuidad y reglas de derivación). Si $f$ es derivable en $z_0$, es continua en $z_0$. Si $f$ y $g$ lo son, también $f+g$, $fg$ y (si $g(z_0)\ne0$) $f/g$, con $(fg)'=f'g+fg'$, y la composición $g\circ f$ si $g$ es derivable en $f(z_0)$, con $(g\circ f)'(z_0)=g'(f(z_0))\,f'(z_0)$.

**Demostración · [Proposición 2.5](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#vc02-reglas).** Si $f$ es derivable en $z_0$, $f(z_0+h)-f(z_0)=Q(h)\,h\to f'(z_0)\cdot0=0$. Para el producto, escribe $f(z_0+h)=f(z_0)+f'(z_0)h+\varepsilon_1(h)h$ y lo mismo para $g$, con $\varepsilon_i(h)\to0$. Al multiplicar, $f g(z_0+h)=f g(z_0)+\big(f'(z_0)g(z_0)+f(z_0)g'(z_0)\big)h+\rho(h)\,h$, con $\rho(h)\to0$ porque los demás términos contienen un factor $h$ o un $\varepsilon_i$. El cociente se obtiene de $1/g$, que sale de $\tfrac{1}{g(z_0+h)}-\tfrac1{g(z_0)}=-\tfrac{g(z_0+h)-g(z_0)}{g(z_0+h)g(z_0)}$ y la continuidad de $g$. La regla de la cadena se prueba igual con $w=f(z_0+h)-f(z_0)=\big(f'(z_0)+\varepsilon_1\big)h$ y $g(f(z_0)+w)=g(f(z_0))+g'(f(z_0))w+\varepsilon_2(w)w$. $\blacksquare$

∎

Hasta aquí es la derivada de siempre. La diferencia está en lo que significa por dentro.

**Proposición 2.6** (derivar en ℂ es que el diferencial multiplique por un complejo). Una aplicación $\mathbb R$-lineal $L:\mathbb C\to\mathbb C$ cumple $L(ih)=iL(h)$ si y solo si es $L(h)=a\,h$ con $a=L(1)$, y entonces, con $a=\alpha+i\beta$, su matriz en la base $\{1,i\}$ es

$$
\begin{pmatrix}\alpha&-\beta\\ \beta&\alpha\end{pmatrix}.\tag{2.3}
$$

Además, $f$ es derivable en $z_0$ con $f'(z_0)=a$ si y solo si $f$ es diferenciable en $z_0$ en el sentido real y su diferencial es la multiplicación por $a$.

**Demostración · [Proposición 2.6](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#vc02-lineal).** Si $L$ es $\mathbb R$-lineal y $L(i)=iL(1)=ia$, entonces $L(h_1+ih_2)=h_1L(1)+h_2L(i)=a(h_1+ih_2)$; el recíproco es claro. Las columnas de la matriz son $L(1)=a=(\alpha,\beta)$ y $L(i)=ia=(-\beta,\alpha)$. Para la segunda afirmación, la derivabilidad con $f'(z_0)=a$ es exactamente $f(z_0+h)=f(z_0)+ah+o(\lvert h\rvert)$, que es la diferenciabilidad real con diferencial $h\mapsto ah$ (la diferenciabilidad real se estudia en [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/temario.html)). $\blacksquare$

∎

Multiplicar por $a=\lvert a\rvert e^{i\arg a}$ es girar un ángulo $\arg a$ y estirar un factor $\lvert a\rvert$, sin deformar. Por eso, cerca de $z_0$ y con $f'(z_0)\ne0$, un círculo pequeño va casi a un círculo, y dos curvas que se cruzan van a dos curvas que se cruzan con el mismo ángulo (se demuestra en el [cap. 3](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html)). El determinante de la matriz [(2.3)](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#eq:vc02-matriz) es $\alpha^2+\beta^2=\lvert f'(z_0)\rvert^2$: es el factor por el que $f$ multiplica las áreas.

*Diagrama: **El diferencial es una rotación con cambio de escala.** Un círculo de radio $\rho$ alrededor de $z_0$, con una marca en $0°$ y otra en $90°$, va por $f(z_0+h)\approx f(z_0)+ah$ a un círculo de radio $\lvert a\rvert\rho$, girado $\arg a$. Abajo, las matrices: la de multiplicar por $a$ tiene dos números libres y la derivada real de una función cualquiera, cuatro; las ecuaciones de Cauchy-Riemann son lo que las iguala.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#02-diagrama-2))

> **Laboratorio interactivo: Elige una función y mira si un círculo pequeño se transforma en otro círculo: holomorfa sí, z̄ no**
>
> Arrastra el centro $z_0$ de un círculo de radio $\rho$ (con una marca naranja en $0°$ y una verde en $90°$) y mira su imagen. Con $z^2$, $e^z$ o $1/z$ la imagen es casi un círculo de radio $\lvert f'(z_0)\rvert\rho$, girado $\arg f'(z_0)$, y las marcas conservan el orden antihorario. Con $2x+iy$ (un estiramiento en un solo eje) la imagen es una elipse, de razón de ejes $2$. Con $\bar z$ la imagen es un círculo pero las marcas quedan en orden horario: es una reflexión, no una multiplicación por un complejo. Aumenta $\rho$ y mira cómo «cerca» deja de valer.
>
> Arrastra el centro z₀ del círculo en el panel izquierdo (también con el dedo) o usa los deslizadores. La imagen de la derecha está centrada en f(z₀); el círculo punteado tiene radio ρ para que compares tamaños.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#02-lab-2

**Observación 2.7**. La imagen de un círculo por $\bar z$ **sí** es un círculo; lo que falla es que invierte el sentido. Lo que distingue a una holomorfa no es mandar círculos a círculos sino que su diferencial **sea una multiplicación por un complejo**: una rotación con escala que conserva la orientación. La reflexión $\bar z$ tiene diferencial de determinante $-1$, y $2x+iy$ ni siquiera conserva la forma.

Para ver todo esto de un golpe sirve el coloreado de dominio (el color da el argumento de $f$ y los anillos de brillo, el módulo; la rueda de colores está en el [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html)).

*Diagrama: **Tres funciones, tres coloreados.** $z^2$ da dos vueltas completas de colores en sentido antihorario alrededor de $0$, un cero doble. $\bar z$ da una vuelta en sentido **horario**, que en $f$ holomorfa sería un polo, pero aquí el módulo tiende a $0$ (los anillos se achican hacia el centro) y $\bar z$ no es holomorfa en ningún punto: el sentido de giro, por sí solo, no decide. $e^z$ no tiene ceros ni polos y sus franjas se repiten cada $2\pi$ en la vertical.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#02-diagrama-3))

## Las ecuaciones de Cauchy-Riemann, necesarias y suficientes

Escribe $f=u+iv$ con $u=\operatorname{Re}f$ y $v=\operatorname{Im}f$ funciones reales de $(x,y)$. La derivabilidad compleja en $z_0=x_0+iy_0$ se puede dividir en dos condiciones sobre $u$ y $v$.

**Teorema 2.8** (ecuaciones de Cauchy-Riemann (condición necesaria)). Si $f=u+iv$ es derivable en $z_0=x_0+iy_0$, existen $u_x,u_y,v_x,v_y$ en $(x_0,y_0)$ y

$$
u_x=v_y,\qquad u_y=-v_x,\qquad f'(z_0)=u_x+i\,v_x=v_y-i\,u_y.\tag{2.4}
$$

La idea: el límite existe, así que da lo mismo acercarse por el eje real que por el imaginario; comparar los dos da las ecuaciones.

**Demostración · [Teorema 2.8](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#vc02-cr-nec).** Con $h=t$ real, $\dfrac{f(z_0+t)-f(z_0)}{t}=\dfrac{u(x_0+t,y_0)-u(x_0,y_0)}{t}+i\,\dfrac{v(x_0+t,y_0)-v(x_0,y_0)}{t}$. Como el límite complejo existe y vale $f'(z_0)$, también existen los límites de la parte real y de la parte imaginaria (que son $u_x$ y $v_x$) y $f'(z_0)=u_x+iv_x$. Con $h=it$ imaginario puro, $\dfrac{f(z_0+it)-f(z_0)}{it}=\dfrac1i\Big(\dfrac{u(x_0,y_0+t)-u(x_0,y_0)}t+i\dfrac{v(x_0,y_0+t)-v(x_0,y_0)}t\Big)\to\dfrac{u_y+iv_y}{i}=v_y-iu_y$. Los dos valores son $f'(z_0)$: $u_x+iv_x=v_y-iu_y$, y al igualar partes real e imaginaria, $u_x=v_y$ y $v_x=-u_y$. $\blacksquare$

∎

**Ejemplo 2.9** (la galería con Cauchy-Riemann). Con $z^2$: $u=x^2-y^2$, $v=2xy$, así que $u_x=2x=v_y$ y $u_y=-2y=-v_x$: se cumplen en todo el plano, y $f'=2x+2iy=2z$. Con $e^z=e^x\cos y+ie^x\operatorname{sen}y$: $u_x=e^x\cos y=v_y$ y $u_y=-e^x\operatorname{sen}y=-v_x$. Con $\bar z$: $u=x$, $v=-y$, $u_x=1\ne-1=v_y$ **en todos los puntos**. Con $\operatorname{Re}z$ ($u=x$, $v=0$): $u_x=1\ne0=v_y$.

Las ecuaciones son necesarias. No bastan por sí solas, pero con una hipótesis de regularidad sí.

**Teorema 2.10** (Cauchy-Riemann, condición suficiente). Si $u$ y $v$ tienen derivadas parciales **continuas** en un **entorno** (*neighborhood*) de $(x_0,y_0)$ y cumplen [(2.4)](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#eq:vc02-cr) en $(x_0,y_0)$, entonces $f=u+iv$ es derivable en $z_0$. Si lo hacen en todo un abierto $\Omega$, $f$ es holomorfa en $\Omega$.

**Demostración · [Teorema 2.10](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#vc02-cr-suf).** Las parciales continuas implican que $u$ y $v$ son diferenciables en sentido real (teorema de cálculo en varias variables): con $h=h_1+ih_2$, $u(x_0+h_1,y_0+h_2)=u+u_xh_1+u_yh_2+o(\lvert h\rvert)$, y lo mismo con $v$. Entonces

$$
f(z_0+h)-f(z_0)=(u_x+iv_x)h_1+(u_y+iv_y)h_2+o(\lvert h\rvert).
$$

Por [(2.4)](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#eq:vc02-cr), $u_y+iv_y=-v_x+iu_x=i(u_x+iv_x)$. Con $a=u_x+iv_x$ queda $f(z_0+h)-f(z_0)=a\,h_1+ia\,h_2+o(\lvert h\rvert)=a\,h+o(\lvert h\rvert)$, que es la derivabilidad con $f'(z_0)=a$. $\blacksquare$

∎

**Ejemplo 2.11** (|z|² es derivable en un solo punto). Con $u=x^2+y^2$ y $v=0$, $u_x=2x$ y $v_y=0$, $u_y=2y$ y $v_x=0$: las ecuaciones se cumplen exactamente cuando $x=y=0$. Como las parciales son continuas, $\lvert z\rvert^2$ es derivable en $z_0=0$ con $f'(0)=0$, y en ningún otro punto. **Derivable en un punto no es holomorfa**: la holomorfía pide un abierto entero, y $\lvert z\rvert^2$ no es holomorfa en ninguna parte.

**Observación 2.12** (las ecuaciones sin continuidad no bastan). Sea $f(x+iy)=\sqrt{\lvert xy\rvert}$ (real, $v=0$). En $(0,0)$: $u(x,0)=0=u(0,y)$, así que $u_x=u_y=0$ y las ecuaciones se cumplen ($v_x=v_y=0$). Pero con $h=t(1+i)$, $Q(h)=\dfrac{\lvert t\rvert}{t(1+i)}=\dfrac{1}{1+i}$ para $t>0$, mientras que con $h=t$ real, $Q(h)=0$: no hay límite. Las parciales de $u$ no son continuas en el origen, y de ahí el fallo. (El teorema de Looman-Menchoff pide menos que la continuidad de las parciales, pero no se usa en este curso.)

De las ecuaciones salen resultados de rigidez sin esfuerzo, el primer aviso de lo que el curso desarrolla.

**Proposición 2.13** (primera rigidez). Sea $f=u+iv$ holomorfa en una región $G$ (abierto conexo). Si $f'=0$, o si $\operatorname{Re}f$ es constante, o si $\lvert f\rvert$ es constante, entonces $f$ es constante.

**Demostración · [Proposición 2.13](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#vc02-rigidez).** Si $f'=u_x+iv_x=0$, por [(2.4)](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#eq:vc02-cr) las cuatro parciales son $0$, así que $u$ y $v$ son constantes sobre cada segmento contenido en $G$ y, como dos puntos de una región se unen por una poligonal ([cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html)), en todo $G$. Si $u$ es constante, $u_x=u_y=0$, y por Cauchy-Riemann $v_y=v_x=0$: de nuevo $f'=0$. Si $u^2+v^2=c$, al derivar, $uu_x+vv_x=0$ y $uu_y+vv_y=0$; con $v_x=-u_y$ y $v_y=u_x$ queda el sistema $uu_x-vu_y=0$, $vu_x+uu_y=0$ en las incógnitas $(u_x,u_y)$, de determinante $u^2+v^2=c$. Si $c=0$, $f=0$. Si $c\ne0$, $u_x=u_y=0$ y $u$ es constante, caso anterior. $\blacksquare$

∎

Otra consecuencia de las ecuaciones es geométrica. Si $f'(z_0)\ne0$, los vectores gradiente $\nabla u=(u_x,u_y)$ y $\nabla v=(v_x,v_y)$ son perpendiculares y del mismo largo.

**Proposición 2.14** (las curvas de nivel de u y de v son ortogonales). Si $f=u+iv$ es holomorfa y $f'(z_0)\ne0$, entonces $\nabla u\cdot\nabla v=0$ y $\lvert\nabla u\rvert=\lvert\nabla v\rvert=\lvert f'(z_0)\rvert$ en $z_0$. Como un gradiente no nulo es perpendicular a su curva de nivel, las curvas $u=\text{constante}$ y $v=\text{constante}$ que pasan por $z_0$ se cortan en ángulo recto.

**Demostración · [Proposición 2.14](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#vc02-ortogonal).** Por [(2.4)](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#eq:vc02-cr), $\nabla u\cdot\nabla v=u_xv_x+u_yv_y=u_x(-u_y)+u_yu_x=0$. Y $\lvert\nabla u\rvert^2=u_x^2+u_y^2=u_x^2+v_x^2=\lvert f'\rvert^2$, y $\lvert\nabla v\rvert^2=v_x^2+v_y^2=v_x^2+u_x^2=\lvert f'\rvert^2$. Si $f'(z_0)\ne0$, los gradientes no se anulan y apuntan en direcciones ortogonales, y las curvas de nivel son perpendiculares a ellos. $\blacksquare$

∎

*Diagrama: **Curvas de nivel de $z^2$.** Las hipérbolas $x^2-y^2=c$ (azul) y $2xy=c$ (verde) se cortan siempre en ángulo recto. En $P=1+i$, $\nabla u=(2,-2)$ y $\nabla v=(2,2)$ tienen producto escalar $0$ y largo $2\sqrt2=\lvert f'(P)\rvert$. En el origen, donde $f'=0$, las curvas de nivel $0$ de $u$ son las diagonales y las de $v$ los ejes, a $45°$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#02-diagrama-4))

> **Laboratorio interactivo: Dibuja las curvas de nivel de u y de v para una función holomorfa y mira que se cortan en ángulo recto**
>
> Elige la función (por defecto $z^2$) y arrastra el punto $P$. Las curvas azules son los niveles de $u$, las verdes los de $v$; las más gruesas son las que pasan por $P$ y las flechas son $\nabla u$ y $\nabla v$. La lectura da el ángulo entre los gradientes y sus largos: con $z^2$ en $P=1+i$ el ángulo es $90°$ y los dos largos son $2\sqrt2=2{,}828427=\lvert f'(P)\rvert$. Lleva $P$ al origen: ahí $f'=0$, los gradientes se anulan y el ángulo recto desaparece.
>
> Arrastra el punto P (también con el dedo) o usa los deslizadores. Las flechas son las direcciones de los gradientes de u y de v en P; las curvas gruesas son las dos que pasan por P.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#02-lab-3

Para decidir en la práctica si una función es holomorfa se sigue un procedimiento fijo.

*Diagrama: **¿Es $f$ holomorfa?** Escribe $f=u+iv$ y calcula las cuatro parciales. Si las ecuaciones no se cumplen en todo un abierto, $f$ no es holomorfa ahí ($\bar z$: nunca; $\lvert z\rvert^2$: solo en $0$). Si se cumplen, hay que saber si las parciales son continuas: si sí, $f$ es holomorfa y $f'=u_x+iv_x$; si no, se vuelve a la definición.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#02-diagrama-5))

*Diagrama: **Seis funciones frente a Cauchy-Riemann.** Para $z^2$, $e^z$ y $1/z$ las ecuaciones se cumplen siempre (con $z\ne0$ en el último caso). Para $\bar z$ y $\operatorname{Re}z$, nunca. Para $\lvert z\rvert^2$, solo en el origen.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#02-diagrama-6))

> **Laboratorio interactivo: Verificador de Cauchy-Riemann: escribe f y mira, paso a paso, separarse u y v, calcularse las cuatro parciales y comprobarse las ecuaciones**
>
> Elige una función de la galería o escribe la tuya (variables $z$, $x$, $y$; constantes $i$, $\pi$, $e$; funciones `exp`, `sin`, `cos`, `sinh`, `cosh`, `log`, `sqrt`, `conj`, `re`, `im`, `abs`; usa `*` entre letras). Mueve $z_0$. El laboratorio separa $u$ y $v$, calcula las cuatro parciales en $z_0$ (con su fórmula exacta para las de la galería), comprueba $u_x=v_y$ y $u_y=-v_x$ y revisa una cuadrícula de $7\times7$ puntos. Con $z^2$ en $z_0=1+i$ salen $u_x=2$, $u_y=-2$, $v_x=2$, $v_y=2$ y $f'=2+2i$. Prueba `abs(z)^2` (solo se cumple en el origen), `conj(z)`, `x^2-y^2+2*x*y*i` (es $z^2$ disfrazada) y `sqrt(z)` (falla sobre el corte, el semieje real negativo).
>
> Cada punto de la cuadrícula es un punto de prueba: verde donde se cumplen las ecuaciones de Cauchy-Riemann, naranja donde no. Las derivadas parciales de tu función se calculan con diferencias centrales; las de la galería llevan además su fórmula exacta.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#02-lab-4

## Las derivadas de Wirtinger: ∂/∂z y ∂/∂z̄

Las ecuaciones de Cauchy-Riemann son dos igualdades reales. Se pueden resumir en **una sola** ecuación compleja si se usan $z$ y $\bar z$ como si fueran variables independientes.

**Definición 2.15** (derivadas de Wirtinger). Para $f$ con parciales de primer orden, las **derivadas de Wirtinger** (*Wirtinger derivatives*) son

$$
\frac{\partial f}{\partial z}=\frac12\Big(\frac{\partial f}{\partial x}-i\,\frac{\partial f}{\partial y}\Big),\qquad
\frac{\partial f}{\partial\bar z}=\frac12\Big(\frac{\partial f}{\partial x}+i\,\frac{\partial f}{\partial y}\Big).\tag{2.5}
$$

Salen de un cambio de variables: como $x=\tfrac{z+\bar z}2$ e $y=\tfrac{z-\bar z}{2i}$, la regla de la cadena da $\partial_z=\tfrac{\partial x}{\partial z}\partial_x+\tfrac{\partial y}{\partial z}\partial_y=\tfrac12\partial_x+\tfrac1{2i}\partial_y$, que es la primera fórmula; la segunda es igual con $\bar z$.

*Diagrama: **De $(x,y)$ a $(z,\bar z)$.** La misma función se mira como $u(x,y)+iv(x,y)$ o como $f(z,\bar z)$; $\partial_z$ y $\partial_{\bar z}$ son las derivadas respecto de las nuevas variables. Se cumplen $\partial_zz=1$, $\partial_{\bar z}z=0$, $\partial_z\bar z=0$, $\partial_{\bar z}\bar z=1$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#02-diagrama-7))

**Proposición 2.16** (propiedades de las derivadas de Wirtinger). Sea $f=u+iv$ con parciales continuas. Entonces:

1. $df=\dfrac{\partial f}{\partial z}\,dz+\dfrac{\partial f}{\partial\bar z}\,d\bar z$.
2. $2\,\dfrac{\partial f}{\partial\bar z}=(u_x-v_y)+i(v_x+u_y)$; por tanto, $f$ cumple las ecuaciones de Cauchy-Riemann en un punto si y solo si $\dfrac{\partial f}{\partial\bar z}=0$ ahí, y entonces $f'=\dfrac{\partial f}{\partial z}$.
3. El **jacobiano** (*Jacobian*) real de $f$ es $\lvert\partial_zf\rvert^2-\lvert\partial_{\bar z}f\rvert^2$; si $f$ es holomorfa vale $\lvert f'\rvert^2$.

**Demostración · [Proposición 2.16](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#vc02-wirt-prop).** (1) $df=f_x\,dx+f_y\,dy$ con $dx=\tfrac12(dz+d\bar z)$ y $dy=\tfrac1{2i}(dz-d\bar z)$; al agrupar, el coeficiente de $dz$ es $\tfrac12(f_x-if_y)=\partial_zf$ y el de $d\bar z$ es $\tfrac12(f_x+if_y)=\partial_{\bar z}f$. (2) Con $f_x=u_x+iv_x$ y $f_y=u_y+iv_y$, $f_x+if_y=(u_x-v_y)+i(v_x+u_y)$, que se anula si y solo si $u_x=v_y$ y $v_x=-u_y$. Entonces, con [(2.4)](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#eq:vc02-cr), $f_y=u_y+iv_y=-v_x+iu_x=i f_x$, y $\partial_zf=\tfrac12(f_x-if_y)=\tfrac12(f_x+f_x)=f_x=u_x+iv_x=f'$. (3) $\partial_zf=\tfrac12\big((u_x+v_y)+i(v_x-u_y)\big)$ y $\partial_{\bar z}f=\tfrac12\big((u_x-v_y)+i(v_x+u_y)\big)$, de modo que $\lvert\partial_zf\rvert^2-\lvert\partial_{\bar z}f\rvert^2=\tfrac14\big[(u_x+v_y)^2-(u_x-v_y)^2+(v_x-u_y)^2-(v_x+u_y)^2\big]=u_xv_y-u_yv_x$, el determinante de la matriz de parciales. Si $\partial_{\bar z}f=0$, es $\lvert f'\rvert^2$. $\blacksquare$

∎

Con esto, la **holomorfía se lee de un vistazo**: una fórmula en $z$ y $\bar z$ es holomorfa donde no aparece $\bar z$.

**Ejemplo 2.17** (la galería con Wirtinger). $\partial_{\bar z}(z^2)=0$ y $\partial_z(z^2)=2z$. $\partial_{\bar z}\bar z=1\ne0$: no hay holomorfía en ningún punto. Con $\lvert z\rvert^2=z\bar z$: $\partial_{\bar z}(z\bar z)=z$, que se anula solo en $z=0$, el único punto donde $\lvert z\rvert^2$ es derivable, y $\partial_z(z\bar z)=\bar z$. Con $\operatorname{Re}z=\tfrac12(z+\bar z)$: $\partial_{\bar z}=\tfrac12\ne0$.

## Partes real e imaginaria armónicas y la conjugada armónica (las propiedades de las armónicas están en Ecuaciones en derivadas parciales)

Las ecuaciones de Cauchy-Riemann ligan $u$ con $v$ tan fuerte que cada una resuelve una ecuación en derivadas parciales por sí sola. Las propiedades de esas funciones (media, máximo, problema de Dirichlet) se estudian en [Ecuaciones en derivadas parciales](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/temario.html); aquí solo importa de dónde salen.

**Definición 2.18** (función armónica). Una función real $u$ de clase $C^2$ en un abierto $\Omega\subseteq\mathbb R^2$ es **armónica** (*harmonic*) si $\Delta u=u_{xx}+u_{yy}=0$. Dos armónicas $u,v$ son **conjugadas armónicas** (*harmonic conjugates*) si $u+iv$ es holomorfa.

**Teorema 2.19** (las partes real e imaginaria son armónicas). Si $f=u+iv$ es holomorfa en $\Omega$ y $u,v\in C^2$, entonces $u$ y $v$ son armónicas.

**Demostración · [Teorema 2.19](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#vc02-armonicas).** Por [(2.4)](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#eq:vc02-cr), $u_{xx}=(v_y)_x=v_{yx}$ y $u_{yy}=(-v_x)_y=-v_{xy}$. Con $v\in C^2$ las parciales mixtas coinciden (Schwarz), así que $u_{xx}+u_{yy}=v_{yx}-v_{xy}=0$. Para $v$: $v_{xx}=(-u_y)_x=-u_{yx}$ y $v_{yy}=(u_x)_y=u_{xy}$, con suma $0$. $\blacksquare$

∎

**Observación 2.20** (la hipótesis C² no sobra, pero se cumple siempre). El teorema pide $u,v\in C^2$ y aquí no se ha probado. No hace falta suponerlo: el [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) demuestra que **toda** función holomorfa tiene derivadas de todos los órdenes (la fórmula integral de Cauchy), así que $u$ y $v$ son $C^\infty$ y armónicas sin hipótesis extra. Hasta entonces el enunciado lleva $C^2$ explícito.

La pregunta inversa es útil: dada $u$ armónica, ¿hay una holomorfa que la tenga por parte real?

**Teorema 2.21** (existencia y unicidad de la conjugada armónica en un disco). Sea $u$ armónica en un disco $D=D(a,r)$. Existe $v$ armónica en $D$ tal que $u+iv$ es holomorfa en $D$, y es única salvo una constante aditiva.

La idea: las ecuaciones de Cauchy-Riemann dicen cuánto vale el gradiente de $v$ ($v_x=-u_y$ y $v_y=u_x$); se integra ese gradiente por un camino del centro al punto, primero horizontal y luego vertical.

**Demostración · [Teorema 2.21](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#vc02-conjugada).** Sea $a=x_0+iy_0$. Para $(x,y)\in D$ los segmentos de $(x_0,y_0)$ a $(x,y_0)$ y de $(x,y_0)$ a $(x,y)$ quedan en $D$, porque cada punto del recorrido está a una distancia del centro no mayor que la de $(x,y)$. Define

$$
v(x,y)=\int_{y_0}^{y}u_x(x,t)\,dt-\int_{x_0}^{x}u_y(s,y_0)\,ds .\tag{2.6}
$$

Derivando en $y$: $v_y=u_x(x,y)$. Derivando en $x$ (bajo la integral, lo que se permite porque $u_x\in C^1$): $v_x=\int_{y_0}^yu_{xx}(x,t)\,dt-u_y(x,y_0)$. Como $u$ es armónica, $u_{xx}=-u_{yy}$ y $\int_{y_0}^yu_{xx}\,dt=-\big(u_y(x,y)-u_y(x,y_0)\big)$, de donde $v_x=-u_y(x,y)$. Las parciales de $v$ son continuas ($u_x,u_y$ lo son), $v$ cumple Cauchy-Riemann con $u$, y por [Teorema 2.10](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#vc02-cr-suf) $u+iv$ es holomorfa. Además $v\in C^2$, porque sus parciales $-u_y$ y $u_x$ son $C^1$, y $\Delta v=-u_{yx}+u_{xy}=0$. Unicidad: si $v_1$ y $v_2$ son conjugadas, $w=v_1-v_2$ cumple $w_x=-u_y+u_y=0$ y $w_y=u_x-u_x=0$ en el disco, que es conexo, así que $w$ es constante. $\blacksquare$

∎

*Diagrama: **Cómo se construye $v$.** Del centro $(x_0,y_0)$ a $(x,y)$ por dos tramos, uno horizontal y otro vertical, dentro del disco. La fórmula de la demostración integra $u_x$ en el tramo vertical y $u_y$ en el horizontal. A la derecha, las dos comprobaciones $v_y=u_x$ y $v_x=-u_y$, y el ejemplo $u=x^2-y^2$, que da $v=2xy$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#02-diagrama-8))

**Ejemplo 2.22** (tres conjugadas de la galería). Con $u=x^2-y^2$ ($u_{xx}+u_{yy}=2-2=0$): $v=2xy+C$, y $u+iv=z^2$. Con $u=e^x\cos y$: $v=e^x\operatorname{sen}y$, y $u+iv=e^z$. Con $u=x^3-3xy^2$: $v=3x^2y-y^3$, y $u+iv=z^3$.

**Ejemplo 2.23** (sin disco, la conjugada puede no existir). $u=\ln\lvert z\rvert=\tfrac12\ln(x^2+y^2)$ es armónica en $\mathbb C\setminus\{0\}$ ($u_{xx}+u_{yy}=0$ por cálculo directo), y su conjugada «obvia» sería $\arg z$, que no es una función de un valor en todo el plano perforado: al dar una vuelta alrededor del origen sube $2\pi$. En cualquier disco que no contenga a $0$ sí existe (el teorema anterior); en $\mathbb C\setminus\{0\}$ no. El [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html) explica por qué, y el [cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html) da el criterio general (dominios **simplemente conexos**, *simply connected*).

> **En la práctica.** **Las armónicas conjugadas hacen el trabajo de la física.** En electrostática plana, la parte real del *potencial complejo* $\Phi=\varphi+i\psi$ es el potencial eléctrico y la imaginaria, la función de flujo: las curvas $\varphi=c$ son equipotenciales y las $\psi=c$, líneas de campo, y las dos familias son ortogonales por la proposición de arriba (el [cap. 3](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html) lo usa para llevar un problema difícil a uno simple). En los flujos planos de un fluido ideal es lo mismo con el potencial de velocidades y la función de corriente. En programación, SymPy separa $u$ y $v$ con `sympy.re` y `sympy.im`; las bibliotecas de diferenciación automática usan precisamente las derivadas de Wirtinger: **PyTorch** (*biblioteca de aprendizaje automático*) las documenta en su capítulo de autograd con números complejos, y **JAX** (*biblioteca de Python de diferenciación automática*) pide `holomorphic=True` en `jax.grad` cuando la función es holomorfa (y entonces $\partial_{\bar z}f=0$). Y en Lean con mathlib, «derivable en ℂ» se escribe `DifferentiableAt ℂ f z`.

### Práctica (en la terminal): Cauchy-Riemann y la conjugada armónica con SymPy

Vas a pedirle a SymPy que separe $f=u+iv$, calcule las cuatro parciales, compruebe las ecuaciones de Cauchy-Riemann para $e^z$, $z^2$, $\bar z$ y $\lvert z\rvert^2$, y construya la conjugada armónica de $u=x^2-y^2$ con la fórmula [(2.6)](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#eq:vc02-conj-arm). Trabaja en la carpeta `compleja` del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), con el entorno activado:

```
# Windows
cd $HOME\compleja
.venv\Scripts\activate

# macOS y Linux
cd ~/compleja
source .venv/bin/activate
```

1. Guarda este programa como `cauchy_riemann.py` y ejecútalo con `python cauchy_riemann.py`.

```
"""Cauchy-Riemann con SymPy: separa f = u + iv, calcula las cuatro parciales, comprueba las ecuaciones
y construye la conjugada armónica de u = x² − y².

Uso: python cauchy_riemann.py
"""
import sympy as sp

x, y, s, t = sp.symbols("x y s t", real=True)
z = x + sp.I * y

def revisar(nombre, f):
    """Separa f en u + iv y evalúa u_x − v_y y u_y + v_x."""
    u = sp.simplify(sp.re(f))
    v = sp.simplify(sp.im(f))
    ux, uy, vx, vy = sp.diff(u, x), sp.diff(u, y), sp.diff(v, x), sp.diff(v, y)
    e1 = sp.simplify(ux - vy)
    e2 = sp.simplify(uy + vx)
    print(f"f = {nombre}")
    print(f"  u = {u}      v = {v}")
    print(f"  u_x = {ux}   u_y = {uy}   v_x = {vx}   v_y = {vy}")
    print(f"  u_x - v_y = {e1}      u_y + v_x = {e2}")
    if e1 == 0 and e2 == 0:
        print("  Cauchy-Riemann se cumplen en todo el plano")
    else:
        sol = sp.solve([e1, e2], [x, y], dict=True)
        print(f"  Cauchy-Riemann se cumplen solo en: {sol if sol else 'ningún punto'}")
    print()

revisar("z**2", z**2)
revisar("exp(z)", sp.exp(z))
revisar("conjugate(z)", sp.conjugate(z))
revisar("|z|**2", z * sp.conjugate(z))

# Conjugada armónica de u = x² − y², con (x0, y0) = (0, 0):
# v(x, y) = integral de u_x(x, t) dt de 0 a y  −  integral de u_y(s, 0) ds de 0 a x
u = x**2 - y**2
laplaciano = sp.diff(u, x, 2) + sp.diff(u, y, 2)
print("Laplaciano de u:", laplaciano)
v = sp.integrate(sp.diff(u, x).subs(y, t), (t, 0, y)) - sp.integrate(sp.diff(u, y).subs({x: s, y: 0}), (s, 0, x))
print("v =", v, " (la constante queda libre: v + C)")
print("u + i v =", sp.expand(u + sp.I * v), "  y z² =", sp.expand(z**2))
print("v_y = u_x ?", sp.simplify(sp.diff(v, y) - sp.diff(u, x)) == 0,
      "  v_x = -u_y ?", sp.simplify(sp.diff(v, x) + sp.diff(u, y)) == 0)
```

2. En esta máquina, la salida fue:

```
f = z**2
  u = x**2 - y**2      v = 2*x*y
  u_x = 2*x   u_y = -2*y   v_x = 2*y   v_y = 2*x
  u_x - v_y = 0      u_y + v_x = 0
  Cauchy-Riemann se cumplen en todo el plano

f = exp(z)
  u = exp(x)*cos(y)      v = exp(x)*sin(y)
  u_x = exp(x)*cos(y)   u_y = -exp(x)*sin(y)   v_x = exp(x)*sin(y)   v_y = exp(x)*cos(y)
  u_x - v_y = 0      u_y + v_x = 0
  Cauchy-Riemann se cumplen en todo el plano

f = conjugate(z)
  u = x      v = -y
  u_x = 1   u_y = 0   v_x = 0   v_y = -1
  u_x - v_y = 2      u_y + v_x = 0
  Cauchy-Riemann se cumplen solo en: ningún punto

f = |z|**2
  u = x**2 + y**2      v = 0
  u_x = 2*x   u_y = 2*y   v_x = 0   v_y = 0
  u_x - v_y = 2*x      u_y + v_x = 2*y
  Cauchy-Riemann se cumplen solo en: [{x: 0, y: 0}]

Laplaciano de u: 0
v = 2*x*y  (la constante queda libre: v + C)
u + i v = x**2 + 2*I*x*y - y**2   y z² = x**2 + 2*I*x*y - y**2
v_y = u_x ? True   v_x = -u_y ? True
```

3. Cambia `z**2` por `z**3` en la primera llamada y define `u = x**3 - 3*x*y**2` en la parte de la conjugada; vuelve a ejecutarlo y compara con $v=3x^2y-y^3$.

**Qué observar:** para $\bar z$ la diferencia $u_x-v_y$ vale $2$ en todos los puntos, así que las ecuaciones no se cumplen **en ninguna parte**; para $\lvert z\rvert^2$ valen $2x$ y $2y$ y solo se anulan en $(0,0)$, el único punto donde es derivable. La fórmula da $v=2xy$, con $v(0,0)=0$ porque parte de $(x_0,y_0)=(0,0)$; cualquier $v+C$ serviría igual, de modo que $v$ queda determinada salvo una constante, y $u+iv$ es exactamente $z^2$.

## Polinomios y funciones racionales: ceros y polos

Los ejemplos más usados de holomorfas son los polinomios y sus cocientes.

**Definición 2.24** (polinomio, cero de orden m). Un **polinomio** (*polynomial*) es $p(z)=c_nz^n+\dots+c_1z+c_0$ con $c_k\in\mathbb C$ y $c_n\ne0$; $n$ es su **grado**. Un número $a$ es un **cero** (*zero*) de **orden** $m\ge1$ si $p(z)=(z-a)^mq(z)$ con $q$ polinomio y $q(a)\ne0$.

**Proposición 2.25** (factorización). Si $p(a)=0$, entonces $p(z)=(z-a)q(z)$ con $q$ polinomio de grado $n-1$. Por tanto, un polinomio de grado $n$ tiene, contando orden, como máximo $n$ ceros, y todo polinomio es entero.

**Demostración · [Proposición 2.25](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#vc02-factor).** $p(z)=p(z)-p(a)=\sum_k c_k(z^k-a^k)$ y $z^k-a^k=(z-a)(z^{k-1}+az^{k-2}+\dots+a^{k-1})$, así que $z-a$ divide a $p(z)$. Al repetir con $q$, cada cero quita un grado, así que no puede haber más de $n$. Un polinomio es suma y producto de $z$ y constantes, y entero por [Proposición 2.5](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#vc02-reglas). $\blacksquare$

∎

Que todo polinomio **tenga** ceros es el teorema fundamental del álgebra, que se prueba en el [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) con el teorema de Liouville: un polinomio de grado $n$ se factoriza como $c\prod(z-a_k)$ con $n$ factores lineales. Aquí se usa ese hecho para los cálculos.

**Definición 2.26** (función racional y polo de orden m). Una **función racional** (*rational function*) es $R=P/Q$ con $P,Q$ polinomios sin ceros comunes (se simplifica antes) y $Q\ne0$. Sus **ceros** son los de $P$ y sus **polos** (*poles*) son los de $Q$, con el mismo orden. Un polo de orden $m$ en $a$ es un punto donde $R(z)=g(z)/(z-a)^m$ con $g$ holomorfa en $a$ y $g(a)\ne0$; entonces $\lvert R(z)\rvert\to\infty$ cuando $z\to a$.

$R$ es holomorfa en $\mathbb C$ menos los polos (cociente de enteras, [Proposición 2.5](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#vc02-reglas)) y su derivada es otra racional. La pregunta es cómo se ven los ceros y los polos en el coloreado de dominio.

**Proposición 2.27** (cuántas vueltas dan los colores). Si $f$ es holomorfa cerca de $a$ y $f(z)=(z-a)^ng(z)$ con $g(a)\ne0$ ($n\ge1$ cero de orden $n$; con $n\le-1$, un polo de orden $\lvert n\rvert$), el argumento de $f$ sobre una circunferencia $\lvert z-a\rvert=\rho$ pequeña, recorrida en sentido antihorario, aumenta $2\pi n$: los colores dan $n$ vueltas antihorarias alrededor de un cero de orden $n$ y $\lvert n\rvert$ vueltas **horarias** alrededor de un polo.

Es el caso particular de la [proposición de lectura del cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#vc01-lectura) con $g$ holomorfa, que es en particular continua, así que su demostración vale tal cual.

**Teorema 2.28** (ceros y polos de una racional). Sea $R=P/Q$ racional de **grado** $d=\max(\deg P,\deg Q)$, con $P,Q$ sin ceros comunes. Entonces, contando orden y contando también el punto del infinito de la esfera de Riemann, $R$ tiene exactamente $d$ ceros y $d$ polos.

**Demostración · [Teorema 2.28](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#vc02-grado).** Sean $p=\deg P$ y $q=\deg Q$. En ℂ, $R$ tiene $p$ ceros y $q$ polos, por el teorema fundamental del álgebra. En el infinito, $R(1/w)=\dfrac{c_pw^{-p}(1+O(w))}{d_qw^{-q}(1+O(w))}=\dfrac{c_p}{d_q}w^{q-p}(1+O(w))$: si $p>q$, un polo de orden $p-q$; si $p<q$, un cero de orden $q-p$; si $p=q$, ni cero ni polo (el valor es $c_p/d_q\ne0$). Total de ceros: $p+\max(0,q-p)=\max(p,q)$, y de polos: $q+\max(0,p-q)=\max(p,q)$. $\blacksquare$

∎

**Ejemplo 2.29** ((z² + 1)/(z(z − 2))). Es el ejemplo de este capítulo: ceros simples en $\pm i$ (los de $z^2+1$) y polos simples en $0$ y $2$; $p=q=2$, así que el grado es $2$, hay $2$ ceros y $2$ polos y en el infinito no pasa nada ($R(z)\to1$). Además, $R(1)=\dfrac{2}{1\cdot(-1)}=-2$. Otra más, $\dfrac1{1+z^2}$: polos en $\pm i$, y un cero doble en el infinito ($p=0$, $q=2$).

*Diagrama: **Una racional vista con color.** El coloreado de $(z^2+1)/(z(z-2))$: alrededor de los ceros $\pm i$ los colores giran en sentido antihorario; alrededor de los polos $0$ y $2$, en sentido horario; lejos del origen domina un solo color, el de $f\to1$ (rojo, $\arg=0$, módulo $1$). A la derecha, el recuento: $2$ ceros, $2$ polos, grado $2$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#02-diagrama-9))

> **Laboratorio interactivo: Arrastra ceros y polos de una función racional y mira cambiar el coloreado de dominio y el relieve de |f|**
>
> Los círculos son ceros y las cruces son polos; arrástralos en el coloreado (también con el dedo) o muévelos con el selector y los deslizadores, y agrega o quita hasta cuatro de cada uno. El relieve de la derecha es la superficie de altura $\ln(1+\lvert f\rvert)$ (con tope), pintada con el mismo coloreado: los ceros son valles y los polos, cumbres. Arranca en la galería $(z^2+1)/(z(z-2))$, con $f(1)=-2$. La lectura da el recuento de ceros y polos y el comportamiento en el infinito: con tantos ceros como polos, $f\to1$; con más ceros que polos, un polo en $\infty$. Acerca un cero a un polo y mira cómo se compensan.
>
> Círculos = ceros, cruces = polos. Alrededor de un cero los colores dan una vuelta en sentido antihorario (rojo → amarillo → verde); alrededor de un polo, en sentido horario. En el relieve, los ceros son valles y los polos, cumbres.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#02-lab-5

## Descomposición en fracciones simples

Toda racional se descompone en piezas que se entienden una por una. Esas piezas, $A/(z-a)^k$, reaparecerán como las **partes principales** (*principal parts*) de las series de Laurent ([cap. 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html)) y el coeficiente de $1/(z-a)$ será el **residuo** (*residue*) ([cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html)).

**Teorema 2.30** (fracciones simples). Sea $R=P/Q$ racional con $Q=c\prod_{k=1}^r(z-a_k)^{m_k}$ ($a_k$ distintos). Existen un polinomio $S$ (nulo si $\deg P<\deg Q$) y constantes únicas $A_{k,j}$ tales que

$$
R(z)=S(z)+\sum_{k=1}^r\sum_{j=1}^{m_k}\frac{A_{k,j}}{(z-a_k)^j}.\tag{2.7}
$$

Si $a_k$ es un polo simple, $A_{k,1}=P(a_k)/Q'(a_k)$. En general, con $g_k(z)=(z-a_k)^{m_k}R(z)$, $A_{k,m_k-i}=\dfrac{g_k^{(i)}(a_k)}{i!}$.

La idea: restar de $R$ el término de mayor orden en un polo deja una racional con un polo menos; se repite.

**Demostración · [Teorema 2.30](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#vc02-fracciones).** *Existencia.* La división de polinomios da $P=SQ+P_1$ con $\deg P_1<\deg Q$, así que $R=S+P_1/Q$. Sea ahora $\deg P<\deg Q$ y se razona por inducción sobre $\deg Q$. Sea $a=a_1$ de orden $m$, $Q=(z-a)^mQ_1$ con $Q_1(a)\ne0$, y $A=P(a)/Q_1(a)$. Entonces

$$
\frac{P}{Q}-\frac{A}{(z-a)^m}=\frac{P-AQ_1}{(z-a)^mQ_1}
$$

y el numerador se anula en $a$ (por la elección de $A$), así que es $(z-a)P_2$ por la [Proposición 2.25](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#vc02-factor); se simplifica un factor $z-a$ y queda una racional propia con denominador de grado menor. Por hipótesis de inducción se descompone, y [(2.7)](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#eq:vc02-fracc) se completa. *Unicidad.* Si hubiera dos descomposiciones, la diferencia sería $T(z)+\sum B_{k,j}/(z-a_k)^j=0$ con $T$ polinomio. Si algún $B_{k,j}\ne0$, sea $m$ el mayor $j$ con $B_{k,j}\ne0$ en un cierto $a_k$; al multiplicar por $(z-a_k)^m$ y hacer $z\to a_k$ todos los términos tienden a $0$ salvo $B_{k,m}$, y queda $B_{k,m}=0$, absurdo. Entonces todos los $B$ son cero y $T=0$. *Fórmulas.* Para un polo simple, $g_k(z)=(z-a_k)R(z)=P(z)/\tilde Q(z)$ con $\tilde Q(z)=Q(z)/(z-a_k)$ y $\tilde Q(a_k)=Q'(a_k)$. En general, $g_k(z)=A_{k,m_k}+A_{k,m_k-1}(z-a_k)+\cdots$ más un resto $(z-a_k)^{m_k}h(z)$ con $h$ racional sin polo en $a_k$ (aquí caben $S$ y las piezas de los otros polos). Al derivar $i<m_k$ veces y evaluar en $a_k$, el resto aporta $0$ por la regla del producto, y queda $g_k^{(i)}(a_k)=i!\,A_{k,m_k-i}$. $\blacksquare$

∎

**Ejemplo 2.31** (dos descomposiciones). Con $R=\dfrac{z^2+1}{z(z-2)}$: $\deg P=\deg Q$, así que $z^2+1=1\cdot(z^2-2z)+(2z+1)$ y $S=1$. Los polos son simples: $A_{1}=\dfrac{2\cdot0+1}{0-2}=-\dfrac12$ en $0$ y $A_2=\dfrac{2\cdot2+1}{2}=\dfrac52$ en $2$:

$$
\frac{z^2+1}{z(z-2)}=1-\frac{1/2}{z}+\frac{5/2}{z-2}.\tag{2.8}
$$

Comprobación en $z=1$: $1-\tfrac12-\tfrac52=-2$, igual a $R(1)$. Con $\dfrac1{1+z^2}$, de polos simples $\pm i$ y $Q'=2z$: $A=\dfrac1{2i}$ en $i$ y $\dfrac1{-2i}$ en $-i$, es decir $\dfrac1{1+z^2}=\dfrac1{2i}\Big(\dfrac1{z-i}-\dfrac1{z+i}\Big)$.

*Diagrama: **Cómo se descompone una racional.** Factorizar $Q$; dividir si el grado de $P$ no es menor; escribir un bloque $A_1/(z-a)+\dots+A_m/(z-a)^m$ por cada polo de orden $m$; calcular los coeficientes (con $P(a)/Q'(a)$ en polos simples); comprobar en un punto. A la derecha, el ejemplo $(z^2+1)/(z(z-2))=1-\tfrac12/z+\tfrac52/(z-2)$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#02-diagrama-10))

> **En la práctica.** **Racionales y fracciones simples están en todo cálculo con sistemas.** SymPy descompone con `apart` y reconstruye con `together`; las funciones de transferencia de un filtro o de un sistema de control son racionales, y sus ceros y polos (con `scipy.signal.tf2zpk`) dicen si es estable: se analizan en los [caps. 11](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html) y [13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html). Las fracciones simples son también el primer paso para invertir la transformada de Laplace.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Verifica las ecuaciones de Cauchy-Riemann para $f(z)=z^3$ y calcula $f'$ con la fórmula $u_x+iv_x$.

**Pista.** Desarrolla $(x+iy)^3$ y separa partes real e imaginaria.

**Solución.** $z^3=x^3-3xy^2+i(3x^2y-y^3)$: $u_x=3x^2-3y^2=v_y$ y $u_y=-6xy=-v_x$. Entonces $f'=u_x+iv_x=3x^2-3y^2+6ixy=3(x+iy)^2=3z^2$.

**Ejercicio 2.2** ★☆☆. ¿En qué puntos es derivable $f(x+iy)=x^2+iy^2$? ¿Es holomorfa en algún abierto?

**Pista.** Cauchy-Riemann con $u=x^2$ y $v=y^2$. Las parciales son continuas.

**Solución.** $u_x=2x$, $v_y=2y$, $u_y=0=-v_x$. Las ecuaciones se cumplen exactamente en la recta $y=x$; como las parciales son continuas, $f$ es derivable en los puntos de esa recta, con $f'=2x$. Pero una recta no contiene ningún abierto: $f$ no es holomorfa en ninguna parte.

**Ejercicio 2.3** ★☆☆. Para $R(z)=\dfrac{(z-1)^2}{z^3(z+2)}$ da los ceros y polos con su orden, el comportamiento en el infinito y el grado.

**Pista.** Compara los grados de numerador y denominador.

**Solución.** Cero de orden $2$ en $1$; polos de orden $3$ en $0$ y de orden $1$ en $-2$. $\deg P=2$ y $\deg Q=4$, así que el grado es $4$ y hay un cero de orden $2$ en $\infty$. Ceros: $2+2=4$; polos: $3+1=4$.

**Ejercicio 2.4** ★★☆. Comprueba que $u=xy$ es armónica en ℂ, halla su conjugada con la fórmula [(2.6)](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#eq:vc02-conj-arm) (con $(x_0,y_0)=(0,0)$) e identifica $f=u+iv$.

**Pista.** $u_x=y$, $u_y=x$. Evalúa $\int_0^y u_x(x,t)\,dt$ y $\int_0^x u_y(s,0)\,ds$.

**Solución.** $\Delta u=0$. $u_x(x,t)=t$, así que $\int_0^yt\,dt=y^2/2$, y $u_y(s,0)=s$, con $\int_0^xs\,ds=x^2/2$. Entonces $v=\tfrac12(y^2-x^2)$ y $f=xy+\tfrac i2(y^2-x^2)=-\tfrac i2(x^2-y^2+2ixy)=-\tfrac i2z^2$.

**Ejercicio 2.5** ★★☆. Demuestra que no existe ninguna función holomorfa con parte real $u(x,y)=x^2+y^2$.

**Pista.** Si existiera, $u$ sería armónica.

**Solución.** Por el [Teorema 2.19](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#vc02-armonicas) (con el [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) que da $C^2$), $\Delta u=0$. Pero $\Delta(x^2+y^2)=2+2=4\ne0$. Por eso $x^2+y^2$ no es la parte real de ninguna holomorfa.

**Ejercicio 2.6** ★★☆. Con $z=re^{i\theta}$, demuestra que las ecuaciones de Cauchy-Riemann en polares son $u_r=\tfrac1rv_\theta$ y $v_r=-\tfrac1ru_\theta$, y úsalas para comprobar que $\ln r+i\theta$ cumple Cauchy-Riemann para $r>0$.

**Pista.** Regla de la cadena con $x=r\cos\theta$, $y=r\operatorname{sen}\theta$: $u_r=u_x\cos\theta+u_y\operatorname{sen}\theta$ y $u_\theta=-ru_x\operatorname{sen}\theta+ru_y\cos\theta$.

**Solución.** Con la regla de la cadena, $u_r=u_x\cos\theta+u_y\operatorname{sen}\theta$ y $v_\theta=-rv_x\operatorname{sen}\theta+rv_y\cos\theta$. Si $u_x=v_y$ y $u_y=-v_x$, $\tfrac1rv_\theta=v_x(-\operatorname{sen}\theta)+v_y\cos\theta=u_y(\operatorname{sen}\theta)+u_x\cos\theta=u_r$. La segunda se prueba igual. Con $u=\ln r$ y $v=\theta$: $u_r=1/r=\tfrac1rv_\theta$ y $v_r=0=-\tfrac1ru_\theta$.

**Ejercicio 2.7** ★★☆. Para $f=z^2\bar z+3z$ calcula $\partial_zf$, $\partial_{\bar z}f$ y el jacobiano real en $z=1$.

**Pista.** Trata $z$ y $\bar z$ como variables independientes: $\partial_z(z^2\bar z)=2z\bar z$.

**Solución.** $\partial_zf=2z\bar z+3$ y $\partial_{\bar z}f=z^2$. En $z=1$: $\partial_zf=5$, $\partial_{\bar z}f=1$ y el jacobiano es $\lvert5\rvert^2-\lvert1\rvert^2=24$. (Comprobación con $u=(x^2+y^2+3)x$ y $v=(x^2+y^2+3)y$: en $(1,0)$, $u_x=6$, $v_y=4$ y $u_y=v_x=0$, jacobiano $24$.)

**Ejercicio 2.8** ★★☆. Descompón en fracciones simples $\dfrac1{z^2(z-1)}$ y comprueba el resultado en $z=2$.

**Pista.** Hay un polo doble en $0$ y uno simple en $1$: $\dfrac A{z^2}+\dfrac Bz+\dfrac C{z-1}$. Usa $g(z)=z^2R(z)=1/(z-1)$ y su derivada en $0$.

**Solución.** $C=1/z^2|_{z=1}=1$. Con $g=1/(z-1)$: $A=g(0)=-1$ y $B=g'(0)=-1/(z-1)^2|_{0}=-1$. Entonces $\dfrac1{z^2(z-1)}=-\dfrac1{z^2}-\dfrac1z+\dfrac1{z-1}$. En $z=2$: $-\tfrac14-\tfrac12+1=\tfrac14=\dfrac1{4\cdot1}$.

**Ejercicio 2.9** ★★★. Demuestra que si $f$ y $\bar f$ son holomorfas en una región $G$, entonces $f$ es constante.

**Pista.** Escribe Cauchy-Riemann para $f=u+iv$ y para $\bar f=u-iv$ y suma las igualdades.

**Solución.** Cauchy-Riemann para $f$: $u_x=v_y$, $u_y=-v_x$. Para $\bar f=u+i(-v)$: $u_x=-v_y$, $u_y=v_x$. Sumando las primeras de cada par, $2u_x=0$ y $v_y=0$; sumando las segundas, $u_y=0$ y $v_x=0$. Las cuatro parciales se anulan, así que $f'=0$ y $f$ es constante por la [Proposición 2.13](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#vc02-rigidez).

**Ejercicio 2.10** ★★★. Sea $f=u+iv$ holomorfa con $u,v\in C^2$. Demuestra que $\Delta\lvert f\rvert^2=4\lvert f'\rvert^2$ y deduce que $\lvert f\rvert^2$ no es armónica salvo que $f$ sea constante.

**Pista.** $\Delta(u^2)=2u\Delta u+2\lvert\nabla u\rvert^2$ y lo mismo para $v$. Usa [Proposición 2.14](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#vc02-ortogonal) y [Teorema 2.19](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html#vc02-armonicas).

**Solución.** $\Delta(u^2+v^2)=2u\Delta u+2v\Delta v+2\lvert\nabla u\rvert^2+2\lvert\nabla v\rvert^2$. Como $u,v$ son armónicas, los dos primeros términos son $0$, y $\lvert\nabla u\rvert^2=\lvert\nabla v\rvert^2=\lvert f'\rvert^2$; queda $4\lvert f'\rvert^2$. Si $\lvert f\rvert^2$ fuera armónica, $f'=0$ en todo punto y $f$ sería constante en una región.

## Con la IA

### Prompt para la IA: Ponme a prueba con Cauchy-Riemann

```
Dame una función de $x$ e $y$ (una que mezcle $z$, $\bar z$, $\lvert z\rvert$ o $\operatorname{Re}z$) y yo decidiré si es holomorfa, con las cuatro parciales y las dos ecuaciones. Si me equivoco, dime en qué paso, sin darme la respuesta, y después pídeme dónde es derivable, aunque no sea holomorfa.
```

### Prompt para la IA: Revisa mi construcción de la conjugada armónica

```
Te voy a pasar una $u$ armónica en un disco y mi $v$ calculada con integrales. Comprueba que $\Delta u=0$, que $v_y=u_x$ y $v_x=-u_y$, y que mi camino de integración queda dentro del disco. Señala el primer error y no escribas la solución completa.
```

## La idea clave

Derivar en ℂ pide que el cociente incremental tenga el mismo límite por infinitas direcciones, y eso equivale a que el diferencial sea la multiplicación por un número complejo: de cerca, la función gira y estira, sin deformar. En coordenadas son las ecuaciones de Cauchy-Riemann $u_x=v_y$ y $u_y=-v_x$ (con parciales continuas bastan); en el cálculo de Wirtinger, $\partial f/\partial\bar z=0$. De ellas salen las armónicas, las curvas de nivel ortogonales y el primer resultado de rigidez. **Derivable en ℂ significa que, de cerca, la función es una rotación con cambio de escala.**

## Pruébate

### Pruébate

- **¿Por qué $\bar z$ no es derivable en ningún punto?**
  Respuesta: Porque el cociente incremental vale $\bar h/h=e^{-2i\varphi}$ en la dirección $e^{i\varphi}$: es $1$ por el eje real y $-1$ por el imaginario, así que no hay límite.
- **¿Qué dicen las ecuaciones de Cauchy-Riemann y cuándo bastan?**
  Respuesta: Que $u_x=v_y$ y $u_y=-v_x$; son necesarias siempre y suficientes si $u$ y $v$ tienen parciales continuas.
- **¿Es holomorfa una función derivable en un solo punto?**
  Respuesta: No: la holomorfía pide derivabilidad en todo un abierto. Por ejemplo, $\lvert z\rvert^2$ es derivable en $0$ y en ningún otro punto.
- **¿Qué significa $\partial f/\partial\bar z=0$?**
  Respuesta: Que $f$ cumple Cauchy-Riemann: es lo mismo que decir que la fórmula de $f$ no depende de $\bar z$.
- **¿Por qué $u$ y $v$ son armónicas y cuándo existe la conjugada?**
  Respuesta: Por Cauchy-Riemann y la igualdad de las parciales mixtas se cumple $\Delta u=\Delta v=0$; la conjugada de una armónica existe en un disco (y falla en el plano perforado con $\ln\lvert z\rvert$).
- **¿Cuántos ceros y polos tiene una racional de grado $d$?**
  Respuesta: $d$ ceros y $d$ polos, contados con orden y con el infinito de la esfera de Riemann.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hipótesis exacta del teorema de Looman-Menchoff reemplaza a la continuidad de las parciales en Cauchy-Riemann, y qué contraejemplo muestra que no se puede quitar del todo?
   Pista: busca «Looman-Menchoff theorem».
2. ¿Qué es una función armónica y por qué cumple el principio del máximo y la propiedad del valor medio?
   Pista: busca «harmonic function mean value property maximum principle».
3. ¿Qué es el cálculo de Wirtinger en el autograd de una red neuronal con parámetros complejos y por qué el gradiente de una pérdida real usa $\partial/\partial\bar z$?
   Pista: busca «Wirtinger calculus complex-valued neural networks gradient».
4. ¿Cómo se ve un potencial complejo $\Phi=\varphi+i\psi$ en el flujo alrededor de un cilindro?
   Pista: busca «complex potential flow around a cylinder».
5. ¿Por qué el teorema fundamental del álgebra no se puede probar solo con álgebra?
   Pista: busca «fundamental theorem of algebra proofs analysis topology».

## Para saber más

### Para saber más

- [Holomorphic function](https://en.wikipedia.org/wiki/Holomorphic_function) · definición y propiedades, en inglés
- [Cauchy–Riemann equations](https://en.wikipedia.org/wiki/Cauchy%E2%80%93Riemann_equations) · las ecuaciones, su forma polar y la de Wirtinger, en inglés
- [Wirtinger derivatives](https://en.wikipedia.org/wiki/Wirtinger_derivatives) · \partial/\partial z y \partial/\partial\bar z, en inglés
- [Harmonic conjugate](https://en.wikipedia.org/wiki/Harmonic_conjugate) · la conjugada armónica y sus condiciones de existencia, en inglés
- [Partial fraction decomposition](https://en.wikipedia.org/wiki/Partial_fraction_decomposition) · el método y sus casos, en inglés
- [Domain coloring](https://en.wikipedia.org/wiki/Domain_coloring) · el coloreado de dominio, en inglés
- [Autograd mechanics: complex numbers](https://pytorch.org/docs/stable/notes/autograd.html) · cálculo de Wirtinger en PyTorch, en inglés
- [jax.grad](https://docs.jax.dev/en/latest/_autosummary/jax.grad.html) · el argumento holomorphic de JAX, en inglés
- [Funciones elementales de SymPy](https://docs.sympy.org/latest/modules/functions/elementary.html) · re, im, conjugate y compañía
