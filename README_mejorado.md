# Wordlist Generator Loweralpha Numeric

## Descripción

Este proyecto es un generador de wordlists desarrollado en Python. El programa permite generar múltiples combinaciones alfanuméricas aleatorias y guardarlas automáticamente en un archivo de texto. Aunque el nombre diga ...Lower..., actualmente el código permite que lo que se genera contenga no solo minusculas (lower) sino también mayusculas.

## Objetivo del proyecto

El objetivo del proyecto es facilitar la generación de listas de contraseñas para pruebas de seguridad y aprendizaje relacionado con ciberseguridad. Además puede ser útil para practicar automatización y comprender el funcionamiento del módulo random en python 

## Funcionamiento

El programa le pide al usuario:

la longitud de las contraseñas
la cantidad de contraseñas a generar

Luego genera combinaciones aleatorias utilizando letras y números, mostrando los resultados en pantalla y guardándolos en un archivo llamado `file.txt`.

## Instrucciones de uso

1. Clonar el repositorio:

```bash
git clone URL_DEL_REPOSITORIO
```

2. Entrar a la carpeta del proyecto:

```bash
cd Wordlist-Generator-Loweralpha-numeric
```

3. Ejecutar el programa:

```bash
python wordlistgen.py
```

## Ejemplo de uso

Entrada:

```txt
what length should it be : 8
how much : 3
```

Salida:

```txt
A8dK91Lm
Qw82Lp1Z
M9kaP22x
```

## Archivo generado

Las contraseñas generadas se almacenan automáticamente dentro del archivo:

```txt
file.txt
```

## Mejoras realizadas en la documentación

- Se agregó una descripción más clara del proyecto.
- Se explicó el funcionamiento general del programa.
- Se agregaron instrucciones básicas de ejecución.
- Se añadieron ejemplos de uso.
- Se mejoró el formato utilizando Markdown.