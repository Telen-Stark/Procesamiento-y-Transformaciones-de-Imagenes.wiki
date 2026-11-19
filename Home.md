# ¡Bienvenidxs a nuestra wiki!

## Procesamiento Paralelo de Imágenes BMP (8 Transformaciones)
¡Bienvenido a la Wiki de Image Transformations! Este proyecto es un sistema de procesamiento digital de imágenes de gran escala, desarrollado en lenguaje **C**.
El objetivo principal es tomar 10 imágenes de gran formato (resoluciones mayores a 2000x2000 pixeles) y aplicarles transformaciones visuales de manera simultánea (en paralelo) usando la tecnología **OpenMP** para aprovechar todos los núcleos del procesador.

## Tabla de contenidos
* ¿Cómo funciona el proyecto por dentro?
* Manejo de imágenes mediante la librería (`img_trans_v2.h`)
* Paralelización (`demo_lib_v2.c`)
* Demostración Visual de las Transformaciones
* Métricas y Comparativa de Rendimiento
* Resumen del Avance (13 de Noviembre)

## ¿Cómo funciona el proyecto por dentro?

Cuando procesamos una imagen BMP de 24 bits a bajo nivel, la computadora no ve "colores", ve una secuencia binaria de píxeles en orden Azul, Verde y Rojo (BGR). Además, los archivos BMP tienen una regla especial: cada fila debe tener un tamaño múltiplo de 4 bytes. Si no lo cumple, se añaden bytes de relleno llamados padding.

El flujo de nuestro sistema para cada una de las 10 imágenes sigue este camino:

[aqui voy a poner un diagramita cuando descubra como jeje]

## Manejo de imágenes mediante la librería (`img_trans_v2.h`)

### 1. Conversión a Escala de Grises e Histograma (`img2gray`)

Para convertir una imagen a escala de grises, no basta con promediar los colores. El ojo humano es más sensible al color verde que al azul. Por eso aplicamos la siguiente fórmula:
$$\text{Gris} = 0.21 \cdot R + 0.72 \cdot G + 0.07 \cdot B$$

¿Cómo lo hace el código?
* **Lectura de la Cabecera:** Primero leemos los primeros 54 bytes del archivo BMP para saber el ancho, alto y dónde empiezan los píxeles reales.
```
// Leemos la cabecera original y la copiamos tal cual al nuevo archivo
unsigned char header[54];
fread(header, sizeof(unsigned char), 54, image);
fwrite(header, sizeof(unsigned char), 54, outputImage);
```

* **Cálculo del Padding por Fila:** Calculamos los bytes extra requeridos para que la fila sea múltiplo de 4.
```
int row_padded = (width * 3 + 3) & (~3);
```

* **Transformación Pixel por Pixel:** Recorremos fila por fila, calculamos el valor gris y guardamos cuántas veces aparece cada nivel de brillo (0 al 255) para el archivo de histograma.
```
unsigned char pixel = (unsigned char)(0.21 * r + 0.72 * g + 0.07 * b);
row[idx]     = pixel; // Canal Azul
row[idx + 1] = pixel; // Canal Verde
row[idx + 2] = pixel; // Canal Rojo

// Contamos la frecuencia del color para el histograma
ab[b]++; ag[g]++; ar[r]++;
```

### 2. Inversión Horizontal: `invHorizontal()`
Esta función crea un efecto espejo de izquierda a derecha.

* **Gestión de Memoria Dinámica (`malloc`):** Como procesamos imágenes de gran formato (más de 2000 píxeles de ancho), no sabemos su tamaño exacto hasta abrir el archivo. Por ello, usamos `malloc` para reservar espacio en la memoria RAM de forma dinámica. En esta función reservamos **dos bufers** del tamaño exacto de una fila (`row_padded`): uno para leer la fila original (`in_row`) y otro para armar la fila invertida (`out_row`) sin sobrescribir datos antes de tiempo.
```
unsigned char *in_row = (unsigned char *)malloc(row_padded);  // Fila original
unsigned char *out_row = (unsigned char *)malloc(row_padded); // Fila espejo
```

