# virtual_gallery
This is a private site that will provide storage for my personal art collection.

## Diccionario comparativo

`dicty.py` compara las acepciones de una palabra en Oxford Learner's Dictionaries,
Cambridge Dictionary y WordReference. Para abrir la interfaz gráfica en Windows,
instala las dependencias y ejecuta desde la carpeta del proyecto:

```powershell
py -m pip install -r requirements.txt
py dicty.py
```

Escribe una palabra en inglés y pulsa **Buscar** (o Enter). Los resultados de cada
fuente aparecen en su propia sección; **Abrir diccionario** lleva a la entrada
completa. Para usar la terminal, ejecuta `py dicty.py palabra`; añade `--gui` para
abrir la ventana con una palabra ya cargada.