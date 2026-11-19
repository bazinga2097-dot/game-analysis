# Análisis de ventas de videojuegos

Proyecto académico individual de Bryant Martínez Tena desarrollado en TripleTen. Exploré ventas históricas para orientar la selección y promoción de videojuegos por mercado.

## Evidencia

[Notebook completo](video_games.ipynb) y [datos](games.csv). El nombre histórico del repositorio corresponde a Megaline, pero estos archivos contienen el análisis de videojuegos.

[Proyecto de telecomunicaciones](https://github.com/bryant-martinez/video-game-sales-analysis).

## Mi contribución

- Preparé datos con pandas y revisé valores ausentes, tipos y nombres de columnas.
- Agregué ventas por plataforma, género y región y construí visualizaciones.
- Exploré correlaciones entre reseñas y ventas y apliqué pruebas de hipótesis con SciPy.

## Decisiones y hallazgos

Comparé Norteamérica, Europa y Japón por separado para evitar ocultar diferencias regionales. En los rankings históricos del notebook destacan X360 en Norteamérica y DS en Japón. Estas diferencias motivan evaluar la selección de títulos por mercado y periodo.

## Limitaciones

Las ventas se expresan en millones de unidades. La imputación de valores ausentes, los datos incompletos de 2016 y la elección del periodo afectan las conclusiones. Las correlaciones no establecen causalidad. El notebook conserva comentarios de revisión académica.

## Herramientas

Python, pandas, NumPy, Matplotlib, SciPy y Jupyter Notebook.

## Reproducir el análisis

Instala pandas, numpy, matplotlib, scipy y jupyter. Abre `video_games.ipynb`, ajusta la ruta de lectura a `games.csv` en esta carpeta y ejecuta las celdas en orden.

## Autor

[Bryant Martínez Tena en LinkedIn](https://www.linkedin.com/in/bryant-martinez/)
