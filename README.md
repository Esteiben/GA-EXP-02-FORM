# Informe de coevaluación de exposiciones

Aplicaciones Distribuidas (ISR-701) — UTEQ — GA-EXP-02 - FORM  
Evaluador: Roger Steven Garcia Sangoquiza  
Equipo: GGHL — Computación paralela  
Fecha: 03/12/2026

## Estructura

- `informe.tex`: código fuente LaTeX.
- `informe.pdf`: informe compilado.
- `entrega_sga.tex`: fuente de la carátula de una página para el SGA.
- `entrega_sga.pdf`: PDF de una página que se sube al SGA.
- `hojas_campo/`: fotografías originales de las tres hojas de campo, con nombres por equipo.

## Compilación

Se requiere una distribución de LaTeX (TeX Live o MiKTeX) con pdfLaTeX, Babel en español y los paquetes declarados en los archivos `.tex` (incluidos `lmodern`, `microtype`, `geometry`, `xcolor`, `tabularx`, `ragged2e`, `amsmath`, `xurl` e `hyperref`).

Clonar el repositorio:

```bash
git clone https://github.com/Esteiben/GA-EXP-02-FORM.git
cd GA-EXP-02-FORM
```

Los comandos siguientes se ejecutan en la carpeta que contiene `informe.tex`. Si se sube esta carpeta completa como subdirectorio, ejecutar primero `cd informe_coevaluacion`. Si se sube su contenido directamente a la raíz del repositorio, no se necesita ese paso.

```bash
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
pdflatex -interaction=nonstopmode -halt-on-error entrega_sga.tex
pdflatex -interaction=nonstopmode -halt-on-error entrega_sga.tex
```

Los resultados son `informe.pdf` y `entrega_sga.pdf`. No se requiere copiar las fotografías al documento: se referencian por su ruta relativa y deben conservarse en `hojas_campo/`.

## Entrega

- Repositorio público: subir los dos `.tex`, los dos `.pdf`, este `README.md` y `hojas_campo/` con las tres fotos.
- SGA: subir **solo `entrega_sga.pdf`**, no el informe de varias páginas.
- La compilación correcta no certifica el cumplimiento de la rúbrica. Antes de entregar, el evaluador debe revisar personalmente las evidencias, los niveles y los datos de identificación, y confirmar que no falta ningún equipo observado.
