# Flappy Bird

---

## 1. Introducción

### 1.1 Objetivo

El objetivo de este proyecto es desarrollar una versión personalizada del popular juego **Flappy Bird** en red. Este videojuego será programado en **Java utilizando la versión 8 update 241** e integrará el framework **LibGdx en su versión 1.12.1**. El propósito del proyecto es adquirir habilidades de investigación y aprendizaje autónomo aplicando los conocimientos adquiridos en la materia para desarrollar un videojuego completo. A través de este proyecto, se espera poder explorar y dominar el uso de **LibGdx**, una herramienta clave para el desarrollo de juegos en Java.

Se desea lograr que al finalizar el proyecto se cumplan todos los objetivos propuestos, resultando en un videojuego funcional y atractivo. Este proyecto nos permitirá aplicar de manera práctica los conocimientos de programación vistos en la materia, desarrollo en red y diseño de juegos, fomentando tanto la creatividad como las habilidades técnicas.

**Gameplay del juego:**  
https://www.youtube.com/watch?v=fQoJZuBwrkU

---

### 1.2 Alcance

El alcance del proyecto **"Flappy Bird"** involucra la creación del juego utilizando las tecnologías mencionadas, incluyendo tanto la versión de un jugador como la versión multijugador (en red). En términos de contenido y funcionalidades, el alcance se define de la siguiente manera:

#### Alcance Deseable

* La creación de diferentes niveles con distintas dificultades.  
* Implementación de personajes jugables personalizables.  
* Inclusión de varios escenarios con gráficos únicos.  
* Adición de efectos sonoros y música de fondo.  

#### Alcance Mínimo

* Un nivel básico.  
* Un personaje jugable con habilidades básicas.  
* Un escenario básico con gráficos simples.  
* Efectos sonoros esenciales.  

Este alcance mínimo garantiza que los jugadores tengan una experiencia básica pero completa, mientras que el alcance deseable proporciona una experiencia rica y variada con múltiples desafíos y elementos de juego.

---

### 1.3 Temas a investigar

* **LibGdx:** Investigar cómo utilizar el framework LibGdx para desarrollar el juego. Esto incluye entender su arquitectura, las herramientas que proporciona para la creación de gráficos 2D, manejo de eventos y más.  
* **Gráficos y Sprites:** Investigar recursos y técnicas para crear o adquirir sprites y tilesets que se adapten al estilo visual del juego.  
* **Animaciones:** Aprender a crear y gestionar animaciones de personajes y elementos dentro del juego.  
* **Bancos de Sonido:** Identificar recursos donde se puedan obtener música y efectos sonoros libres de derechos o con las licencias adecuadas.  
* **Integración de Sonido en LibGdx:** Investigar cómo incorporar y manejar música y efectos sonoros dentro del juego usando LibGdx.  

---

## 2. Descripción de la propuesta

### Concepto y Trama del Juego

El juego se llama **"Flappy Bird"**. Es un videojuego de desplazamiento lateral en el que el jugador controla un pájaro, tratando de volar entre columnas de tubos verdes sin tocar los obstáculos. La trama del juego es simple y adictiva, diseñada para proporcionar una experiencia de juego rápida y desafiante. El objetivo principal es obtener la mayor cantidad de puntos posible, que se gana pasando a través de los espacios entre los tubos.

En **Flappy Bird**, el jugador asume el papel de un pequeño pájaro que debe navegar a través de un interminable número de obstáculos. No hay un final definido en el juego; se trata de superar la puntuación más alta anterior. La simplicidad del concepto y la alta dificultad han sido claves en la popularidad del juego.

---

### Vista y Aspecto Gráfico

**Flappy Bird** se presenta con una vista lateral en 2D con gráficos simples pero coloridos. El juego utiliza un estilo de **pixel art** que es tanto nostálgico como visualmente atractivo. El diseño gráfico es minimalista, con un fondo estático que representa un cielo azul, a veces adornado con nubes o una ciudad lejana para variar el ambiente.

* **Entorno:** El fondo del juego es simple, con un cielo azul y ocasionales nubes. Los tubos verdes que el pájaro debe esquivar están inspirados en elementos clásicos de los juegos de plataformas.  
* **Personaje Principal:** El pájaro es el personaje principal y es diseñado con un estilo pixel art. Su animación es básica pero efectiva, con un aleteo que se activa cada vez que el jugador toca la pantalla o presiona una tecla.  
* **Obstáculos:** Los tubos verdes son los principales obstáculos en el juego. Están diseñados en un estilo pixel art y vienen en pares, con un espacio entre ellos que el pájaro debe atravesar.  

---

### Controles del Juego

