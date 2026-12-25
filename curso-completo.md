# Variable compleja

> Funciones analíticas de una variable compleja: Cauchy-Riemann, transformaciones de Möbius y representación conforme, series de potencias, logaritmo y ramas, teoría de Cauchy, series de Laurent, residuos, continuación analítica, representaciones integrales y series asintóticas.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-variable-compleja/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · El plano complejo y las funciones holomorfas

La geometría del plano complejo y lo que significa derivar en él.

### 01. El plano complejo y la esfera de Riemann

La topología del plano complejo, el punto del infinito y la proyección estereográfica.

- ℂ como plano: módulo, argumento y la geometría de las operaciones (el álgebra de ℂ está en Sistemas numéricos)
- Las desigualdades triangular y de Cauchy
- Topología del plano complejo: discos, abiertos, regiones y conexidad
- El punto del infinito y la proyección estereográfica
- La esfera de Riemann y la distancia cordal
- El coloreado de dominio: cómo se ve una función de ℂ en ℂ

**Laboratorios**

- Mueve un punto en el plano y mira su imagen en la esfera de Riemann; aléjalo y mira acercarse al polo norte
- Coloreado de dominio de zⁿ: sube n y cuenta cuántas veces da la vuelta cada color alrededor del origen
- Arrastra z y w y mira el producto girar por la suma de los argumentos y estirarse por el producto de los módulos
- Mueve z y w y mira el triángulo de |z + w| ≤ |z| + |w|, con igualdad solo cuando están alineados
- Mueve dos puntos lejanos y compara su distancia en el plano con la distancia cordal en la esfera de Riemann

**Prácticas**

- Programa en NumPy y `matplotlib` el coloreado de dominio (argumento como tono con `hsv_to_rgb`, módulo como brillo) y aplícalo a z², 1/z y (z − 1)/(z + 1). Qué observar: que los ceros y los polos se distinguen por el sentido en que giran los colores

**La idea clave:** Agregar un punto en el infinito convierte el plano en una esfera, donde el infinito es un punto más.

### 02. Derivar en ℂ: las ecuaciones de Cauchy-Riemann

La derivada compleja, las ecuaciones de Cauchy-Riemann y las funciones armónicas que salen de ellas.

- La derivada compleja y por qué es más exigente que la real
- Las ecuaciones de Cauchy-Riemann, necesarias y suficientes
- Las derivadas de Wirtinger: ∂/∂z y ∂/∂z̄
- Partes real e imaginaria armónicas y la conjugada armónica (las propiedades de las armónicas están en Ecuaciones en derivadas parciales)
- Polinomios y funciones racionales: ceros y polos
- Descomposición en fracciones simples

**Laboratorios**

- Elige una función y mira si un círculo pequeño se transforma en otro círculo: holomorfa sí, z̄ no
- Dibuja las curvas de nivel de u y de v para una función holomorfa y mira que se cortan en ángulo recto
- Acerca h a cero desde distintas direcciones y mira coincidir el cociente incremental para z² y no para z̄
- Verificador de Cauchy-Riemann: escribe f y mira, paso a paso, separarse u y v, calcularse las cuatro parciales y comprobarse las ecuaciones
- Arrastra ceros y polos de una función racional y mira cambiar el coloreado de dominio y el relieve de |f|

**Prácticas**

- Verifica con SymPy las ecuaciones de Cauchy-Riemann para eᶻ, z² y z̄, y calcula la conjugada armónica de u = x² − y². Qué observar: que z̄ falla en todas partes y que v queda determinada salvo una constante

**La idea clave:** Derivable en ℂ significa que, de cerca, la función es una rotación con cambio de escala.

### 03. Transformaciones de Möbius y representación conforme

Las homografías mandan círculos en círculos, forman un grupo y llevan a la geometría hiperbólica.

- Representación conforme: las funciones holomorfas conservan los ángulos
- Homografías y su estructura de grupo
- La razón cruzada y su invariancia
- Círculos y rectas van a círculos y rectas
- Rotaciones de la esfera y homografías que dejan fijo el disco unitario
- El disco de Poincaré y la distancia hiperbólica
- El campo electrostático en el plano: llevar un problema difícil a uno simple con una transformación conforme

**Laboratorios**

- Arrastra los coeficientes de una transformación de Möbius y mira una cuadrícula polar deformarse, con círculos que siguen siendo círculos
- El disco de Poincaré: traza rectas hiperbólicas entre dos puntos y mira la suma de ángulos de un triángulo
- Mueve dos curvas que se cortan y mira sus imágenes por z² y por eᶻ: el ángulo se conserva salvo donde la derivada se anula
- Mueve cuatro puntos, aplícales una homografía y mira que la razón cruzada no cambia
- Elige tres puntos y sus imágenes y mira construirse la única transformación de Möbius que los lleva

**Prácticas**

- Construye en GeoGebra la transformación de Möbius que lleva tres puntos a 0, 1 y ∞ y aplícala a varias circunferencias. Qué observar: que las que pasan por el punto que va a ∞ se vuelven rectas

**La idea clave:** Una transformación de Möbius queda determinada por la imagen de tres puntos.

## Parte 2 · Series y funciones elementales

Las series de potencias en ℂ y las funciones que definen, con sus ramas.

### 04. Series de potencias en el plano complejo

El disco de convergencia, la diferenciación término a término y el teorema de identidad.

- El disco de convergencia (la teoría real está en Sucesiones y series)
- Funciones definidas por series de potencias son holomorfas
- Diferenciación término a término y la serie de Taylor
- El teorema de identidad: una serie queda determinada por pocos valores
- Producto, composición e inversa de series
- Por qué 1/(1 + x²) tiene radio 1: la singularidad que se esconde en ±i

**Laboratorios**

- Sumas parciales de 1/(1 + z²) en el plano: mira el disco de convergencia chocar con las singularidades en ±i
- Mueve el centro del desarrollo y mira el radio crecer o achicarse según la singularidad más cercana
- Deriva término a término una serie en el plano y mira que el disco de convergencia no cambia
- Pon ceros en 1/n y mira que la única holomorfa que se anula ahí es la nula; sen(π/z) escapa porque no es holomorfa en 0
- Calcula paso a paso los coeficientes de 1/cos z y mira el radio quedar limitado por el cero en π/2

**Prácticas**

- Con `sympy.series` calcula la serie de tan z y su radio, y ubica sus singularidades con el coloreado de dominio. Qué observar: que el radio es π/2, la distancia del centro al polo más cercano

**La idea clave:** El radio de convergencia es la distancia a la singularidad más cercana, aunque esté fuera de la recta real.

### 05. La exponencial, el logaritmo y las ramas

La exponencial compleja, el logaritmo con sus infinitas determinaciones y la idea de superficie de Riemann.

- La exponencial compleja y la fórmula de Euler
- La noción precisa de ángulo
- Funciones trigonométricas e hiperbólicas en ℂ
- El logaritmo y sus infinitas determinaciones
- Potencias zᵃ y raíces
- Puntos de ramificación, cortes y superficies de Riemann

**Laboratorios**

- Da vueltas alrededor del origen con log z y mira saltar de una hoja a la siguiente en la superficie de Riemann
- Mueve el corte de rama de √z y mira cambiar dónde la función es discontinua
- Mira eᶻ deformar la cuadrícula: las rectas horizontales se vuelven rayos, las verticales círculos, y cada franja de altura 2π cubre el plano
- Sube z por encima del eje real y mira |sen z| crecer sin cota, al contrario que en la recta
- Predice cuántos valores distintos tienen iⁱ, (−1)^(1/3) y 2^√2, y compruébalo dando vueltas al origen

**Prácticas**

- Compara en NumPy `numpy.log` y `numpy.sqrt` justo arriba y abajo del semieje real negativo. Qué observar: dónde pone NumPy el corte de rama y el salto de 2πi en el logaritmo

**La idea clave:** El logaritmo complejo tiene infinitos valores: elegir uno es elegir un corte en el plano.

## Parte 3 · La teoría de Cauchy

Integrar en ℂ, y lo que se deduce de que la integral sobre un camino cerrado sea cero.

### 06. Integración compleja y el teorema de Cauchy

Integrales sobre caminos, el teorema de Cauchy para un rectángulo y un disco, y el teorema de Morera.

- La integral compleja y su invariancia frente a la parametrización
- Integral respecto de la longitud de arco y la estimación ML
- Integrales que dependen del camino: ∮ dz/z
- El teorema de Cauchy para un rectángulo (Goursat), con demostración
- El teorema de Cauchy en un disco y la existencia de primitiva
- El teorema de Morera
- El índice de un punto respecto de una curva

**Laboratorios**

- Deforma un contorno cerrado arrastrando sus puntos y mira la integral quedarse fija mientras no cruce una singularidad
- El índice: dibuja una curva enredada y mira el número de vueltas alrededor de cada punto del plano
- Elige un contorno y mira la longitud L, el máximo M de |f| y la cota ML comparada con la integral real
- Goursat paso a paso: divide el rectángulo en cuatro, quédate con el de mayor integral y mira encogerse hasta un punto
- Recorre triángulos en una función continua que elijas y mira si todas las integrales dan cero: el teorema de Morera

**Prácticas**

- Integra numéricamente en NumPy ∮ f(z) dz sobre circunferencias para eᶻ, 1/z y 1/z², parametrizando z = re^(iθ). Qué observar: que solo 1/z da algo distinto de cero, 2πi, sin importar el radio

**La idea clave:** La integral de una función holomorfa sobre un camino cerrado es cero si dentro no hay singularidades.

### 07. La fórmula integral de Cauchy y sus consecuencias

Los valores del interior se leen en el borde, y de ahí salen Liouville, el principio del máximo y el lema de Schwarz.

- La fórmula integral de Cauchy
- Derivadas de todos los órdenes y el desarrollo de Taylor
- La desigualdad de Cauchy y el teorema de Liouville
- El teorema fundamental del álgebra en tres líneas
- El principio del módulo máximo
- El lema de Schwarz
- Convergencia uniforme de funciones analíticas (Weierstrass)

**Laboratorios**

- Cambia los valores de una función en el borde de un disco y mira cómo cambia todo el interior
- El módulo |f| como relieve sobre el plano: busca un máximo en el interior y no lo encuentres
- Con N puntos del borde, calcula f(z₀) con la fórmula de Cauchy y mira el error caer al subir N
- Busca una función entera acotada: prueba polinomios, sen z, eᶻ y e^(−z²) y mira que todas escapan en alguna dirección
- Aplica funciones del disco en el disco con f(0) = 0 y mira f(z) quedar siempre dentro del círculo de radio |z|: el lema de Schwarz

**Prácticas**

- Evalúa con NumPy f(z₀) mediante la fórmula integral de Cauchy (suma sobre la circunferencia) y compara con el valor directo. Qué observar: que con pocos puntos en el borde la precisión ya es enorme, porque para funciones periódicas y analíticas la regla del trapecio converge exponencialmente

**La idea clave:** Una función holomorfa queda determinada en el interior por sus valores en el borde.

### 08. La versión homológica del teorema de Cauchy

Cadenas, ciclos y la forma general del teorema, con la demostración de Dixon.

- Cadenas y ciclos, e integración sobre ellos
- Ciclos homólogos a cero
- Funciones analíticas definidas por integrales con un parámetro
- El teorema y la fórmula integral de Cauchy en su forma homológica
- La demostración de Dixon
- Regiones simplemente conexas: existencia de primitiva y de logaritmo

**Laboratorios**

- Dibuja un ciclo en una región con agujeros y mira el índice de cada agujero decidir si la integral se anula
- Suma y resta caminos como si fueran números: una cadena que se cancela con otra
- Deforma dos ciclos en una región con agujeros y mira si son homólogos comparando sus índices en cada agujero
- Mueve z y mira la función ∫ φ(w)/(w − z) dw definida a cada lado del camino, con su salto al cruzarlo
- La demostración de Dixon paso a paso: mira la función auxiliar volverse entera y luego nula

**Prácticas**

- Calcula numéricamente en NumPy la integral de 1/(z(z − 2)) sobre varios ciclos en la región con agujeros en 0 y 2. Qué observar: que el resultado solo depende de cuántas vueltas da el ciclo alrededor de cada agujero

**La idea clave:** Lo que importa de un camino es cuántas vueltas da alrededor de cada singularidad, no su forma.

## Parte 4 · Singularidades y residuos

Qué pasa cerca de un punto donde la función explota, y cómo eso calcula integrales y cuenta ceros.

### 09. Series de Laurent y singularidades aisladas

El desarrollo en un anillo, los tres tipos de singularidad y el comportamiento salvaje cerca de una esencial.

- Determinaciones del logaritmo y módulos de periodicidad
- El desarrollo de Laurent en un anillo
- Singularidades evitables, polos y esenciales
- El teorema de Casorati-Weierstrass
- e^(1/z): todos los valores cerca del origen (el teorema de Picard, enunciado)
- Funciones meromorfas y el punto del infinito

**Laboratorios**

- Coloreado de dominio de e^(1/z): haz zoom en el origen y mira aparecer todos los colores una y otra vez
- Mueve el anillo de un desarrollo de Laurent y mira cambiar los coeficientes al cruzar una singularidad
- Clasificador: escribe f y un punto y mira calcularse paso a paso la parte principal y decidirse si es evitable, polo o esencial
- Elige un valor w y un radio, y mira al laboratorio encontrar z cerca de 0 con e^(1/z) cerca de w: Casorati-Weierstrass
- Sigue a f(z) cuando |z| crece con la sustitución z = 1/w y mira en la esfera si el infinito es polo, evitable o esencial

**Prácticas**

- Calcula con `sympy.series` los desarrollos de Laurent de 1/(z(z − 1)) en 0 < |z| < 1 y en |z| > 1. Qué observar: que es la misma función con dos desarrollos distintos según el anillo

**La idea clave:** Cerca de una singularidad aislada, la parte principal de Laurent dice todo lo que importa.

### 10. El teorema de los residuos y el cálculo de integrales

Una integral sobre un contorno es 2πi por la suma de los residuos de adentro, y eso resuelve integrales reales.

- El residuo y cómo calcularlo en un polo
- El teorema de los residuos
- Integrales trigonométricas en [0, 2π]
- Integrales impropias racionales: el semicírculo grande
- Integrales de Fourier y el lema de Jordan
- Contornos con muescas y con cortes de rama
- Sumar series con residuos: Σ 1/n² = π²/6

**Laboratorios**

- Agranda el semicírculo y mira la integral sobre el arco desaparecer mientras la del segmento se acerca a la real
- Mueve polos dentro y fuera del contorno y mira el resultado saltar en múltiplos de 2πi
- Calculadora de residuos: en un polo de orden m, mira los pasos de la fórmula con la derivada de orden m − 1
- Convierte ∫₀^2π dθ/(2 + cos θ) con z = e^(iθ) y mira el círculo unitario y el polo que queda dentro
- Agranda el contorno cuadrado de π cot(πz)/z² y mira los residuos en los enteros sumarse hasta π²/6

**Prácticas**

- Calcula con `sympy.residue` los residuos de 1/(1 + x⁴) y obtén ∫ dx/(1 + x⁴) en toda la recta; compara con `scipy.integrate.quad`. Qué observar: que el valor exacto es π/√2 y que el método numérico coincide

**La idea clave:** Una integral sobre un contorno solo ve las singularidades encerradas: la suma de sus residuos.

### 11. El principio del argumento, el teorema de Rouché y la aplicación abierta

Contar ceros y polos con una integral, y comparar dos funciones para saber cuántos ceros tiene una de ellas.

- El principio del argumento: ceros menos polos
- El perro y el dueño: el teorema de Rouché
- Contar las raíces de un polinomio en un disco
- El teorema de la aplicación abierta
- Hurwitz: los ceros se conservan en el límite
- Estabilidad de sistemas: el criterio de Nyquist como aplicación

**Laboratorios**

- Recorre una curva y mira girar la imagen f(z) alrededor del origen: el número de vueltas cuenta los ceros encerrados
- Rouché en vivo: pasea al perro g alrededor del dueño f y mira si la correa alcanza a dar la vuelta al poste
- Predice cuántas raíces de un polinomio hay en un disco y compruébalo con Rouché, comparando con el término dominante
- Mira la imagen de un disco pequeño alrededor de z₀: siempre contiene un disco alrededor de f(z₀), y lo cubre dos veces donde f′ se anula
- Mueve la ganancia de un sistema y mira la curva de Nyquist rodear o no el punto −1

**Prácticas**

- Cuenta con el principio del argumento, en NumPy, los ceros de z⁵ + 3z + 1 en |z| < 1 y compáralos con `numpy.roots`. Qué observar: que la variación del argumento dividida por 2π da un entero y coincide con las raíces dentro del disco

**La idea clave:** El número de vueltas que da la imagen de un contorno cuenta los ceros menos los polos encerrados.

## Parte 5 · Métodos para las aplicaciones

Extender funciones más allá de su fórmula, representarlas con integrales y aproximarlas para valores grandes.

### 12. Continuación analítica y funciones multivaluadas

Extender una función más allá del dominio donde se definió, y las técnicas para hacerlo.

- La idea: una función holomorfa se extiende de una sola manera
- Continuación por cadenas de discos
- El comportamiento de una serie en su círculo de convergencia
- Continuación a lo largo de caminos y el teorema de monodromía
- Funciones multivaluadas, puntos y líneas de ramificación
- La función gamma en todo el plano y la zeta de Riemann (enunciado)

**Laboratorios**

- Encadena discos de convergencia a lo largo de un camino y mira la función extenderse, o volver distinta tras dar la vuelta
- La serie Σ z^(2ⁿ) en su círculo: mira la frontera natural que no se puede cruzar
- Σ zⁿ y 1/(1 − z) coinciden en el disco unitario: mira la segunda extender a la primera a todo el plano menos el 1
- Lado a lado, Σ zⁿ, Σ zⁿ/n y Σ zⁿ/n² sobre |z| = 1: mira dónde converge cada una y dónde está la singularidad
- Extiende Γ franja a franja con Γ(z) = Γ(z + 1)/z y mira aparecer los polos en 0, −1, −2…

**Prácticas**

- Evalúa `mpmath.gamma` y `mpmath.zeta` en puntos complejos fuera de donde converge su definición, y dibuja su coloreado de dominio. Qué observar: los polos de Γ en los enteros negativos y el único polo de ζ en 1

**La idea clave:** Una función analítica sabe más que su fórmula: sus valores en un pedazo la determinan en todo su dominio.

### 13. Representaciones integrales y funciones especiales

Funciones definidas por integrales de contorno: la transformada de Euler, la hipergeométrica y las de Bessel.

- Funciones definidas por integrales con un parámetro complejo
- La transformada de Euler y la función hipergeométrica
- La hipergeométrica confluente
- La inversión de la transformada de Laplace con residuos (la transformada está en Ecuaciones diferenciales ordinarias)
- Funciones de Bessel, de Neumann y de Hankel
- Soluciones de segunda y tercera clase

**Laboratorios**

- Mueve el orden ν de la función de Bessel y mira cambiar sus oscilaciones y sus ceros
- Deforma el contorno de la integral de Hankel y mira que el valor de la función no cambia
- Mueve a, b y c de la hipergeométrica y mira cuándo la serie se corta en un polinomio
- Elige una F(s) racional y mira la recta de Bromwich cerrarse a la izquierda y los residuos dar f(t)
- Lado a lado, J, Y y |H| de Hankel: mira las dos primeras como partes de la tercera y su módulo decaer como 1/√x

**Prácticas**

- Compara `scipy.special.jv` con su representación integral calculada con `scipy.integrate.quad` para varios órdenes. Qué observar: que coinciden y en qué rango de x la integral numérica empieza a perder precisión

**La idea clave:** Escribir una función como integral de contorno permite moverla, extenderla y aproximarla deformando el camino.

### 14. Series asintóticas y el método del descenso más rápido

Aproximaciones que divergen pero sirven, y cómo obtenerlas desde una integral.

- Series asintóticas: divergentes y útiles
- Truncar en el término óptimo
- El método de Laplace para integrales reales
- El método del punto de silla o del descenso más rápido
- El primer término y la estimación del resto
- La fórmula de Stirling para Γ(z) y el desarrollo asintótico de Bessel
- El fenómeno de Stokes

**Laboratorios**

- Suma términos de la serie asintótica de la integral exponencial y mira el error bajar hasta un mínimo y luego explotar
- El punto de silla: mira el relieve de |e^(zf(t))| y el camino de descenso más rápido que pasa por él
- Sube el parámetro grande del método de Laplace y mira el integrando concentrarse en su máximo hasta parecer una campana
- Compara Γ(z) con la fórmula de Stirling sobre rayos de distinto ángulo y mira el error relativo en cada uno
- Gira el argumento de z y mira encenderse un término exponencialmente pequeño al cruzar la línea de Stokes

**Prácticas**

- Compara en Python `scipy.special.gamma` con la fórmula de Stirling con uno, dos y tres términos. Qué observar: que el error relativo baja como una potencia de 1/x, y que para x pequeño agregar términos no siempre ayuda

**La idea clave:** Una serie asintótica no converge, pero truncada en el lugar correcto aproxima mejor que muchas que sí convergen.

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

---

# Integración compleja y el teorema de Cauchy

*Hasta aquí las funciones holomorfas se derivaban. Ahora se integran, y aparece el primer milagro del curso: la integral de una función holomorfa sobre un camino cerrado es cero, y la de 1/z da 2πi sin importar el camino. Este capítulo define la integral sobre un camino y prueba que no depende de cómo se parametrice, la acota con la estimación ML (*ML estimate*: el valor de la integral no pasa del producto M·L, el máximo de |f| por la longitud del camino), demuestra por completo el teorema de Goursat (la integral sobre el borde de un rectángulo es cero), deduce de él el teorema de Cauchy en un disco y la existencia de primitiva, prueba el recíproco de Morera y define el índice (el número de vueltas) de una curva alrededor de un punto, con la prueba de que es un entero.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html.

El material de Matemática está en proceso de curado: puede tener errores.

En los [capítulos anteriores](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html) se derivó en $\mathbb C$ ([cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html)) y se construyeron las funciones elementales. Falta lo que en el cálculo real se da por hecho: integrar. Aquí cambia el paisaje. En $\mathbb R$ se integra sobre un intervalo; en $\mathbb C$ se integra sobre un **camino** del plano, y el resultado puede depender del camino. Que *no* dependa, para las funciones holomorfas, es el teorema central del curso. El coloreado de dominio sigue como hilo ([cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#el-coloreado-de-dominio)): el tono es el argumento y el brillo el módulo.

## La integral compleja y su invariancia frente a la parametrización

> **Imagínalo así.** Camina por el plano con viento. En cada punto $z$ el viento es un número complejo $f(z)$: su módulo es la fuerza y su argumento, la dirección. Cada paso $\Delta z$ también es un número complejo, y el producto $f(z)\,\Delta z$ **gira y estira** el paso según el viento. Sumar esos productos a lo largo del recorrido es la integral. A diferencia de la integral real, el recorrido importa: dos caminos entre los mismos puntos pueden ver vientos distintos.

**Definición 6.1** (camino y curva cerrada). Un **camino** (*path*) es una función $\gamma:[a,b]\to\mathbb C$ continua y de clase $C^1$ a trozos (hay una partición finita de $[a,b]$ donde $\gamma$ es $C^1$ en cada pedazo, con derivadas laterales). Su **traza** (*trace*) $\gamma^*=\gamma([a,b])$ es la imagen. Es una **curva cerrada** (*closed curve*) si $\gamma(a)=\gamma(b)$. Su **longitud** (*length*) es $L(\gamma)=\int_a^b|\gamma'(t)|\,dt$.

**Definición 6.2** (integral sobre un camino). Si $f$ es continua en $\gamma^*$, la **integral de contorno** (*contour integral*) de $f$ sobre $\gamma$ es

$$
\int_\gamma f(z)\,dz=\int_a^b f(\gamma(t))\,\gamma'(t)\,dt ,\tag{6.1}
$$

una integral real de una función con valores complejos (parte real y parte imaginaria por separado). Cuando $\gamma$ es cerrada se escribe $\oint_\gamma f\,dz$.

La receta tiene cuatro pasos (figura siguiente): parametrizar, derivar, sustituir e integrar en la recta real. Por dentro es el límite de las sumas $\sum f(\xi_k)(z_k-z_{k-1})$ con puntos $z_k=\gamma(t_k)$ cada vez más juntos, que convergen por la continuidad uniforme de $f\circ\gamma$ y la derivabilidad de $\gamma$.

*Diagrama: **La integral compleja.** A la izquierda, un camino $\gamma$ con puntos $z_0,\dots,z_n$, las cuerdas $\Delta z_k=z_k-z_{k-1}$ como flechas y un punto $\xi_k$ del arco; abajo, la suma $\sum f(\xi_k)\Delta z_k\to\int_\gamma f\,dz$. A la derecha, la receta de cuatro pasos para calcularla: parametrizar, derivar, sustituir e integrar en $t$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-diagrama-1))

Una integral que depende de cómo se *recorre* el camino sería inútil. Pero solo depende del camino como curva orientada.

**Proposición 6.3** (propiedades de la integral). Para $f,g$ continuas en la traza: (i) es lineal, $\int_\gamma(\alpha f+\beta g)\,dz=\alpha\int_\gamma f\,dz+\beta\int_\gamma g\,dz$; (ii) si $\gamma$ se divide en $\gamma_1$ y $\gamma_2$ (el final de uno es el inicio del otro), $\int_\gamma=\int_{\gamma_1}+\int_{\gamma_2}$; (iii) **invariancia**: si $\varphi:[c,d]\to[a,b]$ es $C^1$, creciente, con $\varphi(c)=a$ y $\varphi(d)=b$, y $\tilde\gamma=\gamma\circ\varphi$, entonces $\int_{\tilde\gamma}f\,dz=\int_\gamma f\,dz$; (iv) el camino inverso $\gamma^-(t)=\gamma(a+b-t)$ cumple $\int_{\gamma^-}f\,dz=-\int_\gamma f\,dz$.

**Demostración · [Proposición 6.3](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-propiedades).** (i) y (ii) son la linealidad y la aditividad de la integral real. (iii) Por la regla de la cadena, $\tilde\gamma'(s)=\gamma'(\varphi(s))\,\varphi'(s)$, y con el cambio de variable $t=\varphi(s)$,

$$
\int_{\tilde\gamma}f\,dz=\int_c^d f(\gamma(\varphi(s)))\,\gamma'(\varphi(s))\,\varphi'(s)\,ds=\int_a^b f(\gamma(t))\,\gamma'(t)\,dt .
$$

(iv) Aquí $\gamma^-(t)=\gamma(\psi(t))$ con $\psi(t)=a+b-t$ decreciente, $\psi'=-1$: el mismo cambio de variable da un signo menos al invertir los límites de integración. $\blacksquare$

∎

*Diagrama: **Invariancia frente a la parametrización.** Dos intervalos de parámetro, $s\in[c,d]$ y $t\in[a,b]$, unidos por una $\varphi$ creciente y de clase $C^1$, recorren el mismo arco con $\tilde\gamma=\gamma\circ\varphi$. La integral vale lo mismo en las dos, por el cambio de variable; al invertir el sentido cambia de signo.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-diagrama-2))

El teorema fundamental del cálculo sigue valiendo, con una condición.

**Proposición 6.4** (teorema fundamental para integrales de contorno). Si $F$ es holomorfa en un abierto $\Omega$, $F'=f$ es continua en $\Omega$ y $\gamma$ es un camino en $\Omega$, entonces $\int_\gamma f\,dz=F(\gamma(b))-F(\gamma(a))$. En particular, si $\gamma$ es cerrado, $\oint_\gamma f\,dz=0$.

**Demostración · [Proposición 6.4](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-fundamental).** En cada trozo $C^1$ de $\gamma$, la regla de la cadena da $\frac{d}{dt}F(\gamma(t))=F'(\gamma(t))\gamma'(t)=f(\gamma(t))\gamma'(t)$. Se aplica el teorema fundamental del cálculo a la parte real y a la parte imaginaria de $t\mapsto F(\gamma(t))$ en cada trozo, y se suman los trozos: los valores en los extremos intermedios se cancelan. $\blacksquare$

∎

Una función con **primitiva** (*antiderivative*) $F$ tiene integrales que solo ven los extremos. Ese es el caso de las potencias: $z^n$ con $n\ne-1$ tiene la primitiva $z^{n+1}/(n+1)$ en todo $\mathbb C$ (o en $\mathbb C\setminus\{0\}$ si $n<0$). Y las funciones que *no* tienen primitiva delatan la dependencia del camino.

**Observación 6.5** (La galería). Tres piezas de la galería trabajan en este capítulo: $1/z$, el polo simple del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html); $\bar z$, el contraejemplo del [cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html) que no es holomorfa en ningún punto; y $e^z$, entera, que entró en los caps. [4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html) y [5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html).

**Ejemplo 6.6** (∫ z̄ dz de 0 a 1 + i por tres caminos). Por la diagonal, $z=(1+i)t$, $\bar z\,dz=(1-i)(1+i)t\,dt=2t\,dt$ e $\int_0^1 2t\,dt=1$. Por $0\to1\to1+i$: el tramo horizontal da $\int_0^1x\,dx=\tfrac12$ y el vertical, con $z=1+is$, $\bar z\,dz=(1-is)\,i\,ds$, da $\tfrac12+i$; total $1+i$. Por $0\to i\to1+i$: el vertical da $\tfrac12$ y el horizontal, $\int_0^1(x-i)\,dx=\tfrac12-i$; total $1-i$. Tres valores distintos con los mismos extremos: $\bar z$ no tiene primitiva.

*Diagrama: **$\int\bar z\,dz$ depende del camino.** Tres caminos de $0$ a $1+i$ (la diagonal, $0\to1\to1+i$ y $0\to i\to1+i$) con sus integrales $1$, $1+i$ y $1-i$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-diagrama-3))

## Integral respecto de la longitud de arco y la estimación ML

Para medir *cuánto* puede valer una integral sin calcularla (la **estimación ML**) basta una segunda integral, la de la **longitud de arco** (*arc length*): $\int_\gamma f\,|dz|=\int_a^b f(\gamma(t))\,|\gamma'(t)|\,dt$. Con $f=1$ da $L(\gamma)$. Igual que antes, no cambia al reparametrizar (cambio de variable) y tampoco al invertir el sentido, porque $|\gamma'|\ge0$ no cambia de signo.

**Lema 6.7** (el módulo de una integral). Si $g:[a,b]\to\mathbb C$ es continua a trozos, $\bigl|\int_a^b g\,dt\bigr|\le\int_a^b|g|\,dt$.

**Demostración · [Lema 6.7](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-modulo).** Sea $I=\int g\,dt$. Si $I=0$ no hay nada. Si no, $I=|I|e^{i\alpha}$ y $|I|=e^{-i\alpha}I=\int e^{-i\alpha}g\,dt$, que es real, así que es igual a su parte real $\int\operatorname{Re}(e^{-i\alpha}g)\,dt\le\int|g|\,dt$, porque $\operatorname{Re}w\le|w|$. $\blacksquare$

∎

**Teorema 6.8** (estimación ML). Si $f$ es continua en $\gamma^*$ y $|f(z)|\le M$ para todo $z\in\gamma^*$, entonces

$$
\Bigl|\int_\gamma f\,dz\Bigr|\le\int_\gamma|f|\,|dz|\le M\,L(\gamma) .\tag{6.2}
$$

**Demostración · [Teorema 6.8](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-ml).** Por el [Lema 6.7](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-modulo), $\bigl|\int_a^bf(\gamma(t))\gamma'(t)\,dt\bigr|\le\int_a^b|f(\gamma(t))|\,|\gamma'(t)|\,dt$, que es $\int_\gamma|f|\,|dz|$, y como $|f(\gamma(t))|\le M$, esa integral es a lo más $M\int_a^b|\gamma'|=ML$. $\blacksquare$

∎

La cota no es un cálculo, pero con ella solo se prueba que una integral tiende a cero. Es la herramienta del [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html) para despreciar arcos.

**Observación 6.9** (La galería). $1/(1+z^2)$ entró en el [cap. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html) por sus polos en $\pm i$, que limitan el radio de su serie; aquí se integra sobre arcos y vuelve en el cap. 10.

> **Laboratorio interactivo: Elige un contorno y mira la longitud L, el máximo M de |f| y la cota ML comparada con la integral real**
>
> Elige una función y un contorno, un semicírculo o una circunferencia de radio $R$, y mueve $R$ (arrastra el contorno o usa el deslizador). La lectura da $L$, $M$ y el producto $ML$ al lado de $\lvert\int f\,dz\rvert$. Con $1/(1+z^2)$ y el semicírculo, $R=2,5,10$ dan cotas $2{,}094395$; $0{,}654498$; $0{,}317333$ contra valores reales $0{,}927295$; $0{,}394791$; $0{,}199337$. Prueba también $1/z$ y $\bar z$ en el arco: ahí la cota es exacta. ¿Qué pasa con la circunferencia completa?
>
> Arrastra el contorno con el ratón o el dedo (la distancia al origen fija R) o usa el deslizador. Con 1/(1 + z²) y el semicírculo, prueba R = 2, 5 y 10, y compara con 1/z y con z̄: en esas dos la cota es exacta.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-lab-1

**Ejemplo 6.10** (el arco de 1/(1 + z²)). Sea $C_R$ el semicírculo superior $z=Re^{i\theta}$, $0\le\theta\le\pi$, con $R>1$. Ahí $\lvert1+z^2\rvert\ge\lvert z\rvert^2-1=R^2-1$, de modo que $\lvert f\rvert\le M=1/(R^2-1)$, y $L=\pi R$. Entonces

$$
\Bigl|\int_{C_R}\frac{dz}{1+z^2}\Bigr|\le\frac{\pi R}{R^2-1}\xrightarrow[R\to\infty]{}0 ,\tag{6.3}
$$

con cotas $2{,}094395$; $0{,}654498$ y $0{,}317333$ en $R=2,5,10$ y valores reales $0{,}927295$; $0{,}394791$ y $0{,}199337$. La cota decrece como $\pi/R$ y la integral también: es todo lo que se necesita para calcular, en el cap. 10, $\int_{\mathbb R}dx/(1+x^2)=\pi$.

*Diagrama: **La estimación ML.** El semicírculo $C_R$ con los polos en $\pm i$, la cota $\lvert f\rvert\le1/(R^2-1)$ y $L=\pi R$. A la derecha, barras con la cota ML y el valor real para $R=2,5,10$: las dos bajan a $0$ cuando $R$ crece, y la cota nunca queda por debajo.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-diagrama-4))

## Integrales que dependen del camino: ∮ dz/z

**Proposición 6.11** (integrales de potencias sobre un círculo). Sea $C_r$ la circunferencia $\lvert z-a\rvert=r$ recorrida una vez en sentido antihorario y $n\in\mathbb Z$. Entonces

$$
\oint_{C_r}(z-a)^n\,dz=\begin{cases}2\pi i&n=-1,\\0&n\ne-1,\end{cases}\tag{6.4}
$$

para todo $r>0$.

**Demostración · [Proposición 6.11](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-circulo).** Con $z=a+re^{i\theta}$, $0\le\theta\le2\pi$, se tiene $dz=ire^{i\theta}d\theta$ y $(z-a)^n\,dz=ir^{n+1}e^{i(n+1)\theta}d\theta$. Si $n=-1$ queda $i\,d\theta$ y la integral es $2\pi i$. Si $n\ne-1$, $\int_0^{2\pi}e^{i(n+1)\theta}d\theta=\bigl[e^{i(n+1)\theta}/(i(n+1))\bigr]_0^{2\pi}=0$. $\blacksquare$

∎

Con $n\ge0$ el resultado ya lo daba la [Proposición 6.4](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-fundamental) (hay primitiva). Lo nuevo es $n=-1$: $\oint dz/z=2\pi i$ para *todos* los radios, y eso excluye una primitiva.

*Diagrama: **$\oint dz/z$ sobre la circunferencia unidad.** El coloreado de dominio de $1/z$ en $[-2,2]^2$ (el polo en $0$ se reconoce porque los colores giran en sentido horario), con la circunferencia $\lvert z\rvert=1$ en sentido antihorario. A la derecha, la cuenta: $dz/z=i\,d\theta$ e integral $2\pi i$, la parte real $\oint d\ln\lvert z\rvert=0$ y la imaginaria $\oint d\arg z=2\pi$. Abajo, la rueda de colores con $\arg=0$ marcado ([cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html)).* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-diagrama-5))

**Corolario 6.12** (1/z no tiene primitiva). No existe una función holomorfa $F$ en un abierto que contenga una circunferencia centrada en $0$ con $F'(z)=1/z$. En particular, no la hay en $\mathbb C\setminus\{0\}$.

**Demostración · [Corolario 6.12](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-sin-primitiva).** Con una primitiva, la [Proposición 6.4](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-fundamental) daría $\oint_{C_r}dz/z=0$, y la [Proposición 6.11](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-circulo) dice que vale $2\pi i$. $\blacksquare$

∎

Con $\bar z$ ocurre otra cosa: $\oint_{C_r}\bar z\,dz=\int_0^{2\pi}re^{-i\theta}\,ire^{i\theta}d\theta=2\pi i\,r^2$, que depende del radio y no se anula aunque no haya ninguna singularidad dentro. Nada de eso puede pasar con una holomorfa, y el motivo es el teorema de Goursat más adelante.

**Ejemplo 6.13** (∮ dz/z con el centro desplazado). Sea $C$ la circunferencia $\lvert z-c\rvert=r$, antihoraria. Si $\lvert c\rvert<r$, el $0$ queda dentro: $C$ se deforma hasta la circunferencia de centro $0$ sin cruzar el $0$, y $\oint_C dz/z=2\pi i$. Con $c=\tfrac12$ y $r=1$ vale $2\pi i$. Si $\lvert c\rvert>r$, el $0$ queda fuera, $1/z$ es holomorfa en un disco que contiene a $C$ y la integral es $0$: con $c=2$ y $r=1$ vale $0$. Cuando $\lvert c\rvert=r$ la curva pasa por el $0$ y la integral no está definida. Lo que decide no es el centro ni el radio, sino si el $0$ queda adentro.

**Observación 6.14** (La galería). En el laboratorio de abajo aparece $1/(z(z-2))$, con polos en $0$ y $2$ (se descompone en fracciones simples con el método del [cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html); su integral vale $\pi i(n_2-n_0)$ con $n_0$ y $n_2$ los índices de la curva, y se calcula en el [cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html)).

El laboratorio siguiente muestra el **principio de deformación** (*deformation principle*): si una curva cerrada se deforma de forma continua en otra sin cruzar ninguna singularidad de $f$ ni salir de su dominio, la integral no cambia. Aquí se ve en casos concretos; el [cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html) lo demuestra con el índice, en el teorema de Cauchy homológico.

> **Laboratorio interactivo: Deforma un contorno cerrado arrastrando sus puntos y mira la integral quedarse fija mientras no cruce una singularidad**
>
> Arrastra los ocho puntos del contorno, o muévelo y escálalo con los deslizadores. Con $1/z$ (la función inicial) la integral vale $2\pi i\approx6{,}283185\,i$ para cualquier forma, mientras el $0$ siga adentro; sácalo y baja a $0$. Prueba $e^z$ (siempre $0$), $1/(z(z-2))$ (cambia según rodees $0$, $2$ o ambos) y $\bar z$, que cambia con la forma.
>
> Arrastra los puntos del contorno (o usa los deslizadores). Con 1/z, estira el contorno todo lo que quieras sin tocar el 0: la integral no se mueve. Después cruza el 0 y mira el salto de 2πi. Con z̄ la integral sí cambia con la forma.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-lab-2

### Práctica (en la terminal): Integrales sobre circunferencias con NumPy

Vas a integrar numéricamente $\oint f\,dz$ sobre circunferencias de varios radios, parametrizando $z=re^{i\theta}$, para $e^z$, $1/z$, $1/z^2$ y el contraejemplo $\bar z$. Trabaja en la carpeta `compleja` del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), con el entorno activado:

```
# Windows
cd $HOME\compleja
.venv\Scripts\activate

# macOS y Linux
cd ~/compleja
source .venv/bin/activate
```

1. Guarda este programa como `integrales_circulo.py` y ejecútalo con `python integrales_circulo.py`.

```
"""Integra numéricamente ∮ f(z) dz sobre circunferencias |z| = r con z = r e^{iθ}.

Con z = r e^{iθ}, dz = i r e^{iθ} dθ, y la integral es ∫₀^{2π} f(z(θ)) · i r e^{iθ} dθ.
Como el integrando es periódico, la regla del trapecio (una suma simple) converge muy rápido.

Uso: python integrales_circulo.py
"""
import numpy as np
import matplotlib.pyplot as plt

N = 2000                                   # puntos de la regla del trapecio
theta = np.linspace(0, 2 * np.pi, N, endpoint=False)
dtheta = 2 * np.pi / N

def integral_circulo(f, r, centro=0.0):
    """∮ f(z) dz sobre la circunferencia de centro `centro` y radio r, antihoraria."""
    z = centro + r * np.exp(1j * theta)
    dz = 1j * r * np.exp(1j * theta)       # dz/dθ
    return np.sum(f(z) * dz) * dtheta

funciones = {
    "e^z": np.exp,
    "1/z": lambda z: 1 / z,
    "1/z^2": lambda z: 1 / z**2,
    "conj(z)": np.conj,                    # el contraejemplo: no es holomorfa
}

print("f          r      integral de f dz")
for nombre, f in funciones.items():
    for r in (0.5, 1.0, 2.0):
        v = np.round(integral_circulo(f, r), 6) + 0   # el + 0 quita los ceros con signo
        print(f"{nombre:<9} {r:4.1f}   {v.real:+.6f} {v.imag:+.6f}i")

print()
print("1/(z - 2) sobre |z| = r (r = 1 no encierra el 2, r = 3 si)")
for r in (1.0, 3.0):
    v = np.round(integral_circulo(lambda z: 1 / (z - 2), r), 6) + 0
    print(f"r = {r:3.1f}   {v.real:+.6f} {v.imag:+.6f}i")
print(f"2*pi*i = {2 * np.pi:.6f}i")

radios = np.linspace(0.2, 3, 60)
for nombre, f in funciones.items():
    plt.plot(radios, [abs(integral_circulo(f, r)) for r in radios], label=nombre)
plt.xlabel("radio r")
plt.ylabel("|∮ f dz|")
plt.title("Solo 1/z da 2π, y para todo r; conj(z) da 2π r²")
plt.legend()
plt.savefig("integrales_circulo.png")
plt.show()
```

2. Mira la salida de texto. En esta máquina fue:

```
f          r      integral de f dz
e^z        0.5   +0.000000 +0.000000i
e^z        1.0   +0.000000 +0.000000i
e^z        2.0   +0.000000 +0.000000i
1/z        0.5   +0.000000 +6.283185i
1/z        1.0   +0.000000 +6.283185i
1/z        2.0   +0.000000 +6.283185i
1/z^2      0.5   +0.000000 +0.000000i
1/z^2      1.0   +0.000000 +0.000000i
1/z^2      2.0   +0.000000 +0.000000i
conj(z)    0.5   +0.000000 +1.570796i
conj(z)    1.0   +0.000000 +6.283185i
conj(z)    2.0   +0.000000 +25.132741i

1/(z - 2) sobre |z| = r (r = 1 no encierra el 2, r = 3 si)
r = 1.0   +0.000000 +0.000000i
r = 3.0   +0.000000 +6.283185i
2*pi*i = 6.283185i
```

**Qué observar:** solo $1/z$ da algo distinto de cero entre las holomorfas, $2\pi i=6{,}283185\,i$, y lo da con los tres radios. $1/z^2$ también tiene un polo en $0$ y da $0$, porque su «residuo» (*residue*: el coeficiente de $1/z$ en su desarrollo cerca del polo, que se estudia en el [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html)) es nulo y tiene primitiva $-1/z$. $\bar z$ da $2\pi i\,r^2$ ($1{,}570796$; $6{,}283185$; $25{,}132741$ en $r=0{,}5;1;2$), distinto en cada radio. $1/(z-2)$ da $0$ si la circunferencia deja afuera al $2$ ($r=1$) y $2\pi i$ si lo encierra ($r=3$): lo que cuenta es qué singularidades quedan dentro.

3. Cambia el centro: en la llamada de `1 / z` pon `integral_circulo(lambda z: 1 / z, 2.0, centro=1.0)` y vuelve a correrlo. Da $2\pi i$ porque el $0$ sigue adentro; con `r = 0.5` da $0$, porque lo deja afuera. Prueba también `centro=0.5, r=1.0` (da $2\pi i$) y `centro=2.0, r=1.0` (da $0$).

## El teorema de Cauchy para un rectángulo (Goursat), con demostración

La pregunta ahora es cuándo la integral sobre un camino cerrado es cero. Si $f'$ es continua, la respuesta cabe en tres líneas con el **teorema de Green** (*Green's theorem*, de [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/temario.html)): con $f=u+iv$ y $dz=dx+i\,dy$,

$$
\oint_{\partial R}f\,dz=\oint_{\partial R}(u\,dx-v\,dy)+i\oint_{\partial R}(v\,dx+u\,dy)=\iint_R(-v_x-u_y)\,dA+i\iint_R(u_x-v_y)\,dA=0
$$

por Cauchy-Riemann ($u_x=v_y$ y $u_y=-v_x$). Pero Green pide derivadas parciales continuas, y ese es justo un resultado que se probará *después*, con este teorema (en el [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) toda holomorfa resulta infinitamente derivable). Sería circular. La prueba de Goursat usa solo la existencia de $f'$.

**Teorema 6.15** (teorema de Goursat). Sea $f$ holomorfa en un abierto $\Omega$ y $R\subset\Omega$ un rectángulo cerrado de lados paralelos a los ejes (con todo su interior). Entonces $\oint_{\partial R}f\,dz=0$, con $\partial R$ recorrido una vez en sentido antihorario.

La idea es el método de la bisección: si la integral no fuera cero, cada subdivisión del rectángulo conservaría una fracción de ella, y en el límite el rectángulo se achica a un punto donde $f$ es casi lineal, y una función lineal tiene integral cero. Las dos figuras siguientes muestran la subdivisión y el esquema completo.

**Demostración · [Teorema 6.15](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-goursat).** Escribe $I(R)=\oint_{\partial R}f\,dz$, sea $R_0=R$, $d$ su diámetro y $p$ su perímetro.

*Paso 1: subdividir.* Los puntos medios de los lados parten $R_0$ en cuatro rectángulos iguales $R^{(1)},\dots,R^{(4)}$, recorridos en sentido antihorario. Cada lado interior se recorre dos veces, en sentidos opuestos, así que se cancela en la suma y $I(R_0)=\sum_jI(R^{(j)})$. Si los cuatro cumplieran $\lvert I(R^{(j)})\rvert<\lvert I(R_0)\rvert/4$, la suma sería menor que $\lvert I(R_0)\rvert$: absurdo. Existe $R_1$ entre ellos con $\lvert I(R_1)\rvert\ge\lvert I(R_0)\rvert/4$.

*Paso 2: repetir.* Con $R_1$ se hace lo mismo, y así se obtiene $R_0\supset R_1\supset R_2\supset\cdots$ con

$$
\lvert I(R_n)\rvert\ge4^{-n}\lvert I(R_0)\rvert,\qquad\operatorname{diam}R_n=d_n=2^{-n}d,\qquad\text{perímetro}\ p_n=2^{-n}p .\tag{6.5}
$$

*Paso 3: un punto común.* Los $R_n$ son compactos, no vacíos y anidados, con diámetro que tiende a $0$: por el teorema de la intersección de Cantor (*Cantor's intersection theorem*: compactos no vacíos y anidados tienen un punto común; de [Topología](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html)) su intersección es un solo punto $z_0\in R_0\subset\Omega$.

*Paso 4: aquí entra la hipótesis.* Como $f$ es derivable en $z_0$, dado $\varepsilon>0$ existe $\delta>0$ tal que

$$
\lvert f(z)-f(z_0)-f'(z_0)(z-z_0)\rvert\le\varepsilon\lvert z-z_0\rvert\quad\text{si }\lvert z-z_0\rvert<\delta .\tag{6.6}
$$

Elige $n$ con $d_n<\delta$, de modo que $R_n\subset D(z_0,\delta)$.

*Paso 5: la parte lineal no aporta.* El polinomio $g(z)=f(z_0)+f'(z_0)(z-z_0)$ tiene primitiva, así que $\oint_{\partial R_n}g\,dz=0$ por la [Proposición 6.4](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-fundamental). Entonces $I(R_n)=\oint_{\partial R_n}(f-g)\,dz$ y por la estimación ML, como $\lvert z-z_0\rvert\le d_n$ en $R_n$,

$$
\lvert I(R_n)\rvert\le\varepsilon\,d_n\cdot p_n=\varepsilon\,4^{-n}\,d\,p .
$$

*Paso 6: combinar.* Con [(6.5)](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#eq:vc06-goursat-cadena), $\lvert I(R_0)\rvert\le4^n\lvert I(R_n)\rvert\le\varepsilon\,d\,p$. Como $\varepsilon>0$ es arbitrario, $I(R_0)=0$. $\blacksquare$

∎

*Diagrama: **La subdivisión de Goursat.** A la izquierda, un rectángulo dividido en cuatro con cada uno recorrido en sentido antihorario: los lados del medio se recorren dos veces, una en cada sentido, y se cancelan. A la derecha, la sucesión anidada $R_0\supset R_1\supset R_2\supset R_3$ que se encoge hacia $z_0$, con $\lvert\oint_{\partial R_n}\rvert\ge4^{-n}\lvert\oint_{\partial R_0}\rvert$ y diámetro y perímetro que se reducen a la mitad en cada paso.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-diagrama-6))

*Diagrama: **Diagrama de flujo de la demostración de Goursat.** Ocho pasos en columna: la integral $I_0$; dividir en cuatro y elegir el de mayor módulo; repetir para tener $\lvert I(R_n)\rvert\ge4^{-n}\lvert I_0\rvert$; el punto común $z_0$ (compacidad); la derivabilidad en $z_0$ (la hipótesis); la parte lineal con integral cero; la cota $\lvert I(R_n)\rvert\le\varepsilon_nd_np_n$; y la conclusión $I_0=0$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-diagrama-7))

> **Laboratorio interactivo: Goursat paso a paso: divide el rectángulo en cuatro, quédate con el de mayor integral y mira encogerse hasta un punto**
>
> Elige $f$ y pulsa «Dividir»: el laboratorio calcula $\oint$ sobre el borde de los cuatro subrectángulos de $R_0=[-1,1]\times[-0{,}6,0{,}6]$ y se queda con el de mayor módulo (si empatan, con el que contiene a $z^*$). La tabla da $4^n\lvert I_n\rvert$, $\varepsilon_n$ y la cota $\varepsilon_nd\,p$ de la demostración. Compara $z^2$ con $\bar z$: ¿qué hace $\varepsilon_n$ en cada una?
>
> Cada pulsación divide el rectángulo actual en cuatro, calcula la integral sobre el borde de cada uno y se queda con el de mayor módulo (si empatan, con el que contiene a z*, que puedes mover). Compara una holomorfa con z̄.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-lab-3

El capítulo 7 necesita dos variantes. Una cambia el rectángulo por un triángulo; la otra deja que $f$ falle en un punto.

**Teorema 6.16** (Goursat para triángulos). Sea $f$ holomorfa en un abierto $\Omega$ y $T\subset\Omega$ un triángulo cerrado (con su interior). Entonces $\oint_{\partial T}f\,dz=0$.

**Demostración · [Teorema 6.16](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-goursat-triangulo).** Es la misma prueba con otra subdivisión. Los segmentos entre los puntos medios de los lados parten $T$ en cuatro triángulos semejantes a $T$ con razón $\tfrac12$; los lados interiores se recorren dos veces en sentidos opuestos, así que $I(T)=\sum_jI(T^{(j)})$ y alguno cumple $\lvert I\rvert\ge\lvert I(T)\rvert/4$. Repetido, da triángulos compactos anidados $T_n$ con $\lvert I(T_n)\rvert\ge4^{-n}\lvert I(T)\rvert$, diámetro $2^{-n}d$, perímetro $2^{-n}p$ y un punto común $z_0$. Los pasos 4 a 6 solo usan que $\lvert z-z_0\rvert\le d_n$ en $T_n$ y que su borde mide $p_n$: la parte lineal tiene primitiva y ML da $\lvert I(T_n)\rvert\le\varepsilon d_np_n$. Así $I(T)=0$. $\blacksquare$

∎

**Teorema 6.17** (Goursat con un punto excepcional). Sea $f$ continua en un abierto $\Omega$ y holomorfa en $\Omega\setminus\{w\}$. Entonces $\oint_{\partial R}f\,dz=0$ para todo rectángulo cerrado $R\subset\Omega$ y $\oint_{\partial T}f\,dz=0$ para todo triángulo cerrado $T\subset\Omega$.

**Demostración · [Teorema 6.17](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-goursat-excepcion).** Si $w$ no está en la figura, es Goursat. Si está, basta el caso en que es un vértice: rectas por $w$ paralelas a los ejes parten un rectángulo en a lo más cuatro con un vértice en $w$, y los segmentos de $w$ a los vértices parten un triángulo en a lo más tres; los lados comunes se cancelan. Sea $Q_\varepsilon$ el cuadrado de lado $\varepsilon$ (o el triángulo semejante de razón $\varepsilon$) con vértice en $w$. El resto de la figura se parte en dos rectángulos (o dos triángulos) que no contienen a $w$, con integral $0$ por Goursat, y los lados comunes con $Q_\varepsilon$ se cancelan: la integral sobre el borde es la de $\partial Q_\varepsilon$. Como $f$ es continua en un compacto, $\lvert f\rvert\le M$, y por ML $\lvert\oint_{\partial Q_\varepsilon}f\,dz\rvert\le M\,L(\partial Q_\varepsilon)\to0$ cuando $\varepsilon\to0$. $\blacksquare$

∎

## El teorema de Cauchy en un disco y la existencia de primitiva

Con Goursat se construye la primitiva, y de ella sale todo lo demás.

**Teorema 6.18** (teorema de Cauchy en un disco). Sea $f$ holomorfa en un disco abierto $D=D(a,\rho)$. Entonces $f$ tiene una primitiva $F$ holomorfa en $D$, y $\oint_\gamma f\,dz=0$ para todo camino cerrado $\gamma$ en $D$.

**Demostración · [Teorema 6.18](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-cauchy-disco).** Escribe $a=x_0+iy_0$ y $z=x+iy\in D$. El punto $x+iy_0$ está en $D$ porque $\lvert x-x_0\rvert\le\lvert z-a\rvert<\rho$. Define

$$
F(z)=\int_{[a,\,x+iy_0]}f\,dw+\int_{[x+iy_0,\,z]}f\,dw ,\tag{6.7}
$$

la integral por el camino horizontal y luego vertical (figura siguiente).

*Derivada en $y$.* La primera integral no depende de $y$ y la segunda es $\int_{y_0}^{y}f(x+is)\,i\,ds$. Por el teorema fundamental del cálculo, $\partial F/\partial y=i f(z)$, continua.

*Derivada en $x$.* El rectángulo de vértices $a$, $x+iy_0$, $z$, $x_0+iy$ está contenido en $D$: cada uno de sus puntos $p$ cumple $\lvert\operatorname{Re}p-x_0\rvert\le\lvert x-x_0\rvert$ y $\lvert\operatorname{Im}p-y_0\rvert\le\lvert y-y_0\rvert$, luego $\lvert p-a\rvert\le\lvert z-a\rvert<\rho$. Por Goursat la integral sobre su borde es $0$ (si es degenerado, es trivial), así que la integral por el camino «horizontal y vertical» es igual a la del camino «vertical y horizontal»:

$$
F(z)=\int_{[a,\,x_0+iy]}f\,dw+\int_{[x_0+iy,\,z]}f\,dw .
$$

Ahora la primera integral no depende de $x$ y la segunda es $\int_{x_0}^{x}f(s+iy)\,ds$, de modo que $\partial F/\partial x=f(z)$.

Las dos parciales son continuas y cumplen $F_y=iF_x$, que son las ecuaciones de Cauchy-Riemann; por el criterio de suficiencia del [cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html), $F$ es holomorfa y $F'=F_x=f$. Para el camino cerrado, la [Proposición 6.4](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-fundamental) da $0$. $\blacksquare$

∎

*Diagrama: **La primitiva en un disco.** Desde el centro $a$ hasta $z$ hay dos caminos con un solo giro: horizontal y luego vertical, o vertical y luego horizontal. El rectángulo que forman está en el disco y tiene integral $0$ por Goursat, así que las dos integrales coinciden. Variando $y$ en la primera se ve $F_y=if$; variando $x$ en la segunda, $F_x=f$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-diagrama-8))

**Observación 6.19** (Cauchy en un disco con un punto excepcional). Si $f$ es continua en $D$ y holomorfa en $D\setminus\{w\}$, la demostración anterior vale sin cambios: solo usó que $f$ es continua y que $\oint_{\partial R}f\,dz=0$ para los rectángulos $R\subset D$, y eso lo da el [Teorema 6.17](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-goursat-excepcion). Entonces $f$ tiene una primitiva holomorfa en $D$ y $\oint_\gamma f\,dz=0$ para todo camino cerrado $\gamma$ en $D$. El [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) lo usa para la fórmula integral y el [cap. 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html) para las singularidades evitables.

Un matiz sobre el alcance: el disco solo se usó para que los rectángulos de la demostración no salgan de la región. En una región cualquiera el mismo argumento da primitivas *locales* (cada punto tiene un disco en su dominio), y por eso $1/z$ las tiene en cada disco que no contiene el $0$ y no tiene una global: la obstrucción es la forma de la región, no la función. El [cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html) mide esa forma con los índices de la última sección.

> **Laboratorio interactivo: Recorre triángulos en una función continua que elijas y mira si todas las integrales dan cero: el teorema de Morera**
>
> Elige una función continua y arrastra los vértices de un triángulo, o pulsa «Probar 300 triángulos al azar» para lanzar muchos a la vez. La lectura da $\oint f\,dz$ sobre el borde, el conteo de triángulos con integral nula y el mayor valor absoluto. Prueba $z^2$, $e^z$, $\operatorname{sen}z$ y también $\bar z$, $\lvert z\rvert^2$, $\operatorname{Re}z$ y $\lvert z\rvert$: ¿para cuáles de ellas ningún triángulo rompe el cero?
>
> Arrastra los vértices del triángulo. La lectura da ∮ f dz sobre su borde. «Probar 300 triángulos» lanza triángulos al azar en el disco |z| ≤ 1,4: ¿alguno rompe el cero?
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-lab-4

## El teorema de Morera

La [Teorema 6.18](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-cauchy-disco) dice que holomorfa implica integrales nulas. El recíproco es el **teorema de Morera** (*Morera's theorem*) y da un criterio de holomorfía sin derivar nada.

**Teorema 6.20** (teorema de Morera). Sea $f$ continua en un abierto $\Omega$ y supón que $\oint_{\partial T}f\,dz=0$ para todo triángulo cerrado $T\subset\Omega$ (con su interior). Entonces $f$ es holomorfa en $\Omega$.

**Demostración · [Teorema 6.20](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-morera).** Basta probarlo en un disco $D\subset\Omega$ con centro $a$, porque ser holomorfa es una propiedad local. Define $F(z)=\int_{[a,z]}f\,dw$ para $z\in D$. Si $z$ y $z+h$ están en $D$, el triángulo de vértices $a$, $z$, $z+h$ está en $D$ (el disco es convexo), y la hipótesis da $\int_{[a,z]}+\int_{[z,z+h]}+\int_{[z+h,a]}=0$, es decir

$$
F(z+h)-F(z)=\int_{[z,z+h]}f\,dw .
$$

Como $\int_{[z,z+h]}dw=h$,

$$
\frac{F(z+h)-F(z)}h-f(z)=\frac1h\int_{[z,z+h]}\bigl(f(w)-f(z)\bigr)\,dw ,\tag{6.8}
$$

y por la estimación ML el módulo del lado derecho es a lo más $\sup_{w\in[z,z+h]}\lvert f(w)-f(z)\rvert$, que tiende a $0$ con $h$ por la continuidad de $f$. Entonces $F'=f$ en $D$. Así $F$ es holomorfa, y su derivada $f=F'$ también lo es, por el resultado del [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) según el cual toda derivada de una holomorfa es holomorfa. Ese resultado se prueba a partir de la fórmula integral de Cauchy, que solo usa el teorema de Cauchy en un disco: no hay círculo vicioso. $\blacksquare$

∎

*Diagrama: **Qué implica qué.** Goursat da la primitiva en un disco y, con ella, integrales nulas sobre todo camino cerrado, en particular sobre todo triángulo. Morera recorre la flecha inversa: integrales nulas sobre triángulos para una $f$ continua dan primitiva local, y entonces $f=F'$ es holomorfa (cap. 7). Abajo, los límites ($1/z$ sin primitiva, $\bar z$ continua con integral $2i\cdot$área) y lo que sigue: fórmula integral, Taylor, Liouville.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-diagrama-9))

Las hipótesis cuentan. $\bar z$ es continua pero $\oint_{\partial T}\bar z\,dz=2i\cdot\operatorname{Área}(T)\ne0$, y el laboratorio lo muestra con $\lvert z\rvert^2$ y $\operatorname{Re}z$. En cambio $1/z$ **sí** cumple la hipótesis en $\mathbb C\setminus\{0\}$: todo triángulo contenido en ese abierto, es decir, que no contiene al $0$, tiene integral nula por Goursat, y Morera dice que $1/z$ es holomorfa allí, que es verdad. Los triángulos que rodean al $0$ no están en el abierto, y por eso $\oint_{\lvert z\rvert=1}dz/z=2\pi i$ no contradice a Morera: la circunferencia no es un triángulo y el disco que encierra no cabe en $\mathbb C\setminus\{0\}$. Morera da primitivas locales, no globales.

**Ejemplo 6.21** (Morera con una integral que depende de z). Sea $F(z)=\int_0^1e^{zt}\,dt$. Es continua en $\mathbb C$: el integrando es continuo en $(z,t)$ y está acotado en los compactos. Para un triángulo cerrado $T$, por Fubini, $\oint_{\partial T}F\,dz=\int_0^1\bigl(\oint_{\partial T}e^{zt}\,dz\bigr)dt=0$, porque $z\mapsto e^{zt}$ es entera y vale Goursat para cada $t$. Por Morera, $F$ es entera, sin haber derivado nada. Su valor es $(e^z-1)/z$ si $z\ne0$ y $1$ si $z=0$.

Una aplicación más es el límite de holomorfas (ejercicio 7).

## El índice de un punto respecto de una curva

Para decir cuántas veces una curva «rodea» a un punto se usa la misma integral que dio $2\pi i$.

**Definición 6.22** (índice de una curva). Sea $\gamma$ una curva cerrada y $a\notin\gamma^*$. El **índice** o **número de vueltas** (*winding number*) de $\gamma$ respecto de $a$ es

$$
n(\gamma,a)=\frac1{2\pi i}\oint_\gamma\frac{dz}{z-a} .\tag{6.9}
$$

Por la [Proposición 6.11](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-circulo), una circunferencia recorrida una vez en sentido antihorario tiene índice $1$ respecto de su centro, y recorrida $k$ veces, $k$ (la integral es $k\cdot2\pi i$).

**Teorema 6.23** (el índice es un entero). Sea $\gamma:[\alpha,\beta]\to\mathbb C$ una curva cerrada. Entonces: (a) $n(\gamma,a)\in\mathbb Z$ para todo $a\notin\gamma^*$; (b) $n(\gamma,\cdot)$ es constante en cada componente conexa de $\mathbb C\setminus\gamma^*$; (c) $n(\gamma,a)=0$ en la componente no acotada.

**Demostración · [Teorema 6.23](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-indice-entero).** (a) Sea $h(t)=\int_\alpha^t\frac{\gamma'(s)}{\gamma(s)-a}\,ds$, continua y derivable salvo en finitos puntos, con $h'=\gamma'/(\gamma-a)$. La función $g(t)=e^{-h(t)}(\gamma(t)-a)$ es continua y, salvo en finitos puntos, $g'=e^{-h}\bigl(-h'(\gamma-a)+\gamma'\bigr)=0$. Una función continua con derivada nula salvo en finitos puntos es constante (se aplica el teorema fundamental del cálculo en cada trozo), luego $g(\beta)=g(\alpha)$: $e^{-h(\beta)}(\gamma(\beta)-a)=\gamma(\alpha)-a$. Como $\gamma(\beta)=\gamma(\alpha)\ne a$, queda $e^{h(\beta)}=1$, es decir $h(\beta)\in2\pi i\mathbb Z$, y $n(\gamma,a)=h(\beta)/2\pi i\in\mathbb Z$.

(b) Sea $a_0\notin\gamma^*$ y $\delta=\operatorname{dist}(a_0,\gamma^*)>0$. Si $\lvert a-a_0\rvert<\delta/2$, para $z\in\gamma^*$ se tiene $\lvert z-a\rvert>\delta/2$ y

$$
\Bigl|\frac1{z-a}-\frac1{z-a_0}\Bigr|=\frac{\lvert a-a_0\rvert}{\lvert z-a\rvert\lvert z-a_0\rvert}\le\frac{2\lvert a-a_0\rvert}{\delta^2}.
$$

Por la estimación ML, $\lvert n(\gamma,a)-n(\gamma,a_0)\rvert\le\frac{L(\gamma)}{2\pi}\cdot\frac{2\lvert a-a_0\rvert}{\delta^2}\to0$: el índice es continuo. Una función continua con valores enteros es constante en cada conjunto conexo por caminos (por el teorema del valor intermedio a lo largo de un camino), y las componentes de un abierto lo son.

(c) Sea $\gamma^*\subset D(0,\rho)$. Si $\lvert a\rvert>\rho+L(\gamma)/2\pi$, entonces $\lvert z-a\rvert\ge\lvert a\rvert-\rho$ en $\gamma^*$ y, por ML, $\lvert n(\gamma,a)\rvert\le L(\gamma)/\bigl(2\pi(\lvert a\rvert-\rho)\bigr)<1$; siendo un entero, es $0$. Esos $a$ forman parte de la componente no acotada, porque $\{\lvert a\rvert>\rho\}$ es conexo y no toca a $\gamma^*$. $\blacksquare$

∎

Hay una lectura geométrica. La parte real de $h(\beta)$ es $\ln\lvert\gamma(\beta)-a\rvert-\ln\lvert\gamma(\alpha)-a\rvert=0$, así que lo que queda es la parte imaginaria: el **cambio total del argumento** de $\gamma(t)-a$ dividido entre $2\pi$. El índice cuenta las vueltas que da el vector que va de $a$ a la curva. Para una curva simple (sin autointersecciones) el teorema de la curva de Jordan (*Jordan curve theorem*: una curva cerrada simple separa el plano en un interior y un exterior), que se enuncia sin demostrar, dice que el índice vale $\pm1$ adentro y $0$ afuera.

*Diagrama: **El índice de un caracol.** Una curva con un lazo interior, orientada en sentido antihorario: el exterior tiene índice $0$, la zona entre los lazos $1$ y el lazo interior $2$. A la derecha, el método del rayo: desde $a$ se traza un rayo y se cuentan los cruces con la curva, $+1$ hacia arriba y $-1$ hacia abajo; aquí dos cruces hacia arriba dan $n=2$. Abajo, las tres propiedades del teorema.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-diagrama-10))

El **método del rayo** cuenta el índice sin integrar. Desde $a$ se traza un rayo horizontal hacia la derecha que no pase por un vértice de la curva ni la roce. Cada cruce suma $+1$ si la curva lo atraviesa hacia arriba (en sentido antihorario alrededor de $a$) y $-1$ si hacia abajo; el total es $n(\gamma,a)$. Funciona porque el argumento de $\gamma(t)-a$ pasa por $0$ módulo $2\pi$ justo cuando la curva cruza el rayo, y el cambio total del argumento, dividido entre $2\pi$, es el número neto de esos cruces.

> **Laboratorio interactivo: El índice: dibuja una curva enredada y mira el número de vueltas alrededor de cada punto del plano**
>
> Elige una curva (un caracol, dos vueltas, una figura de ocho, un pentagrama) o dibuja la tuya, y arrastra el punto $a$. El plano se colorea por el índice: azul si es positivo, naranja si es negativo, más oscuro cuanto mayor es su módulo. La lectura compara el conteo con la integral numérica $\oint dz/(z-a)=2\pi i\,n$. Invierte el sentido y mira cambiar todos los signos.
>
> Arrastra el punto negro a (o usa los deslizadores) y mira cómo el índice cambia solo al cruzar la curva. Pulsa «Dibujar» y traza con el dedo o el ratón una curva enredada: se cierra sola al soltar.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#06-lab-5

> **En la práctica.** **Dónde vive todo esto hoy.** Las integrales de contorno se calculan con arreglos de `numpy` de tipo `complex128`: parametrizar es crear el arreglo `z`, derivar es multiplicar por `1j * r * exp(1j * theta)` y integrar es una suma ponderada; en circunferencias y funciones analíticas la regla del trapecio converge geométricamente, un hecho que prueba el [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) y que es la base de los métodos numéricos de Cauchy (derivadas y funciones de matrices por integrales de contorno). `scipy.integrate.quad` integra funciones reales, así que con complejos hay que separar parte real e imaginaria; `mpmath.quad` acepta una lista de puntos complejos e integra por los segmentos que los unen. Con SymPy se comprueba una primitiva derivando. Y los asistentes de demostración (*proof assistants*, programas que comprueban demostraciones paso a paso) formalizan este capítulo: en la biblioteca `mathlib` de Lean la integral sobre una circunferencia es `circleIntegral` (con la notación `∮ z in C(c, R), f z`), `circleIntegral.integral_sub_inv_of_mem_ball` es $\oint dz/(z-w)=2\pi i$ y `Complex.integral_boundary_rect_eq_zero_of_differentiableOn` es el teorema de Goursat para rectángulos.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Calcula $\int_\gamma z^2\,dz$ con $\gamma(t)=t+it^2$, $0\le t\le1$, y comprueba que coincide con la integral por el segmento recto de $0$ a $1+i$.

**Pista.** $z^2$ tiene primitiva $z^3/3$: solo cuentan los extremos $0$ y $\gamma(1)=1+i$.

**Solución.** Por la [Proposición 6.4](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-fundamental), el valor es $\tfrac13(1+i)^3-0=\tfrac13(1+i)(2i)=\tfrac13(-2+2i)=-0{,}666667+0{,}666667\,i$. Por el segmento, $z=(1+i)t$ y $z^2dz=(1+i)^3t^2dt$, con integral $(1+i)^3/3$: el mismo número.

**Ejercicio 6.2** ★☆☆. Acota con ML la integral $\oint_{\lvert z\rvert=3}\dfrac{dz}{z^2-1}$.

**Pista.** En $\lvert z\rvert=3$ se cumple $\lvert z^2-1\rvert\ge\lvert z\rvert^2-1$.

**Solución.** $\lvert z^2-1\rvert\ge9-1=8$, así que $M=1/8$; $L=6\pi$. La cota es $6\pi/8=3\pi/4=2{,}356194$. (La integral vale en realidad $0$, como se verá con residuos en el [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html).)

**Ejercicio 6.3** ★☆☆. Calcula $\oint_{\lvert z-1\rvert=r}\dfrac{dz}{z}$ para $r=\tfrac12$ y para $r=2$.

**Pista.** ¿Está el $0$ dentro de la circunferencia? Dentro, la curva rodea el $0$ una vez.

**Solución.** El centro es $1$. Para $r=\tfrac12$ el $0$ queda afuera (está a distancia $1$ del centro), $1/z$ es holomorfa en un disco que contiene la circunferencia y la integral es $0$ por el [Teorema 6.18](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-cauchy-disco). Para $r=2$ el $0$ queda adentro: el índice es $1$ y la integral es $2\pi i$.

**Ejercicio 6.4** ★★☆. Prueba que si $f$ es continua en $\Omega$ y tiene primitiva ahí, entonces $\oint_\gamma f\,dz=0$ para todo camino cerrado de $\Omega$. Deduce que $1/z$ no tiene primitiva en el anillo $\tfrac12<\lvert z\rvert<2$.

**Pista.** Es la [Proposición 6.4](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-fundamental). Para el anillo, integra sobre la circunferencia unidad.

**Solución.** Si $F'=f$, entonces $\oint_\gamma f\,dz=F(\gamma(b))-F(\gamma(a))=0$ porque los extremos coinciden. En el anillo, la circunferencia unidad $\lvert z\rvert=1$ está contenida y $\oint dz/z=2\pi i\ne0$ por la [Proposición 6.11](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-circulo): no hay primitiva.

**Ejercicio 6.5** ★★☆. Calcula $\oint_{\partial T}\lvert z\rvert^2\,dz$ para el triángulo $T$ de vértices $0$, $1$, $i$ y concluye que $\lvert z\rvert^2$ no es holomorfa.

**Pista.** Tres lados: $[0,1]$, $[1,i]$ e $[i,0]$. En el segundo, $z=1+t(i-1)$ y $\lvert z\rvert^2=1-2t+2t^2$.

**Solución.** En $[0,1]$: $\int_0^1x^2\,dx=\tfrac13$. En $[1,i]$: $(i-1)\int_0^1(1-2t+2t^2)\,dt=\tfrac23(i-1)$. En $[i,0]$, $z=i(1-t)$, $dz=-i\,dt$: $-i\int_0^1(1-t)^2\,dt=-\tfrac i3$. Suma: $\tfrac13-\tfrac23+\tfrac23i-\tfrac13i=\tfrac{-1+i}3\ne0$. Si $\lvert z\rvert^2$ fuera holomorfa, el [Teorema 6.16](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-goursat-triangulo) daría $0$: no lo es.

**Ejercicio 6.6** ★★☆. Calcula $n(\gamma,0)$ y $n(\gamma,2)$ para $\gamma(t)=e^{2it}$, $0\le t\le3\pi$. Después prueba que, si $a$ está a distancia al menos $d$ de $\gamma^*$, entonces $\lvert n(\gamma,a)\rvert\le L(\gamma)/(2\pi d)$.

**Pista.** La curva da tres vueltas a la circunferencia unidad. La cota es una estimación ML de $\oint dz/(z-a)$.

**Solución.** En $[0,3\pi]$ el argumento crece $6\pi$, luego $n(\gamma,0)=3$ (también, $\oint_\gamma dz/z=\int_0^{3\pi}2i\,dt=6\pi i$). El punto $2$ está fuera del disco unidad, en la componente no acotada: $n(\gamma,2)=0$. Para la cota, $\lvert1/(z-a)\rvert\le1/d$ en $\gamma^*$, y ML da $\lvert\oint dz/(z-a)\rvert\le L/d$; se divide entre $2\pi$.

**Ejercicio 6.7** ★★☆. Usa Morera para probar que si $f_n$ son holomorfas en $\Omega$ y $f_n\to f$ uniformemente en $\Omega$, entonces $f$ es holomorfa.

**Pista.** $f$ es continua (límite uniforme de continuas). Para un triángulo $T\subset\Omega$, $\oint_{\partial T}f_n\,dz=0$; pasa al límite con ML.

**Solución.** El límite uniforme de funciones continuas es continuo. Para un triángulo cerrado $T\subset\Omega$ con perímetro $p$, $\lvert\oint_{\partial T}f\,dz\rvert=\lvert\oint_{\partial T}(f-f_n)\,dz\rvert\le p\,\sup\lvert f-f_n\rvert\to0$, porque $\oint_{\partial T}f_n\,dz=0$ por el [Teorema 6.16](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-goursat-triangulo). Así $\oint_{\partial T}f\,dz=0$ para todo $T$ y por Morera $f$ es holomorfa. (Es el teorema de Weierstrass del cap. 7.)

**Ejercicio 6.8** ★★☆. Comprueba por cálculo directo que $\oint_{\partial T}\bar z\,dz=2i\cdot\operatorname{Área}(T)$ para el triángulo de vértices $0$, $1$, $i$.

**Pista.** Tres lados: $[0,1]$, $[1,i]$ e $[i,0]$. En el segundo, $z=1+t(i-1)$.

**Solución.** En $[0,1]$: $\int_0^1x\,dx=\tfrac12$. En $[1,i]$, $z=1+t(i-1)$ y $\bar z\,dz=(1-t-it)(-1+i)\,dt=\bigl((-1+2t)+i\bigr)dt$, con integral $i$. En $[i,0]$, $z=i(1-t)$ y $\bar z\,dz=-(1-t)\,dt$, con integral $-\tfrac12$. Suma: $\tfrac12+i-\tfrac12=i=2i\cdot\tfrac12$, y el área es $\tfrac12$.

**Ejercicio 6.9** ★★★. Prueba que $F(z)=\int_0^1\cos(zt)\,dt$ es entera, con Morera y Fubini como en el ejemplo [Ejemplo 6.21](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-morera-ejemplo), y calcula $F(z)$.

**Pista.** Para cada $t$, $z\mapsto\cos(zt)$ es entera. La integral en $t$ se calcula con la primitiva $\operatorname{sen}(zt)/z$.

**Solución.** $F$ es continua porque el integrando lo es en $(z,t)$ y está acotado en los compactos. Para un triángulo $T$, $\oint_{\partial T}F\,dz=\int_0^1\oint_{\partial T}\cos(zt)\,dz\,dt=0$ por Fubini y el [Teorema 6.16](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-goursat-triangulo); por Morera $F$ es entera. Para $z\ne0$, $F(z)=\bigl[\operatorname{sen}(zt)/z\bigr]_0^1=\operatorname{sen}z/z$, y $F(0)=1$.

**Ejercicio 6.10** ★★★. Prueba que no existe una función continua $L$ en $\mathbb C\setminus\{0\}$ con $e^{L(z)}=z$ (una rama continua del logaritmo).

**Pista.** Supón que existe y prueba que $L'=1/z$; luego usa el [Corolario 6.12](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-sin-primitiva).

**Solución.** Si $L$ existe, para $z,w\ne0$ con $u=L(w)$, $v=L(z)$: $\dfrac{L(w)-L(z)}{w-z}=\dfrac{u-v}{e^u-e^v}$. Cuando $w\to z$, $u\to v$ por la continuidad de $L$, y $u\ne v$ (porque $e^u\ne e^v$), así que el cociente tiende a $1/(e^v)'=1/e^v=1/z$. Entonces $L$ es una primitiva de $1/z$ en $\mathbb C\setminus\{0\}$, lo que contradice el [Corolario 6.12](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html#vc06-sin-primitiva). Esa es la razón de los cortes de rama del [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html).

## Con la IA

### Prompt para la IA: Ponme a prueba con Goursat

```
Te voy a explicar con mis palabras la demostración del teorema de Goursat. Detén cada paso y pregúntame de dónde sale: el factor $1/4$ de la subdivisión, por qué los lados interiores se cancelan, dónde entra la compacidad y dónde la derivabilidad en un punto. Si me salto un paso, dímelo sin darme la demostración.
```

### Prompt para la IA: Inventa integrales sobre contornos

```
Dame cinco integrales $\oint_\gamma f\,dz$ con $f$ y $\gamma$ distintas (algunas con la función holomorfa en todo el disco, otras con un polo adentro, otras con $\bar z$) y yo diré cuáles dan cero y por qué, y cuáles no. Revisa mi razonamiento y pídeme el valor cuando no sea cero.
```

## La idea clave

La integral compleja suma $f(z)\,dz$ a lo largo de un camino, y su valor solo depende de la parametrización a través de su orientación. Con $1/z$ la integral sobre una circunferencia da $2\pi i$ para todo radio (no hay primitiva) y con $\bar z$ depende del camino; para una holomorfa, Goursat, por bisección, anula la integral sobre un rectángulo, y de ahí sale la primitiva en un disco y el teorema de Cauchy. Morera es la recíproca, y el índice mide cuántas vueltas da una curva alrededor de un punto. **La integral de una función holomorfa sobre un camino cerrado es cero si dentro no hay singularidades.**

## Pruébate

### Pruébate

- **¿Por qué la integral de contorno no depende de la parametrización?**
  Respuesta: Porque si $\tilde\gamma=\gamma\circ\varphi$ con $\varphi$ creciente y $C^1$, la regla de la cadena y el cambio de variable $t=\varphi(s)$ devuelven la misma integral; solo cambia de signo si se invierte el sentido.
- **¿Qué dice la estimación ML y para qué sirve?**
  Respuesta: Que $\lvert\int_\gamma f\,dz\rvert\le M\,L(\gamma)$ si $\lvert f\rvert\le M$ en $\gamma^*$; sirve para probar que integrales tienden a cero, como las de los arcos grandes.
- **¿Por qué $1/z$ no tiene primitiva en $\mathbb C\setminus\{0\}$?**
  Respuesta: Porque $\oint_{\lvert z\rvert=r}dz/z=2\pi i\ne0$, y con primitiva toda integral sobre una curva cerrada sería $0$.
- **¿Qué se necesita de $f$ en el teorema de Goursat y qué no?**
  Respuesta: Basta que sea derivable en cada punto del rectángulo; no se pide que $f'$ sea continua, y por eso no es circular con el cap. 7.
- **¿Qué afirma Morera y cómo se usa?**
  Respuesta: Que una función continua con integral nula sobre todo triángulo es holomorfa; sirve, por ejemplo, para probar que un límite uniforme de holomorfas es holomorfa.
- **¿Por qué el índice es un entero?**
  Respuesta: Porque $e^{-h}(\gamma-a)$ es constante, con $h=\int\gamma'/(\gamma-a)$, y como $\gamma$ es cerrada queda $e^{h(\beta)}=1$, es decir $h(\beta)\in2\pi i\mathbb Z$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué la demostración del teorema de la curva de Jordan es tan difícil, aun para curvas muy sencillas, y qué caminos existen para probarlo?
   Pista: busca «Jordan curve theorem proof».
2. ¿Cómo se define la integral $\int f\,d\gamma$ para caminos que solo son continuos y de variación acotada (integral de Riemann-Stieltjes)?
   Pista: busca «Riemann-Stieltjes integral rectifiable curve».
3. ¿Qué es una forma diferencial cerrada y una exacta, y qué mide la cohomología de de Rham de $\mathbb C\setminus\{0\}$?
   Pista: busca «de Rham cohomology punctured plane».
4. ¿Qué reglas de relleno (*fill rules*) usan SVG (*Scalable Vector Graphics*, gráficos vectoriales) y Canvas, y cómo se relacionan con el índice de una curva?
   Pista: busca «SVG fill-rule nonzero evenodd winding number».
5. ¿Por qué la regla del trapecio converge tan rápido para funciones periódicas y analíticas?
   Pista: busca «trapezoidal rule periodic analytic functions exponential convergence».

## Para saber más

### Para saber más

- [Cauchy's integral theorem](https://en.wikipedia.org/wiki/Cauchy%27s_integral_theorem) · el teorema de Cauchy, la versión de Goursat y sus variantes, en inglés
- [Contour integration](https://en.wikipedia.org/wiki/Contour_integration) · integrales de contorno, parametrización y la estimación ML, en inglés
- [Morera's theorem](https://en.wikipedia.org/wiki/Morera%27s_theorem) · el recíproco del teorema de Cauchy y sus usos, en inglés
- [Winding number](https://en.wikipedia.org/wiki/Winding_number) · el índice de una curva, en inglés
- [Jordan curve theorem](https://en.wikipedia.org/wiki/Jordan_curve_theorem) · la curva cerrada simple y su interior, en inglés
- [Line integral](https://en.wikipedia.org/wiki/Line_integral) · integrales de línea y su relación con el teorema de Green, en inglés
- [mpmath: numerical integration](https://mpmath.org/doc/current/calculus/integration.html) · quad con puntos complejos, en inglés
- [numpy.trapezoid](https://numpy.org/doc/stable/reference/generated/numpy.trapezoid.html) · la regla del trapecio en NumPy, en inglés
- [mathlib: circle integrals](https://leanprover-community.github.io/mathlib4_docs/Mathlib/MeasureTheory/Integral/CircleIntegral.html) · la integral sobre circunferencias formalizada en Lean, en inglés

---

# La fórmula integral de Cauchy y sus consecuencias

*Una función holomorfa en un disco queda atada a lo que vale en su borde: la fórmula integral de Cauchy (Cauchy integral formula) reconstruye f(z) en cualquier punto de adentro con una integral sobre la circunferencia. De ahí sale la rigidez de la teoría, y el capítulo la explora con preguntas que cada laboratorio deja probar antes de dar la respuesta. ¿Cuántas veces se puede derivar una función holomorfa, y es igual a su serie de Taylor? ¿Puede una función derivable en todo el plano quedarse por debajo de un tope? ¿Puede su módulo tener una cima en el interior de un disco? ¿Cuánto puede alejar un punto de su sitio una función del disco en sí mismo? ¿Qué pasa con el límite uniforme de funciones holomorfas?*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [capítulo 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html) dejó el teorema de Cauchy: la integral de una función holomorfa sobre un camino cerrado de un disco vale cero. Este capítulo lo usa una vez más, con una función auxiliar muy sencilla, y de ese único uso sale lo más fuerte de la teoría. Las preguntas que lo guían: ¿cuántas veces se puede derivar una función holomorfa?, ¿se parece a su serie de Taylor?, ¿puede quedarse por debajo de un tope en todo el plano?, ¿puede su módulo tener una cima en el interior de un disco? En los reales las respuestas son otras, y eso es lo que hace de la variable compleja una teoría tan rígida.

Las figuras y los laboratorios usan el coloreado de dominio del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html): el tono es el argumento de $f(z)$, el brillo en anillos es el módulo (cada anillo duplica el módulo) y un cero de orden $n$ es un punto donde los colores dan $n$ vueltas antihorarias.

## La fórmula integral de Cauchy

> **Imagínalo así.** En una habitación donde la temperatura ya se estabilizó, basta medir las paredes para saber la temperatura en cada punto del aire: nadie puede «inventar» un valor adentro. La fórmula de Cauchy es la receta exacta para una función holomorfa: el valor en un punto del interior es un promedio de los valores del borde, con un peso que depende de la posición del punto.

Se necesita primero un resultado técnico: el teorema de Cauchy del cap. 6 sigue valiendo si la función falla en **un punto**, siempre que siga siendo continua.

**Lema 7.1** (Cauchy con un punto excepcional). Sea $D$ un disco, $z\in D$ y $g:D\to\mathbb C$ continua en $D$ y holomorfa en $D\setminus\{z\}$. Entonces $\oint_\sigma g\,dw=0$ para todo camino cerrado $\sigma$ en $D$.

La idea: un triángulo que no toca a $z$ se resuelve con Goursat; uno que lo toca se corta en pedazos, y el pedazo que contiene a $z$ se puede hacer tan chico que su integral se pierde, porque $g$ es acotada.

**Demostración · [Lema 7.1](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-excepcion).** Es la observación sobre el punto excepcional del [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html): Goursat da $\oint_{\partial R}g=0$ en todo rectángulo $R\subset D$ aunque contenga a $z$, porque $g$ es continua y el pedazo que lo contiene se achica hasta que su integral se pierde; con eso la primitiva se construye como allí, y de la primitiva sale $\oint_\sigma g=0$. $\blacksquare$

∎

**Teorema 7.2** (fórmula integral de Cauchy). Sea $f$ holomorfa en un abierto $\Omega$, sea $\overline D(a,R)\subset\Omega$ y sea $\gamma$ la circunferencia $\lvert w-a\rvert=R$ recorrida una vez en sentido antihorario. Para todo $z$ con $\lvert z-a\rvert<R$,

$$
f(z)=\frac1{2\pi i}\oint_\gamma\frac{f(w)}{w-z}\,dw .\tag{7.1}
$$

La **fórmula integral de Cauchy** (*Cauchy integral formula*) se prueba así: la función $(f(w)-f(z))/(w-z)$ no es holomorfa en $z$, pero sí continua allí; su integral es cero por el lema, y lo que queda es $f(z)$ por la integral de $1/(w-z)$, que es $2\pi i$.

**Demostración · [Teorema 7.2](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-cauchy).** Como $\overline D(a,R)$ es compacto y $\Omega$ es abierto, hay un $R'>R$ con $D=D(a,R')\subset\Omega$. Fija $z$ con $\lvert z-a\rvert<R$ y define en $D$

$$
g(w)=\frac{f(w)-f(z)}{w-z}\quad(w\ne z),\qquad g(z)=f'(z).
$$

Es continua en $D$ (la derivada es el límite del cociente) y holomorfa fuera de $z$. Por el [Lema 7.1](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-excepcion), $\oint_\gamma g\,dw=0$, es decir $\oint_\gamma\frac{f(w)}{w-z}dw=f(z)\oint_\gamma\frac{dw}{w-z}$. El índice $n(\gamma,z)=\frac1{2\pi i}\oint_\gamma\frac{dw}{w-z}$ es entero y continuo en $z$ (cap. 6), luego constante en el disco conexo $D(a,R)$, y en $z=a$ vale $\frac1{2\pi i}\int_0^{2\pi}\frac{iRe^{it}}{Re^{it}}dt=1$. Entonces $\oint_\gamma\frac{f(w)}{w-z}dw=2\pi i\,f(z)$. $\blacksquare$

∎

**Observación 7.3** (Cualquier camino cerrado del disco). La misma demostración, con un camino cerrado $\sigma$ cualquiera de $D$ en lugar de $\gamma$, da $n(\sigma,z)\,f(z)=\frac1{2\pi i}\oint_\sigma\frac{f(w)}{w-z}dw$ para $z\notin\sigma$. El [cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html) lo prueba en regiones cualesquiera.

**Observación 7.4** (La galería). $e^z$ (entró en los [cap. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html) y [5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html)) es la función entera de periodo $2\pi i$ con la que se comprueba la fórmula: con $z_0=0{,}5$, $f(z_0)=e^{0{,}5}=1{,}648721$. Su contraejemplo es $\bar z$ (cap. 2), que no es holomorfa en ningún punto y a la que la fórmula no sirve: $\oint_{\lvert z\rvert=1}\bar z\,dz=2\pi i$.

*Diagrama: **La fórmula integral de Cauchy.** A la izquierda, un disco con su borde $\gamma$ recorrido en sentido antihorario, un punto $z_0$ adentro y cuatro puntos $w_k$ del borde unidos a $z_0$. A la derecha, el coloreado de dominio de $e^z$: el anillo exterior son los valores en el borde y el disco de adentro se reconstruye solo con la integral, sin usar la función en el interior.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-diagrama-1))

Al parametrizar $w=a+Re^{it}$, con $dw=iRe^{it}dt$, la fórmula se lee como un promedio:

$$
f(z)=\frac1{2\pi}\int_0^{2\pi}f\bigl(a+Re^{it}\bigr)\,\frac{Re^{it}}{a+Re^{it}-z}\,dt .\tag{7.2}
$$

El peso $Re^{it}/(w-z)$ crece cuando $z$ se acerca al punto $w$ del borde. Lo importante es la dirección de la flecha: los valores en $\gamma$ **determinan** los de adentro. En el laboratorio 1, cambiar el borde cambia el disco entero.

> **Laboratorio interactivo: Cambia los valores de una función en el borde de un disco y mira cómo cambia todo el interior**
>
> Elige la función $f$ cuyos valores se toman en la circunferencia unidad y súmale al borde un término $\varepsilon w^k$. El anillo exterior pinta los valores del borde; el disco pinta $F(z)=\frac1{2\pi i}\oint g(w)/(w-z)\,dw$, lo que la fórmula de Cauchy reconstruye con ellos. Arrastra $z_0$ y compara $F(z_0)$ con $f(z_0)$. Prueba $k$ de $-2$ a $3$ y mira qué cambia en el interior y qué dice la lectura del borde.
>
> El anillo exterior son los valores del borde (los que tú cambias); el disco es lo que la fórmula de Cauchy reconstruye con ellos. Arrastra el punto z₀ con el ratón o el dedo, o usa los deslizadores. Colores: tono = argumento, anillos de brillo = duplicar el módulo, como en el [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html).
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-lab-1

La fórmula también es un algoritmo. Si se reemplaza la integral por la **regla del trapecio** (*trapezoidal rule*) con $N$ puntos igualmente repartidos, $w_k=a+Re^{2\pi ik/N}$, queda

$$
f(z)\approx\frac1N\sum_{k=0}^{N-1}f(w_k)\,\frac{w_k-a}{w_k-z} ,\tag{7.3}
$$

porque $dw=i(w-a)\,dt$ y $dt=2\pi/N$ entre nodos.

> **Laboratorio interactivo: Con N puntos del borde, calcula f(z₀) con la fórmula de Cauchy y mira el error caer al subir N**
>
> Elige $f$, el número de puntos $N$ (de $2$ a $64$), el radio $r$ del círculo y la posición de $z_0$ (arrástralo). La gráfica de la derecha, en escala logarítmica, dibuja el error para cada $N$ y la curva punteada $(\lvert z_0\rvert/r)^N$. Con $f=e^z$, $z_0=0{,}5$ y $r=1$ los errores son $1{,}19$; $0{,}156$; $6{,}49\cdot10^{-3}$; $2{,}52\cdot10^{-5}$ y $3{,}84\cdot10^{-10}$ con $N=2,4,8,16,32$. Acerca $z_0$ al círculo y mira cómo se frena la caída; elige $\bar z$ o $1/z$ y mira que no hay caída.
>
> La fórmula de Cauchy se calcula con N puntos del círculo: f(z₀) ≈ (1/N)·Σ f(wₖ)·wₖ/(wₖ − z₀), con wₖ = r·e^(2πik/N). Arrastra z₀ en el plano; a la derecha, el error de la estimación para cada N.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-lab-2

Que el error caiga tan rápido tiene una causa exacta, que se calcula con el desarrollo de $f$ y la serie geométrica.

**Proposición 7.5** (el error de la regla del trapecio). Sea $f(w)=\sum_{n\ge0}c_nw^n$ holomorfa en un disco que contiene a $\overline D(0,r)$, $\lvert z\rvert<r$ y $q=z/r$. La regla [(7.3)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-trapecio) con $a=0$ y radio $r$ vale

$$
T_N=\frac1{1-q^N}\sum_{n\ge0}c_nr^n\,q^{\,n\bmod N},\qquad T_N-f(z)=\frac{q^Nf(z)+\sum_{n\ge N}c_nr^n\bigl(q^{\,n\bmod N}-q^n\bigr)}{1-q^N}.\tag{7.4}
$$

**Demostración · [Proposición 7.5](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-error-trapecio).** Con $w=re^{2\pi ik/N}$, $\frac{w}{w-z}=\sum_{j\ge0}(z/w)^j$ (converge, pues $\lvert z/w\rvert<1$), de modo que $T_N=\sum_nc_n\sum_{j\ge0}z^j\,\frac1N\sum_kw_k^{\,n-j}$. La suma $\frac1N\sum_kw_k^{m}$ vale $r^m$ si $N$ divide a $m$ y $0$ si no (suma de una progresión geométrica de raíces de la unidad). Entonces solo cuentan los $j\equiv n\pmod N$, $j\ge0$, que son $j=(n\bmod N)+sN$, $s\ge0$, y $\sum_s z^{j}r^{n-j}=r^n\,q^{\,n\bmod N}/(1-q^N)$. La segunda igualdad sale de restar $f(z)=\sum c_nr^nq^n$. $\blacksquare$

∎

Para $e^z$, $z=0{,}5$, $r=1$ y $N=8$, el término principal $q^Nf(z)=0{,}5^8\cdot1{,}648721=0{,}00644$ explica casi todo el error medido, $0{,}00649$: el resto son los coeficientes $c_n=1/n!$ con $n\ge N$. El error baja como $(\lvert z\rvert/r)^N$: **geométricamente**, y es más lento cuanto más cerca del borde está $z$.

### Práctica (en la terminal): Evalúa f(z₀) con la fórmula de Cauchy y compara con el valor directo

Vas a calcular con NumPy $e^{0{,}5}$, sus derivadas y los coeficientes de Taylor de $e^z$ solo con valores de $e^z$ sobre la circunferencia unidad, y a ver qué pasa con una función que no es holomorfa. Trabaja en la carpeta `compleja` del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), con el entorno activado:

```
# Windows
cd $HOME\compleja
.venv\Scripts\activate

# macOS y Linux
cd ~/compleja
source .venv/bin/activate
```

1. Guarda este programa como `formula_cauchy.py` y ejecútalo con `python formula_cauchy.py`.

```
"""Fórmula integral de Cauchy con la regla del trapecio: f(z0), derivadas y coeficientes de Taylor.

Uso: python formula_cauchy.py
"""
import numpy as np
import matplotlib.pyplot as plt
from math import factorial

def nodos(N, c=0.0, r=1.0):
    """N puntos igualmente repartidos de la circunferencia |w - c| = r."""
    return c + r * np.exp(2j * np.pi * np.arange(N) / N)

def cauchy(f, z0, N, c=0.0, r=1.0, n=0):
    """f^(n)(z0) = n!/(2πi) ∮ f(w)/(w - z0)^(n+1) dw. Con w = c + r e^(iθ), dw = i (w - c) dθ,
    la integral es n! por el promedio de f(w) (w - c)/(w - z0)^(n+1) sobre los N nodos."""
    w = nodos(N, c, r)
    return factorial(n) * np.mean(f(w) * (w - c) / (w - z0) ** (n + 1))

f, z0 = np.exp, 0.5
exacto = f(z0)

print(f"f = exp, z0 = {z0}, circunferencia |w| = 1; valor directo {exacto:.12f}")
print(" N   estimación       error      0.5^N * f(z0)")
Ns = np.arange(1, 65)
errores = []
for N in Ns:
    errores.append(abs(cauchy(f, z0, N) - exacto))
    if N in (2, 4, 8, 16, 32):
        print(f"{N:2d}   {cauchy(f, z0, N).real:.9f}   {errores[-1]:.2e}   {z0**N * exacto:.2e}")

print("\nDerivadas de e^z en z0 = 0.5 con N = 64 (todas valen e^0.5):")
for n in range(4):
    print(f"n = {n}: {cauchy(f, z0, 64, n=n).real:.10f}")

print("\nCoeficientes de Taylor de e^z en 0 con la FFT (N = 64) y 1/n!:")
c = np.fft.fft(f(nodos(64))) / 64
for n in range(6):
    print(f"c_{n} = {c[n].real:.10f}   1/{n}! = {1 / factorial(n):.10f}")

print("\nContraejemplo: conj(w) no es holomorfa, N = 64, z0 = 0.5")
print(f"estimación {cauchy(np.conj, z0, 64):.6f}   conj(z0) = {np.conj(z0):.6f}")

plt.semilogy(Ns, np.maximum(errores, 1e-17), "o-", label="error de la regla del trapecio")
plt.semilogy(Ns, z0 ** Ns * exacto, "--", label="|z0|^N · |f(z0)|")
plt.xlabel("N, puntos del borde")
plt.ylabel("error")
plt.legend()
plt.savefig("formula_cauchy.png")
plt.show()
```

2. Cambia `z0` a `0.9` y vuelve a correrlo. En esta máquina, con `z0 = 0.5`, la salida fue:

```
f = exp, z0 = 0.5, circunferencia |w| = 1; valor directo 1.648721270700
 N   estimación       error      0.5^N * f(z0)
 2   2.840908309   1.19e+00   4.12e-01
 4   1.804869274   1.56e-01   1.03e-01
 8   1.655213096   6.49e-03   6.44e-03
16   1.648746429   2.52e-05   2.52e-05
32   1.648721271   3.84e-10   3.84e-10

Derivadas de e^z en z0 = 0.5 con N = 64 (todas valen e^0.5):
n = 0: 1.6487212707
n = 1: 1.6487212707
n = 2: 1.6487212707
n = 3: 1.6487212707

Coeficientes de Taylor de e^z en 0 con la FFT (N = 64) y 1/n!:
c_0 = 1.0000000000   1/0! = 1.0000000000
c_1 = 1.0000000000   1/1! = 1.0000000000
c_2 = 0.5000000000   1/2! = 0.5000000000
c_3 = 0.1666666667   1/3! = 0.1666666667
c_4 = 0.0416666667   1/4! = 0.0416666667
c_5 = 0.0083333333   1/5! = 0.0083333333

Contraejemplo: conj(w) no es holomorfa, N = 64, z0 = 0.5
estimación -0.000000-0.000000j   conj(z0) = 0.500000
```

**Qué observar:** con $32$ puntos del borde el error ya es de $4\cdot10^{-10}$, y coincide con $0{,}5^N\,f(z_0)$ de la [(7.4)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-error): la regla del trapecio, que en general converge despacio, converge aquí geométricamente porque la función es analítica y la circunferencia es periódica. La misma suma da las derivadas (todas valen $e^{0{,}5}$) y, con la **FFT** (*Fast Fourier Transform*, transformada rápida de Fourier), los coeficientes $1/n!$. Con $\bar z$ la estimación es $0$, no $0{,}5$: la fórmula no funciona sin holomorfía. Con $z_0=0{,}9$ el error con $N=32$ es de $0{,}087$, contra $4\cdot10^{-10}$ con $z_0=0{,}5$: arrimarse al borde frena la convergencia.

## Derivadas de todos los órdenes y el desarrollo de Taylor

> **Imagínalo así.** Derivar $f(z)$ con la fórmula de Cauchy solo toca el denominador $1/(w-z)$: el borde no se mueve. Es como cambiar la perilla del peso sin tocar las paredes, y por eso se puede derivar tantas veces como se quiera: cada derivada pone una potencia más del mismo denominador.

**Lema 7.6** (la integral de Cauchy es holomorfa). Sea $\gamma$ la circunferencia $\lvert w-a\rvert=R$, $\varphi$ continua sobre $\gamma$, $n\ge1$ y $F_n(z)=\oint_\gamma\frac{\varphi(w)}{(w-z)^n}dw$ para $\lvert z-a\rvert<R$. Entonces $F_n$ es holomorfa y $F_n'=n\,F_{n+1}$.

**Demostración · [Lema 7.6](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-integral-n).** Fija $z$ con $\lvert z-a\rvert<R$ y $\delta>0$ con $\lvert w-z\rvert\ge2\delta$ para $w\in\gamma$. Para $\lvert h\rvert<\delta$ sean $u=1/(w-z-h)$ y $v=1/(w-z)$; entonces $\lvert v\rvert,\lvert u\rvert\le1/\delta$ y $u-v=h\,uv$. Como $u^n-v^n=(u-v)\sum_{k=0}^{n-1}u^kv^{n-1-k}$,

$$
\frac{u^n-v^n}{h}=\sum_{k=0}^{n-1}u^{k+1}v^{\,n-k}.
$$

Cuando $h\to0$, $u\to v$ uniformemente en $w\in\gamma$ (porque $\lvert u-v\rvert\le\lvert h\rvert/\delta^2$), y cada sumando tiende a $v^{n+1}$, así que el lado derecho tiende a $n\,v^{n+1}$ uniformemente. Se integra $\varphi(w)\cdot$ esa expresión sobre $\gamma$ (con longitud finita y $\varphi$ acotada) y se obtiene $\frac{F_n(z+h)-F_n(z)}h\to n\,F_{n+1}(z)$. $\blacksquare$

∎

**Teorema 7.7** (derivadas de todos los órdenes). Sea $f$ holomorfa en $\Omega\supset\overline D(a,R)$. Entonces $f$ tiene derivadas complejas de todos los órdenes, cada $f^{(n)}$ es holomorfa y, para $\lvert z-a\rvert<R$,

$$
f^{(n)}(z)=\frac{n!}{2\pi i}\oint_{\lvert w-a\rvert=R}\frac{f(w)}{(w-z)^{n+1}}\,dw .\tag{7.5}
$$

**Demostración · [Teorema 7.7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-derivadas).** Por la fórmula [(7.1)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-cauchy), $f=\frac1{2\pi i}F_1$ con $\varphi=f$. Por el [Lema 7.6](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-integral-n), $f'=\frac1{2\pi i}F_2$ y, por inducción, $f^{(n)}=\frac{n!}{2\pi i}F_{n+1}$, que es [(7.5)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-derivadas). Cada $F_{n+1}$ es holomorfa por el lema, luego cada $f^{(n)}$ también. $\blacksquare$

∎

Dos consecuencias inmediatas. La primera es que **ser derivable una vez en el sentido complejo obliga a serlo infinitas veces**, algo que en $\mathbb R$ es falso: $x\mapsto x^2\operatorname{sen}(1/x)$ (con valor $0$ en $0$) es derivable pero su derivada no es continua. La segunda cierra una deuda del [cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html).

**Corolario 7.8** (partes real e imaginaria). Si $f=u+iv$ es holomorfa, $u$ y $v$ son de clase $C^\infty$ y son armónicas: $u_{xx}+u_{yy}=0$ y $v_{xx}+v_{yy}=0$.

**Demostración · [Corolario 7.8](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-armonicas).** Como $f'=u_x+iv_x$ y $f''$ existen y son continuas (son holomorfas), todas las parciales de $u$ y $v$ de cualquier orden existen y son continuas, pues $f^{(n)}$ es combinación de ellas. Con Cauchy-Riemann $u_x=v_y$, $u_y=-v_x$ y la igualdad de las parciales cruzadas (por ser $C^2$): $u_{xx}+u_{yy}=\partial_x v_y-\partial_y v_x=0$; igual con $v$. $\blacksquare$

∎

La fórmula [(7.5)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-derivadas) también calcula integrales sin parametrizar. El procedimiento está en el diagrama.

*Diagrama: **Calcular una integral de contorno con la fórmula.** Se escribe $\varphi=g/(w-a)^{n+1}$ y se pregunta dos cosas: si $g$ es holomorfa en $\gamma$ y adentro (si no, hay más singularidades y se usan fracciones simples o residuos, cap. 10) y si $a$ está dentro de $\gamma$ (si no, la integral es $0$). Si sí, vale $2\pi i\,g^{(n)}(a)/n!$. Abajo, el ejemplo con $e^w/(w-1)^3$ en $\lvert w\rvert=2$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-diagrama-2))

**Ejemplo 7.9** (una integral con un polo triple). Sea $\gamma$ la circunferencia $\lvert w\rvert=2$. Entonces $\oint_\gamma\frac{e^w}{(w-1)^3}dw$ tiene $a=1$ dentro, $g(w)=e^w$ entera y $n=2$, de modo que vale $\frac{2\pi i}{2!}g''(1)=\pi i\,e\approx8{,}5397\,i$.

Ahora el desarrollo. La idea es la serie geométrica sobre el borde: $\frac1{w-z}$ se abre en potencias de $z-a$ con coeficientes que dependen de $w$, y la integral lleva cada una a un coeficiente de Taylor.

**Teorema 7.10** (desarrollo de Taylor). Sea $f$ holomorfa en $\Omega$, $a\in\Omega$ y $D(a,\rho)\subset\Omega$. Entonces, para todo $z\in D(a,\rho)$,

$$
f(z)=\sum_{n=0}^{\infty}\frac{f^{(n)}(a)}{n!}\,(z-a)^n .\tag{7.6}
$$

**Demostración · [Teorema 7.10](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-taylor).** Fija $z$ con $\lvert z-a\rvert<\rho$ y elige $r$ con $\lvert z-a\rvert<r<\rho$. Sobre $\gamma:\lvert w-a\rvert=r$, con $q=\lvert z-a\rvert/r<1$,

$$
\frac1{w-z}=\frac1{(w-a)-(z-a)}=\sum_{n\ge0}\frac{(z-a)^n}{(w-a)^{n+1}},\qquad\Bigl\lvert\frac{f(w)\,(z-a)^n}{(w-a)^{n+1}}\Bigr\rvert\le\frac{\max_\gamma\lvert f\rvert}{r}\,q^n .
$$

La serie $\sum q^n$ converge, así que por el criterio $M$ de Weierstrass la serie converge **uniformemente** en $w\in\gamma$ y puede integrarse término a término: $f(z)=\sum_{n}\bigl[\frac1{2\pi i}\oint_\gamma\frac{f(w)}{(w-a)^{n+1}}dw\bigr](z-a)^n$. Por [(7.5)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-derivadas) con $z=a$, el corchete es $f^{(n)}(a)/n!$. $\blacksquare$

∎

Es el resultado que faltaba en el cap. 4, donde se vio que una serie de potencias define una función holomorfa; aquí va la dirección contraria.

**Corolario 7.11** (holomorfa es lo mismo que analítica). Una función es holomorfa en un abierto $\Omega$ si y solo si es **analítica** (*analytic*) en $\Omega$: cerca de cada punto es la suma de su serie de Taylor. Además, el radio de convergencia del desarrollo en $a$ es al menos $d(a,\mathbb C\setminus\Omega)$, la distancia de $a$ al borde del dominio; y si $f$ se vuelve infinita en un punto $b$ en el borde de ese disco, el radio es exactamente $\lvert b-a\rvert$.

**Demostración · [Corolario 7.11](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-analitica).** Una dirección es el cap. 4 (la suma de una serie de potencias es holomorfa) y la otra, el teorema [Teorema 7.10](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-taylor): el mayor disco $D(a,\rho)$ contenido en $\Omega$ tiene $\rho=d(a,\mathbb C\setminus\Omega)$ y allí la serie converge a $f$. Si el radio $\rho'$ fuera mayor que $\lvert b-a\rvert$, con $f$ no acotada cerca de $b$ pero igual a la suma de la serie en $D(a,\lvert b-a\rvert)$, la suma de la serie sería continua en $b$, y por tanto acotada cerca de él: contradicción. $\blacksquare$

∎

**Observación 7.12** (La galería). $\frac1{1+z^2}$ (entró en el [cap. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html)) tiene polos en $\pm i$ y es holomorfa en todo $\mathbb C\setminus\{\pm i\}$: el corolario da el radio del desarrollo en $x_0$ real, $\sqrt{1+x_0^2}$, que vale $1$; $1{,}118034$; $1{,}414214$ y $2{,}236068$ en $x_0=0;\ 0{,}5;\ 1;\ 2$. Lo que en el cap. 4 era un fenómeno observado, aquí es un teorema.

*Diagrama: **El radio de Taylor es la distancia a la singularidad.** Coloreado de dominio de $1/(1+z^2)$ con los dos polos en $\pm i$ (los colores giran en sentido horario) y tres discos de convergencia, con centros $0$; $0{,}5$ y $1$ y radios $1$; $1{,}118034$ y $1{,}414214$: cada uno toca a los dos polos. A la derecha, los radios para centros $0$, $0{,}5$, $1$ y $2$ y la rueda de colores.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-diagrama-3))

La consecuencia práctica: una función perfecta en la recta real puede tener una serie de Taylor inútil lejos del centro, porque un polo complejo cercano limita el radio. Es un asunto del plano complejo.

## La desigualdad de Cauchy y el teorema de Liouville

> **Imagínalo así.** Una función **entera** (*entire function*) es holomorfa en todo $\mathbb C$, sin un solo punto donde falle: los polinomios, $e^z$, $\operatorname{sen}z$, $\cos z$. En la recta real hay muchas funciones que no pasan de un tope, como $\operatorname{sen}x$ o $e^{-x^2}$. ¿Y en el plano? El laboratorio deja probar con las funciones enteras que se conocen, y pide encontrar una que se quede por debajo de algún tope en todo el plano.

> **Laboratorio interactivo: Busca una función entera que se quede por debajo de un tope en todo el plano: prueba polinomios, sen z, eᶻ y e^(−z²)**
>
> Elige una función y un tope $M=10^m$. El plano de la izquierda (ventana de radio $R$) está coloreado donde $\lvert f\rvert\le M$ y teñido de naranja donde $\lvert f\rvert>M$; la gráfica de la derecha es el máximo de $\lvert f\rvert$ sobre cada circunferencia $\lvert z\rvert=r$. Sube $R$ (hasta $40$) y $M$ (hasta $10^{12}$), y con el polinomio elige tú los coeficientes. Busca una función y un tope tales que $\lvert f\rvert$ no se salga en ninguna ventana, sabiendo que una ventana finita no prueba nada sobre el plano entero. Las dos últimas opciones son de comparación.
>
> Busca una f entera y un tope M tales que |f| no pase de M en toda la ventana, y sube R hasta el máximo para ver qué pasa en el plano entero. A la izquierda, el plano: coloreado normal donde |f| ≤ M y teñido de naranja donde |f| > M. A la derecha, el máximo de |f| sobre cada circunferencia |z| = r.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-lab-3

Para entender lo que pasó hace falta una cota general, la **desigualdad de Cauchy** (*Cauchy estimates*), que sale de la fórmula [(7.5)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-derivadas).

**Teorema 7.13** (desigualdad de Cauchy). Sea $f$ holomorfa en $\Omega\supset\overline D(a,r)$ y $M(r)=\max_{\lvert w-a\rvert=r}\lvert f(w)\rvert$. Entonces, para todo $n\ge0$,

$$
\lvert f^{(n)}(a)\rvert\le\frac{n!\,M(r)}{r^n}.\tag{7.7}
$$

**Demostración · [Teorema 7.13](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-cauchy-ineq).** Por [(7.5)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-derivadas) con $z=a$, $f^{(n)}(a)=\frac{n!}{2\pi i}\oint\frac{f(w)}{(w-a)^{n+1}}dw$. En la circunferencia, $\lvert f(w)\rvert\le M(r)$ y $\lvert w-a\rvert^{n+1}=r^{n+1}$, y la longitud es $2\pi r$. La estimación ML (*ML estimate*: la integral no pasa de $M\cdot L$) del [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html) da $\lvert f^{(n)}(a)\rvert\le\frac{n!}{2\pi}\cdot\frac{M(r)}{r^{n+1}}\cdot2\pi r=\frac{n!\,M(r)}{r^n}$. $\blacksquare$

∎

*Diagrama: **La cota de Cauchy.** A la izquierda, el disco de radio $r$ con $\lvert f\rvert\le M(r)$ en su borde. A la derecha, la cota $n!\,e^r/r^n$ para $f=e^z$ en $a=0$ (escala logarítmica), con $n=1,2,5$: baja hasta un mínimo en $r=n$, de $2{,}718282$; $3{,}694528$ y $5{,}699065$, por encima del valor real $\lvert f^{(n)}(0)\rvert=1$. La cota vale para cualquier $r$ y el truco está en elegirlo.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-diagrama-4))

Esa libertad para elegir $r$ es la que decide el teorema siguiente (**teorema de Liouville**, *Liouville's theorem*): cuando $M$ no depende de $r$, se puede mandar $r$ al infinito.

**Teorema 7.14** (Liouville). Toda función entera y acotada es constante.

**Demostración · [Teorema 7.14](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-liouville).** Sea $f$ entera con $\lvert f\rvert\le M$ en todo $\mathbb C$. Para cualquier $a$ y cualquier $r>0$, la desigualdad [(7.7)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-cauchy-ineq) con $n=1$ da $\lvert f'(a)\rvert\le M/r$. Haciendo $r\to\infty$, $f'(a)=0$ para todo $a$. Una función con derivada nula en todo $\mathbb C$ (conexo) es constante: $f(z)-f(0)=\int_0^1f'(tz)\,z\,dt=0$. $\blacksquare$

∎

*Diagrama: **Por dónde se escapan.** Escala logarítmica del máximo de $\lvert f\rvert$ en $\lvert z\rvert=r$ para $1$, $z^2$, $\operatorname{sen}z$, $e^z$ y $e^{-z^2}$. Solo la constante se queda en $1$. $\operatorname{sen}z$ sube como $e^r/2$ por el eje imaginario ($\lvert\operatorname{sen}(iy)\rvert=\operatorname{senh}y=10{,}0179$ en $y=3$), $e^z$ por el eje real positivo, y $e^{-z^2}$ como $e^{r^2}$ por el eje imaginario ($\lvert e^{-(iy)^2}\rvert=e^{y^2}=8103{,}08$ en $y=3$).* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-diagrama-5))

Es un teorema de rigidez: **en el plano no hay funciones holomorfas de «campana»**, como $e^{-x^2}$, que se aplanen en todas las direcciones. Toda función entera no constante, como $\operatorname{sen}z$, $e^z$ o $e^{-z^2}$, tiene que escaparse por alguna dirección, aunque en la recta real parezca buena. Por eso $e^{-\lvert z\rvert^2}$, que es acotada y no constante, no es holomorfa, y $1/(1+z^2)$, acotada lejos del origen, tiene que fallar en algún punto (falla en $\pm i$).

**Observación 7.15** (Liouville con crecimiento). La misma demostración (la **desigualdad de Cauchy**, *Cauchy estimates*, con $n=1$ y $r\to\infty$) prueba más: si $f$ es entera y $\lvert f(z)\rvert\le A+B\lvert z\rvert^k$ para todo $z$, entonces $f$ es un polinomio de grado $\le k$ (la desigualdad [(7.7)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-cauchy-ineq) da $f^{(n)}(0)=0$ para $n>k$; es el ejercicio 4). Y el teorema es la pieza detrás de un resultado de otro curso: en [Análisis funcional, cap. 11](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html), que el espectro de un operador acotado de un espacio de Hilbert complejo no es vacío se prueba con Liouville aplicado a la resolvente (*resolvent*, $(zI-A)^{-1}$).

## El teorema fundamental del álgebra en tres líneas

**Teorema 7.16** (teorema fundamental del álgebra). Todo polinomio no constante $p(z)=c_nz^n+\dots+c_0$ con coeficientes complejos tiene una raíz en $\mathbb C$. (En inglés, *fundamental theorem of algebra*.)

**Demostración · [Teorema 7.16](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-fta).** Si $p$ no tuviera ninguna raíz, $g=1/p$ sería entera. Como $\lvert p(z)\rvert\ge\lvert z\rvert^n\bigl(\lvert c_n\rvert-\sum_{k<n}\lvert c_k\rvert\lvert z\rvert^{k-n}\bigr)\to\infty$, existe $R$ con $\lvert g\rvert\le1$ fuera de $\overline D(0,R)$, y adentro $g$ es continua en un compacto, luego acotada. Por Liouville $g$ es constante, luego $p$ también: contradicción. $\blacksquare$

∎

Por inducción (dividir por $z-z_1$, que da un cociente de grado $n-1$) sale que un polinomio de grado $n$ es $c_n\prod_{j=1}^n(z-z_j)$ y tiene **exactamente $n$ raíces** contadas con multiplicidad. El teorema no dice dónde están.

**Observación 7.17** (La galería). $p(z)=z^5+3z+1$ entra en este capítulo como el polinomio que el teorema deja sin resolver: sus cinco raíces son $-0{,}331989$ (la única real) y $-0{,}839072\pm0{,}943852i$ y $1{,}005067\pm0{,}937259i$, de módulos $0{,}3320$; $1{,}2629$ y $1{,}3743$. No hay fórmula con radicales para su grado, pero la desigualdad triangular ya la acota: si $\lvert z\rvert\ge2$, $\lvert p(z)\rvert\ge\lvert z\rvert^5-3\lvert z\rvert-1\ge32-7=25>0$, así que las cinco raíces están en $\lvert z\rvert<2$. La única que cae en $\lvert z\rvert<1$ se cuenta con Rouché en el [cap. 11](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html), y vuelve allí.

*Diagrama: **El polinomio $z^5+3z+1$ en el plano.** Coloreado de dominio en $[-2,2]^2$: cada raíz es un punto donde los colores dan una vuelta antihoraria. Las circunferencias $\lvert z\rvert=1$ y $\lvert z\rvert=2$ separan la raíz real $-0{,}331989$, las cuatro complejas y el exterior sin raíces.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-diagrama-6))

En las bibliotecas numéricas, `numpy.roots` calcula las raíces de $p$ como los valores propios de su matriz compañera (*companion matrix*, cuyo polinomio característico es $p$); el teorema garantiza que son $n$ y no menos.

## El principio del módulo máximo

> **Imagínalo así.** El módulo $\lvert f\rvert$ de una función holomorfa es un relieve sobre el plano. ¿Puede haber una cima en el interior de un disco, que supere a todo lo que la rodea? El laboratorio permite subir por la colina desde cualquier punto.

> **Laboratorio interactivo: El módulo |f| como relieve sobre el plano: busca una cima en el interior**
>
> Elige $f$ y el radio $\rho$ del disco. A la izquierda, el relieve de $\lvert f\rvert$ (más alto = más intenso; gíralo con el deslizador); a la derecha, la vista de arriba, con líneas de nivel. Arrastra $z_0$ por la vista de arriba o ponlo al azar, y pulsa «Subir la colina»: sube por la pendiente más fuerte hasta que ya no puede, y el recuento anota dónde termina cada subida. Prueba todas las funciones, también la última, que no es holomorfa.
>
> Arrastra z₀ por la vista de arriba (o usa «Poner z₀ al azar») y lee |f(z₀)|. El botón sube por la colina de |f| con pasos cada vez más cortos hasta que ya no se puede subir más; cuenta dónde termina cada subida. Prueba varias funciones, varios radios y varios puntos de partida.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-lab-4

Para entender lo que pasó en el laboratorio hace falta un caso particular de la fórmula de Cauchy: el del centro de la circunferencia.

**Teorema 7.18** (propiedad del valor medio). Si $f$ es holomorfa en $\Omega\supset\overline D(a,r)$, entonces

$$
f(a)=\frac1{2\pi}\int_0^{2\pi}f\bigl(a+re^{it}\bigr)\,dt .\tag{7.8}
$$

**Demostración · [Teorema 7.18](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-valor-medio).** Es la fórmula [(7.2)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-promedio) con $z=a$: el peso $re^{it}/(a+re^{it}-a)$ vale $1$. $\blacksquare$

∎

La **propiedad del valor medio** (*mean value property*) dice que el valor en el centro es el promedio de los valores en el borde. Un promedio no puede superar al mayor de los valores promediados: de eso sale el **principio del módulo máximo** (*maximum modulus principle*).

**Lema 7.19** (constante en un disco, constante en la región). Si $f$ es holomorfa en una región $\Omega$ y $f'=0$ en un disco $D\subset\Omega$, entonces $f$ es constante en $\Omega$.

**Demostración · [Lema 7.19](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-const-region).** Sea $A=\{z\in\Omega:f^{(n)}(z)=0\ \text{para todo }n\ge1\}$. No es vacío, pues contiene a $D$. Es cerrado en $\Omega$, porque cada $f^{(n)}$ es continua. Es abierto: si $z_0\in A$, el desarrollo [Teorema 7.10](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-taylor) en $z_0$ solo tiene el término constante, así que $f$ es constante en un disco alrededor de $z_0$ y todas sus derivadas se anulan allí. Como $\Omega$ es conexa, $A=\Omega$; entonces $f$ es localmente constante y, por conexidad, constante. $\blacksquare$

∎

**Teorema 7.20** (principio del módulo máximo). Sea $f$ holomorfa en una región $\Omega$. Si $\lvert f\rvert$ tiene un máximo local en $a\in\Omega$, entonces $f$ es constante.

**Demostración · [Teorema 7.20](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-maximo).** Sea $\rho>0$ con $\lvert f(z)\rvert\le\lvert f(a)\rvert$ en $D(a,\rho)\subset\Omega$. Para $0<r<\rho$, por [(7.8)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-media),

$$
\lvert f(a)\rvert\le\frac1{2\pi}\int_0^{2\pi}\lvert f(a+re^{it})\rvert\,dt\le\lvert f(a)\rvert ,
$$

así que $\int_0^{2\pi}\bigl(\lvert f(a)\rvert-\lvert f(a+re^{it})\rvert\bigr)dt=0$, con integrando continuo y no negativo: es idénticamente cero. Entonces $\lvert f\rvert=\lvert f(a)\rvert=c$ en todos los círculos de radio $r<\rho$, es decir, en $D(a,\rho)$. Si $c=0$, $f=0$ ahí. Si $c>0$, de $u^2+v^2=c^2$ se deriva respecto de $x$ y de $y$: $uu_x+vv_x=0$ y $uu_y+vv_y=0$; con Cauchy-Riemann ($u_y=-v_x$, $v_y=u_x$) la segunda dice $-uv_x+vu_x=0$. El sistema en $(u_x,v_x)$ tiene determinante $-(u^2+v^2)=-c^2\ne0$, así que $u_x=v_x=0$ y $f'=u_x+iv_x=0$ en $D(a,\rho)$: $f$ es constante en el disco. Por el [Lema 7.19](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-const-region), $f$ es constante en toda la región $\Omega$. $\blacksquare$

∎

*Diagrama: **El máximo vive en el borde.** A la izquierda, el disco cerrado $\lvert z\rvert\le1$ con $z=1$ (donde $\lvert e^z\rvert$ es máximo, igual a $e=2{,}718282$), $z=-1$ (el mínimo, $1/e=0{,}367879$) y un punto interior $z_0=0{,}3+0{,}4i$. A la derecha, la imagen del disco por $e^z$, que queda entre las circunferencias $\lvert w\rvert=1/e$ y $\lvert w\rvert=e$ y las toca solo en puntos del borde.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-diagrama-7))

**Corolario 7.21** (forma débil, mínimo y parte real). Sea $\Omega$ acotada, $f$ continua en $\overline\Omega$ y holomorfa en $\Omega$. Entonces $\max_{\overline\Omega}\lvert f\rvert$ se alcanza en la frontera. Si además $f$ no se anula en $\Omega$, $\lvert f\rvert$ también alcanza su mínimo en la frontera. Y si $f$ es holomorfa en una región y no constante, $\operatorname{Re}f$ no tiene máximos locales.

**Demostración · [Corolario 7.21](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-max-debil).** El máximo existe por compacidad. Si se alcanza en un punto interior, es un máximo local y $f$ es constante en cada componente del interior; por continuidad tiene el mismo valor en un punto de su frontera, que no es vacía por ser acotada. Para el mínimo, se aplica lo anterior a $1/f$. Para $\operatorname{Re}f$: $\lvert e^{f}\rvert=e^{\operatorname{Re}f}$, y $e^f$ es holomorfa; un máximo local de $\operatorname{Re}f$ es uno de $\lvert e^f\rvert$, y entonces $e^f$ es constante y $f'=0$. $\blacksquare$

∎

Dos advertencias. La forma débil necesita una región **acotada**: $f(z)=e^{-iz}$ es holomorfa en el semiplano superior $\mathbb H$ y continua hasta el eje real, donde $\lvert f\rvert=1$, pero $\lvert f(x+iy)\rvert=e^{y}$ no está acotada adentro (el principio de Phragmén-Lindelöf agrega condiciones de crecimiento para esos casos). Y la condición «sin ceros» del mínimo es necesaria: $f(z)=z$ tiene $\lvert f\rvert=0$ adentro del disco, en $0$.

> **En la práctica.** **Dónde se usa el principio.** En teoría de control, la norma $H^\infty$ (*H-infinity norm*) de un sistema estable (el mayor valor de la ganancia $\lvert H(s)\rvert$ en todas las frecuencias) se calcula sobre el eje imaginario, porque $H$ es holomorfa y acotada en el semiplano derecho y el máximo de $\lvert H\rvert$ está en la frontera. En electrostática y flujos potenciales, la parte real $\operatorname{Re}f$ de una función holomorfa es un potencial sin máximos interiores, y la temperatura de equilibrio de la analogía de arriba no tiene puntos calientes dentro de la habitación. En los asistentes de demostración (*proof assistants*, programas que comprueban demostraciones paso a paso), `mathlib`, la biblioteca de Lean, tiene el módulo máximo como `Complex.eqOn_of_isPreconnected_of_isMaxOn_norm`.

## El lema de Schwarz

> **Imagínalo así.** Una función que lleva el disco unidad dentro de sí mismo y deja fijo el centro puede girar y comprimir hacia el centro, pero no estirar: ¿cuánto se puede alejar un punto de su sitio?

**Teorema 7.22** (lema de Schwarz). Sea $f:\mathbb D\to\mathbb D$ holomorfa con $f(0)=0$. Entonces $\lvert f(z)\rvert\le\lvert z\rvert$ para todo $z\in\mathbb D$ y $\lvert f'(0)\rvert\le1$. Si $\lvert f(z_0)\rvert=\lvert z_0\rvert$ para algún $z_0\ne0$, o si $\lvert f'(0)\rvert=1$, entonces $f(z)=e^{i\varphi}z$ para una constante real $\varphi$.

La idea: dividir por $z$ quita el cero y deja una función con $\lvert g\rvert\le1/r$ sobre cada círculo; el módulo máximo la baja a $1$ adentro.

**Demostración · [Teorema 7.22](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-schwarz).** Por Taylor, $f(z)=\sum_{n\ge1}c_nz^n$ en $\mathbb D$, así que $g(z)=f(z)/z=\sum_{n\ge1}c_nz^{n-1}$ (con $g(0)=f'(0)$) es holomorfa en $\mathbb D$. Si $0<r<1$ y $\lvert z\rvert=r$, $\lvert g(z)\rvert=\lvert f(z)\rvert/r<1/r$. Por el [Corolario 7.21](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-max-debil) en $\overline D(0,r)$, $\lvert g(z)\rvert\le1/r$ para $\lvert z\rvert\le r$. Fijado $z\in\mathbb D$, haciendo $r\to1$ queda $\lvert g(z)\rvert\le1$: $\lvert f(z)\rvert\le\lvert z\rvert$ y $\lvert f'(0)\rvert=\lvert g(0)\rvert\le1$. Si $\lvert f(z_0)\rvert=\lvert z_0\rvert$ con $z_0\ne0$, o $\lvert f'(0)\rvert=1$, entonces $\lvert g\rvert$ vale $1$ en un punto de $\mathbb D$ y nunca pasa de $1$: tiene un máximo interior, así que $g$ es constante, $g\equiv e^{i\varphi}$, y $f(z)=e^{i\varphi}z$. $\blacksquare$

∎

**Observación 7.23** (La galería). La función de este capítulo para el lema es $f(z)=z\,\frac{z-0{,}5}{1-0{,}5z}$: lleva el disco en el disco, fija el $0$ y cumple $f'(0)=-0{,}5$, de modo que no hay igualdad: $\lvert f(0{,}8i)\rvert=0{,}700739\le0{,}8$ y, en las circunferencias de radio $0{,}3$; $0{,}6$ y $0{,}9$, el máximo de $\lvert f\rvert$ es $0{,}208696$; $0{,}507692$ y $0{,}868966$. Vuelve aquí $C(z)=\frac{z-i}{z+i}$ (Cayley, cap. 3), que lleva el semiplano superior al disco con $C(i)=0$ y permite pasar el lema a otro dominio.

*Diagrama: **Schwarz con $f(z)=z(z-0{,}5)/(1-0{,}5z)$.** A la izquierda, el disco con las circunferencias de radio $0{,}3$; $0{,}6$ y $0{,}9$. A la derecha, la imagen de cada una (trazo continuo) junto a la circunferencia del mismo radio (punteada): cada imagen queda dentro de la suya. El punto $z=0{,}8i$ va a $f(z)=-0{,}4138-0{,}5655i$, de módulo $0{,}7007<0{,}8$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-diagrama-8))

> **Laboratorio interactivo: Aplica funciones del disco en el disco con f(0) = 0 y mira f(z) quedar siempre dentro del círculo de radio |z|: el lema de Schwarz**
>
> Elige una función del disco en el disco con $f(0)=0$ (o una de las dos de comparación), arrastra $z$ y mira $f(z)$ y la imagen de toda la circunferencia $\lvert\zeta\rvert=\lvert z\rvert$ frente al círculo del mismo radio. La lectura revisa $3\,600$ puntos del disco y da el mayor cociente $\lvert f(z)\rvert/\lvert z\rvert$ y $\lvert f'(0)\rvert$. Con $z(z-a)/(1-az)$ y $a=0{,}5$ da $f'(0)=-0{,}5$. Con $a\to\pm1$ el cociente máximo se acerca a $1$.
>
> Arrastra z por el disco de la izquierda (o usa los deslizadores). A la derecha, el punto f(z) y la imagen de toda la circunferencia |ζ| = |z| (curva azul) frente al círculo de radio |z| (punteado, verde). Cambia de función, o mueve a en la primera.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-lab-5

La consecuencia más famosa es la descripción de todas las transformaciones del disco que lo llevan a sí mismo sin romperlo; son transformaciones de Möbius, como las del [cap. 3](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html).

**Proposición 7.24** (automorfismos del disco). Para $a\in\mathbb D$, $\varphi_a(z)=\dfrac{z-a}{1-\bar az}$ es una biyección holomorfa de $\mathbb D$ en $\mathbb D$, con inversa $\varphi_{-a}$ y $\varphi_a(a)=0$. Las biyecciones holomorfas de $\mathbb D$ en $\mathbb D$ (los **automorfismos**, *disc automorphisms*, cuya inversa también es holomorfa, hecho que el cap. 11 prueba) son exactamente las $z\mapsto e^{i\theta}\varphi_a(z)$ con $\theta\in\mathbb R$, $a\in\mathbb D$.

**Demostración · [Proposición 7.24](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-aut).** Que $\varphi_a$ es una biyección de $\mathbb D$ en sí mismo con inversa $\varphi_{-a}$ está demostrado en el [cap. 3](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html#vc03-disco). Las rotaciones $e^{i\theta}z$ también son automorfismos. Recíprocamente, sea $f$ un automorfismo y $c=f(0)$. Entonces $g=\varphi_c\circ f$ es un automorfismo con $g(0)=0$, y también $g^{-1}$. Por Schwarz, $\lvert g(z)\rvert\le\lvert z\rvert$ y $\lvert g^{-1}(w)\rvert\le\lvert w\rvert$; con $w=g(z)$ la segunda dice $\lvert z\rvert\le\lvert g(z)\rvert$. Luego $\lvert g(z)\rvert=\lvert z\rvert$ y $g(z)=e^{i\theta}z$. Entonces $f=\varphi_{-c}(e^{i\theta}z)=\dfrac{e^{i\theta}z+c}{1+\bar c\,e^{i\theta}z}=e^{i\theta}\varphi_a(z)$ con $a=-c\,e^{-i\theta}$. $\blacksquare$

∎

**Proposición 7.25** (Schwarz en el semiplano). Si $f:\mathbb H\to\mathbb D$ es holomorfa y $f(i)=0$, entonces $\lvert f(z)\rvert\le\lvert C(z)\rvert=\Bigl\lvert\dfrac{z-i}{z+i}\Bigr\rvert$ para todo $z\in\mathbb H$.

**Demostración · [Proposición 7.25](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-schwarz-cayley).** $C$ es una biyección holomorfa de $\mathbb H$ en $\mathbb D$ (cap. 3) con $C(i)=0$. La función $g=f\circ C^{-1}:\mathbb D\to\mathbb D$ es holomorfa con $g(0)=f(i)=0$. Por Schwarz, $\lvert g(w)\rvert\le\lvert w\rvert$; con $w=C(z)$ queda $\lvert f(z)\rvert\le\lvert C(z)\rvert$. $\blacksquare$

∎

Hay una versión invariante, el **lema de Schwarz-Pick** (*Schwarz-Pick lemma*): si $f:\mathbb D\to\mathbb D$ es holomorfa, $\dfrac{\lvert f'(z)\rvert}{1-\lvert f(z)\rvert^2}\le\dfrac1{1-\lvert z\rvert^2}$; es decir, $f$ no aumenta la distancia de Poincaré del [cap. 3](https://aaramirez.github.io/mate-variable-compleja/03-moebius-y-conformes.html). Con $a=f(z)$, la función $g=\varphi_a\circ f\circ\varphi_{-z}$ lleva $\mathbb D$ en $\mathbb D$ y fija $0$, así que por Schwarz $\lvert g'(0)\rvert\le1$; y como $\varphi_a'(a)=1/(1-\lvert a\rvert^2)$ y $\varphi_{-z}'(0)=1-\lvert z\rvert^2$, la regla de la cadena da $\lvert g'(0)\rvert=\lvert f'(z)\rvert(1-\lvert z\rvert^2)/(1-\lvert f(z)\rvert^2)\le1$.

## Convergencia uniforme de funciones analíticas (Weierstrass)

> **Imagínalo así.** En los reales, una sucesión de funciones lisas puede aproximar tan bien como se quiera una función con una esquina: los polinomios se acercan uniformemente a $\lvert x\rvert$ en $[-1,1]$ (teorema de aproximación de Weierstrass) y el límite no es derivable. En el plano complejo la rigidez de las secciones anteriores impide eso: si las holomorfas convergen bien, el límite hereda la holomorfía y las derivadas.

Una sucesión $f_n$ converge **uniformemente sobre compactos** (*locally uniformly*) en $\Omega$ si converge uniformemente en cada subconjunto compacto de $\Omega$. Es la noción natural: no pide uniformidad hasta el borde.

**Teorema 7.26** (Weierstrass). Sean $f_n$ holomorfas en $\Omega$ que convergen a $f$ uniformemente sobre compactos. Entonces $f$ es holomorfa en $\Omega$ y, para todo $k\ge1$, $f_n^{(k)}\to f^{(k)}$ uniformemente sobre compactos.

**Demostración · [Teorema 7.26](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#vc07-weierstrass).** *Holomorfa.* $f$ es continua por ser límite uniforme local de continuas. Si $T$ es un triángulo cerrado dentro de un disco $D\subset\Omega$, $\oint_{\partial T}f=\lim\oint_{\partial T}f_n=0$ por la convergencia uniforme en el compacto $\partial T$ y por Goursat para triángulos ([cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html)). Por el teorema de Morera (cap. 6), $f$ es holomorfa en $D$, luego en $\Omega$.

*Derivadas.* Sea $K\subset\Omega$ compacto y $\rho>0$ con $\rho<\tfrac13d(K,\mathbb C\setminus\Omega)$. El conjunto $K'=\{w:d(w,K)\le2\rho\}$ es compacto y está en $\Omega$. Para $z\in K$ y $\gamma_z:\lvert w-z\rvert=2\rho$, que está en $K'$, la fórmula [(7.5)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-derivadas) da

$$
\lvert f_n^{(k)}(z)-f^{(k)}(z)\rvert=\frac{k!}{2\pi}\Bigl\lvert\oint_{\gamma_z}\frac{f_n(w)-f(w)}{(w-z)^{k+1}}dw\Bigr\rvert\le\frac{k!}{(2\rho)^{k}}\max_{K'}\lvert f_n-f\rvert\to0,
$$

y la cota no depende de $z\in K$. $\blacksquare$

∎

**Ejemplo 7.27** (las sumas parciales de 1/(1 − z)). Sea $S_N(z)=\sum_{k=0}^Nz^k$. En $\overline D(0,\rho)$ con $\rho<1$, $\lvert S_N(z)-\frac1{1-z}\rvert=\frac{\lvert z\rvert^{N+1}}{\lvert1-z\rvert}\le\frac{\rho^{N+1}}{1-\rho}$, que baja a $0$: con $\rho=0{,}8$, vale $1{,}31$; $0{,}430$; $0{,}0461$ y $5{,}32\cdot10^{-4}$ con $N=5,10,20,40$. Por Weierstrass, $S_N'\to\frac1{(1-z)^2}$: en $z=0{,}5$, $S_N'(0{,}5)=3{,}5625$; $3{,}976562$ y $3{,}999958$ para $N=5,10,20$, hacia $4$. En todo $\mathbb D$ la convergencia **no** es uniforme: cerca de $1$, $\lvert z\rvert^{N+1}/\lvert1-z\rvert$ no está acotada.

*Diagrama: **Uniforme en un compacto, no en el disco.** Error $\lvert S_N(x)-1/(1-x)\rvert=x^{N+1}/(1-x)$ en escala logarítmica para $N=5,10,20,40$. En el compacto $[0;0{,}8]$ (sombreado) el error máximo baja de $1{,}31$ a $5{,}32\cdot10^{-4}$; en $[0;0{,}95]$ baja muy despacio, de $14{,}7$ a $2{,}44$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-diagrama-9))

Dos usos inmediatos. Una serie de funciones holomorfas que converge uniformemente sobre compactos se **deriva término a término**, sin las condiciones extra del análisis real ([Sucesiones y series, cap. 8](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html)). Y $\bar z$ no es límite uniforme de polinomios en ningún abierto: el límite sería holomorfo, y $\oint_{\lvert z\rvert=1}\bar z\,dz=2\pi i\ne0$ lo descarta por Morera. El teorema de Hurwitz (cap. 11) dice qué pasa con los ceros del límite.

*Diagrama: **Qué implica qué.** Arriba, el teorema de Cauchy en un disco y Morera (cap. 6). De Cauchy sale la fórmula integral. Rama azul: derivadas de todos los órdenes, Taylor (holomorfa es analítica), desigualdad de Cauchy, Liouville y teorema fundamental del álgebra. Rama verde: valor medio, módulo máximo, Schwarz y automorfismos del disco. Rama naranja: Morera y la fórmula dan Weierstrass.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#07-diagrama-10))

> **En la práctica.** **Dónde vive todo esto.** La suma de la fórmula de Cauchy calcula derivadas de alto orden de funciones analíticas sin diferencias finitas (error geométrico y sin restar números casi iguales), y es la FFT de `numpy.fft.fft` sobre la función muestreada en un círculo: da los coeficientes de Taylor. La misma idea, con la resolvente $(zI-A)^{-1}$ en lugar de $1/(w-z)$, define $f(A)=\frac1{2\pi i}\oint f(z)(zI-A)^{-1}dz$, un método conocido para funciones de matrices como $e^A$. Las raíces de `numpy.roots` son $n$ por el teorema fundamental. En Lean, `mathlib` tiene `Differentiable.apply_eq_apply_of_bounded` (Liouville), `Complex.exists_root` (fundamental del álgebra) y `Complex.norm_le_norm_of_mapsTo_ball` (Schwarz).

## Ejercicios

**Ejercicio 7.1** ★☆☆. Calcula $\oint_{\lvert z\rvert=2}\dfrac{e^z}{z-1}\,dz$ y $\oint_{\lvert z\rvert=1}\dfrac{\cos z}{z^3}\,dz$.

**Pista.** En cada una identifica $g$, el punto $a$ y $n$ de la fórmula [(7.5)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-derivadas); $a$ debe estar dentro del círculo.

**Solución.** En la primera, $g=e^z$, $a=1$ (dentro de $\lvert z\rvert=2$), $n=0$: $2\pi i\,e=17{,}0795\,i$. En la segunda, $g=\cos z$, $a=0$, $n=2$: $\frac{2\pi i}{2!}g''(0)=\pi i\cdot(-\cos0)=-\pi i$. (Se comprueba con el trapecio: $-3{,}141593\,i$.)

**Ejercicio 7.2** ★☆☆. Halla el radio de convergencia de la serie de Taylor de $\dfrac1{z^2-2z+2}$ centrada en $0$ y centrada en $1$, sin calcular coeficientes.

**Pista.** Las raíces del denominador son $1\pm i$; el radio es la distancia del centro a la singularidad más cercana.

**Solución.** En $0$: la distancia a $1\pm i$ es $\sqrt2=1{,}414214$. En $1$: la distancia a $1\pm i$ es $1$. En los dos casos, la función es holomorfa en el disco abierto de ese radio, y el corolario da que el radio no es mayor porque la función no está acotada cerca de $1\pm i$.

**Ejercicio 7.3** ★★☆. Prueba, con la fórmula del valor medio, que $\displaystyle\int_0^{2\pi}e^{\cos t}\cos(\operatorname{sen}t)\,dt=2\pi$.

**Pista.** Aplica [(7.8)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-media) a $f=e^z$ con $a=0$ y $r=1$, y toma la parte real.

**Solución.** $e^{e^{it}}=e^{\cos t+i\operatorname{sen}t}=e^{\cos t}\bigl(\cos(\operatorname{sen}t)+i\operatorname{sen}(\operatorname{sen}t)\bigr)$. La propiedad del valor medio da $1=f(0)=\frac1{2\pi}\int_0^{2\pi}e^{e^{it}}dt$. La parte real es $\int_0^{2\pi}e^{\cos t}\cos(\operatorname{sen}t)dt=2\pi$ (numéricamente, $6{,}283185$), y la imaginaria, $\int_0^{2\pi}e^{\cos t}\operatorname{sen}(\operatorname{sen}t)dt=0$.

**Ejercicio 7.4** ★★☆. Sea $f$ entera con $\lvert f(z)\rvert\le A+B\lvert z\rvert^k$ para todo $z$. Demuestra que $f$ es un polinomio de grado $\le k$.

**Pista.** Usa la desigualdad de Cauchy en $a=0$ para $n>k$ y haz $r\to\infty$; después el desarrollo de Taylor, que en una entera vale en todo $\mathbb C$.

**Solución.** Para $n>k$, [(7.7)](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html#eq:vc07-cauchy-ineq) da $\lvert f^{(n)}(0)\rvert\le n!\,(A+Br^k)/r^n\to0$ cuando $r\to\infty$, porque $n>k$. Entonces $f^{(n)}(0)=0$ para $n>k$ y el desarrollo de Taylor, válido en todo $\mathbb C$ por ser $f$ entera, es un polinomio de grado $\le k$.

**Ejercicio 7.5** ★★☆. Sea $f$ entera con $\operatorname{Re}f(z)\ge0$ para todo $z$. Demuestra que $f$ es constante.

**Pista.** Mira $g=e^{-f}$ y calcula $\lvert g\rvert$.

**Solución.** $\lvert e^{-f}\rvert=e^{-\operatorname{Re}f}\le1$: $g$ es entera y acotada, luego constante por Liouville. Entonces $g'=-f'e^{-f}=0$ y, como $e^{-f}\ne0$, $f'=0$: $f$ es constante.

**Ejercicio 7.6** ★★☆. Halla el máximo de $\lvert z^2-1\rvert$ en el disco cerrado $\lvert z\rvert\le1$ y di en qué puntos se alcanza.

**Pista.** El máximo está en el borde: parametriza $z=e^{i\theta}$ y calcula $\lvert e^{2i\theta}-1\rvert$.

**Solución.** Por el módulo máximo, está en $\lvert z\rvert=1$. Allí, $\lvert e^{2i\theta}-1\rvert=2\lvert\operatorname{sen}\theta\rvert$, que vale $2$ en $\theta=\pm\pi/2$, es decir, en $z=\pm i$. El máximo es $2$. (En el interior, en $z=0$, $\lvert z^2-1\rvert=1$, y en $z=\pm1$ vale $0$.)

**Ejercicio 7.7** ★★★. Sea $f$ entera con $\lvert f(z)\rvert\le\lvert z\rvert$ para todo $z$. Demuestra que $f(z)=cz$ con $\lvert c\rvert\le1$.

**Pista.** $f(0)=0$; considera $g(z)=f(z)/z$, que es entera. ¿Está acotada?

**Solución.** De $\lvert f(0)\rvert\le0$, $f(0)=0$. Por Taylor, $g(z)=f(z)/z$ (con $g(0)=f'(0)$) es entera y $\lvert g\rvert\le1$ en $z\ne0$, luego en todo $\mathbb C$. Por Liouville $g\equiv c$, con $\lvert c\rvert\le1$, y $f(z)=cz$.

**Ejercicio 7.8** ★★★. Demuestra que $f(z)=\sum_{n\ge1}z^n/n^2$ es holomorfa en $\mathbb D$ y que $f'(z)=\sum_{n\ge1}z^{n-1}/n$ allí. ¿Qué pasa con la serie derivada en $z=1$?

**Pista.** Las sumas parciales son polinomios; en $\overline D(0,\rho)$ con $\rho<1$ usa el criterio $M$ de Weierstrass con $\rho^n/n^2$.

**Solución.** En $\overline D(0,\rho)$, $\lvert z^n/n^2\rvert\le\rho^n/n^2$, serie convergente: la convergencia es uniforme en cada disco cerrado de radio $\rho<1$, es decir, sobre compactos de $\mathbb D$. Por Weierstrass el límite es holomorfo y se deriva término a término, lo que da $\sum z^{n-1}/n$. En $z=1$ la serie original converge ($\sum1/n^2=\pi^2/6$) pero la derivada es la armónica $\sum1/n$, que diverge: Weierstrass no se extiende al borde.

## Con la IA

### Prompt para la IA: Ponme a prueba con Cauchy

```
Dame una integral de contorno de la forma $\oint_\gamma g(w)/(w-a)^{n+1}\,dw$ con un $\gamma$ que yo tenga que dibujar, y yo decidiré si $a$ está adentro, si $g$ es holomorfa y qué vale la integral. Corrige cada paso y, si me equivoco, dime cuál de las condiciones fallaba, sin darme el resultado.
```

### Prompt para la IA: Revisa mi demostración de Liouville

```
Te voy a pasar mi demostración de que una función entera y acotada es constante. Revisa que use la desigualdad de Cauchy con $n=1$, que diga por qué el $r$ se puede mandar al infinito y qué pasa si la cota depende de $r$. Señala el primer error sin darme la demostración.
```

## La idea clave

La fórmula integral de Cauchy expresa cada valor del interior de un disco como una integral de los valores del borde. Derivar bajo la integral da derivadas de todos los órdenes y el desarrollo de Taylor, así que holomorfa y analítica son lo mismo y el radio de convergencia es la distancia a la singularidad más cercana. Acotar la integral da la desigualdad de Cauchy y de ahí Liouville y el teorema fundamental del álgebra; promediar da el valor medio, el módulo máximo y Schwarz; y el límite uniforme de holomorfas es holomorfo. **Una función holomorfa queda determinada en el interior por sus valores en el borde.**

## Pruébate

### Pruébate

- **¿Qué dice la fórmula integral de Cauchy?**
  Respuesta: Que $f(z)=\frac1{2\pi i}\oint_\gamma\frac{f(w)}{w-z}dw$ para $z$ dentro de $\gamma$, con $f$ holomorfa en y dentro de $\gamma$.
- **¿Qué dice la desigualdad de Cauchy?**
  Respuesta: Que $\lvert f^{(n)}(a)\rvert\le n!\,M(r)/r^n$, con $M(r)$ el máximo de $\lvert f\rvert$ en el círculo de radio $r$ alrededor de $a$.
- **¿Cómo se deduce Liouville de la desigualdad de Cauchy?**
  Respuesta: Si $\lvert f\rvert\le M$ en todo el plano, $\lvert f'(a)\rvert\le M/r$ para todo $r$; con $r\to\infty$, $f'=0$.
- **¿Cómo prueba Liouville el teorema fundamental del álgebra?**
  Respuesta: Un polinomio sin raíces tendría $1/p$ entera y acotada (tiende a $0$ en el infinito), luego constante, lo que es absurdo.
- **¿Por qué $\lvert f\rvert$ no tiene máximos locales en el interior?**
  Respuesta: Porque $f(a)$ es el promedio de $f$ sobre los círculos alrededor de $a$, y un promedio no supera al mayor valor; la igualdad obliga a $\lvert f\rvert$ constante y luego a $f$ constante.
- **¿Qué afirma el lema de Schwarz?**
  Respuesta: Si $f$ lleva el disco en el disco con $f(0)=0$, entonces $\lvert f(z)\rvert\le\lvert z\rvert$ y $\lvert f'(0)\rvert\le1$, con igualdad solo si $f$ es una rotación.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema pequeño de Picard y cómo generaliza el de Liouville?
   Pista: busca «little Picard theorem entire function omits two values».
2. ¿Qué es el núcleo de Poisson y cómo da una función armónica en el disco a partir de sus valores en el borde?
   Pista: busca «Poisson kernel harmonic function unit disc».
3. ¿Qué dice el teorema de Koebe sobre el tamaño de la imagen de una función inyectiva del disco?
   Pista: busca «Koebe quarter theorem univalent function».
4. ¿Qué dice el teorema de los tres círculos de Hadamard y cómo refina el módulo máximo?
   Pista: busca «Hadamard three-circle theorem».
5. ¿Qué es una familia normal de funciones holomorfas y qué dice el teorema de Montel?
   Pista: busca «Montel theorem normal family».

## Para saber más

### Para saber más

- [Cauchy's integral formula](https://en.wikipedia.org/wiki/Cauchy%27s_integral_formula) · la fórmula y sus derivadas, en inglés
- [Cauchy's estimate](https://en.wikipedia.org/wiki/Cauchy%27s_estimate) · la desigualdad de Cauchy, en inglés
- [Liouville's theorem (complex analysis)](https://en.wikipedia.org/wiki/Liouville%27s_theorem_%28complex_analysis%29) · el teorema y sus aplicaciones, en inglés
- [Fundamental theorem of algebra](https://en.wikipedia.org/wiki/Fundamental_theorem_of_algebra) · enunciado y demostraciones, en inglés
- [Maximum modulus principle](https://en.wikipedia.org/wiki/Maximum_modulus_principle) · el principio, el mínimo y variantes, en inglés
- [Schwarz lemma](https://en.wikipedia.org/wiki/Schwarz_lemma) · el lema y los automorfismos del disco, en inglés
- [Morera's theorem](https://en.wikipedia.org/wiki/Morera%27s_theorem) · la recíproca de Cauchy-Goursat, en inglés
- [numpy.roots](https://numpy.org/doc/stable/reference/generated/numpy.roots.html) · raíces de un polinomio como valores propios de la matriz compañera, en inglés
- [numpy.fft.fft](https://numpy.org/doc/stable/reference/generated/numpy.fft.fft.html) · la FFT, en inglés
- [Mathlib: teorema de Liouville](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Analysis/Complex/Liouville.html) · el teorema formalizado en Lean, en inglés

---

# La versión homológica del teorema de Cauchy

*El teorema de Cauchy del capítulo 6 y la fórmula del capítulo 7 valen en un disco. Pero las singularidades viven en regiones con agujeros, y ahí un camino cerrado puede dar vueltas alrededor de un agujero y la integral ya no se anula. Este capítulo cambia la condición: en lugar de exigirle a la región que no tenga agujeros, se le exige al camino que no dé vueltas alrededor de ninguno. Con cadenas y ciclos (caminos sumados con coeficientes enteros) se define cuándo un ciclo es homólogo a cero (homologous to zero), se prueba que la integral de una función holomorfa sobre él es cero y que la fórmula integral de Cauchy vale con el índice como multiplicador. La demostración completa es la de Dixon, que usa integrales con un parámetro y el teorema de Liouville. Al final, en las regiones simplemente conexas, toda holomorfa tiene primitiva y, si no se anula, logaritmo y raíces. El hilo es 1/(z(z − 2)), con agujeros en 0 y en 2, cuya integral solo depende de cuántas vueltas da el ciclo alrededor de cada uno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [capítulo 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html) probó el teorema de Cauchy en un disco (la integral de una holomorfa sobre un camino cerrado del disco vale cero) y definió el **índice** $n(\gamma,a)=\frac1{2\pi i}\oint_\gamma\frac{dz}{z-a}$, un entero que no cambia dentro de cada componente conexa del complemento de $\gamma^*$ y vale $0$ en la no acotada. El [capítulo 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) agregó la fórmula integral de Cauchy en un disco, las derivadas, el desarrollo de Taylor y el teorema de Liouville. Todo eso ocurre en discos. Pero las singularidades de las funciones reales de interés (polos, ramas) dejan **agujeros**, y en una región con agujeros un camino cerrado puede rodearlos: la integral de $1/z$ sobre una circunferencia vale $2\pi i$ aunque $1/z$ sea holomorfa en todo el plano perforado.

¿Qué condición sobre el camino, y no sobre la región, garantiza que $\int_\gamma f\,dz=0$ para **toda** $f$ holomorfa en $\Omega$? Que el camino no dé vueltas alrededor de ningún punto que quede fuera de $\Omega$. El coloreado de dominio sigue como hilo ([cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#el-coloreado-de-dominio)): el tono es el argumento de la función, el brillo en anillos es su módulo, un cero de orden $n$ da $n$ vueltas antihorarias de los colores y un polo, $n$ vueltas horarias.

*Diagrama: **El hilo del capítulo.** Coloreado de dominio de $1/(z(z-2))$ en $[-1{,}6;3{,}6]\times[-1{,}9;1{,}9]$: dos polos, en $0$ y en $2$, donde los colores giran en sentido horario. Tres ciclos antihorarios (una circunferencia alrededor de $0$, una alrededor de $2$ y una que rodea a los dos) con sus índices $n_0$ y $n_2$ y el valor de la integral: $-\pi i$, $+\pi i$ y $0$. El valor es $\pi i\,(n_2-n_0)$: solo cuentan las vueltas alrededor de cada agujero.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-diagrama-1))

## Cadenas y ciclos, e integración sobre ellos

> **Imagínalo así.** Una libreta de viajes: cada línea dice «recorrí este camino tantas veces». Hacerlo al revés se anota con signo menos, y dos líneas del mismo camino se suman. La integral mira solo el saldo de la libreta, no el orden de las líneas ni cómo se parametrizó cada viaje. Un **ciclo** es una libreta donde cada viaje vuelve al punto de partida.

Se empieza con un camino cerrado y la función del hilo. Sus fracciones simples ([cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html)) son $\frac1{z(z-2)}=\frac12\bigl(\frac1{z-2}-\frac1z\bigr)$, y bastan para calcular su integral con solo la definición del índice.

**Observación 8.1** (La galería). $\dfrac1{z(z-2)}$ es la pieza de este capítulo (aparecía en el [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html) como función de un laboratorio): polos simples en $0$ y $2$, con «residuos» (*residues*) $-\tfrac12$ y $\tfrac12$, los coeficientes de las fracciones simples, holomorfa en $\Omega=\mathbb C\setminus\{0,2\}$. Vuelve en el [cap. 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html) y en el [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html).

**Proposición 8.2** (la integral del hilo). Sea $\gamma$ un camino cerrado en $\mathbb C\setminus\{0,2\}$ y $n_0=n(\gamma,0)$, $n_2=n(\gamma,2)$. Entonces

$$
\oint_\gamma\frac{dz}{z(z-2)}=\pi i\,(n_2-n_0) .\tag{8.1}
$$

**Demostración · [Proposición 8.2](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-hilo).** Por las fracciones simples, la integral es $\frac12\oint_\gamma\frac{dz}{z-2}-\frac12\oint_\gamma\frac{dz}{z}$, y por la definición del índice, $\oint_\gamma\frac{dz}{z-a}=2\pi i\,n(\gamma,a)$. Queda $\frac12\,2\pi i\,n_2-\frac12\,2\pi i\,n_0$. $\blacksquare$

∎

Con la circunferencia $\lvert z\rvert=1$ (antihoraria) los índices son $(n_0,n_2)=(1,0)$ y la integral vale $-\pi i=-3{,}141593\,i$; con $\lvert z-2\rvert=1$, $(0,1)$ y $+3{,}141593\,i$; con $\lvert z-1\rvert=3$, que rodea a los dos, $(1,1)$ y $0$. En el laboratorio se dibuja un ciclo cualquiera.

> **Laboratorio interactivo: Dibuja un ciclo en una región con agujeros y mira el índice de cada agujero decidir si la integral se anula**
>
> Elige una función y un ciclo (una circunferencia, dos vueltas, un ocho o un conmutador), arrástralo, cambia su tamaño o dibuja el tuyo a mano. Junto a cada cruz, que es un agujero de $\Omega=\mathbb C\setminus\{0,2\}$, aparece el índice del ciclo. La lectura compara la integral numérica con lo que predicen los índices, y avisa si el ciclo es homólogo a cero (índice $0$ en los dos agujeros). Arranca con $\lvert z\rvert=1$ y $1/(z(z-2))$: $n_0=1$, $n_2=0$ y la integral vale $-\pi i=-3{,}141593\,i$. Pasa a $e^z$: vale $0$ para todo ciclo. Con $1/(z(z-2))$ agranda la circunferencia hasta rodear a los dos agujeros y mira qué le pasa a la integral.
>
> Arrastra el ciclo con el ratón o el dedo, o usa los deslizadores; con «Dibujar» traza uno a mano (se cierra solo al soltar). Los números junto a las cruces son los índices n₀ y n₂. Colores del fondo: tono = argumento, anillos de brillo = duplicar el módulo, como en el [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#el-coloreado-de-dominio).
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-lab-1

*Diagrama: **Seis ciclos y su integral.** Circunferencia en $0$ $(1,0)$: $-\pi i$. Circunferencia en $2$ $(0,1)$: $+\pi i$. Circunferencia que rodea a los dos $(1,1)$: $0$. Dos vueltas en $0$ $(2,0)$: $-2\pi i$. Ocho, con una vuelta antihoraria en $0$ y una horaria en $2$, $(1,-1)$: $-2\pi i$. Conmutador $(0,0)$: $0$. En cada caso, $\pi i(n_2-n_0)$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-diagrama-2))

Un solo camino cerrado no alcanza. El ocho se recorre en una sola pieza, pero sus índices son $+1$ y $-1$: hay que poder sumar caminos con coeficientes enteros.

**Definición 8.3** (cadena y ciclo). Sea $\Omega$ abierto. Una **cadena** (*chain*) en $\Omega$ es una suma formal $\Gamma=n_1\gamma_1+\dots+n_m\gamma_m$ de caminos $\gamma_k$ en $\Omega$ (como en el [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html): continuos y $C^1$ a trozos), con $n_k\in\mathbb Z$. Su **traza** es $\Gamma^*=\bigcup\gamma_k^*$, y para $f$ continua en $\Gamma^*$,

$$
\int_\Gamma f\,dz=\sum_{k=1}^mn_k\int_{\gamma_k}f\,dz .\tag{8.2}
$$

Dos cadenas son **iguales** si dan la misma integral para toda $f$ continua en un abierto que contenga las dos trazas. Un **ciclo** (*cycle*) es una cadena que es suma de caminos cerrados. Para $a\notin\Gamma^*$ el índice de un ciclo es $n(\Gamma,a)=\sum n_k\,n(\gamma_k,a)=\frac1{2\pi i}\int_\Gamma\frac{dz}{z-a}$.

Con esa igualdad las propiedades de la integral del cap. 6 son álgebra: $-\gamma$ es $\gamma$ recorrido al revés; si $\gamma$ se parte en dos tramos, $\gamma=\gamma_1+\gamma_2$; y reparametrizar no cambia la cadena. La integral y el índice son lineales en la cadena: $n(\Gamma+\Gamma',a)=n(\Gamma,a)+n(\Gamma',a)$ y $n(-\Gamma,a)=-n(\Gamma,a)$. El índice de un ciclo sigue siendo un entero, por serlo el de cada camino cerrado.

El ejemplo que más se usa es el de cortar un rectángulo. Si $R=[a,b]\times[c,d]$ y $\partial R$ es su borde recorrido en sentido antihorario (los cuatro lados, como en la demostración de Goursat del cap. 6), se corta con la recta vertical $x=t$, $a<t<b$, en $R_1=[a,t]\times[c,d]$ y $R_2=[t,b]\times[c,d]$.

**Lema 8.4** (los lados comunes se cancelan). Con ese corte, $\partial R_1+\partial R_2=\partial R$ como cadenas.

**Demostración · [Lema 8.4](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-rectangulos).** El lado de abajo de $R$ es la suma de los de abajo de $R_1$ y $R_2$ (propiedad de partir un camino), y lo mismo el de arriba; el lado izquierdo de $R$ es el de $R_1$ y el derecho el de $R_2$. Queda el lado $x=t$: en $\partial R_1$ se recorre hacia arriba, y en $\partial R_2$, hacia abajo. Como $\int_{\gamma^-}f\,dz=-\int_\gamma f\,dz$, las dos integrales se cancelan para toda $f$ continua. $\blacksquare$

∎

Es la cancelación de aristas con que el cap. 6 dividió un rectángulo en cuatro para Goursat. No usa que $f$ sea holomorfa: es la cadena la que se simplifica, no la función.

*Diagrama: **Sumar cadenas.** El rectángulo $R=[-1,3]\times[-1,1]$ cortado por $x=1$ en $R_1$ (azul) y $R_2$ (verde), ambos antihorarios; el lado común, en naranja, se recorre hacia arriba en uno y hacia abajo en el otro. A la derecha, la tabla de coeficientes de las siete aristas: el lado común queda con $+1-1=0$ y la suma es $\partial R$. Con $1/(z(z-2))$ las integrales son $-\pi i$ y $+\pi i$, con suma $0=\oint_{\partial R}$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-diagrama-3))

> **Laboratorio interactivo: Suma y resta caminos como si fueran números: una cadena que se cancela con otra**
>
> Mueve la recta vertical que parte el rectángulo $R=[-1,3]\times[-1,1]$ en $R_1$ y $R_2$ (arrastrándola o con el deslizador). La tabla muestra el coeficiente de cada una de las siete aristas en $\partial R_1$, en $\partial R_2$ y en la suma; la lectura compara $\oint_{\partial R_1}f+\oint_{\partial R_2}f$ con $\oint_{\partial R}f$. Arranca con $t=1$, $f=1/(z(z-2))$: $-\pi i$ y $+\pi i$ suman $0$. Elige $\bar z$ (no holomorfa) y mira que la suma sigue siendo el borde de $R$ ($16i$, el doble del área por $i$). Después cambia a $R_1-R_2$ y mira el lado común duplicarse en lugar de cancelarse.
>
> Arrastra la recta vertical (o usa el deslizador). El lado común aparece dos veces, una en cada rectángulo y con sentidos contrarios; cuando se suman los dos rectángulos, esas dos aristas se cancelan y queda el borde de R. Con «R₁ − R₂» no se cancelan: se duplican.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-lab-2

## Ciclos homólogos a cero

> **Imagínalo así.** Dos recorridos de una ciudad con dos plazas en obras son «el mismo» si cada uno da el mismo número de vueltas netas a cada plaza, sin importar las calles que usó. La **homología** (*homology*) es esa contabilidad por agujeros.

**Definición 8.5** (ciclo homólogo a cero). Sea $\Omega\subset\mathbb C$ abierto y $\Gamma$ un ciclo en $\Omega$. Se dice que $\Gamma$ es **homólogo a cero** (*homologous to zero*) en $\Omega$, y se escribe $\Gamma\sim0$, si

$$
n(\Gamma,a)=0\qquad\text{para todo }a\in\mathbb C\setminus\Omega .\tag{8.3}
$$

Dos ciclos $\Gamma_0,\Gamma_1$ son **homólogos** si $\Gamma_0-\Gamma_1\sim0$, es decir, si tienen el mismo índice en cada punto fuera de $\Omega$.

Por la linealidad del índice, la homología es una relación de equivalencia compatible con sumas y múltiplos. Si $\Omega=\mathbb C$ la condición no pide nada y todo ciclo es homólogo a cero. En la región del hilo, $\Omega=\mathbb C\setminus\{0,2\}$, el complemento es $\{0,2\}$, y un ciclo es homólogo a cero si y solo si $n_0=n_2=0$; dos ciclos son homólogos si y solo si tienen los mismos $(n_0,n_2)$.

El caso que el cap. 6 ya cubría es el de un disco.

**Proposición 8.6** (en un disco todo ciclo es homólogo a cero). Si $\Omega=D(c,r)$ y $\Gamma$ es un ciclo en $\Omega$, entonces $\Gamma\sim0$.

**Demostración · [Proposición 8.6](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-disco).** Sea $a\notin\Omega$. El conjunto $\mathbb C\setminus D(c,r)$ es conexo, no acotado y no toca a $\Gamma^*\subset\Omega$, así que está contenido en una sola componente conexa de $\mathbb C\setminus\Gamma^*$, y esa es la no acotada. Por el [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html) el índice de cada camino cerrado es constante en esa componente y vale $0$ ahí; sumando sobre los caminos de $\Gamma$, $n(\Gamma,a)=0$. $\blacksquare$

∎

En una región con agujeros hay ciclos que sí rodean. Uno interesante es el **conmutador** (*commutator*): partiendo del punto $1$, se recorre un lazo $a$ alrededor de $0$ (la circunferencia $\lvert z\rvert=1$), un lazo $b$ alrededor de $2$ ($\lvert z-2\rvert=1$), luego $a$ al revés y $b$ al revés (por circunferencias de radio $0{,}8$ para que se vean los cuatro trazos, unidas por segmentos que se recorren ida y vuelta y se cancelan). Como cadena es $a+b-a'-b'$, y por la linealidad $n_0=1-1=0$ y $n_2=1-1=0$. Es un ciclo homólogo a cero. Y, sin embargo, no se puede encoger a un punto sin pasar por $0$ o por $2$: el orden en que se recorren los lazos importa para la forma del camino y es invisible para el índice.

*Diagrama: **Homólogo a cero no es lo mismo que contráctil.** A la izquierda, el conmutador $a\,b\,a^{-1}b^{-1}$ con base en $1$: cada agujero queda rodeado una vez en cada sentido, índices $(0,0)$ e integral $0$. A la derecha, un ocho, con índices $(1,-1)$ e integral $-2\pi i$: no es homólogo a cero. Abajo, la regla: homotópico a cero implica homólogo a cero, pero no al revés.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-diagrama-4))

Si un camino cerrado se deforma de forma continua dentro de $\Omega$ hasta un punto (es **homotópico** (*homotopic*) a cero), es homólogo a cero: para $a\notin\Omega$ el índice del camino deformado varía de forma continua con la deformación (por la estimación ML (*ML estimate*, del cap. 6: la integral no pasa de máximo por longitud)) y es entero, luego es constante, y vale $0$ al final. La recíproca es falsa, como muestra el conmutador (ver *Para investigar*). El teorema de este capítulo pide lo débil, la homología, y por eso es más fuerte.

> **Laboratorio interactivo: Deforma dos ciclos en una región con agujeros y mira si son homólogos comparando sus índices en cada agujero**
>
> Dos ciclos, A (azul) y B (verde), con forma a elegir (circunferencia, dos vueltas, ocho, conmutador), tamaño y posición. Arrastra el punto de cada ciclo o usa los deslizadores. La tabla da los índices de A, de B y de $A-B$ en $0$ y en $2$, y la integral de la función elegida sobre cada uno. Arranca con A $=\lvert z\rvert=1$ y B, una circunferencia de radio $0{,}7$ centrada en $-0{,}3+0{,}2i$: los dos tienen índices $(1,0)$, son homólogos y la integral de $1/(z(z-2))$ vale $-3{,}141593\,i$ sobre ambos. Cambia B a un ocho y mira cómo dejan de ser homólogos y la diferencia deja de ser $0$. Prueba el conmutador contra una circunferencia pequeña alrededor de $1$.
>
> Arrastra el punto de cada ciclo para trasladarlo, o usa los deslizadores para cambiar tamaño y posición. Dos ciclos son homólogos en Ω = ℂ∖{0, 2} cuando tienen el mismo índice en 0 y en 2; entonces las integrales de toda función holomorfa en Ω coinciden.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-lab-3

## Funciones analíticas definidas por integrales con un parámetro

> **Imagínalo así.** Un micrófono en cada punto $w$ de un camino emite una señal $\varphi(w)$, y el oyente en $z$ recibe cada señal atenuada por la distancia compleja $1/(w-z)$. Mientras el oyente no esté sobre el camino, un pequeño paso suyo cambia el total de forma suave. Si cruza el camino, algo salta.

La demostración de Dixon necesita fabricar funciones holomorfas con una integral. El resultado es el siguiente.

**Teorema 8.7** (integrales con un parámetro). Sea $\gamma:[a,b]\to\mathbb C$ un camino, $U\subset\mathbb C$ abierto y $\varphi:U\times\gamma^*\to\mathbb C$ continua, tal que para cada $w\in\gamma^*$ la función $z\mapsto\varphi(z,w)$ es holomorfa en $U$. Entonces

$$
F(z)=\int_\gamma\varphi(z,w)\,dw\tag{8.4}
$$

es holomorfa en $U$.

**Demostración · [Teorema 8.7](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-parametro).** *$F$ es continua.* Sea $z_0\in U$ y $\overline D(z_0,\rho)\subset U$. Como $\varphi$ es continua en el compacto $\overline D(z_0,\rho)\times\gamma^*$, es uniformemente continua: dado $\varepsilon>0$ hay $\delta\in(0,\rho)$ con $\lvert\varphi(z,w)-\varphi(z_0,w)\rvert<\varepsilon$ para todo $w\in\gamma^*$ si $\lvert z-z_0\rvert<\delta$. Por la estimación ML (cap. 6), $\lvert F(z)-F(z_0)\rvert\le\varepsilon\,L(\gamma)$.

*Morera.* Sea $T$ un triángulo cerrado dentro de $D(z_0,\rho)$. Parametrizando $\partial T$ por $s\in[0,3]$ (tres tramos) y $\gamma$ por $t\in[a,b]$, el integrando $\varphi(\sigma(s),\gamma(t))\sigma'(s)\gamma'(t)$ es continuo a trozos sobre el rectángulo de parámetros, así que se puede cambiar el orden de integración (Fubini para integrales de funciones continuas a trozos sobre rectángulos compactos):

$$
\oint_{\partial T}F(z)\,dz=\int_\gamma\Bigl(\oint_{\partial T}\varphi(z,w)\,dz\Bigr)dw=0 ,
$$

porque para cada $w$ la función $\varphi(\cdot,w)$ es holomorfa en el disco y el teorema de Cauchy en un disco ([cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html)) da $0$ en el paréntesis. Por el teorema de Morera del cap. 6, $F$ es holomorfa en $D(z_0,\rho)$. $\blacksquare$

∎

El caso que más se usa es el de $\varphi(z,w)=g(w)/(w-z)$, que es holomorfa en $z$ fuera de $w$.

**Corolario 8.8** (la integral de tipo Cauchy). Sea $\gamma$ un camino y $g$ continua en $\gamma^*$. Entonces

$$
F(z)=\int_\gamma\frac{g(w)}{w-z}\,dw\tag{8.5}
$$

es holomorfa en $\mathbb C\setminus\gamma^*$, y $F^{(k)}(z)=k!\int_\gamma\frac{g(w)}{(w-z)^{k+1}}\,dw$ para todo $k\ge0$.

**Demostración · [Corolario 8.8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-cauchy-tipo).** $\varphi(z,w)=g(w)/(w-z)$ es continua en $(\mathbb C\setminus\gamma^*)\times\gamma^*$ y holomorfa en $z$, y el teorema da la holomorfía. Para las derivadas, sea $z\notin\gamma^*$, $\delta=\operatorname{dist}(z,\gamma^*)$ y $\lvert h\rvert<\delta/2$. Con $x=w-z$ se verifica $x^{-k}-(x-h)^{-k}=-h\,k\int_0^1(x-sh)^{-k-1}ds$, de modo que $\frac{(x-h)^{-k}-x^{-k}}{h}\to kx^{-k-1}$ cuando $h\to0$, uniformemente en $w\in\gamma^*$ (allí $\lvert x\rvert\ge\delta$ y $\lvert x-sh\rvert\ge\delta/2$). Como $g$ está acotada en $\gamma^*$, se puede pasar al límite bajo la integral en $\frac{G_k(z+h)-G_k(z)}{h}$ con $G_k(z)=\int_\gamma g(w)(w-z)^{-k}dw$ y queda $G_k'=k\,G_{k+1}$. Por inducción, $F=G_1$ y $F^{(k)}=k!\,G_{k+1}$. $\blacksquare$

∎

Es la integral de la fórmula de Cauchy, pero con $g$ cualquiera, no los valores de una holomorfa. El ejemplo más claro tiene respuesta cerrada.

**Ejemplo 8.9** (un segmento con densidad constante). Sea $\gamma=[-1,1]$ y $g=\varphi=1$. Entonces $F(z)=\int_{-1}^1\frac{dw}{w-z}=\operatorname{Log}\frac{z-1}{z+1}$ para $z\notin[-1,1]$. En efecto, el cociente $q(z)=\frac{z-1}{z+1}$ es real $\le0$ solo si $z\in(-1,1]$, así que $\operatorname{Log}q$ es holomorfa en $\mathbb C\setminus[-1,1]$ con derivada $q'/q=\frac1{z-1}-\frac1{z+1}$, que es $\int_{-1}^1\frac{dw}{(w-z)^2}$ (el corolario con $k=1$); las dos funciones difieren en una constante y ambas tienden a $0$ en el infinito. Por ejemplo, $F(i)=\operatorname{Log}i=\tfrac{\pi}2i=1{,}570796\,i$.

En un punto $x\in(-1,1)$, acercándose por arriba, $q$ tiende al eje real negativo con parte imaginaria positiva y $\operatorname{Arg}q\to\pi$; por abajo, $\to-\pi$. Entonces $F(x+i0)-F(x-i0)=2\pi i=2\pi i\,\varphi(x)$: $F$ es holomorfa a cada lado del camino, pero **salta** al cruzarlo, y el salto es $2\pi i$ por la densidad. Con $\varphi(w)=w$ el mismo cálculo da $F(z)=2+z\operatorname{Log}\frac{z-1}{z+1}$, con salto $2\pi ix$ y $F(i)=2-\tfrac\pi2=0{,}429204$ (ejercicio 5).

*Diagrama: **La integral con parámetro y su salto.** A la izquierda, el coloreado de dominio de $F(z)=\operatorname{Log}\frac{z-1}{z+1}$: holomorfa fuera del segmento $[-1,1]$ (colores suaves), con un salto de color a lo largo de él, donde el argumento de $F$ pasa de cerca de $\pi$ (arriba) a cerca de $-\pi$ (abajo). A la derecha, $\operatorname{Im}F(iy)$: $\pi-2\arctan y$ para $y>0$ y $-\pi-2\arctan y$ para $y<0$; el salto en $y=0$ es $2\pi$, y en $y=1$ vale $\pi/2$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-diagrama-5))

> **Laboratorio interactivo: Mueve z y mira la función ∫ φ(w)/(w − z) dw definida a cada lado del camino, con su salto al cruzarlo**
>
> Elige el camino (el segmento $[-1,1]$ o la circunferencia $\lvert w\rvert=1$) y la densidad $\varphi$, y arrastra $z$. El coloreado es el de $F$. La lectura da $F(z)$, la derivada medida en cuatro direcciones (se parecen: $F$ es holomorfa a cada lado) y el valor de $F$ justo a ambos lados del camino, con su diferencia comparada con $2\pi i\,\varphi$. Arranca en el segmento con $\varphi=1$ y $z=i$, donde $F(i)=\tfrac\pi2i=1{,}570796\,i$. Con la circunferencia verás que dentro vale la parte analítica de $\varphi$ y fuera, su parte con potencias negativas.
>
> Arrastra z (o usa los deslizadores) y cruza el camino: a cada lado F es holomorfa, y al cruzarlo salta exactamente 2πi·φ. Colores: tono = argumento de F, anillos = duplicar el módulo, como en el [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#el-coloreado-de-dominio).
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-lab-4

Falta una propiedad más de funciones con parámetro, que sale de la definición de derivada: el cociente incremental de una holomorfa.

**Lema 8.10** (el cociente incremental es continuo y holomorfo). Sea $f$ holomorfa en un abierto $\Omega$. Se define $g:\Omega\times\Omega\to\mathbb C$ por $g(z,w)=\dfrac{f(w)-f(z)}{w-z}$ si $z\ne w$ y $g(z,z)=f'(z)$. Entonces $g$ es continua en $\Omega\times\Omega$, y para cada $w$, $z\mapsto g(z,w)$ es holomorfa en $\Omega$.

**Demostración · [Lema 8.10](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-cociente).** *Holomorfa en $z$.* En $\Omega\setminus\{w\}$ es un cociente de holomorfas con denominador no nulo. Cerca de $w$, $f(z)=\sum_{n\ge0}a_n(z-w)^n$ en un disco $D(w,r)\subset\Omega$ ([cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html)), y entonces $g(z,w)=\sum_{n\ge1}a_n(z-w)^{n-1}$ en ese disco (incluido $z=w$, donde da $a_1=f'(w)$): una serie de potencias, holomorfa.

*Continua.* Fuera de la diagonal es evidente. En un punto $(a,a)$ sea $D(a,r)\subset\Omega$. Para $z,w\in D(a,r)$ el segmento que los une está en el disco, y $\frac d{dt}f\bigl(w+t(z-w)\bigr)=f'\bigl(w+t(z-w)\bigr)(z-w)$ da, para todo par (también $z=w$),

$$
g(z,w)=\int_0^1f'\bigl(w+t(z-w)\bigr)\,dt .\tag{8.6}
$$

La derivada $f'$ es continua (es holomorfa, por el cap. 7), y una integral sobre $[0,1]$ de una función continua en $(t,z,w)$ es continua en $(z,w)$. $\blacksquare$

∎

## El teorema y la fórmula integral de Cauchy en su forma homológica

Con índices en lugar de discos, la fórmula integral del cap. 7 se enuncia para cualquier región. La demostración es la de Dixon (sección siguiente); aquí se enuncia y se saca el resto.

**Teorema 8.11** (fórmula integral de Cauchy, forma homológica). Sea $\Omega\subset\mathbb C$ abierto, $f$ holomorfa en $\Omega$ y $\Gamma$ un ciclo en $\Omega$ **homólogo a cero** en $\Omega$. Entonces, para todo $a\in\Omega\setminus\Gamma^*$,

$$
n(\Gamma,a)\,f(a)=\frac1{2\pi i}\int_\Gamma\frac{f(w)}{w-a}\,dw .\tag{8.7}
$$

El factor $n(\Gamma,a)$ es nuevo: con una circunferencia recorrida una vez, $n=1$ y es la fórmula del cap. 7; con dos vueltas, $n=2$ y la integral duplica a $f(a)$; con un ciclo que no rodea a $a$, $n=0$ y la integral vale $0$.

**Teorema 8.12** (Cauchy en su forma homológica). Con las mismas hipótesis: (a) (**teorema de Cauchy**) $\displaystyle\int_\Gamma f\,dz=0$; (b) (**derivadas**) $n(\Gamma,a)\,f^{(k)}(a)=\dfrac{k!}{2\pi i}\displaystyle\int_\Gamma\frac{f(w)}{(w-a)^{k+1}}\,dw$ para $a\in\Omega\setminus\Gamma^*$ y $k\ge0$.

**Demostración · [Teorema 8.12](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-homologico).** *(a).* El conjunto $\Omega\setminus\Gamma^*$ no es vacío: $\Gamma^*$ es una unión finita de imágenes de intervalos por funciones $C^1$ a trozos, que tienen medida cero y no cubren ningún disco. Sea $a$ en él y $F(z)=(z-a)f(z)$, holomorfa en $\Omega$ con $F(a)=0$. Por el [Teorema 8.11](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-formula) aplicado a $F$:

$$
0=n(\Gamma,a)F(a)=\frac1{2\pi i}\int_\Gamma\frac{(w-a)f(w)}{w-a}\,dw=\frac1{2\pi i}\int_\Gamma f(w)\,dw .
$$

*(b).* En el abierto $\Omega\setminus\Gamma^*$, $n(\Gamma,\cdot)$ es localmente constante ([cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html)), así que la derivada $k$-ésima del lado izquierdo de [(8.7)](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#eq:vc08-formula) es $n(\Gamma,a)f^{(k)}(a)$. El lado derecho es una integral de tipo Cauchy con $g=f/(2\pi i)$ sobre $\Gamma$, cuya derivada $k$-ésima, por el [Corolario 8.8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-cauchy-tipo), es $\frac{k!}{2\pi i}\int_\Gamma f(w)(w-a)^{-k-1}dw$. $\blacksquare$

∎

De (a) sale lo que le da el nombre al capítulo: lo único que importa es la clase de homología.

**Corolario 8.13** (invariancia por homología). Si $\Gamma_0$ y $\Gamma_1$ son ciclos homólogos en $\Omega$ y $f$ es holomorfa en $\Omega$, entonces $\int_{\Gamma_0}f\,dz=\int_{\Gamma_1}f\,dz$.

**Demostración · [Corolario 8.13](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-invariancia).** $\Gamma_0-\Gamma_1\sim0$, y por el [Teorema 8.12](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-homologico) (a) y la linealidad, $\int_{\Gamma_0}f-\int_{\Gamma_1}f=\int_{\Gamma_0-\Gamma_1}f=0$. $\blacksquare$

∎

El teorema de Cauchy en un disco ([cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html)) y la fórmula del [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) son el caso $\Omega=D$ (por el [Proposición 8.6](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-disco)) con $\Gamma$ una circunferencia. En el hilo, la fórmula da un caso con índice mayor que 1:

**Ejemplo 8.14** (la fórmula con índice 2). Sea $\Omega=\mathbb C\setminus\{2\}$, $f(z)=e^z/(z-2)$ y $\Gamma$ la circunferencia $\lvert z\rvert=1$ recorrida dos veces. Como $n(\Gamma,2)=0$, $\Gamma\sim0$ en $\Omega$, y $n(\Gamma,0)=2$. La fórmula del [Teorema 8.11](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-formula) en $a=0$ da

$$
\int_\Gamma\frac{e^w}{w(w-2)}\,dw=2\pi i\cdot2\,f(0)=4\pi i\cdot\frac{1}{-2}=-2\pi i=-6{,}283185\,i .
$$

La aplicación práctica se resume en un procedimiento.

*Diagrama: **¿Se puede aplicar el teorema?** Diagrama de flujo para calcular $\int_\Gamma f\,dz$: (1) comprobar que $f$ es holomorfa en $\Omega$ y $\Gamma\subset\Omega$; (2) calcular $n(\Gamma,a)$ para cada agujero $a$; (3) si todos son $0$, la integral es $0$; (4) si no, mirar si $f$ tiene primitiva en $\Omega$ (entonces también es $0$); (5) si no, la integral es $\sum_jn(\Gamma,a_j)\oint_{c_j}f$, con $c_j$ un círculo pequeño en cada agujero (cap. 10). Para $1/(z(z-2))$ eso es $\pi i(n_2-n_0)$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-diagrama-6))

### Práctica (en la terminal): Calcula la integral de 1/(z(z − 2)) sobre varios ciclos y compárala con los índices

Vas a integrar $1/(z(z-2))$ sobre ocho ciclos de $\mathbb C\setminus\{0,2\}$ (circunferencias, un cuadrado, dos vueltas, un ocho y un conmutador) y a calcular sus índices contando cuánto gira el ángulo de $z-a$. Trabaja en la carpeta `compleja` del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), con el entorno activado:

```
# Windows
cd $HOME\compleja
.venv\Scripts\activate

# macOS y Linux
cd ~/compleja
source .venv/bin/activate
```

1. Guarda este programa como `ciclos.py` y ejecútalo con `python ciclos.py`.

```
"""Integral de 1/(z(z - 2)) sobre ciclos de la región plana sin los puntos 0 y 2: solo importan los índices.

Uso: python ciclos.py
"""
import numpy as np
import matplotlib.pyplot as plt

X, W = np.polynomial.legendre.leggauss(8)          # nodos y pesos de Gauss en [-1, 1]

def circulo(c, r, n=200, sentido=1, vueltas=1):
    """Polígono inscrito de n vértices por vuelta en la circunferencia |z - c| = r."""
    t = np.linspace(0, 2 * np.pi * vueltas, n * vueltas, endpoint=False)
    return c + r * np.exp(1j * sentido * t)

def f(z):
    return 1 / (z * (z - 2))

def integral(P, g):
    """Integral de g sobre el polígono cerrado de vértices P: Gauss en cada lado."""
    dz = np.roll(P, -1) - P
    z = P[:, None] + dz[:, None] * (X[None, :] + 1) / 2
    return np.sum(g(z) * dz[:, None] * W[None, :] / 2)

def indice(P, a):
    """Vueltas de P alrededor de a: cambio total del ángulo de P - a, entre 2π."""
    ang = np.angle(P - a)
    paso = np.diff(np.append(ang, ang[0]))
    paso = (paso + np.pi) % (2 * np.pi) - np.pi     # cada lado gira menos de π
    return paso.sum() / (2 * np.pi)

cuadrado = np.array([-1 - 1j, 1 - 1j, 1 + 1j, -1 + 1j])
cuadrado = np.concatenate([np.linspace(cuadrado[k], cuadrado[(k + 1) % 4], 50, endpoint=False) for k in range(4)])

# Un ciclo es una lista de caminos cerrados; su integral y su índice son la suma de los de cada uno.
CICLOS = {
    "círculo |z| = 1": [circulo(0, 1)],
    "círculo |z - 2| = 1": [circulo(2, 1)],
    "círculo |z - 1| = 3": [circulo(1, 3)],
    "círculo |z - 1| = 0.4": [circulo(1, 0.4)],
    "cuadrado de lado 2 en 0": [cuadrado],
    "dos vueltas en |z| = 1": [circulo(0, 1, vueltas=2)],
    "ocho (+1 en 0, -1 en 2)": [circulo(0, 1), circulo(2, 1, sentido=-1)],
    "conmutador a b a^-1 b^-1": [circulo(0, 1), circulo(2, 1), circulo(0, 0.8, sentido=-1), circulo(2, 0.8, sentido=-1)],
}

print("ciclo                          n0   n2   integral numérica        pi i (n2 - n0)")
for nombre, ciclo in CICLOS.items():
    n0 = round(sum(indice(P, 0) for P in ciclo))
    n2 = round(sum(indice(P, 2) for P in ciclo))
    I = sum(integral(P, f) for P in ciclo)
    esperado = 1j * np.pi * (n2 - n0)
    print(f"{nombre:28s} {n0:4d} {n2:4d}   {round(I.real, 9) + 0.0:+.6f} {round(I.imag, 9) + 0.0:+.6f} i    {esperado.imag:+.6f} i")

fig, ejes = plt.subplots(2, 4, figsize=(13, 6.4))
for ax, (nombre, ciclo) in zip(ejes.flat, CICLOS.items()):
    for P in ciclo:
        Q = np.append(P, P[0])
        ax.plot(Q.real, Q.imag, lw=1.4)
    ax.plot([0, 2], [0, 0], "kx", ms=9, mew=2)
    ax.set_title(nombre, fontsize=9)
    ax.set_aspect("equal")
    ax.set_xlim(-2.5, 4.5)
    ax.set_ylim(-3.5, 3.5)
fig.tight_layout()
plt.savefig("ciclos.png", dpi=110)
plt.show()
```

2. Agrega al diccionario `CICLOS` un ciclo propio (por ejemplo, tres vueltas alrededor de `2`, o una circunferencia centrada en `1` de radio `1.2`) y predice la última columna antes de ejecutar. En esta máquina, la salida fue:

```
ciclo                          n0   n2   integral numérica        pi i (n2 - n0)
círculo |z| = 1                 1    0   +0.000000 -3.141593 i    -3.141593 i
círculo |z - 2| = 1             0    1   +0.000000 +3.141593 i    +3.141593 i
círculo |z - 1| = 3             1    1   +0.000000 +0.000000 i    +0.000000 i
círculo |z - 1| = 0.4           0    0   +0.000000 +0.000000 i    +0.000000 i
cuadrado de lado 2 en 0         1    0   +0.000000 -3.141593 i    -3.141593 i
dos vueltas en |z| = 1          2    0   +0.000000 -6.283185 i    -6.283185 i
ocho (+1 en 0, -1 en 2)         1   -1   +0.000000 -6.283185 i    -6.283185 i
conmutador a b a^-1 b^-1        0    0   +0.000000 +0.000000 i    +0.000000 i
```

**Qué observar:** la columna de la integral coincide con $\pi i(n_2-n_0)$ en los ocho ciclos, sin importar si son circunferencias, un cuadrado o un ocho: el cuadrado y la circunferencia que rodean solo a $0$ dan lo mismo, $-\pi i$. El conmutador, que da cuatro vueltas, vale $0$ porque sus índices son $(0,0)$, y las dos vueltas en $0$ valen el doble que una. El cálculo del índice usa solo el cambio del ángulo, sin ninguna integral: un entero (se redondea) que decide el valor.

El mapa de dependencias de todo el capítulo es el siguiente.

*Diagrama: **Qué implica qué.** Arriba, lo que viene de antes: Morera y Cauchy en un disco (cap. 6) y Liouville (cap. 7). De Morera y Cauchy sale el teorema de las integrales con parámetro, y con el lema del cociente incremental y Liouville, la demostración de Dixon. De Dixon sale la fórmula homológica; de ella, el teorema de Cauchy homológico (aplicándola a $(z-a)f$) y la invariancia por homología; y para regiones simplemente conexas, primitiva, logaritmo y raíces.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-diagrama-7))

## La demostración de Dixon

Dixon probó el [Teorema 8.11](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-formula) sin ninguna construcción geométrica: define una función auxiliar, prueba que es entera y que tiende a cero, y concluye con Liouville. Los pasos son los de la figura.

*Diagrama: **La demostración de Dixon en cinco pasos.** (1) El cociente incremental $g$ es continuo y holomorfo en $z$. (2) $h(z)=\frac1{2\pi i}\int_\Gamma g(z,w)\,dw$ es holomorfa en $\Omega$ (integral con parámetro). (3) $h_1(z)=\frac1{2\pi i}\int_\Gamma\frac{f(w)}{w-z}dw$ es holomorfa en $U=\{n(\Gamma,z)=0\}$ y coincide con $h$ en $\Omega\cap U$. (4) $\Omega\cup U=\mathbb C$ (aquí entra $\Gamma\sim0$), así que el pegado $H$ es entera. (5) $H\to0$ en el infinito: por Liouville, $H\equiv0$, y de $h\equiv0$ sale la fórmula.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-diagrama-8))

**Demostración · [Teorema 8.11](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-formula).** *Demostración (Dixon).* Sea $\Gamma=\sum n_k\gamma_k$ un ciclo en $\Omega$ homólogo a cero y $f$ holomorfa en $\Omega$. Se supone, para fijar ideas, que $\Gamma^*\subset\overline D(0,\rho)$ y se llama $L=\sum\lvert n_k\rvert L(\gamma_k)$ y $M=\max_{\Gamma^*}\lvert f\rvert$.

*Paso 1.* Sea $g$ el cociente incremental del [Lema 8.10](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-cociente): continuo en $\Omega\times\Omega$ y holomorfo en $z$.

*Paso 2.* Se define, para $z\in\Omega$,

$$
h(z)=\frac1{2\pi i}\int_\Gamma g(z,w)\,dw .\tag{8.8}
$$

Como $g$ es continua en $\Omega\times\Gamma^*$ y holomorfa en $z$, el [Teorema 8.7](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-parametro) da que $h$ es holomorfa en $\Omega$. Aquí $\Gamma^*\subset\Omega$ es esencial: $g(z,w)$ solo está definida para $w\in\Omega$.

*Paso 3.* Sea $U=\{z\in\mathbb C\setminus\Gamma^*:\ n(\Gamma,z)=0\}$. Es abierto, porque $n(\Gamma,\cdot)$ es localmente constante en el abierto $\mathbb C\setminus\Gamma^*$. En $U$ se define

$$
h_1(z)=\frac1{2\pi i}\int_\Gamma\frac{f(w)}{w-z}\,dw ,\tag{8.9}
$$

holomorfa en $U$ por el [Corolario 8.8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-cauchy-tipo). Si $z\in\Omega\cap U$, como $z\notin\Gamma^*$ se pueden separar las dos partes de $g$:

$$
h(z)=\frac1{2\pi i}\int_\Gamma\frac{f(w)}{w-z}\,dw-f(z)\,\frac1{2\pi i}\int_\Gamma\frac{dw}{w-z}=h_1(z)-f(z)\,n(\Gamma,z)=h_1(z),\tag{8.10}
$$

porque $n(\Gamma,z)=0$.

*Paso 4.* La hipótesis $\Gamma\sim0$ dice que todo $a\in\mathbb C\setminus\Omega$ cumple $n(\Gamma,a)=0$ (y $a\notin\Gamma^*\subset\Omega$): es decir, $\mathbb C\setminus\Omega\subset U$, y $\Omega\cup U=\mathbb C$. Se define $H=h$ en $\Omega$ y $H=h_1$ en $U$; por [(8.10)](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#eq:vc08-h-h1) las dos definiciones coinciden donde se traslapan. $H$ es holomorfa en cada uno de los dos abiertos que cubren $\mathbb C$: es **entera**.

*Paso 5.* Si $\lvert z\rvert>\rho$, el conjunto $\{\lvert z\rvert>\rho\}$ es conexo, no acotado y no toca a $\Gamma^*$, así que $n(\Gamma,z)=0$ ahí (cap. 6): $z\in U$ y $H(z)=h_1(z)$. Por la estimación ML,

$$
\lvert H(z)\rvert\le\frac1{2\pi}\cdot\frac{L\,M}{\lvert z\rvert-\rho}\longrightarrow0\qquad(\lvert z\rvert\to\infty) ,\tag{8.11}
$$

de modo que $H$ está acotada fuera de un disco, y dentro, por continuidad en un compacto: $H$ es entera y acotada. Por Liouville ([cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html)) es constante, y como tiende a $0$, $H\equiv0$.

*Conclusión.* En particular $h\equiv0$ en $\Omega$. Para $a\in\Omega\setminus\Gamma^*$, por la misma separación de [(8.10)](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#eq:vc08-h-h1),

$$
0=h(a)=\frac1{2\pi i}\int_\Gamma\frac{f(w)}{w-a}\,dw-f(a)\,n(\Gamma,a) ,
$$

que es la fórmula [(8.7)](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#eq:vc08-formula). $\blacksquare$

∎

Cada hipótesis tiene su paso: $\Gamma\subset\Omega$ da el 2, $\Gamma\sim0$ da el 4 y la holomorfía de $f$ da el 1. Si $\Gamma$ rodea a un agujero $a$, ese punto no está en $\Omega$ ni en $U$: $H$ no está definida en $a$, no es entera, y Liouville no aplica.

*Diagrama: **Por qué $\Omega\cup U$ cubre el plano.** Arriba, el ciclo es una circunferencia pequeña alrededor de $1$ (homóloga a cero): $\Omega=\mathbb C\setminus\{0,2\}$ y $U$ es todo el plano salvo el disco interior, con los dos agujeros dentro de $U$; la unión es todo $\mathbb C$. Abajo, el ciclo es la circunferencia $\lvert z\rvert=1$: $U$ deja fuera el disco que contiene a $0$, y $0$ no está ni en $\Omega$ ni en $U$: queda un hueco y el argumento no funciona.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-diagrama-9))

> **Laboratorio interactivo: La demostración de Dixon paso a paso: mira la función auxiliar volverse entera y luego nula**
>
> Elige un ciclo y una función y avanza con los botones. En el paso 1, mueve $w_0$ por el ciclo y mira que $g(\cdot,w_0)$ no tiene ningún salto en $z=w_0$. En el 2, arrastra $z$ y mira $h(z)$, $h_1(z)$ y el índice. En el 3 se pegan en todo el plano si los dos agujeros tienen índice $0$. En el 4 se pinta $H$: con un ciclo homólogo a cero queda negro (valor $0$); con uno que no lo es, tiene singularidades y nada se anula. Arranca con la circunferencia pequeña alrededor de $1$ y $f=1/(z(z-2))$; prueba también $\lvert z\rvert=1$ y el ocho.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-lab-5

La versión del capítulo 6, con rectángulos y Goursat, necesita un disco, porque solo allí construye una primitiva. La de Dixon no construye ninguna: usa solo Cauchy en un disco (a través de Morera) y Liouville, y por eso cubre cualquier región.

## Regiones simplemente conexas: existencia de primitiva y de logaritmo

> **Imagínalo así.** Una isla sin lagos: cualquier cuerda cerrada tendida sobre ella se recoge sin enredarse. Si la isla tiene un lago, una cuerda que lo rodee queda atrapada. En una región «sin lagos» toda cuerda cerrada tiene saldo $0$ respecto de lo que hay afuera, y el teorema de Cauchy vale siempre.

**Definición 8.15** (región simplemente conexa). Una región $\Omega$ es **simplemente conexa** (*simply connected*) si todo ciclo en $\Omega$ es homólogo a cero en $\Omega$; es decir, $n(\gamma,a)=0$ para todo camino cerrado $\gamma$ en $\Omega$ y todo $a\notin\Omega$.

Es la definición que usan las demostraciones; las otras (todo camino cerrado es homotópico a un punto; el complemento en la esfera de Riemann es conexo) son equivalentes para regiones del plano (*Para investigar*). Una condición suficiente se prueba rápido.

**Lema 8.16** (complemento sin partes acotadas). Si toda componente conexa de $\mathbb C\setminus\Omega$ es no acotada, $\Omega$ es simplemente conexa.

**Demostración · [Lema 8.16](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-complemento).** Sea $a\notin\Omega$ y $K$ su componente conexa en $\mathbb C\setminus\Omega$, no acotada. Si $\gamma$ es un ciclo en $\Omega$, $K$ es conexo, no toca a $\gamma^*\subset\Omega$ y no es acotado: está en la componente no acotada de $\mathbb C\setminus\gamma^*$, donde el índice vale $0$. $\blacksquare$

∎

Así, un disco, el plano, un semiplano y $\mathbb C\setminus(-\infty,0]$ son simplemente conexas: en el último, el complemento es el semieje real negativo, conexo y no acotado. En cambio, $\mathbb C\setminus\{0\}$ y $\mathbb C\setminus\{0,2\}$ no lo son (la circunferencia $\lvert z\rvert=1$ tiene índice $1$ respecto de $0$), ni un anillo $\{1<\lvert z\rvert<2\}$, ni $\mathbb C\setminus[0,2]$: el ciclo $\lvert z-1\rvert=3$ tiene índice $1$ respecto de cada punto del segmento.

**Teorema 8.17** (primitiva y logaritmo en una región simplemente conexa). Sea $\Omega$ una región simplemente conexa y $f$ holomorfa en $\Omega$. Entonces:

(a) $\oint_\gamma f\,dz=0$ para todo camino cerrado $\gamma$ en $\Omega$;

(b) $f$ tiene una **primitiva** (*antiderivative*): existe $F$ holomorfa en $\Omega$ con $F'=f$;

(c) si además $f(z)\ne0$ para todo $z\in\Omega$, existe $g$ holomorfa en $\Omega$ con $e^{g}=f$ (un **logaritmo** de $f$), y para cada $n\ge1$ una $h$ holomorfa con $h^n=f$.

**Demostración · [Teorema 8.17](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-primitiva).** (a) Es el [Teorema 8.12](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-homologico) (a) con $\Gamma=\gamma$.

(b) Se fija $z_0\in\Omega$. Una región se conecta por poligonales (*polygonal paths*: caminos hechos de segmentos; [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html)): sea $\sigma_z$ una poligonal en $\Omega$ de $z_0$ a $z$ y $F(z)=\int_{\sigma_z}f\,dw$. No depende de la poligonal: si $\sigma$ y $\sigma'$ unen $z_0$ con $z$, $\sigma-\sigma'$ es un ciclo, y por (a) $\int_\sigma f=\int_{\sigma'}f$. Para $\lvert h\rvert$ pequeño con $D(z,r)\subset\Omega$, se puede tomar $\sigma_{z+h}=\sigma_z+[z,z+h]$, de modo que

$$
\frac{F(z+h)-F(z)}h-f(z)=\frac1h\int_{[z,z+h]}\bigl(f(w)-f(z)\bigr)\,dw ,\tag{8.12}
$$

cuyo módulo, por la estimación ML, es a lo más $\sup_{w\in[z,z+h]}\lvert f(w)-f(z)\rvert\to0$ por la continuidad de $f$. Entonces $F'=f$.

(c) $f'/f$ es holomorfa en $\Omega$ (el denominador no se anula), y por (b) tiene una primitiva $G$. Entonces $\bigl(fe^{-G}\bigr)'=f'e^{-G}-fG'e^{-G}=0$, de modo que $fe^{-G}$ es constante en la región, igual a $c\ne0$. Si $c=e^{c_0}$, $g=G+c_0$ cumple $e^g=f$. Para las raíces, $h=e^{g/n}$ da $h^n=e^g=f$. $\blacksquare$

∎

Es la respuesta a la deuda del [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html): no hay rama continua del logaritmo en $\mathbb C\setminus\{0\}$, pero **sí en toda región simplemente conexa que no contiene al $0$**. Basta tomar $f(z)=z$ en (c): $g$ es continua con $e^{g(z)}=z$, una rama en el sentido del cap. 5. La rama principal $\operatorname{Log}$ es la de $\mathbb C\setminus(-\infty,0]$, y cualquier otra en esa región difiere en $2\pi ik$.

**Observación 8.18** (La galería). $\operatorname{Log}z$ (rama principal, el corte en el semieje real negativo, que es la de NumPy) es el logaritmo de $f(z)=z$ en la región simplemente conexa $\mathbb C\setminus(-\infty,0]$. Vuelve en el [cap. 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html), en el [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html) y en el [cap. 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html).

La condición del teorema es suficiente, no necesaria, y el hilo lo muestra: $1/(z(z-2))$ **no** tiene primitiva en $\mathbb C\setminus\{0,2\}$ (la integral sobre $\lvert z\rvert=1$ vale $-\pi i\ne0$, y por (a) una función con primitiva integra $0$ sobre todo cerrado), pero **sí** la tiene en $\Omega'=\mathbb C\setminus[0,2]$, que no es simplemente conexa.

**Ejemplo 8.19** (una primitiva sin simple conexidad). Sea $G(z)=\tfrac12\operatorname{Log}\frac{z-2}{z}$. El cociente $q=\frac{z-2}{z}=1-\frac2z$ es real $\le0$ solo si $z\in(0,2]$, así que $G$ es holomorfa en $\Omega'$, con $G'=\frac12\frac{q'}{q}=\frac12\cdot\frac{2/z^2}{(z-2)/z}=\frac1{z(z-2)}$. Es una primitiva de la función del hilo en $\Omega'$, aunque $\Omega'$ no sea simplemente conexa. La razón está en los índices: para un ciclo $\Gamma$ en $\Omega'$, el segmento $[0,2]$ es conexo y no toca a $\Gamma^*$, así que $n_0=n_2$ y la integral $\pi i(n_2-n_0)$ es $0$. Numéricamente, $G(3)-G(-1)=-\ln3=-1{,}098612$, y la integral de $1/(z(z-2))$ de $-1$ a $3$ por la semicircunferencia superior $1+2e^{i\theta}$ o por la inferior da $-1{,}098612$ en las dos.

*Diagrama: **Simplemente conexas y primitivas.** A la izquierda, el coloreado de dominio de $G=\tfrac12\operatorname{Log}\frac{z-2}{z}$, con el segmento $[0,2]$ como corte: es una primitiva de $1/(z(z-2))$ en $\mathbb C\setminus[0,2]$. A la derecha, una tabla de regiones (disco, $\mathbb C\setminus(-\infty,0]$, $\mathbb C\setminus\{0\}$, $\mathbb C\setminus\{0,2\}$, $\mathbb C\setminus[0,2]$) con si son simplemente conexas y si la función del hilo tiene primitiva en ellas.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#08-diagrama-10))

> **En la práctica.** **Dónde vive todo esto hoy.** Contar vueltas es un cálculo corriente. En NumPy, el índice de un polígono respecto de un punto es el cambio total del ángulo: `np.unwrap(np.angle(P - a))` corrige los saltos de $2\pi$, y la diferencia entre el último y el primer valor, entre $2\pi$, es el entero de este capítulo. En gráficos decide qué se pinta: la regla `nonzero` del atributo `fill-rule` (regla de relleno) de SVG (*Scalable Vector Graphics*, gráficos vectoriales) llena un punto si el camino da vueltas netas distintas de $0$ a su alrededor (el índice), mientras que `evenodd` solo cuenta la paridad de los cruces, y por eso una curva de dos vueltas deja un hueco con una regla y lo llena con la otra. Para integrar sobre una poligonal, `mpmath.quad` acepta una lista de puntos complejos y suma los segmentos que los unen: es una integral sobre una cadena.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Calcula $\oint\frac{dz}{z(z-2)}$ sobre $\lvert z-1\rvert=\tfrac32$ y sobre $\lvert z+1\rvert=\tfrac32$, ambas antihorarias.

**Pista.** Mira cuáles de los puntos $0$ y $2$ están dentro de cada circunferencia y usa [(8.1)](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#eq:vc08-hilo).

**Solución.** La primera rodea a $0$ (distancia $1$ de su centro) y a $2$ (distancia $1$): $(n_0,n_2)=(1,1)$ y la integral es $\pi i(1-1)=0$. La segunda rodea a $0$ (distancia $1$) pero no a $2$ (distancia $3$): $(1,0)$ y vale $-\pi i=-3{,}141593\,i$.

**Ejercicio 8.2** ★★☆. Sea $\Gamma=C_0+C_2$ con $C_0:\lvert z\rvert=1$ y $C_2:\lvert z-2\rvert=1$, antihorarias. ¿Es $\Gamma$ homólogo a cero en $\mathbb C\setminus\{0,2\}$? ¿Y la integral de $1/(z(z-2))$ sobre $\Gamma$?

**Pista.** Suma los índices en cada agujero. Después calcula la integral con [(8.1)](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#eq:vc08-hilo).

**Solución.** Los índices son $n_0=1$ y $n_2=1$, no ambos cero: **no** es homólogo a cero. Sin embargo la integral de $1/(z(z-2))$ es $\pi i(1-1)=0$. El teorema no promete que la integral sea $\ne0$ cuando $\Gamma\not\sim0$, y para esta función solo cuenta $n_2-n_0$. (Con $1/z$ la integral sería $2\pi i$.)

**Ejercicio 8.3** ★☆☆. Sea $\Gamma$ la circunferencia $\lvert z-1\rvert=1$ recorrida dos veces, antihoraria. Calcula $\int_\Gamma\frac{e^w}{(w-1)^2}\,dw$.

**Pista.** $e^w$ es entera: toda $\Gamma$ es homóloga a cero. Aplica (b) del [Teorema 8.12](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-homologico) con $k=1$ y $a=1$, con $n(\Gamma,1)=2$.

**Solución.** $n(\Gamma,1)=2$ y $f=e^w$, $f'(1)=e$. Por (b): $2e=\frac1{2\pi i}\int_\Gamma\frac{e^w}{(w-1)^2}dw$, es decir, la integral vale $4\pi i\,e=34{,}158937\,i$.

**Ejercicio 8.4** ★★☆. Calcula $\oint_{\lvert z\rvert=2}\frac{e^z}{z^2}\,dz$ sin integrar sobre $\lvert z\rvert=2$: demuestra que $\lvert z\rvert=2$ es homólogo a $\lvert z\rvert=1$ en $\mathbb C\setminus\{0\}$ y usa la fórmula de las derivadas en $\lvert z\rvert=1$.

**Pista.** Los dos círculos tienen índice $1$ respecto de $0$, y $0$ es el único punto fuera de la región.

**Solución.** Su diferencia tiene índice $1-1=0$ en $0$, único punto fuera de $\Omega=\mathbb C\setminus\{0\}$, luego es homóloga a cero y por el [Corolario 8.13](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-invariancia) las dos integrales coinciden. Sobre $\lvert z\rvert=1$, la fórmula de las derivadas con $f=e^z$, $a=0$, $k=1$ da $\oint\frac{e^z}{z^2}dz=2\pi i\,f'(0)=2\pi i=6{,}283185\,i$. Es también el valor sobre $\lvert z\rvert=2$.

**Ejercicio 8.5** ★★☆. Prueba que $\int_{-1}^1\frac{w\,dw}{w-z}=2+z\operatorname{Log}\frac{z-1}{z+1}$ para $z\notin[-1,1]$, que su salto en $x\in(-1,1)$ es $2\pi i\,x$ y que en $z=i$ vale $2-\frac\pi2=0{,}429204$.

**Pista.** $\frac{w}{w-z}=1+\frac{z}{w-z}$.

**Solución.** $\int_{-1}^1\frac{w}{w-z}dw=\int_{-1}^11\,dw+z\int_{-1}^1\frac{dw}{w-z}=2+z\operatorname{Log}\frac{z-1}{z+1}$, por el [Ejemplo 8.9](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-salto). Como $\operatorname{Log}$ salta $2\pi i$ en $[-1,1]$ y $z\to x$, el salto es $2\pi i\,x$. En $z=i$: $2+i\cdot\frac\pi2i=2-\frac\pi2$.

**Ejercicio 8.6** ★☆☆. Demuestra que el anillo $A=\{1<\lvert z\rvert<2\}$ no es simplemente conexo, y que $\mathbb C\setminus\{0\}$ no admite un logaritmo de $f(z)=z$ por el teorema de esta sección.

**Pista.** Busca un ciclo en la región con un índice distinto de $0$ respecto de un punto fuera.

**Solución.** La circunferencia $\lvert z\rvert=\frac32$ está en $A$ y tiene índice $1$ respecto de $0\notin A$: no es homóloga a cero. Para $\mathbb C\setminus\{0\}$ ocurre igual con $\lvert z\rvert=1$, y el teorema no se aplica (ni podría: el [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html) probó que no existe rama continua).

**Ejercicio 8.7** ★★★. Sea $f$ holomorfa en $\Omega=\mathbb C\setminus\{a_1,\dots,a_m\}$ y $\Gamma$ un ciclo en $\Omega$. Si $c_j$ es una circunferencia pequeña antihoraria alrededor de $a_j$, demuestra que $\int_\Gamma f\,dz=\sum_jn(\Gamma,a_j)\int_{c_j}f\,dz$.

**Pista.** Considera el ciclo $\Gamma-\sum_jn(\Gamma,a_j)\,c_j$ y calcula su índice en cada $a_k$.

**Solución.** Las circunferencias $c_j$ se toman de radio tan pequeño que están en $\Omega$ y que $c_j$ no rodea a $a_k$ si $k\ne j$ (así $n(c_j,a_k)=\delta_{jk}$). El ciclo $\Gamma'=\Gamma-\sum_jn(\Gamma,a_j)c_j$ tiene en $a_k$ el índice $n(\Gamma,a_k)-n(\Gamma,a_k)=0$, y $\mathbb C\setminus\Omega=\{a_1,\dots,a_m\}$: es homólogo a cero. Por el [Teorema 8.12](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-homologico) (a), $\int_{\Gamma'}f=0$, que es la identidad. (Es el teorema de los residuos, [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html), una vez que $\int_{c_j}f=2\pi i\operatorname{Res}(f,a_j)$.)

**Ejercicio 8.8** ★★★. Demuestra que $f(z)=z(z-1)$ no tiene raíz cuadrada holomorfa en $\mathbb C\setminus\{0,1\}$, pero sí en $\mathbb C\setminus[0,1]$.

**Pista.** Si $h^2=f$, entonces $h'/h=f'/(2f)$. Integra sobre una circunferencia pequeña alrededor de $0$; $\oint_\gamma h'/h\,dz=\oint_{h\circ\gamma}dw/w\in2\pi i\mathbb Z$. Para la existencia, $h(z)=z\,e^{\frac12\operatorname{Log}\frac{z-1}{z}}$.

**Solución.** Si $h^2=f$ con $h$ holomorfa en $\mathbb C\setminus\{0,1\}$, $h$ no se anula y $h'/h=\frac12(\frac1z+\frac1{z-1})$. Sobre $\gamma$, la circunferencia de radio $\frac12$ en torno a $0$, la integral es $\frac12\cdot2\pi i=\pi i$. Pero $\oint_\gamma\frac{h'}h\,dz=\oint_{h\circ\gamma}\frac{dw}w=2\pi i\,n(h\circ\gamma,0)\in2\pi i\mathbb Z$, y $\pi i\notin2\pi i\mathbb Z$: contradicción. En $\mathbb C\setminus[0,1]$ el cociente $\frac{z-1}z=1-\frac1z$ es real $\le0$ solo si $z\in(0,1]$, así que $\operatorname{Log}\frac{z-1}z$ es holomorfa allí y $h(z)=z\,e^{\frac12\operatorname{Log}\frac{z-1}z}$ cumple $h^2=z^2\cdot\frac{z-1}z=z(z-1)$.

**Ejercicio 8.9** ★★☆. Sea $\Omega=\mathbb C\setminus\{0\}$, $f(z)=1/z$ y $\Gamma$ la circunferencia $\lvert z\rvert=1$. Calcula $h(z)$ y $h_1(z)$ de la demostración de Dixon y explica en qué paso falla el argumento.

**Pista.** Descompón $\frac1{w(w-z)}$ en fracciones simples, usa la definición del índice y recuerda que $h=h_1-n\,f$.

**Solución.** Con $\frac1{w(w-z)}=\frac1z\bigl(\frac1{w-z}-\frac1w\bigr)$, la integral de $h_1$ es $h_1(z)=\frac1{2\pi i}\oint\frac{dw}{w(w-z)}=\frac1z\bigl(n(\Gamma,z)-n(\Gamma,0)\bigr)=\frac{n(\Gamma,z)-1}z$. Para $\lvert z\rvert>1$, $n(\Gamma,z)=0$ y $h_1(z)=-\frac1z=h(z)$. Para $0<\lvert z\rvert<1$, $n=1$, $h_1(z)=0$ y $h(z)=h_1-f=-\frac1z$. Así $h(z)=-1/z$ en todo $\Omega$: no es entera. Falla el paso 4: $0\notin\Omega$ y $n(\Gamma,0)=1$, de modo que $0\notin U$ y $H$ no está definida en $0$, y Liouville no se puede aplicar. Por eso la fórmula falla: para $0<\lvert a\rvert<1$, $n(\Gamma,a)f(a)=\frac1a$, pero $\frac1{2\pi i}\oint\frac{dw}{w(w-a)}=0$.

## Con la IA

### Prompt para la IA: Ponme a prueba con los índices

```
Dame un ciclo descrito con palabras («una vuelta antihoraria alrededor de $0$, dos horarias alrededor de $2$ y una que rodea a los dos») y una función con polos en esos puntos. Yo calculo los índices y la integral con las fracciones simples; tú compruebas cada paso. Si me equivoco, dime en cuál sin darme el resultado.
```

### Prompt para la IA: Revisa mi demostración de Dixon

```
Te voy a pasar mi demostración de la fórmula homológica de Cauchy. Revisa que aparezcan los cinco pasos (el cociente incremental, que $h$ es holomorfa, que $h_1$ coincide con $h$ donde se traslapan, que $\Omega\cup U=\mathbb C$ y el decaimiento con Liouville) y señala el primer paso donde yo suponga algo sin justificarlo, sin escribirme la demostración.
```

## La idea clave

Un ciclo se resume en un número entero por cada agujero de la región: cuántas vueltas netas da a su alrededor. Si todos son cero (ciclo homólogo a cero), la integral de toda función holomorfa se anula y la fórmula de Cauchy vale con el índice como multiplicador; si no, la integral solo depende de esos enteros. La demostración de Dixon hace la prueba con una función auxiliar que resulta entera y nula, sin construir primitivas. En regiones simplemente conexas todos los ciclos son homólogos a cero: toda holomorfa tiene primitiva y, si no se anula, logaritmo y raíces. **Lo que importa de un camino es cuántas vueltas da alrededor de cada singularidad, no su forma.**

## Pruébate

### Pruébate

- **¿Cuándo un ciclo $\Gamma$ es homólogo a cero en $\Omega$?**
  Respuesta: Cuando $n(\Gamma,a)=0$ para todo $a\in\mathbb C\setminus\Omega$: no da vueltas netas alrededor de ningún punto que quede fuera de la región.
- **¿Cuánto vale $\oint\frac{dz}{z(z-2)}$ sobre un ciclo con índices $n_0$ y $n_2$?**
  Respuesta: $\pi i(n_2-n_0)$, por las fracciones simples y la definición del índice.
- **¿Qué dice el teorema de Cauchy homológico?**
  Respuesta: Si $f$ es holomorfa en $\Omega$ y $\Gamma\sim0$ en $\Omega$, entonces $\int_\Gamma f\,dz=0$; y vale $n(\Gamma,a)f(a)=\frac1{2\pi i}\int_\Gamma\frac{f(w)}{w-a}dw$.
- **¿Por qué una integral $\int_\gamma\varphi(z,w)\,dw$ con $\varphi$ holomorfa en $z$ es holomorfa?**
  Respuesta: Es continua por la continuidad uniforme sobre compactos, y por Fubini sus integrales sobre triángulos son $0$ (Cauchy en un disco para cada $w$); Morera la declara holomorfa.
- **¿Cuál es la idea de la demostración de Dixon?**
  Respuesta: La función $h$ (integral del cociente incremental) y la integral de tipo Cauchy $h_1$ se pegan en una función entera que tiende a $0$; por Liouville vale $0$.
- **¿Qué garantiza que una región simplemente conexa tenga primitivas y logaritmos?**
  Respuesta: Que todo camino cerrado es homólogo a cero: las integrales sobre cerrados valen $0$, así la integral desde un punto fijo no depende del camino y define $F$ con $F'=f$; con $f'/f$ se obtiene el logaritmo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las fórmulas de Sokhotski-Plemelj y cómo generalizan el salto $2\pi i\,\varphi$ de una integral de tipo Cauchy?
   Pista: busca «Sokhotski-Plemelj formula Cauchy integral jump».
2. ¿Por qué el conmutador $a\,b\,a^{-1}b^{-1}$ no se puede contraer a un punto en $\mathbb C\setminus\{0,2\}$, y qué es el grupo fundamental de esa región?
   Pista: busca «fundamental group of the plane minus two points free group».
3. ¿Cómo se prueba que «los ciclos son homólogos a cero», «todo camino cerrado es homotópico a un punto» y «el complemento en la esfera de Riemann es conexo» equivalen para regiones del plano?
   Pista: busca «simply connected plane domain equivalent conditions Rudin».
4. ¿Qué dice el teorema de Runge y por qué se enuncia con ciclos y homología?
   Pista: busca «Runge's theorem rational approximation complex analysis».
5. ¿Qué es el primer grupo de homología $H_1$ de un espacio y cuánto vale para el plano sin dos puntos?
   Pista: busca «first homology group plane minus two points».

## Para saber más

### Para saber más

- [Cauchy's integral theorem](https://en.wikipedia.org/wiki/Cauchy%27s_integral_theorem) · las versiones del teorema, incluida la homológica, en inglés
- [Winding number](https://en.wikipedia.org/wiki/Winding_number) · el índice de una curva y sus usos, en inglés
- [Simply connected space](https://en.wikipedia.org/wiki/Simply_connected_space) · las definiciones equivalentes, en inglés
- [Cauchy's integral formula](https://en.wikipedia.org/wiki/Cauchy%27s_integral_formula) · la fórmula y sus derivadas, en inglés
- [Sokhotski-Plemelj theorem](https://en.wikipedia.org/wiki/Sokhotski%E2%80%93Plemelj_theorem) · el salto de una integral de tipo Cauchy, en inglés
- [numpy.unwrap](https://numpy.org/doc/stable/reference/generated/numpy.unwrap.html) · corregir los saltos de 2\pi para contar vueltas, en inglés
- [SVG fill-rule](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/fill-rule) · la regla nonzero y evenodd, en inglés
- [mpmath: quad](https://mpmath.org/doc/current/calculus/integration.html) · integrar sobre una poligonal en el plano complejo, en inglés

---

# Series de Laurent y singularidades aisladas

*Una serie de Taylor describe una función cerca de un punto donde es holomorfa. ¿Qué pasa cerca de un punto donde falla? Este capítulo responde con las series de Laurent, que se desarrollan en un anillo y llevan potencias negativas, y con ellas clasifica las singularidades aisladas en tres tipos: evitables, polos y esenciales. Demuestra el teorema de Riemann (una función acotada cerca de una singularidad la tiene evitable) y el de Casorati-Weierstrass (cerca de una esencial, la función se acerca a todo valor), enuncia el gran teorema de Picard y termina con las funciones meromorfas y el punto del infinito. El ejemplo que lo recorre es e^(1/z), cuyo coloreado de dominio repite todos los colores a cualquier escala.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) probó que una función holomorfa en un disco es igual a su serie de Taylor en todo el disco. Falta lo que ocurre cuando el centro del desarrollo es un punto donde la función **no** es holomorfa, como $1/z$ en $0$ o $e^{1/z}$ en $0$: ahí no hay serie de Taylor, pero sí una serie con potencias negativas, válida en un anillo. De sus coeficientes se lee si la función se puede arreglar en el punto, si explota como una potencia o si se comporta de forma salvaje. El coeficiente de $1/(z-a)$, $c_{-1}$, se usará en el [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html) para calcular integrales; aquí solo se lo nombra. Se usan el coloreado del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), la integral y el índice del [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html) y Taylor y Liouville del [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html).

## Determinaciones del logaritmo y módulos de periodicidad

> **Imagínalo así.** Un caminante rodea un lago con una brújula que, además de la dirección, cuenta las vueltas. Al volver al punto de partida la dirección es la misma, pero el contador no. Ese número de más es lo que un logaritmo «gana» al dar la vuelta: su módulo de periodicidad. Si el caminante no rodea ningún agujero, el contador vuelve a cero.

El logaritmo, con sus infinitas **determinaciones** (*determinations*, o ramas), es del [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html), y que $\oint dz/z=2\pi i$ es del [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html). Aquí se juntan en una sola idea que servirá para las series de Laurent. La pregunta es para qué funciones $f$ tiene sentido hablar de $\log f$.

**Definición 9.1** (determinación del logaritmo de f). Sea $f$ holomorfa en un abierto $\Omega$ y sin ceros. Una **determinación del logaritmo** (*determination of the logarithm*) de $f$ en $\Omega$ es una función holomorfa $L:\Omega\to\mathbb C$ con $e^{L}=f$. Derivando, $L'=f'/f$: la derivada logarítmica es la que hay que integrar. Si $L$ existe y $\Omega$ es una región, las demás son $L+2\pi ik$, $k\in\mathbb Z$ (la diferencia de dos determinaciones es continua con valores en $2\pi i\mathbb Z$, luego constante).

Para una curva cerrada $\gamma$ en $\Omega$ se define su **periodo** (*period*) como $P(\gamma)=\oint_\gamma\dfrac{f'}{f}\,dz$, y el **módulo de periodicidad** (*period module*) de $f$ es el conjunto $\{P(\gamma)\}$ de todos los periodos. Es la medida de cuánto crece un logaritmo continuo al volver al punto de partida.

**Proposición 9.2** (los periodos son múltiplos enteros de 2πi). Si $f$ es holomorfa y sin ceros en $\Omega$ y $\gamma$ es una curva cerrada en $\Omega$, entonces $P(\gamma)=2\pi i\,n(f\circ\gamma,0)\in2\pi i\mathbb Z$, donde $n(f\circ\gamma,0)$ es el número de vueltas de la curva imagen alrededor de $0$.

**Demostración · [Proposición 9.2](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-periodo).** La curva $f\circ\gamma$ es cerrada, de clase $C^1$ a trozos y no pasa por $0$. Con $w=f(\gamma(t))$, $dw=f'(\gamma(t))\gamma'(t)\,dt$, así que $\oint_\gamma\frac{f'}{f}dz=\int_a^b\frac{f'(\gamma(t))\gamma'(t)}{f(\gamma(t))}dt=\oint_{f\circ\gamma}\frac{dw}{w}=2\pi i\,n(f\circ\gamma,0)$, y el índice es un entero por el [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html). $\blacksquare$

∎

*Diagrama: **Un periodo se ve como vueltas.** A la izquierda, la imagen de la circunferencia $\lvert z\rvert=1$ por $f(z)=z^2e^z$: una curva que da dos vueltas antihorarias alrededor de $0$. A la derecha, el argumento continuo de $f(e^{it})$, que sube de $0$ a $4\pi$ mientras $t$ recorre la circunferencia. El periodo vale $2\pi i\cdot2=4\pi i$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-diagrama-1))

**Teorema 9.3** (cuándo existe el logaritmo). Sea $f$ holomorfa y sin ceros en una región $\Omega$. Existe una determinación del logaritmo de $f$ en $\Omega$ si y solo si todos los periodos de $f$ son $0$.

**Demostración · [Teorema 9.3](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-existe-log).** Si existe $L$, entonces $f'/f=L'$ tiene primitiva y su integral sobre toda curva cerrada es $0$ (teorema fundamental, [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html)). Al revés, si todos los periodos son $0$, la integral de $f'/f$ no depende del camino. Se fija $a\in\Omega$, se elige $c$ con $e^c=f(a)$ y se define $L(z)=c+\int_a^zf'/f$ por cualquier camino; es holomorfa con $L'=f'/f$. Entonces $(fe^{-L})'=(f'-fL')e^{-L}=0$, así que $fe^{-L}$ es constante, y vale $f(a)e^{-c}=1$. Por tanto $e^L=f$. $\blacksquare$

∎

El caso favorable ya se conoce: si $\Omega$ es simplemente conexa, todos los periodos son $0$ y el logaritmo existe siempre (parte (c) del [teorema del cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-primitiva)). El caso favorable ya se conoce: si $\Omega$ es simplemente conexa, todos los periodos son $0$ y el logaritmo existe siempre (parte (c) del [teorema del cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html#vc08-primitiva)). Dos ejemplos fijan la idea. Para $f(z)=z$ en $\mathbb C\setminus\{0\}$ el periodo de la circunferencia unidad es $\oint dz/z=2\pi i\ne0$: es otra forma del teorema del [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html), que no hay un logaritmo continuo en todo el plano pinchado. Para $f(z)=e^{1/z}$ la derivada logarítmica es $f'/f=-1/z^2$, que tiene la primitiva $1/z$ en $\mathbb C\setminus\{0\}$: todos los periodos son $0$ y **sí** hay logaritmo, y sus determinaciones son

$$
L_k(z)=\frac1z+2\pi ik,\qquad k\in\mathbb Z .\tag{9.1}
$$

Esto explica el coloreado de $e^{1/z}$. Como $1/z=u+iv$ con $u=\operatorname{Re}(1/z)=x/\lvert z\rvert^2$ y $v=\operatorname{Im}(1/z)=-y/\lvert z\rvert^2$, se tiene $e^{1/z}=e^ue^{iv}$: el **argumento** de $f$ es $v$ (módulo $2\pi$) y $\log_2\lvert f\rvert=u/\ln2$. El tono depende solo de $v=-y/\lvert z\rvert^2$ y el brillo solo de $u=x/\lvert z\rvert^2$. Las curvas $u=c$ son circunferencias que pasan por el origen y son tangentes al eje imaginario, y las curvas $v=c$ son circunferencias que pasan por el origen y son tangentes al eje real. Cerca de $0$, $\lvert v\rvert$ crece sin cota: el argumento da vueltas sin fin.

> **Laboratorio interactivo: Coloreado de dominio de e^(1/z): haz zoom en el origen y mira aparecer todos los colores una y otra vez**
>
> Baja el semiancho $L$ de la ventana con el deslizador o con los botones: la imagen siempre muestra la rueda de colores completa, a cualquier escala, porque el argumento $\operatorname{Im}(1/z)$ recorre todos los valores. Mueve la sonda (el círculo) con los dos deslizadores o arrástrala sobre la imagen; la lectura da $1/z_0$, $\lvert f(z_0)\rvert=e^{\operatorname{Re}(1/z_0)}$ y el argumento, y cuenta las vueltas de la rueda sobre el segmento del eje imaginario. Arranca en $L=2$ con la sonda en $z_0=1+i$, donde $f(z_0)=e^{(1-i)/2}$.
>
> Baja L con el deslizador o con los botones: la ventana se achica alrededor del origen y la rueda de colores sigue apareciendo completa, una y otra vez, sin importar cuánto acerques. Mueve la sonda (el círculo) con los dos deslizadores, o arrástrala en la imagen. Los anillos de brillo y las franjas de color son circunferencias que pasan por el origen: el módulo depende de Re(1/z) y el color de Im(1/z).
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-lab-1

**Observación 9.4** (La galería). **$e^{1/z}$** (entra aquí; vuelve en el [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html) y en el [cap. 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html)) tiene en $0$ una singularidad esencial y **residuo** (*residue*) $1$ (el coeficiente $c_{-1}$ de su desarrollo, que se calcula abajo). Es holomorfa en $\mathbb C\setminus\{0\}$ y su logaritmo $1/z$ no tiene ningún corte.

Para saber cuáles son los módulos posibles hay que conocer el desarrollo de Laurent; el resultado de esta sección, que en un anillo el módulo de periodicidad está generado por **un solo número**, se demuestra al final de la siguiente.

## El desarrollo de Laurent en un anillo

> **Imagínalo así.** Una dona tiene un agujero en el centro y un borde exterior. Si la función falla en el agujero, lo que ocurre en la dona se separa en dos aportes: el que «viene de afuera», una serie de potencias, y el que «viene del agujero», una serie en potencias de $1/(z-a)$. La función es la suma de los dos.

Un **anillo** (*annulus*) es $A(a;r,R)=\{z:r<\lvert z-a\rvert<R\}$, con $0\le r<R\le\infty$. Una **serie de Laurent** (*Laurent series*) con centro $a$ es una serie doblemente infinita $\sum_{n=-\infty}^{\infty}c_n(z-a)^n$. Se dice que converge cuando convergen sus dos mitades: la **parte regular** (*regular part*) $\sum_{n\ge0}c_n(z-a)^n$ y la **parte principal** (*principal part*) $\sum_{k\ge1}c_{-k}(z-a)^{-k}$. Primero un lema que se usará dos veces.

**Lema 9.5** (la integral sobre circunferencias concéntricas no cambia). Sea $H$ holomorfa en $A(a;r,R)$. La integral $I(\rho)=\oint_{\lvert z-a\rvert=\rho}H\,dz$ no depende de $\rho\in(r,R)$.

**Demostración · [Lema 9.5](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-invariancia).** Con $z=a+\rho e^{it}$, $I(\rho)=\int_0^{2\pi}H(a+\rho e^{it})\,i\rho e^{it}dt$. Como $H$ es de clase $C^\infty$ ([cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html)), se puede derivar bajo la integral:

$$
I'(\rho)=\int_0^{2\pi}\big[H'(a+\rho e^{it})\,i\rho e^{2it}+iH(a+\rho e^{it})e^{it}\big]dt .
$$

Como $\frac{d}{dt}H(a+\rho e^{it})=H'(a+\rho e^{it})\,i\rho e^{it}$, el primer sumando es $\int_0^{2\pi}e^{it}\frac{d}{dt}H(\cdots)\,dt=\big[e^{it}H(\cdots)\big]_0^{2\pi}-\int_0^{2\pi}ie^{it}H(\cdots)dt$. El término entre corchetes vale $0$ por periodicidad, y lo que queda cancela al segundo sumando: $I'(\rho)=0$. $\blacksquare$

∎

**Teorema 9.6** (desarrollo de Laurent). Sea $f$ holomorfa en $A=A(a;r,R)$. Entonces, para todo $z\in A$,

$$
f(z)=\sum_{n=-\infty}^{\infty}c_n(z-a)^n,\qquad c_n=\frac1{2\pi i}\oint_{\lvert w-a\rvert=\rho}\frac{f(w)}{(w-a)^{n+1}}\,dw ,\tag{9.2}
$$

con cualquier $\rho\in(r,R)$ en la fórmula de $c_n$. La parte regular converge en $\lvert z-a\rvert<R$ y la principal en $\lvert z-a\rvert>r$, ambas absoluta y uniformemente en cada subanillo cerrado. Además hay **unicidad**: si $f(z)=\sum b_n(z-a)^n$ con convergencia uniforme sobre una circunferencia $\lvert z-a\rvert=\rho$, entonces $b_n=c_n$ para todo $n$. Y vale la desigualdad $\lvert c_n\rvert\le M(\rho)\rho^{-n}$, con $M(\rho)=\max_{\lvert z-a\rvert=\rho}\lvert f\rvert$.

**Demostración · [Teorema 9.6](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-laurent).** *Paso 1: la fórmula de Cauchy en el anillo.* Sean $r<\rho_1<\lvert z-a\rvert<\rho_2<R$. La función $g(w)=\frac{f(w)-f(z)}{w-z}$ para $w\ne z$, $g(z)=f'(z)$, es holomorfa en $A$: lejos de $z$ es un cociente, y cerca de $z$, si $f(w)=\sum_{k\ge0}\alpha_k(w-z)^k$ (Taylor, [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html)), entonces $g(w)=\sum_{k\ge1}\alpha_k(w-z)^{k-1}$ es una serie de potencias. Por el lema, $\oint_{\rho_2}g=\oint_{\rho_1}g$ (las dos con $\lvert w-a\rvert=\rho_j$). Escribiendo $g$ y usando que $\oint_{\rho_2}\frac{dw}{w-z}=2\pi i$ (el índice de la circunferencia de radio $\rho_2$ en un punto de su disco es $1$) y $\oint_{\rho_1}\frac{dw}{w-z}=0$ ($z$ queda fuera de la circunferencia de radio $\rho_1$; [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html)), se obtiene

$$
f(z)=\frac1{2\pi i}\oint_{\rho_2}\frac{f(w)}{w-z}dw-\frac1{2\pi i}\oint_{\rho_1}\frac{f(w)}{w-z}dw .\tag{9.3}
$$

*Paso 2: desarrollar cada integral.* En $\lvert w-a\rvert=\rho_2$ vale $\frac1{w-z}=\sum_{n\ge0}\frac{(z-a)^n}{(w-a)^{n+1}}$, con convergencia uniforme en $w$ (cociente $\lvert z-a\rvert/\rho_2<1$), de modo que se integra término a término y la primera integral es $\sum_{n\ge0}c_n(z-a)^n$ con $c_n$ como en [(9.2)](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#eq:vc09-laurent). En $\lvert w-a\rvert=\rho_1$ vale $-\frac1{w-z}=\frac1{(z-a)-(w-a)}=\sum_{k\ge0}\frac{(w-a)^k}{(z-a)^{k+1}}$, uniforme porque $\rho_1/\lvert z-a\rvert<1$, y menos la segunda integral es $\sum_{k\ge0}\big[\tfrac1{2\pi i}\oint f(w)(w-a)^kdw\big](z-a)^{-k-1}=\sum_{n\le-1}c_n(z-a)^n$ con $n=-k-1$. Por el lema, la fórmula de $c_n$ da el mismo valor con $\rho_1$ que con $\rho_2$ (o cualquier $\rho$), porque $f(w)(w-a)^{-n-1}$ es holomorfa en $A$.

*Paso 3: convergencia y cota.* La estimación $ML$ del [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html) en la fórmula de $c_n$ da $\lvert c_n\rvert\le M(\rho)\rho^{-n}$ para todo $\rho\in(r,R)$. Para $n\ge0$ y $\lvert z-a\rvert<\rho<R$ queda $\lvert c_n(z-a)^n\rvert\le M(\rho)(\lvert z-a\rvert/\rho)^n$, geométrica convergente: la parte regular converge en $\lvert z-a\rvert<R$. Para $n=-k$, $k\ge1$, y $\rho>r$ con $\rho<\lvert z-a\rvert$, $\lvert c_{-k}(z-a)^{-k}\rvert\le M(\rho)(\rho/\lvert z-a\rvert)^k$: la parte principal converge en $\lvert z-a\rvert>r$. El criterio $M$ de Weierstrass da la convergencia uniforme en subanillos cerrados.

*Paso 4: unicidad.* Si $f=\sum b_n(z-a)^n$ uniformemente sobre $\lvert z-a\rvert=\rho$, se multiplica por $(z-a)^{-k-1}$ y se integra término a término: $\oint(z-a)^{n-k-1}dz=2\pi i$ si $n=k$ y $0$ en otro caso (cap. 6), de modo que $\oint f(z)(z-a)^{-k-1}dz=2\pi i\,b_k$, es decir $b_k=c_k$. $\blacksquare$

∎

*Diagrama: **De dónde salen las dos mitades.** Un anillo de centro $a$ entre un hueco interior de radio $r$ (donde $f$ puede fallar) y un radio exterior $R$. Dentro, dos circunferencias, $\rho_1$ y $\rho_2$, las dos recorridas en sentido antihorario (el signo $-$ de la fórmula equivale a recorrer $\rho_1$ en sentido horario), con el punto $z$ entre ellas. A la derecha, la fórmula de Cauchy del anillo: la integral exterior da la parte regular, que converge hasta $R$, y la interior la parte principal, que converge desde $r$; los coeficientes no dependen de la circunferencia elegida.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-diagrama-2))

Si $r=0$ y $f$ es holomorfa en todo el disco, $c_n=0$ para $n<0$ (el integrando es holomorfo y su integral es $0$) y la serie de Laurent es la de Taylor. Si solo lo es en $0<\lvert z-a\rvert<R$, la parte principal recoge lo que falla en $a$.

La unicidad tiene una consecuencia que sorprende al principio: una misma función tiene **varios** desarrollos de Laurent según el anillo. Es la galería: $1/(z(z-1))$ se descompone en fracciones simples como $\frac1{z-1}-\frac1z$. En $0<\lvert z\rvert<1$, $\frac1{z-1}=-\sum_{n\ge0}z^n$, y entonces

$$
\frac1{z(z-1)}=-\frac1z-1-z-z^2-\cdots\qquad(0<\lvert z\rvert<1).\tag{9.4}
$$

En $\lvert z\rvert>1$, $\frac1{z-1}=\frac1z\cdot\frac1{1-1/z}=\sum_{n\ge1}z^{-n}$, y entonces

$$
\frac1{z(z-1)}=\frac1{z^2}+\frac1{z^3}+\frac1{z^4}+\cdots\qquad(\lvert z\rvert>1).\tag{9.5}
$$

No hay contradicción con la unicidad: son anillos distintos, separados por la circunferencia $\lvert z\rvert=1$, que pasa por el polo $z=1$. El coeficiente $c_{-1}$ vale $-1$ en el primer anillo y $0$ en el segundo (los dos polos juntos suman $-1+1$), y alrededor de $1$, en $0<\lvert z-1\rvert<1$, el desarrollo es $\frac1{z-1}-1+(z-1)-\cdots$ con $c_{-1}=1$.

**Observación 9.7** (La galería). **$\dfrac1{z(z-1)}$** (entra aquí; vuelve en el [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html)) tiene dos polos simples, en $0$ y en $1$, y dos desarrollos de Laurent alrededor de $0$ según el anillo: [(9.4)](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#eq:vc09-g-dentro) y [(9.5)](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#eq:vc09-g-fuera). Su hermana $1/(z(z-2))$ es del [cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html).

*Diagrama: **$1/(z(z-1))$ en el plano.** El coloreado de dominio con sus dos polos (colores horarios) en $0$ y en $1$, y dos circunferencias unitarias, la de centro $0$ y la de centro $1$, que reparten el plano en anillos. A la derecha, los tres desarrollos de Laurent de las tres regiones y el valor de $c_{-1}$ en cada una. La rueda de colores es la del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html).* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-diagrama-3))

> **Laboratorio interactivo: Mueve el anillo de un desarrollo de Laurent y mira cambiar los coeficientes al cruzar una singularidad**
>
> Elige una función de la lista y arrastra el punto de la circunferencia $\lvert z-a\rvert=\rho$ (o usa el deslizador); también puedes mover el centro $a$. El anillo sombreado es el más grande alrededor de $a$ que contiene a la circunferencia sin singularidades. Las barras muestran los coeficientes $c_n$ de $n=-6$ a $6$, calculados con la fórmula integral. Cuando la circunferencia cruza una singularidad, los coeficientes cambian de golpe. Arranca con $1/(z(z-1))$, $a=0$ y $\rho=0{,}5$, donde $c_{-1}=c_0=c_1=\cdots=-1$; con $\rho=2$ queda $c_{-2}=c_{-3}=\cdots=1$ y $c_{-1}=0$.
>
> Arrastra el punto de la circunferencia (o usa el deslizador de ρ) y cruza una singularidad: los coeficientes se calculan con c_n = (1/2πi)∮ f(w)(w − a)^−n−1 dw sobre la circunferencia, y cambian de golpe al pasar de un anillo al siguiente. Cambia también el centro a. Las barras usan escala logarítmica con signo (hacia arriba positivo, hacia abajo negativo).
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-lab-2

La unicidad y la invariancia dan también el resultado anunciado en la sección anterior.

**Corolario 9.8** (logaritmos en un anillo). Sea $f$ holomorfa y sin ceros en $A=A(a;r,R)$, y sea $m=\frac1{2\pi i}\oint_{\lvert z-a\rvert=\rho}\frac{f'}{f}dz\in\mathbb Z$. Entonces $f(z)=(z-a)^me^{h(z)}$ con $h$ holomorfa en $A$, y el módulo de periodicidad de $f$ en $A$ es $2\pi i\,m\,\mathbb Z$. En particular, $f$ tiene un logaritmo holomorfo en $A$ si y solo si $m=0$.

**Demostración · [Corolario 9.8](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-log-anillo).** La integral no depende de $\rho$ por el lema de invariancia, y es entera por la proposición [Proposición 9.2](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-periodo). Sea $g=f/(z-a)^m$, que es holomorfa y sin ceros en $A$, con $g'/g=f'/f-m/(z-a)$ y $c_{-1}(g'/g)=\frac1{2\pi i}\oint g'/g=m-m=0$. La serie de Laurent de $g'/g$ en $A$ no tiene el término $(z-a)^{-1}$, así que se puede tomar primitiva término a término, $h(z)=\sum_{n\ne-1}c_n(z-a)^{n+1}/(n+1)$, que converge en $A$ (dividir por $n+1$ no cambia los radios). Entonces $(ge^{-h})'=0$ y $g=Ke^{h}$; absorbiendo $K=e^{\kappa}$ en $h$ queda $f=(z-a)^me^{h}$. Con esa forma, $f'/f=m/(z-a)+h'$, y como $h'$ tiene primitiva, el periodo de una curva cerrada $\gamma$ en $A$ es $m\oint_\gamma\frac{dz}{z-a}=2\pi i\,m\,n(\gamma,a)$; como $n(\gamma,a)$ toma todos los valores enteros (círculos recorridos varias veces), el módulo es $2\pi im\mathbb Z$. $\blacksquare$

∎

Por eso $e^{1/z}$ ($m=0$) tiene logaritmo y $z$ ($m=1$) no, y por eso $z^2e^z$ del diagrama 1 ($m=2$) tiene el módulo $4\pi i\mathbb Z$.

### Práctica (en la terminal): Calcula con SymPy los desarrollos de Laurent de 1/(z(z − 1)) en 0 < |z| < 1 y en |z| > 1

Vas a calcular con `sympy.series` los dos desarrollos de la galería y a comprobarlos en un punto de cada anillo. Trabajas en la carpeta `compleja` del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), con el entorno activado:

```
# Windows
cd $HOME\compleja
.venv\Scripts\activate

# macOS y Linux
cd ~/compleja
source .venv/bin/activate
```

1. Guarda este programa como `laurent.py` y ejecútalo con `python laurent.py`. Para el anillo exterior sustituye $z=1/w$ y desarrolla en $w=0$: es la idea de la sección final del capítulo.

```
"""Desarrollos de Laurent de 1/(z(z - 1)) en 0 < |z| < 1 y en |z| > 1, con SymPy.

Uso: python laurent.py
"""
import sympy as sp

z, w = sp.symbols("z w")
f = 1 / (z * (z - 1))

# Anillo 0 < |z| < 1: serie alrededor de 0 (con el término 1/z)
dentro = sp.series(f, z, 0, 6).removeO()
print("0 < |z| < 1:  ", dentro)

# Anillo |z| > 1: se sustituye z = 1/w y se desarrolla en w = 0
fuera_w = sp.series(f.subs(z, 1 / w), w, 0, 7).removeO()
fuera = sp.expand(fuera_w.subs(w, 1 / z))
print("|z| > 1:      ", fuera)

# Comprobación numérica en un punto de cada anillo
for punto, serie, nombre in [(0.5, dentro, "z = 0,5"), (2.0, fuera, "z = 2   ")]:
    exacto = float(f.subs(z, punto))
    aprox = float(serie.subs(z, punto))
    print(f"{nombre}: f = {exacto:.6f}, serie truncada = {aprox:.6f}")
```

2. En esta máquina la salida fue:

```
0 < |z| < 1:   -z**5 - z**4 - z**3 - z**2 - z - 1 - 1/z
|z| > 1:       z**(-2) + z**(-3) + z**(-4) + z**(-5) + z**(-6)
z = 0,5: f = -4.000000, serie truncada = -3.968750
z = 2   : f = 0.500000, serie truncada = 0.484375
```

3. Cambia `f` por `1 / (z * (z - 2))` y compara con los coeficientes $-\tfrac12,-\tfrac14,-\tfrac18,\dots$ en $0<\lvert z\rvert<2$.

**Qué observar:** que es la misma función con dos desarrollos distintos según el anillo: el primero tiene parte principal ($-1/z$) y potencias positivas; el segundo solo potencias negativas. Cada serie truncada se acerca al valor exacto solo en su propio anillo (en $z=0{,}5$ la del anillo exterior daría un valor sin sentido, porque $0{,}5$ no está en $\lvert z\rvert>1$).

## Singularidades evitables, polos y esenciales

> **Imagínalo así.** Una grieta en un vidrio puede ser de tres clases: un rasguño que se repara y deja el vidrio liso (evitable), un pozo cuya profundidad crece sin límite hacia el centro (un polo, con su orden como rapidez) o un astillado en infinitos fragmentos cada vez más finos (esencial). La parte principal de Laurent es la radiografía que las distingue.

Una **singularidad aislada** (*isolated singularity*) de $f$ en $a$ es un punto donde $f$ no está definida o no es holomorfa, pero lo es en un disco pinchado $0<\lvert z-a\rvert<R$. En ese anillo, con $r=0$, el desarrollo de Laurent existe, y se clasifica por su parte principal.

**Definición 9.9** (tipos de singularidad aislada). Sea $\sum c_n(z-a)^n$ el desarrollo de Laurent de $f$ en $0<\lvert z-a\rvert<R$. La singularidad en $a$ es:

- **evitable** (*removable*) si $c_{-k}=0$ para todo $k\ge1$ (la parte principal es cero);
- un **polo de orden $m$** (*pole*) si $c_{-m}\ne0$ y $c_{-k}=0$ para $k>m$ (la parte principal tiene un número finito de términos; con $m=1$, polo **simple**);
- **esencial** (*essential*) si $c_{-k}\ne0$ para infinitos $k$.

Ejemplos con las cifras de la galería: $\frac{\operatorname{sen}z}{z}=1-\frac{z^2}{6}+\cdots$ es evitable en $0$ (valor $1$); $\frac{e^z}{z^3}=\frac1{z^3}+\frac1{z^2}+\frac1{2z}+\frac16+\cdots$ es un polo de orden $3$ con $c_{-1}=\tfrac12$; $\frac{1-\cos z}{z^4}=\frac1{2z^2}-\frac1{24}+\cdots$ es un polo de orden $2$; y $e^{1/z}=\sum_{n\ge0}\frac{z^{-n}}{n!}=1+\frac1z+\frac1{2z^2}+\cdots$ es esencial en $0$, con $c_{-1}=1$. La parte principal de un polo de una racional son sus fracciones simples ([cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html)).

La clasificación se puede hacer sin calcular la serie, mirando cómo se porta $\lvert f\rvert$ cerca del punto. Para el primer caso basta una cota.

**Teorema 9.10** (Riemann de la singularidad evitable). Sea $f$ holomorfa en $0<\lvert z-a\rvert<R$. Son equivalentes: (i) $f$ se extiende a una función holomorfa en $D(a,R)$; (ii) $f$ está acotada cerca de $a$; (iii) $\lim_{z\to a}(z-a)f(z)=0$. En ese caso $f(a)=\lim_{z\to a}f(z)=c_0$.

**Demostración · [Teorema 9.10](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-riemann).** (i)⇒(ii)⇒(iii) es inmediato ((ii)⇒(iii) porque $\lvert(z-a)f\rvert\le M\lvert z-a\rvert\to0$). Falta (iii)⇒(i). Para $k\ge1$ y $0<\rho<R$, la fórmula de los coeficientes y la estimación $ML$ dan $\lvert c_{-k}\rvert=\big\lvert\frac1{2\pi i}\oint_{\lvert w-a\rvert=\rho}f(w)(w-a)^{k-1}dw\big\rvert\le\rho^{k}\max_{\lvert w-a\rvert=\rho}\lvert f\rvert$. Por (iii), para todo $\epsilon>0$ y $\rho$ pequeño, $\max\lvert f\rvert\le\epsilon/\rho$, y entonces $\lvert c_{-k}\rvert\le\epsilon\rho^{k-1}\le\epsilon R^{k-1}$. Como $\epsilon$ es arbitrario, $c_{-k}=0$ para todo $k\ge1$: la parte principal es $0$ y $f=\sum_{n\ge0}c_n(z-a)^n$, que es holomorfa en $D(a,R)$ con valor $c_0$ en $a$. $\blacksquare$

∎

Para los polos, la caracterización es por el comportamiento al infinito de $\lvert f\rvert$.

**Teorema 9.11** (caracterización de los polos). Sea $f$ holomorfa en $0<\lvert z-a\rvert<R$ y $m\ge1$. Son equivalentes: (i) $f$ tiene en $a$ un polo de orden $m$; (ii) $f(z)=g(z)/(z-a)^m$ con $g$ holomorfa en $D(a,R)$ y $g(a)\ne0$; (iii) $\lvert f(z)\rvert\to\infty$ cuando $z\to a$ y $1/f$ (con $1/f(a):=0$) tiene un cero de orden $m$ en $a$. En ese caso $\lim_{z\to a}(z-a)^mf(z)=c_{-m}\ne0$.

**Demostración · [Teorema 9.11](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-polos).** (i)⇒(ii): $g(z)=(z-a)^mf(z)=\sum_{n\ge-m}c_n(z-a)^{n+m}$ es una serie de potencias que converge en $D(a,R)$, con $g(a)=c_{-m}\ne0$. (ii)⇒(iii): cerca de $a$, $\lvert g\rvert\ge\lvert g(a)\rvert/2>0$, así que $\lvert f\rvert\ge\frac{\lvert g(a)\rvert}{2}\lvert z-a\rvert^{-m}\to\infty$; y $1/f=(z-a)^m/g$ es holomorfa en $a$ con un cero de orden $m$. (iii)⇒(i): si $1/f=(z-a)^mh$ con $h$ holomorfa y $h(a)\ne0$ (Taylor), $f=(z-a)^{-m}(1/h)$ y $1/h=\sum d_n(z-a)^n$ con $d_0\ne0$ cerca de $a$; por la unicidad el desarrollo de $f$ es $\sum_{n\ge0}d_n(z-a)^{n-m}$: parte principal con $m$ términos y $c_{-m}=d_0\ne0$. El límite sale de (ii). $\blacksquare$

∎

Una consecuencia es la **tricotomía** (*trichotomy*): o existe $\lim f(z)$ finito (evitable); o $\lvert f\rvert\to\infty$ (polo: $1/f\to0$ está acotada, por Riemann se extiende con valor $0$ y su cero tiene orden finito); o **no existe límite en $\hat{\mathbb C}$** y la singularidad es esencial.

*Diagrama: **Los tres tipos, coloreados.** $\frac{\operatorname{sen}z}{z}$ (evitable: cerca de $0$ el color es uniforme, porque el límite es $1$), $1/z^2$ (polo de orden $2$: los colores dan dos vueltas horarias y los anillos se aprietan) y $e^{1/z}$ (esencial: la rueda de colores se repite sin fin). Debajo de cada uno, su parte principal y lo que pasa con el límite.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-diagrama-4))

*Diagrama: **Clasificar una singularidad aislada.** ¿Está $f$ acotada cerca de $a$? Si sí, es evitable (Riemann). Si no, ¿tiende $\lvert f\rvert$ a $\infty$? Si sí, es un polo cuyo orden $m$ es el mayor $k$ con $c_{-k}\ne0$. Si no, es esencial. A la derecha, la misma decisión con la serie de Laurent: ningún término de la parte principal, un número finito o infinitos.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-diagrama-5))

> **Laboratorio interactivo: Clasificador: escribe f y un punto y mira calcularse paso a paso la parte principal y decidirse si es evitable, polo o esencial**
>
> Elige una función de la galería o escribe la tuya (el analizador es propio: números, `z`, `i`, `pi`, `e`, `+ - * / ^`, paréntesis y las funciones `exp`, `sin`, `cos`, `tan`, `sinh`, `cosh`, `log` y `sqrt`; nunca se evalúa texto como código) y un punto $a$. El laboratorio calcula los coeficientes de Laurent con la fórmula integral sobre una circunferencia pequeña, muestra la parte principal y decide el tipo; a la derecha ves el coloreado de $f$ alrededor de $a$. Arranca con $1/(z(z-1))$ en $a=0$: polo simple con $c_{-1}=-1$.
>
> El laboratorio elige una circunferencia pequeña |z − a| = ρ donde f es holomorfa, calcula en ella los coeficientes de Laurent c_n = (1/2πi)∮ f(w)(w − a)^−n−1 dw y decide: sin parte principal, evitable; una parte principal finita, polo (el orden es el mayor k con c_−k ≠ 0); infinitos términos, esencial. La imagen es el coloreado de f alrededor de a.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-lab-3

## El teorema de Casorati-Weierstrass

> **Imagínalo así.** En un pueblo extraño, por mucho que te acerques al centro y por pequeño que sea el vecindario que mires, siempre hay alguien cuyo premio está tan cerca como quieras del número que pediste. Es lo que hace una función cerca de una singularidad esencial.

El caso evitable y el del polo tienen imágenes controladas: en un entorno pequeño de un evitable, $f$ queda cerca de $c_0$, y en uno de un polo, $\lvert f\rvert$ es enorme. En una esencial ocurre lo contrario, y de forma radical.

**Teorema 9.12** (Casorati-Weierstrass). Si $f$ tiene una singularidad esencial aislada en $a$, entonces para todo $\delta>0$ pequeño la imagen $f\big(\{0<\lvert z-a\rvert<\delta\}\big)$ es **densa** (*dense*) en $\mathbb C$: para todo $w_0\in\mathbb C$ y todo $\epsilon>0$ hay $z$ con $0<\lvert z-a\rvert<\delta$ y $\lvert f(z)-w_0\rvert<\epsilon$. Recíprocamente, si una singularidad aislada tiene esa propiedad, es esencial.

**Demostración · [Teorema 9.12](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-casorati).** Por contradicción: supón que existen $w_0\in\mathbb C$, $\epsilon>0$ y $\delta>0$ con $\lvert f(z)-w_0\rvert\ge\epsilon$ en $0<\lvert z-a\rvert<\delta$. Entonces $g(z)=\dfrac1{f(z)-w_0}$ es holomorfa en ese disco pinchado y $\lvert g\rvert\le1/\epsilon$. Por el teorema de Riemann [Teorema 9.10](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-riemann), $g$ se extiende a una función holomorfa en $D(a,\delta)$. Hay dos casos. Si $g(a)\ne0$, $f=w_0+1/g$ es holomorfa en $a$ y la singularidad es evitable. Si $g(a)=0$, $g$ no es idénticamente cero y tiene un cero de orden $m\ge1$ en $a$; entonces $f-w_0=1/g$ cumple [Teorema 9.11](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-polos) (iii) y $f$ tiene un polo de orden $m$. En ambos casos $a$ no es esencial: contradicción. Para el recíproco, la imagen de un entorno de una singularidad evitable queda cerca de $c_0$ y la de un polo queda fuera de un disco grande: ninguna es densa. $\blacksquare$

∎

*Diagrama: **La demostración en un esquema.** Se supone que la imagen no es densa; entonces $g=1/(f-w_0)$ es acotada, Riemann la extiende, y según $g(a)$ valga o no $0$, $f$ resulta evitable o con un polo. Ninguna de las dos es una singularidad esencial.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-diagrama-6))

> **Laboratorio interactivo: Elige un valor w y un radio, y mira al laboratorio encontrar z cerca de 0 con e^(1/z) cerca de w: Casorati-Weierstrass**
>
> Elige $w$ (arrastra el punto o usa los deslizadores de módulo y argumento) y el radio $r$. A la derecha se amplía el disco $\lvert z\rvert<r$ y se dibujan las soluciones exactas de $e^{1/z}=w$ que caen dentro. La lectura da la primera solución dentro del disco, su módulo y la comprobación $e^{1/z_k}=w$. Baja $r$: siempre quedan infinitas. Con $w=0$ no hay ninguna. Arranca con $w=i$ y $r=0{,}2$: $\lvert z_k\rvert=0{,}127324;\ 0{,}015527;\ 0{,}001588$ para $k=1,10,100$.
>
> Arrastra w (izquierda) o usa los deslizadores: la lista de soluciones de e^1/z = w es z_k = 1/(Log w + 2πik). A la derecha, las que caen dentro del disco |z| < r (el disco se amplía para llenar la imagen). Baja r: siempre quedan infinitas, cada vez más pegadas al origen. Con w = 0 no hay ninguna.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-lab-4

## e^(1/z): todos los valores cerca del origen (el teorema de Picard, enunciado)

> **Imagínalo así.** Casorati dice que el pueblo reparte premios «cerca de» cualquiera que pidas. Para $e^{1/z}$ ocurre más: reparte **exactamente** cada premio, infinitas veces, en cualquier vecindario; solo se niega a dar el cero. Picard dice que esa es, a lo más, la única negativa posible.

Para $e^{1/z}$ se puede resolver la ecuación $e^{1/z}=w$ a mano, usando lo que se sabe del logaritmo ([cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html)).

**Proposición 9.13** (las soluciones de e^(1/z) = w). Si $w\ne0$, las soluciones de $e^{1/z}=w$ en $z\ne0$ son

$$
z_k=\frac1{\operatorname{Log}w+2\pi ik},\qquad k\in\mathbb Z\quad(k\ne0\text{ si }w=1),\tag{9.6}
$$

todas distintas, con $\lvert z_k\rvert\to0$ cuando $\lvert k\rvert\to\infty$. Si $w=0$, no hay solución.

**Demostración · [Proposición 9.13](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-exp-valores).** $e^{u}=w$ equivale a $u\in\log w=\operatorname{Log}w+2\pi i\mathbb Z$ ([cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html)); con $u=1/z$ queda $z=1/u$, que existe cuando $u\ne0$. Se tiene $u=0$ solo si $\operatorname{Log}w+2\pi ik=0$, es decir $\ln\lvert w\rvert=0$ y $\operatorname{Arg}w=-2\pi k\in(-\pi,\pi]$, lo que obliga a $k=0$ y $w=1$. Los $u_k=\operatorname{Log}w+2\pi ik$ son distintos y $\lvert u_k\rvert\ge2\pi\lvert k\rvert-\lvert\operatorname{Log}w\rvert\to\infty$, luego $\lvert z_k\rvert\to0$. Como $e^u\ne0$ para todo $u$, $w=0$ no se alcanza. $\blacksquare$

∎

Las cifras de la galería, con $w=i$ ($\operatorname{Log}i=i\pi/2$), son $\lvert z_k\rvert=1/(\pi/2+2\pi k)$:

| $k$ | $\lvert z_k\rvert$ |
|---|---|
| 1 | 0,127324 |
| 10 | 0,015527 |
| 100 | 0,001588 |

En cada disco $\lvert z\rvert<r$ caen las soluciones con $\lvert k\rvert$ grande, que son infinitas. Hay además una imagen geométrica: como $\operatorname{Re}(1/z_k)=\ln\lvert w\rvert$ para todo $k$, **todas las soluciones están sobre la circunferencia de nivel $\operatorname{Re}(1/z)=\ln\lvert w\rvert$**, una circunferencia que pasa por el origen, y en ella se amontonan hacia $0$, a razón de $2\pi$ de argumento de $1/z$ por solución.

*Diagrama: **$e^{1/z}$ a dos escalas.** El coloreado de dominio de $e^{1/z}$ en el cuadrado de lado $3$ y, a la derecha, el cuadrado diez veces más pequeño del centro: la imagen es cualitativamente la misma, con la rueda completa repitiéndose. Debajo, las fórmulas $\arg f=\operatorname{Im}(1/z)$ y $\log_2\lvert f\rvert=\operatorname{Re}(1/z)/\ln2$ y el comportamiento en cada semiplano.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-diagrama-7))

*Diagrama: **Las soluciones de $e^{1/z}=w$.** Con $w$ de módulo $e^2$ y argumento $\pi/2$, las soluciones $z_k=1/\big(2+i(\pi/2+2\pi k)\big)$ están sobre la circunferencia $\operatorname{Re}(1/z)=2$ (diámetro $1/2$) y se amontonan en $0$. A la derecha, los módulos $\lvert z_k\rvert$ para $w=i$ y para $w=-1$ en $k=1,10,100$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-diagrama-8))

Esto muestra que Casorati-Weierstrass, que solo asegura que los valores se acercan tanto como se quiera a cada $w_0$, queda corto para $e^{1/z}$: aquí se alcanza todo valor $\neq 0$, infinitas veces. Un teorema profundo dice que pasa siempre.

**Teorema 9.14** (gran teorema de Picard (enunciado)). Si $f$ tiene una singularidad esencial aislada en $a$, entonces en todo disco pinchado $0<\lvert z-a\rvert<\delta$ la función $f$ toma **todos** los valores complejos, con a lo más **un** valor excepcional, y cada valor que toma lo toma infinitas veces. La demostración es larga y se omite (véase *Para saber más*); $e^{1/z}$ muestra que el valor excepcional puede existir, y $\operatorname{sen}(1/z)$ que puede no haber ninguno.

Un corolario conocido es el **pequeño teorema de Picard** (*little Picard theorem*): una función entera no constante omite a lo más un valor ($e^z$ omite $0$). Se deduce del grande: un polinomio no constante toma todos los valores (teorema fundamental del álgebra, [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html)), y una entera que no es polinomio tiene una singularidad esencial en $\infty$ (sección siguiente).

## Funciones meromorfas y el punto del infinito

> **Imagínalo así.** Una carretera con baches aislados es transitable casi siempre. Una función **meromorfa** es así: holomorfa salvo en polos aislados. El infinito es un bache más: para estudiarlo se da vuelta al mapa con $w=1/z$ y pasa a ser el origen.

**Definición 9.15** (función meromorfa). Una función es **meromorfa** (*meromorphic*) en un abierto $\Omega$ si es holomorfa en $\Omega$ salvo en un conjunto $P$ sin puntos de acumulación en $\Omega$, y cada punto de $P$ es un polo.

Ejemplos: las racionales, $\tan z$, $1/\operatorname{sen}z$ y $\Gamma(z)$ (cap. 12) son meromorfas en $\mathbb C$. La suma y el producto de meromorfas son meromorfas (las singularidades evitables que aparezcan se arreglan), y si $f\not\equiv0$ en una región, $1/f$ también lo es, porque los ceros de $f$ son aislados: las meromorfas en una región forman un **cuerpo** (*field*: se puede sumar, multiplicar y dividir por lo que no es cero, como en $\mathbb Q$ o $\mathbb R$). En cambio $e^{1/z}$ no es meromorfa en $\mathbb C$ (el $0$ es una esencial).

Para estudiar $f$ «en el infinito», se supone $f$ holomorfa en $\{\lvert z\rvert>R_0\}$ y se mira $g(w)=f(1/w)$ en $0<\lvert w\rvert<1/R_0$. Se dice que $f$ tiene en $\infty$ la clase de singularidad que $g$ tiene en $0$. Con el desarrollo de Laurent $f(z)=\sum c_nz^n$ en $\lvert z\rvert>R_0$, se tiene $g(w)=\sum c_nw^{-n}$ y la **parte principal en el infinito** (*principal part at infinity*) es $\sum_{n\ge1}c_nz^n$. Entonces:

- $\infty$ es **evitable** si $c_n=0$ para todo $n\ge1$: existe $\lim_{z\to\infty}f=c_0$ y se define $f(\infty)=c_0$;
- $\infty$ es un **polo de orden $m$** si $c_m\ne0$ y $c_n=0$ para $n>m$: $f(z)\sim c_mz^m$;
- $\infty$ es **esencial** si $c_n\ne0$ para infinitos $n\ge1$.

Con las cuentas de la galería: $z^2$ tiene un polo de orden $2$ en $\infty$; $\frac1{z(z-1)}$ tiene un cero de orden $2$ (evitable, con $f(\infty)=0$); $\frac{z^2-1}{z^2+1}$ es evitable con $f(\infty)=1$; $e^{1/z}$ es evitable con $f(\infty)=1$ (aunque es esencial en $0$); y $e^z$, $\operatorname{sen}z$ son esenciales en $\infty$, porque $e^z=\sum z^n/n!$ tiene infinitos términos. En cambio $\tan z$ no tiene clasificación en $\infty$: sus polos $\pi/2+k\pi$ se acumulan allí, y $\infty$ **no es una singularidad aislada**.

*Diagrama: **El infinito de $f$ es el origen de $g(w)=f(1/w)$.** Tres coloreados de $g$ cerca de $w=0$: $f=z^2$ da $1/w^2$ (polo doble: el infinito es un polo de orden $2$), $f=(z^2-1)/(z^2+1)$ da una $g$ holomorfa en $0$ con valor $1$ (evitable) y $f=e^z$ da $e^{1/w}$ (esencial).* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-diagrama-9))

> **Laboratorio interactivo: Sigue a f(z) cuando |z| crece con la sustitución z = 1/w y mira en la esfera si el infinito es polo, evitable o esencial**
>
> Elige una función y sube $\lvert z\rvert$. A la izquierda, en la esfera de Riemann, el círculo $\lvert z\rvert=R$ y su rayo se acercan al polo norte $N=\infty$. A la derecha, la imagen por $f$ de ese círculo (naranja) y del rayo (azul): se aprieta contra $N$ si el infinito es un polo, contra un punto $c$ si es evitable, y recorre la esfera si es esencial. La lectura clasifica el infinito con los coeficientes de Laurent. Arranca con $z^2$: polo de orden $2$.
>
> A la izquierda, el plano de z envuelto en la esfera: el círculo |z| = R y su rayo se acercan al polo norte N = ∞ al subir R. A la derecha, la imagen por f de ese círculo (naranja) y del rayo (azul). Si f(z) → ∞ el círculo imagen se aprieta contra N (polo); si f(z) → c, contra el punto c (evitable); si recorre la esfera entera (o su cobertura densa) por muy grande que sea R, la singularidad es esencial. Los puntos del lado oculto se dibujan huecos.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-lab-5

Liouville es el teorema de Riemann en el infinito.

**Proposición 9.16** (enteras y su comportamiento en el infinito). Sea $f=\sum c_nz^n$ entera. (a) $\infty$ es evitable si y solo si $f$ es constante; (b) $\infty$ es un polo de orden $m$ si y solo si $f$ es un polinomio de grado $m$; (c) $\infty$ es esencial si y solo si $f$ no es un polinomio (una entera **trascendente**: $e^z$, $\operatorname{sen}z$).

**Demostración · [Proposición 9.16](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-enteras).** Como $f$ es entera, su serie de Taylor es su serie de Laurent en $\lvert z\rvert>R_0$ para todo $R_0$. Las condiciones sobre los $c_n$, $n\ge1$, de la clasificación en el infinito son entonces: ninguno distinto de cero (a: $f=c_0$), un número finito con último $c_m\ne0$ (b: polinomio de grado $m$) o infinitos (c). Para (a), también: si $f$ es acotada, $g(w)=f(1/w)$ lo es, es evitable en $0$ por Riemann, y $f$ es constante. $\blacksquare$

∎

Las únicas meromorfas «sin problemas en el infinito» son las racionales.

**Teorema 9.17** (meromorfas en la esfera de Riemann). Sea $f$ meromorfa en $\mathbb C$ y con $\infty$ evitable o polo (**meromorfa en $\hat{\mathbb C}$**). Entonces $f$ es una función racional (un cociente de polinomios), y recíprocamente.

**Demostración · [Teorema 9.17](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#vc09-racionales).** Como $\infty$ no es esencial, no hay polos en $\lvert z\rvert>R_0$ para algún $R_0$; los polos en $\mathbb C$ son entonces los de un disco cerrado, finitos por no acumularse: $a_1,\dots,a_s$. Sea $p_j(z)=\sum_{k=1}^{m_j}c^{(j)}_{-k}(z-a_j)^{-k}$ la parte principal de $f$ en $a_j$, y $q(z)=\sum_{n=1}^{m}c_nz^n$ la parte principal en $\infty$ (un polinomio, o $0$ si $\infty$ es evitable). La función $h=f-\sum_jp_j-q$ tiene en cada $a_j$ una singularidad evitable (se resta justo la parte principal; los demás $p_i$ y $q$ son holomorfos allí), así que es entera; y en $\infty$, $f-q$ tiene parte principal $0$ y cada $p_j\to0$, de modo que $h$ está acotada en $\lvert z\rvert>R_0$, y también en el disco cerrado. Por Liouville ([cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html)), $h$ es constante. Entonces $f=\text{cte}+\sum_jp_j+q$ es racional. Recíprocamente, una racional tiene finitos polos y $\infty$ evitable o polo (su orden en $\infty$ es grado del numerador menos grado del denominador). $\blacksquare$

∎

La demostración da de paso la descomposición en fracciones simples del [cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html): una racional es una constante más las partes principales de sus polos más un polinomio.

*Diagrama: **Quién es quién.** Un mapa de funciones: los polinomios dentro de las enteras y dentro de las racionales; las enteras trascendentes ($e^z$, $\operatorname{sen}z$) con una esencial en $\infty$; las racionales (meromorfas en $\hat{\mathbb C}$) con $\infty$ evitable o polo; y las meromorfas que no son ni lo uno ni lo otro ($\tan z$, $\Gamma$), con polos que se acumulan en $\infty$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#09-diagrama-10))

> **En la práctica.** **La serie de Laurent está en el procesamiento de señales.** La **transformada Z** (*Z-transform*) de una señal $x[n]$ (una lista de números, uno por instante $n$) es la serie de Laurent $X(z)=\sum x[n]z^{-n}$, y su **región de convergencia** (*region of convergence*) es un anillo. La misma fórmula $X(z)=z/(z-a)$ describe dos señales según el anillo: en $\lvert z\rvert>\lvert a\rvert$, $x[n]=a^n$ para $n\ge0$ (señal **causal**, *causal*: empieza en el instante $0$ y no tiene pasado); en $\lvert z\rvert<\lvert a\rvert$, $x[n]=-a^n$ para $n<0$ (**anticausal**, *anticausal*: vive solo antes del instante $0$). Son desarrollos análogos a los dos de $1/(z(z-1))$, uno por anillo. `scipy.signal.residuez` da las fracciones simples. En el computador, la aritmética **IEEE 754** (*Institute of Electrical and Electronics Engineers*, norma de coma flotante) hace que con números de NumPy (`np.float64(1.0)/0.0` o `np.divide(1.0, 0.0)`) la división dé `inf` (un polo) y `0.0/0.0` dé `nan`, con un aviso (en Python puro, `1.0/0.0` lanza `ZeroDivisionError`): ninguna arregla sola una evitable como $\operatorname{sen}z/z$ en $0$.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Halla los desarrollos de Laurent de $\dfrac1{z(z-2)}$ en $0<\lvert z\rvert<2$ y en $\lvert z\rvert>2$, y el valor de $c_{-1}$ en cada uno.

**Pista.** Usa $\frac1{z(z-2)}=\frac12\big(\frac1{z-2}-\frac1z\big)$ y desarrolla $\frac1{z-2}$ en serie geométrica de $z/2$ o de $2/z$ según el anillo.

**Solución.** En $0<\lvert z\rvert<2$, $\frac1{z-2}=-\frac12\sum_{n\ge0}(z/2)^n$, luego $f=-\frac1{2z}-\frac14-\frac z8-\frac{z^2}{16}-\cdots$ y $c_{-1}=-\tfrac12$. En $\lvert z\rvert>2$, $\frac1{z-2}=\sum_{n\ge0}2^nz^{-n-1}$, luego $f=\frac12\sum_{n\ge1}2^nz^{-n-1}=\frac1{z^2}+\frac2{z^3}+\frac4{z^4}+\cdots$ y $c_{-1}=0$.

**Ejercicio 9.2** ★☆☆. Clasifica la singularidad en $0$ de: (a) $\frac{\operatorname{sen}z}z$, (b) $\frac{1-\cos z}{z^4}$, (c) $\frac{e^z}{z^3}$, (d) $ze^{1/z}$. Para cada una da la parte principal o el límite.

**Pista.** Desarrolla el numerador en serie y divide; en (d) multiplica la serie de $e^{1/z}$ por $z$.

**Solución.** (a) Evitable, límite $1$. (b) $1-\cos z=\frac{z^2}2-\frac{z^4}{24}+\cdots$, luego $f=\frac1{2z^2}-\frac1{24}+\cdots$: polo de orden $2$. (c) $\frac1{z^3}+\frac1{z^2}+\frac1{2z}+\frac16+\cdots$: polo de orden $3$, $c_{-1}=\tfrac12$. (d) $z+1+\frac1{2z}+\frac1{6z^2}+\cdots$: infinitos términos en la parte principal, esencial, con $c_{-1}=\tfrac12$.

**Ejercicio 9.3** ★☆☆. Di qué clase de singularidad tiene en $\infty$ cada una: $z^2-1$; $\dfrac1{z^2+1}$; $e^{1/z}$; $\dfrac{z^3+1}{z^2-1}$.

**Pista.** Mira el comportamiento de $f(z)$ cuando $\lvert z\rvert\to\infty$, o el desarrollo de $f(1/w)$ en $w=0$.

**Solución.** $z^2-1$: polo de orden $2$. $1/(z^2+1)$: evitable con $f(\infty)=0$ y cero de orden $2$. $e^{1/z}$: evitable con $f(\infty)=1$. $(z^3+1)/(z^2-1)$: grado $3-2=1$, polo simple.

**Ejercicio 9.4** ★★☆. Demuestra que si $f$ tiene un polo de orden $m$ en $a$, entonces $f'/f$ tiene un polo simple en $a$ con $c_{-1}=-m$, y que si $f$ tiene un cero de orden $n$, $c_{-1}(f'/f)=n$.

**Pista.** Escribe $f=(z-a)^{\mp k}g$ con $g(a)\ne0$ y deriva logarítmicamente.

**Solución.** Con $f=(z-a)^{-m}g$, $g(a)\ne0$: $\frac{f'}f=\frac{-m}{z-a}+\frac{g'}g$, y $g'/g$ es holomorfa cerca de $a$ porque $g(a)\ne0$; entonces $f'/f$ tiene un polo simple y su coeficiente de $1/(z-a)$ es $-m$. Con un cero de orden $n$ se tiene $f=(z-a)^ng$ y el mismo cálculo da $+n$. (Este es el hecho que, integrado, cuenta ceros y polos en el [cap. 11](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html).)

**Ejercicio 9.5** ★★☆. Demuestra que $\operatorname{sen}(1/z)$ tiene una singularidad esencial en $0$ sin calcular su serie de Laurent.

**Pista.** Mira dónde vale $0$ y qué pasaría si fuera evitable o un polo.

**Solución.** $\operatorname{sen}(1/z)$ se anula en $z_k=1/(k\pi)$, que se acumulan en $0$. Si fuera evitable, se extendería a una holomorfa con ceros que se acumulan, luego idénticamente cero (identidad, [cap. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html)): falso. Si fuera un polo, $\lvert f\rvert\to\infty$, imposible con $f(z_k)=0$. Queda esencial.

**Ejercicio 9.6** ★★☆. Resuelve $e^{1/z}=-1$ y da los tres $\lvert z_k\rvert$ más grandes.

**Pista.** Usa [(9.6)](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html#eq:vc09-soluciones) con $\operatorname{Log}(-1)=i\pi$.

**Solución.** $z_k=\dfrac1{i\pi(2k+1)}$, puramente imaginarias, con $\lvert z_k\rvert=\dfrac1{\pi\lvert2k+1\rvert}$. Los tres mayores son $0{,}318310$ ($k=0,-1$), $0{,}106103$ ($k=1,-2$) y $0{,}063662$ ($k=2,-3$). Hay infinitas más, con $\lvert z_k\rvert\to0$.

**Ejercicio 9.7** ★★★. Sea $a$ una singularidad aislada de $f$ y supón que $\operatorname{Re}f\le M$ en un disco pinchado alrededor de $a$. Demuestra que $a$ es evitable.

**Pista.** Considera $g=1/(f-M-1)$: está acotada. Luego descarta el caso en que $g(a)=0$ mirando $\operatorname{Re}f$ sobre una dirección bien elegida.

**Solución.** Como $\operatorname{Re}(f-M-1)\le-1$, $\lvert f-M-1\rvert\ge1$ y $g=1/(f-M-1)$ está acotada por $1$; por Riemann se extiende. Si $g(a)\ne0$, $f=M+1+1/g$ es holomorfa en $a$. Si $g(a)=0$ con orden $m\ge1$, $f-M-1=(z-a)^{-m}u(z)$ con $u(a)\ne0$; sea $\varphi$ con $\cos(\arg u(a)-m\varphi)=1$ y $z=a+\epsilon e^{i\varphi}$: $\operatorname{Re}(f-M-1)\approx\epsilon^{-m}\lvert u(a)\rvert\to+\infty$ contradice $\le-1$. Luego solo queda el primer caso.

## Con la IA

### Prompt para la IA: Ponme a prueba clasificando singularidades

```
Dame cinco funciones con una singularidad aislada, de modo que haya al menos una evitable, un polo de orden mayor que $1$ y una esencial. Pídeme que las clasifique y que justifique con la parte principal de Laurent o con el comportamiento de $\lvert f\rvert$. Si me equivoco, dime qué término de la serie decide.
```

### Prompt para la IA: Revisa mi desarrollo de Laurent

```
Te voy a dar una función racional y dos anillos. Te escribiré el desarrollo de Laurent que obtuve en cada anillo. Dime si alguno está mal, en qué anillo es válido de verdad y cuánto vale $c_{-1}$, y pregúntame por qué la misma función tiene desarrollos distintos.
```

## La idea clave

Una serie de Laurent es una serie de Taylor con potencias negativas: la parte regular viene de afuera del anillo y la principal del agujero. Una función tiene un desarrollo distinto en cada anillo limitado por sus singularidades. Cerca de una singularidad aislada la parte principal decide el tipo: vacía, evitable (Riemann: basta que $f$ esté acotada); finita, un polo, cuyo orden es el de la potencia más negativa; infinita, esencial, donde $f$ se acerca a todo valor (Casorati-Weierstrass) y, de hecho, lo toma salvo a lo más uno (Picard). El infinito se estudia con $w=1/z$, y las funciones sin esenciales, incluso en $\infty$, son las racionales. **Cerca de una singularidad aislada, la parte principal de Laurent dice todo lo que importa.**

## Pruébate

### Pruébate

- **¿Por qué una función puede tener varios desarrollos de Laurent con el mismo centro?**
  Respuesta: Porque el desarrollo es válido en un anillo, y la misma función tiene un desarrollo distinto en cada anillo limitado por sus singularidades; por ejemplo, $1/(z(z-1))$ tiene uno en $0<\lvert z\rvert<1$ y otro en $\lvert z\rvert>1$.
- **¿Qué dice el teorema de Riemann sobre una singularidad aislada?**
  Respuesta: Si $f$ está acotada cerca del punto, la singularidad es evitable: la parte principal es cero y poniendo $f(a)=\lim f$ queda holomorfa.
- **¿Cómo se distingue un polo de una singularidad esencial usando $\lvert f\rvert$?**
  Respuesta: En un polo $\lvert f\rvert\to\infty$ al acercarse al punto; en una esencial no existe el límite de $f$ en $\hat{\mathbb C}$.
- **¿Qué es el orden de un polo en términos de la parte principal?**
  Respuesta: Es el mayor $m$ con $c_{-m}\ne0$; equivale a que $(z-a)^mf(z)$ tenga un límite finito distinto de $0$.
- **¿Qué afirma Casorati-Weierstrass y por qué queda corto para $e^{1/z}$?**
  Respuesta: Que cerca de una esencial la imagen de todo disco pinchado es densa; para $e^{1/z}$ se alcanza exactamente todo $w\ne0$, infinitas veces, con $z_k=1/(\operatorname{Log}w+2\pi ik)$.
- **¿Qué valor omite $e^{1/z}$ y qué dice Picard al respecto?**
  Respuesta: Omite el $0$; Picard dice que una esencial omite a lo más un valor y toma los demás infinitas veces.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se invierte una transformada Z racional cuando tiene polos dentro y fuera del círculo unidad?
   Pista: busca «inverse Z-transform partial fractions two-sided signal».
2. ¿Cómo evalúan las bibliotecas numéricas $\operatorname{sen}z/z$ cerca de $0$ sin perder cifras?
   Pista: busca «sinc function numerical evaluation removable singularity».
3. ¿Cómo se demuestra el gran teorema de Picard?
   Pista: busca «great Picard theorem proof Montel modular function».
4. ¿Qué es el teorema de Mittag-Leffler y qué dice sobre construir una función meromorfa con polos y partes principales prescritos?
   Pista: busca «Mittag-Leffler theorem principal parts».

## Para saber más

### Para saber más

- [Laurent series](https://en.wikipedia.org/wiki/Laurent_series) · definición, existencia y unicidad, y ejemplos de desarrollos en distintos anillos, en inglés
- [Removable singularity](https://en.wikipedia.org/wiki/Removable_singularity) · singularidades evitables y el teorema de Riemann, en inglés
- [Riemann's theorem on removable singularities](https://en.wikipedia.org/wiki/Riemann%27s_theorem_on_removable_singularities) · el teorema de Riemann con sus variantes, en inglés
- [Essential singularity](https://en.wikipedia.org/wiki/Essential_singularity) · singularidades esenciales, con los teoremas de Casorati-Weierstrass y de Picard, en inglés
- [Casorati-Weierstrass theorem](https://en.wikipedia.org/wiki/Casorati%E2%80%93Weierstrass_theorem) · enunciado y demostración, en inglés
- [Picard theorem](https://en.wikipedia.org/wiki/Picard_theorem) · los teoremas grande y pequeño de Picard, en inglés
- [Meromorphic function](https://en.wikipedia.org/wiki/Meromorphic_function) · funciones meromorfas y el cuerpo que forman, en inglés
- [Mittag-Leffler's theorem](https://en.wikipedia.org/wiki/Mittag-Leffler%27s_theorem) · construir meromorfas con polos dados, en inglés
- [Z-transform](https://en.wikipedia.org/wiki/Z-transform) · la serie de Laurent en el procesamiento de señales y su región de convergencia, en inglés
- [Domain coloring](https://en.wikipedia.org/wiki/Domain_coloring) · variantes del coloreado de dominio, en inglés
- [Series expansions in SymPy](https://docs.sympy.org/latest/modules/series/series.html) · series y los desarrollos con potencias negativas, en inglés
- [scipy.signal.residuez](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.residuez.html) · fracciones simples de una función racional en z^{-1}, en inglés

---

# El teorema de los residuos y el cálculo de integrales

*De la serie de Laurent de una singularidad solo sobrevive un coeficiente cuando se da una vuelta completa: el residuo (residue), el de 1/(z − a). El teorema de los residuos (residue theorem) dice que la integral de f sobre un contorno es 2πi por la suma de los residuos encerrados, y convierte una integral difícil en álgebra de polos. Con él se calculan integrales reales que ninguna primitiva alcanza: las trigonométricas sobre [0, 2π] con z = e^(iθ), las racionales sobre toda la recta con un semicírculo grande, las de Fourier con el lema de Jordan (Jordan's lemma), las que tienen polos en el eje con una muesca (*indentation*, un arco pequeño que esquiva el polo) y las de potencias con un ojo de cerradura (keyhole) alrededor de un corte de rama. Al final, el mismo método suma series: Σ 1/n² = π²/6.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [capítulo 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html) dejó la serie de Laurent y la clasificación de las singularidades aisladas. Este capítulo usa un solo coeficiente de esa serie, el de $1/(z-a)$, porque es el único que una integral sobre un camino cerrado no destruye. El resultado es el teorema de los residuos, la herramienta de cálculo más eficaz de toda la variable compleja: una integral que habría que resolver con ingenio, o que no tiene primitiva elemental, se vuelve una suma de números que se leen en la función.

Las figuras y los laboratorios usan el coloreado de dominio del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html): el tono es el argumento de $f(z)$, el brillo en anillos es el módulo (cada anillo duplica el módulo) y un polo de orden $n$ es un punto donde los colores dan $n$ vueltas en sentido horario.

## El residuo y cómo calcularlo en un polo

> **Imagínalo así.** Alrededor de una fuente de agua metida en el fondo de un estanque, lo único que mide un anillo de sensores es cuánta agua sale en total, no la forma de la fuente: puede ser un caño grueso, un chorro fino o varios. El **residuo** (*residue*) es ese caudal neto de una singularidad: de todos los términos de la serie de Laurent, solo uno «sale» de la singularidad; los demás giran sin aportar, y al dar la vuelta completa se cancelan.

Sea $a$ una singularidad aislada de $f$. En el anillo $0<\lvert z-a\rvert<r$ la serie de Laurent del [cap. 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html) es $f(z)=\sum_{n\in\mathbb Z}c_n(z-a)^n$.

**Definición 10.1** (residuo). El **residuo** de $f$ en $a$ es el coeficiente $c_{-1}$ de $(z-a)^{-1}$ en su serie de Laurent en $0<\lvert z-a\rvert<r$. Se escribe $\operatorname{Res}(f,a)$. Si $a$ es una singularidad evitable, $\operatorname{Res}(f,a)=0$.

La razón de que ese coeficiente sea especial está en la integral sobre un círculo pequeño.

**Proposición 10.2** (el residuo es una integral). Si $0<\rho<r$ y $C_\rho$ es la circunferencia $\lvert z-a\rvert=\rho$ recorrida una vez en sentido antihorario, entonces

$$
\operatorname{Res}(f,a)=\frac1{2\pi i}\oint_{C_\rho}f(z)\,dz .\tag{10.1}
$$

**Demostración · [Proposición 10.2](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-res-integral).** La serie de Laurent converge uniformemente sobre el compacto $C_\rho$ (cap. 9), así que se integra término a término. Con $z=a+\rho e^{it}$, $\oint_{C_\rho}(z-a)^n\,dz=i\rho^{n+1}\int_0^{2\pi}e^{i(n+1)t}dt$, que vale $0$ si $n\ne-1$ (la integral de $e^{imt}$, $m\ne0$, sobre un periodo es nula) y $2\pi i$ si $n=-1$. Solo sobrevive $c_{-1}$. $\blacksquare$

∎

Esto ya calcula un residuo sin desarrollar nada, y es la prueba de la que depende todo lo demás. Para los polos hay fórmulas que evitan la serie.

**Teorema 10.3** (residuo en un polo). Sea $a$ un polo de $f$ de orden $m\ge1$ y $g(z)=(z-a)^mf(z)$ (holomorfa en $a$ y con $g(a)\ne0$).

1. En general, $\displaystyle\operatorname{Res}(f,a)=\frac{g^{(m-1)}(a)}{(m-1)!}=\frac1{(m-1)!}\lim_{z\to a}\frac{d^{\,m-1}}{dz^{m-1}}\bigl[(z-a)^mf(z)\bigr]$.
2. Si $m=1$, $\operatorname{Res}(f,a)=\lim_{z\to a}(z-a)f(z)$.
3. Si $f=p/q$ con $p,q$ holomorfas en $a$, $p(a)\ne0$, $q(a)=0$ y $q'(a)\ne0$, entonces $a$ es un polo simple y $\operatorname{Res}(f,a)=p(a)/q'(a)$.

**Demostración · [Teorema 10.3](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-formulas).** (1) Como $g$ es holomorfa en un disco alrededor de $a$, es igual a su serie de Taylor (cap. 7): $f(z)=\dfrac{g(z)}{(z-a)^m}=\sum_{k\ge0}\dfrac{g^{(k)}(a)}{k!}(z-a)^{k-m}$. El exponente es $-1$ cuando $k=m-1$, y ese coeficiente es $g^{(m-1)}(a)/(m-1)!$. (2) es (1) con $m=1$. (3) Como $q(a)=0$ y $q'(a)\ne0$, $q(z)=(z-a)h(z)$ con $h$ holomorfa y $h(a)=q'(a)$, así que $(z-a)f(z)=p(z)/h(z)\to p(a)/q'(a)$. $\blacksquare$

∎

El orden $m$ de la fórmula (1) puede ser **cualquiera mayor o igual** que el orden real: con un $m$ de más, $g$ solo gana un cero en $a$ y la derivada de más no cambia el resultado. Con un $m$ de menos, $g$ explota en $a$ y la fórmula deja de valer. Un polo no obliga a un residuo distinto de cero: $\cos z/z^2$ tiene un polo doble en $0$ y residuo $0$.

**Observación 10.4** (La galería). Este capítulo reúne piezas de la galería del curso: $1/(1+z^2)$, con polos en $\pm i$ (entró en el [cap. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html)); $1/(z(z-2))$, con residuos $-\tfrac12$ en $0$ y $\tfrac12$ en $2$ (entró en el [cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html)); $1/(z(z-1))$ y $e^{1/z}$, con residuo $1$ en $0$ y singularidad esencial (entraron en el [cap. 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html)); y $\operatorname{Log}z$ con su corte de rama (cap. 5). También la racional $(z^2+1)/(z(z-2))$ del [cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html), cuyas fracciones simples $1-\frac{1/2}{z}+\frac{5/2}{z-2}$ dan los residuos $-\tfrac12$ en $0$ y $\tfrac52$ en $2$: en un polo simple el residuo es el numerador de la fracción simple.

*Diagrama: **Cómo calcular un residuo.** Se clasifica la singularidad (cap. 9) y se elige el método: evitable, residuo 0; polo simple, el límite de $(z-a)f$ o el cociente $p(a)/q'(a)$; polo de orden $m$, la derivada de orden $m-1$ de $(z-a)^mf$ dividida por $(m-1)!$; esencial, el coeficiente $c_{-1}$ de Laurent. Abajo, cuatro advertencias, entre ellas que SymPy cubre los polos pero se rinde ante una esencial.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-diagrama-1))

En la calculadora, cada función tiene un polo de orden conocido; elige el $m$ con el que aplicas la fórmula y mira los pasos.

> **Laboratorio interactivo: Calculadora de residuos: en un polo de orden m, mira los pasos de la fórmula con la derivada de orden m − 1**
>
> Elige una de las ocho funciones (todas con un polo en $a$, que está en el centro del coloreado de dominio) y el $m$ con el que aplicas la fórmula. Con $m$ igual al orden real, la lectura muestra $g$, la derivada que se toma y el resultado; con un $m$ mayor, el mismo residuo con más trabajo; con un $m$ menor, el aviso de que la fórmula no se aplica. El círculo de prueba de radio $\rho$ comprueba el valor con 64 puntos. Los residuos de referencia: $-\tfrac12$ para $1/(z(z-2))$ en $0$; $\tfrac12$ para $e^z/z^3$ en $0$; $-i/4$ para $1/(z^2+1)^2$ en $i$.
>
> El centro del dibujo es el polo a. Los colores dan alrededor de a tantas vueltas en sentido horario como el orden del polo (rojo → amarillo → verde al revés). Elige m (el orden real o uno mayor) y mira los pasos de la fórmula; con m menor que el orden real, g no es holomorfa en a y la fórmula no se aplica.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-lab-1

Los residuos «con la derivada» son una cuenta rutinaria. Con $e^z/z^3$ en $0$: $g=e^z$, $g''(0)/2!=\tfrac12$. Con $1/(z^2+1)^2$ en $i$ (polo doble porque $z^2+1=(z-i)(z+i)$): $g=1/(z+i)^2$, $g'(i)=-2/(2i)^3=-i/4$. Una esencial no tiene fórmula, y $e^{1/z}=\sum_{n\ge0}\frac1{n!}z^{-n}$ da el residuo $1$ leyéndolo en la serie.

## El teorema de los residuos

Es la primera vez que se hace lo que anunciaba el cap. 8: una integral sobre un camino cerrado se calcula con lo que pasa en pocos puntos.

**Teorema 10.5** (teorema de los residuos). Sea $\Omega$ una región, $A=\{a_1,\dots,a_m\}\subset\Omega$ un conjunto finito, $f$ holomorfa en $\Omega\setminus A$ y $\gamma$ un ciclo (cap. 8) en $\Omega\setminus A$ homólogo a $0$ en $\Omega$, es decir, con $n(\gamma,w)=0$ para todo $w\notin\Omega$. Entonces

$$
\oint_\gamma f(z)\,dz=2\pi i\sum_{k=1}^m n(\gamma,a_k)\operatorname{Res}(f,a_k).\tag{10.2}
$$

En todos los contornos de este capítulo (circunferencias, semicírculos, rectángulos) el camino es simple y antihorario, de modo que $n(\gamma,a)=1$ para los puntos de adentro y $0$ para los de afuera, como se calculó a mano en el [cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html), y la suma se reduce a los residuos encerrados.

**Demostración · [Teorema 10.5](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-teorema).** Para cada $k$, sea $P_k(z)=\sum_{n\ge1}c^{(k)}_{-n}(z-a_k)^{-n}$ la parte principal de $f$ en $a_k$ (cap. 9). Esa serie converge para todo $z\ne a_k$: es la parte de Laurent que converge «hacia afuera» en el anillo $0<\lvert z-a_k\rvert<\infty$, así que $P_k$ es holomorfa en $\mathbb C\setminus\{a_k\}$. Cerca de $a_k$, $f-P_k$ es la serie de potencias $\sum_{n\ge0}c_n(z-a_k)^n$ (la parte no negativa de Laurent), holomorfa en el disco, y los $P_j$ con $j\ne k$ son holomorfas en $a_k$. Entonces $g=f-\sum_jP_j$ está acotada cerca de cada $a_k$ y, por el teorema de Riemann sobre singularidades evitables (cap. 9), se extiende a una función holomorfa en todo $\Omega$.

Por el teorema de Cauchy homológico del [cap. 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html), $\oint_\gamma g\,dz=0$. Además $\oint_\gamma(z-a)^{-n}dz=0$ si $n\ge2$ (tiene primitiva $(z-a)^{1-n}/(1-n)$ en $\mathbb C\setminus\{a\}$) y $\oint_\gamma(z-a)^{-1}dz=2\pi i\,n(\gamma,a)$. Integrando término a término la serie de $P_k$ (converge uniformemente sobre el compacto $\gamma$), $\oint_\gamma P_k\,dz=2\pi i\,n(\gamma,a_k)\,c^{(k)}_{-1}$. Al sumar, $\oint_\gamma f\,dz=\oint_\gamma g\,dz+\sum_k\oint_\gamma P_k\,dz=2\pi i\sum_kn(\gamma,a_k)\operatorname{Res}(f,a_k)$. $\blacksquare$

∎

*Diagrama: **El teorema de los residuos.** Una curva cerrada $\gamma$, antihoraria, con tres singularidades adentro (con sus residuos $-\tfrac12$, $\tfrac52$ y $i$) y dos afuera. La integral vale $2\pi i\,(-\tfrac12+\tfrac52+i)=-2\pi+4\pi i$: las de afuera no cuentan.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-diagrama-2))

*Diagrama: **Esquema de la demostración.** Se resta de $f$ la parte principal de cada singularidad. Lo que queda, $g$, es holomorfa y su integral es $0$ (Cauchy homológico); cada parte principal solo aporta su término $c_{-1}/(z-a)$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-diagrama-3))

Con dos ejemplos de la galería se ve cómo se usa y por qué el índice importa. Con $1/(z(z-1))$, que en $0<\lvert z\rvert<1$ vale $-1/z-1-z-\dots$ (cap. 9), el residuo en $0$ es $-1$, y el residuo en $1$ es $1$ (de $1/z\to1$ en $z-1$). Sobre $\lvert z\rvert=\tfrac12$ la integral vale $2\pi i\cdot(-1)=-2\pi i$; sobre $\lvert z\rvert=2$ encierra los dos polos y vale $2\pi i(-1+1)=0$, lo mismo que dice el segundo desarrollo de Laurent, $1/z^2+1/z^3+\dots$, que no tiene término en $1/z$. Con $e^{1/z}$, la integral sobre $\lvert z\rvert=1$ vale $2\pi i$ aunque la singularidad sea esencial: no hace falta ninguna fórmula, basta leer el coeficiente de $1/z$.

Mientras un polo se mueve sin cruzar la curva, la integral no cambia; en el momento en que entra, salta en $2\pi i$ por su residuo. Eso es lo que muestra el laboratorio.

> **Laboratorio interactivo: Mueve polos dentro y fuera del contorno y mira el resultado saltar en múltiplos de 2πi**
>
> Arrastra los polos (puntos blancos), el centro de la curva o su borde. La lectura compara la integral calculada con 2400 puntos y $2\pi i\sum\operatorname{Res}$ de los polos de adentro. Con la galería $1/(z(z-2))$, centro en $0$ y $\rho=1$ sale $-\pi i=-3{,}141593\,i$ (solo cuenta el polo en $0$); al agrandar $\rho$ hasta que entre el polo en $2$ salta a $0$. La gráfica de la derecha es una escalera: la suma de residuos encerrados en función del radio. Prueba la última opción, con dos residuos que se cancelan: con dentro los dos polos la integral vale $0$, y al sacar uno salta a $\pm2\pi i$.
>
> Arrastra los puntos blancos (los polos) o el centro del contorno (cruz negra); arrastra el borde del círculo para cambiar el radio, o usa los deslizadores. A la derecha, la suma de los residuos encerrados en función del radio: una escalera que salta al cruzar un polo.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-lab-2

> **En la práctica.** **Dónde se usa el teorema de los residuos.** La respuesta en frecuencia de un filtro o un circuito se obtiene de integrales como las del resto del capítulo, y en electrónica y control la **transformada inversa de Laplace** (*inverse Laplace transform*, que recupera la señal en el tiempo a partir de su transformada) se calcula sumando los residuos de la transformada ([cap. 13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html)). En probabilidad, la **función característica** (*characteristic function*, la transformada de Fourier de una distribución) de la distribución de Cauchy (*Cauchy distribution*), $e^{-\lvert t\rvert}$, es una integral de Fourier que se resuelve con residuos (sección «Integrales de Fourier y el lema de Jordan»). En física, las relaciones de Kramers-Kronig, que ligan la parte real e imaginaria de una respuesta, salen de Cauchy y de un contorno con muesca (sección «Contornos con muescas y con cortes de rama»). En SymPy, `residue` hace las cuentas de los polos; en una singularidad esencial como $e^{1/z}$ se rinde con `NotImplementedError`, y hay que leer el coeficiente en la serie.

## Integrales trigonométricas en [0, 2π]

El primer uso del teorema convierte una integral real en una compleja. Una integral sobre $[0,2\pi]$ de una función de $\cos\theta$ y $\operatorname{sen}\theta$ es una integral sobre la circunferencia unidad, parametrizada por $z=e^{i\theta}$.

**Proposición 10.6** (integrales trigonométricas). Sea $R(u,v)$ una función racional de dos variables sin polos para $u^2+v^2=1$. Con $z=e^{i\theta}$, $\cos\theta=\tfrac12(z+z^{-1})$, $\operatorname{sen}\theta=\tfrac1{2i}(z-z^{-1})$ y $d\theta=dz/(iz)$,

$$
\int_0^{2\pi}R(\cos\theta,\operatorname{sen}\theta)\,d\theta=\oint_{\lvert z\rvert=1}\tilde R(z)\,\frac{dz}{iz}=2\pi\sum_{\lvert a\rvert<1}\operatorname{Res}\!\left(\frac{\tilde R(z)}{z},a\right),\tag{10.3}
$$

con $\tilde R(z)=R\bigl(\tfrac12(z+z^{-1}),\tfrac1{2i}(z-z^{-1})\bigr)$, una función racional de $z$ sin polos sobre el círculo.

La proposición es el cambio de variable (la parametrización del círculo, cap. 6) seguido del teorema de los residuos con el círculo antihorario, donde $n=1$ adentro y $0$ afuera; los polos sobre el círculo son los que hacen que la integral real no exista.

**Ejemplo 10.7** (la integral de 1/(2 + cos θ)). Para $\int_0^{2\pi}\frac{d\theta}{2+\cos\theta}$, la sustitución da

$$
\oint_{\lvert z\rvert=1}\frac{1}{2+\frac12(z+z^{-1})}\frac{dz}{iz}=\oint_{\lvert z\rvert=1}\frac{2\,dz}{i\,(z^2+4z+1)} .
$$

Las raíces de $z^2+4z+1$ son $z_{1,2}=-2\pm\sqrt3$. Solo $z_1=-2+\sqrt3=-0{,}267949$ está dentro del círculo ($z_2=-3{,}732051$ es su inverso, $z_1z_2=1$). El residuo en $z_1$ es $\dfrac{2}{i(z_1-z_2)}=\dfrac{2}{2i\sqrt3}=\dfrac1{i\sqrt3}$, y la integral vale

$$
2\pi i\cdot\frac1{i\sqrt3}=\frac{2\pi}{\sqrt3}=3{,}627599 .
$$

Un cálculo directo con `scipy.integrate.quad` da $3{,}6275987285$.

El mismo argumento, con $a>\lvert b\rvert$, da $\int_0^{2\pi}\frac{d\theta}{a+b\cos\theta}=\frac{2\pi}{\sqrt{a^2-b^2}}$: el polo de adentro es $(-a+\sqrt{a^2-b^2})/b$ y el de afuera su inverso, porque el producto de las raíces de $bz^2+2az+b$ es $1$. Si $a\le\lvert b\rvert$, los dos polos caen sobre el círculo y no hay integral.

*Diagrama: **Una integral trigonométrica sobre el círculo unidad.** Coloreado de dominio de la función que queda tras la sustitución, con los dos polos (los colores giran en sentido horario), el círculo unidad y el único polo de adentro, $z_1=-2+\sqrt3$. A la derecha, la cuenta completa hasta $2\pi/\sqrt3$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-diagrama-4))

> **Laboratorio interactivo: Convierte ∫₀^2π dθ/(2 + cos θ) con z = e^(iθ) y mira el círculo unitario y el polo que queda dentro**
>
> La integral general es $\int_0^{2\pi}d\theta/(a+b\cos\theta)$ y el caso del título es $a=2$, $b=1$. Mueve $a$ y $b$ y mira dónde caen los dos polos: uno siempre dentro, otro fuera, mientras $a>b$. Con $a=2$, $b=1$ el polo de adentro es $-0{,}267949$ y el área bajo la curva (derecha) es $2\pi/\sqrt3=3{,}627599$. Sube $b$ hasta $a$ y mira cómo los polos llegan al círculo y la integral deja de existir. El punto $z=e^{i\theta}$ recorre el círculo con el deslizador de $\theta$ y su posición en la curva se marca en la gráfica de la derecha.
>
> La integral de la derecha, ∫₀^2π dθ/(a + b cos θ), se convierte con z = e^(iθ) en una integral sobre el círculo unitario de la izquierda. Solo el polo de adentro cuenta. Con a = 2 y b = 1 el polo de adentro está en −2 + √3 y el área vale 2π/√3. Mueve b hasta que alcance a: los dos polos llegan al círculo.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-lab-3

## Integrales impropias racionales: el semicírculo grande

Una integral sobre toda la recta real se cierra con un arco grande en el semiplano superior. Todo depende de que el arco se apague.

**Teorema 10.8** (integrales racionales). Sean $P$, $Q$ polinomios con $\operatorname{gr}Q\ge\operatorname{gr}P+2$ y $Q$ sin raíces reales. Entonces $\int_{-\infty}^{\infty}\frac{P(x)}{Q(x)}dx$ converge y

$$
\int_{-\infty}^{\infty}\frac{P(x)}{Q(x)}\,dx=2\pi i\sum_{\operatorname{Im}a>0}\operatorname{Res}\!\left(\frac PQ,a\right).\tag{10.4}
$$

**Demostración · [Teorema 10.8](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-racional).** Sea $f=P/Q$ y $q=\operatorname{gr}Q$, $p=\operatorname{gr}P\le q-2$. Para $\lvert z\rvert=R$ grande, $\lvert P(z)\rvert\le AR^p$ y, como $Q(z)=c\,z^q(1+O(1/z))$, $\lvert Q(z)\rvert\ge\tfrac12\lvert c\rvert R^q$; entonces $\lvert f(z)\rvert\le K/R^2$ con $K$ constante. En particular $\lvert f(x)\rvert\le K/x^2$ para $\lvert x\rvert$ grande y la integral converge absolutamente.

Sea $C_R$ el arco $Re^{it}$, $0\le t\le\pi$, y $\gamma_R$ el segmento $[-R,R]$ seguido de $C_R$: es antihorario y para $R$ mayor que el módulo de todos los polos encierra exactamente los polos del semiplano superior ($n=1$ en ellos). Por el teorema de los residuos, $\int_{-R}^Rf\,dx+\int_{C_R}f\,dz=2\pi i\sum\operatorname{Res}$. La estimación ML (cap. 6) da $\bigl\lvert\int_{C_R}f\,dz\bigr\rvert\le\pi R\cdot K/R^2=\pi K/R\to0$. Al hacer $R\to\infty$ queda [(10.4)](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#eq:vc10-racional). $\blacksquare$

∎

Con $f=1/(1+z^2)$, la única singularidad del semiplano superior es $i$, con residuo $1/(2i)$: $\int_{\mathbb R}\frac{dx}{1+x^2}=2\pi i\cdot\frac1{2i}=\pi$. Con $f=1/(1+z^4)$, los polos de arriba son $e^{i\pi/4}$ y $e^{3i\pi/4}$, y el residuo en una raíz $a$ de $z^4=-1$ es $\frac1{4a^3}=-\frac a4$ (porque $a^4=-1$ da $1/a^3=-a$). La suma es $-\frac14(e^{i\pi/4}+e^{3i\pi/4})=-\frac14\,i\sqrt2$, y

$$
\int_{-\infty}^{\infty}\frac{dx}{1+x^4}=2\pi i\cdot\Bigl(-\frac{i\sqrt2}{4}\Bigr)=\frac{\pi}{\sqrt2}=2{,}221441 .
$$

*Diagrama: **El semicírculo de radio $R$ para $1/(1+z^2)$.** El contorno con $R=2$ encierra $i$ y no $-i$. A la derecha, la integral sobre el segmento y sobre el arco para $R=2,5,10,50$: segmento más arco vale siempre $\pi$ (para $R>1$), y la cota ML $\pi R/(R^2-1)$ acompaña al arco hasta $0$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-diagrama-5))

El arco de $1/(1+z^2)$ vale $\pi-2\arctan R$: para $R=2$, $0{,}927295$, con cota ML $2{,}094395$; para $R=50$, $0{,}039995$. La hipótesis del grado es necesaria: con $f=z/(1+z^2)$, $\lvert f\rvert\sim1/R$ y la cota ML da $\pi R\cdot\tfrac1R=\pi$; el arco no se apaga (tiende a $\pi i$), y la integral sobre la recta no converge, solo existe su valor principal.

> **Laboratorio interactivo: Agranda el semicírculo y mira la integral sobre el arco desaparecer mientras la del segmento se acerca a la real**
>
> Elige $f$ y mueve $R$ (o arrastra horizontalmente sobre el dibujo). El segmento (verde) tiende al valor real; el arco (naranja) tiende a $0$, acompañado por su cota ML. Con $1/(1+z^2)$: segmento $2{,}214297$; $2{,}746802$; $2{,}942255$; $3{,}101598$ para $R=2,5,10,50$. Con $R<1$ no hay polos dentro y la suma es $0$. Elige la última función, $z/(1+z^2)$: el arco no se apaga y la integral en toda la recta no converge.
>
> Contorno: el segmento [−R, R] más el arco de radio R, antihorario. Arrastra horizontalmente sobre el dibujo de la izquierda (de izquierda a derecha, R crece) o usa el deslizador. A la derecha, en escala logarítmica de R: la integral del segmento (verde) tiende al valor buscado, la del arco (naranja) a 0, y la cota ML (gris) las acompaña. Con R = 2, 5, 10, 50 y f = 1/(1 + z²) el segmento vale 2,214297; 2,746802; 2,942255; 3,101598.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-lab-4

### Práctica (en la terminal): Calcula los residuos de 1/(1 + x⁴) con SymPy y compara la integral con scipy.integrate.quad

Vas a calcular $\int_{\mathbb R}dx/(1+x^4)$ con residuos exactos, a comprobarla con integración numérica y a ver el semicírculo apagarse. Trabaja en la carpeta `compleja` del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), con el entorno activado:

```
# Windows
cd $HOME\compleja
.venv\Scripts\activate

# macOS y Linux
cd ~/compleja
source .venv/bin/activate
```

1. Guarda este programa como `residuos.py` y ejecútalo con `python residuos.py`.

```
"""Residuos con SymPy y comprobación numérica de integrales reales.

Uso: python residuos.py
"""
import numpy as np
import sympy as sp
from scipy.integrate import quad
import matplotlib.pyplot as plt

z = sp.symbols("z")

# 1. ∫ dx/(1 + x^4) en toda la recta: semicírculo grande, polos con Im z > 0
f = 1 / (1 + z**4)
polos = sp.solve(sp.Eq(1 + z**4, 0), z)
arriba = [p for p in polos if sp.im(p) > 0]
print("Polos de 1/(1 + z^4):", [sp.nsimplify(p) for p in polos])
print("Los del semiplano superior:", arriba)
residuos = [sp.simplify(sp.residue(f, z, p)) for p in arriba]
for p, r in zip(arriba, residuos):
    print(f"  Res en {p}:  {r}   (1/(4 z^3) = {sp.simplify(1 / (4 * p**3))})")
total = sp.simplify(2 * sp.pi * sp.I * sum(residuos))
print("2 pi i * suma de residuos =", total, "=", sp.N(total, 12))
valor, error = quad(lambda x: 1 / (1 + x**4), -np.inf, np.inf)
print(f"scipy.integrate.quad  = {valor:.12f}   (error estimado {error:.1e})")
print(f"pi / sqrt(2)          = {np.pi / np.sqrt(2):.12f}")

# 2. ∫ cos x/(1 + x^2) dx = Re ∫ e^{ix}/(1 + x^2) dx: el factor e^{iz} se controla con Jordan
g = sp.exp(sp.I * z) / (1 + z**2)
rg = sp.simplify(sp.residue(g, z, sp.I))
print("\nRes de e^{iz}/(1 + z^2) en i:", rg, "->", sp.simplify(2 * sp.pi * sp.I * rg))
coseno, _ = quad(lambda x: 1 / (1 + x**2), 0, np.inf, weight="cos", wvar=1)
print(f"quad con weight='cos' (de 0 a inf, por 2) = {2 * coseno:.12f}   pi/e = {np.pi / np.e:.12f}")

# 3. El semicírculo: segmento + arco = 2 pi i Res, y el arco se apaga
print("\n   R     segmento      arco (|.|)    cota ML      segmento + arco")
for R in (2, 5, 10, 50):
    segmento, _ = quad(lambda x: 1 / (1 + x**4), -R, R)
    t = np.linspace(0, np.pi, 20001)
    w = R * np.exp(1j * t)
    arco = np.trapezoid(1 / (1 + w**4) * 1j * w, t)
    print(f"{R:4d}   {segmento:.6f}   {abs(arco):.6f}   {np.pi * R / (R**4 - 1):.6f}   {abs(segmento + arco):.6f}")

fig, ax = plt.subplots(figsize=(5, 4))
t = np.linspace(0, np.pi, 200)
ax.plot(2 * np.cos(t), 2 * np.sin(t), color="C0")
ax.plot([-2, 2], [0, 0], color="C0")
for p in polos:
    c = complex(p)
    ax.plot(c.real, c.imag, "x", color="C1" if c.imag > 0 else "0.5", markersize=10, mew=2)
ax.set_aspect("equal")
ax.set_xlabel("Re z")
ax.set_ylabel("Im z")
ax.set_title("1/(1 + z^4): cuatro polos, dos dentro del semicírculo")
plt.savefig("residuos.png")
plt.show()
```

2. Después cambia `4` por `6` en los polinomios `1 + z**4`, `1 + x**4`, `1 + w**4` y en la cota `R**4` (la comparación con $1/(4z^3)$ y con $\pi/\sqrt2$ deja de aplicar: ahora el residuo es $1/(6z^5)$ y el valor es $2\pi/3=2{,}094395$). Con el `4` original, en esta máquina, la salida fue:

```
Polos de 1/(1 + z^4): [-sqrt(2)/2 - sqrt(2)*I/2, -sqrt(2)/2 + sqrt(2)*I/2, sqrt(2)/2 - sqrt(2)*I/2, sqrt(2)/2 + sqrt(2)*I/2]
Los del semiplano superior: [-sqrt(2)/2 + sqrt(2)*I/2, sqrt(2)/2 + sqrt(2)*I/2]
  Res en -sqrt(2)/2 + sqrt(2)*I/2:  sqrt(2)*(1 - I)/8   (1/(4 z^3) = sqrt(2)*(1 - I)/8)
  Res en sqrt(2)/2 + sqrt(2)*I/2:  sqrt(2)*(-1 - I)/8   (1/(4 z^3) = sqrt(2)/(2*(1 + I)**3))
2 pi i * suma de residuos = sqrt(2)*pi/2 = 2.22144146908
scipy.integrate.quad  = 2.221441469079   (error estimado 4.5e-09)
pi / sqrt(2)          = 2.221441469079

Res de e^{iz}/(1 + z^2) en i: -I*exp(-1)/2 -> pi*exp(-1)
quad con weight='cos' (de 0 a inf, por 2) = 1.155727349784   pi/e = 1.155727349791

   R     segmento      arco (|.|)    cota ML      segmento + arco
   2   2.140255   0.081186   0.418879   2.221441
   5   2.216112   0.005330   0.025173   2.221441
  10   2.220775   0.000667   0.003142   2.221441
  50   2.221436   0.000005   0.000025   2.221441
```

**Qué observar:** el valor exacto de los residuos, $2\pi i\sum\operatorname{Res}=\sqrt2\,\pi/2=\pi/\sqrt2=2{,}221441$, coincide con el de `scipy.integrate.quad` en los 12 dígitos impresos. Cada residuo es $1/(4z^3)$, como en la teoría. La última tabla muestra el teorema por dentro: segmento más arco vale siempre $2{,}221441$ y el arco, acotado por $\pi R/(R^4-1)$, se apaga muy rápido, mucho más que con $1/(1+x^2)$ porque el denominador sube cuatro grados. La parte 2 es el valor $\pi/e$ de la sección «Integrales de Fourier y el lema de Jordan».

## Integrales de Fourier y el lema de Jordan

Una integral como $\int_{\mathbb R}f(x)e^{iax}dx$ (la **transformada de Fourier**, *Fourier transform*, de $f$) tiene un problema con el semicírculo: si $f$ decae solo como $1/x$, la estimación ML no basta (da $\pi$). La salvación es que $\lvert e^{iaz}\rvert=e^{-a\operatorname{Im}z}$ es pequeño arriba cuando $a>0$, y el lema de Jordan lo cuantifica.

**Lema 10.9** (lema de Jordan). Sea $a>0$ y $f$ continua en $\{\lvert z\rvert\ge R_0,\ \operatorname{Im}z\ge0\}$. Sea $M(R)=\max_{z\in C_R}\lvert f(z)\rvert$ sobre el arco $C_R:\ z=Re^{it}$, $0\le t\le\pi$. Entonces

$$
\Bigl\lvert\int_{C_R}f(z)\,e^{iaz}\,dz\Bigr\rvert\le\frac{\pi}{a}\,M(R),\tag{10.5}
$$

y si $M(R)\to0$ cuando $R\to\infty$, la integral tiende a $0$.

**Demostración · [Lema 10.9](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-jordan).** Con $z=Re^{it}$, $dz=iRe^{it}dt$ y $\lvert e^{iaz}\rvert=e^{-aR\operatorname{sen}t}$, por lo que $\bigl\lvert\int_{C_R}fe^{iaz}dz\bigr\rvert\le M(R)\,R\int_0^\pi e^{-aR\operatorname{sen}t}\,dt=2M(R)\,R\int_0^{\pi/2}e^{-aR\operatorname{sen}t}\,dt$ (el seno es simétrico respecto de $\pi/2$). En $[0,\pi/2]$ el seno es cóncavo y queda por encima de su cuerda: $\operatorname{sen}t\ge2t/\pi$. Entonces

$$
\int_0^{\pi/2}e^{-aR\operatorname{sen}t}\,dt\le\int_0^{\pi/2}e^{-2aRt/\pi}dt=\frac{\pi}{2aR}\bigl(1-e^{-aR}\bigr)\le\frac\pi{2aR},
$$

y el producto da $\le2M(R)R\cdot\frac\pi{2aR}=\frac\pi aM(R)$. $\blacksquare$

∎

Para $a<0$ el mismo argumento vale en el semiplano inferior, con el contorno cerrado hacia abajo (horario, con un signo menos). La cota ya no depende del grado: basta que $f$ tienda a $0$ en el arco, aunque lo haga muy despacio.

*Diagrama: **El lema de Jordan.** A la izquierda, $\operatorname{sen}\theta\ge2\theta/\pi$ en $[0,\pi/2]$. A la derecha, con $aR=10$, el integrando $e^{-aR\operatorname{sen}\theta}$ de $0$ a $\pi$ (área $0{,}202253$) y la cota con la cuerda (área $0{,}314145\le\pi/10$). Abajo, la cadena de desigualdades.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-diagrama-6))

**Teorema 10.10** (integrales de Fourier racionales). Sea $f=P/Q$ con $\operatorname{gr}Q\ge\operatorname{gr}P+1$ y $Q$ sin raíces reales, y $a>0$. Entonces

$$
\int_{-\infty}^{\infty}f(x)\,e^{iax}\,dx=2\pi i\sum_{\operatorname{Im}w>0}\operatorname{Res}\bigl(f(z)e^{iaz},w\bigr).\tag{10.6}
$$

Si $f$ es real en el eje real, $\int f\cos(ax)\,dx$ y $\int f\operatorname{sen}(ax)\,dx$ son la parte real y la imaginaria de este número.

**Demostración · [Teorema 10.10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-fourier).** Es la demostración del teorema racional con el lema de Jordan en lugar de la estimación ML: $M(R)\le K/R\to0$, así que el arco desaparece. La integral converge (condicionalmente si $\operatorname{gr}Q=\operatorname{gr}P+1$) como límite de las integrales sobre $[-R,R]$ por [(10.5)](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#eq:vc10-jordan). $\blacksquare$

∎

Con $f=1/(1+z^2)$ y $a=1$, la función $e^{iz}/(1+z^2)$ tiene residuo $e^{-1}/(2i)$ en $i$ y

$$
\int_{-\infty}^{\infty}\frac{\cos x}{1+x^2}\,dx=\operatorname{Re}\,2\pi i\cdot\frac{e^{-1}}{2i}=\frac\pi e=1{,}155727,
$$

y la parte imaginaria $\int\frac{\operatorname{sen}x}{1+x^2}dx$ es $0$ (integrando impar). En general, $\int_{\mathbb R}\frac{\cos ax}{x^2+b^2}dx=\frac\pi be^{-ab}$ para $a,b>0$. Dividida por $\pi$, la función $1/(1+x^2)$ es la densidad de la distribución de Cauchy, y esta integral dice que su función característica es $e^{-\lvert t\rvert}$.

## Contornos con muescas y con cortes de rama

Hay integrales donde un polo cae justo sobre el eje, y otras donde el integrando no es univaluado. Las dos se resuelven cambiando la forma del contorno: en la primera se esquiva el polo con una **muesca** (*indentation*), un semicírculo pequeño; en la segunda se rodea el corte.

**Lema 10.11** (el semicírculo pequeño). Sea $f$ con un polo simple en $a$, y $c_\varepsilon$ el arco de la circunferencia $\lvert z-a\rvert=\varepsilon$ de ángulo $\alpha$ recorrido en sentido antihorario. Entonces $\displaystyle\lim_{\varepsilon\to0}\int_{c_\varepsilon}f(z)\,dz=i\alpha\operatorname{Res}(f,a)$.

**Demostración · [Lema 10.11](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-muesca).** Cerca de $a$, $f(z)=\dfrac{c}{z-a}+h(z)$ con $c=\operatorname{Res}(f,a)$ y $h$ holomorfa, luego acotada por una constante $K$ en un disco alrededor de $a$. Con $z=a+\varepsilon e^{it}$, $\int_{c_\varepsilon}\frac{c\,dz}{z-a}=c\int_{t_0}^{t_0+\alpha}i\,dt=i\alpha c$, y por la estimación ML $\bigl\lvert\int_{c_\varepsilon}h\,dz\bigr\rvert\le K\cdot\alpha\varepsilon\to0$. $\blacksquare$

∎

Un semicírculo recorrido en sentido horario ($\alpha=-\pi$) aporta $-i\pi\operatorname{Res}$: la mitad de lo que aportaría una vuelta, y con el signo cambiado.

**Teorema 10.12** (integral de Dirichlet). $\displaystyle\int_0^\infty\frac{\operatorname{sen}x}{x}\,dx=\frac\pi2$.

**Demostración · [Teorema 10.12](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-dirichlet).** La función $f(z)=e^{iz}/z$ tiene un polo simple en $0$ con residuo $1$. Sea $\gamma$ el contorno formado por el segmento $[-R,-\varepsilon]$, el semicírculo pequeño $c_\varepsilon$ de $-\varepsilon$ a $\varepsilon$ (horario, por arriba del polo), el segmento $[\varepsilon,R]$ y el arco grande $C_R$ (antihorario). Como $f$ es holomorfa dentro de $\gamma$, $\oint_\gamma f\,dz=0$. Los segmentos suman $\int_\varepsilon^R\frac{e^{ix}-e^{-ix}}{x}dx=2i\int_\varepsilon^R\frac{\operatorname{sen}x}{x}dx$ (en $[-R,-\varepsilon]$ se cambia $x\to-x$). Por el lema anterior, $\int_{c_\varepsilon}f\,dz\to-i\pi$. Por el lema de Jordan con $f(z)=1/z$ y $M(R)=1/R$, $\int_{C_R}\to0$. Entonces $0=2i\int_0^\infty\frac{\operatorname{sen}x}{x}dx-i\pi$, de donde la integral vale $\pi/2$. $\blacksquare$

∎

*Diagrama: **El contorno con muesca.** El semicírculo grande $C_R$ y el pequeño $c_\varepsilon$ alrededor del polo en $0$, con los dos tramos del eje real. Cada pieza se calcula aparte: total $0$; $C_R\to0$ (Jordan); $c_\varepsilon\to-\pi i$; los tramos $\to2i\int_0^\infty\operatorname{sen}x/x\,dx$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-diagrama-7))

La integral $\int_{\mathbb R}\frac{e^{ix}}{x}dx$ no existe como integral impropia, pero sí su **valor principal de Cauchy** (*Cauchy principal value*): el límite de $\int_{\lvert x\rvert>\varepsilon}$ cuando $\varepsilon\to0$, que vale $i\pi$ por lo anterior. Es la forma en que aparece siempre un polo sobre el eje: cada muesca aporta $\mp i\pi\operatorname{Res}$, y lo que queda en el eje es un valor principal.

Cuando el integrando tiene una potencia no entera, hay que elegir una rama y el corte estorba. Se pone el corte justo donde se integra y se rodea con un **contorno de ojo de cerradura** (*keyhole contour*). Para $z^{a-1}$ con $0<a<1$ se usa $\arg z\in(0,2\pi)$, con el corte en $[0,\infty)$, que no es la rama principal del [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html) (esa corta en el semieje negativo, y aquí estorbaría porque el polo $-1$ cae en él).

**Teorema 10.13** (potencias y el ojo de cerradura). Para $0<a<1$,

$$
\int_0^\infty\frac{x^{a-1}}{1+x}\,dx=\frac{\pi}{\operatorname{sen}(\pi a)} .\tag{10.7}
$$

**Demostración · [Teorema 10.13](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-cerradura).** En $\mathbb C\setminus[0,\infty)$ sea $z^{a-1}=\exp\bigl((a-1)(\ln\lvert z\rvert+i\arg z)\bigr)$ con $\arg z\in(0,2\pi)$; $f(z)=z^{a-1}/(1+z)$ es holomorfa allí salvo en el polo simple $z=-1=e^{i\pi}$, con residuo $e^{i\pi(a-1)}=-e^{i\pi a}$. El contorno es: el borde de arriba del corte de $\varepsilon$ a $R$, donde $z=x$ y $f=x^{a-1}/(1+x)$; el círculo $\lvert z\rvert=R$ antihorario; el borde de abajo de $R$ a $\varepsilon$, donde $z=xe^{2\pi i}$ y $z^{a-1}=x^{a-1}e^{2\pi ia}$; y el círculo $\lvert z\rvert=\varepsilon$ en sentido horario. (Se aplica el teorema con el corte desplazado una distancia $\delta$ y se hace $\delta\to0$; $f$ tiene límites continuos por los dos lados.) Como $\lvert z^{a-1}\rvert=\lvert z\rvert^{a-1}$, en el círculo grande, $\lvert f\rvert\le R^{a-1}/(R-1)$ y la integral es a lo más $2\pi R^{a}/(R-1)\to0$ (pues $a<1$); en el pequeño, $\lvert f\rvert\le\varepsilon^{a-1}/(1-\varepsilon)$ y la integral es a lo más $2\pi\varepsilon^{a}/(1-\varepsilon)\to0$ (pues $a>0$). Quedan los bordes: $I-e^{2\pi ia}I=2\pi i\,(-e^{i\pi a})$, con $I=\int_0^\infty\frac{x^{a-1}}{1+x}dx$. Entonces $I=\dfrac{-2\pi i\,e^{i\pi a}}{1-e^{2\pi ia}}=\dfrac{-2\pi i}{e^{-i\pi a}-e^{i\pi a}}=\dfrac{-2\pi i}{-2i\operatorname{sen}\pi a}=\dfrac\pi{\operatorname{sen}\pi a}$. $\blacksquare$

∎

*Diagrama: **El ojo de cerradura.** El corte en el semieje real positivo, rodeado por el borde de arriba (argumento $0$), el círculo grande, el borde de abajo (argumento $2\pi$, que multiplica por $e^{2\pi ia}$) y el círculo pequeño. Adentro queda el polo en $-1$. Con $a=\tfrac12$ la integral vale $\pi=3{,}141593$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-diagrama-8))

Con $a=\tfrac12$ resulta $\int_0^\infty\frac{dx}{\sqrt x(1+x)}=\pi$. Esta integral es la pieza que usa el [cap. 13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-reflexion): es la función beta $B(a,1-a)=\Gamma(a)\Gamma(1-a)$, y de ella sale la fórmula de reflexión de la gamma, que allí se demuestra.

*Diagrama: **Qué contorno para cada integral.** Un diagrama de flujo: se baja por preguntas (¿es una suma sobre los enteros?, ¿una integral de $0$ a $2\pi$?, ¿una potencia $x^{a-1}$?, ¿toda la recta?, ¿lleva $e^{iax}$?) y cada respuesta afirmativa da el contorno: el cuadrado de la sección siguiente, el círculo unidad, el ojo de cerradura, el semicírculo grande con estimación ML o con Jordan. Al final, si hay polos simples sobre el eje, se agregan muescas.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-diagrama-9))

## Sumar series con residuos: Σ 1/n² = π²/6

Los residuos también suman series: si una función tiene residuos $f(n)$ en los enteros, la integral sobre un contorno enorme, que se apaga, obliga a que la suma de todos los residuos sea cero. La función que hace ese papel es $\pi\cot(\pi z)$. El resultado más famoso es el **problema de Basilea** (*Basel problem*): sumar los inversos de los cuadrados de los enteros positivos.

**Lema 10.14** (π cot(πz) en los cuadrados). La función $\pi\cot(\pi z)=\pi\cos(\pi z)/\operatorname{sen}(\pi z)$ tiene polos simples en los enteros, con residuo $1$ en cada uno. Sea $C_N$ el borde del cuadrado de vértices $(\pm(N+\tfrac12))(1\pm i)$. Entonces $\lvert\pi\cot(\pi z)\rvert\le\pi\coth(\pi/2)<4$ sobre $C_N$, para todo $N\ge0$.

**Demostración · [Lema 10.14](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-cot).** Los ceros de $\operatorname{sen}(\pi z)$ son los enteros, simples, con derivada $\pi\cos(\pi n)\ne0$, y el numerador $\pi\cos(\pi n)$ da residuo $\pi\cos(\pi n)/(\pi\cos(\pi n))=1$ (fórmula $p/q'$). En los lados verticales, $z=\pm(N+\tfrac12)+iy$, $\cot(\pi z)=-\tan(i\pi y)=-i\tanh(\pi y)$, de módulo $\le1$. En los horizontales, $z=x\pm i(N+\tfrac12)$, $\lvert\cot(x+iy)\rvert^2=\frac{\cos^2x+\operatorname{senh}^2y}{\operatorname{sen}^2x+\operatorname{senh}^2y}\le\frac{1+\operatorname{senh}^2y}{\operatorname{senh}^2y}=\coth^2y$, y $\coth y\le\coth(\pi/2)=1{,}0903$ para $\lvert y\rvert\ge\pi/2$ (aquí $\lvert y\rvert=\pi(N+\tfrac12)\ge\pi/2$). $\blacksquare$

∎

**Teorema 10.15** (el problema de Basilea). $\displaystyle\sum_{n=1}^\infty\frac1{n^2}=\frac{\pi^2}6$.

**Demostración · [Teorema 10.15](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-basilea).** Sea $g(z)=\pi\cot(\pi z)/z^2$. En $n\ne0$, el residuo de $g$ es $1/n^2$ (polo simple de $\pi\cot\pi z$ con residuo $1$ por $1/z^2$ holomorfa allí). En $0$, $\pi z\cot\pi z=1-\frac{(\pi z)^2}3-\dots$ es holomorfa y par, así que $g(z)=\frac1{z^3}\bigl(1-\frac{\pi^2z^2}3-\dots\bigr)$ y el residuo, el coeficiente de $1/z$, es $-\pi^2/3$. El cuadrado $C_N$ encierra los enteros de $-N$ a $N$; por el teorema de los residuos,

$$
\frac1{2\pi i}\oint_{C_N}g\,dz=-\frac{\pi^2}3+2\sum_{n=1}^N\frac1{n^2}.\tag{10.8}
$$

En $C_N$, $\lvert z\rvert\ge N+\tfrac12$ y la longitud del cuadrado es $8(N+\tfrac12)$, así que por el lema y la estimación ML $\bigl\lvert\oint_{C_N}g\,dz\bigr\rvert\le4\cdot\frac{8(N+1/2)}{(N+1/2)^2}=\frac{32}{N+1/2}\to0$. Por tanto $2\sum_{n\ge1}1/n^2=\pi^2/3$. $\blacksquare$

∎

Las sumas parciales son $1$, $1{,}25$, $1{,}463611$, $1{,}549768$ y $1{,}634984$ para $N=1,2,5,10,100$; el límite es $\pi^2/6=1{,}644934$, y el error $\pi^2/6-S_N$ es menos la mitad de $\frac1{2\pi i}\oint_{C_N}g\,dz$ (por [(10.8)](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#eq:vc10-basilea)), que baja como $1/N$.

*Diagrama: **El cuadrado de $\pi\cot(\pi z)/z^2$.** Coloreado de dominio con los polos en los enteros (y uno triple en $0$), el cuadrado $C_2$ y las sumas parciales $S_N$ que suben hacia $\pi^2/6$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-diagrama-10))

> **Laboratorio interactivo: Agranda el contorno cuadrado de π cot(πz)/z² y mira los residuos en los enteros sumarse hasta π²/6**
>
> Mueve $N$ de $1$ a $100$: el cuadrado $C_N$ encierra los polos de $-N$ a $N$. La lectura da el valor numérico de $\frac1{2\pi i}\oint_{C_N}g\,dz$, la suma de los residuos $-\pi^2/3+2S_N$ (coinciden), y $S_N$. Con $N=1$ la integral vale $-1{,}289868$; con $N=10$, $-0{,}190333$; con $N=100$, $-0{,}019900$: se apaga, y con ella el error de $S_N$ respecto de $\pi^2/6$.
>
> El cuadrado C_N pasa a medio camino entre enteros, así que nunca toca un polo. La integral dividida entre 2πi es la suma de los residuos encerrados: −π²/3 (el residuo en 0) más 2·(1 + 1/4 + … + 1/N²). Cuando N crece, la integral se apaga y la suma de los residuos tiene que valer 0.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#10-lab-5

El método sirve para toda $f$ racional con $\operatorname{gr}Q\ge\operatorname{gr}P+2$ y sin polos enteros: $\sum_{n\in\mathbb Z}f(n)=-\sum_{a}\operatorname{Res}(\pi\cot(\pi z)f(z),a)$, sumando sobre los polos de $f$. Con $\pi\cot(\pi z)/z^4$ sale $\sum1/n^4=\pi^4/90$ (ejercicio 8), y con $\pi\cot(\pi z)/(z^2+1)$, $\sum_{n\in\mathbb Z}\frac1{n^2+1}=\pi\coth\pi$.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Calcula $\oint_{\lvert z\rvert=1}\dfrac{z^2+1}{z(z-2)}\,dz$ y $\oint_{\lvert z\rvert=3}\dfrac{z^2+1}{z(z-2)}\,dz$.

**Pista.** Los residuos de $(z^2+1)/(z(z-2))$ son $-\tfrac12$ en $0$ y $\tfrac52$ en $2$ (fracciones simples del cap. 2). ¿Qué polos quedan dentro de cada círculo?

**Solución.** En $\lvert z\rvert=1$ solo está $0$: $2\pi i\cdot(-\tfrac12)=-\pi i$. En $\lvert z\rvert=3$ están los dos: $2\pi i(-\tfrac12+\tfrac52)=4\pi i$.

**Ejercicio 10.2** ★☆☆. Halla $\operatorname{Res}(1/\operatorname{sen}z,\,0)$ y $\operatorname{Res}\bigl(1/(z^2(z-1)),\,0\bigr)$ y $\operatorname{Res}\bigl(1/(z^2(z-1)),\,1\bigr)$.

**Pista.** Para el primero, $p/q'$ con $q=\operatorname{sen}z$. Para el segundo, $m=2$ y $g=1/(z-1)$.

**Solución.** $q'(0)=\cos0=1$, residuo $1$. Con $g=1/(z-1)$, $g'=-1/(z-1)^2$ y $g'(0)=-1$: residuo $-1$ en $0$. En $1$, polo simple: $\lim(z-1)f=1/z^2\big|_1=1$. La suma de los residuos, $0$, es coherente con $f\sim1/z^3$ en el infinito.

**Ejercicio 10.3** ★★☆. Calcula $\displaystyle\int_0^{2\pi}\frac{d\theta}{5+4\cos\theta}$ con residuos.

**Pista.** Es el caso $a=5$, $b=4$: el denominador de $z$ es $4z^2+10z+4$.

**Solución.** $4z^2+10z+4=0$ tiene raíces $-\tfrac12$ y $-2$; solo $-\tfrac12$ está dentro. El integrando es $\frac{2}{i(4z^2+10z+4)}$, con residuo $\frac2{i\cdot4(z_1-z_2)}=\frac{2}{i\cdot4\cdot\frac32}=\frac1{3i}$ en $z_1=-\tfrac12$. La integral vale $2\pi i\cdot\frac1{3i}=\frac{2\pi}3=\frac{2\pi}{\sqrt{25-16}}$ ($2{,}094395$).

**Ejercicio 10.4** ★★☆. Calcula $\displaystyle\int_{-\infty}^{\infty}\frac{dx}{(x^2+1)(x^2+4)}$ con residuos y compara con fracciones simples.

**Pista.** Los polos de arriba son $i$ y $2i$. Los residuos son $\frac1{2i\cdot3}$ y $\frac1{4i\cdot(-3)}$.

**Solución.** En $i$: $\frac1{2i(4-1)}=\frac1{6i}$. En $2i$: $\frac1{(1-4)\cdot4i}=-\frac1{12i}$. Suma: $\frac1{12i}$, y la integral vale $2\pi i\cdot\frac1{12i}=\frac\pi6=0{,}523599$. Con fracciones simples, $\frac13\bigl(\frac1{x^2+1}-\frac1{x^2+4}\bigr)$ da $\frac13(\pi-\frac\pi2)=\frac\pi6$.

**Ejercicio 10.5** ★★☆. Demuestra que $\displaystyle\int_{-\infty}^{\infty}\frac{\cos ax}{x^2+b^2}\,dx=\frac\pi be^{-ab}$ para $a,b>0$.

**Pista.** Toma $f(z)=e^{iaz}/(z^2+b^2)$: el único polo de arriba es $ib$. Verifica que se cumple la hipótesis del lema de Jordan.

**Solución.** $\operatorname{Res}(f,ib)=\frac{e^{-ab}}{2ib}$. Con $M(R)\le1/(R^2-b^2)\to0$ el lema de Jordan hace desaparecer el arco, y $\int_{\mathbb R}\frac{e^{iax}}{x^2+b^2}dx=2\pi i\frac{e^{-ab}}{2ib}=\frac\pi be^{-ab}$. Es real, así que su parte real es la del enunciado. (Con $a=b=1$: $\pi/e$.)

**Ejercicio 10.6** ★★☆. Demuestra que $\displaystyle\int_0^\infty\frac{dx}{1+x^3}=\frac{2\pi}{3\sqrt3}$ usando [(10.7)](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#eq:vc10-cerradura).

**Pista.** Cambia de variable $u=x^3$ y elige el $a$ que corresponde.

**Solución.** Con $u=x^3$, $x=u^{1/3}$ y $dx=\tfrac13u^{-2/3}du$: la integral es $\tfrac13\int_0^\infty\frac{u^{-2/3}}{1+u}du$, que es $\tfrac13\cdot\frac{\pi}{\operatorname{sen}(\pi/3)}$ con $a-1=-\tfrac23$, es decir $a=\tfrac13$. Como $\operatorname{sen}(\pi/3)=\tfrac{\sqrt3}2$, vale $\frac{2\pi}{3\sqrt3}=1{,}209200$.

**Ejercicio 10.7** ★★★. Demuestra que $\displaystyle\int_0^\infty\frac{\operatorname{sen}^2x}{x^2}\,dx=\frac\pi2$ con una muesca y la función $(1-e^{2iz})/z^2$.

**Pista.** En $0$, $(1-e^{2iz})/z^2=-2i/z+2+\dots$: polo simple con residuo $-2i$. El arco grande no necesita Jordan, porque $\lvert1-e^{2iz}\rvert\le2$ arriba.

**Solución.** Como en la integral de Dirichlet: $0=\int_{\lvert x\rvert>\varepsilon}\frac{1-e^{2ix}}{x^2}dx+\int_{c_\varepsilon}+\int_{C_R}$. El arco grande es a lo más $\pi R\cdot2/R^2\to0$; el pequeño (horario) tiende a $-i\pi\cdot(-2i)=-2\pi$. La parte real de la primera es $\int_{\mathbb R}\frac{1-\cos2x}{x^2}dx=2\int_{\mathbb R}\frac{\operatorname{sen}^2x}{x^2}dx$ (la imaginaria, $-\operatorname{sen}2x/x^2$, es impar y se cancela). Entonces $2\int_{\mathbb R}\frac{\operatorname{sen}^2x}{x^2}dx=2\pi$ y $\int_0^\infty\frac{\operatorname{sen}^2x}{x^2}dx=\frac\pi2$.

**Ejercicio 10.8** ★★★. Demuestra que $\sum_{n\ge1}1/n^4=\pi^4/90$ con $\pi\cot(\pi z)/z^4$.

**Pista.** $\pi z\cot\pi z=1-\frac{\pi^2z^2}3-\frac{\pi^4z^4}{45}-\dots$. El residuo en $0$ es el coeficiente de $z^4$ en esta serie.

**Solución.** $\pi\cot(\pi z)/z^4=z^{-5}(\pi z\cot\pi z)$, y el coeficiente de $z^{-1}$ es el de $z^4$: $-\pi^4/45$. En los enteros $n\ne0$ el residuo es $1/n^4$. El mismo argumento de [Teorema 10.15](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-basilea) (la integral sobre $C_N$ tiende a $0$ porque $\lvert g\rvert\le4/(N+\frac12)^4$) da $-\frac{\pi^4}{45}+2\sum_{n\ge1}\frac1{n^4}=0$, es decir $\sum1/n^4=\pi^4/90=1{,}082323$.

**Ejercicio 10.9** ★★★. Demuestra que $\sum_{n\in\mathbb Z}\dfrac1{n^2+1}=\pi\coth\pi$ con $\pi\cot(\pi z)/(z^2+1)$.

**Pista.** Los polos de $g$ son los enteros (residuo $1/(n^2+1)$) y $\pm i$. Recuerda que $\cot(i\pi)=-i\coth\pi$.

**Solución.** La integral sobre $C_N$ tiende a $0$ (el lema da $\lvert\pi\cot\rvert<4$ y $\lvert z^2+1\rvert\ge(N+\tfrac12)^2-1$). En $i$: $\frac{\pi\cot(i\pi)}{2i}=\frac{-i\pi\coth\pi}{2i}=-\frac{\pi\coth\pi}2$; en $-i$, el mismo valor. La suma de todos los residuos es $0$: $\sum_{n\in\mathbb Z}\frac1{n^2+1}-\pi\coth\pi=0$. Vale $3{,}153348$.

**Ejercicio 10.10** ★★☆. Calcula $\oint_{\lvert z\rvert=2}z\,e^{1/z}\,dz$.

**Pista.** Singularidad esencial en $0$: desarrolla $e^{1/z}$ y multiplica por $z$.

**Solución.** $ze^{1/z}=z+1+\frac1{2z}+\frac1{6z^2}+\dots$ en $0<\lvert z\rvert<\infty$, con $c_{-1}=\tfrac12$. La integral vale $2\pi i\cdot\tfrac12=\pi i$.

## Con la IA

### Prompt para la IA: Ponme a prueba con residuos

```
Dame una integral real de un tipo distinto en cada ronda (trigonométrica, racional, de Fourier, con un polo en el eje, con una potencia). Yo elijo el contorno y digo qué polos cuentan; tú me corriges y, si me equivoco, dime cuál condición fallaba (el grado, el lema de Jordan, el signo de $a$, el corte de rama), sin darme el valor hasta que lo calcule.
```

### Prompt para la IA: Revisa mi demostración de Dirichlet

```
Te voy a pasar mi demostración de $\int_0^\infty\operatorname{sen}x/x\,dx=\pi/2$ con la muesca. Revisa el signo del semicírculo pequeño, la parte de los segmentos y por qué el arco grande se apaga. Señala el primer error sin darme la demostración.
```

## La idea clave

El residuo es el coeficiente de $1/(z-a)$ de Laurent: es la integral de $f$ sobre un círculo pequeño dividida por $2\pi i$, y en un polo de orden $m$ es la derivada de orden $m-1$ de $(z-a)^mf$ sobre $(m-1)!$. El teorema de los residuos dice que una integral cerrada es $2\pi i$ por la suma de los residuos encerrados; con el contorno adecuado (círculo unidad, semicírculo grande con ML o Jordan, muesca, ojo de cerradura, cuadrado con $\pi\cot\pi z$) resuelve integrales reales y sumas de series. **Una integral sobre un contorno solo ve las singularidades encerradas: la suma de sus residuos.**

## Pruébate

### Pruébate

- **¿Qué es el residuo de $f$ en $a$?**
  Respuesta: El coeficiente $c_{-1}$ de $1/(z-a)$ en la serie de Laurent, igual a $\frac1{2\pi i}\oint f\,dz$ sobre un círculo pequeño alrededor de $a$.
- **¿Cómo se calcula en un polo de orden $m$?**
  Respuesta: $\frac1{(m-1)!}\lim_{z\to a}\frac{d^{m-1}}{dz^{m-1}}\bigl[(z-a)^mf(z)\bigr]$; en un polo simple, $\lim(z-a)f(z)$, o $p(a)/q'(a)$ si $f=p/q$.
- **¿Qué dice el teorema de los residuos?**
  Respuesta: Que $\oint_\gamma f\,dz=2\pi i\sum n(\gamma,a_k)\operatorname{Res}(f,a_k)$: solo cuentan las singularidades encerradas, cada una con su índice.
- **¿Por qué el semicírculo grande da la integral real de $P/Q$?**
  Respuesta: Porque con $\operatorname{gr}Q\ge\operatorname{gr}P+2$, $\lvert f\rvert\le K/R^2$ y la cota ML hace que el arco tienda a $0$; queda el eje real.
- **¿Para qué sirve el lema de Jordan?**
  Respuesta: Para que el arco desaparezca en $\int f e^{iax}dx$ cuando $f\to0$ aunque lo haga solo como $1/R$, usando $\operatorname{sen}t\ge2t/\pi$.
- **¿Qué aporta un semicírculo pequeño horario alrededor de un polo simple del eje?**
  Respuesta: $-i\pi\operatorname{Res}$: la mitad de una vuelta, con el signo cambiado.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el teorema de la curva de Jordan y por qué asegura que una curva simple cerrada tiene índice $1$ adentro y $0$ afuera?
   Pista: busca «Jordan curve theorem winding number».
2. ¿Cómo calcula SymPy una integral definida, y por qué `sympy.residue` falla con una singularidad esencial?
   Pista: busca «SymPy residue series expansion essential singularity».
3. ¿Qué son las relaciones de Kramers-Kronig y por qué dependen de que la respuesta sea holomorfa en un semiplano?
   Pista: busca «Kramers-Kronig relations causality analytic».
4. ¿Cómo se calcula $\int_0^\infty\frac{\ln x}{1+x^2}dx$ con un ojo de cerradura, y por qué hay que usar $\ln^2 z$ en vez de $\ln z$?
   Pista: busca «keyhole contour logarithm integral ln x over 1+x^2».
5. ¿Cómo integra QUADPACK una integral oscilatoria sobre un intervalo infinito (`weight="cos"` en `scipy.integrate.quad`)?
   Pista: busca «QUADPACK QAWF Fourier integral».

## Para saber más

### Para saber más

- [Residue theorem](https://en.wikipedia.org/wiki/Residue_theorem) · el teorema y sus consecuencias, en inglés
- [Methods of contour integration](https://en.wikipedia.org/wiki/Methods_of_contour_integration) · los contornos de este capítulo, con más ejemplos, en inglés
- [Jordan's lemma](https://en.wikipedia.org/wiki/Jordan%27s_lemma) · enunciado y demostración, en inglés
- [Cauchy principal value](https://en.wikipedia.org/wiki/Cauchy_principal_value) · el valor principal y las muescas, en inglés
- [Dirichlet integral](https://en.wikipedia.org/wiki/Dirichlet_integral) · la integral de sen x/x y sus demostraciones, en inglés
- [Basel problem](https://en.wikipedia.org/wiki/Basel_problem) · Σ 1/n² = π²/6 y sus demostraciones, en inglés
- [Kramers–Kronig relations](https://en.wikipedia.org/wiki/Kramers%E2%80%93Kronig_relations) · una aplicación física de Cauchy y los residuos, en inglés
- [Characteristic function (probability theory)](https://en.wikipedia.org/wiki/Characteristic_function_%28probability_theory%29) · la función característica, en inglés
- [SymPy: residue](https://docs.sympy.org/latest/modules/series/series.html) · cálculo de residuos con SymPy, en inglés
- [scipy.integrate.quad](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.quad.html) · integración numérica, con pesos cos y sin, en inglés
- [mpmath: integración numérica](https://mpmath.org/doc/current/calculus/integration.html) · cuadratura de alta precisión, en inglés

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

---

# Representaciones integrales y funciones especiales

*Una función puede definirse como una integral con un parámetro complejo, y mientras el integrando sea holomorfo en el parámetro, la función también lo es. Es la idea que fabrica las funciones especiales. La función beta, la integral de Euler y la hipergeométrica (hypergeometric function) salen de integrar sobre un segmento; la confluente de Kummer, de un límite; la inversión de la transformada de Laplace (Laplace transform), de una recta cerrada con residuos; y las funciones de Bessel (Bessel functions), de Neumann (Neumann functions) y de Hankel (Hankel functions), de un lazo que rodea un corte de rama. El lazo de Hankel (Hankel loop) prueba que 1/Γ es entera y que J_ν tiene su serie y su ecuación, y deformar el contorno sin cambiar el valor es lo que permite calcular, extender y aproximar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [capítulo 8](https://aaramirez.github.io/mate-variable-compleja/08-cauchy-homologico.html) probó que una integral $\int\varphi(t,z)\,dt$ es holomorfa en $z$ si el integrando lo es. El [capítulo 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html) usó el teorema de Weierstrass del [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) para ver que $\Gamma$ es holomorfa y la continuó a todo el plano. Aquí la idea se vuelve método: casi todas las funciones especiales que aparecen en física e ingeniería se **definen** por una integral, y las propiedades que importan (la serie, la ecuación diferencial, el comportamiento en el infinito) se leen moviendo el camino. Del [capítulo 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html) se usan los residuos y el lema de Jordan.

Las figuras y los laboratorios que muestran una función de $\mathbb C$ en $\mathbb C$ usan el coloreado de dominio del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html): el tono es el argumento de $f(z)$, el brillo en anillos es el módulo (cada anillo duplica el módulo) y un cero de orden $n$ es un punto donde los colores dan $n$ vueltas antihorarias.

## Funciones definidas por integrales con un parámetro complejo

> **Imagínalo así.** Una integral con parámetro es una receta con una perilla: se mezclan ingredientes $\varphi(t,z)$ a lo largo de un camino y la perilla es $z$. Si cada ingrediente cambia con suavidad complejo-derivable al girar la perilla, el plato final también, siempre que ningún ingrediente se desborde al integrar.

El resultado que sostiene el capítulo ya está en el cap. 8 para caminos compactos. Se necesita la versión para intervalos infinitos, que se reduce a aquella con el teorema de Weierstrass del [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html).

**Teorema 13.1** (integrales con un parámetro sobre un intervalo infinito). Sea $\Omega\subset\mathbb C$ abierto, $-\infty\le a<b\le\infty$ y $\varphi:(a,b)\times\Omega\to\mathbb C$ continua, con $\varphi(t,\cdot)$ holomorfa en $\Omega$ para cada $t$. Si para cada compacto $K\subset\Omega$ hay una $g_K$ integrable en $(a,b)$ con $\lvert\varphi(t,z)\rvert\le g_K(t)$ para $z\in K$, entonces $F(z)=\int_a^b\varphi(t,z)\,dt$ es holomorfa en $\Omega$ y $F^{(k)}(z)=\int_a^b\partial_z^k\varphi(t,z)\,dt$.

**Demostración · [Teorema 13.1](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-parametro).** Sea $a<a_n<b_n<b$ con $a_n\to a$ y $b_n\to b$. Por el teorema del cap. 8, cada $F_n(z)=\int_{a_n}^{b_n}\varphi\,dt$ es holomorfa y $F_n^{(k)}=\int_{a_n}^{b_n}\partial_z^k\varphi\,dt$. Para $z$ en un compacto $K$, $\lvert F(z)-F_n(z)\rvert\le\int_{(a,b)\setminus[a_n,b_n]}g_K\to0$, uniformemente en $K$. Por Weierstrass ([cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html)), $F$ es holomorfa y $F_n^{(k)}\to F^{(k)}$ uniformemente sobre compactos. Falta identificar el límite de las derivadas. Sea $r>0$ con $K_r=\{w:d(w,K)\le r\}\subset\Omega$ compacto. La desigualdad de Cauchy da $\lvert\partial_z^k\varphi(t,z)\rvert\le k!\,g_{K_r}(t)/r^k$ para $z\in K$, una cota integrable; por **convergencia dominada** (*dominated convergence*: si las funciones están acotadas por una integrable, el límite pasa dentro de la integral), $\int_{a_n}^{b_n}\partial_z^k\varphi\,dt\to\int_a^b\partial_z^k\varphi\,dt$. $\blacksquare$

∎

**Ejemplo 13.2** (Γ, Laplace y Bessel como integrales con parámetro). *La función Γ.* En $\operatorname{Re}z>0$, $\Gamma(z)=\int_0^\infty t^{z-1}e^{-t}dt$. Si $\sigma_1\le\operatorname{Re}z\le\sigma_2$ con $\sigma_1>0$, el integrando está dominado por $(t^{\sigma_1-1}+t^{\sigma_2-1})e^{-t}$, integrable: $\Gamma$ es holomorfa en el semiplano $\operatorname{Re}z>0$ (el [cap. 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html) la continúa a $\mathbb C$ menos los polos $0,-1,-2,\dots$).

*La transformada de Laplace.* Si $\lvert f(t)\rvert\le Me^{\sigma_0t}$, entonces $F(s)=\int_0^\infty f(t)e^{-st}dt$ está dominada por $Me^{-\delta t}$ en $\operatorname{Re}s\ge\sigma_0+\delta$: $F$ es holomorfa en $\operatorname{Re}s>\sigma_0$ y $F'(s)=-\int_0^\infty tf(t)e^{-st}dt$. (La transformada se estudia en [Ecuaciones diferenciales](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html).)

*Diagrama: **Cinco funciones, cinco integrales.** Cada fila da una función, la integral que la define, el camino de $t$ (semirrecta, segmento, circunferencia, lazo) y dónde es holomorfa. En todas, mover $z$ sin tocar el camino mantiene la función holomorfa: es el teorema anterior.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-diagrama-1))

Hay una función que entra aquí como primer ejemplo de cómo un **coeficiente de Laurent** (*Laurent coefficient*, [cap. 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html)) es una integral con parámetro: la que genera la **función generatriz** (*generating function*) de las funciones de Bessel. Para cada $x\in\mathbb C$, la función $g_x(t)=e^{\frac x2(t-1/t)}$ es holomorfa en $\mathbb C\setminus\{0\}$.

**Teorema 13.3** (función generatriz de las funciones de Bessel de orden entero). Para todo $x\in\mathbb C$ y $t\ne0$,

$$
e^{\frac x2\left(t-\frac1t\right)}=\sum_{n=-\infty}^{\infty}J_n(x)\,t^n,\qquad J_n(x)=\frac1\pi\int_0^\pi\cos(n\tau-x\operatorname{sen}\tau)\,d\tau .\tag{13.1}
$$

Cada $J_n$ es una función entera de $x$, $J_{-n}=(-1)^nJ_n$ y, para $n\ge0$, $J_n(x)=\sum_{k\ge0}\dfrac{(-1)^k}{k!\,(n+k)!}\Bigl(\dfrac x2\Bigr)^{n+2k}$.

**Demostración · [Teorema 13.3](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-generatriz).** El desarrollo de Laurent de $g_x$ en $\mathbb C\setminus\{0\}$ existe (cap. 9) con coeficientes $J_n(x)=\frac1{2\pi i}\oint_{\lvert t\rvert=1}g_x(t)\,t^{-n-1}dt$. Con $t=e^{i\tau}$ se tiene $\frac x2(t-1/t)=ix\operatorname{sen}\tau$ y $dt=ie^{i\tau}d\tau$, de donde $J_n(x)=\frac1{2\pi}\int_0^{2\pi}e^{i(x\operatorname{sen}\tau-n\tau)}d\tau$. El cambio $\tau\mapsto2\pi-\tau$ cambia el signo de $\operatorname{sen}(x\operatorname{sen}\tau-n\tau)$ y deja igual el coseno; la parte imaginaria se anula y la real es simétrica respecto de $\tau=\pi$, lo que da la integral sobre $[0,\pi]$. Es entera en $x$ por el [Teorema 13.1](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-parametro). Como $g_x(-1/t)=g_x(t)$, comparar coeficientes da $J_{-n}=(-1)^nJ_n$. Para la serie se multiplican los desarrollos absolutamente convergentes $e^{xt/2}=\sum_j\frac{(x/2)^jt^j}{j!}$ y $e^{-x/(2t)}=\sum_k\frac{(-x/2)^kt^{-k}}{k!}$: el coeficiente de $t^n$ con $n\ge0$ agrupa $j=n+k$ y vale $\sum_k\frac{(x/2)^{n+k}(-x/2)^k}{(n+k)!\,k!}$. $\blacksquare$

∎

Con $n=0$ queda $J_0(x)=\frac1\pi\int_0^\pi\cos(x\operatorname{sen}\tau)\,d\tau$: $J_0(1)=0{,}765198$, $J_0(5)=-0{,}177597$ y $J_0(10)=-0{,}245936$. Una integral sobre una circunferencia entrega una función con ceros y oscilaciones. Falta el caso en que el orden no es entero, que pide otro camino: el lazo de Hankel.

**Teorema 13.4** (el lazo de Hankel para 1/Γ). Sea $H$ el **lazo de Hankel** (*Hankel contour*), el camino que viene de $-\infty$ por debajo del semieje real negativo, rodea el origen en sentido antihorario y regresa a $-\infty$ por encima. Con $t^{-z}=e^{-z\operatorname{Log}t}$ (rama principal, cap. 5), para todo $z\in\mathbb C$,

$$
\frac1{\Gamma(z)}=\frac1{2\pi i}\int_He^{t}\,t^{-z}\,dt .\tag{13.2}
$$

*Diagrama: **El lazo de Hankel.** A la izquierda, el plano de $t$ con el corte de $t^{-z}$ a lo largo del semieje negativo y el lazo $H$: sale de $-\infty$ por debajo, rodea el $0$ y regresa por arriba. A la derecha, el cálculo cuando el lazo se aprieta contra el corte: los dos bordes suman $2i\operatorname{sen}(\pi z)\Gamma(1-z)$ y el círculo chico no aporta.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-diagrama-2))

**Demostración · [Teorema 13.4](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-hankel).** El integrando $e^tt^{-z}$ es holomorfo en $\mathbb C\setminus(-\infty,0]$, y sobre los dos bordes $t=se^{\pm i\pi}$ vale en módulo a lo más $e^{-s}s^{-\operatorname{Re}z}e^{\pi\lvert\operatorname{Im}z\rvert}$. Por eso el lazo se puede deformar sin cambiar la integral (Cauchy, cap. 6) y la integral es entera en $z$ por el [Teorema 13.1](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-parametro). Basta probar la igualdad para $\operatorname{Re}z<1$: después se extiende por el teorema de identidad (cap. 4).

Se aprieta $H$ contra el corte: un círculo de radio $\varepsilon$ y los dos bordes. El círculo aporta a lo más $2\pi\varepsilon\cdot e^{\varepsilon}\varepsilon^{-\operatorname{Re}z}e^{\pi\lvert\operatorname{Im}z\rvert}\to0$ cuando $\varepsilon\to0$, porque $\operatorname{Re}z<1$. En el borde de abajo, $t=se^{-i\pi}$ con $s$ de $\infty$ a $0$ y $dt=-ds$, y $t^{-z}=s^{-z}e^{i\pi z}$: aporta $e^{i\pi z}\int_0^\infty e^{-s}s^{-z}ds=e^{i\pi z}\Gamma(1-z)$. En el de arriba, $t=se^{i\pi}$, $s$ de $0$ a $\infty$, $dt=-ds$: aporta $-e^{-i\pi z}\Gamma(1-z)$. La suma es $2i\operatorname{sen}(\pi z)\,\Gamma(1-z)=2\pi i/\Gamma(z)$ por la fórmula de reflexión $\Gamma(z)\Gamma(1-z)=\pi/\operatorname{sen}(\pi z)$, que se demuestra más abajo, en esta misma página (sección «La transformada de Euler y la función hipergeométrica»), con la beta y sin usar este lazo. $\blacksquare$

∎

Dos cosas salen de paso. $\Gamma$ no tiene ceros (su inversa es entera), y el lazo es una forma de evaluar $1/\Gamma$ en todo el plano sin pasar por los polos. Y el mecanismo (apretar o ensanchar el lazo sin cambiar el valor) es el que se usa en el resto del capítulo.

**Observación 13.5** (La galería). **$\Gamma(z)$** (entró en el [cap. 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html)) vuelve aquí con tres representaciones: la integral de Euler como integral con parámetro (holomorfa en $\operatorname{Re}z>0$), el lazo de Hankel para $1/\Gamma$ (entera y sin ceros, de modo que los polos simples de $\Gamma$ en $0,-1,-2,\dots$ son los ceros de $1/\Gamma$) y la beta, que la liga con la fórmula de reflexión.

## La transformada de Euler y la función hipergeométrica

> **Imagínalo así.** La **función beta** (*beta function*) reparte un peso sobre el segmento $[0,1]$: con $t^{a-1}$ se carga más cerca de $0$ y con $(1-t)^{b-1}$ más cerca de $1$. La integral de Euler agrega un tercer ingrediente, $(1-zt)^{-a}$, cuyo único defecto es que se rompe cuando $zt=1$: la función resultante vive en todo el plano excepto donde $z$ puede alcanzar ese defecto, que es $[1,\infty)$.

**Teorema 13.6** (la función beta). Si $\operatorname{Re}a>0$ y $\operatorname{Re}b>0$, $B(a,b)=\int_0^1t^{a-1}(1-t)^{b-1}dt=\dfrac{\Gamma(a)\Gamma(b)}{\Gamma(a+b)}$.

**Demostración · [Teorema 13.6](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-beta).** $\Gamma(a)\Gamma(b)=\int_0^\infty\!\!\int_0^\infty x^{a-1}y^{b-1}e^{-x-y}dx\,dy$ (el integrando es absolutamente integrable por el mismo cálculo con las partes reales). El cambio $x=ut$, $y=u(1-t)$, con $u\in(0,\infty)$, $t\in(0,1)$ y jacobiano $u$, lo convierte en $\int_0^\infty u^{a+b-1}e^{-u}du\int_0^1t^{a-1}(1-t)^{b-1}dt=\Gamma(a+b)B(a,b)$. $\blacksquare$

∎

Por ejemplo $B(\tfrac12,\tfrac12)=\Gamma(\tfrac12)^2=\pi$, es decir $\int_0^1\frac{dt}{\sqrt{t(1-t)}}=\pi$, y $B(2,3)=\frac{1!\,2!}{4!}=\frac1{12}$.

**Teorema 13.7** (fórmula de reflexión de la gamma). Para todo $z\in\mathbb C\setminus\mathbb Z$,

$$
\Gamma(z)\,\Gamma(1-z)=\frac{\pi}{\operatorname{sen}(\pi z)} .\tag{13.3}
$$

En particular $\Gamma$ no tiene ceros, y $\Gamma(\tfrac12)^2=\pi$.

**Demostración · [Teorema 13.7](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-reflexion).** *Primero, $z=a\in(0,1)$.* Por la beta, con $b=1-a$ y $\Gamma(1)=1$, $\Gamma(a)\Gamma(1-a)=B(a,1-a)=\int_0^1t^{a-1}(1-t)^{-a}dt$. El cambio $t=x/(1+x)$, con $1-t=1/(1+x)$ y $dt=dx/(1+x)^2$, da $t^{a-1}(1-t)^{-a}dt=x^{a-1}(1+x)^{1-a}(1+x)^{a}\,\frac{dx}{(1+x)^2}=\frac{x^{a-1}}{1+x}dx$, con $x\in(0,\infty)$. Esa es la integral del ojo de cerradura del [cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html#vc10-cerradura), que vale $\pi/\operatorname{sen}(\pi a)$.

*Después, todo $\mathbb C\setminus\mathbb Z$.* $\Gamma(z)$ es holomorfa fuera de $\{0,-1,-2,\dots\}$ y $\Gamma(1-z)$ fuera de $\{1,2,3,\dots\}$ (cap. 12), de modo que el producto es holomorfo en $\mathbb C\setminus\mathbb Z$, que es una región (el plano sin un conjunto discreto y cerrado). Lo mismo vale para $\pi/\operatorname{sen}(\pi z)$. Las dos coinciden en $(0,1)$, que tiene puntos de acumulación en la región, y por el teorema de identidad ([cap. 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html#vc12-unicidad)) coinciden en todo $\mathbb C\setminus\mathbb Z$. Como el segundo miembro nunca se anula, $\Gamma$ no tiene ceros (en los enteros positivos vale $(n-1)!\ne0$). $\blacksquare$

∎

Con el **símbolo de Pochhammer** (*Pochhammer symbol*) $(a)_n=a(a+1)\cdots(a+n-1)$, $(a)_0=1$, la **serie hipergeométrica** (*hypergeometric series*) es

$$
{}_2F_1(a,b;c;z)=\sum_{n=0}^\infty\frac{(a)_n(b)_n}{(c)_n\,n!}\,z^n,\qquad c\notin\{0,-1,-2,\dots\}.\tag{13.4}
$$

El cociente de coeficientes consecutivos es $\frac{(a+n)(b+n)}{(c+n)(n+1)}\to1$, así que por Cauchy-Hadamard (cap. 4) el radio de convergencia es $1$, salvo una excepción que el primer laboratorio deja ver. Dentro del disco la serie define una función holomorfa; fuera, no dice nada. La integral de Euler dice el resto.

**Teorema 13.8** (integral de Euler y continuación de ₂F₁). Si $\operatorname{Re}c>\operatorname{Re}b>0$, entonces para $\lvert z\rvert<1$

$$
{}_2F_1(a,b;c;z)=\frac{\Gamma(c)}{\Gamma(b)\Gamma(c-b)}\int_0^1t^{b-1}(1-t)^{c-b-1}(1-zt)^{-a}\,dt ,\tag{13.5}
$$

y el lado derecho (con la rama principal de la potencia) es una función holomorfa en $\mathbb C\setminus[1,\infty)$: es la continuación analítica de la serie a todo ese conjunto.

**Demostración · [Teorema 13.8](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-euler).** Para $\lvert z\rvert<1$ y $t\in[0,1]$, $(1-zt)^{-a}=\sum_n\frac{(a)_n}{n!}z^nt^n$ (serie binomial, uniformemente convergente en $t$). Se integra término a término y se usa la beta: $\int_0^1t^{b+n-1}(1-t)^{c-b-1}dt=B(b+n,c-b)=\frac{\Gamma(b+n)\Gamma(c-b)}{\Gamma(c+n)}=B(b,c-b)\frac{(b)_n}{(c)_n}$, lo que reproduce los coeficientes de [(13.4)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-serie2f1) y da la igualdad. Para la holomorfía fuera del disco: si $z\in\mathbb C\setminus[1,\infty)$ y $t\in[0,1]$, $1-zt\notin(-\infty,0]$ (de lo contrario $zt\ge1$ real y $z\ge1/t\ge1$), así que $(1-zt)^{-a}$ es holomorfa en $z$. Sobre un compacto $K\subset\mathbb C\setminus[1,\infty)$, $\lvert1-zt\rvert$ está acotado inferiormente por una constante positiva, de modo que $(1-zt)^{-a}$ está acotado y el integrando está dominado por una constante por $t^{\operatorname{Re}b-1}(1-t)^{\operatorname{Re}(c-b)-1}$, integrable. El [Teorema 13.1](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-parametro) da la holomorfía, y el teorema de identidad (cap. 4) que es la continuación de la serie. $\blacksquare$

∎

*Diagrama: **Serie contra integral.** Coloreado de dominio de ${}_2F_1(1,1;2;z)=-\operatorname{Log}(1-z)/z$ en $[-3,3]^2$. A la izquierda, la integral de Euler: la función vive en todo el plano menos el corte $[1,\infty)$ (el trazo grueso), donde los colores saltan. A la derecha, la suma de los primeros $20$ términos de la serie: coincide dentro del círculo $\lvert z\rvert=1$ y fuera diverge, con los colores vueltos ruido.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-diagrama-3))

> **Laboratorio interactivo: Mueve a, b y c de la hipergeométrica y mira cuándo la serie se corta en un polinomio**
>
> Los dos planos muestran con el coloreado de dominio la función dada por la integral de Euler (izquierda) y la suma de los primeros $N$ términos de la serie (centro); a la derecha, las dos sobre el eje real. Mueve $a$ (de $-4$ a $3$), $b$ y $c$ (con $c\ge b+\tfrac12$) y busca los valores en que algo cambia de verdad: el corte, el disco de convergencia, los coeficientes de la lectura. Con $a=b=1$, $c=2$ y $z_0=\tfrac12$ la lectura da $2\ln2=1{,}386294$. Arrastra $z_0$ dentro y fuera del círculo punteado.
>
> Izquierda: la función por la integral de Euler (vive en todo el plano menos el corte [1, ∞)). Centro: la suma de los primeros N términos de la serie. Derecha: las dos sobre el eje real. Toca o arrastra en cualquiera de los dos planos para mover z₀. Con N = 60 y z₀ dentro del círculo punteado la serie ya coincide con la integral; sal del círculo y mira qué pasa.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-lab-1

Lo que muestra el laboratorio tiene explicación. Si $a=-m$ con $m=0,1,2,\dots$, el factor $(a)_n=(-m)(-m+1)\cdots(-m+n-1)$ vale $0$ para $n>m$, y la serie se corta.

**Proposición 13.9** (la serie que se corta). Si $a=-m$ (o $b=-m$) con $m\in\mathbb N$, ${}_2F_1(a,b;c;z)$ es un **polinomio** de grado $\le m$, entero en $z$. Por ejemplo

$$
{}_2F_1(-2,b;c;z)=1-\frac{2b}{c}\,z+\frac{b(b+1)}{c(c+1)}\,z^2,\qquad{}_2F_1(-2,1;3;\tfrac12)=0{,}708333 .
$$

En ese caso el corte $[1,\infty)$ desaparece: la integral de Euler y el polinomio coinciden en todo $\mathbb C$, y la función no tiene dónde saltar. Los polinomios de Legendre, Jacobi y Chebyshev son casos de esta forma.

**Ejemplo 13.10** (el logaritmo y la potencia como hipergeométricas). Con $a=b=1$, $c=2$ la integral de Euler vale $\Gamma(2)\int_0^1(1-zt)^{-1}dt=-\frac{\operatorname{Log}(1-z)}z$, de modo que

$$
{}_2F_1(1,1;2;z)=-\frac{\operatorname{Log}(1-z)}z,\qquad{}_2F_1\!\left(1,1;2;\tfrac12\right)=2\ln2=1{,}386294 .
$$

Y con $c=b$ el factor $(b)_n/(c)_n$ se cancela: ${}_2F_1(a,b;b;z)=\sum_n\frac{(a)_n}{n!}z^n=(1-z)^{-a}$. Aquí la **rama principal** de $\operatorname{Log}$ (cap. 5) es la que corta en $[1,\infty)$.

**Observación 13.11** (La galería). ${}_2F_1(1,1;2;z)=-\operatorname{Log}(1-z)/z$ entra en este capítulo como la hipergeométrica que se reconoce a simple vista: la serie $\sum z^n/(n+1)$ tiene radio $1$ y la función que define es el logaritmo del [cap. 5](https://aaramirez.github.io/mate-variable-compleja/05-exponencial-y-logaritmo.html), continuado a $\mathbb C\setminus[1,\infty)$. La integral de Euler es la manera en que la continuación ocurre.

Falta el comportamiento en $z=1$, el borde del disco, donde la función puede ser finita:

**Observación 13.12** (el valor en z = 1 (Gauss)). Si $a,b,c$ son reales con $a\ge0$, $c>b>0$ y $c>a+b$, hacer $z\to1^-$ en la serie y en [(13.5)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-euler) (convergencia monótona en las dos: los términos y $(1-zt)^{-a}$ crecen con $z$) da en la integral una beta: ${}_2F_1(a,b;c;1)=\dfrac{\Gamma(c)\Gamma(c-a-b)}{\Gamma(c-a)\Gamma(c-b)}$. Con $a=b=1$, $c=3$ vale $\frac{\Gamma(3)\Gamma(1)}{\Gamma(2)^2}=2$, que se comprueba a mano: $\sum_{n\ge0}\frac{n!\,n!}{(3)_n\,n!}=\sum\frac2{(n+1)(n+2)}=2$.

Por último, la ecuación diferencial. Con el operador $\theta=z\,\frac d{dz}$, la función ${}_2F_1$ resuelve $\theta(\theta+c-1)w=z(\theta+a)(\theta+b)w$.

**Proposición 13.13** (la ecuación hipergeométrica). $w={}_2F_1(a,b;c;z)$ cumple $z(1-z)\,w''+\bigl[c-(a+b+1)z\bigr]\,w'-ab\,w=0$ en $\lvert z\rvert<1$ (y, por continuación, en $\mathbb C\setminus[1,\infty)$).

**Demostración · [Proposición 13.13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-ecuacion-hiper).** $\theta z^n=nz^n$. Si $w=\sum c_nz^n$ con $c_{n+1}/c_n=\frac{(n+a)(n+b)}{(n+1)(n+c)}$, entonces $\theta(\theta+c-1)\,c_{n+1}z^{n+1}=(n+1)(n+c)\,c_{n+1}z^{n+1}=(n+a)(n+b)\,c_nz^{n+1}=z(\theta+a)(\theta+b)\,c_nz^n$; sumando en $n$ queda $\theta(\theta+c-1)w=z(\theta+a)(\theta+b)w$ (el término $n=0$ del lado izquierdo es $0$). Con $\theta=zD$: $\theta(\theta+c-1)=z^2D^2+czD$ y $z(\theta+a)(\theta+b)=z^3D^2+(a+b+1)z^2D+abz$; al igualar y dividir entre $z$ sale la ecuación. $\blacksquare$

∎

Cómo se resuelve esta ecuación por series de Frobenius, y por qué sus dos soluciones tienen exponentes $0$ y $1-c$ en $z=0$, es materia de [Ecuaciones diferenciales](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html).

## La hipergeométrica confluente

> **Imagínalo así.** Si en la hipergeométrica se manda el parámetro $b$ al infinito mientras se encoge $z$ en la misma proporción, las dos singularidades en $1$ y en $\infty$ se juntan en una sola, en $\infty$, más violenta. Es lo que significa «confluente»: dos puntos que se funden. A cambio, desaparece el corte y la función se vuelve entera.

**Definición 13.14** (función hipergeométrica confluente). Para $c\notin\{0,-1,-2,\dots\}$, la **función hipergeométrica confluente** (*confluent hypergeometric function*, de Kummer) es

$$
{}_1F_1(a;c;z)=M(a,c,z)=\sum_{n=0}^\infty\frac{(a)_n}{(c)_n\,n!}\,z^n .
$$

El cociente de coeficientes $\frac{a+n}{(c+n)(n+1)}\to0$: el radio es infinito y $M$ es entera.

**Teorema 13.15** (integral de Kummer). Si $\operatorname{Re}c>\operatorname{Re}a>0$,

$$
M(a,c,z)=\frac{\Gamma(c)}{\Gamma(a)\Gamma(c-a)}\int_0^1e^{zt}\,t^{a-1}(1-t)^{c-a-1}\,dt\qquad(z\in\mathbb C).\tag{13.6}
$$

**Demostración · [Teorema 13.15](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-kummer-int).** Se desarrolla $e^{zt}=\sum z^nt^n/n!$ (uniformemente en $t\in[0,1]$) y se integra término a término con la beta, como en el [Teorema 13.8](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-euler): $\int_0^1t^{a+n-1}(1-t)^{c-a-1}dt=B(a,c-a)\frac{(a)_n}{(c)_n}$. $\blacksquare$

∎

Con $a=c$ queda $e^z$; con $a=1$, $c=2$, $M(1,2,z)=\sum z^n/(n+1)!=(e^z-1)/z$. Y el cambio $t\mapsto1-t$ en [(13.6)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-kummer) da en una línea la **transformación de Kummer** (*Kummer transformation*): $M(a,c,z)=e^{z}M(c-a,c,-z)$.

**Proposición 13.16** (la confluencia). Si $\operatorname{Re}c>\operatorname{Re}a>0$, $\displaystyle\lim_{b\to+\infty}{}_2F_1\!\left(a,b;c;\frac zb\right)=M(a,c,z)$ para todo $z\in\mathbb C$.

**Demostración · [Proposición 13.16](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-confluencia).** La serie es simétrica en $a$ y $b$, así que la integral de Euler también vale con ellos intercambiados: ${}_2F_1(a,b;c;w)=\frac{\Gamma(c)}{\Gamma(a)\Gamma(c-a)}\int_0^1t^{a-1}(1-t)^{c-a-1}(1-wt)^{-b}dt$. Con $w=z/b$ el factor $(1-zt/b)^{-b}$ tiende a $e^{zt}$ cuando $b\to\infty$ (porque $\ln(1-x)=-x+O(x^2)$) y, para $b\ge2\lvert z\rvert$, $\lvert(1-w t)^{-b}\rvert\le e^{2\lvert z\rvert t}\le e^{2\lvert z\rvert}$ (se usa $\ln(1-x)\ge-2x$ para $0\le x\le\frac12$). Convergencia dominada y [(13.6)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-kummer). $\blacksquare$

∎

Se ve numéricamente con $a=1$, $c=2$, $z=1$: ${}_2F_1(1,b;2;\tfrac1b)=1{,}756861$; $1{,}721898$ y $1{,}718641$ para $b=10,100,1000$, hacia $M(1,2,1)=e-1=1{,}718282$.

**Proposición 13.17** (la ecuación de Kummer). $M(a,c,z)$ resuelve $z\,w''+(c-z)\,w'-a\,w=0$.

**Demostración · [Proposición 13.17](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-ecuacion-kummer).** La función $w_b(z)={}_2F_1(a,b;c;z/b)$ cumple, por la [Proposición 13.13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-ecuacion-hiper) con $z/b$ en el lugar de $z$ y derivando respecto de $z$: $z\bigl(1-\tfrac zb\bigr)w''+\bigl[c-(a+1)\tfrac zb-z\bigr]w'-a\,w=0$. Los coeficientes y las derivadas de $w_b$ convergen uniformemente sobre compactos a los de $M$ (Weierstrass, cap. 7) y los términos con $1/b$ desaparecen. $\blacksquare$

∎

Cuando $a=-n$ la serie se corta y $M(-n,1,z)$ es el **polinomio de Laguerre** (*Laguerre polynomial*) de grado $n$ (el de las funciones de onda del átomo de hidrógeno). Y las funciones de Bessel son parientes cercanos: de la serie [(13.9)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-serie-bessel) se lee directamente

$$
J_\nu(x)=\frac{(x/2)^\nu}{\Gamma(\nu+1)}\;{}_0F_1\!\left(;\nu+1;-\frac{x^2}4\right),\qquad J_\nu(x)=\frac{(x/2)^\nu e^{-ix}}{\Gamma(\nu+1)}\;{}_1F_1\!\left(\nu+\tfrac12;2\nu+1;2ix\right),
$$

donde ${}_0F_1(;c;w)=\sum\frac{w^n}{(c)_n\,n!}$. La primera es la serie de $J_\nu$ de la sección siguiente leída como hipergeométrica; la segunda es una identidad clásica (de la DLMF, *Digital Library of Mathematical Functions*, biblioteca digital de funciones matemáticas del NIST, §10.16) que se comprueba numéricamente: para $\nu=0{,}7$, $x=3$ las dos dan $0{,}187887$. Así que la ecuación de Bessel es, tras un cambio de variable, la de Kummer.

## La inversión de la transformada de Laplace con residuos (la transformada está en Ecuaciones diferenciales ordinarias)

> **Imagínalo así.** La transformada de Laplace $F(s)=\int_0^\infty f(t)e^{-st}dt$ convierte una función del tiempo en una función de una variable compleja, y en ese lado el comportamiento de $f$ está escrito en los **polos** de $F$: donde están los polos, ahí vive la dinámica. Invertir es leer los polos y devolver las exponenciales que traen consigo.

La transformada y sus reglas (derivar se vuelve multiplicar por $s$) se estudian en [Ecuaciones diferenciales](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html). Aquí se necesita solo que $F$ es holomorfa en un semiplano $\operatorname{Re}s>\sigma_0$ (el ejemplo del [Ejemplo 13.2](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-ej-param)) y la fórmula de inversión, que cambia la integral real por una integral compleja sobre una recta, la **recta de Bromwich** (*Bromwich contour*):

$$
f(t)=\frac1{2\pi i}\int_{c-i\infty}^{c+i\infty}F(s)\,e^{st}\,ds\qquad(t>0,\ c>\sigma_0),\tag{13.7}
$$

donde la integral es el límite de $\int_{c-iR}^{c+iR}$ cuando $R\to\infty$. Que esto devuelve $f$ es el teorema de inversión (de Fourier y de Laplace), que se cita de ese curso. Lo que sigue prueba la parte compleja: cómo se calcula la integral cuando $F$ es meromorfa.

*Diagrama: **La recta de Bromwich y su cierre.** Coloreado de dominio de $F(s)=\frac1{(s+1)(s+2)}$ con polos en $-1$ y $-2$ (los colores giran en sentido horario). La recta $\operatorname{Re}s=c=1$ se recorre hacia arriba y un semicírculo de radio $R$ la cierra por la izquierda: la curva cerrada encierra los dos polos. A la derecha, el resultado: $f(t)=e^{-t}-e^{-2t}$ con los valores $0{,}238651$; $0{,}232544$ y $0{,}117020$ en $t=0{,}5;1;2$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-diagrama-4))

**Teorema 13.18** (inversión con residuos). Sea $F$ meromorfa en $\mathbb C$ con un número finito de polos $s_1,\dots,s_m$, todos con $\operatorname{Re}s_k<c$, y sea $M(R)=\max\{\lvert F(s)\rvert:\ \lvert s-c\rvert=R,\ \operatorname{Re}s\le c\}$. Si $M(R)\to0$ cuando $R\to\infty$, entonces para todo $t>0$

$$
\frac1{2\pi i}\int_{c-i\infty}^{c+i\infty}F(s)\,e^{st}\,ds=\sum_{k=1}^m\operatorname{Res}\bigl(F(s)\,e^{st},\,s_k\bigr).\tag{13.8}
$$

**Demostración · [Teorema 13.18](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-inversion).** Sea $R$ tan grande que los polos queden en $\lvert s-c\rvert<R$. El segmento $[c-iR,c+iR]$ (hacia arriba) seguido del arco $A_R:\ s=c+Re^{i\theta}$, $\theta$ de $\pi/2$ a $3\pi/2$, es una curva cerrada antihoraria que encierra todos los polos. Por el teorema de los residuos ([cap. 10](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html)), la integral sobre la curva es $2\pi i\sum\operatorname{Res}$. Falta ver que el arco no aporta. Con $\lvert e^{st}\rvert=e^{ct}e^{Rt\cos\theta}$,

$$
\Bigl\lvert\int_{A_R}F\,e^{st}ds\Bigr\rvert\le M(R)\,e^{ct}R\int_{\pi/2}^{3\pi/2}e^{Rt\cos\theta}d\theta=2M(R)\,e^{ct}R\int_0^{\pi/2}e^{-Rt\operatorname{sen}\varphi}d\varphi\le\frac{\pi\,M(R)\,e^{ct}}{t},
$$

donde se usó $\operatorname{sen}\varphi\ge2\varphi/\pi$ en $[0,\pi/2]$ (es el lema de Jordan del cap. 10, para el arco de la izquierda). Como $M(R)\to0$, el arco desaparece cuando $R\to\infty$ y queda [(13.8)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-inversion). $\blacksquare$

∎

La hipótesis se cumple siempre para una $F$ **racional** $P/Q$ con $\operatorname{gr}P<\operatorname{gr}Q$: en el arco, $\lvert s\rvert\ge R-\lvert c\rvert$, así que $\lvert P\rvert\le C\lvert s\rvert^{p}$ y $\lvert Q\rvert\ge c_0\lvert s\rvert^{q}$ para $R$ grande, y $M(R)\le K/R^{q-p}\to0$. Y para ella no hace falta citar el teorema de inversión: por fracciones parciales, $F=\sum\frac{\gamma}{(s-s_k)^{j+1}}$, cada una es la transformada de $\gamma\,t^je^{s_kt}/j!$, y ese es justo el residuo de $\gamma\,e^{st}/(s-s_k)^{j+1}$ en $s_k$. La suma de residuos **es** la $f$ de la tabla de transformadas.

**Ejemplo 13.19** (residuos para 1/((s + 1)(s + 2))). Con $c>-1$, los residuos de $e^{st}/((s+1)(s+2))$ son $e^{-t}/(1)=e^{-t}$ en $s=-1$ y $e^{-2t}/(-1)=-e^{-2t}$ en $s=-2$, de modo que

$$
f(t)=e^{-t}-e^{-2t},\qquad f(1)=0{,}232544 .
$$

Del mismo modo $\frac1{s^2+1}\mapsto\operatorname{sen}t$ (polos $\pm i$), $\frac1{(s+1)^2}\mapsto te^{-t}$ (polo doble) y $\frac1{(s+1)^3}\mapsto\frac{t^2e^{-t}}2$ (polo triple).

**Observación 13.20** (La galería). $G(s)=K/(s+1)^3$, el sistema de Nyquist del [cap. 11](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html), vuelve aquí: su respuesta al impulso es $g(t)=\frac K2t^2e^{-t}$, el residuo del polo triple. Los polos con $\operatorname{Re}s<0$ dan exponenciales que decaen y los de $\operatorname{Re}s>0$ las que crecen: el criterio de estabilidad que Nyquist cuenta con ceros es aquí la posición de los polos de $F$ respecto del eje imaginario. Ojo con qué polos: $G$ tiene sus polos fijos en $-1$; lo que Nyquist decide (por ejemplo $K<8$) es la estabilidad del lazo cerrado $G/(1+G)$, cuyos polos son las raíces de $(s+1)^3+K=0$ y se mueven con $K$; el sistema es estable mientras todas queden a la izquierda del eje imaginario.

*Diagrama: **Invertir una transformada con residuos.** Se parte de $F(s)$ y $t>0$, se elige $c$ a la derecha de todas las singularidades y se pregunta si $F(s)e^{st}\to0$ sobre el arco izquierdo (con $t>0$; si no, el arco no se apaga y el caso queda fuera de este capítulo, como $e^{-as}/s$, la transformada de un escalón retrasado) y si solo tiene polos (si hay un corte de rama, el contorno se pega al corte, con el lazo de Hankel de la sección «Funciones definidas por integrales con un parámetro complejo»). Si solo hay polos, se cierra por la izquierda y se suman los residuos de $F(s)e^{st}$. Abajo, el ejemplo $1/((s+1)(s+2))$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-diagrama-5))

> **Laboratorio interactivo: Elige una F(s) racional y mira la recta de Bromwich cerrarse a la izquierda y los residuos dar f(t)**
>
> Elige $F$ de la lista, arrastra la recta $\operatorname{Re}s=c$ y cambia el radio $R$ del semicírculo y el instante $t$. La lectura calcula numéricamente la integral por la recta, la del arco y la suma de residuos de los polos que quedan dentro del cierre. Con $c=1$ y $R=4$ en $\frac1{(s+1)(s+2)}$, la recta vale $0{,}273635$ y el arco $-0{,}041090$: suman $f(1)=0{,}232544$. Sube $R$ y mira el arco desaparecer. Prueba a mover la recta a la izquierda de un polo.
>
> Arrastra la recta (o usa el deslizador de c) y cambia el radio R. La lectura calcula numéricamente la integral por la recta, la del arco y los residuos de los polos que quedan dentro del cierre. Con R chico el arco no se ve despreciable; con R grande desaparece.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-lab-2

Un resultado que se obtiene con el mismo método y reaparece abajo: cuando $F$ tiene un corte de rama, el cierre es un lazo de Hankel.

**Proposición 13.21** (la inversa de s^(−z)). Para $\operatorname{Re}z>0$, $\mathcal L\!\left[\dfrac{t^{z-1}}{\Gamma(z)}\right](s)=s^{-z}$ si $\operatorname{Re}s>0$, y, con $H$ el lazo del [Teorema 13.4](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-hankel) centrado en el origen, $\dfrac1{2\pi i}\int_He^{st}s^{-z}\,ds=\dfrac{t^{z-1}}{\Gamma(z)}$ para $t>0$.

**Demostración · [Proposición 13.21](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-potencia).** Lo primero es la definición de $\Gamma$ con el cambio $u=st$ en $\int_0^\infty t^{z-1}e^{-st}dt=\Gamma(z)s^{-z}$ (para $s>0$, y por identidad para $\operatorname{Re}s>0$). Lo segundo: con $u=st$ (un escalamiento positivo que deja igual la forma y la orientación de $H$), $ds=du/t$ y $s^{-z}=t^{z}u^{-z}$, la integral queda $t^{z-1}\cdot\frac1{2\pi i}\int_He^uu^{-z}du=t^{z-1}/\Gamma(z)$ por [(13.2)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-hankel). $\blacksquare$

∎

Con $z=\tfrac12$: la transformada inversa de $1/\sqrt s$ es $1/\sqrt{\pi t}$, que en $t=1$ vale $0{,}564190$.

## Funciones de Bessel, de Neumann y de Hankel

> **Imagínalo así.** Un tambor circular vibra con modos cuyo perfil radial es una función de Bessel: sube y baja como un seno, pero con amplitud que se achica hacia el borde y con ceros que no están igualmente repartidos al principio. El parámetro $\nu$ (el número de nodos angulares del modo) da una función distinta por cada valor.

**Definición 13.22** (función de Bessel de primera clase). Para $\nu\in\mathbb C$ (en lo que sigue, real) y $x$ en $\mathbb C\setminus(-\infty,0]$, la **función de Bessel de primera clase** (*Bessel function of the first kind*) es

$$
J_\nu(x)=\sum_{k=0}^\infty\frac{(-1)^k}{k!\,\Gamma(\nu+k+1)}\Bigl(\frac x2\Bigr)^{\nu+2k},\tag{13.9}
$$

con $(x/2)^\nu=e^{\nu\operatorname{Log}(x/2)}$ (rama principal). Si $\nu$ es entero $\ge0$ coincide con la serie del [Teorema 13.3](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-generatriz).

La serie converge para todo $x$ (el cociente de términos es $-\frac{x^2}{4k(\nu+k)}\to0$). De ella se calculan los valores y los ceros; el laboratorio los explora, y más abajo se prueba de dónde sale.

*Diagrama: **$J_0$, $J_1$ y $J_2$.** Las tres para $x\in[0,14]$, con los ceros marcados y la envolvente $\pm\sqrt{2/(\pi x)}$ punteada. Primeros ceros: $J_0$ en $2{,}404826$; $5{,}520078$; $8{,}653728$; $J_1$ en $3{,}831706$; $7{,}015587$; $J_2$ en $5{,}135622$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-diagrama-6))

> **Laboratorio interactivo: Mueve el orden ν de la función de Bessel y mira cambiar sus oscilaciones y sus ceros**
>
> Mueve $\nu$ (de $0$ a $6$) y $x$. A la izquierda, $J_\nu(x)$ sobre el eje real con la envolvente $\pm\sqrt{2/(\pi x)}$ y sus ceros; a la derecha, la misma función en el plano complejo con el coloreado de dominio: los ceros reales son los puntos donde los colores giran, y para $\nu$ no entero se ve el corte de la rama principal en el semieje negativo. Con $\nu=0$ y $x=1$ la lectura da $J_0(1)=0{,}765198$. Mide la separación entre ceros consecutivos para varios $\nu$.
>
> Mueve ν y mira cómo cambia la gráfica de J_ν(x): cuántas veces cruza el cero, dónde, y cómo se achica la amplitud. A la derecha, la misma función en el plano complejo con el coloreado de dominio del cap. 1: los ceros reales son los puntos donde los colores giran. Para ν no entero la función tiene un corte en el semieje real negativo (la rama principal de z^ν, cap. 5).
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-lab-3

Lo que muestra el laboratorio se enuncia, con la prueba en otros cursos: para $\nu\ge0$ la $J_\nu$ tiene infinitos ceros reales positivos, todos simples, y entre dos ceros consecutivos de $J_\nu$ hay exactamente uno de $J_{\nu+1}$ (propiedad de Sturm, de [Ecuaciones diferenciales](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html)). La distancia entre ceros tiende a $\pi$: para $J_0$ es $3{,}115253$; $3{,}133650$; $3{,}137807$, y así. Cerca del infinito, $J_\nu(x)\sim\sqrt{\frac2{\pi x}}\cos\bigl(x-\frac{\nu\pi}2-\frac\pi4\bigr)$, que el [cap. 14](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html) obtiene con el método del punto de silla; con $\nu=0$ y $x=10$ da $-0{,}246761$ contra el valor exacto $-0{,}245936$.

Una forma cerrada para el orden semientero sale de la propia serie.

**Ejemplo 13.23** (J de orden 1/2). Como $\Gamma(k+\tfrac32)=\frac{(2k+1)!\sqrt\pi}{2\cdot4^kk!}$, el término $k$ de [(13.9)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-serie-bessel) con $\nu=\frac12$ es $(-1)^k\sqrt{\tfrac{2x}\pi}\,\frac{x^{2k}}{(2k+1)!}$ y la suma es

$$
J_{1/2}(x)=\sqrt{\frac2{\pi x}}\,\operatorname{sen}x,\qquad J_{-1/2}(x)=\sqrt{\frac2{\pi x}}\cos x
$$

(la segunda igual). En $x=5$, $J_{1/2}(5)=-0{,}342168$. Aquí la envolvente $\sqrt{2/(\pi x)}$ es exacta: la oscilación es un seno puro.

Del mismo modo, derivando la serie término a término se prueba que $\bigl(x^\nu J_\nu\bigr)'=x^\nu J_{\nu-1}$ y $\bigl(x^{-\nu}J_\nu\bigr)'=-x^{-\nu}J_{\nu+1}$ (ejercicio 6).

Ahora, de dónde sale la serie. La idea es la del [Teorema 13.3](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-generatriz) pero con un contorno que sirve también para $\nu$ no entero: en lugar de la circunferencia $\lvert t\rvert=1$, que cruza el corte de $t^{-\nu-1}$, se usa el lazo de Hankel.

**Teorema 13.24** (integral de Schläfli). Para $x>0$ y $\nu\in\mathbb R$, con el lazo $H$ del [Teorema 13.4](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-hankel),

$$
J_\nu(x)=\frac1{2\pi i}\int_He^{\frac x2\left(t-\frac1t\right)}\,t^{-\nu-1}\,dt=\frac1{2\pi i}\int_{\infty-\pi i}^{\infty+\pi i}e^{x\operatorname{senh}w-\nu w}\,dw .\tag{13.10}
$$

La segunda integral es la primera con $t=e^w$: el camino viene de $+\infty$ por la recta $\operatorname{Im}w=-\pi$, sube por un segmento vertical y vuelve a $+\infty$ por la recta $\operatorname{Im}w=+\pi$.

**Demostración · [Teorema 13.24](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-schlafli).** Se desarrolla $e^{-x/(2t)}=\sum_k\frac{(-x/2)^k}{k!}t^{-k}$: sobre $H$ (con la parte circular de radio $1$) $\lvert t^{-k}\rvert\le1$ y $e^{\frac x2t}$ decae como $e^{-\frac x2s}$ en los bordes, así que la serie está dominada por $e^{x/2}$ y puede integrarse término a término. Cada término es $\frac{(-x/2)^k}{k!}\frac1{2\pi i}\int_He^{\frac x2t}t^{-\nu-k-1}dt$ y, con $s=\frac x2t$ (escalamiento positivo, $H$ queda igual), $\frac1{2\pi i}\int_He^{\frac x2t}t^{-\nu-k-1}dt=\bigl(\frac x2\bigr)^{\nu+k}\frac1{2\pi i}\int_He^ss^{-(\nu+k+1)}ds=\frac{(x/2)^{\nu+k}}{\Gamma(\nu+k+1)}$ por [(13.2)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-hankel). La suma es [(13.9)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-serie-bessel). Para la segunda igualdad, $t=e^w$, $dt=e^wdw$, $t^{-\nu-1}=e^{-(\nu+1)w}$ y $\frac x2(t-1/t)=x\operatorname{senh}w$; el borde de abajo del lazo ($\arg t=-\pi$) es la recta $\operatorname{Im}w=-\pi$, el círculo es el segmento vertical y el borde de arriba, $\operatorname{Im}w=+\pi$. $\blacksquare$

∎

*Diagrama: **Tres contornos en el plano $w$.** El fondo muestra dónde decae $e^{x\operatorname{senh}w-\nu w}$ (verde) y dónde crece (naranja). Hacia $+\infty$ decae en las franjas con $\lvert\operatorname{Im}w\rvert\in(\pi/2,3\pi/2)$ y hacia $-\infty$ en $\lvert\operatorname{Im}w\rvert<\pi/2$. Los contornos de $J_\nu$, $H^{(1)}_\nu$ y $H^{(2)}_\nu$ empiezan y terminan en el verde, y su tramo vertical se puede mover sin cambiar el valor.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-diagrama-7))

> **Laboratorio interactivo: Deforma el contorno de la integral de Hankel y mira que el valor de la función no cambia**
>
> Elige el contorno ($J_\nu$, $H^{(1)}_\nu$ o $H^{(2)}_\nu$), mueve el tramo vertical (el deslizador de $c$, o arrástralo en el plano) y la altura $h$ de los brazos. Las barras muestran lo que aporta cada tramo y el total frente al valor de referencia. Con $\nu=0$, $x=1$ el total es $J_0(1)=0{,}765198$ en cualquier posición. Con $x$ grande y $c$ lejos de $0$ los tramos se vuelven enormes y se cancelan: el valor no cambia pero el cálculo se complica.
>
> El integrando es e^x senh w − νw. En verde decae, en naranja crece: el contorno debe empezar y terminar en el verde. Arrastra el tramo vertical o cambia la altura de los brazos: cada tramo cambia, el total no.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-lab-4

Moverse por el plano $w$ tiene un sentido concreto en la variable $t$: el tramo vertical en $\operatorname{Re}w=c$ es la circunferencia $\lvert t\rvert=e^c$ y mover $c$ cambia el radio del lazo; mover la altura $h$ de los brazos los inclina respecto del semieje negativo. Y la ecuación de Bessel sale de la misma integral, sin Frobenius, porque el integrando cumple una identidad exacta.

**Teorema 13.25** (la ecuación de Bessel). Para $x>0$, $y=J_\nu$ cumple $x^2y''+xy'+(x^2-\nu^2)y=0$.

**Demostración · [Teorema 13.25](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-ecuacion-bessel).** Sea $E=e^{\frac x2(t-1/t)}$ y $\Phi=E\,t^{-\nu-1}$. Derivando, $\partial_xE=\frac12(t-\frac1t)E$ y $\partial_x^2E=\frac14(t-\frac1t)^2E$, de donde

$$
\bigl(x^2\partial_x^2+x\partial_x+x^2-\nu^2\bigr)\Phi=t^{-\nu-1}E\Bigl[\tfrac{x^2}4\bigl(t+\tfrac1t\bigr)^2+\tfrac x2\bigl(t-\tfrac1t\bigr)-\nu^2\Bigr]
$$

(se usa $\frac{x^2}4(t-\frac1t)^2+x^2=\frac{x^2}4(t+\frac1t)^2$). Por otro lado, con $a=\frac x2(t+\frac1t)$, $\ \frac d{dt}\bigl[E\,t^{-\nu}(a+\nu)\bigr]=t^{-\nu-1}E\,(a-\nu)(a+\nu)+t^{-\nu}E\,\frac x2(1-t^{-2})$, que es el mismo corchete, pues $(a-\nu)(a+\nu)=a^2-\nu^2$ y $t^{-\nu}\frac x2(1-t^{-2})=t^{-\nu-1}\frac x2(t-\frac1t)$. Entonces $x^2J_\nu''+xJ_\nu'+(x^2-\nu^2)J_\nu=\frac1{2\pi i}\int_H\frac d{dt}\bigl[E\,t^{-\nu}(a+\nu)\bigr]dt$, que vale la diferencia de los extremos del lazo, ambos en $-\infty$, donde $\lvert E\rvert=e^{-\frac x2(s-1/s)}\to0$. (Derivar bajo la integral es el [Teorema 13.1](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-parametro).) $\blacksquare$

∎

> **En la práctica.** **Dónde viven las funciones de Bessel.** En `scipy.special.jv` (y `yv`, `hankel1`), que usan las rutinas Fortran de la biblioteca AMOS (nombre de su autor, D. E. Amos: un paquete clásico para funciones de Bessel de argumento complejo); en `mpmath.besselj`, con precisión arbitraria y argumento complejo. Aparecen en los modos de un tambor circular y de una **guía de onda** (*waveguide*, un tubo que conduce ondas) cilíndrica, en las fibras ópticas (los modos de una **fibra de índice escalonado**, *step-index fiber*, con un núcleo uniforme rodeado de un revestimiento, son ceros de $J_\nu$) y en el filtrado de señales (la **ventana de Kaiser**, *Kaiser window*, una ventana que suaviza los bordes de un trozo de señal antes de analizarlo, usa la función de Bessel modificada $I_0$). La ecuación hipergeométrica y la confluente están en `mpmath.hyp2f1` y `hyp1f1`. Para invertir Laplace con residuos en la práctica, `scipy.signal.residue` da los residuos $r_k$ y los polos $p_k$ de una $F$ racional y $f(t)=\sum r_ke^{p_kt}$ (con $\frac1{(s+1)(s+2)}$ da $r=(1,-1)$ en los polos $(-1,-2)$).

### Práctica (en la terminal): Compara scipy.special.jv con su representación integral

Vas a calcular $J_n(x)$ con la integral de Bessel $\frac1\pi\int_0^\pi\cos(n\tau-x\operatorname{sen}\tau)d\tau$ y, para orden no entero, con la fórmula de Schläfli de la [Teorema 13.24](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-schlafli) (cuya segunda integral es una cola), y a compararlas con `scipy.special.jv` usando `scipy.integrate.quad`. Trabaja en la carpeta `compleja` del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), con el entorno activado:

```
# Windows
cd $HOME\compleja
.venv\Scripts\activate

# macOS y Linux
cd ~/compleja
source .venv/bin/activate
```

1. Guarda este programa como `bessel_integral.py` y ejecútalo con `python bessel_integral.py`.

```
"""Compara scipy.special.jv con su representación integral, calculada con scipy.integrate.quad.

Uso: python bessel_integral.py
"""
import warnings

import matplotlib.pyplot as plt
import numpy as np
from scipy import integrate, special

def j_entero(n, x):
    """J_n(x) = (1/π) ∫_0^π cos(nθ − x sen θ) dθ, solo para n entero."""
    valor, _ = integrate.quad(lambda t: np.cos(n * t - x * np.sin(t)), 0, np.pi, limit=200)
    return valor / np.pi

def j_schlafli(nu, x):
    """Cualquier ν real y x > 0: la integral anterior menos una cola que sale del contorno de Schläfli,
    J_ν(x) = (1/π) ∫_0^π cos(νθ − x sen θ) dθ − (sen νπ / π) ∫_0^∞ e^(−x senh t − νt) dt."""
    a, _ = integrate.quad(lambda t: np.cos(nu * t - x * np.sin(t)), 0, np.pi, limit=200)
    tmax = np.arcsinh(60 / x) + 2  # más allá, e^(−x senh t) ya es menor que 1e-26
    b, _ = integrate.quad(lambda t: np.exp(-x * np.sinh(t) - nu * t), 0, tmax, limit=200)
    return a / np.pi - np.sin(nu * np.pi) / np.pi * b

print("Orden entero: |integral de Bessel − jv|")
print("   x      n=0        n=1        n=2        n=5")
xs = [1, 10, 50, 100, 500, 1000, 5000]
with warnings.catch_warnings(record=True) as avisos:
    warnings.simplefilter("always", integrate.IntegrationWarning)
    for x in xs:
        errs = [abs(j_entero(n, x) - special.jv(n, x)) for n in (0, 1, 2, 5)]
        print(f"{x:5d}  " + "  ".join(f"{e:9.2e}" for e in errs))
print(f"quad avisó {len(avisos)} veces que no alcanzó la tolerancia")

print("\nOrden no entero con la fórmula de Schläfli (ν = 0.5, 2.5, −1.5):")
print("   x     J_0.5 (quad)    jv         error")
for x in [0.5, 5, 20, 50]:
    q = j_schlafli(0.5, x)
    print(f"{x:5.1f}  {q: .10f}  {special.jv(0.5, x): .10f}  {abs(q - special.jv(0.5, x)):.1e}")
for nu in (2.5, -1.5):
    e = max(abs(j_schlafli(nu, x) - special.jv(nu, x)) for x in (0.5, 3, 10, 30))
    print(f"ν = {nu}: mayor error en x = 0.5, 3, 10, 30: {e:.1e}")
print("\nJ_{1/2}(x) = sqrt(2/(πx)) sen x  en x = 5:", np.sqrt(2 / (np.pi * 5)) * np.sin(5), special.jv(0.5, 5))

warnings.simplefilter("ignore")  # el gráfico llega a x donde quad avisa; ya se contó arriba
xx = np.logspace(0, 3.7, 40)
plt.loglog(xx, [max(abs(j_entero(0, x) - special.jv(0, x)), 1e-17) for x in xx], "o-", label="n = 0")
plt.loglog(xx, [max(abs(j_entero(5, x) - special.jv(5, x)), 1e-17) for x in xx], "s-", label="n = 5")
plt.xlabel("x")
plt.ylabel("|integral − jv|")
plt.legend()
plt.savefig("bessel_integral.png")
plt.show()
```

2. En esta máquina, con el programa tal como está, la salida fue:

```
Orden entero: |integral de Bessel − jv|
   x      n=0        n=1        n=2        n=5
    1   1.11e-16   1.67e-16   2.78e-17   1.06e-16
   10   1.11e-16   6.94e-18   0.00e+00   0.00e+00
   50   6.94e-17   6.66e-16   5.90e-16   1.94e-16
  100   3.16e-16   1.11e-16   3.85e-16   6.25e-16
  500   8.95e-16   4.51e-17   1.35e-15   1.13e-15
 1000   4.51e-16   1.94e-15   1.03e-15   3.62e-16
 5000   2.73e-02   3.36e-03   3.07e-02   1.73e-03
quad avisó 4 veces que no alcanzó la tolerancia

Orden no entero con la fórmula de Schläfli (ν = 0.5, 2.5, −1.5):
   x     J_0.5 (quad)    jv         error
  0.5   0.5409737899   0.5409737899  5.6e-16
  5.0  -0.3421679848  -0.3421679848  1.4e-15
 20.0   0.1628807639   0.1628807639  1.3e-15
 50.0  -0.0296058319  -0.0296058319  3.3e-16
ν = 2.5: mayor error en x = 0.5, 3, 10, 30: 8.9e-16
ν = -1.5: mayor error en x = 0.5, 3, 10, 30: 8.9e-16

J_{1/2}(x) = sqrt(2/(πx)) sen x  en x = 5: -0.3421679847981618 -0.3421679847981631
```

3. Cambia `limit=200` por `limit=2000` en `j_entero`, vuelve a correrlo y mira la fila $x=5000$.

**Qué observar:** la integral y `jv` coinciden a la precisión de la máquina (del orden de $10^{-15}$) para todos los órdenes y hasta $x=1000$, con la integral de Bessel para enteros y con la de Schläfli para $\nu=\tfrac12,\ 2{,}5$ y $-1{,}5$ (la cola hace falta cuando $\sin\nu\pi\ne0$). Desde $x\approx2000$ el integrando oscila demasiado para los $200$ subintervalos de `quad`: en $x=5000$ el error ya es de $10^{-2}$ y `quad` lo avisa. Subir `limit` a $2000$ lo corrige; `jv` no sufre ese problema porque no integra, sino que usa series y expansiones asintóticas según el tamaño de $x$. La última línea confirma $J_{1/2}(x)=\sqrt{2/(\pi x)}\operatorname{sen}x$ del [Ejemplo 13.23](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-ej-semi).

## Soluciones de segunda y tercera clase

> **Imagínalo así.** La ecuación de Bessel es de segundo orden y necesita dos soluciones independientes, como un resorte necesita posición y velocidad. $J_\nu$ es una; ¿cuál es la otra? Si $\nu$ no es entero, $J_{-\nu}$ sirve. Si $\nu$ es entero, $J_{-n}=\pm J_n$ no aporta nada nuevo, y hace falta una solución distinta, que se va al infinito en el origen: la función de Neumann.

Para $\nu\notin\mathbb Z$ las dos series $J_\nu$ y $J_{-\nu}$ resuelven la ecuación y son independientes: cerca de $0$, $J_\nu(x)\sim\frac{(x/2)^\nu}{\Gamma(\nu+1)}$ y $J_{-\nu}(x)\sim\frac{(x/2)^{-\nu}}{\Gamma(1-\nu)}$ tienen órdenes distintos y coeficientes no nulos (ejercicio 7). Para $\nu=n$ entero $J_{-n}=(-1)^nJ_n$ (el [Teorema 13.3](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-generatriz)), así que se necesita una segunda. Se define para $\nu\notin\mathbb Z$ y se pasa al límite.

**Definición 13.26** (funciones de Neumann y de Hankel). La **función de Neumann** (*Neumann function*, de segunda clase) es

$$
Y_\nu(x)=\frac{J_\nu(x)\cos\nu\pi-J_{-\nu}(x)}{\operatorname{sen}\nu\pi}\quad(\nu\notin\mathbb Z),\qquad Y_n=\lim_{\nu\to n}Y_\nu ,
$$

y las **funciones de Hankel** (*Hankel functions*, de tercera clase) son

$$
H^{(1)}_\nu=J_\nu+iY_\nu,\qquad H^{(2)}_\nu=J_\nu-iY_\nu .
$$

Todas resuelven la ecuación de Bessel, y $J_\nu$, $Y_\nu$ son independientes para todo $\nu$ real (su **wronskiano**, *Wronskian*, el determinante $J_\nu Y_\nu'-J_\nu'Y_\nu$ que mide si dos soluciones son independientes, vale $2/(\pi x)$, que no se anula).

Para $\nu=0$ el límite introduce un logaritmo: $Y_0(x)=\frac2\pi\bigl(\ln\frac x2+\gamma\bigr)J_0(x)+\cdots$, con $\gamma$ la constante de Euler-Mascheroni, así que $Y_0(x)\to-\infty$ cuando $x\to0^+$ (con $x=0{,}01$; $0{,}1$; $1$ vale $-3{,}005456$; $-1{,}534239$; $0{,}088257$). Es la razón de que $J$ describe lo que es finito en el centro de un tambor y $Y$, lo que no.

El nombre «tercera clase» tiene una razón en el plano $w$ del [Teorema 13.24](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-schlafli). Los dos contornos que empiezan en $-\infty$ dan, justamente, las funciones de Hankel.

**Teorema 13.27** (integrales de Hankel). Para $x>0$ y $\nu\in\mathbb R$,

$$
H^{(1)}_\nu(x)=\frac1{\pi i}\int_{-\infty}^{\infty+\pi i}e^{x\operatorname{senh}w-\nu w}dw,\qquad H^{(2)}_\nu(x)=-\frac1{\pi i}\int_{-\infty}^{\infty-\pi i}e^{x\operatorname{senh}w-\nu w}dw,\tag{13.11}
$$

donde cada camino viene de $-\infty$ por el eje real y termina en $+\infty$ en la franja de altura $\pm\pi$. Además $J_\nu=\frac12\bigl(H^{(1)}_\nu+H^{(2)}_\nu\bigr)$.

**Demostración · [Teorema 13.27](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-hankel-int).** Sean $I_1$ e $I_2$ las dos integrales del enunciado. Con $x>0$ el integrando decae en $-\infty$ sobre el eje real y en $+\infty$ en las franjas de altura $\pm\pi$ (diagrama 7). Se calcula $I_1$ por tramos: el eje real de $-\infty$ a $0$ (con $w=-t$), el segmento $w=i\theta$, $0\le\theta\le\pi$, y la recta $w=t+i\pi$, $t\ge0$, donde $\operatorname{senh}(t+i\pi)=-\operatorname{senh}t$. Con

$$
A=\tfrac1\pi\!\int_0^\pi\!\cos(\nu\theta-x\operatorname{sen}\theta)d\theta,\ B=\tfrac1\pi\!\int_0^\pi\!\operatorname{sen}(x\operatorname{sen}\theta-\nu\theta)d\theta,\ P=\!\int_0^\infty\!e^{\nu t-x\operatorname{senh}t}dt,\ Q=\!\int_0^\infty\!e^{-\nu t-x\operatorname{senh}t}dt
$$

queda $I_1=A+iB-\frac i\pi\bigl(P+e^{-i\nu\pi}Q\bigr)$, y $I_2=\overline{I_1}$ (con $x,\nu$ reales). Por otro lado, el camino de $\infty-\pi i$ a $-\infty$ seguido de $-\infty$ a $\infty+\pi i$ se deforma al de $J_\nu$ del [Teorema 13.24](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#vc13-schlafli) (los tramos sobre el eje real se cancelan y el resto son los tramos verticales y los brazos; por Cauchy el valor no cambia), luego $J_\nu=\frac12(I_1+I_2)=A-\frac{\operatorname{sen}\nu\pi}\pi Q$. Esto es la fórmula con cola de la práctica. La fórmula análoga de Neumann, $Y_\nu(x)=B-\frac1\pi\bigl(P+\cos\nu\pi\,Q\bigr)$ (DLMF §10.9), da $J_\nu+iY_\nu=I_1$, es decir $I_1=H^{(1)}_\nu$; y $I_2=\overline{I_1}=H^{(2)}_\nu$. $\blacksquare$

∎

La de Neumann se toma de la DLMF §10.9 y se verifica: con $\nu=0{,}7$, $x=3$, ambos lados de [(13.11)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-hankel-int) dan $0{,}187887+0{,}423602\,i$.

> **Laboratorio interactivo: Lado a lado, J, Y y |H| de Hankel: mira las dos primeras como partes de la tercera y su módulo decaer como 1/√x**
>
> Mueve $\nu$ y $x$. A la izquierda, $J_\nu$ y $Y_\nu$ sobre el eje real con la envolvente; a la derecha, el punto $H^{(1)}_\nu(x)=J_\nu(x)+iY_\nu(x)$ en el plano, con el recorrido que ha hecho desde $x=0{,}5$: una espiral que se cierra hacia el origen. Con $\nu=0$ y $x=10$ la lectura da $\lvert H\rvert=0{,}252158$ contra $\sqrt{2/(10\pi)}=0{,}252313$. Compara el cociente $\lvert H\rvert/\sqrt{2/(\pi x)}$ para $\nu$ pequeño y grande.
>
> A la izquierda, J_ν y Y_ν sobre la recta real. A la derecha, el punto H⁽¹⁾_ν(x) = J_ν(x) + i Y_ν(x) en el plano: su parte real es la primera curva y la imaginaria la segunda. Mueve x y mira cómo el punto recorre una espiral; su distancia al origen es |H|.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-lab-5

*Diagrama: **$J_0$ en el plano complejo.** Coloreado de dominio de $J_0(z)$ en $[-12,12]\times[-6,6]$. Es entera y par: los ceros reales $\pm2{,}404826$; $\pm5{,}520078$; $\pm8{,}653728$ son puntos donde los colores dan una vuelta antihoraria. En la dirección imaginaria el módulo crece sin cota: $J_0(5i)=I_0(5)=27{,}2399$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-diagrama-8))

Para $x$ grande, el [cap. 14](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html) deduce con el método del punto de silla que $H^{(1)}_\nu(x)\sim\sqrt{\frac2{\pi x}}\,e^{i(x-\nu\pi/2-\pi/4)}$. Tomando partes real e imaginaria, $J$ y $Y$ son dos oscilaciones desfasadas un cuarto de ciclo bajo una misma envolvente $1/\sqrt x$, y $\lvert H^{(1)}_\nu\rvert\sim\sqrt{2/(\pi x)}$.

*Diagrama: **$J_0$, $Y_0$ y la espiral de $H^{(1)}_0$.** A la izquierda, $J_0(x)$ y $Y_0(x)$ con su envolvente $\pm\sqrt{2/(\pi x)}$; $Y_0\to-\infty$ en $0$. A la derecha, $H^{(1)}_0(x)=J_0+iY_0$ en el plano para $x\in[0{,}6;20]$: una espiral que se cierra hacia el origen; en $x=1$ vale $0{,}765198+0{,}088257\,i$ y en $x=10$ su módulo es $0{,}252158$, cerca del radio punteado $0{,}252313$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-diagrama-9))

*Diagrama: **Qué se deduce de qué.** Tres columnas. En azul, las hipergeométricas: la beta da la integral de Euler (continuación de ${}_2F_1$), la confluencia da la de Kummer, y de ella la serie de Bessel. En verde, Bessel: el lazo de Hankel hace entera a $1/\Gamma$, y con él la integral de Schläfli, la serie, la ecuación y las funciones de Neumann y de Hankel. En naranja, Laplace: residuos y Jordan dan la inversión, la posición de los polos da la estabilidad y el lazo de Hankel da la inversa de $s^{-z}$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#13-diagrama-10))

## Ejercicios

**Ejercicio 13.1** ★☆☆. Calcula $B(2,3)$ y $B(\tfrac12,\tfrac32)$ con la función Γ, y $\int_0^1t(1-t)^2dt$ directamente.

**Pista.** Usa $B(a,b)=\Gamma(a)\Gamma(b)/\Gamma(a+b)$ con $\Gamma(\tfrac32)=\tfrac12\sqrt\pi$.

**Solución.** $B(2,3)=\frac{1!\,2!}{4!}=\frac1{12}$, y la integral directa $\int_0^1(t-2t^2+t^3)dt=\frac12-\frac23+\frac14=\frac1{12}$. $B(\tfrac12,\tfrac32)=\frac{\sqrt\pi\cdot\frac12\sqrt\pi}{\Gamma(2)}=\frac\pi2=1{,}570796$.

**Ejercicio 13.2** ★☆☆. Invierte $F(s)=\dfrac{s+3}{(s+1)(s+2)}$ y $F(s)=\dfrac1{(s+1)^2(s+2)}$ con residuos.

**Pista.** Calcula los residuos de $F(s)e^{st}$ en cada polo; en un polo doble es la derivada de $e^{st}/(s+2)$.

**Solución.** Para la primera, residuos $\frac{2e^{-t}}{1}=2e^{-t}$ en $-1$ y $\frac{e^{-2t}}{-1}=-e^{-2t}$ en $-2$: $f(t)=2e^{-t}-e^{-2t}$. Para la segunda, en $-2$ el residuo es $e^{-2t}$ y en $-1$ (doble) es $\frac d{ds}\frac{e^{st}}{s+2}\big|_{s=-1}=te^{-t}-e^{-t}$: $f(t)=e^{-2t}+te^{-t}-e^{-t}$, con $f(0)=0$ como debe ser, pues $F\sim1/s^3$.

**Ejercicio 13.3** ★★☆. Demuestra que $\displaystyle\sum_{n\in\mathbb Z}J_n(x)^2=1$ para $x$ real y comprueba en $x=1$ que $J_0(1)^2+2\sum_{n\ge1}J_n(1)^2\approx1$.

**Pista.** Para $x$ real, $g_x(e^{i\tau})=e^{ix\operatorname{sen}\tau}$ tiene módulo $1$ y su serie de Fourier tiene coeficientes $J_n(x)$ [(13.1)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-generatriz). Aplica la identidad de Parseval.

**Solución.** Por [(13.1)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-generatriz) con $t=e^{i\tau}$, $e^{ix\operatorname{sen}\tau}=\sum J_n(x)e^{in\tau}$. Por Parseval, $\sum_nJ_n^2=\frac1{2\pi}\int_0^{2\pi}\lvert e^{ix\operatorname{sen}\tau}\rvert^2d\tau=1$ (los $J_n$ son reales). En $x=1$: $J_0=0{,}765198$, $J_1=0{,}440051$, $J_2=0{,}114903$, $J_3=0{,}019563$, $J_4=0{,}002477$: $0{,}585527+2(0{,}193645+0{,}013203+0{,}000383+0{,}000006)\approx1{,}000000$ (hasta el redondeo de la sexta cifra).

**Ejercicio 13.4** ★★☆. Demuestra que $\dfrac d{dz}\,{}_2F_1(a,b;c;z)=\dfrac{ab}c\,{}_2F_1(a+1,b+1;c+1;z)$.

**Pista.** Deriva la serie [(13.4)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-serie2f1) término a término y usa $(a)_{n+1}=a\,(a+1)_n$.

**Solución.** $\frac d{dz}\sum_{n\ge0}\frac{(a)_n(b)_n}{(c)_nn!}z^n=\sum_{n\ge1}\frac{(a)_n(b)_n}{(c)_n(n-1)!}z^{n-1}=\sum_{m\ge0}\frac{(a)_{m+1}(b)_{m+1}}{(c)_{m+1}\,m!}z^m$ y $(a)_{m+1}=a(a+1)_m$, igual para $b$ y $c$: queda $\frac{ab}c\sum\frac{(a+1)_m(b+1)_m}{(c+1)_m\,m!}z^m$. (Se puede derivar término a término por el cap. 4.)

**Ejercicio 13.5** ★★☆. Calcula con residuos la inversa de $F(s)=\dfrac1{s^2+2s+5}$ y comprueba que decae.

**Pista.** Los polos son $-1\pm2i$; suma los dos residuos y usa $e^{i\varphi}-e^{-i\varphi}=2i\operatorname{sen}\varphi$.

**Solución.** Residuos: $\frac{e^{(-1+2i)t}}{4i}$ en $-1+2i$ y $\frac{e^{(-1-2i)t}}{-4i}$ en $-1-2i$. Suman $\frac{e^{-t}}{4i}(e^{2it}-e^{-2it})=\frac12e^{-t}\operatorname{sen}2t$. Decae como $e^{-t}$: los dos polos tienen $\operatorname{Re}s=-1<0$.

**Ejercicio 13.6** ★★☆. Prueba con la serie [(13.9)](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html#eq:vc13-serie-bessel) que $(x^{-\nu}J_\nu)'=-x^{-\nu}J_{\nu+1}$ y deduce $J_{3/2}(x)=\sqrt{\dfrac2{\pi x}}\Bigl(\dfrac{\operatorname{sen}x}x-\cos x\Bigr)$.

**Pista.** $x^{-\nu}J_\nu=\sum\frac{(-1)^kx^{2k}}{2^{\nu+2k}k!\,\Gamma(\nu+k+1)}$; al derivar sale $k\ge1$ y se renombra $k=j+1$ con $\Gamma(\nu+j+2)$. Después, $J_{\nu+1}=\frac\nu xJ_\nu-J_\nu'$ con $\nu=\frac12$.

**Solución.** $(x^{-\nu}J_\nu)'=\sum_{k\ge1}\frac{(-1)^k2k\,x^{2k-1}}{2^{\nu+2k}k!\Gamma(\nu+k+1)}=-x^{-\nu}\sum_{j\ge0}\frac{(-1)^jx^{2j+1+\nu}}{2^{\nu+2j+1}j!\Gamma(\nu+j+2)}=-x^{-\nu}J_{\nu+1}$ (con $k=j+1$ y $\Gamma(\nu+k+1)=\Gamma(\nu+j+2)$). Entonces $J_{\nu+1}=\frac\nu xJ_\nu-J_\nu'$ y, con $J_{1/2}=\sqrt{2/\pi}\,x^{-1/2}\operatorname{sen}x$: $J_{3/2}=\frac1{2x}J_{1/2}-J_{1/2}'=\sqrt{\frac2\pi}\,x^{-1/2}\bigl(\frac{\operatorname{sen}x}x-\cos x\bigr)$. En $x=5$ vale $-0{,}169651$.

**Ejercicio 13.7** ★★☆. Prueba que, si $\nu>0$ no es entero, $J_\nu$ y $J_{-\nu}$ son linealmente independientes.

**Pista.** Mira los límites de $J_\nu(x)$ y de $J_{-\nu}(x)$ cuando $x\to0^+$ con la serie.

**Solución.** $J_\nu(x)\to0$ (como $(x/2)^\nu/\Gamma(\nu+1)$) y $\lvert J_{-\nu}(x)\rvert\to\infty$ (como $(x/2)^{-\nu}/\Gamma(1-\nu)$, con $\Gamma(1-\nu)$ finita y no nula porque $1-\nu\notin\{0,-1,\dots\}$). Si $c_1J_\nu+c_2J_{-\nu}\equiv0$, al dividir entre $J_{-\nu}$ y hacer $x\to0^+$ sale $c_2=0$ y luego $c_1=0$.

## Con la IA

### Prompt para la IA: Ponme a prueba con contornos

```
Dame una integral $\int_\gamma e^{t}t^{-z}\,dt$ con un camino $\gamma$ de tu elección (lazo de Hankel, círculo, semirrecta) y yo diré si el valor depende del camino y por qué. Si me equivoco, dime qué condición de holomorfía o de decaimiento falló, sin darme el resultado.
```

### Prompt para la IA: Revisa mi inversión de Laplace

```
Te voy a pasar una $F(s)$ racional y mi cálculo de $f(t)$ con residuos. Revisa que haya sumado todos los polos, que la recta de Bromwich quede a la derecha de todos, que el orden de cada polo esté bien y que $f(0)$ sea coherente con el grado de $F$. Señala el primer error sin darme la respuesta.
```

## La idea clave

Una función definida como integral de contorno con un parámetro complejo es holomorfa en el parámetro, y deformar el contorno sin cambiar el valor permite estudiarla: la integral de Euler continúa la hipergeométrica al plano menos un corte y su límite da la confluente; la recta de Bromwich se cierra con residuos y devuelve la transformada inversa; y el lazo de Hankel hace entera a $1/\Gamma$, da la serie y la ecuación de las funciones de Bessel y define las de Neumann y de Hankel. **Escribir una función como integral de contorno permite moverla, extenderla y aproximarla deformando el camino.**

## Pruébate

### Pruébate

- **¿Cuándo es holomorfa una integral $\int\varphi(t,z)\,dt$ en $z$?**
  Respuesta: Cuando $\varphi(t,\cdot)$ es holomorfa para cada $t$ y el integrando está dominado, localmente en $z$, por una función integrable de $t$.
- **¿Qué dice la integral de Euler de ${}_2F_1$ y qué gana sobre la serie?**
  Respuesta: Que ${}_2F_1(a,b;c;z)=\frac{\Gamma(c)}{\Gamma(b)\Gamma(c-b)}\int_0^1t^{b-1}(1-t)^{c-b-1}(1-zt)^{-a}dt$ y que la integral continúa la función al plano menos $[1,\infty)$, donde la serie solo vale en $\lvert z\rvert<1$.
- **¿Cuándo se corta la serie hipergeométrica en un polinomio?**
  Respuesta: Cuando $a$ o $b$ es un entero $\le0$: $(a)_n=0$ para $n$ grande.
- **¿Qué suma el teorema de inversión de Laplace y por qué desaparece el arco?**
  Respuesta: Los residuos de $F(s)e^{st}$ en los polos a la izquierda de la recta; el arco desaparece por el lema de Jordan si $F\to0$ en él (con $t>0$).
- **¿De qué contorno sale la serie de $J_\nu$?**
  Respuesta: Del lazo de Hankel con $e^{\frac x2(t-1/t)}t^{-\nu-1}$: se desarrolla $e^{-x/(2t)}$ y cada término se evalúa con la fórmula de Hankel de $1/\Gamma$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se resuelve la ecuación de Bessel por el método de Frobenius y por qué aparece un logaritmo para orden entero?
   Pista: busca «Frobenius method Bessel equation indicial equation integer order logarithm».
2. ¿Qué condiciones pide el teorema de inversión de Laplace para que la integral de Bromwich devuelva $f(t)$?
   Pista: busca «Bromwich integral inversion theorem conditions piecewise smooth exponential order».
3. ¿Qué son las funciones de Airy y cómo se relacionan con las de Bessel de orden $\pm\tfrac13$?
   Pista: busca «Airy function Bessel function order 1/3 relation».
4. ¿Cómo se invierte numéricamente una transformada de Laplace que no es racional, con el algoritmo de Talbot?
   Pista: busca «Talbot contour numerical inverse Laplace transform mpmath invertlaplace».
5. ¿Cómo aparecen los ceros de $J_0$ en las frecuencias de un tambor circular?
   Pista: busca «vibrating circular membrane Bessel zeros normal modes».

## Para saber más

### Para saber más

- [Hypergeometric function](https://en.wikipedia.org/wiki/Hypergeometric_function) · definición, integral de Euler y casos particulares, en inglés
- [Bessel function](https://en.wikipedia.org/wiki/Bessel_function) · las tres clases, sus representaciones integrales y sus ceros, en inglés
- [Hankel contour](https://en.wikipedia.org/wiki/Hankel_contour) · el lazo y las funciones que define, en inglés
- [Inverse Laplace transform](https://en.wikipedia.org/wiki/Inverse_Laplace_transform) · la integral de Bromwich y el cálculo con residuos, en inglés
- [DLMF, capítulo 10: Bessel Functions](https://dlmf.nist.gov/10) · el manual de referencia, con todas las representaciones integrales, en inglés
- [DLMF, capítulo 15: Hypergeometric Function](https://dlmf.nist.gov/15) · {}_2F_1 y sus transformaciones, en inglés
- [scipy.special.jv](https://docs.scipy.org/doc/scipy/reference/generated/scipy.special.jv.html) · la función de Bessel de orden real en SciPy, en inglés

---

# Series asintóticas y el método del descenso más rápido

*Una serie asintótica (asymptotic series) puede divergir para todo valor de la variable y, aun así, dar una aproximación mejor que muchas series convergentes: su error baja cuando la variable crece, no cuando se suman más términos. Este capítulo muestra por qué conviene detener la suma en el término más pequeño, y cómo se obtienen estas series desde una integral: el método de Laplace (Laplace's method) para integrales reales, que lee el resultado en el máximo del integrando, y el método del punto de silla (saddle-point method) o del descenso más rápido (steepest descent), que lleva la misma idea al plano complejo con el teorema de Cauchy. Con ellos se deducen el primer término de la fórmula de Stirling para Γ(z) y el de las funciones de Bessel, de Neumann y de Hankel (los términos siguientes se enuncian con su referencia), y se explica el fenómeno de Stokes: un término exponencialmente pequeño que se enciende al cruzar ciertas rectas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html.

El material de Matemática está en proceso de curado: puede tener errores.

Las series de Taylor ([cap. 4](https://aaramirez.github.io/mate-variable-compleja/04-series-de-potencias-complejas.html)) y de Laurent ([cap. 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html)) dicen cómo se parece una función a su serie cerca de un punto. Aquí la pregunta es qué hace $f(z)$ cuando $\lvert z\rvert$ (o un parámetro $\lambda$) se vuelve enorme: la de $n!$ para $n$ grande o la de las ondas de Bessel lejos de la fuente. La función gamma, su continuación y su ecuación funcional son del [cap. 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html); las funciones de Bessel y de Hankel y su representación integral son del [cap. 13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html): aquí se enuncian y se usan.

Las figuras y los laboratorios con coloreado de dominio usan la convención del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html#el-coloreado-de-dominio-como-se-ve-una-funcion-de-en): tono = argumento de $f(z)$, brillo en anillos = módulo.

## Series asintóticas: divergentes y útiles

> **Imagínalo así.** Una receta de ajuste fino: cada corrección es más pequeña que la anterior y acerca el resultado, pero las últimas amplifican el ruido de tus medidas. Hay un punto en que seguir corrigiendo empeora todo. Una serie asintótica es así: mientras $x$ es grande, cada término acerca la suma al valor verdadero, y hay un momento en que los términos vuelven a crecer y conviene detenerse. Lo que mejora sin parar es $x$, no el número de términos.

La definición es de Poincaré. Se escribe para $x$ real positivo; el caso complejo cambia $x$ por $z$ en un sector.

**Definición 14.1** (serie asintótica). Sea $f$ definida para $x>R$. La serie formal $\sum_{n\ge0}a_nx^{-n}$ es un **desarrollo asintótico** (*asymptotic expansion*) de $f$, y se escribe $f(x)\sim\sum_{n\ge0}a_nx^{-n}$ cuando $x\to\infty$, si para cada $N\ge0$

$$
x^N\Big(f(x)-\sum_{n=0}^{N}a_nx^{-n}\Big)\longrightarrow0\qquad(x\to\infty).\tag{14.1}
$$

Es decir, el error de cada suma parcial $S_N=\sum_{n=0}^Na_nx^{-n}$ es más pequeño que su último término cuando $x$ es grande. La serie puede no converger para ningún $x$.

La diferencia con una serie convergente es qué se hace crecer. En una serie de Taylor se fija $x$ y se suman más términos ($N\to\infty$). En una asintótica se fija $N$ y se agranda $x$.

**Proposición 14.2** (unicidad). Si $f\sim\sum a_nx^{-n}$ y $f\sim\sum b_nx^{-n}$, entonces $a_n=b_n$ para todo $n$. Los desarrollos asintóticos se suman y se multiplican como series formales, y se integran término a término.

**Demostración · [Proposición 14.2](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#vc14-unicidad).** Sea $m$ el primer índice con $a_m\ne b_m$ y $d_m$ su diferencia. Por [(14.1)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-def), $x^m(f-S_m^a)\to0$ y $x^m(f-S_m^b)\to0$; al restar, $x^m(S_m^b-S_m^a)\to0$. Pero los términos de orden menor que $m$ coinciden, y entonces esa diferencia vale $-d_m$, constante y no nula: contradicción. Las demás afirmaciones son cuentas con $o(x^{-N})$ (ejercicio 3). $\blacksquare$

∎

Una serie no determina su función: la deja **salvo términos más pequeños que cualquier potencia**. Como $e^{-x}$ es menor que toda potencia de $1/x$, $f$ y $f+e^{-x}$ comparten todos los coeficientes. Ese «resto invisible» es el protagonista de la última sección.

### Un ejemplo completo

La **integral exponencial** (*exponential integral*) es $E_1(x)=\int_x^\infty e^{-t}\,dt/t$ (en SciPy, `scipy.special.exp1`). Con $t=x+s$ y $g(x)=x\,e^{x}E_1(x)$,

$$
g(x)=\int_0^\infty\frac{e^{-s}}{1+s/x}\,ds .\tag{14.2}
$$

**Proposición 14.3** (el resto de la serie de $g$). Para $x>0$ y $N\ge0$,

$$
g(x)=\sum_{n=0}^{N}(-1)^n\frac{n!}{x^n}+R_N(x),\qquad R_N(x)=\frac{(-1)^{N+1}}{x^{N+1}}\int_0^\infty\frac{e^{-s}s^{N+1}}{1+s/x}\,ds,\tag{14.3}
$$

y $R_N$ tiene el signo de $(-1)^{N+1}$ y cumple $0<\lvert R_N(x)\rvert<(N+1)!/x^{N+1}$: **el resto tiene el signo del primer término omitido y es menor que él**. En particular $g(x)\sim\sum(-1)^nn!\,x^{-n}$, y esa serie **diverge** para todo $x$.

**Demostración · [Proposición 14.3](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#vc14-resto-g).** Para $u>-1$ vale la identidad

$$
\frac1{1+u}=\sum_{n=0}^N(-u)^n+\frac{(-u)^{N+1}}{1+u}.
$$

Con $u=s/x$, se integra contra $e^{-s}$ y se usa $\int_0^\infty e^{-s}s^n\,ds=n!$: sale [(14.3)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-resto). Como $0<1/(1+s/x)<1$,

$$
0<(-1)^{N+1}R_N<x^{-N-1}\int_0^\infty e^{-s}s^{N+1}ds=(N+1)!/x^{N+1}.
$$

Entonces $x^N\lvert R_N\rvert<(N+1)!/x\to0$: se cumple [(14.1)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-def). La divergencia es el criterio del cociente (*ratio test*): $\lvert a_{n+1}/a_n\rvert=(n+1)/x\to\infty$. $\blacksquare$

∎

*Diagrama: **Convergente frente a asintótica.** A la izquierda, con $x=10$ fijo y $N$ creciente, el error de la serie convergente baja siempre y el de la asintótica baja hasta $N=9$ y luego sube. A la derecha, con $N=3$ fijo y $x$ creciente, la asintótica mejora como una potencia de $1/x$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-diagrama-1))

Una convergente puede ser peor que una divergente. La serie convergente de $E_1$ (con $\gamma$ la constante de Euler) es

$$
E_1(x)=-\gamma-\ln x-\sum_{k\ge1}\frac{(-x)^k}{k\,k!},
$$

y converge para todo $x$, pero en $x=50$ su término mayor es de $5{,}96\cdot10^{18}$ y en **doble precisión** (*double precision*, unas 16 cifras decimales) la suma pierde todas sus cifras. La divergente de $g$ da en $x=50$ un error menor que $3{,}42\cdot10^{-21}$.

## Truncar en el término óptimo

> **Imagínalo así.** Subes una escalera cuyos escalones bajan y, pasado el del medio, vuelven a subir. Te detienes cuando el siguiente te alejaría. En la serie de $g$ los escalones son los términos $n!/x^n$: decrecen hasta $n\approx x$ y después crecen.

Sea $t_n=n!/x^n$. Como $t_{n+1}/t_n=(n+1)/x$, los términos bajan mientras $n+1<x$ y suben después; el más pequeño es $t_m$ con $m=\lfloor x\rfloor$. Por la proposición del resto, truncar la suma justo antes de él da un error menor que $t_m$. No se puede hacer mucho mejor, y hay una razón exacta:

**Proposición 14.4** (dos restos seguidos suman el término intermedio). Para $N\ge1$,

$$
\lvert R_{N-1}(x)\rvert+\lvert R_N(x)\rvert=t_N=N!/x^N.
$$

**Demostración · [Proposición 14.4](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#vc14-dos-restos).** Como $g=S_{N-1}+R_{N-1}=S_N+R_N$ y $S_N-S_{N-1}=(-1)^Nt_N$, se tiene $R_{N-1}-R_N=(-1)^Nt_N$. Por la proposición del resto, $(-1)^NR_{N-1}>0$ y $(-1)^{N+1}R_N>0$: tienen signos opuestos, y la resta de dos números de signos opuestos suma sus módulos. $\blacksquare$

∎

Con $N=m$, un resto de los dos vale a lo sumo $t_m/2$, y cerca del mínimo ambos valen casi $t_m/2$. Por la fórmula de Stirling de la sección 6, $t_m\approx\sqrt{2\pi x}\,e^{-x}$: **el mejor error posible con esta serie es exponencialmente pequeño, pero no es cero**. Las cifras (con $S_N$ la suma de $n=0$ a $N$):

| $x$ | mejor $N$ | error mínimo | término más chico $t_{\lfloor x\rfloor}$ |
|---|---|---|---|
| 2 | 1 | $0{,}2227$ | $0{,}5$ |
| 5 | 4 | $1{,}83\cdot10^{-2}$ | $3{,}84\cdot10^{-2}$ |
| 10 | 9 | $1{,}77\cdot10^{-4}$ | $3{,}63\cdot10^{-4}$ |
| 20 | 19 | $1{,}15\cdot10^{-8}$ | $2{,}32\cdot10^{-8}$ |

En $x=10$ el valor exacto es $g(10)=0{,}915633$. Cinco términos dan $S_4=0{,}9164$ (error $7{,}7\cdot10^{-4}$); con $N=9$ el error baja a $1{,}77\cdot10^{-4}$; con $N=24$ sube a $0{,}44$, peor que con un solo término. En $x=50$ el término más chico es $50!/50^{50}\approx3{,}42\cdot10^{-21}$.

*Diagrama: **La curva en U.** Error de $S_N$ para $x=5$, $10$ y $20$ contra $N$, en escala logarítmica, con el mínimo marcado ($N=4$, $9$ y $19$) y un recuadro: el error mínimo es del orden de $\sqrt{2\pi x}\,e^{-x}$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-diagrama-2))

> **Laboratorio interactivo: Suma términos de la serie asintótica de la integral exponencial y mira el error bajar hasta un mínimo y luego explotar**
>
> Elige $x$ y el último término $N$ de la suma $S_N=\sum_{n=0}^N(-1)^nn!/x^n$ de $g(x)=x\,e^xE_1(x)$. La gráfica compara el error con el término $n!/x^n$; un círculo verde marca el $N$ óptimo. Arranca en $x=10$, $N=3$ ($S_3=0{,}914$); sube $N$ hasta $9$ (error $1{,}77\cdot10^{-4}$) y sigue hasta $24$ (error $0{,}44$).
>
> La serie es S_N = Σ (−1)ⁿ n!/xⁿ (n de 0 a N) y aproxima g(x) = x·eˣ·E₁(x). Sube N: el error baja mientras los términos bajan, llega a un mínimo cerca de N = x y después sube, porque n!/xⁿ crece sin parar. Cambia x y mira moverse el mínimo y bajar su valor.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-lab-1

> **En la práctica.** **Series que divergen y se usan igual.** Las series perturbativas de la **electrodinámica cuántica** (*quantum electrodynamics*, la teoría que describe la luz y la materia cargada) son asintóticas, no convergentes, y aun así sus primeros términos predicen magnitudes físicas con muchas cifras. Una biblioteca numérica combina una serie convergente para $x$ chico con una asintótica para $x$ grande; la integral exponencial está en `scipy.special.exp1` y en `mpmath.e1`.

## El método de Laplace para integrales reales

> **Imagínalo así.** Al elevar a una potencia enorme gana el mayor: $1{,}1^{100}\approx13\,781$ y $1^{100}=1$. $e^{\lambda h(t)}$ con $\lambda$ grande hace eso con una integral: solo cuenta el entorno del máximo de $h$, y allí la integral vale casi lo mismo que la de una campana de Gauss.

Se estudia $I(\lambda)=\int_a^bg(t)\,e^{\lambda h(t)}\,dt$ cuando $\lambda\to+\infty$.

**Teorema 14.5** (método de Laplace, primer término). Sean $g$ (real o compleja) y $h$ reales y continuas en $(a,b)$, con $-\infty\le a<b\le\infty$, tales que: (i) $h$ tiene un máximo estricto en un punto interior $c$, y para todo $\delta>0$, $\sup_{\lvert t-c\rvert\ge\delta}h<h(c)$; (ii) $h$ es $C^2$ cerca de $c$, con $h''(c)<0$; (iii) $g(c)\ne0$, y $\int_a^b\lvert g\rvert e^{\lambda_0h}\,dt<\infty$ para algún $\lambda_0>0$. Con $A=-h''(c)$,

$$
I(\lambda)\sim g(c)\,e^{\lambda h(c)}\sqrt{\frac{2\pi}{\lambda A}}\qquad(\lambda\to+\infty),\tag{14.4}
$$

es decir, el cociente de los dos lados tiende a $1$.

**Demostración · [Teorema 14.5](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#vc14-laplace).** Se puede suponer $c=0$ y $h(0)=0$ (basta trasladar y sacar el factor $e^{\lambda h(c)}$). **Lejos del máximo.** Fijado $\delta>0$ sea $\eta=-\sup_{\lvert t\rvert\ge\delta}h>0$. Para $\lambda\ge\lambda_0$,

$$
\big\lvert\int_{\lvert t\rvert\ge\delta}g\,e^{\lambda h}\big\rvert\le e^{-(\lambda-\lambda_0)\eta}\int\lvert g\rvert e^{\lambda_0h}=O(e^{-\lambda\eta}),
$$

exponencialmente pequeño frente a $\lambda^{-1/2}$.

**Cerca del máximo.** Dado $\varepsilon\in(0,A/2)$, por la continuidad de $g$ y de $h''$ hay $\delta>0$ con $\lvert g(t)-g(0)\rvert\le\varepsilon\lvert g(0)\rvert$ y $\lvert h(t)+\tfrac A2t^2\rvert\le\tfrac\varepsilon2t^2$ para $\lvert t\rvert\le\delta$ (Taylor). Entonces

$$
-\tfrac{A+\varepsilon}2t^2\le h(t)\le-\tfrac{A-\varepsilon}2t^2.
$$

Con $J_\delta=\int_{-\delta}^{\delta}e^{\lambda h}\,dt$:

$$
\sqrt{\tfrac{2\pi}{\lambda(A+\varepsilon)}}-\tfrac{2e^{-\lambda(A+\varepsilon)\delta^2/2}}{\lambda(A+\varepsilon)\delta}\ \le\ J_\delta\ \le\ \sqrt{\tfrac{2\pi}{\lambda(A-\varepsilon)}},
$$

y

$$
\big\lvert\int_{-\delta}^{\delta}g\,e^{\lambda h}-g(0)J_\delta\big\rvert\le\varepsilon\lvert g(0)\rvert\sqrt{2\pi/(\lambda(A-\varepsilon))}.
$$

Se divide todo por $g(0)\sqrt{2\pi/(\lambda A)}$: las colas y la parte lejana del máximo tienden a $0$, y el cociente queda entre $\sqrt{A/(A+\varepsilon)}-\varepsilon'$ y $\sqrt{A/(A-\varepsilon)}(1+\varepsilon)$ para $\lambda$ grande, con $\varepsilon'\to0$. Como $\varepsilon$ es arbitrario, el cociente tiende a $1$. $\blacksquare$

∎

**Ejemplo 14.6** (el primer término de Stirling). Para $\lambda>0$, $\Gamma(\lambda+1)=\int_0^\infty t^\lambda e^{-t}\,dt$, y con $t=\lambda s$,

$$
\Gamma(\lambda+1)=\lambda^{\lambda+1}\int_0^\infty e^{\lambda(\ln s-s)}\,ds .\tag{14.5}
$$

Aquí $g=1$ y $h(s)=\ln s-s$: $h'(s)=1/s-1$ se anula en $c=1$, $h(1)=-1$, $h''(1)=-1$, así que $A=1$ y por [(14.4)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-laplace) la integral vale $\sim e^{-\lambda}\sqrt{2\pi/\lambda}$. Despejando, $\Gamma(\lambda+1)\sim\sqrt{2\pi\lambda}\,(\lambda/e)^\lambda$, y como $\Gamma(\lambda+1)=\lambda\Gamma(\lambda)$, $\Gamma(\lambda)\sim\sqrt{2\pi/\lambda}\,(\lambda/e)^{\lambda}$.

Qué tan buena es la aproximación se ve en la razón entre la integral de [(14.5)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-gamma-s) (que vale $\Gamma(\lambda+1)/\lambda^{\lambda+1}$) y su primer término:

| $\lambda$ | $\int_0^\infty e^{\lambda(\ln s-s)}ds$ | $\sqrt{2\pi/\lambda}\,e^{-\lambda}$ | razón |
|---|---|---|---|
| 1 | $1$ | $0{,}922137$ | $1{,}084438$ |
| 10 | $3{,}6288\cdot10^{-5}$ | $3{,}5987\cdot10^{-5}$ | $1{,}008365$ |
| 100 | $9{,}3326\cdot10^{-45}$ | $9{,}3248\cdot10^{-45}$ | $1{,}000834$ |

La razón baja hacia $1$ como $1+\frac1{12\lambda}$: de eso se ocupa la sección 5.

*Diagrama: **El integrando de Laplace se vuelve campana.** $e^{\lambda(\ln t-t+1)}$ para $\lambda=1,10,100$ y la gaussiana $e^{-\lambda(t-1)^2/2}$ en trazos: al subir $\lambda$ la campana se estrecha y se confunde con ella. Razones integral/aproximación: $1{,}084438$; $1{,}008365$; $1{,}000834$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-diagrama-3))

Las hipótesis sirven. Si $h''(c)=0$ (por ejemplo $h=-t^4$) el ancho de la campana es $\lambda^{-1/4}$ y [(14.4)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-laplace) no se aplica; si el máximo está en un extremo con $h'<0$, la integral es de orden $\lambda^{-1}$.

> **Laboratorio interactivo: Sube el parámetro grande del método de Laplace y mira el integrando concentrarse en su máximo hasta parecer una campana**
>
> Elige una de tres integrales (la de $\Gamma$, una de coseno y una con $h=-t^4$, donde falla $h''(c)\ne0$) y mueve $\lambda$. Se ven el integrando con su gaussiana y la razón con el primer término de Laplace. Arranca con la de $\Gamma$ en $\lambda=10$, donde la razón es $1{,}008365$; con $\lambda=1$ es $1{,}084438$ y con $\lambda=100$, $1{,}000834$.
>
> Sube λ con el deslizador (escala logarítmica de 1 a unos 300) y mira el integrando concentrarse en su máximo hasta parecer una campana. A la derecha, la razón entre la integral calculada (Simpson) y el primer término de Laplace, √(2π/(λA)) con A = −h″(c): se acerca a 1 como 1 + k/λ. Con t⁴ el máximo es plano (h″ = 0) y la fórmula no sirve.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-lab-2

> **En la práctica.** **La aproximación de Laplace en estadística.** Comparar modelos pide integrales $\int e^{\lambda h(\theta)}d\theta$ sobre los parámetros, con $\lambda$ el tamaño de la muestra. Aproximarlas con la campana del teorema es la **aproximación de Laplace** (*Laplace approximation*) de la verosimilitud marginal bayesiana, y su orden dominante da el criterio de información bayesiano (*Bayesian information criterion*, BIC).

## El método del punto de silla o del descenso más rápido

> **Imagínalo así.** Para cruzar una cordillera no escalas la cima más alta: buscas el **paso**, el punto más alto del camino más bajo. Desde el paso el terreno baja hacia los dos valles, y lo que importa se concentra en el tramo que baja más rápido.

La integral ahora es de contorno, $I(\lambda)=\int_Cg(z)\,e^{\lambda f(z)}\,dz$ con $f$ y $g$ holomorfas y $\lambda\to+\infty$. Si $f$ no es real, $e^{\lambda f}$ oscila y el máximo del módulo no basta para ver qué sobrevive: en la integral real $\int_{-\pi}^{\pi}e^{i\lambda\operatorname{sen}t}\,dt$ el módulo del integrando vale $1$ en todas partes y casi todo se cancela. La salida es deformar el camino con el teorema de Cauchy ([cap. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html)) hasta uno donde no haya cancelaciones.

Sea $f=u+iv$. Como $u$ es armónica ([cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html)) y $\lvert e^{f}\rvert=e^{u}$, el principio del módulo máximo del [cap. 7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) dice que $u$ no tiene máximos ni mínimos locales: un punto $z_0$ con $f'(z_0)=0$ y $f''(z_0)\ne0$ es una **silla** (*saddle point*), donde $u$ sube en dos direcciones opuestas y baja en las otras dos.

**Proposición 14.7** (descenso más rápido). Sea $f=u+iv$ holomorfa con $f'(z_1)\ne0$. Entonces $\nabla u$ es tangente a la curva de nivel $v=\text{constante}$ que pasa por $z_1$, y $\lvert\nabla u\rvert=\lvert f'\rvert$. Por tanto, sobre esa curva $u$ cambia monótonamente y lo más rápido posible; y $e^{\lambda f}$ tiene módulo $e^{\lambda u}$ y fase constante $e^{i\lambda v}$: **no oscila**.

**Demostración · [Proposición 14.7](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#vc14-descenso).** De $f'=u_x+iv_x=u_x-iu_y$ salen $\nabla u=(\operatorname{Re}f',-\operatorname{Im}f')$ y, por Cauchy-Riemann,

$$
\nabla v=(-u_y,u_x)=(\operatorname{Im}f',\operatorname{Re}f').
$$

Así $\nabla u\cdot\nabla v=0$: $\nabla u$ es tangente a las curvas de nivel de $v$, y $\lvert\nabla u\rvert=\lvert f'\rvert\ne0$. Si se avanza sobre la curva con velocidad unitaria en la dirección de $\nabla u$ (o de $-\nabla u$), $u$ crece (o decrece) con velocidad $\lvert f'\rvert$, el máximo que permite la desigualdad de Cauchy-Schwarz entre todas las direcciones. $\blacksquare$

∎

El método usa este camino a ambos lados de cada silla. Cerca de $z_0$,

$$
f(z)\approx f(z_0)+\tfrac12f''(z_0)(z-z_0)^2,
$$

y el camino sale en las direcciones donde ese cuadrado es real negativo.

**Teorema 14.8** (método del punto de silla, primer término). Sean $f,g$ holomorfas cerca de $z_0$, con $f'(z_0)=0$, $f''(z_0)\ne0$ y $g(z_0)\ne0$. Sea $C$ un camino que, cerca de $z_0$, es el segmento $z_0+se^{i\alpha}$ ($s$ de $-\delta$ a $\delta$, recorrido en el sentido de $s$ creciente) con $\operatorname{Re}\big(f''(z_0)e^{2i\alpha}\big)<0$, y tal que $\operatorname{Re}f\le\operatorname{Re}f(z_0)-\eta$ ($\eta>0$) en el resto de $C$, con $\int_C\lvert g\rvert e^{\lambda_0\operatorname{Re}f}\lvert dz\rvert<\infty$ para algún $\lambda_0$. Sea $\varphi$ el ángulo congruente con $\tfrac{\pi-\arg f''(z_0)}2$ módulo $\pi$ más cercano a $\alpha$ (cumple $\lvert\alpha-\varphi\rvert<\pi/4$). Entonces

$$
\int_Cg(z)\,e^{\lambda f(z)}\,dz\sim g(z_0)\,e^{\lambda f(z_0)}\,e^{i\varphi}\sqrt{\frac{2\pi}{\lambda\,\lvert f''(z_0)\rvert}}\qquad(\lambda\to+\infty).\tag{14.6}
$$

**Demostración · [Teorema 14.8](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#vc14-silla).** Se saca el factor $e^{\lambda f(z_0)}$ y se supone $f(z_0)=0$. Sobre el segmento, $z=z_0+se^{i\alpha}$ y $dz=e^{i\alpha}ds$; por Taylor, $f(z)=-\kappa s^2+\rho(s)$ con $\kappa=-\tfrac12f''(z_0)e^{2i\alpha}$, $\operatorname{Re}\kappa=:a>0$ y, dado $\varepsilon\in(0,a)$, $\lvert\rho(s)\rvert\le\varepsilon s^2$ y $\lvert g(z)-g(z_0)\rvert\le\varepsilon\lvert g(z_0)\rvert$ si $\lvert s\rvert\le\delta$. Entonces $\lvert e^{\lambda f}\rvert\le e^{-\lambda(a-\varepsilon)s^2}$ y

$$
\lvert e^{\lambda\rho}-1\rvert\le\lambda\varepsilon s^2e^{\lambda\varepsilon s^2}.
$$

Se escribe

$$
g\,e^{\lambda f}-g(z_0)e^{-\lambda\kappa s^2}=(g-g(z_0))e^{\lambda f}+g(z_0)e^{-\lambda\kappa s^2}(e^{\lambda\rho}-1)
$$

y se acota la integral de cada sumando:

$$
\varepsilon\lvert g(z_0)\rvert\sqrt{\tfrac{\pi}{\lambda(a-\varepsilon)}}\quad\text{y}\quad\lvert g(z_0)\rvert\,\lambda\varepsilon\,\tfrac{\sqrt\pi}{2\,(\lambda(a-\varepsilon))^{3/2}},
$$

ambas $O(\varepsilon\lambda^{-1/2})$. El resto de $C$ aporta $O(e^{-\lambda\eta})$ como en el teorema de Laplace, y la cola de $\int_{\mathbb R}e^{-\lambda\kappa s^2}ds=\sqrt{\pi/(\lambda\kappa)}$ (raíz principal, $\operatorname{Re}\kappa>0$) también. Queda $g(z_0)\,e^{i\alpha}\sqrt{\pi/(\lambda\kappa)}\,(1+O(\varepsilon))$. Ahora $\arg\kappa\equiv2(\alpha-\varphi)\pmod{2\pi}$ porque $\arg f''=\pi-2\varphi$, y como $\lvert\alpha-\varphi\rvert<\pi/4$ la raíz principal es $\sqrt\kappa=\sqrt{\lvert f''\rvert/2}\,e^{i(\alpha-\varphi)}$: $e^{i\alpha}\sqrt{\pi/\kappa}=e^{i\varphi}\sqrt{2\pi/\lvert f''\rvert}$. Con $\varepsilon\to0$ sale [(14.6)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-silla). $\blacksquare$

∎

*Diagrama: **La dirección del camino en la silla.** Tres sillas con dos valles azules (donde $\operatorname{Re}f$ baja) y dos colinas naranjas: $f''=-1$ (la de $\Gamma$), $\varphi=0$; $f''=-i$ ($f=i\operatorname{sen}t$ en $t=\pi/2$), $\varphi=-\pi/4$; $f''=+i$ (en $t=-\pi/2$), $\varphi=+\pi/4$. La flecha es $e^{i\varphi}$ con $\varphi=(\pi-\arg f'')/2$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-diagrama-4))

Con $f=\ln s-s$ y el eje real se recupera Laplace ($f''=-1$, $\varphi=0$): el camino real ya es el de descenso más rápido. Con $f(t)=it^2/2$ el teorema da $\int_{\mathbb R}e^{i\lambda t^2/2}dt=\sqrt{2\pi/\lambda}\,e^{i\pi/4}$, que es exacto (Fresnel; ejercicio 4).

**Ejemplo 14.9** (J₀ con dos sillas). De la representación integral del [cap. 13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html), $J_0(x)=\frac1\pi\int_0^\pi\cos(x\operatorname{sen}t)\,dt$, y como $\int_{-\pi}^{\pi}\operatorname{sen}(x\operatorname{sen}t)\,dt=0$ por ser impar, $J_0(x)=\frac1{2\pi}\int_{-\pi}^{\pi}e^{ix\operatorname{sen}t}\,dt$. Aquí $\lambda=x$ y $f(t)=i\operatorname{sen}t$, $f'=i\cos t$ se anula en $t=\pm\pi/2$, y $f''=-i\operatorname{sen}t$.

En $t=\pi/2$: $f=i$, $f''=-i$, $\varphi=-\pi/4$ (el camino avanza hacia la derecha). En $t=-\pi/2$: $f=-i$, $f''=+i$, $\varphi=+\pi/4$. El integrando es periódico: el segmento real de $-\pi$ a $\pi$ se deforma, sin cambiar la integral, en los dos caminos de descenso por las sillas (los tramos verticales sobre $t=\pm\pi$ se cancelan por la periodicidad; figura 5). Por [(14.6)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-silla) la silla de $\pi/2$ aporta $e^{ix}e^{-i\pi/4}\sqrt{2\pi/x}$ y la de $-\pi/2$ su conjugado, y

$$
J_0(x)\sim\frac1{2\pi}\sqrt{\frac{2\pi}x}\Big(e^{i(x-\pi/4)}+e^{-i(x-\pi/4)}\Big)=\sqrt{\frac2{\pi x}}\cos\Big(x-\frac\pi4\Big).\tag{14.7}
$$

Para $x=10$ da $-0{,}246761$, contra $J_0(10)=-0{,}245936$. Las dos sillas tienen la misma altura ($\operatorname{Re}f=0$): se suman y su interferencia es el coseno.

*Diagrama: **El relieve de $\operatorname{Re}f$ para $f=i\operatorname{sen}t$.** Mapa de $\operatorname{Re}f=-\cos a\,\operatorname{senh}b$ en el plano de $t=a+ib$. El segmento real (punteado) es donde el integrando oscila sin decaer; las sillas en $t=\pm\pi/2$ están sobre los caminos de descenso más rápido (negros), donde el integrando es una campana.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-diagrama-5))

La receta completa se resume en un diagrama de flujo.

*Diagrama: **El método del punto de silla, paso a paso.** Resolver $f'=0$ (si $f''=0$ la silla es degenerada: ejercicio 7); calcular $\varphi_j$; deformar $C$ por $\operatorname{Im}f=$ constante; comprobar que fuera de las sillas usadas $\operatorname{Re}f$ queda por debajo; sumar las contribuciones de [(14.6)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-silla) y comprobar con un número. Un recuadro aplica la receta a $J_0$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-diagrama-6))

La comprobación del último paso no es de adorno: no toda silla se usa. Para $f(t)=i(t^3/3+t)$ las sillas son $t=\pm i$, con $\operatorname{Re}f=\mp\tfrac23$; el camino real se deforma pasando solo por $t=i$, donde $e^{\lambda f}=e^{-2\lambda/3}$, y nunca por $t=-i$ (donde sería enorme). El resultado, $e^{-2\lambda/3}\sqrt{\pi/\lambda}$, es la **función de Airy** (*Airy function*) que aparece en la sección 7.

> **Laboratorio interactivo: El punto de silla: mira el relieve de |e^{λf(t)}| y el camino de descenso más rápido que pasa por él**
>
> Elige una de tres integrales (la de $J_0$, la de $\Gamma$ o la de Airy) y mueve $\lambda$. El mapa es el relieve de $\operatorname{Re}f$; los caminos negros son los de descenso más rápido y el punteado es el camino real. La lectura da cada silla, $\varphi$, la aproximación y el valor exacto. Arranca con $J_0$ en $\lambda=10$: aproximación $-0{,}246761$ contra exacto $-0{,}245936$.
>
> El relieve es Re f: donde es menor que en la silla, e^{λ f} es exponencialmente más pequeño. Sube λ y mira el relieve afilarse. El camino de descenso más rápido (negro) sale de la silla en la dirección φ = (π − arg f″)/2, con Im f constante, y por él el integrando es una campana sin oscilar; el camino real (punteado) deja a veces un integrando grande que se cancela. En Airy la silla de t = −i no se usa.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-lab-3

## El primer término y la estimación del resto

El primer término de Laplace tiene un error relativo de orden $1/\lambda$, con una constante que se calcula. La demostración reduce la integral a una campana de Gauss con un factor suave.

**Proposición 14.10** (el error del primer término es $O(1/\lambda)$). Sea $G$ de clase $C^2$ en $[-\delta,\delta]$ y $M=\max\lvert G''\rvert$. Para $\lambda>0$,

$$
\Big\lvert\int_{-\delta}^{\delta}G(u)\,e^{-\lambda u^2}du-G(0)\sqrt{\frac\pi\lambda}\Big\rvert\le\frac{M}{4\lambda}\sqrt{\frac\pi\lambda}+\lvert G(0)\rvert\frac{e^{-\lambda\delta^2}}{\lambda\delta}.\tag{14.8}
$$

**Demostración · [Proposición 14.10](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#vc14-resto).** La parte impar de $G$ se integra a $0$ sobre el intervalo simétrico, así que solo cuenta la par $G_e(u)=\tfrac12(G(u)+G(-u))$. Es de clase $C^2$ con $G_e'(0)=0$ y $\lvert G_e''\rvert\le M$, y por Taylor $\lvert G_e(u)-G(0)\rvert\le\tfrac M2u^2$. Con $\int_{\mathbb R}u^2e^{-\lambda u^2}du=\tfrac{\sqrt\pi}{2\lambda^{3/2}}$,

$$
\big\lvert\int_{-\delta}^{\delta}(G_e-G(0))e^{-\lambda u^2}\big\rvert\le\frac M2\cdot\frac{\sqrt\pi}{2\lambda^{3/2}}=\frac M{4\lambda}\sqrt{\frac\pi\lambda}.
$$

Falta la cola, $G(0)\big(\int_{\mathbb R}-\int_{-\delta}^{\delta}\big)e^{-\lambda u^2}du$, de módulo $\le\lvert G(0)\rvert\,e^{-\lambda\delta^2}/(\lambda\delta)$ porque $\int_\delta^\infty e^{-\lambda u^2}du\le e^{-\lambda\delta^2}/(2\lambda\delta)$. $\blacksquare$

∎

Para aplicarla a $\int g\,e^{\lambda h}$ se hace el cambio $h(t)-h(c)=-u^2$ (posible con $h\in C^5$ y $g\in C^2$, porque $h''(c)<0$; en general $G\in C^{m-3}$ si $h\in C^m$), que deja la integral como $\int G(u)e^{-\lambda u^2}du$ con $G=(g\circ t)\,t'$ de clase $C^2$: el error relativo del primer término es $\le M/(4\lvert G(0)\rvert\lambda)$ más un término exponencialmente pequeño. Con $f$ holomorfa el cambio $f(z)-f(z_0)=-w^2$ es analítico y la cuenta es igual, con $G$ analítica.

Con más términos de Taylor se obtiene toda la serie (**lema de Watson**, *Watson's lemma*; *Digital Library of Mathematical Functions*, DLMF: [§2.3](https://dlmf.nist.gov/2.3)). Para $\Gamma$ sale la de Stirling:

**Ejemplo 14.11** (de dónde salen 1/12 y 1/288). En [(14.5)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-gamma-s) se pone $\ln s-s+1=-\tau^2/2$, que para $s>1$ y $s<1$ define $s(\tau)$ analítica con

$$
s=1+\tau+\frac{\tau^2}3+\frac{\tau^3}{36}-\frac{\tau^4}{270}+\frac{\tau^5}{4320}+\cdots,\qquad\frac{ds}{d\tau}=1+\frac{2\tau}3+\frac{\tau^2}{12}-\frac{2\tau^3}{135}+\frac{\tau^4}{864}+\cdots
$$

(la serie la calcula SymPy, o se despeja a mano). La integral queda $e^{-\lambda}\int e^{-\lambda\tau^2/2}\frac{ds}{d\tau}d\tau$. Solo cuenta la parte par $1+\tau^2/12+\tau^4/864$, y con $\int_{\mathbb R}\tau^{2k}e^{-\lambda\tau^2/2}d\tau=\sqrt{2\pi/\lambda}\,(2k-1)!!/\lambda^k$:

$$
\frac{\Gamma(\lambda+1)}{\sqrt{2\pi\lambda}\,(\lambda/e)^\lambda}\sim1+\frac1{12\lambda}+\frac{3}{864\,\lambda^2}+\cdots=1+\frac1{12\lambda}+\frac1{288\lambda^2}+\cdots
$$

Para $\lambda=10$, $1+\tfrac1{120}+\tfrac1{28\,800}=1{,}008368$ contra la razón $1{,}008365$ de la tabla.

## La fórmula de Stirling para Γ(z) y el desarrollo asintótico de Bessel

> **Imagínalo así.** El factorial $n!$ crece más rápido que cualquier potencia, y calcularlo multiplicando uno por uno es lento. La fórmula de Stirling lo da casi de golpe con una raíz, una potencia y una exponencial, y su error relativo baja como $1/n$, $1/n^2$, $1/n^3$ según cuántas correcciones se agreguen.

**Teorema 14.12** (fórmula de Stirling). Para $\Gamma$ (la función gamma, cap. 12), cuando $z\to\infty$ en el sector $\lvert\arg z\rvert\le\pi-\delta$,

$$
\Gamma(z)\sim e^{-z}z^{z}\sqrt{\frac{2\pi}z}\sum_{k\ge0}\frac{g_k}{z^k},\qquad g_0=1,\ g_1=\tfrac1{12},\ g_2=\tfrac1{288},\ g_3=-\tfrac{139}{51840},\ g_4=-\tfrac{571}{2488320}.\tag{14.9}
$$

La formulación y los coeficientes son los de [DLMF §5.11](https://dlmf.nist.gov/5.11). Se prueba aquí el primer término en el semiplano derecho; el sector completo sale de la integral de Hankel del [cap. 13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html).

**Demostración · [Teorema 14.12](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#vc14-stirling).** Sea $z=\lambda e^{i\theta}$ con $\lvert\theta\rvert<\pi/2$. De $\Gamma(z)=\int_0^\infty t^{z-1}e^{-t}\,dt$ ([cap. 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html)) y $t=zs$, se rota el camino de la semirrecta $\arg s=-\theta$ a la real: el integrando es holomorfo en el sector entre ambas, decae en el infinito porque $\operatorname{Re}(zs)\ge\lambda\lvert s\rvert\cos\theta>0$, y cerca de $0$ el arco no aporta porque $\operatorname{Re}z>0$ (Cauchy). Queda

$$
\Gamma(z)=z^z\int_0^\infty e^{\lambda F(s)}\frac{ds}s,\qquad F(s)=e^{i\theta}(\ln s-s).
$$

Aquí $g(s)=1/s$, la silla es $s=1$ ($F'(1)=0$), $F(1)=-e^{i\theta}$ de modo que $e^{\lambda F(1)}=e^{-z}$, y $F''(1)=-e^{i\theta}=e^{i(\theta+\pi)}$, de donde $\varphi=-\theta/2$. El camino es el eje real ($\alpha=0$, con $\lvert\alpha-\varphi\rvert=\lvert\theta\rvert/2<\pi/4$) y fuera de $s=1$ se cumple

$$
\operatorname{Re}F(s)=\cos\theta\,(\ln s-s)<-\cos\theta=\operatorname{Re}F(1),
$$

con límite $-\infty$ en $0$ y en $\infty$. Por [(14.6)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-silla),

$$
\Gamma(z)\sim z^ze^{-z}e^{-i\theta/2}\sqrt{2\pi/\lambda}=z^ze^{-z}\sqrt{2\pi/z},
$$

pues $\sqrt z=\sqrt\lambda\,e^{i\theta/2}$. $\blacksquare$

∎

**Observación 14.13** (La galería). **$\Gamma(z)$** (entró en el [cap. 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html) con sus polos en $0,-1,-2,\dots$ de residuo $(-1)^n/n!$; vuelve en el [cap. 13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html) y aquí con la fórmula de Stirling). El sector $\lvert\arg z\rvert\le\pi-\delta$ deja fuera justo el semieje real negativo, donde están todos sus polos.

*Diagrama: **El error de Stirling con uno, dos y tres términos.** Error relativo de la aproximación a $\Gamma(x)$ para $x$ de 1 a 30, en escala doble logarítmica: baja como $1/x$, $1/x^2$ y $1/x^3$. En $x=1$ los errores son $7{,}79\cdot10^{-2}$, $1{,}02\cdot10^{-3}$ y $2{,}18\cdot10^{-3}$: **el tercer término empeora**. En $x=10$ son $8{,}30\cdot10^{-3}$, $3{,}18\cdot10^{-5}$ y $2{,}67\cdot10^{-6}$.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-diagrama-7))

| $x$ | 1 término | 2 términos | 3 términos | 4 términos (con $g_3$) |
|---|---|---|---|---|
| 1 | $7{,}79\cdot10^{-2}$ | $1{,}02\cdot10^{-3}$ | $2{,}18\cdot10^{-3}$ | $2{,}89\cdot10^{-4}$ |
| 2 | $4{,}05\cdot10^{-2}$ | $5{,}19\cdot10^{-4}$ | $3{,}14\cdot10^{-4}$ | $7{,}26\cdot10^{-6}$ |
| 5 | $1{,}65\cdot10^{-2}$ | $1{,}15\cdot10^{-4}$ | $2{,}12\cdot10^{-5}$ | $1{,}17\cdot10^{-7}$ |
| 10 | $8{,}30\cdot10^{-3}$ | $3{,}18\cdot10^{-5}$ | $2{,}67\cdot10^{-6}$ | $1{,}50\cdot10^{-8}$ |

En $x=1$ la fórmula con tres términos da $1{,}0022$ en lugar de $\Gamma(1)=1$: solo para $x$ grande el error es del orden del primer término omitido.

### Sobre rayos en el plano

La fórmula vale en todo el sector, no solo en la recta real. Sobre la circunferencia $\lvert z\rvert=10$, con dos términos, el error relativo es casi el mismo en todas las direcciones lejos del semieje negativo:

| $\arg z$ | error relativo |
|---|---|
| $0^\circ$ | $3{,}18\cdot10^{-5}$ |
| $45^\circ$ | $3{,}27\cdot10^{-5}$ |
| $90^\circ$ | $3{,}48\cdot10^{-5}$ |
| $135^\circ$ | $3{,}69\cdot10^{-5}$ |
| $170^\circ$ | $5{,}38\cdot10^{-5}$ |
| $175^\circ$ | $4{,}2\cdot10^{-3}$ |
| $179^\circ$ | $0{,}334$ |

Cerca de $180^\circ$, donde $\Gamma$ tiene polos, la fórmula deja de servir: por eso el sector es $\lvert\arg z\rvert\le\pi-\delta$ con $\delta$ fijo.

*Diagrama: **$\Gamma$ coloreada y el sector de Stirling.** A la izquierda, el coloreado de dominio de $\Gamma(z)$ (convención del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html)): polos simples en $0,-1,\dots,-4$ y ningún cero; el sector $\lvert\arg z\rvert<\pi-\delta$ (trazos) deja fuera el semieje negativo. A la derecha, el error de Stirling con dos términos sobre $\lvert z\rvert=10$ según el ángulo: casi plano hasta $170^\circ$ y explosivo después.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-diagrama-8))

> **Laboratorio interactivo: Compara Γ(z) con la fórmula de Stirling sobre rayos de distinto ángulo y mira el error relativo en cada uno**
>
> Mueve el punto $z$ sobre el coloreado de $\Gamma$ y elige 1, 2 o 3 términos; la gráfica da el error relativo en todos los ángulos del radio elegido. Arranca en $\lvert z\rvert=10$, $\arg z=0$ con 2 términos, error $3{,}18\cdot10^{-5}$; sube el ángulo hasta $170^\circ$ ($5{,}38\cdot10^{-5}$) y luego hasta $179^\circ$ ($0{,}334$).
>
> Arrastra el punto en el plano, o usa los deslizadores: la fórmula de Stirling Γ(z) ≈ √(2π/z)(z/e)ᶻ(1 + 1/(12z) + 1/(288z²)) vale en todo el sector |arg z| ≤ π − δ. A la derecha, el error relativo en cada ángulo para el radio elegido. Hasta unos 170° el error casi no cambia; al acercarte al semieje negativo, donde Γ tiene sus polos, se dispara. La colorización es la del curso (cap. 1).
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-lab-4

### Práctica (en la terminal): Compara scipy.special.gamma con Stirling de 1, 2 y 3 términos

En la carpeta `compleja` del [cap. 1](https://aaramirez.github.io/mate-variable-compleja/01-plano-complejo.html), con el entorno activado (los comandos del cap. 1 lo crearon; si lo cerraste, actívalo de nuevo):

```
# Windows
cd $HOME\compleja
.venv\Scripts\activate

# macOS y Linux
cd ~/compleja
source .venv/bin/activate
```

1. Guarda este programa como `stirling.py` y ejecútalo con `python stirling.py`. Calcula el error relativo de la fórmula de Stirling con $g_0$, $g_0+g_1/x$ y $g_0+g_1/x+g_2/x^2$ frente a `scipy.special.gamma`, dibuja los tres errores contra $x$ y compara qué pasa con `gamma` y `gammaln` cuando $x$ es muy grande.

```
"""Compara scipy.special.gamma con la fórmula de Stirling con 1, 2 y 3 términos.

Uso: python stirling.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy import special

G = [1.0, 1 / 12, 1 / 288]          # g0, g1, g2 (DLMF 5.11.4)

def stirling(x, terminos):
    """sqrt(2 pi / x) (x / e)^x (g0 + g1/x + ...) con el número de términos pedido."""
    base = np.sqrt(2 * np.pi / x) * (x / np.e) ** x
    return base * sum(G[k] / x**k for k in range(terminos))

print(f"{'x':>5} {'1 término':>12} {'2 términos':>12} {'3 términos':>12}")
for x in [1.0, 2.0, 5.0, 10.0, 20.0, 50.0]:
    exacto = special.gamma(x)
    e = [abs(stirling(x, k) / exacto - 1) for k in (1, 2, 3)]
    print(f"{x:5.0f} {e[0]:12.3e} {e[1]:12.3e} {e[2]:12.3e}")

x = np.geomspace(1, 100, 400)
exacto = special.gamma(x)
for k in (1, 2, 3):
    plt.loglog(x, np.abs(stirling(x, k) / exacto - 1), label=f"{k} término(s)")
plt.xlabel("x")
plt.ylabel("error relativo")
plt.legend()
plt.savefig("stirling.png", dpi=120)
plt.show()

# Para x grande, gamma desborda y gammaln no
print(special.gamma(171.5), special.gamma(172.0))
print(special.gammaln(172.0))
x = 172.0
print((x - 0.5) * np.log(x) - x + 0.5 * np.log(2 * np.pi) + 1 / (12 * x))
```

2. Se abre una ventana con tres curvas y se guarda `stirling.png`. Cambia la lista de valores de `x` (por ejemplo, agrega `0.5` o `100.0`) y mira qué pasa con el tercer término.

En esta máquina, la salida del programa fue:

```
    x    1 término   2 términos   3 términos
    1    7.786e-02    1.018e-03    2.184e-03
    2    4.050e-02    5.186e-04    3.143e-04
    5    1.651e-02    1.154e-04    2.121e-05
   10    8.296e-03    3.176e-05    2.674e-06
   20    4.158e-03    8.310e-06    3.350e-07
   50    1.665e-03    1.365e-06    2.145e-08
9.483367566824803e+307 inf
711.71472580229
711.7147258028359
```

**Qué observar:** el error baja como una potencia de $1/x$: con un término se divide entre $2$ al duplicar $x$, con dos entre cerca de $4$ y con tres entre cerca de $8$. Pero en $x=1$ el tercer término empeora ($2{,}18\cdot10^{-3}$ contra $1{,}02\cdot10^{-3}$). Y `gamma(172.0)` da `inf` (desborda la doble precisión) mientras `gammaln` y Stirling en logaritmos dan $711{,}7147$.

### El desarrollo asintótico de Bessel

Las funciones de Bessel $J_\nu$, de Neumann $Y_\nu$ y de Hankel $H^{(1)}_\nu$, $H^{(2)}_\nu$ son del [cap. 13](https://aaramirez.github.io/mate-variable-compleja/13-representaciones-integrales.html), donde $H^{(1)}_\nu=J_\nu+iY_\nu$ tiene la integral

$$
H^{(1)}_\nu(x)=\frac1{\pi i}\int_{-\infty}^{\infty+\pi i}e^{x\operatorname{senh}w-\nu w}\,dw\qquad(x>0,\ \nu\text{ real}).\tag{14.10}
$$

Es una integral del tipo de este capítulo, con $\lambda=x$, $f(w)=\operatorname{senh}w$ y $g(w)=e^{-\nu w}$, y una sola silla basta para el primer término.

**Proposición 14.14** (primer término de $H^{(1)}_\nu$, $J_\nu$ e $Y_\nu$). Para $\nu$ real fijo y $x\to+\infty$, con $\omega=x-\tfrac12\nu\pi-\tfrac14\pi$,

$$
H^{(1)}_\nu(x)\sim\sqrt{\frac2{\pi x}}\,e^{i\omega},\qquad J_\nu(x)=\sqrt{\frac2{\pi x}}\cos\omega+O(x^{-3/2}),\qquad Y_\nu(x)=\sqrt{\frac2{\pi x}}\operatorname{sen}\omega+O(x^{-3/2}).\tag{14.11}
$$

**Demostración · [Proposición 14.14](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#vc14-hankel-silla).** La derivada $f'=\cosh w$ se anula en $w_0=i\pi/2$, donde $f(w_0)=i$ y $f''(w_0)=\operatorname{senh}(i\pi/2)=i$: $\operatorname{Re}f(w_0)=0$ y $\varphi=(\pi-\pi/2)/2=\pi/4$. Con $w=a+ib$, $\operatorname{Im}f=\cosh a\,\operatorname{sen}b$ y $\operatorname{Re}f=\operatorname{senh}a\,\cos b$. La curva de nivel $\operatorname{Im}f=1$ por la silla es $b=\arcsin(1/\cosh a)$ si $a<0$ y $b=\pi-\arcsin(1/\cosh a)$ si $a>0$: tiene tangente $e^{i\pi/4}$ en $w_0$, viene de $-\infty$ (con $b\to0$) y llega a $+\infty$ con $b\to\pi$, que son los extremos del camino de Hankel. Sobre ella $\operatorname{Re}f<0$ salvo en $w_0$ y $\operatorname{Re}f\to-\infty$ en los extremos, tan rápido que $e^{x\operatorname{Re}f}$ vence a $e^{-\nu a}$. Por Cauchy el camino de Hankel se reemplaza por esa curva, con el segmento tangente cerca de la silla: se cumplen las hipótesis de [(14.6)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-silla) con $\alpha=\varphi=\pi/4$. Como $g(w_0)=e^{-i\nu\pi/2}$,

$$
\int e^{x\operatorname{senh}w-\nu w}dw\sim e^{-i\nu\pi/2}\,e^{ix}\,e^{i\pi/4}\sqrt{\frac{2\pi}x}.
$$

Al multiplicar por $1/(\pi i)=e^{-i\pi/2}/\pi$ queda $\frac1\pi\sqrt{2\pi/x}\,e^{i(x-\nu\pi/2+\pi/4-\pi/2)}=\sqrt{2/(\pi x)}\,e^{i\omega}$. Para $x$ y $\nu$ reales, $J_\nu$ e $Y_\nu$ son reales y $H^{(1)}_\nu=J_\nu+iY_\nu$: son su parte real y su parte imaginaria. Como $f$ y $g$ son enteras, la estimación del resto de la sección 5 da un error relativo $O(1/x)$ en $H^{(1)}_\nu$, o sea absoluto $O(x^{-3/2})$ en cada parte. $\blacksquare$

∎

Con $\nu=0$ es [(14.7)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-j0) otra vez, ahora con una silla en lugar de dos. En $x=10$ da $H^{(1)}_0\approx-0{,}246761+0{,}052641\,i$ contra el valor exacto $-0{,}245936+0{,}055671\,i$: $J_0$ y $Y_0$ salen de la misma cuenta. Los términos siguientes **no se prueban aquí**. Se enuncian con los coeficientes

$$
a_k(\nu)=\frac{(4\nu^2-1^2)(4\nu^2-3^2)\cdots(4\nu^2-(2k-1)^2)}{k!\,8^k},\tag{14.12}
$$

y valen, según [DLMF §10.17](https://dlmf.nist.gov/10.17),

$$
H^{(1)}_\nu(z)\sim\sqrt{\tfrac2{\pi z}}\,e^{i\omega}\sum_{k\ge0}\frac{i^ka_k(\nu)}{z^k},
$$

$$
J_\nu(z)\sim\sqrt{\tfrac2{\pi z}}\Big(\cos\omega\sum_k\frac{(-1)^ka_{2k}}{z^{2k}}-\sin\omega\sum_k\frac{(-1)^ka_{2k+1}}{z^{2k+1}}\Big),
$$

$$
Y_\nu(z)\sim\sqrt{\tfrac2{\pi z}}\Big(\sin\omega\sum_k\frac{(-1)^ka_{2k}}{z^{2k}}+\cos\omega\sum_k\frac{(-1)^ka_{2k+1}}{z^{2k+1}}\Big),
$$

la de $H^{(1)}$ en $-\pi+\delta\le\arg z\le2\pi-\delta$ y las de $J_\nu$ e $Y_\nu$ en $\lvert\arg z\rvert\le\pi-\delta$. Las de $J_\nu$ e $Y_\nu$ son la parte real y la imaginaria de la de $H^{(1)}_\nu$ para $z$ real, y la de $J_\nu$ es la mitad de la suma de las de $H^{(1)}$ y $H^{(2)}$ (su sector es la intersección de los de ambas). Con $a_1(0)=-\tfrac18$, el término siguiente de $J_0$ es

$$
J_0(x)\sim\sqrt{\frac2{\pi x}}\Big(\cos\big(x-\tfrac\pi4\big)+\frac{\operatorname{sen}(x-\pi/4)}{8x}+\cdots\Big).
$$

| $x$ | $J_0(x)$ | error con 1 término | error con 2 términos |
|---|---|---|---|
| 1 | $0{,}765198$ | $1{,}44\cdot10^{-2}$ | $3{,}56\cdot10^{-2}$ |
| 5 | $-0{,}177597$ | $7{,}22\cdot10^{-3}$ | $6{,}19\cdot10^{-4}$ |
| 10 | $-0{,}245936$ | $8{,}25\cdot10^{-4}$ | $1{,}67\cdot10^{-4}$ |
| 50 | $0{,}055812$ | $2{,}46\cdot10^{-4}$ | $1{,}52\cdot10^{-6}$ |

Como con Stirling, el segundo término ayuda desde $x=5$ y empeora en $x=1$. Para el módulo de Hankel, $\lvert H^{(1)}_0(10)\rvert=0{,}252158$ contra $\sqrt{2/(10\pi)}=0{,}252313$.

*Diagrama: **$J_0$ y su aproximación asintótica.** Arriba, $J_0(x)$ y $\sqrt{2/(\pi x)}\cos(x-\pi/4)$ para $x\in[0,30]$: casi coinciden pasado $x=5$. Abajo, el error absoluto con uno y con dos términos, en escala logarítmica, para $x$ de 1 a 50, con los valores de la tabla marcados. El recuadro anota que en $x=1$ el segundo término empeora.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-diagrama-9))

> **En la práctica.** **Las bibliotecas numéricas lo usan.** `scipy.special.gamma` desborda para $x>171{,}6$ (la práctica); para cantidades grandes se trabaja con `gammaln` o `loggamma`, así se calculan factoriales en combinatoria y en entropía. `scipy.special.jv` y `hankel1` entregan $J_\nu$ y $H^{(1)}_\nu$ en todo el plano. Y $J_0\sim\sqrt{2/\pi x}\cos(x-\pi/4)$ es la onda cilíndrica: lejos de la fuente su amplitud baja como $1/\sqrt r$.

## El fenómeno de Stokes

> **Imagínalo así.** Una vela junto a un reflector: mientras el reflector alumbra, la vela es invisible, aunque está encendida. Se «enciende» cuando el reflector alumbra lo más posible respecto de ella, pero tú la notas mucho después, cuando el reflector se debilita. Una serie asintótica conoce solo al reflector; la vela es un término exponencialmente pequeño que el desarrollo no ve.

En el desarrollo de $\operatorname{Ai}$ (abajo) hay dos exponenciales, $e^{-\zeta}$ y $e^{+\zeta}$, y en una región una domina a la otra. En una dirección el término pequeño está apagado y en otra está encendido, y lo notable es el paso de una a otra. Según [DLMF §2.11(iv)](https://dlmf.nist.gov/2.11), las semirrectas donde una contribución alcanza su dominancia máxima sobre otra se llaman **líneas de Stokes** (*Stokes lines*); al cruzarlas, los términos exponencialmente pequeños se «encienden» de forma suave, y a esto se le llama **fenómeno de Stokes** (*Stokes phenomenon*). Aquí se llaman **líneas de anti-Stokes** las semirrectas donde las dos exponenciales tienen el mismo módulo.

La función de Airy $\operatorname{Ai}(w)$ ([DLMF cap. 9](https://dlmf.nist.gov/9.7)) es la solución de $y''=wy$ que decae en $w\to+\infty$; admite la representación $\operatorname{Ai}(w)=\frac1{2\pi}\int_{\mathbb R}e^{i(t^3/3+wt)}dt$, cuyo caso $w=x^{2/3}$ es el del final de la sección 4. Con $\zeta=\tfrac23w^{3/2}$, [DLMF 9.7.5](https://dlmf.nist.gov/9.7) da

$$
\operatorname{Ai}(w)\sim\frac{e^{-\zeta}}{2\sqrt\pi\,w^{1/4}}\sum_{k\ge0}(-1)^k\frac{u_k}{\zeta^k},\qquad\lvert\arg w\rvert\le\pi-\delta,\tag{14.13}
$$

con $u_0=1$ y $u_k=\dfrac{(2k+1)(2k+3)\cdots(6k-1)}{216^k\,k!}$, y [DLMF 9.7.9](https://dlmf.nist.gov/9.7) da, para $w=-x$ ($x>0$), una expresión con $\cos(\xi-\tfrac\pi4)$ y $\operatorname{sen}(\xi-\tfrac\pi4)$, con $\xi=\tfrac23x^{3/2}$, válida en $\lvert\arg x\rvert\le\tfrac23\pi-\delta$.

Hay una diferencia: [(14.13)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-ai) tiene **una** exponencial, y la de $\operatorname{Ai}(-x)$ tiene **dos**. Al escribir el coseno con exponenciales y poner $w=xe^{i\pi}$ (entonces $\zeta=-i\xi$ y $w^{1/4}=x^{1/4}e^{i\pi/4}$), el primer sumando es exactamente el de [(14.13)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-ai) y el segundo es $i\,e^{+\zeta}/(2\sqrt\pi\,w^{1/4})$ por su serie. Así, en $\arg w=\pi$,

$$
\operatorname{Ai}(w)\sim\frac{e^{-\zeta}}{2\sqrt\pi\,w^{1/4}}\sum(-1)^k\frac{u_k}{\zeta^k}\;+\;i\,\frac{e^{+\zeta}}{2\sqrt\pi\,w^{1/4}}\sum\frac{u_k}{\zeta^k},\tag{14.14}
$$

y el término $e^{+\zeta}$, que en [(14.13)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-ai) no aparece, está encendido con coeficiente $i$ (por simetría, con $-i$ en $\arg w=-\pi$). ¿Dónde se enciende? Donde $e^{-\zeta}$ domina al máximo a $e^{+\zeta}$, es decir, donde $\zeta$ es real y negativo: $\arg\zeta=\tfrac32\arg w=\pm\pi$, o sea $\arg w=\pm\tfrac{2\pi}3$. Las rectas de anti-Stokes ($\operatorname{Re}\zeta=0$, ambas del mismo módulo) están en $\arg w=\pm\tfrac\pi3$ y en $\arg w=\pi$. (La estimación 9.7.23 del resto en DLMF, $O(e^{-2\lvert\zeta\rvert}\zeta^{-m})$, es el tamaño de lo que la serie no ve.)

*Diagrama: **Las líneas de Stokes de $\operatorname{Ai}$.** A la izquierda, el plano de $w$ con las semirrectas de Stokes ($\pm120^\circ$, en naranja, donde se enciende $e^{+\zeta}$; y $0^\circ$, en azul, donde $\zeta$ también es real pero no hay encendido), las de anti-Stokes ($\pm60^\circ$ y $180^\circ$) y el sector de [(14.13)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-ai). A la derecha, $\operatorname{Re}T(\theta)$ para $\lvert w\rvert=2,4,6$: casi $0$ antes de $120^\circ$, $\tfrac12$ en $120^\circ$ y casi $1$ después, cada vez más abrupto.* ([ver el diagrama](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-diagrama-10))

Para ver el fenómeno hace falta medir lo que le falta a la serie dominante. Sea $D_N(w)$ la serie de [(14.13)](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#eq:vc14-ai) truncada en el término óptimo: $N=\lfloor2\lvert\zeta\rvert\rfloor$ términos ($k=0,\dots,N-1$), como en [DLMF 9.7.18](https://dlmf.nist.gov/9.7), y $T(w)=\dfrac{\operatorname{Ai}(w)-D_N(w)}{i\,e^{+\zeta}/(2\sqrt\pi\,w^{1/4})}$. Si el término pequeño estuviera apagado, $T\approx0$; si estuviera encendido con coeficiente $i$, $T\approx1$. Calculado con aritmética de precisión arbitraria:

| $\lvert w\rvert$ | $\operatorname{Re}T$ en $60^\circ$ | en $90^\circ$ | en $120^\circ$ | en $150^\circ$ | en $175^\circ$ |
|---|---|---|---|---|---|
| 2 | $0{,}004$ | $0{,}045$ | $0{,}485$ | $0{,}931$ | $0{,}981$ |
| 4 | $-1{,}1\cdot10^{-6}$ | $0{,}0067$ | $0{,}494$ | $0{,}984$ | $0{,}997$ |
| 6 | $-2\cdot10^{-10}$ | $3\cdot10^{-4}$ | $0{,}497$ | $0{,}995$ | $0{,}999$ |

$T$ es $0$ antes de la recta de Stokes, vale $\tfrac12$ sobre ella ($\arg w=120^\circ$) y pasa a $1$ después. (En $\theta=0$ también hay $\zeta$ real, pero allí la única exponencial presente, $e^{-\zeta}$, es la subdominante y la dominante $e^{+\zeta}$ tiene coeficiente cero: no hay nada que encender.) La transición es suave, y su ancho baja con el tamaño $\lvert\zeta\rvert$: es el resultado de Berry (1989) que cita DLMF en §2.11(iv). El comportamiento en las líneas de Stokes se enuncia aquí con las referencias, sin demostrarlo: una prueba completa necesita la teoría de re-expansiones del resto (DLMF §9.7(v), Olver).

> **Laboratorio interactivo: Gira el argumento de w y mira encenderse un término exponencialmente pequeño al cruzar la línea de Stokes**
>
> Arrastra el punto $w=re^{i\theta}$ (o usa los deslizadores). A la izquierda, las semirrectas de Stokes y anti-Stokes; a la derecha, $\operatorname{Re}T(\theta)$. La lectura compara $\operatorname{Ai}(w)$ con la serie dominante truncada y da $T$. Arranca en $r=4$, $\theta=60^\circ$ (término apagado, $T\approx-10^{-6}$); salta a $120^\circ$ ($T=0{,}494-0{,}167i$) y a $150^\circ$ ($T\approx0{,}984$).
>
> Se compara Ai(w) con la serie asintótica dominante e^{−ζ}/(2√π w^{1/4})·Σ(−1)ᵏuₖ/ζᵏ truncada en N = ⌊2|ζ|⌋ términos (k = 0, …, N−1; ζ = ⅔w^{3/2}). Lo que falta, dividido por el término pequeño i·e^{+ζ}/(2√π w^{1/4}), es el multiplicador T de Stokes. Gira θ: T está apagado (≈ 0) antes de 120°, vale ½ sobre la línea de Stokes y se enciende (≈ 1) después. Sube r y la transición se vuelve más abrupta.
>
> Se usa en la página: https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html#14-lab-5

> **En la práctica.** **Dónde se ve Stokes.** En mecánica cuántica, el **método WKB** (*WKB method*, por Wentzel, Kramers y Brillouin: una aproximación semiclásica) da exponenciales que cambian de coeficiente al cruzar un **punto de retorno** (*turning point*), y las ondas de Airy describen la luz cerca de una **cáustica** (*caustic*, la curva brillante donde se juntan los rayos). `mpmath.airyai` y `scipy.special.airy` evalúan $\operatorname{Ai}$ para $w$ complejo, y el laboratorio compara su valor con la serie truncada.

## Ejercicios

**Ejercicio 14.1** ★☆☆. Calcula $S_0,\dots,S_4$ de la serie de $g(x)=x\,e^xE_1(x)$ en $x=10$ y comprueba con $g(10)=0{,}915633$ que cada resto $R_N=g-S_N$ tiene el signo del primer término omitido y es menor que él en módulo.

**Pista.** Los términos son $1,-0{,}1,\ 0{,}02,\ -0{,}006,\ 0{,}0024,\ -0{,}0012$.

**Solución.** $S_0=1$, $S_1=0{,}9$, $S_2=0{,}92$, $S_3=0{,}914$, $S_4=0{,}9164$, y $R_N=g-S_N=-0{,}084367$; $+0{,}015633$; $-0{,}004367$; $+0{,}001633$; $-0{,}000767$. Los primeros términos omitidos son $-0{,}1$; $+0{,}02$; $-0{,}006$; $+0{,}0024$; $-0{,}0012$: los signos coinciden y cada resto es menor en módulo.

**Ejercicio 14.2** ★☆☆. Estima $\Gamma(10)=362\,880$ con la fórmula de Stirling con uno y con dos términos, y calcula el error relativo. Repite con $\Gamma(5)=24$.

**Pista.** Un término: $\sqrt{2\pi/x}\,(x/e)^x$; dos: se multiplica por $1+\frac1{12x}$.

**Solución.** Para $x=10$: $359\,869{,}6$ con un término (error relativo $8{,}30\cdot10^{-3}$) y $362\,868{,}5$ con dos ($3{,}18\cdot10^{-5}$). Para $x=5$: $23{,}6038$ ($1{,}65\cdot10^{-2}$) y $23{,}9972$ ($1{,}15\cdot10^{-4}$).

**Ejercicio 14.3** ★★☆. Demuestra que si $f\sim\sum a_nx^{-n}$ y $h\sim\sum b_nx^{-n}$, entonces $fh\sim\sum c_nx^{-n}$ con $c_n=\sum_{k=0}^na_kb_{n-k}$.

**Pista.** Escribe $f=S_N^a+r_N$, $h=S_N^b+s_N$ con $r_N,s_N=o(x^{-N})$ y multiplica.

**Solución.** $fh=S_N^aS_N^b+S_N^as_N+S_N^br_N+r_Ns_N$. Como $S_N^a$ y $S_N^b$ son acotadas, $S_N^as_N$, $S_N^br_N$ y $r_Ns_N$ son $o(x^{-N})$. Y $S_N^aS_N^b=\sum_{n=0}^{2N}c_nx^{-n}$ difiere de $\sum_{n\le N}c_nx^{-n}$ por términos de orden $x^{-(N+1)}$ o menor, que son $o(x^{-N})$. Entonces $x^N\big(fh-\sum_{n\le N}c_nx^{-n}\big)\to0$.

**Ejercicio 14.4** ★☆☆. Con el teorema del punto de silla, calcula el primer término de $I(\lambda)=\int_{-\infty}^{\infty}e^{i\lambda t^2}dt$ y comprueba que coincide con el valor de Fresnel, $\int_{-\infty}^\infty\cos(\lambda t^2)dt=\sqrt{\pi/(2\lambda)}$.

**Pista.** $f(t)=it^2$, $f''=2i$. La dirección es $\varphi=(\pi-\pi/2)/2$.

**Solución.** La silla es $t=0$, $f''=2i$, $\varphi=\pi/4$, $f(0)=0$, $g=1$: $I\sim e^{i\pi/4}\sqrt{2\pi/(2\lambda)}=e^{i\pi/4}\sqrt{\pi/\lambda}$. Su parte real es $\sqrt{\pi/\lambda}\cos\tfrac\pi4=\sqrt{\pi/(2\lambda)}$, que es el valor de Fresnel (y la fórmula es exacta aquí).

**Ejercicio 14.5** ★★☆. Para $\operatorname{Ai}(w)$, con $\zeta=\tfrac23w^{3/2}$, halla las semirrectas $\arg w\in(-\pi,\pi]$ donde (a) $\zeta$ es real, (b) $\zeta$ es imaginaria pura. Di cuál es de Stokes y cuál de anti-Stokes, y en qué zonas domina $e^{-\zeta}$.

**Pista.** $\arg\zeta=\tfrac32\arg w$ y $e^{-\zeta}$ domina a $e^{\zeta}$ cuando $\operatorname{Re}\zeta<0$.

**Solución.** (a) $\tfrac32\theta\in\pi\mathbb Z$: $\theta=0,\pm\tfrac{2\pi}3$ (Stokes: $\zeta$ real, una exponencial domina al máximo; en $\theta=\pm2\pi/3$ es $\zeta<0$ y se enciende $e^{+\zeta}$; en $\theta=0$ la que está presente, $e^{-\zeta}$, es la subdominante y no hay encendido). (b) $\tfrac32\theta\in\tfrac\pi2+\pi\mathbb Z$: $\theta=\pm\tfrac\pi3,\pi$ (anti-Stokes: $\lvert e^{\zeta}\rvert=\lvert e^{-\zeta}\rvert$). $\operatorname{Re}\zeta<0$ cuando $\tfrac\pi3<\lvert\theta\rvert\le\pi$: ahí domina $e^{-\zeta}$.

**Ejercicio 14.6** ★★☆. Comprueba que para $\nu=\tfrac12$ el desarrollo de Hankel de $J_\nu$ se reduce a su primer término y da exactamente $J_{1/2}(x)=\sqrt{2/(\pi x)}\operatorname{sen}x$.

**Pista.** $a_k(\nu)$ contiene el factor $4\nu^2-1^2$.

**Solución.** Con $\nu=\tfrac12$, $4\nu^2-1=0$ y entonces $a_k(\tfrac12)=0$ para $k\ge1$. Queda $J_{1/2}(x)\sim\sqrt{2/(\pi x)}\cos\omega$ con

$$
\omega=x-\tfrac\pi4-\tfrac\pi4=x-\tfrac\pi2,
$$

y $\cos(x-\tfrac\pi2)=\operatorname{sen}x$. Es exacto porque la serie no tiene más términos.

**Ejercicio 14.7** ★★★. Una silla **degenerada**: calcula el orden en $\lambda$ de $I(\lambda)=\int_{\mathbb R}e^{i\lambda t^3/3}dt$, donde $f(t)=it^3/3$ tiene $f'(0)=f''(0)=0$. Relaciónalo con $\operatorname{Ai}(0)=1/(3^{2/3}\Gamma(2/3))=0{,}355028$.

**Pista.** Cambia $t=\lambda^{-1/3}u$ y usa $\operatorname{Ai}(0)=\frac1{2\pi}\int e^{iu^3/3}du$.

**Solución.** Con $t=\lambda^{-1/3}u$, $dt=\lambda^{-1/3}du$ y $\lambda t^3/3=u^3/3$, entonces

$$
I(\lambda)=\lambda^{-1/3}\int_{\mathbb R}e^{iu^3/3}du=2\pi\operatorname{Ai}(0)\,\lambda^{-1/3}=2{,}230707\,\lambda^{-1/3}
$$

(exacto). El orden es $\lambda^{-1/3}$, no $\lambda^{-1/2}$: con $f''(z_0)=0$ el teorema no se aplica.

## Con la IA

### Prompt para la IA: Ponme a prueba con una serie asintótica

```
Dame una serie asintótica concreta (la de $x\,e^xE_1(x)$ o la de $\Gamma(x)$) y un valor de $x$. Pídeme que decida dónde truncar y que estime el error con el primer término omitido; compáralo tú con el valor exacto.
```

### Prompt para la IA: Revisa mi aplicación del punto de silla

```
Te doy una integral $\int g(z)e^{\lambda f(z)}dz$ y mi cálculo con las sillas y las direcciones $\varphi_j$. Compruébalo paso a paso: si olvidé una silla, si el camino pasa por ella, si la dirección es correcta y si coincide con un valor numérico.
```

## La idea clave

Una serie asintótica hace pequeño el error cuando la variable crece, no cuando se suman más términos, y lo mejor que logra es una precisión exponencialmente pequeña pero no nula, deteniéndose en el término más chico. Esas series salen de integrales: el método de Laplace lee el valor de $\int g\,e^{\lambda h}$ en el máximo de $h$ y el del punto de silla lo hace en el plano complejo, deformando el camino con Cauchy hasta donde el integrando no oscila. Con ellos se prueban el primer término de la fórmula de Stirling y los de las funciones de Bessel, de Neumann y de Hankel, y el fenómeno de Stokes advierte que un término invisible para la serie puede encenderse al cambiar de dirección. **Una serie asintótica no converge, pero truncada en el lugar correcto aproxima mejor que muchas que sí convergen.**

Mirando todo el curso, salió de una sola condición. En el [cap. 2](https://aaramirez.github.io/mate-variable-compleja/02-funciones-holomorfas.html) derivar en $\mathbb C$ era una rotación con cambio de escala; los [caps. 6](https://aaramirez.github.io/mate-variable-compleja/06-integracion-compleja.html) y [7](https://aaramirez.github.io/mate-variable-compleja/07-formula-integral-de-cauchy.html) la volvieron una rigidez total: el borde determina el interior y la función es analítica. Los [capítulos 9](https://aaramirez.github.io/mate-variable-compleja/09-laurent-y-singularidades.html) a [11](https://aaramirez.github.io/mate-variable-compleja/11-argumento-y-rouche.html) hicieron de las singularidades una contabilidad (residuos, ceros menos polos), y el [cap. 12](https://aaramirez.github.io/mate-variable-compleja/12-continuacion-analitica.html) mostró que una función conoce más que su fórmula. Este capítulo cierra con su uso más práctico: sin fórmula cerrada, una integral de contorno y un camino bien elegido dan la aproximación.

## Pruébate

### Pruébate

- **¿Qué distingue una serie asintótica de una convergente?**
  Respuesta: En la convergente el error baja al sumar más términos con $x$ fijo; en la asintótica baja al agrandar $x$ con el número de términos fijo, y la serie puede divergir para todo $x$.
- **¿Por qué el resto de la serie de $x\,e^xE_1(x)$ tiene el signo del primer término omitido?**
  Respuesta: Porque es $(-1)^{N+1}x^{-N-1}$ por una integral positiva, y esa integral es menor que $(N+1)!$, así que el resto es menor en módulo que el primer término omitido.
- **¿Dónde se trunca la serie de $g(x)$ y qué error se alcanza?**
  Respuesta: Justo antes del término más chico, $n\approx x$; el error queda del orden de $\sqrt{2\pi x}\,e^{-x}$, exponencialmente pequeño pero no cero.
- **¿Qué hipótesis pide el método de Laplace?**
  Respuesta: Un máximo estricto e interior de $h$ con $h''(c)<0$ y $g(c)\ne0$; si $h''(c)=0$ el orden del resultado cambia.
- **¿Por qué se deforma el camino hacia el de descenso más rápido?**
  Respuesta: Porque allí $\operatorname{Im}f$ es constante, el integrando no oscila y $\operatorname{Re}f$ baja lo más rápido posible: solo contribuye el entorno de la silla.
- **¿Qué es una línea de Stokes?**
  Respuesta: Una semirrecta donde una exponencial domina al máximo a otra; al cruzarla se enciende, de forma suave, el término exponencialmente pequeño.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la sumación de Borel y cómo asigna un valor a una serie divergente como $\sum(-1)^nn!/x^n$?
   Pista: busca «Borel summation divergent series».
2. ¿Qué enuncia el lema de Watson y cómo da todos los términos de una serie asintótica de Laplace?
   Pista: busca «Watson's lemma asymptotic expansion Laplace integral».
3. ¿Qué dice Berry sobre el ancho de la transición de Stokes y qué función error aparece?
   Pista: busca «Berry smoothing of the Stokes phenomenon erfc».

## Para saber más

### Para saber más

- [DLMF §2.3, Integrals of a real variable](https://dlmf.nist.gov/2.3) · el método de Laplace y el lema de Watson, con términos de orden superior, en inglés
- [DLMF §2.11, Remainder terms; Stokes phenomenon](https://dlmf.nist.gov/2.11) · cotas del resto, mejora exponencial y la definición de línea de Stokes, en inglés
- [DLMF §5.11, Asymptotic expansions of the gamma function](https://dlmf.nist.gov/5.11) · la serie de Stirling, sus coeficientes y las cotas de error, en inglés
- [DLMF §9.7, Airy functions: asymptotic expansions](https://dlmf.nist.gov/9.7) · los desarrollos de Ai y Bi y sus sectores de validez, en inglés
- [DLMF §10.17, Bessel functions: asymptotic expansions](https://dlmf.nist.gov/10.17) · los desarrollos de Hankel para J_\nu, Y_\nu y H^{(1,2)}_\nu, en inglés
- [Stokes phenomenon](https://en.wikipedia.org/wiki/Stokes_phenomenon) · el fenómeno de Stokes en la función de Airy y su historia, en inglés
- [scipy.special.gamma](https://docs.scipy.org/doc/scipy/reference/generated/scipy.special.gamma.html) · la función gamma de SciPy, con sus límites de desbordamiento, en inglés
