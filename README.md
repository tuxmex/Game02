# 📘 Guía Paso a Paso: Construyendo Space Dodger

Esta guía te llevará paso a paso por la construcción completa del juego, explicando cada decisión y cada línea de código importante.

## 🎯 Objetivo de Esta Guía

Al final de esta guía, habrás construido un juego arcade completo y entenderás:
- Cómo estructurar un proyecto Android profesional
- Cómo funciona Jetpack Compose
- Cómo implementar la arquitectura MVVM
- Cómo crear animaciones y gráficos personalizados

---

## 📅 FASE 1: Configuración Inicial

### Paso 1.1: Crear el Proyecto en Android Studio

**Tiempo estimado: 15 minutos**

1. **Abre Android Studio**

2. **Nuevo Proyecto**:
   - Click en "New Project"
   - Selecciona "Empty Activity"
   - Click "Next"


3. **Configuración**:
   ```
   Name: SpaceDodger
   Package name: com.tuempresa.spacedodger
   Save location: [Tu carpeta de proyectos]
   Language: Kotlin
   Minimum SDK: API 24 (Android 7.0)
   Build configuration language: Kotlin DSL
   ```

4. **Click en "Finish"** y espera a que Gradle sincronice

**💡 CONCEPTO**: El nombre del paquete es como tu dirección única en el mundo Android. Debe ser única y seguir el formato: `com.empresa.nombreapp`

### Paso 1.2: Configurar build.gradle.kts

**Tiempo estimado: 10 minutos**
1. **Abre `gradle/libs.versions.toml`**
```toml
[versions]
activityCompose = "1.11.0"
agp = "8.12.3"
composeBom = "2025.11.00"
coreKtx = "1.17.0"
kotlin = "2.2.21"
lifecycleViewmodelCompose = "2.9.4"


[libraries]
androidx-activity-compose = { module = "androidx.activity:activity-compose", version.ref = "activityCompose" }
androidx-compose-bom = { module = "androidx.compose:compose-bom", version.ref = "composeBom" }
androidx-core-ktx = { module = "androidx.core:core-ktx", version.ref = "coreKtx" }
androidx-lifecycle-runtime-ktx = { module = "androidx.lifecycle:lifecycle-runtime-ktx", version.ref = "lifecycleViewmodelCompose" }
androidx-lifecycle-viewmodel-compose = { module = "androidx.lifecycle:lifecycle-viewmodel-compose", version.ref = "lifecycleViewmodelCompose" }
androidx-material3 = { module = "androidx.compose.material3:material3" }
androidx-ui = { module = "androidx.compose.ui:ui" }

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
kotlin-compose = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlin" }
```

2. **Abre `app/build.gradle.kts`**

3. **Agrega las dependencias de Compose**:

```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.kotlin.compose)
}

android {
    namespace = "mx.edu.utng.arg.spacedodger"
    compileSdk = 36

    defaultConfig {
        applicationId = "mx.edu.utng.arg.spacedodger"
        minSdk = 24
        targetSdk = 36
        versionCode = 1
        versionName = "1.0"

        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    }

    buildTypes {
        release {
            isMinifyEnabled = false
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_11
        targetCompatibility = JavaVersion.VERSION_11
    }
    kotlinOptions {
        jvmTarget = "11"
    }
    buildFeatures {
        compose = true
    }
}

dependencies {
    // Core Android
    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.lifecycle.runtime.ktx)
    implementation(libs.androidx.activity.compose)

    // Compose
    implementation(platform(libs.androidx.compose.bom))
    implementation(libs.androidx.ui)
    implementation(libs.androidx.material3)

    // ViewModel
    implementation(libs.androidx.lifecycle.viewmodel.compose)
}
```

3. **Sincroniza el proyecto**: Click en "Sync Now"

**💡 CONCEPTO**: Las dependencias son como ingredientes que necesitas para tu receta. BOM (Bill of Materials) asegura que todas las versiones sean compatibles.

### Paso 1.3: Configurar AndroidManifest.xml

**Tiempo estimado: 5 minutos**

1. **Abre `app/src/main/AndroidManifest.xml`**

2. **Configura la Activity para pantalla completa**:

```xml
<activity
    android:name=".MainActivity"
    android:screenOrientation="portrait"
    android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen">
```

**💡 CONCEPTO**: `screenOrientation="portrait"` bloquea la pantalla en vertical, evitando rotaciones accidentales durante el juego.

---

## 📅 FASE 2: Modelos de Datos 

### Paso 2.1: Crear la Estructura de Carpetas

**Tiempo estimado: 5 minutos**

1. **Click derecho en `mx.edu.utng.spacedodger`**
2. **New > Package**
3. **Crea estos packages**:
   - `data`
   - `ui`
   - `ui.screens`
   - `ui.components`
   - `viewmodel`

**💡 CONCEPTO**: Organizamos el código por responsabilidades, no por tipo de archivo. Esto es arquitectura modular.

### Paso 2.2: Crear GameState.kt

**Tiempo estimado: 15 minutos**

1. **Click derecho en `data`** > New > Kotlin Class/File
2. **Nombre**: `GameState`
3. **Escribe**:

```kotlin
package mx.edu.utng.arg.spacedodger.data

/**
 * GameState representa el estado completo del juego en un momento dado.
 * Es como una fotografía instantánea de todo lo que está pasando en el juego.
 *
 * @property playerX Posición horizontal del jugador (0.0 = izquierda, 1.0 = derecha)
 * @property playerY Posición vertical del jugador (0.0 = arriba, 1.0 = abajo)
 * @property asteroids Lista de todos los asteroides actualmente en pantalla
 * @property score Puntuación actual del jugador
 * @property isGameOver Indica si el juego ha terminado (colisión detectada)
 * @property isPaused Indica si el juego está pausado
 * @property highScore Puntuación más alta alcanzada
 * @property level Nivel actual de dificultad
 */
data class GameState(
    val playerX: Float = 0.5f,
    val playerY: Float = 0.8f,
    val asteroids: List<Asteroid> = emptyList(),
    val score: Int = 0,
    val isGameOver: Boolean = false,
    val isPaused: Boolean = false,
    val highScore: Int = 0,
    val level: Int = 1
)

/**
 * Asteroid representa un asteroide individual en el juego.
 * Cada asteroide tiene su propia posición y velocidad.
 *
 * @property id Identificador único del asteroide (importante para Compose)
 * @property x Posición horizontal (0.0 a 1.0)
 * @property y Posición vertical (0.0 a 1.0)
 * @property speed Velocidad de caída (cuánto se mueve en cada frame)
 * @property size Tamaño relativo del asteroide (0.5 a 1.5)
 */
data class Asteroid(
    val id: Int,
    val x: Float,
    val y: Float,
    val speed: Float,
    val size: Float = 1.0f
)

/**
 * Star representa una estrella en el fondo animado.
 *
 * @property x Posición horizontal
 * @property y Posición vertical
 * @property size Tamaño de la estrella (1.0 a 3.0 píxeles)
 * @property speed Velocidad de movimiento del parallax
 */
data class Star(
    val x: Float,
    val y: Float,
    val size: Float,
    val speed: Float
)

```

