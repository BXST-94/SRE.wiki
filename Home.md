# Informe: Recomendador explicable de productos (Amazon Electronics)

## 1. Introducción

<p align="justify">Se desarrolla un recomendador de productos que además es explicable y se verifica automáticamente que no está inventando su explicación.</p>

<p align="justify">¿Alguna vez te ha ocurrido que una tienda online te recomiende un producto, pero no explica por qué te lo recomienda? Este prototipo de sistema recomienda 5 productos según el histórico de las compras y reseñas. Después un LLM explica de manera clara por qué las recomendaciones de los productos y qué compras influyeron más en cada sugerencia.</p>

<p align="justify">Las razones provienen del modelo y el LLM solo se encarga de expresarlas en palabras. Donde un modelo matemático decide qué recomendar, y calcula por qué. Un asistente de lenguaje (llm como ChatGPT) redacta el resultado. La tercera aplicación (sin inteligencia artificial) verifica que las citas en el texto existen en las reseñas del usuario.</p>

<p align="justify">Este es un prototipo de mi tesis de maestría el cual utiliza reseñas reales de productos de electrónica en Amazon.</p>

## 2. Marco teórico de las tecnologías/librerías usadas

<p align="justify"><b>Sistema de recomendación:</b> Es un programa que, según lo que compraste y lo que compró otra gente, te recomienda algo que seguramente te podría gustar.</p>

<p align="justify"><b>SASRec (Recomendador).</b> Observa tus compras anteriores (de la más antigua a la más reciente) y te calcula cuál sería la siguiente.</p>

<p align="justify"><b>Atribución contrafactual (“por qué”):</b> Calcula las compras con más peso, lo que se hace es sacar una compra del historial, recalcular y observar cuánto disminuye la puntuación que le da al producto sugerido. Si reduce mucho es importante para la sugerencia y mide lo que usa el modelo no lo que piense la persona.</p>

<p align="justify"><b>LLM (redactor).</b> Asistente de lenguaje, no decide nada en este caso, solo toma el porqué de lo calculado y lo escribe en lenguaje español claro, citando partes de las reseñas. Se utilizó deepseek (usando el servicio openrouter), usando una temperatura 0 para que las respuestas sean lo más estables posible.</p>

<p align="justify"><b>Verificador:</b> es un programa (sin IA) que verifica si las frases citadas existen palabra a palabra en la reseña que se indique.</p>

### ¿Cómo sabes si recomienda bien?

<p align="justify">Ocultamos la última compra de cada persona e intentamos ver si el modelo lo recomienda:</p>

- HR@5: ¿en qué porcentaje la compra real se encuentra entre los 5?
- NDCG@5: lo mismo, pero con más puntos si la compra está arriba en la lista.
- Most Popular (base de comparación): Recomendamos los productos más vendidos a todos. Si el modelo no es mejor, no aporta nada.
- Test de Wilcoxon: test estadístico que determina si la diferencia de dos métodos es real o puede ser casual.

### Herramientas

| Herramienta | Para qué usamos |
| --- | --- |
| Pandas | leer/limpiar/merge tablas de datos |
| PostgreSQL / SQLite | almacenar reseñas en bd (SQLite = file port.) |
| Matplotlib / Bokeh | Gráficos estáticos e interactivos |
| PyGWalker | Analizar datos drag&drop campos sin programar |
| Flask | Página Web del recomendador |
| Render / GitHub | Publicar página / albergar código |

## 3. Descripción del dataset usado

<p align="justify">Se usó Amazon Reseñas  2023, electronics, from Julian McAuley’s lab (Univ. of Calif. San Diego). Reseñas reales de productos electrónicos de los clientes de Amazon con los datos del producto.</p>

Se trata de dos tablas:

1. Reseñas (quién compró qué, rating(1 a 5), texto, fecha, votos de utilidad). Se ha guardado en una base de datos Postgresql.
2. Producto. Título, categoría, precio, tienda. Son 1.610.012 productos. (Se tiene como archivo CSV).

<p align="justify">Se utilizó un filtro llamado 5-core. Solo se mantienen los usuarios y productos con al menos 5 reseñas . Para que haya suficiente data para el entrenamiento del modelo. Luego se toma los 50 mil usuarios más activos.</p>

| Dato | Cantidad |
| --- | --- |
| Usuarios | 49943 |
| Producto | 97292 |
| Reseña | 1829390 |

<p align="justify">Se hizo una partición por tiempo. La última compra del usuario se va a mantener para la prueba final. La penúltima para ajustar el modelo. Todas las anteriores para entrenamiento del modelo. Para que el modelo no “mire el futuro”, como en la vida real.</p>

<p align="justify">Para no saturar las plataformas se generó también una muestra de 500 usuarios iguales (semilla 42) + CSV con productos + base sqlite con reseñas, todo muy ajustado para que quepa en github y se abra en colab.</p>

## 4. Descripción de los pasos realizados en el proyecto

