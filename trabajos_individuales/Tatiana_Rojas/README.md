# Trabajo individual: leucocitos y células en banda en sangre periférica

**Alumna:** Tatiana Mayte Rojas Morales  
**Curso:** Sistematización y métodos estadísticos  
**Docente:** Dr. Castro López, Segundo Vicente  
**Sección:** Martes  
**Grupo:** 03

## Objetivo

Describir y comparar el recuento de leucocitos y el porcentaje de células en banda en sangre periférica según la presencia o ausencia de meningitis bacteriana aguda, utilizando la base original `bac_aguda.csv`.

## Archivos

| Archivo | Contenido |
|---|---|
| `bac_aguda.csv` | Base original del grupo, sin modificaciones (581 registros y 22 variables). |
| [Trabajo_individual_Tatiana_bac_aguda.qmd](Trabajo_individual_Tatiana_bac_aguda.qmd) | Código R, metodología, resultados e interpretación. |
| [Trabajo_individual_Tatiana_bac_aguda.html](Trabajo_individual_Tatiana_bac_aguda.html) | Vista previa de resultados; se reemplaza al renderizar el QMD. |
| `Individual_Tatiana_bac_aguda.Rproj` | Proyecto de RStudio. |
| `00_instalar_paquetes.R` | Instalación de paquetes requeridos. |
| `_quarto.yml` | Configuración del informe Quarto. |

## Metodología

Se presenta la distribución del diagnóstico, la disponibilidad de los datos, la mediana y los cuartiles por grupo, diagramas de caja y la prueba bilateral de Mann-Whitney con ajuste de Holm. Los datos faltantes se describen y no se imputan; se utilizan registros disponibles para cada comparación. El análisis no establece causalidad ni criterios diagnósticos.

## Reproducción

1. Abrir `Individual_Tatiana_bac_aguda.Rproj` en RStudio.
2. Ejecutar `00_instalar_paquetes.R` una vez si faltan paquetes.
3. Abrir `Trabajo_individual_Tatiana_bac_aguda.qmd` y seleccionar **Render** (Quarto debe estar instalado).
4. El HTML generado sustituirá la vista previa incluida.