* **Los índices:** Leemos los píxeles de izquierda a derecha ($x$), pero los escribimos en la fila de salida en la posición invertida $(\text{ancho} - 1 - x)$.
```
for (int x = 0; x < width; x++) {
    int src_idx = x * 3;                   // Posición original
    int dst_idx = (width - 1 - x) * 3;     // Posición invertida

    out_row[dst_idx + 0] = in_row[src_idx + 0]; // Azul
    out_row[dst_idx + 1] = in_row[src_idx + 1]; // Verde
    out_row[dst_idx + 2] = in_row[src_idx + 2]; // Rojo
}
```

### 3. Inversión Vertical: `invVertical()`
Esta función voltea la imagen de arriba hacia abajo.

* **Gestión de Memoria Dinámica (malloc):** A diferencia de la inversión horizontal, aquí no necesitamos alterar el orden interno de los píxeles dentro de una misma fila, sino únicamente cambiar el orden en el que se escriben las filas completas. Por eso, solo reservamos un único bufer temporal (row) con malloc del tamaño de row_padded, el cual se reutiliza como puente para transportar cada fila leída hacia el archivo de salida.
```
unsigned char *row = (unsigned char *)malloc(row_padded); // Único búfer puente
```

* **La lectura inversa:** En lugar de leer desde la fila $0$ hasta la última, colocamos el puntero del archivo en la última fila y leemos hacia atrás usando `fseek`. 
```
// Empezamos en la última fila (height - 1) y bajamos hasta la 0
for (int i = height - 1; i >= 0; i--) {
    fseek(image, pixel_offset + (long)i * row_padded, SEEK_SET);
    fread(row, sizeof(unsigned char), row_padded, image);
    fwrite(row, sizeof(unsigned char), row_padded, outputImage);
}
```

### 4. Desenfoque por Kernel definido: `blur()`
Esta función aplica un efecto de suavizado promediando los colores de los píxeles vecinos dentro de un radio definido (`kernel_size`, configurado a `50` en nuestras pruebas). Se aplica tanto a color (`blur_color`) como en escala de grises (`blur_bn`).

* **Gestión de Memoria (Punteros Dobles `**`):** A diferencia de las inversiones anteriores que solo necesitaban 1 o 2 filas en RAM, para desenfocar un píxel necesitamos conocer los píxeles de arriba y de abajo. Por ello, reservamos **tres matrices completas** en memoria dinámica (`input_rows`, `temp_rows` y `output_rows`) usando arreglos de punteros (`malloc`) para cargar toda la imagen.
```
unsigned char** input_rows  = (unsigned char**)malloc(height * sizeof(unsigned char*));
unsigned char** temp_rows   = (unsigned char**)malloc(height * sizeof(unsigned char*));
unsigned char** output_rows = (unsigned char**)malloc(height * sizeof(unsigned char*));
```

* **Optimización en 2 pasitos:** Calcular un kernel de 50x50 directamente exigiría 2,500 operaciones por píxel. Para evitar que el tiempo de ejecución se dispare, dividimos el filtro en dos pasadas, la primera horizontal que se guarda en `temp_rows`, y luego vertical guardándolo en `output_rows`, reduciendo la carga a solo 100 operaciones por píxel (50 + 50).
```
// Paso 1: Promedio horizontal hacia matriz temporal
for (int dx = -k; dx <= k; dx++) {
    sumB += input_rows[y][idx + 0];
    sumG += input_rows[y][idx + 1];
    sumR += input_rows[y][idx + 2];
    count++;
}
temp_rows[y][index + 0] = sumB / count;
```