<p align="justify">En el siguiente orden se fueron realizando los pasos y entre ellos se hizo test.</p>

1. Preparación de datos:
   - Archivo de productos a CSV.
   - Carga de reseñas en postgresql.
   - Borrar reseñas duplicados (33,649 veces).
   - Filtrado 5-core.
2. Separación por tiempo:
   - Se guarda la última compra de cada usuario para test y se comprueba que no se haya filtrado alguna reseña del futuro en entrenamiento.
3. Exploración de datos:
   - Análisis de calificaciones.
   - Meses de actividad.
   - Distribución de popularidad de los productos (ver 4.1)
4. Entrenamiento y selección de modelo:
   - Se probaron 8 configuraciones de SASRec.
   - Se selecciona el mejor según su rendimiento en la partición de ajuste.
   - Se utilizó Most Popular como comparación.
5. Cálculo de razones:
   - Para cada recomendación se remueve una compra a la vez del historial. Se mide la disminución en puntaje.
   - Revisando los resultados encontramos un error, estaban recomendando productos ya comprados por el usuario (79 de 300 usuarios).
   - Se resuelve excluyendo estas recomendaciones.
   - Se verifica que la lista final coincide en los 300 usuarios.
6. Redactar LLM - Llamada 1:
   - Resumen de usuario (hasta 3 preferencias y 3 advertencias, cada una con una cita)
   - Llamada 2: Explica 5 productos.
   - Tiempo: Aproximadamente 1 minuto
   - Costo: ~0.003 usd/usuario.
7. Validar sin LLM:
   - Un programa que verifica si las citas realmente están en la reseña dada, si son menores a 15 palabras y si el ranking es consistente.
8. Prueba con 30 usuarios:
   - Se procesó un lote de usuarios tomados al azar (Semilla 42)
9. Publicación:
   - Se hizo un sitio web (flask) con 5 usuarios de ejemplo.
   - Un notebook de actividad.
   - Un repositorio de github.

### Pruebas justificativas de decisiones

**¿El modelo recomienda mejor que lo más vendido?**

<p align="justify">Sí (prueba con todos los usuarios): Mayor acierto. Más de 2 veces.</p>

| Medida (prueba completa) | SASRec | Más vendidos |
| --- | --- | --- |
| HR@5 | 0.0078 | 0.0034 |
| NDCG@5 | 0.0051 | 0.0019 |
| HR@10 | 0.0130 | 0.0053 |
| NDCG@10 | 0.0068 | 0.0026 |

<p align="justify">Parecen muy bajos los valores, pero son 97292 posibles productos, y si seleccionas 5 al azar, aciertas aproximadamente 0.005% del tiempo, el modelo acierta unas 150 veces más. Sobre la pequeña muestra de 300 usuarios la diferencia no era significante (Wilcoxon p=0.79, es normal ya que es una pequeña muestra).</p>

**¿Las explicaciones son fieles al modelo?**

<p align="justify">Se midió en 30 usuarios. La primera versión del verificador marcó 19 citas como no literales; al revisarlas, 13 eran un error del propio verificador (cortaba el texto en la primera comilla), 5 citaban el título de la reseña en lugar del cuerpo y solo 1 fue una desviación real del LLM. El verificador se corrigió después de ver los resultados, por eso se muestran las dos cifras.</p>

| Medida (30 usuarios) | Antes de corregir | Después de corregir |
| --- | --- | --- |
| Explicación de los 5 productos: citas literales | 230 de 249 (92.4%) | 248 de 249 (99.6%) |
| Perfil del usuario: elementos sin fallo | 167 de 171 (97.7%) | 170 de 171 (99.4%) |

<p align="justify">También se comprobó que el LLM copia bien los pesos que le entrega el modelo. En los 29 usuarios con explicación completa (sin contar el usuario de desarrollo), los 435 pesos que cita el LLM coincidieron con los calculados por el modelo, y la reseña con más peso siempre se mencionó primero. Esto comprueba que las cifras se copian bien, no que la explicación sea útil.</p>

<p align="justify">En muchos casos, se le da más importancia a la última compra (más que todo). No está conociendo tus gustos en general, sino más bien "te propongo algo parecido a tu última compra".</p>

### 4.1 Visualizaciones

<p align="justify"><b>Matplotlib:</b> vemos distribución de ratings. Y la "cola larga". En donde unos pocos tienen muchas reseñas.</p>

![Distribución de calificaciones y cola larga de popularidad](imagenes/matplotlib_ratings_y_cola_larga.png)

<p align="justify"><b>Bokeh:</b> Gráfica interactiva que muestra la cantidad de reseñas por mes.</p>

![Reseñas por mes (Bokeh)](imagenes/bokeh_resenas_por_mes.png)

<p align="justify"><b>PyGWalker:</b> Panel para navegar y explorar los datos sin código arrastrando columnas (rating, votos útiles, categoría, etc.). Funciona en colab.</p>

