# 📘 Guía Paso a Paso: Construyendo Space Dodger

Esta guía te llevará paso a paso por la construcción completa del juego, explicando cada decisión y cada línea de código importante.

## 🎯 Objetivo de Esta Guía

Al final de esta guía, habrás construido un juego arcade completo y entenderás:
- Cómo estructurar un proyecto Android profesional
- Cómo funciona Jetpack Compose
- Cómo implementar la arquitectura MVVM
- Cómo crear animaciones y gráficos personalizados

---

## 📅 FASE 1: Configuración Inicial (Día 1)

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

1. **Abre `app/build.gradle.kts`**

2. **Agrega las dependencias de Compose**:

```kotlin
dependencies {
    // Core Android
    implementation("androidx.core:core-ktx:1.12.0")
    implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.6.2")
    implementation("androidx.activity:activity-compose:1.8.0")

    // Compose
    implementation(platform("androidx.compose:compose-bom:2023.10.01"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.material3:material3")
    
    // ViewModel
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.6.2")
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

## 📅 FASE 2: Modelos de Datos (Día 1)

### Paso 2.1: Crear la Estructura de Carpetas

**Tiempo estimado: 5 minutos**

1. **Click derecho en `com.tuempresa.spacedodger`**
2. **New > Package**
3. **Crea estos packages**:
   - `data`
   - `ui`
   - `viewmodel`

**💡 CONCEPTO**: Organizamos el código por responsabilidades, no por tipo de archivo. Esto es arquitectura modular.

### Paso 2.2: Crear GameState.kt

**Tiempo estimado: 15 minutos**

1. **Click derecho en `data`** > New > Kotlin Class/File
2. **Nombre**: `GameState`
3. **Escribe**:

```kotlin
package com.tuempresa.spacedodger.data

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

data class Asteroid(
    val id: Int,
    val x: Float,
    val y: Float,
    val speed: Float,
    val size: Float = 1.0f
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
package com.tuempresa.spacedodger.viewmodel

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.tuempresa.spacedodger.data.GameState
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow

class GameViewModel : ViewModel() {
    private val _gameState = MutableStateFlow(GameState())
    val gameState: StateFlow<GameState> = _gameState.asStateFlow()
}
```

**💡 CONCEPTOS CLAVE**:
- `ViewModel`: Sobrevive a rotaciones de pantalla
- `StateFlow`: Flujo de datos observable
- `private val _gameState`: Solo nosotros podemos modificarlo
- `val gameState`: Otros solo pueden observarlo

**🎓 ANALOGÍA**: Es como tener una caja fuerte (private) con una ventana (public) para ver el contenido pero no tocarlo.

### Paso 3.2: Implementar el Game Loop

**Tiempo estimado: 30 minutos**

Agrega al `GameViewModel`:

```kotlin
private var gameJob: Job? = null

init {
    startGame()
}

fun startGame() {
    gameJob = viewModelScope.launch {
        while (true) {
            delay(16L) // 60 FPS
            
            if (!_gameState.value.isPaused && !_gameState.value.isGameOver) {
                updateGame()
            }
        }
    }
}

private fun updateGame() {
    _gameState.update { currentState ->
        // Aquí irá la lógica del juego
        currentState
    }
}
```

**💡 CONCEPTOS CLAVE**:
- `viewModelScope`: Coroutine que se cancela automáticamente
- `delay(16L)`: Espera 16ms = ~60 FPS (1000ms / 60)
- `while(true)`: Loop infinito (se cancela con el ViewModel)

**🎓 EJERCICIO**: Calcula los FPS si cambias delay a 33ms
**Respuesta**: 1000ms / 33ms ≈ 30 FPS

### Paso 3.3: Implementar Movimiento del Jugador

Agrega estas funciones:

```kotlin
fun movePlayer(x: Float) {
    val clampedX = x.coerceIn(0f, 1f)
    _gameState.update { it.copy(playerX = clampedX) }
}
```

**💡 CONCEPTO**: `coerceIn()` limita un valor a un rango. Es como poner rieles a un tren.

---

## 📅 FASE 4: Componentes Visuales Básicos (Día 3)

### Paso 4.1: Crear el Tema

**Tiempo estimado: 20 minutos**

1. **Crea el package `ui.theme`**

2. **Crea `Color.kt`**:

```kotlin
package com.tuempresa.spacedodger.ui.theme

import androidx.compose.ui.graphics.Color

val SpaceBlack = Color(0xFF000000)
val SpaceCyan = Color(0xFF00CED1)
val StarWhite = Color(0xFFFFFFFF)
```

3. **Crea `Theme.kt`** con el código del archivo original

**💡 CONCEPTO**: Un tema consistente hace que tu app se vea profesional.

### Paso 4.2: Crear StarBackground.kt

**Tiempo estimado: 40 minutos**

1. **Click derecho en `ui`** > New > Kotlin Class/File
2. **Nombre**: `StarBackground`
3. **Copia el código completo del archivo original**

**💡 CONCEPTOS CLAVE**:
- `Canvas`: Lienzo para dibujar
- `rememberInfiniteTransition`: Animación que nunca termina
- `animateFloat`: Anima un valor float suavemente

**🎓 EJERCICIO**: Cambia la duración de la animación de 20000ms a 10000ms. ¿Qué pasa?
**Respuesta**: Las estrellas se mueven más rápido.

### Paso 4.3: Crear SpaceshipView.kt

**Tiempo estimado: 45 minutos**

Este es el componente más complejo visualmente. Dibujamos:
1. Cuerpo (triángulo)
2. Cabina (círculo)
3. Alas (triángulos pequeños)
4. Motores (rectángulos naranjas)

**💡 CONCEPTO**: `Path` es como dibujar uniendo puntos con líneas.

```kotlin
val path = Path().apply {
    moveTo(x1, y1)  // Mover el lápiz
    lineTo(x2, y2)  // Dibujar línea
    close()         // Cerrar figura
}
```

**🎓 EJERCICIO**: Cambia los colores de la nave a tu gusto.

---

## 📅 FASE 5: Pantalla Principal del Juego (Día 4)

### Paso 5.1: Crear GameScreen.kt

**Tiempo estimado: 30 minutos**

```kotlin
@Composable
fun GameScreen(viewModel: GameViewModel = viewModel()) {
    val gameState by viewModel.gameState.collectAsState()
    
    Box(
        modifier = Modifier
            .fillMaxSize()
            .background(Color.Black)
            .pointerInput(Unit) {
                detectDragGestures { change, _ ->
                    val normalizedX = change.position.x / size.width
                    viewModel.movePlayer(normalizedX)
                }
            }
    ) {
        StarBackground()
        SpaceshipView(x = gameState.playerX, y = gameState.playerY)
    }
}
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
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            SpaceDodgerTheme {
                Surface {
                    GameScreen()
                }
            }
        }
    }
}
```

**💡 CONCEPTO**: `setContent` es el puente entre el mundo Android tradicional y Compose.

---

## 📅 FASE 6: Asteroides y Colisiones (Día 5)

### Paso 6.1: Crear AsteroidView.kt

**Tiempo estimado: 40 minutos**

Dibujamos asteroides con:
1. Círculo base gris
2. Cráteres más oscuros
3. Puntos de detalle
4. Variación usando el ID como semilla

**💡 CONCEPTO**: Usar el ID como semilla hace que cada asteroide sea único pero consistente.

### Paso 6.2: Implementar Generación de Asteroides

En `GameViewModel.kt`:

```kotlin
private var asteroidIdCounter = 0

