# Dashboard de Becas

Esta es una aplicación web para visualizar reportes de becas.

## Instrucciones

1.  Abre el archivo `index.html` en tu navegador web (Chrome, Edge, Firefox).
    *   Puedes hacer doble clic en el archivo.
2.  Arrastra el archivo Excel (`Reporte de alumnos con beca de los 5 CCM.xlsx`) al área designada.
3.  El dashboard generará automáticamente:
    *   Gráficas comparativas por Campus.
    *   Detalle de porcentajes por Nivel (Prenursery, Preescolar, Primaria, Secundaria).
    *   Tarjetas con totales globales.
4.  Usa el botón "Descargar PDF" para guardar un reporte.

## Requisitos del Excel

El sistema espera un archivo Excel con:
*   Pestañas que contengan los nombres: 'mitras', 'cumbres', 'norte', 'dominio', 'anahuac' (mayúsculas o minúsculas).
*   Columnas:
    *   `Tipo de Beca` (Filtrará por "beca colegio").
    *   `Nivel` (Prenursery, Preescolar, etc.).
    *   `Grado` (Para distinguir Primaria Menor/Mayor).
    *   `Grupo`.

**Nota**: No se requiere instalar nada. La aplicación funciona 100% en el navegador.
