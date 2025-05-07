
<!--StartFragment--><h2 data-pm-slice="1 1 []"><span>Inspiración: </span><span><em>Morpho rhodopteron</em></span></h2><p><span>La mariposa </span><span><strong>Morpho rhodopteron</strong></span><span> destaca por la belleza única de sus alas translúcidas y brillantes, que muestran tonalidades iridiscentes que han servido como inspiración para este proyecto.</span></p><p><span>A continuación, se presenta una referencia visual:</span></p>
![Referencias](https://github.com/user-attachments/assets/49cfb34d-49a0-4e49-a507-0b043d81d120)


<!--StartFragment--><h2 data-pm-slice="1 3 []"><span>strategias de modelado exploradas</span></h2><p><span>Se exploraron varias estrategias para obtener una representación adecuada de las alas y la estructura general:</span></p><h3><span>1. Curvas Bézier mediante la fórmula de Brize</span></h3><p><span>Inicialmente, se intentó modelar las curvas naturales de las alas utilizando una adaptación de la fórmula de Brize (similar al método utilizado para simular pasto en GPU Gems Capítulo 7). Sin embargo, aunque teóricamente válida, esta solución presentó problemas para seguir correctamente la silueta, produciendo resultados visualmente inadecuados.</span></p>
Resultado con Curvas Bézier
--
 

<!--EndFragment-->
</body>
</html>

<h2><span>Implementación técnica</span></h2><h3><span>Vertex Buffer (Malla creada manualmente)</span></h3><p><span>El siguiente código ejemplifica cómo fueron introducidos los vértices directamente al Diligent Engine:</span></p><pre><code><span>void Tutorial03_Texturing::CreateVertexBuffer()
{
    struct Vertex { float3 pos; float2 uv; };

    constexpr Vertex ButterflyVerts[] = {
        // Ala superior izquierda
        {float3{6.45f, 3.6f, 0}, float2{0,1}},   // Centro (raíz)
        {float3{6.45f, 5.4f, 0}, float2{0,1}},
        {float3{9.20f, 5.35f, 0}, float2{0,1}},
        // ... resto de vértices (103 en total)
        {float3{9.74f, 6.4f, 0}, float2{0,1}}  // Último vértice
    };

    BufferDesc vbDesc;
    vbDesc.Name      = "Butterfly VB";
    vbDesc.BindFlags = BIND_VERTEX_BUFFER;
    vbDesc.Usage     = USAGE_IMMUTABLE;
    vbDesc.Size      = sizeof(ButterflyVerts);

    BufferData vbData{ButterflyVerts, vbDesc.Size};
    m_pDevice-&gt;CreateBuffer(vbDesc, &amp;vbData, &amp;m_ButterflyVertexBuffer);
}</span></code></pre><h3><span>Index Buffer</span></h3><p><span>Los índices fueron igualmente definidos manualmente para formar triángulos adecuados para el renderizado:</span></p><pre><code><span>void Tutorial03_Texturing::CreateIndexBuffer()
{
    constexpr Uint32 Indices[] = {
        // Ala superior izquierda
        1,0,2, 2,0,3,
        3,0,4, 4,0,5,
        // ... índices adicionales
        102,82,83
    };

    BufferDesc ibDesc;
    ibDesc.Name      = "Butterfly IB";
    ibDesc.BindFlags = BIND_INDEX_BUFFER;
    ibDesc.Usage     = USAGE_IMMUTABLE;
    ibDesc.Size      = sizeof(Indices);

    BufferData ibData{Indices, ibDesc.Size};
    m_pDevice-&gt;CreateBuffer(ibDesc, &amp;ibData, &amp;m_ButterflyIndexBuffer);
}</span></code></pre><h2><span>🎯 Lecciones aprendidas</span></h2><ul data-spread="false"><li><p><span>Utilizar </span><span><strong>rejillas como referencia visual</strong></span><span> simplifica considerablemente la precisión del modelado manual.</span></p></li><li><p><span>Para objetos relativamente simples y estáticos, modelar directamente en código puede ser más eficiente que importar desde herramientas externas.</span></p></li><li><p><span>Ajustar la configuración del pipeline gráfico, como la desactivación del </span><span><em>culling</em></span><span>, facilita el uso simétrico de geometría.</span></p></li></ul><h2><span>🚀 Próximos pasos</span></h2><ul data-spread="false"><li><p><span>Realizar una </span><span><strong>simetría exacta</strong></span><span> de la geometría existente.</span></p></li><li><p><span>Implementar </span><span><strong>texturas detalladas</strong></span><span> que reflejen la belleza natural de la especie real.</span></p></li><li><p><span>Desarrollar una </span><span><strong>animación básica</strong></span><span> de aleteo para agregar realismo.</span></p></li><li><p><span>Evaluar y optimizar el </span><span><strong>rendimiento del motor gráfico</strong></span><span>.</span></p></li><li><p><span>Completar la documentación detallada del proceso en el README del proyecto.</span></p></li></ul><div><hr></div><p><span>Cualquier aporte mediante </span><span><em>issues</em></span><span> o </span><span><em>pull requests</em></span><span> es bienvenido para mejorar la calidad del proyecto.</span></p><!--EndFragment-->
</body>
</html>