### 5.Detección de Bordes Verticales (Gradiente en X): `bordesX()`
Esta función resalta los contornos verticales de la imagen en escala de grises mediante el Operador de Sobel (derivada parcial respecto al eje X).

* **Gestión de memoria (`malloc` vs `calloc`):** Cargamos la imagen de entrada con `malloc`, pero para la matriz de salida (out_rows) utilizamos `calloc`. Esto garantiza que toda la imagen resultante inicie rellena de ceros (color negro puro), evitando que los bordes exteriores de 1 píxel que no procesa el kernel queden con "basura" de memoria.
```
in_rows[y]  = (unsigned char *)malloc(row_padded);
out_rows[y] = (unsigned char *)calloc(row_padded, sizeof(unsigned char)); // Inicializa en negro (0)
```

* **Convolución con Kernel Sobel $G_x$:** Deslizamos una matriz de 3x3 sobre cada píxel para medir cambios bruscos de intensidad de izquierda a derecha. Si la diferencia es alta, el píxel se pinta de blanco, pero si es uniforme, se queda negro.
```
int Gx[3][3] = {
    {-1, 0, 1},
    {-2, 0, 2},
    {-1, 0, 1}
};
// Multiplicación de vecinos por los pesos de la matriz
sumB += in_rows[y + ky][idx + 0] * weight;
```

### 6. Detección de Bordes Horizontales (Gradiente en Y): `bordesY()`
Complementa a la función anterior detectando las líneas y contornos horizontales de la imagen en escala de grises (derivada parcial respecto al eje Y).

* **Convolución con Kernel Sobel $G_y$:** Utiliza exactamente la misma arquitectura matricial de memoria dinámica, pero rota los pesos de la matriz de convolución $90^\circ$ para detectar cambios de brillo de arriba hacia abajo. Además, aplica saturación (abs() y tope en 255) para evitar desbordamientos de color.
```
int Gy[3][3] = {
    {-1, -2, -1},
    { 0,  0,  0},
    { 1,  2,  1}
};
// Valor absoluto y control de saturación (0 a 255)
sumB = abs(sumB); if (sumB > 255) sumB = 255;
```

## Paralelización (`demo_lib_v2.c`)
El archivo principal controla el tiempo y reparte el trabajo entre hilos del procesador.

**¿Cómo logramos que 8 cosas sucedan al mismo tiempo sin que la compu muera en el intento?**
Utilizamos OpenMP. En lugar de procesar una transformación tras otra (lo que tardaría 8 veces más), le indicamos al procesador que cree una zona de secciones paralelas:
```
#pragma omp parallel
{
    #pragma omp sections
    {
        #pragma omp section
        { invHorizontal("img_grises.bmp", out_h_bn); }      // 1. Espejo Horiz. Grises
        #pragma omp section
        { invVertical("img_grises.bmp", out_v_bn); }        // 2. Espejo Vert. Grises
        #pragma omp section
        { invHorizontal(imagenes[i], out_h_color); }        // 3. Espejo Horiz. Color
        #pragma omp section
        { invVertical(imagenes[i], out_v_color); }          // 4. Espejo Vert. Color
        #pragma omp section
        { blur("img_grises.bmp", out_blur_bn, 50); }        // 5. Desenfoque Grises (K=50)
        #pragma omp section
        { blur(imagenes[i], out_blur_color, 50); }          // 6. Desenfoque Color (K=50)
        #pragma omp section
        { bordesX("img_grises.bmp", out_bx); }              // 7. Bordes Verticales (Sobel X)
        #pragma omp section
        { bordesY("img_grises.bmp", out_by); }              // 8. Bordes Horizontales (Sobel Y)
    }
}
```

En palabras sencillas: **OpenMP** toma las 8 tareas y le asigna una a cada hilo o núcleo disponible de tu computadora, ejecutándose exactamente al mismo tiempo.

## Demostración Visual de las Transformaciones
A continuación se ilustra el flujo y el resultado final que produce el programa al procesar una imagen de prueba:

### Paso 1: Conversión de Original a Escala de Grises

| Imagen de entrada | Imagen en Escala de Grises |
| :---: | :---: |
| <img src="https://github.com/Telen-Stark/Procesamiento-y-Transformaciones-de-Imagenes/blob/main/imagenes/img9.jpg?raw=true" width="300"> | <img src="https://github.com/Telen-Stark/Procesamiento-y-Transformaciones-de-Imagenes/blob/main/imagenes/img_grises.jpg?raw=true" width="300"> |

### Paso 2: Las 8 Transformaciones Paralelas Resultantes

| Transformación | Imagen de Entrada | Imagen Resultante |
| :---: | :---: | :---: |
| Inversión Horizontal Grises (`inv_hor_bn`) | <img src="https://github.com/Telen-Stark/Procesamiento-y-Transformaciones-de-Imagenes/blob/main/imagenes/img_grises.jpg?raw=true" width="300"> | <img src="https://github.com/Telen-Stark/Procesamiento-y-Transformaciones-de-Imagenes/blob/main/imagenes/gris_horizontal.jpg?raw=true" width="300"> |
| Inversión Vertical Grises (`inv_ver_bn`) | <img src="https://github.com/Telen-Stark/Procesamiento-y-Transformaciones-de-Imagenes/blob/main/imagenes/img_grises.jpg?raw=true" width="300"> | <img src="https://github.com/Telen-Stark/Procesamiento-y-Transformaciones-de-Imagenes/blob/main/imagenes/gris_vertical.jpg?raw=true" width="300"> |
| Inversión Horizontal Color (`inv_hor_color`) | <img src="https://github.com/Telen-Stark/Procesamiento-y-Transformaciones-de-Imagenes/blob/main/imagenes/img9.jpg?raw=true" width="300"> | <img src="https://github.com/Telen-Stark/Procesamiento-y-Transformaciones-de-Imagenes/blob/main/imagenes/color_horizontal.jpg?raw=true" width="300"> |
| Inversión Vertical Color (`inv_ver_color`) | <img src="https://github.com/Telen-Stark/Procesamiento-y-Transformaciones-de-Imagenes/blob/main/imagenes/img9.jpg?raw=true" width="300"> | <img src="https://github.com/Telen-Stark/Procesamiento-y-Transformaciones-de-Imagenes/blob/main/imagenes/color_vertical.jpg?raw=true" width="300"> |
| Desenfoque Grises (`blur_bn`) | <img src="https://github.com/Telen-Stark/Procesamiento-y-Transformaciones-de-Imagenes/blob/main/imagenes/img_grises.jpg?raw=true" width="300"> | <img src="https://github.com/Telen-Stark/Procesamiento-y-Transformaciones-de-Imagenes/blob/main/imagenes/blur_bn.jpg?raw=true" width="300"> |
| Desenfoque Color (`blur_color`) | <img src="https://github.com/Telen-Stark/Procesamiento-y-Transformaciones-de-Imagenes/blob/main/imagenes/img9.jpg?raw=true" width="300"> | <img src="https://github.com/Telen-Stark/Procesamiento-y-Transformaciones-de-Imagenes/blob/main/imagenes/blur_color.jpg?raw=true" width="300"> |
| Detección de bordes (Gradiente X) (`bordes_x`) | <img src="https://github.com/Telen-Stark/Procesamiento-y-Transformaciones-de-Imagenes/blob/main/imagenes/img_grises.jpg?raw=true" width="300"> | <img src="https://github.com/Telen-Stark/Procesamiento-y-Transformaciones-de-Imagenes/blob/main/imagenes/bordes_x.jpg?raw=true" width="300"> |
| Detección de bordes (Gradiente Y) (`bordes_y`) | <img src="https://github.com/Telen-Stark/Procesamiento-y-Transformaciones-de-Imagenes/blob/main/imagenes/img_grises.jpg?raw=true" width="300"> | <img src="https://github.com/Telen-Stark/Procesamiento-y-Transformaciones-de-Imagenes/blob/main/imagenes/bordes_y.jpg?raw=true" width="300"> |

