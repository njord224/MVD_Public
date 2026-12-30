<div align="center">

<img src="docs/readme/portada.webp" alt="Iron Man, Superman, Son Goku, Naruto, Hyoga y Cloud sobre el rótulo Marver VS DC" width="100%">

### ¿Quién ganaría? Aquí se resuelve con dados de 8 caras.

Fichas caseras para jugar con miniaturas de Marvel, DC, Dragon Ball, Naruto, Saint Seiya, Final Fantasy y Bleach<br>
en la misma mesa, con las reglas de *Marvel Universe Miniature Game*.

![Personajes](https://img.shields.io/badge/personajes-893-e23a30?style=for-the-badge)
![Cartas](https://img.shields.io/badge/cartas-1045-2a6fdb?style=for-the-badge)
![Universos](https://img.shields.io/badge/universos-7-ff921f?style=for-the-badge)

### 👉 [**mvd.njord224.net**](https://mvd.njord224.net)

[**El portal**](#-el-portal) · [**Crear una ficha**](#-crear-una-ficha) · [**Enviarla al proyecto**](#-enviar-tu-ficha-al-proyecto) · [**Mantener el proyecto**](#️-mantener-el-proyecto)

</div>

---

## 🃏 Qué hay aquí

Cada personaje es una carta y también un JSON que se puede buscar, comparar y dibujar.

<div align="center"><img src="docs/readme/carta.webp" alt="Carta de Iron Man, nivel 11, con atributos, defensas, ataques, poderes y vida" width="80%"></div>

| Universo | Personajes | Cartas |
|---|--:|--:|
| 🔴 Marvel | 348 | 357 |
| 🔵 DC | 289 | 322 |
| 🟢 Naruto | 83 | 87 |
| 🟠 Dragon Ball | 73 | 76 |
| 🟣 Saint Seiya | 31 | 31 |
| 💠 Final Fantasy | 9 | 9 |
| 🩷 Bleach | 60 | 60 |

¿Primera vez? Las reglas están resumidas en [`ai_ref/02_reglas.md`](ai_ref/02_reglas.md) y completas en [`Reglas.pdf`](Reglas.pdf). Para entender una carta, [`ai_ref/01_anatomia_ficha.md`](ai_ref/01_anatomia_ficha.md).

## 🚀 El portal

Todo se usa desde la web, sin instalar nada ni registrarse: **<https://mvd.njord224.net>**

| Página | Para qué |
|---|---|
| [Personajes](https://mvd.njord224.net/personajes/) | Buscar cualquier ficha y filtrar por universo, nivel, facción o habilidad. En cada una: descargar su carta, ver sus versiones y calcular si impacta, con o sin sobrecarga |
| [Equipos](https://mvd.njord224.net/equipos/) | Montar un equipo legal |
| [Sinergias](https://mvd.njord224.net/sinergias/) | Quién juega mejor con quién |
| [Duelos](https://mvd.njord224.net/comparar/) | Enfrentar a dos personajes |
| [Torneos](https://mvd.njord224.net/torneos/) y [Partida](https://mvd.njord224.net/mesa/) | Organizar una liga y llevar el marcador |
| [Crear](https://mvd.njord224.net/crear/) | Hacer tu propia ficha o [Tarjeta de Equipo](https://mvd.njord224.net/crear/tarjeta/) |
| [Reglas](https://mvd.njord224.net/reglas/) | Consultar las reglas y el glosario |

Tus fichas, equipos y torneos se guardan **solo en tu navegador**. Si borras sus datos, se pierden: descarga lo que quieras conservar.

| La vitrina | Los duelos |
|---|---|
| ![Archivo de personajes ordenado por nivel, con filtros](docs/readme/vitrina.webp) | ![Duelo entre Thor y Superman](docs/readme/duelos.webp) |

## 🦸 Crear una ficha

> [!IMPORTANT]
> La pregunta no es «¿cómo de poderoso es?», sino **«¿a quién del juego equivale y por qué?»**. Todos inflamos a nuestros favoritos.

### 1. Mira si ya existe

En [**Personajes**](https://mvd.njord224.net/personajes/), escribe en **Nombre o identidad**. Prueba con el alias y con el nombre real: «Spider-Man» y «Peter Parker». También puedes usar la lupa de arriba en cualquier página.

- **No sale**: está libre.
- **Sale, pero es otra versión** (otra forma, otra época): también está libre. Son Goku y Son Goku SSJ son dos personajes distintos.
- **Sale la misma versión**: lo tuyo sería una **revisión** de esa ficha. Adelante si tienes un motivo para cambiarla.

### 2. Decide el nivel

El nivel es lo que cuesta meterlo en un equipo. Busca en [Personajes](https://mvd.njord224.net/personajes/) tres fichas para comparar, mejor de universos distintos: una **a la que gane**, una **igual** y una **con la que pierda**. El nivel del tuyo sale de ahí. Lo normal va de 4-5 (un soldado) a 21-25 (Thanos, Darkseid).

### 3. Hazla en el creador

Entra en [**Crear**](https://mvd.njord224.net/crear/). La carta se dibuja mientras escribes.

- **Partir de un personaje que ya existe** copia una ficha parecida para no empezar de cero. Si tiene varias versiones, elige cuál en el desplegable.
- **Universo**: elige el tuyo o «Crear uno nuevo…», con su color y su logo.
- **Quién la hace**: tu nombre de autor. Escríbelo siempre igual.
- **Imagen**: una sin fondo (PNG o WebP) queda mejor. Usa una que puedas compartir.
- **Defensas**: una alta, dos medias y una baja. Un personaje sin punto débil no es divertido.
- **Ataques y poderes**: 3 o 4 de cada. «Buscar uno que ya exista» ayuda a escribir los poderes como en el resto de cartas, en inglés.

### 4. Comprueba que está equilibrada

Debajo de la carta pone **«Por sus números vale nivel…»**. Hasta 1,5 de diferencia con el nivel que le has puesto es normal. Si hay más, corrígela, salvo que la explique el texto de sus poderes, que ahí no se cuenta.

Pulsa **Guardar** y pruébala en [Duelos](https://mvd.njord224.net/comparar/) contra tus tres fichas del paso 2. Debería perder con la superior y no arrasar a la igual.

### 5. Descárgala

Pulsa los dos botones: **Descargar archivo** (los datos, `zoro.json`) y **Descargar imagen** (la carta, `zoro.png`).

Ya puedes jugar con ella, imprimirla o pasársela a alguien, que la abrirá con **Abrir archivo**. Si quieres que forme parte del juego para todo el mundo, sigue leyendo.

## 📬 Enviar tu ficha al proyecto

> [!NOTE]
> **Esta parte es más técnica.** Las fichas entran en el proyecto con una rama y un *pull request* de GitHub, para poder revisarlas antes de publicarlas. No hace falta saber programar, pero sí seguir unos pasos. Crear fichas y jugar con ellas **no** lo necesita.

Se envían las fichas del creador y también las **cartas que ya tengas como imagen**. Todas van a [`Fichas/nuevas_revisiones/`](Fichas/nuevas_revisiones), en una carpeta con tu nombre de autor:

```text
Fichas/nuevas_revisiones/
└── TuNombre/
    ├── zoro.json     ← «Descargar archivo»
    └── zoro.png      ← «Descargar imagen», con el mismo nombre
```

### Con Visual Studio Code

**Solo la primera vez**

1. Crea una cuenta en [GitHub](https://github.com/signup) e instala [Visual Studio Code](https://code.visualstudio.com/) y [Git](https://git-scm.com/downloads).
2. En la página de este repositorio, pulsa **Fork** y después **Create fork**. Es tu copia: en ella puedes tocar lo que quieras sin miedo.
3. En VS Code, abre la paleta (`F1`), escribe **Git: Clone**, elige **Clone from GitHub**, inicia sesión y selecciona `tu-usuario/Marvel-DC-Homebrew`. Elige dónde guardarlo y pulsa **Open**. Son unos 300 MB de descarga y tarda un rato.

**Cada vez que envíes fichas**

1. **Ponte al día.** En la página de tu *fork*, pulsa **Sync fork** → **Update branch**. En VS Code, comprueba abajo a la izquierda que estás en `master` y ejecuta **Git: Pull** desde la paleta.
2. **Crea una rama.** Pulsa `master`, abajo a la izquierda, elige **Create new branch…** y ponle un nombre que diga qué lleva: `ficha-zoro`. No trabajes en `master`.
3. **Copia tus archivos** en `Fichas/nuevas_revisiones/TuNombre/`. No toques nada más.
4. **Guarda el cambio.** En **Source Control** (`Ctrl+Mayús+G`) solo deben salir tus archivos. Escribe un mensaje, como `Añade a Zoro`, y pulsa **Commit**. Si pregunta si quieres incluir todos los cambios, di que sí.
5. **Súbelo** con **Publish Branch**.
6. **Abre el *pull request*.** En la página de tu *fork* aparece **Compare & pull request**. Púlsalo, cuenta lo de la lista de abajo y pulsa **Create pull request**.

Si te piden un cambio, hazlo en la misma rama y repite **Commit** y **Sync Changes**: el *pull request* se actualiza solo.

<details>
<summary><b>La primera vez, Git dice que no sabe quién eres</b></summary>

Abre **Terminal → New Terminal** y escribe tus datos. Quedan a la vista en el repositorio; si no quieres enseñar tu correo, usa el privado que da GitHub en [Settings → Emails](https://github.com/settings/emails).

```bash
git config --global user.name "Tu nombre"
git config --global user.email "tu-correo"
```

</details>

<details>
<summary><b>Sin instalar nada: desde la página de GitHub</b></summary>

GitHub también crea la rama y el *pull request* desde el navegador. Los pasos están en la [guía de la carpeta](Fichas/nuevas_revisiones/README.md#sin-instalar-nada).

</details>

### Qué contar en el *pull request*

- [ ] Qué fichas son nuevas y cuáles corrigen una que ya está. Si es una corrección, qué cambia y por qué.
- [ ] Las tres fichas con las que la has comparado: a la que gana, la igual y con la que pierde.
- [ ] Si se aleja del nivel que valen sus números, qué poder lo explica.
- [ ] De quién es la ilustración, y que se puede compartir.

Envía pocas fichas cada vez, mejor de la misma obra. Cómo se nombran los archivos y qué pasa después está en la [guía de la carpeta](Fichas/nuevas_revisiones/README.md).

¿No te apetece todo esto? También ayuda [abrir un *issue*](https://github.com/njord224/Marvel-DC-Homebrew/issues) para avisar de una errata o proponer un personaje. Las dudas conocidas están numeradas en [mvd.njord224.net/dudas](https://mvd.njord224.net/dudas/): si sabes la respuesta de alguna, dinos su número, o [manda la ficha corregida](Fichas/nuevas_revisiones/README.md#corregir-una-ficha-o-contestar-una-duda).

## 🛠️ Mantener el proyecto

Para quien revisa y publica lo que llega. Hace falta Python 3 con Pillow (`python3 -m pip install pillow`) y Node.js.

**Con [Claude Code](https://claude.com/claude-code)**, basta con descargar el repositorio, abrirlo en su carpeta y pedírselo:

| Orden | Qué hace |
|---|---|
| `/importar-fichas` | Procesa lo que haya en `Fichas/nuevas_revisiones/`: lee cada carta, mira si ya existe y la añade como revisión, personaje o universo nuevo |
| `/crear-personaje Zoro, después del salto temporal` | Diseña una ficha equilibrada desde cero |
| `/analizar-universo One Piece` | Ordena por poder a los personajes de una obra. Primero, si es nueva |
| `/comparar-personajes Zoro con Captain America` | Dice quién está por encima y por qué |

<details>
<summary><b>A mano</b></summary>

```bash
python3 ai_ref/herramientas/revisiones.py listar
python3 ai_ref/herramientas/revisiones.py preparar "Fichas/nuevas_revisiones/Juri/zoro.png" --universo "One Piece" --personaje Zoro
python3 ai_ref/herramientas/revisiones.py comprobar "Fichas/nuevas_revisiones/_trabajo/one-piece_zoro_juri"
python3 ai_ref/herramientas/revisiones.py publicar "Fichas/nuevas_revisiones/_trabajo/one-piece_zoro_juri"
```

- Si el personaje ya existe, `--id dc/bane` en lugar de `--universo` y `--personaje`.
- Si la carta es solo una imagen, `preparar` la amplía por zonas y deja un `trabajo.json` que hay que rellenar leyéndola. Se copia **tal cual**; lo que no se lea bien va en `dudas`.
- Para cambiar una ficha sin carta nueva, `python3 ai_ref/herramientas/revisiones.py version dc/bane` crea la versión siguiente; edita esa y no la anterior.
- Las dudas de la web: `python3 ai_ref/herramientas/dudas.py lista`, `nueva` y `resolver`.
- Tras tocar algo de `fichas serializadas/`: `python3 ai_ref/herramientas/alta.py web`. No edites `indice.json`, `fichas.csv`, `resumen` ni `vigente`: se escriben solos.
- La web cambia cuando se vuelve a publicar. Cómo abrirla en tu ordenador y sus pruebas: [`WEB/LEEME.md`](WEB/LEEME.md).
- El método para equilibrar, completo: [`ai_ref/05_metodologia.md`](ai_ref/05_metodologia.md).

</details>

## 🗂️ Dónde está cada cosa

| Carpeta | Contenido |
|---|---|
| [`Fichas/`](Fichas) | Imágenes originales de las cartas. En [`nuevas_revisiones/`](Fichas/nuevas_revisiones), las que manda la gente y faltan por importar |
| [`fichas serializadas/`](fichas%20serializadas) | Un JSON y sus retratos por personaje |
| [`personajes recortados/`](personajes%20recortados) | Retratos sin fondo |
| `personajes nuevos/` | Borradores de fichas diseñadas con Claude Code. Se crea con el primero |
| [`plantilla html/`](plantilla%20html) | La carta como elemento HTML |
| [`WEB/`](WEB) | El código de [la web](https://mvd.njord224.net) |
| [`ai_ref/`](ai_ref) | Reglas, glosario, equilibrio y herramientas |

---

<div align="center">

Proyecto de fans, sin relación con los titulares de las marcas. Los personajes, logos e ilustraciones pertenecen a sus dueños.<br>
Gracias a Knight Models por el juego original y a los autores de las cartas, citados en cada una.

</div>
