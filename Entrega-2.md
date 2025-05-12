## Introducción
Este documento describe de forma detallada los cambios recientes realizados para mejorar la calidad visual, la funcionalidad y la interacción del proyecto gráfico actual. Los cambios se centran principalmente en:

* Reemplazo del modelo de la mariposa
* Conversión del modelo OBJ mediante Python
* Control y movimiento de cámara
* Generación y renderizado del cielo

## Reemplazo del modelo de la mariposa

El modelo anterior de la mariposa carecía de detalle visual, lo que afectaba el realismo de la escena. Para solucionar esto, se incorporó un modelo más detallado.

![Modelo Inicial](https://github.com/user-attachments/assets/53037a93-eabf-45a4-b1c1-8b98f5cd630b)

Se puede denotar que alguno de los vértices no quedaron bien calculados por lo que se pueden ver las partes blancas, esto se puede deber al cambio de referencia para generar los vértices y el que se esta usando para las texturas.

Esto se mejoro haciendo uso de la herramienta: https://www.meshy.ai/workspace el cual genero el vertice, sus indices y las coordenadas de textura, lo cual fue generado en un archivo (.obj) y con un codigo de python se genero un archivo hpp (butterfly_verts.hpp) con la lista de vertice y indice. Ahora el modelo se carga de vértices e índices desde el archivo hpp.

## Conversión del modelo OBJ con Python

Automatizar y simplificar el proceso de convertir archivos .obj El script de Python lee posiciones de vértices y coordenadas de textura del archivo .obj este procesa esta información generando un archivo .hpp estructurado con arrays que el motor gráfico puede consumir directamente el resultado es un archivo fácil de incorporar al código del proyecto.

###Ejemplo de estructura generada:

```
namespace Butterfly {
    constexpr float ButterflyVerts[] = {
        // coordenadas de vértices (x, y, z), coordenadas de textura (u, v)
        0.5f, 0.3f, 0.0f,   0.0f, 1.0f,
        ...
    };

    constexpr Uint32 ButterflyIndices[] = {
        0, 1, 2, 2, 3, 0, ...
    };

    constexpr Uint32 ButterflyIndexCount = sizeof(ButterflyIndices) / sizeof(Uint32);
}
```