## Métricas de Rendimiento y Comparativa entre Equipos
Probamos nuestro programa procesando el lote completo de 10 imágenes pesadas (>2000px de ancho/alto) realizando 8 transformaciones simultáneas por imagen.

### Especificaciones de Hardware Evaluado

| Componente | Máquina de Vale| Máquina de Mich| Máquina de Karen |
| --- | --- | --- | --- |
| Procesador |  Apple M2 | Apple M4 Pro | 13th Gen Intel(R) Core(TM) i5-13420H |
| Núcleos |  8 | 12 | 8 |
| Frecuencia de operación |  3.49 GHz | 4.5 GHz | 2.10 GHz |
| Memoria RAM |  24GB | 24GB | 24GB |
| Sistema Operativo |  macOS | macOS | Windows |

### Tiempos de Procesamiento (4 transformaciones - Avance 1)

| No. de Threads | Tiempo Vale | Tiempo Mich | Tiempo Karen |
| --- | --- | --- | --- |
| 4 | 2.385262 | 1.825027 | 2.419 |
| 10 | 2.258745 | 1.207981 | 2.334 |
| 25 | 2.205196 | 1.080578 | 2.292 |
| 50 | 2.257733 | 1.298556 | 2.288 |
| 80 | 2.444977 | 1.125674 | 2.611 |
| 100 | 2.798208 | 1.096753 | 2.402 |
| 160 | 2.307326 | 1.144405 | 2.369 |
| 200 | 2.608322 | 1.316781 | 2.609 |
| 400 | 2.433432 | 1.104456 | 2.466 |
| 800 | 2.763979 | 1.137886 | 2.277 |
| 1500 | 2.2973 | 1.062567 | 2.264 |
| Promedio final | 2.432770909 | 1.218242182 | 2.393727273 |

### Gráfica Comparativa de Tiempos (Avance 1)

<img src="https://github.com/Telen-Stark/Procesamiento-y-Transformaciones-de-Imagenes/blob/main/imagenes/Gr%C3%A1fica%20comparativa%20de%20tiempos%20(4%20transformaciones).png?raw=true" width="600">


### Tiempos de Procesamiento (8 transformaciones - Avance 2)

En el segundo avance se realizaron pruebas de rendimiento procesando 10 imágenes BMP de gran tamaño, aplicando 8 transformaciones mediante OpenMP. Se evaluaron diferentes cantidades de hilos (threads) en los tres equipos para analizar su impacto en el tiempo total de ejecución.

| No. de Threads | Tiempo Vale (s) | Tiempo Mich (s) | Tiempo Karen (s) |
| --- | --- | --- | --- |
| 4 | 46.377504 | 31.567799 | 35.434 |
| 10 | 46.807957 | 31.902456 | 38.408 |
| 25 | 47.001149 | 31.831135 | 39.800 |
| 50 | 46.916285 | 32.033893 | 41.999 |
| 80 | 46.461719 | 31.989500 | 41.278 |
| 100 | 46.414852 | 32.001101 | 39.641 |
| 160 | 46.596398 | 32.046853 | 35.093 |
| 200 | 46.782877 | 32.064070 | 34.778 |
| 400 | 46.373726 | 32.128828 | 39.018 |
| 800 | 46.827848 | 32.097044 | 38.351 |
| 1500 | 46.269312 | 32.028362 | 34.577 |
| **Promedio de las mediciones** | **46.620875** | **31.971913** | **38.034273** |


### Gráfica Comparativa de Tiempos (Avance 2)

La siguiente gráfica muestra el comportamiento de los tiempos de ejecución de los tres equipos al variar la cantidad de threads, manteniendo las 8 transformaciones del segundo avance.