**💡 CONCEPTOS CLAVE**:
- `data class`: Kotlin genera automáticamente `equals()`, `hashCode()`, `toString()`, `copy()`
- `val`: Inmutabilidad - los valores no cambian, creamos nuevas copias
- `Float`: Números decimales para posiciones precisas
- `= 0.5f`: Valores por defecto

**🎓 EJERCICIO**: ¿Por qué usamos valores entre 0.0 y 1.0 para posiciones?
**Respuesta**: Son posiciones relativas. 0.5 = centro, sin importar el tamaño de pantalla.

---

## 📅 FASE 3: ViewModel y Lógica (Día 2)

### Paso 3.1: Crear GameViewModel.kt

**Tiempo estimado: 30 minutos**

1. **Click derecho en `viewmodel`** > New > Kotlin Class/File
2. **Nombre**: `GameViewModel`
3. **Comienza con la estructura básica**:

```kotlin
package mx.edu.utng.arg.spacedodger.viewmodel

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import mx.edu.utng.arg.spacedodger.data.Asteroid
import mx.edu.utng.arg.spacedodger.data.GameState
import kotlinx.coroutines.Job
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch
import kotlin.math.sqrt
import kotlin.random.Random

/**
 * GameViewModel es el cerebro del juego.
 * Maneja toda la lógica: movimiento, colisiones, puntuación, etc.
 * 
 * Piensa en esto como el director de una orquesta:
 * - Coordina todos los elementos (nave, asteroides, puntuación)
 * - Mantiene el ritmo (game loop a 60 FPS)
 * - Responde a las acciones del usuario
 */
class GameViewModel : ViewModel() {

    // StateFlow es como un canal de televisión en vivo
    // Todos pueden ver el estado actual y recibir actualizaciones automáticamente
    private val _gameState = MutableStateFlow(GameState())
    val gameState: StateFlow<GameState> = _gameState.asStateFlow()

    // Job del game loop - permite cancelarlo cuando sea necesario
    private var gameJob: Job? = null

    // Contador para IDs únicos de asteroides
    private var asteroidIdCounter = 0

    // Constantes del juego (como las reglas de un juego de mesa)
    private val baseAsteroidSpeed = 0.008f
    private val playerRadius = 0.04f
    private val asteroidBaseRadius = 0.05f
    
    init {
        // Cuando se crea el ViewModel, iniciamos el juego automáticamente
        startGame()
    }

    /**
     * Inicia el game loop principal.
     * Es como encender un motor que corre constantemente.
     * Se ejecuta 60 veces por segundo (60 FPS) para mantener el juego fluido.
     */
    fun startGame() {
        // Cancelar cualquier juego anterior que esté corriendo
        gameJob?.cancel()
        
        // Iniciar un nuevo juego en una coroutine
        gameJob = viewModelScope.launch {
            while (true) {
                // Esperar 16 milisegundos (1000ms / 60 = 16.66ms para 60 FPS)
                delay(16L)
                
                // Solo actualizar si el juego no está pausado ni terminado
                if (!_gameState.value.isPaused && !_gameState.value.isGameOver) {
                    updateGame()
                }
            }
        }
    }

    /**
     * Actualiza el estado del juego en cada frame.
     * Es como actualizar la posición de las piezas en un tablero de ajedrez.
     */
    private fun updateGame() {
        _gameState.update { currentState ->
            // 1. MOVER ASTEROIDES HACIA ABAJO
            // Cada asteroide se mueve según su velocidad
            val updatedAsteroids = currentState.asteroids
                .map { asteroid ->
                    asteroid.copy(y = asteroid.y + asteroid.speed)
                }
                .filter { it.y < 1.2f } // Eliminar asteroides que salieron de pantalla

            // 2. GENERAR NUEVOS ASTEROIDES
            // La probabilidad aumenta con el nivel (como subir la dificultad)
            val spawnChance = 0.02f + (currentState.level * 0.002f)
            val newAsteroids = if (Random.nextFloat() < spawnChance) {
                updatedAsteroids + createNewAsteroid(currentState.level)
            } else {
                updatedAsteroids
            }

            // 3. VERIFICAR COLISIONES
            val collision = checkCollision(
                currentState.playerX,
                currentState.playerY,
                newAsteroids
            )

            // 4. ACTUALIZAR PUNTUACIÓN
            // Incrementar puntuación si no hay colisión
            val newScore = if (!collision) currentState.score + 1 else currentState.score
            
            // 5. CALCULAR NIVEL
            // Subir de nivel cada 500 puntos
            val newLevel = (newScore / 500) + 1

            // 6. ACTUALIZAR HIGH SCORE
            val newHighScore = maxOf(currentState.highScore, newScore)

            // Retornar el nuevo estado actualizado
            currentState.copy(
                asteroids = newAsteroids,
                score = newScore,
                level = newLevel,
                highScore = newHighScore,
                isGameOver = collision
            )
        }
    }

    /**
     * Crea un nuevo asteroide con posición y velocidad aleatorias.
     * Es como lanzar una nueva pieza al tablero.
     * 
     * @param level Nivel actual para ajustar dificultad
     * @return Un nuevo asteroide con propiedades aleatorias
     */
    private fun createNewAsteroid(level: Int): Asteroid {
        // Velocidad aumenta con el nivel
        val speedMultiplier = 1f + (level * 0.15f)
        
        return Asteroid(
            id = asteroidIdCounter++,
            x = Random.nextFloat(), // Posición X aleatoria (0.0 a 1.0)
            y = -0.1f, // Empieza arriba de la pantalla
            speed = (Random.nextFloat() * 0.005f + baseAsteroidSpeed) * speedMultiplier,
            size = Random.nextFloat() * 0.5f + 0.75f // Tamaño variable (0.75 a 1.25)
        )
    }

    /**
     * Verifica si hay colisión entre el jugador y algún asteroide.
     * Usa geometría básica: si la distancia entre centros es menor
     * que la suma de radios, hay colisión.
     * 
     * Es como verificar si dos círculos se tocan en un papel.
     * 
     * @param playerX Posición X del jugador
     * @param playerY Posición Y del jugador
     * @param asteroids Lista de asteroides a verificar
     * @return true si hay colisión, false si no
     */
    private fun checkCollision(
        playerX: Float,
        playerY: Float,
        asteroids: List<Asteroid>
    ): Boolean {
        return asteroids.any { asteroid ->
            // Calcular distancia entre centros usando teorema de Pitágoras
            val dx = playerX - asteroid.x
            val dy = playerY - asteroid.y
            val distance = sqrt(dx * dx + dy * dy)
            
            // Radio del asteroide varía según su tamaño
            val asteroidRadius = asteroidBaseRadius * asteroid.size
            
            // ¿La distancia es menor que la suma de radios?
            distance < (playerRadius + asteroidRadius)
        }
    }

    /**
     * Mueve el jugador a una nueva posición X.
     * Es como mover tu personaje en un videojuego.
     * 
     * @param x Nueva posición X (0.0 a 1.0)
     */
    fun movePlayer(x: Float) {
        // Asegurar que x esté entre 0 y 1 (como poner rieles a un tren)
        val clampedX = x.coerceIn(0f, 1f)
        
        _gameState.update { currentState ->
            currentState.copy(playerX = clampedX)
        }
    }

    /**
     * Alterna el estado de pausa del juego.
     * Es como presionar el botón de pausa en un control remoto.
     */
    fun togglePause() {
        _gameState.update { currentState ->
            currentState.copy(isPaused = !currentState.isPaused)
        }
    }

    /**
     * Reinicia el juego a su estado inicial.
     * Es como presionar el botón de reset en una consola.
     */
    fun restartGame() {
        // Cancelar el juego actual
        gameJob?.cancel()
        
        // Resetear el estado manteniendo el high score
        val currentHighScore = _gameState.value.highScore
        _gameState.value = GameState(highScore = currentHighScore)
        
        // Reiniciar contador de asteroides
        asteroidIdCounter = 0
        
        // Iniciar nuevo juego
        startGame()
    }

    /**
     * Limpieza cuando el ViewModel es destruido.
     * Es como apagar las luces al salir de una habitación.
     */
    override fun onCleared() {
        super.onCleared()
        gameJob?.cancel()
    }
}
```

