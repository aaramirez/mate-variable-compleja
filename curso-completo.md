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