<img src="https://github.com/Telen-Stark/Procesamiento-y-Transformaciones-de-Imagenes/blob/main/imagenes/Grafica_comparativa_Avance_2.png?raw=true" width="700">


### Análisis de Resultados (Avance 1)
**¿Por qué un equipo fue más rápido?** Las computadoras con más núcleos e hilos (como el Equipo de Mich) pueden procesar las 4 transformaciones de OpenMP de manera 100% independiente, sin tener que esperar a que se libere la CPU.

**El cuello de botella de la memoria:** Al procesar imágenes gigantes (>2000px), el disco duro lee y escribe muchos megabytes constantemente (`fread`/`fwrite`). Las computadoras con disco de estado sólido (SSD NVMe) más rápido ganaron ventaja en tiempo real.


### Análisis de Resultados (Avance 2)

**1. Comparación del rendimiento entre equipos**

Durante el segundo avance se observó una diferencia significativa en los tiempos de ejecución de los tres equipos al realizar las 8 transformaciones.

- **Equipo de Mich (Apple M4 Pro):** presentó el mejor rendimiento, con un promedio de 31.97 segundos.
- **Equipo de Karen (Intel Core i5-13420H):** obtuvo un promedio de 38.03 segundos, posicionándose en segundo lugar.
- **Equipo de Vale (Apple M2):** registró un promedio de 46.62 segundos, siendo el equipo con mayor tiempo de procesamiento.

El equipo de Mich fue aproximadamente un 31.4% más rápido que el de Vale, considerando la reducción del tiempo de ejecución, y un 15.9% más rápido que el de Karen.

**2. Impacto del número de threads**

A pesar de aumentar la cantidad de threads desde 4 hasta 1500, no se observó una reducción significativa y sostenida del tiempo de ejecución.

En los equipos de Vale y Mich los tiempos permanecieron relativamente constantes, mientras que el equipo de Karen presentó mayores fluctuaciones.

Esto indica que aumentar el número de threads no garantiza una mejora del rendimiento, especialmente cuando la cantidad de hilos supera los recursos físicos disponibles en el procesador.

**3. Incremento de la carga computacional**

A diferencia del primer avance, que realizaba 4 transformaciones de inversión horizontal y vertical, el segundo avance incorporó cuatro operaciones adicionales:

- Desenfoque en escala de grises.
- Desenfoque a color.
- Detección de bordes mediante Sobel X.
- Detección de bordes mediante Sobel Y.

Estas nuevas operaciones requieren un mayor número de cálculos por píxel y un uso adicional de memoria dinámica.

Por esta razón, los tiempos de procesamiento aumentaron considerablemente respecto al primer avance.

**4. Limitaciones de la paralelización**

La paralelización mediante OpenMP permite distribuir las transformaciones en secciones independientes. Sin embargo, el desempeño también depende del acceso a memoria, las operaciones de lectura y escritura de archivos y el costo computacional de cada transformación.

El desenfoque y la detección de bordes requieren procesar múltiples píxeles vecinos, lo que representa una carga considerablemente mayor que las inversiones horizontal y vertical.

Además, crear una cantidad excesiva de threads puede generar sobrecarga de administración sin proporcionar una mejora proporcional.

**5. Conclusión del Avance 2**

Los resultados demuestran que el rendimiento del procesamiento paralelo depende tanto de las características del hardware como de la complejidad de las operaciones realizadas.

El equipo con procesador Apple M4 Pro obtuvo el menor tiempo de ejecución promedio. Sin embargo, ninguno de los tres equipos mostró mejoras sostenidas al incrementar excesivamente el número de threads.

Por lo tanto, se concluye que la optimización del programa no consiste únicamente en aumentar la cantidad de hilos, sino también en mejorar la distribución de tareas, reducir los accesos innecesarios a memoria y optimizar las operaciones de procesamiento de imágenes.