**💡 CONCEPTOS CLAVE**:
- `ViewModel`: Sobrevive a rotaciones de pantalla
- `StateFlow`: Flujo de datos observable
- `private val _gameState`: Solo nosotros podemos modificarlo
- `val gameState`: Otros solo pueden observarlo

**💡 CONCEPTO**: `asteroidIdCounter++` incrementa DESPUÉS de usar el valor. Es atómico.

**💡 CONCEPTO**: Usamos el teorema de Pitágoras: `distancia = √(dx² + dy²)`

**🎓 EJERCICIO**: Si dx=3 y dy=4, ¿cuál es la distancia?
**Respuesta**: √(9 + 16) = √25 = 5


**🎓 ANALOGÍA**: Es como tener una caja fuerte (private) con una ventana (public) para ver el contenido pero no tocarlo.

**💡 CONCEPTOS CLAVE**:
- `viewModelScope`: Coroutine que se cancela automáticamente
- `delay(16L)`: Espera 16ms = ~60 FPS (1000ms / 60)
- `while(true)`: Loop infinito (se cancela con el ViewModel)

---

## 📅 FASE 4: Componentes Visuales Básicos (Día 3)
### Paso 4.1: Crear el componente ui.components.SpaceshipView.kt 


```kotlin
package mx.edu.utng.arg.spacedodger.ui.components

import androidx.compose.foundation.Canvas
import androidx.compose.foundation.layout.BoxWithConstraints
import androidx.compose.foundation.layout.offset
import androidx.compose.foundation.layout.size
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.geometry.Size
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.Path
import androidx.compose.ui.graphics.drawscope.Stroke
import androidx.compose.ui.unit.IntOffset
import androidx.compose.ui.unit.dp

/**
 * SpaceshipView dibuja la nave espacial del jugador.
 * 
 * La nave es un triángulo (como una flecha apuntando hacia arriba)
 * con una cabina circular y motores en la base.
 * 
 * Es como dibujar con lápices de colores en un papel,
 * pero usando código en lugar de lápices.
 * 
 * @param x Posición horizontal (0.0 = izquierda, 1.0 = derecha)
 * @param y Posición vertical (0.0 = arriba, 1.0 = abajo)
 */
@Composable
fun SpaceshipView(x: Float, y: Float) {
    BoxWithConstraints {
        // Convertir posición relativa (0-1) a píxeles reales
        val xPixels = x * constraints.maxWidth.toFloat()
        val yPixels = y * constraints.maxHeight.toFloat()
        
        // Tamaño de la nave
        val shipSize = 50.dp
        
        Canvas(
            modifier = Modifier
                .offset { 
                    IntOffset(
                        (xPixels - 25.dp.toPx()).toInt(),
                        (yPixels - 25.dp.toPx()).toInt()
                    ) 
                }
                .size(shipSize)
        ) {
            val width = size.width
            val height = size.height
            
            // 1. CUERPO PRINCIPAL (Triángulo)
            // Es como dibujar un triángulo con tres puntos
            val bodyPath = Path().apply {
                moveTo(width / 2, 0f)           // Punta superior (nariz)
                lineTo(width * 0.2f, height)    // Esquina inferior izquierda
                lineTo(width * 0.8f, height)    // Esquina inferior derecha
                close()                          // Conectar al punto inicial
            }
            
            // Dibujar el cuerpo con relleno cyan
            drawPath(
                path = bodyPath,
                color = Color(0xFF00CED1) // Cyan oscuro
            )
            
            // Dibujar borde del cuerpo
            drawPath(
                path = bodyPath,
                color = Color(0xFF00FFFF), // Cyan brillante
                style = Stroke(width = 2f)
            )
            
            // 2. CABINA (Círculo en la parte superior)
            // La cabina del piloto, como una ventana
            drawCircle(
                color = Color(0xFF87CEEB), // Azul cielo
                radius = width / 8,
                center = Offset(width / 2, height * 0.35f)
            )
            
            // Borde de la cabina
            drawCircle(
                color = Color.White,
                radius = width / 8,
                center = Offset(width / 2, height * 0.35f),
                style = Stroke(width = 1.5f)
            )
            
            // 3. MOTORES (Dos rectángulos en la base)
            // Motor izquierdo
            drawRect(
                color = Color(0xFFFF6B35), // Naranja (fuego)
                topLeft = Offset(width * 0.25f, height * 0.85f),
                size = Size(width * 0.15f, height * 0.2f)
            )
            
            // Motor derecho
            drawRect(
                color = Color(0xFFFF6B35), // Naranja (fuego)
                topLeft = Offset(width * 0.6f, height * 0.85f),
                size = Size(width * 0.15f, height * 0.2f)
            )
            
            // 4. ALAS LATERALES
            // Ala izquierda
            val leftWingPath = Path().apply {
                moveTo(width * 0.2f, height * 0.6f)
                lineTo(0f, height * 0.8f)
                lineTo(width * 0.2f, height * 0.9f)
                close()
            }
            drawPath(
                path = leftWingPath,
                color = Color(0xFF008B8B) // Cyan más oscuro
            )
            
            // Ala derecha
            val rightWingPath = Path().apply {
                moveTo(width * 0.8f, height * 0.6f)
                lineTo(width, height * 0.8f)
                lineTo(width * 0.8f, height * 0.9f)
                close()
            }
            drawPath(
                path = rightWingPath,
                color = Color(0xFF008B8B) // Cyan más oscuro
            )
            
            // 5. DETALLES DECORATIVOS (líneas en el cuerpo)
            // Línea decorativa 1
            drawLine(
                color = Color(0xFF00FFFF),
                start = Offset(width / 2, height * 0.5f),
                end = Offset(width / 2, height * 0.7f),
                strokeWidth = 2f
            )
            
            // Líneas laterales
            drawLine(
                color = Color(0xFF00FFFF),
                start = Offset(width * 0.35f, height * 0.55f),
                end = Offset(width * 0.35f, height * 0.75f),
                strokeWidth = 1.5f
            )
            
            drawLine(
                color = Color(0xFF00FFFF),
                start = Offset(width * 0.65f, height * 0.55f),
                end = Offset(width * 0.65f, height * 0.75f),
                strokeWidth = 1.5f
            )
        }
    }
}

```
### Paso 4.2: Crear el componente ui.components.AsteroidView.kt 
```kotlin
package mx.edu.utng.arg.spacedodger.ui.components

import androidx.compose.foundation.Canvas
import androidx.compose.foundation.layout.BoxWithConstraints
import androidx.compose.foundation.layout.offset
import androidx.compose.foundation.layout.size
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.drawscope.Stroke
import androidx.compose.ui.unit.IntOffset
import androidx.compose.ui.unit.dp
import mx.edu.utng.arg.spacedodger.data.Asteroid
import kotlin.math.cos
import kotlin.math.sin

/**
 * AsteroidView dibuja un asteroide individual.
 * 
 * Los asteroides son rocas espaciales con forma irregular
 * que caen desde arriba. Cada uno tiene:
 * - Forma ligeramente diferente (usando matemáticas)
 * - Cráteres de impacto
 * - Tamaño variable
 * 
 * Es como dibujar una piedra con textura,
 * pero cada piedra es única.
 * 
 * @param asteroid El objeto Asteroid con posición y propiedades
 */
@Composable
fun AsteroidView(asteroid: Asteroid) {
    BoxWithConstraints {
        // Convertir posición relativa a píxeles
        val xPixels = asteroid.x * constraints.maxWidth.toFloat()
        val yPixels = asteroid.y * constraints.maxHeight.toFloat()
        
        // Tamaño base del asteroide (ajustado por su propiedad size)
        val baseSize = 40.dp
        val scaledSize = baseSize * asteroid.size
        
        Canvas(
            modifier = Modifier
                .offset { 
                    IntOffset(
                        (xPixels - (scaledSize.toPx() / 2)).toInt(),
                        (yPixels - (scaledSize.toPx() / 2)).toInt()
                    ) 
                }
                .size(scaledSize)
        ) {
            val radius = size.width / 2
            val center = Offset(size.width / 2, size.height / 2)
            
            // 1. FORMA BASE DEL ASTEROIDE
            // Dibujar múltiples círculos irregulares para dar textura
            // Es como apilar círculos de diferentes tamaños
            
            // Círculo principal (el más grande)
            drawCircle(
                color = Color(0xFF4A4A4A), // Gris oscuro
                radius = radius,
                center = center
            )
            
            // Crear forma irregular con círculos adicionales
            // Usamos el ID del asteroide como semilla para que cada uno sea único
            val seed = asteroid.id
            for (i in 0..5) {
                val angle = (i * 60f + seed * 15) * Math.PI / 180f
                val distance = radius * 0.3f
                val offsetX = (cos(angle) * distance).toFloat()
                val offsetY = (sin(angle) * distance).toFloat()
                
                drawCircle(
                    color = Color(0xFF3A3A3A), // Gris más oscuro
                    radius = radius * 0.4f,
                    center = Offset(
                        center.x + offsetX,
                        center.y + offsetY
                    )
                )
            }
            
            // 2. CRÁTERES DE IMPACTO
            // Dibujar círculos más pequeños y oscuros como cráteres
            // Es como hacer agujeros en una pelota de plastilina
            
            // Cráter grande central
            drawCircle(
                color = Color(0xFF2A2A2A),
                radius = radius * 0.25f,
                center = Offset(
                    center.x + radius * 0.2f,
                    center.y - radius * 0.15f
                )
            )
            
            // Cráter mediano
            drawCircle(
                color = Color(0xFF2A2A2A),
                radius = radius * 0.18f,
                center = Offset(
                    center.x - radius * 0.25f,
                    center.y + radius * 0.1f
                )
            )
            
            // Cráter pequeño
            drawCircle(
                color = Color(0xFF2A2A2A),
                radius = radius * 0.12f,
                center = Offset(
                    center.x + radius * 0.1f,
                    center.y + radius * 0.3f
                )
            )
            
            // 3. DETALLES Y TEXTURAS
            // Agregar pequeños puntos como detalles de superficie
            
            // Puntos claros (como minerales brillantes)
            for (i in 0..8) {
                val angle = (i * 40f + seed * 20) * Math.PI / 180f
                val distance = radius * (0.4f + (i % 3) * 0.15f)
                val offsetX = (cos(angle) * distance).toFloat()
                val offsetY = (sin(angle) * distance).toFloat()
                
                drawCircle(
                    color = Color(0xFF5A5A5A), // Gris más claro
                    radius = radius * 0.08f,
                    center = Offset(
                        center.x + offsetX,
                        center.y + offsetY
                    )
                )
            }
            
            // 4. BORDE PARA DEFINICIÓN
            // Un borde sutil para que se vea más definido contra el fondo
            drawCircle(
                color = Color(0xFF6A6A6A),
                radius = radius,
                center = center,
                style = Stroke(width = 1f)
            )
            
            // 5. SOMBRA INTERIOR (opcional)
            // Crear efecto 3D con un gradiente simulado
            drawCircle(
                color = Color.Black.copy(alpha = 0.2f),
                radius = radius * 0.9f,
                center = Offset(
                    center.x + radius * 0.1f,
                    center.y + radius * 0.1f
                )
            )
        }
    }
}

```

