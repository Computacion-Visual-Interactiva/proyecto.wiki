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
## Control y movimiento de la cámara
Anteriormente, la interacción con la cámara era limitada y no permitía un movimiento natural por la escena. Se implementaron controles de cámara para permitir el movimiento libre y la exploración del entorno en 3D utilizando controles estándar (W, A, S, D para desplazarse, ratón para mirar alrededor).

Implementación técnica:

* Se utilizó la clase FirstPersonCamera del motor gráfico Diligent.
* Las actualizaciones de la cámara se integraron directamente en el ciclo de renderizado (método Update).
* Se actualiza la matriz de vista-proyección en tiempo real para asegurar una respuesta natural a la interacción del usuario.

```
void Tutorial03_Texturing::Update(double CurrTime, double ElapsedTime)
{
    m_Camera.Update(m_InputController, static_cast<float>(ElapsedTime));

    const auto SurfT = GetSurfacePretransformMatrix(float3{0, 0, 1});
    m_WorldViewProj = m_Camera.GetViewMatrix() * SurfT * m_Camera.GetProjMatrix();
}
```

## Generación y renderizado del cielo
El proyecto anteriormente carecía de un contexto ambiental, haciendo que la mariposa se viera aislada y poco realista en un espacio vacío. Se implementó un cielo utilizando una imagen panorámica (equirectangular) para crear un fondo realista e inmersivo.

* Se utilizó un triángulo que cubre toda la pantalla (full-screen triangle) para proyectar eficientemente la imagen panorámica como fondo.
* Se crearon shaders específicos SkySphere.hlsl que mapean correctamente la imagen equirectangular.
* Se calculó una matriz de vista-proyección invertida sin traslación para mantener el cielo estático respecto a los movimientos de la cámara, dando una sensación realista de distancia.

### Aspectos clave del shader:
```
// Shader de vértices 
float4 VSMain(uint vertexID : SV_VertexID) : SV_POSITION {
    float2 pos = float2((vertexID << 1) & 2, vertexID & 2);
    float4 projectedPos = mul(float4(pos * 2 - 1, 0, 1), CB.InvRotProj);
    return projectedPos;
}

// Shader de píxeles 

float4 PSMain(...) : SV_TARGET {
    float3 direccion = normalize(worldPosition.xyz);
    float2 uv = direccionAUV(direccion);
    return SkyTex.Sample(Sampler, uv);
}
```
