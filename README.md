> ⚠️ Este repositorio corresponde a una versión **anterior** del proyecto de relevamiento del Boletín Oficial de CABA.
> La versión actual, basada en modelos de Machine Learning supervisado, se encuentra en: [https://github.com/tu-usuario/boletin-oficial-caba-ml](https://github.com/Juan-Draghi/boletin-oficial-caba-ml.)


# Relevamiento diario del Boletín Oficial de la Ciudad de Buenos Aires

Este repositorio contiene un script desarrollado en Python (Google Colab) para automatizar la búsqueda diaria de normativa vinculada al ejercicio profesional de la arquitectura en los ejemplares del Boletín Oficial de la Ciudad Autónoma de Buenos Aires.
Trabaja por keywords en ventanas de contexto ±300 palabras y exporta los resultados a un Excel.

## Objetivo

Facilitar la detección de disposiciones, resoluciones, leyes, decretos y otra normativa urbanística o edilicia mediante la búsqueda automatizada de términos clave y expresiones regulares en el PDF diario del Boletín.

## Características

- Entrada: PDF(s) del Boletín Oficial (subidos manualmente).
- Búsqueda: detección de keywords dentro de la normativa y extracción del contexto.
- Salida: Excel con el keyword hallado y el fragmento de contexto.

## Instrucciones de uso

1. Abrir Busqueda_Boletin_Oficial_CABA_v1.ipynb en Colab.
2. Ejecutar las celdas de instalación e importaciones.
3. Subir uno o más PDF del Boletín Oficial (celda de subida).
4. Ejecutar la celda de procesamiento.
5. Descargar el Excel generado: Resultados_BO_CABA_sin_LLM_YYYYMMDD_HHMM.xlsx.

## Licencia

Este proyecto está disponible bajo la [Licencia MIT](LICENSE).  
Se permite su uso, copia, modificación y redistribución con o sin fines comerciales, siempre que se mantenga la atribución correspondiente.


## Autor:
Juan Draghi — Biblioteca del Consejo Profesional de Arquitectura y Urbanismo (con la asistencia de ChatGPT)