private fun createNewAsteroid(level: Int): Asteroid {
    return Asteroid(
        id = asteroidIdCounter++,
        x = Random.nextFloat(),
        y = -0.1f,
        speed = (Random.nextFloat() * 0.005f + 0.008f) * (1f + level * 0.15f),
        size = Random.nextFloat() * 0.5f + 0.75f
    )
}
```

**💡 CONCEPTO**: `asteroidIdCounter++` incrementa DESPUÉS de usar el valor. Es atómico.

### Paso 6.3: Implementar Detección de Colisiones

```kotlin
private fun checkCollision(
    playerX: Float,
    playerY: Float,
    asteroids: List<Asteroid>
): Boolean {
    return asteroids.any { asteroid ->
        val dx = playerX - asteroid.x
        val dy = playerY - asteroid.y
        val distance = sqrt(dx * dx + dy * dy)
        distance < (0.04f + 0.05f * asteroid.size)
    }
}
```

**💡 CONCEPTO**: Usamos el teorema de Pitágoras: `distancia = √(dx² + dy²)`

**🎓 EJERCICIO**: Si dx=3 y dy=4, ¿cuál es la distancia?
**Respuesta**: √(9 + 16) = √25 = 5

---

## 📅 FASE 7: HUD e Interfaz de Usuario (Día 6)

### Paso 7.1: Crear GameHUD.kt

**Tiempo estimado: 60 minutos**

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

## 📅 FASE 8: Testing (Día 7)

### Paso 8.1: Crear Tests Unitarios

**Tiempo estimado: 45 minutos**

1. **Crea `GameViewModelTest.kt`** en `app/src/test/.../`

2. **Escribe tests para**:
   - Estado inicial
   - Movimiento del jugador
   - Límites del movimiento
   - Toggle de pausa
   - Reinicio de juego

**💡 CONCEPTO**: Los tests son tu red de seguridad al hacer cambios.

---

## 📅 FASE 9: Refinamiento y Optimización (Día 8)

### Paso 9.1: Optimizar Rendimiento

**Checklist**:
- ✅ Usar `remember` para valores que no cambian
- ✅ Usar `derivedStateOf` para cálculos derivados
- ✅ Limitar recomposiciones innecesarias
- ✅ Usar `key` en listas de asteroides

### Paso 9.2: Pulir Animaciones

**Checklist**:
- ✅ Transiciones suaves
- ✅ Timing consistente (60 FPS)
- ✅ No hay stuttering (tartamudeo)

### Paso 9.3: Testing en Dispositivos Reales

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
- ✅ Tests automatizados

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