El control de **Flappy Bird** es extremadamente sencillo, lo que contribuye a su accesibilidad y popularidad. A pesar de la simplicidad de los controles, el juego es desafiante y requiere precisión y reflejos rápidos.

* **Salto:** El jugador puede hacer que el pájaro aletee y suba ligeramente tocando la pantalla (en dispositivos móviles) o presionando una tecla o haciendo click en el mouse (en ordenadores). Cada toque o presión hace que el pájaro suba, y en ausencia de estas acciones, el pájaro caerá debido a la gravedad.  
* **Movimiento hacia adelante:** El pájaro se mueve automáticamente hacia adelante a una velocidad constante. El jugador solo controla la altura del vuelo mediante el aleteo.  

Estos controles simples hacen que **Flappy Bird** sea fácil de aprender pero difícil de dominar, lo que añade a su naturaleza adictiva.

---

### Mecánicas de Juego

**Flappy Bird** presenta una serie de mecánicas de juego simples pero desafiantes que hacen que el juego sea adictivo y entretenido:

* **Aleteo:** El pájaro sube ligeramente cada vez que el jugador toca la pantalla o presiona una tecla. Este es el único control directo que el jugador tiene sobre el personaje.  
* **Gravedad:** En ausencia de aleteo, el pájaro cae debido a la gravedad, lo que obliga al jugador a mantener un ritmo constante de toques para evitar que el pájaro se estrelle contra el suelo.  
* **Colisiones:** El juego termina si el pájaro choca con uno de los tubos o con el suelo. Esto reinicia el progreso del jugador y devuelve al pájaro a la posición inicial.  
* **Generación de Obstáculos:** Los tubos se generan de forma continua desde la derecha de la pantalla y se mueven hacia la izquierda. Los espacios entre los tubos varían ligeramente en altura para aumentar la dificultad.  
* **Puntuación:** El jugador gana un punto cada vez que el pájaro pasa con éxito entre un par de tubos. La puntuación se muestra en la parte superior de la pantalla y se guarda la puntuación más alta alcanzada.  
* **Velocidad:** A medida que el jugador progresa, la velocidad a la que se mueven los tubos puede aumentar, haciendo el juego más desafiante.  

---

### Reglas y Objetivos

Las reglas y objetivos de **Flappy Bird** son directas y contribuyen a la naturaleza adictiva del juego:

* **Objetivo Principal:** El objetivo principal del juego es lograr la mayor cantidad de puntos posible pasando a través de los espacios entre los tubos.  
* **Reglas del Juego:**
  * El jugador controla el pájaro para mantenerlo volando y evitar que choque con los tubos o el suelo.  
  * Cada vez que el pájaro pasa con éxito entre un par de tubos, el jugador gana un punto.  
  * Si el pájaro choca con un tubo o el suelo, el juego termina y el jugador debe reiniciar desde el principio.  
* **Fin del Juego:** El juego no tiene un final definido. El objetivo es superar la puntuación más alta anterior, proporcionando un incentivo constante para seguir jugando.  
* **Puntuación y Progreso:**
  * La puntuación actual se muestra en la pantalla durante el juego.  
  * La puntuación más alta alcanzada se guarda y se muestra como una meta para los jugadores.  
  * No hay niveles o etapas; el juego se desarrolla en un bucle continuo hasta que el jugador falla.  

Estas mecánicas y reglas simples pero efectivas son lo que hicieron de **Flappy Bird** un fenómeno viral, proporcionando una experiencia de juego rápida y desafiante que es fácil de aprender pero difícil de dominar.

---

## 3. Multijugador

### Descripción General

La funcionalidad multijugador en **Flappy Bird** permitirá a dos jugadores competir en tiempo real. Ambos jugadores verán a sus personajes en la pantalla al mismo tiempo y competirán para ver quién puede sobrevivir más tiempo esquivando los obstáculos.

### Modo de Juego

* **Competición en Tiempo Real:** Los dos jugadores juegan simultáneamente y pueden ver el progreso del otro en sus pantallas. Cada jugador controla su propio pájaro y compite para pasar por los espacios entre los tubos sin chocar.  
* **Eliminación:** El juego continúa hasta que uno de los jugadores choca con un obstáculo (un tubo o el suelo). El jugador que sobreviva más tiempo es declarado el ganador de la partida.  

Esta funcionalidad multijugador añade una capa de emoción y competencia, permitiendo a los jugadores desafiar a sus amigos y ver quién tiene mejores reflejos y habilidades en el juego.

---

## 4. Aportes

El alumno podrá hacer los aportes y agregados que quiera si así lo desea.

---

> [[Volver al inicio del repositorio](https://github.com/ArenasTI/Flappy-Boldo)