Dibujamos asteroides con:
1. Círculo base gris
2. Cráteres más oscuros
3. Puntos de detalle
4. Variación usando el ID como semilla

**💡 CONCEPTO**: Usar el ID como semilla hace que cada asteroide sea único pero consistente.

### Paso 4.3: Crear el componente ui.components.StarBackground.kt 

1. **Click derecho en `ui`** > New > Kotlin Class/File
2. **Nombre**: `StarBackground`
3. **Copia el código completo del archivo original**
   
**💡 CONCEPTOS CLAVE**:
- `Canvas`: Lienzo para dibujar
- `rememberInfiniteTransition`: Animación que nunca termina
- `animateFloat`: Anima un valor float suavemente

```kotlin
package mx.edu.utng.arg.spacedodger.ui.components

import androidx.compose.animation.core.*
import androidx.compose.foundation.Canvas
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.remember
import androidx.compose.ui.Modifier
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.graphics.Color
import kotlin.random.Random

/**
 * StarBackground crea un campo de estrellas animado.
 * 
 * Las estrellas se mueven de arriba hacia abajo para dar
 * la sensación de que la nave está avanzando por el espacio.
 * 
 * Es como ver las estrellas pasar por la ventana de un tren,
 * pero en el espacio.
 * 
 * Usamos animación infinita para que nunca se detenga.
 */
@Composable
fun StarBackground() {
    // Crear animación infinita que nunca se detiene
    val infiniteTransition = rememberInfiniteTransition(label = "star_animation")
    
    // Animación del desplazamiento vertical
    // Va de 0 a 1000 y se repite indefinidamente
    val offsetY by infiniteTransition.animateFloat(
        initialValue = 0f,
        targetValue = 1000f,
        animationSpec = infiniteRepeatable(
            animation = tween(
                durationMillis = 20000, // 20 segundos para un ciclo completo
                easing = LinearEasing    // Velocidad constante
            ),
            repeatMode = RepeatMode.Restart // Reiniciar al terminar
        ),
        label = "offset_y"
    )
    
    // Generar posiciones de estrellas fijas (no cambian)
    // Usamos remember para que las estrellas mantengan su posición
    val stars = remember {
        List(150) { index ->
            StarData(
                id = index,
                x = Random.nextFloat(),        // Posición X aleatoria (0.0 a 1.0)
                y = Random.nextFloat(),        // Posición Y aleatoria (0.0 a 1.0)
                size = Random.nextFloat() * 2f + 1f, // Tamaño (1 a 3 píxeles)
                brightness = Random.nextFloat() * 0.5f + 0.5f, // Brillo (0.5 a 1.0)
                speed = Random.nextFloat() * 0.5f + 0.5f // Velocidad relativa
            )
        }
    }
    
    Canvas(modifier = Modifier.fillMaxSize()) {
        val width = size.width
        val height = size.height
        
        // Dibujar cada estrella
        stars.forEach { star ->
            // Calcular posición con efecto parallax
            // Las estrellas más rápidas crean sensación de profundidad
            val x = star.x * width
            val y = ((star.y * height + offsetY * star.speed) % height)
            
            // Color de la estrella con brillo variable
            val starColor = Color.White.copy(alpha = star.brightness)
            
            // Dibujar la estrella como un círculo pequeño
            drawCircle(
                color = starColor,
                radius = star.size,
                center = Offset(x, y)
            )
            
            // Agregar un pequeño brillo (opcional)
            // Es como un destello de luz
            if (star.size > 2f) {
                drawCircle(
                    color = starColor.copy(alpha = star.brightness * 0.3f),
                    radius = star.size * 1.5f,
                    center = Offset(x, y)
                )
            }
        }
        
        // Dibujar algunas "estrellas fugaces" ocasionales
        // Son líneas que cruzan rápidamente
        if (offsetY.toInt() % 500 < 50) {
            val shootingStarX = (offsetY % width)
            val shootingStarY = height * 0.3f
            
            drawLine(
                color = Color.White.copy(alpha = 0.6f),
                start = Offset(shootingStarX, shootingStarY),
                end = Offset(shootingStarX + 30f, shootingStarY + 30f),
                strokeWidth = 2f
            )
        }
    }
}

/**
 * Clase de datos para representar una estrella individual.
 * Cada estrella tiene propiedades únicas que la hacen diferente.
 * 
 * @property id Identificador único
 * @property x Posición horizontal (0.0 a 1.0)
 * @property y Posición vertical (0.0 a 1.0)
 * @property size Tamaño en píxeles
 * @property brightness Nivel de brillo (0.0 a 1.0)
 * @property speed Velocidad relativa del parallax
 */
private data class StarData(
    val id: Int,
    val x: Float,
    val y: Float,
    val size: Float,
    val brightness: Float,
    val speed: Float
)

```
### Paso 4.4: Crear el componente ui.components.GameHUD.kt 
```kotlin
package mx.edu.utng.arg.spacedodger.ui.components

import androidx.compose.foundation.background
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.Button
import androidx.compose.material3.ButtonDefaults
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

/**
 * GameHUD muestra la información del juego en pantalla.
 * 
 * HUD significa "Head-Up Display" (Visualización Frontal).
 * Es como el tablero de instrumentos de un avión:
 * muestra información importante sin obstruir la vista.
 * 
 * Muestra:
 * - Puntuación actual
 * - Nivel actual
 * - Puntuación más alta
 * - Indicador de pausa
 * - Mensaje de Game Over
 * 
 * @param score Puntuación actual
 * @param level Nivel actual
 * @param highScore Puntuación más alta
 * @param isPaused Si el juego está pausado
 * @param isGameOver Si el juego terminó
 * @param onPauseClick Callback cuando se presiona pausa
 * @param onRestartClick Callback cuando se presiona reiniciar
 */
@Composable
fun GameHUD(
    score: Int,
    level: Int,
    highScore: Int,
    isPaused: Boolean,
    isGameOver: Boolean,
    onPauseClick: () -> Unit,
    onRestartClick: () -> Unit
) {
    // Contenedor principal que ocupa toda la pantalla
    // pero no interfiere con los toques (clickable = false por defecto)
    Box(
        modifier = Modifier.fillMaxSize()
    ) {
        // PANEL SUPERIOR: Información del juego
        Column(
            modifier = Modifier
                .fillMaxWidth()
                .align(Alignment.TopCenter)
                .padding(16.dp)
        ) {
            // Puntuación actual
            InfoCard(
                label = "PUNTUACIÓN",
                value = score.toString(),
                color = Color(0xFF00CED1) // Cyan
            )
            
            Spacer(modifier = Modifier.height(8.dp))
            
            // Información secundaria en fila
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceBetween
            ) {
                // Nivel actual
                InfoCard(
                    label = "NIVEL",
                    value = level.toString(),
                    color = Color(0xFFFFD700), // Dorado
                    modifier = Modifier.weight(1f)
                )
                
                Spacer(modifier = Modifier.width(8.dp))
                
                // Récord personal
                InfoCard(
                    label = "RÉCORD",
                    value = highScore.toString(),
                    color = Color(0xFFFF6B35), // Naranja
                    modifier = Modifier.weight(1f)
                )
            }
        }
        
        // PANEL LATERAL: Botones de control
        Column(
            modifier = Modifier
                .align(Alignment.CenterEnd)
                .padding(16.dp),
            verticalArrangement = Arrangement.spacedBy(12.dp)
        ) {
            // Botón de pausa
            ControlButton(
                text = if (isPaused) "▶" else "⏸",
                onClick = onPauseClick,
                backgroundColor = Color(0xFF4CAF50), // Verde
                enabled = !isGameOver
            )
            
            // Botón de reinicio
            ControlButton(
                text = "↻",
                onClick = onRestartClick,
                backgroundColor = Color(0xFFF44336) // Rojo
            )
        }
        
        // MENSAJE DE PAUSA
        if (isPaused && !isGameOver) {
            Box(
                modifier = Modifier
                    .fillMaxSize()
                    .background(Color.Black.copy(alpha = 0.7f)),
                contentAlignment = Alignment.Center
            ) {
                Column(
                    horizontalAlignment = Alignment.CenterHorizontally,
                    verticalArrangement = Arrangement.spacedBy(16.dp)
                ) {
                    Text(
                        text = "⏸ PAUSADO",
                        fontSize = 48.sp,
                        fontWeight = FontWeight.Bold,
                        color = Color.Yellow
                    )
                    
                    Text(
                        text = "Toca ▶ para continuar",
                        fontSize = 20.sp,
                        color = Color.White
                    )
                }
            }
        }
        
        // PANTALLA DE GAME OVER
        if (isGameOver) {
            Box(
                modifier = Modifier
                    .fillMaxSize()
                    .background(Color.Black.copy(alpha = 0.85f)),
                contentAlignment = Alignment.Center
            ) {
                Column(
                    horizontalAlignment = Alignment.CenterHorizontally,
                    verticalArrangement = Arrangement.spacedBy(24.dp)
                ) {
                    // Título GAME OVER
                    Text(
                        text = "💥 GAME OVER",
                        fontSize = 52.sp,
                        fontWeight = FontWeight.Bold,
                        color = Color.Red
                    )
                    
                    // Puntuación final
                    Column(
                        horizontalAlignment = Alignment.CenterHorizontally,
                        verticalArrangement = Arrangement.spacedBy(8.dp)
                    ) {
                        Text(
                            text = "Puntuación Final",
                            fontSize = 24.sp,
                            color = Color.White
                        )
                        
                        Text(
                            text = score.toString(),
                            fontSize = 64.sp,
                            fontWeight = FontWeight.Bold,
                            color = Color(0xFF00CED1)
                        )
                    }
                    
                    // Mensaje si es nuevo récord
                    if (score == highScore && score > 0) {
                        Text(
                            text = "🏆 ¡NUEVO RÉCORD! 🏆",
                            fontSize = 28.sp,
                            fontWeight = FontWeight.Bold,
                            color = Color(0xFFFFD700)
                        )
                    }
                    
                    Spacer(modifier = Modifier.height(16.dp))
                    
                    // Botón de reinicio grande
                    Button(
                        onClick = onRestartClick,
                        colors = ButtonDefaults.buttonColors(
                            containerColor = Color(0xFF4CAF50)
                        ),
                        modifier = Modifier
                            .width(200.dp)
                            .height(56.dp)
                    ) {
                        Text(
                            text = "JUGAR DE NUEVO",
                            fontSize = 18.sp,
                            fontWeight = FontWeight.Bold
                        )
                    }
                }
            }
        }
    }
}

/**
 * InfoCard muestra una tarjeta de información.
 * Es como un marcador en un tablero deportivo.
 * 
 * @param label Etiqueta descriptiva (ej: "PUNTUACIÓN")
 * @param value Valor a mostrar (ej: "1250")
 * @param color Color del valor
 * @param modifier Modificador opcional
 */
@Composable
private fun InfoCard(
    label: String,
    value: String,
    color: Color,
    modifier: Modifier = Modifier
) {
    Column(
        modifier = modifier
            .background(
                color = Color.Black.copy(alpha = 0.7f),
                shape = RoundedCornerShape(8.dp)
            )
            .padding(12.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        // Etiqueta
        Text(
            text = label,
            fontSize = 12.sp,
            color = Color.White.copy(alpha = 0.8f),
            fontWeight = FontWeight.Medium
        )
        
        // Valor
        Text(
            text = value,
            fontSize = 28.sp,
            fontWeight = FontWeight.Bold,
            color = color
        )
    }
}

/**
 * ControlButton es un botón de control del juego.
 * Es como los botones de un control remoto.
 * 
 * @param text Texto/emoji a mostrar
 * @param onClick Acción al presionar
 * @param backgroundColor Color de fondo
 * @param enabled Si el botón está habilitado
 */
@Composable
private fun ControlButton(
    text: String,
    onClick: () -> Unit,
    backgroundColor: Color,
    enabled: Boolean = true
) {
    Button(
        onClick = onClick,
        enabled = enabled,
        colors = ButtonDefaults.buttonColors(
            containerColor = backgroundColor,
            disabledContainerColor = backgroundColor.copy(alpha = 0.5f)
        ),
        modifier = Modifier.size(56.dp),
        contentPadding = PaddingValues(0.dp)
    ) {
        Text(
            text = text,
            fontSize = 24.sp,
            fontWeight = FontWeight.Bold
        )
    }
}

```
---

