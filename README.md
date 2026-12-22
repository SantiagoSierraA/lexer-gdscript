# Lexer GDScript — Resaltador de sintaxis y métricas con PLY

Analizador léxico para scripts de **GDScript** (el lenguaje del motor de videojuegos
[Godot](https://godotengine.org/)), escrito en Python con **PLY**. Recibe un archivo `.gd` y:

1. lo separa en **tokens** (palabras clave, nombres, números, textos, nodos `$`, anotaciones `@`…),
2. genera una **página HTML** con el código coloreado según el tipo de cada token,
3. marca en **rojo** los caracteres que no pertenecen al lenguaje, sin detener el análisis,
4. agrega una **tabla de métricas** (nodos, variables, anotaciones, errores y tokens).

![Página HTML generada a partir de un script de ejemplo](docs/img/resultado.png)

## Funcionalidades

- **10 tipos de token** reconocidos con expresiones regulares (`ply.lex`), incluidos los propios de Godot:
  rutas de nodo (`$Player/Sprite`) y anotaciones (`@export`, `@onready`).
- **Reconstrucción exacta del código**: el HTML conserva líneas, sangrías y espacios del original,
  carácter por carácter.
- **Errores léxicos tolerantes**: cada carácter inválido se convierte en un token `ERROR_LEXICO`, se
  resalta y el análisis continúa. Al pasar el mouse sobre un error se ve su línea.
- **Métricas** calculadas sobre la lista de tokens.
- **Procesamiento por lotes** de una carpeta completa o de un solo archivo.
- **Sin dependencias de Godot**: el `.gd` solo se lee como texto, así que sirve incluso con errores.

## Tecnologías y versiones

| Pieza | Versión | Propósito |
|---|---|---|
| Python | 3.8 o superior | Lenguaje del proyecto. |
| PLY (Python Lex-Yacc) | 3.11 | Generación del analizador léxico a partir de expresiones regulares. |
| HTML + CSS | — | Salida coloreada, autocontenida en un solo archivo. |

## Requisitos previos

- **Python 3.8 o superior** (`python --version`).
- **Git** (opcional, para clonar).

## Instalación

```bash
git clone https://github.com/SantiagoSierraA/Lexer-GDScript-PLY.git
cd Lexer-GDScript-PLY
pip install -r requirements.txt     # o: python -m pip install -r requirements.txt
```

## Uso

### Analizar todos los scripts de una carpeta

Copia tus archivos `.gd` en la carpeta **`pruebas/`** y ejecuta, sin argumentos:

```bash
python main.py
```

Se crea la carpeta **`resultados/`** con un HTML por cada `.gd` (`jugador.html`, `enemigo.html`…), que se
abre con doble clic en el navegador.

### Analizar un solo archivo

```bash
python main.py ruta/al/script.gd              # genera ruta/al/script.html
python main.py ruta/al/script.gd salida.html  # nombre y ruta de salida a elección
```

En ambos casos la terminal también lista cada token con el formato `<TIPO>: valor`:

![Salida de la terminal al ejecutar python main.py](docs/img/consola.png)

## Ejemplo

Este script tiene dos errores puestos a propósito: el `¡` de la línea 6 y el `~` de la línea 11.

```gdscript
extends CharacterBody2D
# Jugador de ejemplo

@export var velocidad = 220.5
@onready var sprite = $Sprite2D/Animacion
var vidas = 3 ¡

func _ready() -> void:
	if vidas >= 1:
		print("Listo para jugar")
	$HUD/Vida.text = str(vidas) ~
```

El resultado es la página de la imagen superior. Su tabla de métricas se lee así:

| Métrica | Valor | De dónde sale |
|---|---|---|
| Nodos referenciados (`$`) | 2 | `$Sprite2D/Animacion` y `$HUD/Vida` |
| Variables declaradas (`var`) | 3 | `velocidad`, `sprite` y `vidas` |
| Anotaciones (`@`) | 2 | `@export` y `@onready` |
| Variables y anotaciones | 5 | suma de las dos anteriores |
| Errores léxicos | 2 | `¡` y `~` |
| Tokens | 43 | todos los tokens del archivo |

## Estructura del proyecto

```text
Lexer-GDScript-PLY/
├── lexer.py           # Reglas del lexer (PLY) y función tokenize()
├── main.py            # Genera el HTML coloreado y la tabla de métricas
├── requirements.txt   # Dependencia: ply
├── pruebas/           # Scripts .gd a analizar (no se suben al repositorio)
├── resultados/        # Se crea al ejecutar: un .html por cada .gd
└── docs/img/          # Imágenes de este README
```

## Arquitectura

```mermaid
flowchart LR
    A["script.gd<br/>(texto)"] --> B["lexer.py<br/>tokenize()"]
    B -->|"lista de tokens<br/>(tipo, valor, línea, posición)"| C["main.py"]
    C --> D["Código coloreado"]
    C --> E["Tabla de métricas"]
    D --> F["resultado.html"]
    E --> F
```

### Tokens

| Token | Qué reconoce | Ejemplo | Color en el HTML |
|---|---|---|---|
| `COMMENT` | `#` hasta el final de la línea | `# vida del jugador` | gris, cursiva |
| `STRING` | texto entre `"` o `'`, admite escapes como `\"` | `"Hola"` | amarillo |
| `GODOT_NODE` | `$` seguido de una ruta de nodos | `$Player/Sprite` | verde |
| `GODOT_ANNOTATION` | `@` seguido de un nombre | `@export`, `@onready` | naranja |
| `NUMBER` | enteros y decimales | `42`, `10.5` | verde agua |
| `KEYWORD` | palabras reservadas | `var`, `func`, `if`, `true` | rosado, negrita |
| `IDENTIFIER` | nombres de variables y funciones | `velocidad`, `_ready` | azul |
| `OPERATOR` | aritméticos, de comparación, lógicos y de asignación | `+`, `>=`, `->`, `+=`, `&&` | lila |
| `PUNCTUATION` | `: , . ( ) [ ] { }` | `(`, `:` | rosa claro |
| `ERROR_LEXICO` | cualquier carácter que no calza con nada | `¡`, `¿`, `~` | **blanco sobre rojo** |

## Decisiones técnicas

- **Palabras reservadas sin regla propia:** se reconoce la palabra completa como identificador y luego se
  busca en una lista de 32 palabras reservadas. Así `format` no se parte en `for` + `mat`, y `While` sigue
  siendo un identificador.
- **Orden de las alternativas:** PLY se queda con la primera alternativa que calza, no con la más larga; por
  eso `==` va antes que `=` y los decimales antes que los enteros.
- **Errores que no detienen el programa:** `t_error` convierte el carácter en un token `ERROR_LEXICO` y avanza.
  Dentro de comentarios y textos, símbolos como `¡` o `~` son válidos y no se marcan.
- **Reconstrucción del original:** el lexer descarta espacios y saltos de línea, y `main.py` los recupera del
  texto usando la posición de cada token. Además escapa `<`, `>` y `&` para no romper la página.
- **Métricas:** las variables se cuentan por cada `var`, así que no incluyen parámetros de funciones ni
  variables de ciclos `for`.

## Limitaciones

Es un analizador **léxico**: reconoce palabras y símbolos, pero no revisa si el programa tiene sentido
(`func While = true` pasa sin errores). Tampoco reconoce:

- rutas de nodo entre comillas (`$"Ruta con espacios"`) ni nodos únicos (`%Nombre`),
- números hexadecimales (`0xFF`) ni en notación científica (`1e3`),
- textos de varias líneas con triple comilla (`"""..."""`),
- nombres con letras fuera del inglés (`año`, por la `ñ`),
- la indentación como estructura de bloques (`INDENT`/`DEDENT`).

## Resolución de problemas frecuentes

| Mensaje | Qué significa | Cómo arreglarlo |
|---|---|---|
| `Falta la librería PLY...` | PLY no está instalado | `pip install -r requirements.txt` |
| `Error: no existe la carpeta "pruebas"` | se ejecutó sin argumentos y no hay carpeta `pruebas/` | créala junto a `main.py` o indica la ruta de un archivo |
| `Error: la carpeta "pruebas" no contiene archivos .gd.` | la carpeta existe pero está vacía | copia tus `.gd` en ella |
| `Error: no se encontró el archivo "..."` | la ruta indicada no existe | revisa el nombre y la ruta |
| El HTML sale sin código y con todo en 0 | el `.gd` está vacío | guarda el archivo antes de analizarlo |

---

Desarrollado en equipo por Ignacio Rojas, Henry Maquera y Santiago Sierra.