![Panel de PyGWalker](imagenes/pygwalker.png)

## 5. Conclusiones

<p align="justify">El prototipo hace lo que se propuso. La prueba completa recomienda mejor que lo más vendido (HR@5 - 0.78% vs 0.34%) Y, nos explica nuestras recomendaciones con citas (según las características que suele calificar el usuario) en los 30 usuarios que revisamos, la cantidad de citas fieles en las explicaciones es de 99.6%.</p>

<p align="justify">Las razones salen de una cuenta del modelo, que solo los redacta un LLM, y se comprueban con un tercer programa. Los pesos que cita el LLM coincidieron con los calculados por el modelo en los 29 usuarios con explicación completa (ver la sección 4, pruebas). El verificador tuvo fallos reales y propios, se corrigió después de ver los resultados.</p>

### Limitaciones

- La atribución contrafactual calcula qué usó el modelo para recomendar, y eso puede diferir de por qué compró la persona.
- No se verifica aún que la cita tenga sentido en la explicación, sólo se verifica que exista la cita (2 casos dudosos).
- Es una muestra pequeña y sesgada
  - 30 usuarios por conveniencia
  - 7 incompletos de 37 intentos
  - 4 respuestas cortadas por exceder el límite de longitud
  - 2 por falta de saldo en el servicio
  - 1 respuesta vacía
- Es posible que se haya entrenado el llm con reseñas de Amazon o que tenga una mezcla porque se puede usar un servicio que se dirige a diferentes proveedores.
- Se usaron solo usuarios y productos que tienen al menos 5 reseñas. También influye mucho la popularidad, recomiendan más los productos conocidos que los poco vistos.
- Se emplean datos de terceros con fines académicos.

### Cuáles son los siguientes pasos

- intentar con mayor muestra hacer a mano revisión de unos 30 casos para saber si la explicación no es solo literal sino útil.

## 6. Bibliografía

Bokeh Development Team. (s. f.). *Bokeh: Python library for interactive visualization* [Software]. https://bokeh.org

BXST-94. (s. f.). *SRE* [Repositorio de código]. GitHub. https://github.com/BXST-94/SRE

GitHub. (s. f.). *GitHub* [Plataforma en línea]. https://github.com

Google. (s. f.). *Google Colaboratory* [Software]. https://colab.research.google.com

Hou, Y., Li, J., He, Z., Yan, A., Chen, X. y McAuley, J. (2024). *Bridging language and items for retrieval and recommendation*. arXiv. https://doi.org/10.48550/arXiv.2403.03952

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering*, *9*(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

Järvelin, K. y Kekäläinen, J. (2002). Cumulated gain-based evaluation of IR techniques. *ACM Transactions on Information Systems*, *20*(4), 422–446. https://doi.org/10.1145/582415.582418

Kanaries. (s. f.). *PyGWalker* [Software]. GitHub. https://github.com/Kanaries/pygwalker

Kang, W.-C. y McAuley, J. (2018). Self-attentive sequential recommendation. En *2018 IEEE International Conference on Data Mining (ICDM)* (pp. 197–206). IEEE. https://doi.org/10.1109/ICDM.2018.00035

McAuley Lab. (2023). *Amazon Reviews 2023* [Conjunto de datos]. https://amazon-reviews-2023.github.io

McKinney, W. (2010). Data structures for statistical computing in Python. En S. van der Walt y J. Millman (Eds.), *Proceedings of the 9th Python in Science Conference* (pp. 56–61). https://doi.org/10.25080/Majora-92bf1922-00a

OpenRouter. (s. f.). *OpenRouter* [Plataforma en línea]. https://openrouter.ai

Pallets. (s. f.). *Flask* [Software]. https://flask.palletsprojects.com

Paszke, A., Gross, S., Massa, F., Lerer, A., Bradbury, J., Chanan, G., Killeen, T., Lin, Z., Gimelshein, N., Antiga, L., Desmaison, A., Köpf, A., Yang, E., DeVito, Z., Raison, M., Tejani, A., Chilamkurthy, S., Steiner, B., Fang, L., . . . Chintala, S. (2019). PyTorch: An imperative style, high-performance deep learning library. En H. Wallach, H. Larochelle, A. Beygelzimer, F. d’Alché-Buc, E. Fox y R. Garnett (Eds.), *Advances in Neural Information Processing Systems 32* (pp. 8024–8035). Curran Associates. https://papers.neurips.cc/paper/9015-pytorch-an-imperative-style-high-performance-deep-learning-library.pdf

PostgreSQL Global Development Group. (s. f.). *PostgreSQL* [Software]. https://www.postgresql.org

Render. (s. f.). *Render* [Plataforma en línea]. https://render.com

SQLite. (s. f.). *SQLite* [Software]. https://www.sqlite.org

Wilcoxon, F. (1945). Individual comparisons by ranking methods. *Biometrics Bulletin*, *1*(6), 80–83. https://doi.org/10.2307/3001968