## 📅 FASE 5: Pantalla Principal del Juego (Día 4)

### Paso 5.1: Crear GameScreen.kt

```kotlin
package mx.edu.utng.arg.spacedodger.ui.screens

import androidx.compose.foundation.background
import androidx.compose.foundation.gestures.detectDragGestures
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.runtime.Composable
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.input.pointer.pointerInput
import androidx.lifecycle.viewmodel.compose.viewModel
import mx.edu.utng.arg.spacedodger.ui.components.SpaceshipView
import mx.edu.utng.arg.spacedodger.ui.components.StarBackground
import mx.edu.utng.arg.spacedodger.ui.components.AsteroidView
import mx.edu.utng.arg.spacedodger.ui.components.GameHUD
import mx.edu.utng.arg.spacedodger.viewmodel.GameViewModel

/**
 * GameScreen es la pantalla principal del juego.
 * 
 * Esta es la "cocina" donde se juntan todos los ingredientes:
 * - El fondo de estrellas
 * - Los asteroides
 * - La nave del jugador
 * - El HUD con puntuación
 * 
 * También maneja la entrada del usuario (toques y arrastres).
 * 
 * Es como un director de orquesta que coordina a todos los músicos
 * para crear una sinfonía.
 */
@Composable
fun GameScreen(viewModel: GameViewModel = viewModel()) {
    // Observar el estado del juego
    // collectAsState() hace que Compose se actualice automáticamente
    // cuando el estado cambia. Es como suscribirse a un canal de noticias.
    val gameState by viewModel.gameState.collectAsState()
    
    // Box permite apilar elementos uno sobre otro
    // Es como las capas de una hamburguesa
    Box(
        modifier = Modifier
            .fillMaxSize()
            .background(Color.Black) // Fondo negro del espacio
            .pointerInput(Unit) {
                // Detectar gestos de arrastre (deslizar el dedo)
                detectDragGestures { change, _ ->
                    // change.position.x es la posición X del toque en píxeles
                    // size.width es el ancho total de la pantalla
                    // Dividirlos nos da un valor entre 0.0 y 1.0
                    val normalizedX = change.position.x / size.width
                    
                    // Mover el jugador a la nueva posición
                    viewModel.movePlayer(normalizedX)
                    
                    // Consumir el evento para que no se propague
                    change.consume()
                }
            }
    ) {
        // CAPA 1: Fondo de estrellas animado
        // Es la capa más profunda, como el cielo
        StarBackground()
        
        // CAPA 2: Asteroides
        // Dibujar cada asteroide en su posición
        gameState.asteroids.forEach { asteroid ->
            AsteroidView(asteroid = asteroid)
        }
        
        // CAPA 3: Nave del jugador
        // Siempre visible, controlada por el usuario
        SpaceshipView(
            x = gameState.playerX,
            y = gameState.playerY
        )
        
        // CAPA 4: Interfaz de usuario (HUD)
        // La capa más superficial, siempre visible
        GameHUD(
            score = gameState.score,
            level = gameState.level,
            highScore = gameState.highScore,
            isPaused = gameState.isPaused,
            isGameOver = gameState.isGameOver,
            onPauseClick = { viewModel.togglePause() },
            onRestartClick = { viewModel.restartGame() }
        )
    }
}

/**
 * NOTA EDUCATIVA: ¿Por qué Box en lugar de Column o Row?
 * 
 * Box apila elementos en el eje Z (profundidad), uno sobre otro.
 * Es perfecto para juegos donde necesitamos capas:
 * - Fondo (estrellas)
 * - Objetos del juego (asteroides, nave)
 * - UI (puntuación, botones)
 * 
 * Column apila elementos verticalmente (eje Y)
 * Row apila elementos horizontalmente (eje X)
 * 
 * Para juegos y escenas complejas, Box es la mejor opción.
 */

/**
 * NOTA EDUCATIVA: Manejo de entrada táctil
 * 
 * detectDragGestures detecta cuando el usuario arrastra el dedo.
 * Otros gestos disponibles:
 * - detectTapGestures: Para toques simples
 * - detectHorizontalDragGestures: Solo arrastre horizontal
 * - detectVerticalDragGestures: Solo arrastre vertical
 * - detectTransformGestures: Para pellizcar y rotar
 * 
 * En nuestro juego, usamos drag para mover la nave
 * de manera fluida siguiendo el dedo del jugador.
 */


```

