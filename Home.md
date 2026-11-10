# Bienvenidxs a nuestra wiki!

## Avance 1: Procesamiento Paralelo de Imágenes BMP (4 Transformaciones)
Bienvenido a la documentación del primer avance del proyecto. En este módulo desarrollamos una solución de alto rendimiento en C con OpenMP para aplicar transformaciones digitales sobre imágenes de gran formato (resoluciones superiores a 2000x2000 píxeles) procesando hasta 4 transformaciones de forma paralela por cada imagen.

## Tabla de contenidos
* Arquitectura del Sistema y Flujo de Procesamiento
* Documentación Explicativa de la Librería (img_trans_v2.h)
* Estrategia de Paralelización y Multiprocesamiento (demo_lib_v2.c)
* Demostración Visual del Pipeline y Transformaciones
* Métricas de Rendimiento y Comparativa entre Equipos
* Estado de los Entregables al 13 de Noviembre

## Arquitectura del Sistema y Flujo de Procesamiento
El sistema procesa archivos de imagen en formato BMP de 24 bits (BGR) de forma binaria. Cada iteración lee una imagen original de alta resolución, la convierte a escala de grises para generar la base y el histograma, y posteriormente dispara 4 transformaciones concurrentes mediante hilos de ejecución.

## Documentación de la Librería (`img_trans_v2.h`)
El procesamiento de imágenes BMP exige manipular directamente la cabecera de 54 bytes y asegurar la alineación de memoria por fila (_row padding_) a múltiplos de 4 bytes.

### 1. Conversión a Escala de Grises e Histograma: `img2gray()`
* **Propósito:** Transforma la imagen de 24 bits (BGR) a escala de grises y calcula la distribución de frecuencias de los canales de color, guardándolos en `histogramas.txt`.
* **Ecuación de Luminancia NTSC:**
$$\text{Gris} = 0.21 \cdot R + 0.72 \cdot G + 0.07 \cdot B$$
* **Implementación:**
```
// Leemos y replicamos dinámicamente el pixel_offset de la cabecera BMP
unsigned char header[54];
fread(header, sizeof(unsigned char), 54, image);
unsigned int pixel_offset = *(unsigned int*)&header[10];

fseek(image, 0, SEEK_SET);
unsigned char *full_header = (unsigned char *)malloc(pixel_offset);
fread(full_header, 1, pixel_offset, image);
fwrite(full_header, 1, pixel_offset, outputImage);

int width = *(int*)&header[18];
int height = abs(*(int*)&header[22]);
int row_padded = (width * 3 + 3) & (~3); // Cálculo de Padding de 4 bytes

for (int y = 0; y < height; y++) {
    fread(row, sizeof(unsigned char), row_padded, image);
    for (int x = 0; x < width; x++) {
        int idx = x * 3;
        unsigned char b = row[idx + 0];
        unsigned char g = row[idx + 1];
        unsigned char r = row[idx + 2];

        ab[b]++; ag[g]++; ar[r]++; // Registro de frecuencias para histograma

        unsigned char pixel = (unsigned char)(0.21 * r + 0.72 * g + 0.07 * b);
        row[idx]     = pixel;
        row[idx + 1] = pixel;
        row[idx + 2] = pixel;
    }
    fwrite(row, sizeof(unsigned char), row_padded, outputImage);
}
```
### 2. Inversión Horizontal: `invHorizontal()`
* **Propósito:** Realiza un espejo horizontal de la imagen cambiando la orientación de los píxeles de izquierda a derecha.
* **Manejo de Memoria:** Invierte los índices de las columnas dentro de cada fila manteniendo el bloque de bytes vacíos (padding) al final de la fila.
* **Implementación:**
```
for (int y = 0; y < height; y++) {
    fread(in_row, sizeof(unsigned char), row_padded, image);
    for (int x = 0; x < width; x++) {
        int src_idx = x * 3;
        int dst_idx = (width - 1 - x) * 3;

        out_row[dst_idx + 0] = in_row[src_idx + 0]; // Canal B
        out_row[dst_idx + 1] = in_row[src_idx + 1]; // Canal G
        out_row[dst_idx + 2] = in_row[src_idx + 2]; // Canal R
    }
    // Preservar los bytes de padding al final de la fila
    for (int p = width * 3; p < row_padded; p++) {
        out_row[p] = in_row[p];
    }
    fwrite(out_row, sizeof(unsigned char), row_padded, outputImage);
}
```
### 3. Inversión Vertical: `invVertical()`
* **Propósito:** Invierte la orientación de la imagen de arriba hacia abajo.
* **Manejo de Archivo:** Lee las filas en sentido descendente ($y = \text{height} - 1 \dots 0$) utilizando reposicionamiento directo con `fseek` en el archivo binario.  
* **Implementación:**
```
for (int i = height - 1; i >= 0; i--) {
    fseek(image, pixel_offset + (long)i * row_padded, SEEK_SET);
    fread(row, sizeof(unsigned char), row_padded, image);
    fwrite(row, sizeof(unsigned char), row_padded, outputImage);
}
```
### 4. Desenfoque (Kernel Suavizador): `desenfoque()`
* **Propósito:** Aplica un filtro de suavizado a partir de una matriz/kernel definible.   * **Optimización Separable:** Ejecuta la convolución en dos fases (filtro horizontal en memoria seguido de filtro vertical), reduciendo la complejidad algorítmica y acelerando el cálculo en matrices grandes.

### 5. Vuelta al color: `gray2color()`
* **Propósito:* Toma una imagen monocromática y le aplica un ajuste de tono cálido modificando las ganancias de los canales BGR de forma directa.

## Estrategia de Paralelización y Multiprocesamiento (`demo_lib_v2.c`)
El programa ejecutable procesa las 10 imágenes pesadas secuencialmente. Por cada imagen, tras obtener la versión base en escala de grises, delega a OpenMP la ejecución simultánea de 4 transformaciones:
```
#pragma omp parallel
{
    #pragma omp sections
    {
        #pragma omp section
        {
            // Transformación 1: Inversión Horizontal en Grises
            invHorizontal("img_grises.bmp", out_h_bn);
        }
        #pragma omp section
        {
            // Transformación 2: Inversión Vertical en Grises
            invVertical("img_grises.bmp", out_v_bn);
        }
        #pragma omp section
        {
            // Transformación 3: Inversión Horizontal a Color
            invHorizontal(imagenes[i], out_h_color);
        }
        #pragma omp section
        {
            // Transformación 4: Inversión Vertical a Color
            invVertical(imagenes[i], out_v_color);
        }
    }
}
```
## Demostración Visual del Pipeline y Transformaciones
A continuación se muestra el comportamiento de cada paso sobre la `img1.bmp` del dataset de gran formato (>2000px):

### Paso 1: Lectura Original y Conversión a Escala de Grises
Imagen de entrada (Gran Formato) | Escala de Grises (`img2gray`)

### Paso 2: Ejecución de las 4 Transformaciones Paralelas

##Métricas de Rendimiento y Comparativa entre Equipos
Pruebas ejecutadas procesando el lote completo de 10 imágenes BMP de gran formato (>2000px) con 4 transformaciones concurrentes.