**💡 CONCEPTOS CLAVE**:
- `collectAsState()`: Convierte Flow en State de Compose
- `by`: Delegación - accedemos directamente al valor
- `pointerInput`: Detecta gestos táctiles
- `Box`: Apila elementos en capas

**🎓 ANALOGÍA**: Box es como una hamburguesa - pan, carne, lechuga, todo apilado.

### Paso 5.2: Actualizar MainActivity.kt

**Tiempo estimado: 10 minutos**

```kotlin
package mx.edu.utng.arg.spacedodger

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.ui.Modifier
import mx.edu.utng.arg.spacedodger.ui.screens.GameScreen
import mx.edu.utng.arg.spacedodger.ui.theme.SpaceDodgerTheme

/**
 * MainActivity es el punto de entrada de nuestra aplicación.
 * 
 * Es como la puerta principal de una casa: todo empieza aquí.
 * Android llama a esta Activity cuando el usuario abre la app.
 * 
 * ComponentActivity es una Activity que tiene soporte para Jetpack Compose.
 * Es la versión moderna y mejorada de Activity.
 */
class MainActivity : ComponentActivity() {
    
    /**
     * onCreate se llama cuando la Activity es creada.
     * Es como el constructor de una clase, pero para Activities.
     * libs
     * Aquí configuramos toda la interfaz de usuario.
     * 
     * @param savedInstanceState Estado guardado de una ejecución anterior
     *                          (null si es la primera vez)
     */
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        
        // setContent define el contenido de la pantalla usando Compose
        // Es como decir "esto es lo que el usuario verá"
        setContent {
            // SpaceDodgerTheme aplica el tema de colores de nuestra app
            SpaceDodgerTheme {
                // Surface es un contenedor con color de fondo
                // Es como un lienzo sobre el que pintamos
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    // GameScreen es nuestra pantalla principal del juego
                    GameScreen()
                }
            }
        }
    }
}

/**
 * NOTA EDUCATIVA: Ciclo de vida de una Activity
 * 
 * Las Activities tienen un ciclo de vida con varios estados:
 * 
 * 1. onCreate(): Se crea la Activity (llamado una vez)
 * 2. onStart(): La Activity se vuelve visible
 * 3. onResume(): La Activity está en primer plano y el usuario puede interactuar
 * 4. onPause(): Otra Activity está tomando el primer plano
 * 5. onStop(): La Activity ya no es visible
 * 6. onDestroy(): La Activity está siendo destruida
 * 
 * Es como las etapas de un negocio:
 * - onCreate = Construir el local
 * - onStart = Abrir las puertas
 * - onResume = Empezar a atender clientes
 * - onPause = Cerrar temporalmente para almorzar
 * - onStop = Cerrar al final del día
 * - onDestroy = Cerrar el negocio permanentemente
 * 
 * En nuestro juego, solo necesitamos onCreate porque
 * el ViewModel maneja automáticamente el resto del ciclo de vida.
 */

/**
 * NOTA EDUCATIVA: ¿Qué es Jetpack Compose?
 * 
 * Jetpack Compose es el kit de herramientas moderno de Android para crear UI.
 * 
 * ANTES (XML + Java/Kotlin):
 * - Definías la UI en archivos XML separados
 * - Escribías código para encontrar y modificar vistas
 * - Muchas líneas de código para cosas simples
 * - Difícil de mantener y probar
 * 
 * AHORA (Compose + Kotlin):
 * - Todo en Kotlin, un solo lenguaje
 * - UI declarativa: describes QUÉ quieres, no CÓMO hacerlo
 * - Menos código, más claro
 * - Fácil de mantener y probar
 * - Animaciones y transiciones más simples
 * 
 * Es como comparar:
 * - Dar instrucciones paso a paso para llegar a un lugar
 * vs
 * - Simplemente decir la dirección y dejar que el GPS lo maneje
 */


```

**💡 CONCEPTO**: `setContent` es el puente entre el mundo Android tradicional y Compose.

---


## 📅 FASE 7: HUD e Interfaz de Usuario (Día 6)

### Paso 7.1: Crear GameHUD.kt

El HUD muestra:
1. Puntuación actual
2. Nivel
3. Récord
4. Botones de control
5. Pantalla de pausa
6. Pantalla de Game Over

**💡 CONCEPTO**: El HUD es una capa transparente sobre el juego.

### Paso 7.2: Integrar HUD en GameScreen

Agrega al final del Box en `GameScreen.kt`:

```kotlin
GameHUD(
    score = gameState.score,
    level = gameState.level,
    highScore = gameState.highScore,
    isPaused = gameState.isPaused,
    isGameOver = gameState.isGameOver,
    onPauseClick = { viewModel.togglePause() },
    onRestartClick = { viewModel.restartGame() }
)
```

---

**Checklist**:
- ✅ Usar `remember` para valores que no cambian

- ✅ Usar `derivedStateOf` para cálculos derivados

- ✅ Limitar recomposiciones innecesarias

- ✅ Usar `key` en listas de asteroides

## Pulir Animaciones

**Checklist**:
- ✅ Transiciones suaves

- ✅ Timing consistente (60 FPS)

- ✅ No hay stuttering (tartamudeo)

**Checklist**:
- ✅ Probar en diferentes tamaños de pantalla

- ✅ Verificar rendimiento

- ✅ Probar controles táctiles

- ✅ Verificar batería

---

## 🎯 Checklist Final

Antes de considerar el proyecto completo, verifica:

### Funcionalidad
- [ ] La nave se mueve correctamente

- [ ] Los asteroides caen

- [ ] Las colisiones se detectan

- [ ] La puntuación aumenta

- [ ] El nivel sube cada 500 puntos

- [ ] Pausa funciona

- [ ] Reinicio funciona

- [ ] Game Over aparece correctamente

### UI/UX
- [ ] Interfaz clara y legible

- [ ] Colores consistentes

- [ ] Animaciones fluidas

- [ ] Botones responsivos

- [ ] Texto legible en todas las pantallas

### Código
- [ ] Código comentado

- [ ] Sin warnings

- [ ] Arquitectura MVVM clara

- [ ] Tests pasan

- [ ] Sin memory leaks

### Performance
- [ ] 60 FPS constantes

- [ ] Sin lag al tocar

- [ ] Consumo de batería razonable

- [ ] Tamaño de APK < 20MB

---

## 🏆 Extensiones Opcionales

Una vez completado el juego base, intenta:

### Nivel 1: Mejoras Visuales
1. Agrega partículas de explosión

2. Trail (estela) detrás de la nave

3. Mejor fondo estrellado con nebulosas

4. Animación de entrada de asteroides

### Nivel 2: Gameplay

5. Sistema de vidas (3 vidas)
6. Power-ups (escudo, ralentización)
7. Diferentes tipos de asteroides
8. Combo system (puntos extra por esquivas seguidas)

### Nivel 3: Features Avanzadas
9. Música y efectos de sonido
10. Vibración en colisiones
11. Modo difícil / fácil
12. Tutorial interactivo
13. Logros desbloqueables
14. Tabla de clasificación local

### Nivel 4: Profesional
15. Persistencia con DataStore
16. Anuncios (AdMob)
17. Análitics (Firebase)
18. Tabla de clasificación online
19. Multiplayer local
20. Publicar en Google Play

---

## 💭 Reflexión Final

Has construido un juego arcade completo con:
- ✅ +1000 líneas de código Kotlin

- ✅ Arquitectura profesional MVVM

- ✅ UI moderna con Jetpack Compose

- ✅ Animaciones fluidas

**Esto es equivalente a**:
- Un proyecto junior en una empresa de software
- Un portfolio piece impresionante
- Una base sólida para aprender más

---

## 📚 Siguientes Pasos

1. **Mejora el juego**: Implementa las extensiones opcionales

2. **Estudia más**: Aprende sobre Room, Retrofit, Dagger/Hilt

3. **Comparte**: Sube tu código a GitHub

4. **Publica**: Lanza tu juego en Google Play

5. **Repite**: Crea otro juego más complejo

---

## 🎓 Preguntas de Autoevaluación

Responde estas preguntas para verificar tu aprendizaje:

1. ¿Cuál es la diferencia entre `val` y `var`?

2. ¿Por qué usamos `data class` para GameState?

3. ¿Qué es un `StateFlow` y por qué lo usamos?

4. ¿Cuál es la ventaja de MVVM sobre tener todo en una clase?

5. ¿Por qué usamos posiciones relativas (0.0-1.0)?

6. ¿Cómo funciona la detección de colisiones?

7. ¿Qué es el Game Loop y por qué corre a 60 FPS?

8. ¿Qué hace `remember` en Compose?

9. ¿Cuál es la diferencia entre `Box`, `Column` y `Row`?

10. ¿Por qué son importantes los tests?

**Si puedes responder 8/10 correctamente, ¡has dominado el material!**

---

¡Felicidades por completar esta guía! 🎉🚀

Ahora tienes las herramientas y conocimientos para crear aplicaciones Android profesionales.

**¿Qué harás a continuación?**
