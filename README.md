# AM
# Aplicaciones Móviles basadas en Kotlin

## Árbol del contenido del curso

Aplicaciones Móviles · Kotlin, XML y Android Studio · 

- **[S2]:** sesión en la que se ve el tema. El curso tiene 28.
- **Asterisco (*):** ya se usó en una práctica anterior.
- **//:** aclaración.

```text
Aplicaciones Móviles 27-2
│
├── PARTE I: Introducción
│   ├── Conocer la Universidad y el curso [S1]
│   │   ├── Misión, visión y valores de la Universidad
│   │   ├── Encuadre: objetivo, temario y reglas
│   │   ├── Evaluación: bimestral 40%, final 50%, prácticas 10%
│   │   └── Fechas de examen y entregas
│   ├── Tecnología móvil [S2]
│   │   ├── Dispositivos móviles
│   │   ├── Sistemas operativos móviles
│   │   └── Terminología: SDK, API y Gradle
│   ├── Herramientas de desarrollo [S1 a S3]
│   │   ├── Instalación de Android Studio
│   │   ├── Instalación del emulador
│   │   ├── Desarrollo nativo e híbrido
│   │   └── Kotlin como lenguaje base y su relación con Java
│   └── Fundamentos de una app
│       ├── Componentes generales de una aplicación
│       ├── ¿Qué es una Activity?
│       └── ¿Cómo se conectan XML y Kotlin?
│
├── PARTE II: Crear un proyecto en Android Studio
│   ├── Preliminares
│   │   ├── Conocer la interfaz de Android Studio
│   │   ├── Uso de dispositivos virtuales y físicos
│   │   └── Uso de Gradle y sus dependencias
│   ├── Creación de un proyecto con XML y Kotlin
│   │   ├── Tipo de actividad: Empty Views Activity
│   │   ├── Nombre del proyecto, lenguaje Kotlin y SDK mínimo (API 24)
│   │   └── Árbol del proyecto
│   │       ├── manifests
│   │       │   └── AndroidManifest.xml
│   │       ├── kotlin+java
│   │       │   ├── paquete principal
│   │       │   │   └── MainActivity.kt
│   │       │   ├── paquete (androidTest)
│   │       │   └── paquete (test)
│   │       ├── res
│   │       │   ├── drawable
│   │       │   ├── layout
│   │       │   │   └── activity_main.xml
│   │       │   ├── mipmap
│   │       │   ├── values
│   │       │   │   ├── colors.xml
│   │       │   │   ├── strings.xml
│   │       │   │   └── themes.xml
│   │       │   └── xml
│   │       └── Gradle Scripts
│   │           ├── build.gradle.kts (Project)
│   │           └── build.gradle.kts (Module :app)
│   └── Carga, prueba y depuración
│       ├── Error de compilación: panel Build
│       ├── Error de ejecución: Logcat
│       └── Error lógico: datos de prueba
│
├── PARTE III: XML e interfaz gráfica
│   ├── Layouts
│   │   ├── LinearLayout
│   │   └── ConstraintLayout
│   ├── Controles básicos [S2 a S4]
│   │   ├── TextView
│   │   ├── EditText
│   │   └── Button
│   ├── Controles de selección [S5 a S8, S24]
│   │   ├── CheckBox
│   │   ├── Spinner
│   │   └── Switch
│   ├── Listas [S17]
│   │   ├── RecyclerView
│   │   └── Layout de cada fila
│   ├── Imagen y multimedia [S19 y S25]
│   │   ├── ImageView
│   │   └── SeekBar
│   ├── Progreso [S23]
│   │   └── ProgressBar
│   └── Conexión de la pantalla con Kotlin
│       ├── findViewById() [S2]
│       └── View Binding [S3 en adelante]
│
├── PARTE IV: Kotlin
│   ├── Bases [S2 a S4]
│   │   ├── Variables: val y var
│   │   ├── Tipos de datos
│   │   │   ├── Enteros: Byte, Short, Int, Long
│   │   │   ├── Decimales: Float, Double
│   │   │   ├── Texto: Char, String
│   │   │   └── Lógicos: Boolean
│   │   ├── Datos que faltan: null, Double? e Int?
│   │   ├── Decisiones: if y when
│   │   ├── Operadores aritméticos
│   │   └── Funciones: parámetros y retorno
│   ├── Colecciones y ciclos [S5 a S8]
│   │   ├── Operadores lógicos: &&, || y !
│   │   ├── Listas
│   │   ├── Ciclo for y acumuladores
│   │   ├── Mapas: clave y valor
│   │   └── Formato de texto
│   ├── Clases y objetos [S14 a S18]
│   │   ├── Clases, propiedades y métodos
│   │   ├── data class
│   │   ├── Listas de objetos
│   │   ├── Herencia: SQLiteOpenHelper y Adapter
│   │   └── Lambdas
│   ├── Corrutinas y errores [S23]
│   │   ├── Hilo principal y segundo plano
│   │   └── try / catch
│   └── De Java a Kotlin [S25]
│       ├── Leer y depurar código Java
│       └── Convertir una clase a Kotlin
│
├── PARTE V: Componentes y servicios de Android
│   ├── Navegación [S9 y S10]
│   │   ├── Activity
│   │   ├── Intent
│   │   └── Bundle
│   ├── Ciclo de vida [S11]
│   │   ├── onCreate()
│   │   ├── onPause()
│   │   └── onResume()
│   ├── Persistencia de datos
│   │   ├── SharedPreferences [S11]
│   │   ├── SQLite: INSERT, SELECT, UPDATE y DELETE [S16 a S18]
│   │   └── Archivos: almacenamiento interno y externo [S20]
│   ├── Permisos en tiempo de ejecución [S19]
│   ├── Localización geográfica [S21]
│   │   ├── Computación ubicua: sensores y contexto
│   │   └── Aplicaciones de geolocalización y mapas
│   ├── Servicios web [S22 y S23]
│   │   ├── REST: GET y POST
│   │   └── JSON y su conversión a objetos
│   ├── Internet de las Cosas [S24]
│   │   ├── Concepto, accesibilidad universal y control de objetos
│   │   ├── Protocolos ligeros (MQTT) y límites de energía
│   │   └── Áreas de aplicación
│   ├── Audio y video: MediaPlayer [S25]
│   └── Tendencias de desarrollo móvil [S25]
│       ├── Tecnologías emergentes, dispositivos y entornos
│       └── Alternativas multiplataforma
│
├── PARTE VI: Prácticas
│   ├── Práctica #1 Caja rápida [S2 y S3]
│   │   ├── Kotlin
│   │   │   ├── Clases
│   │   │   │   ├── EditText
│   │   │   │   ├── Button
│   │   │   │   ├── TextView
│   │   │   │   ├── Toast
│   │   │   │   └── ActivityMainBinding // View Binding, desde S3
│   │   │   └── Métodos y funciones
│   │   │       ├── findViewById() // Solo en S2
│   │   │       ├── setOnClickListener()
│   │   │       ├── toDoubleOrNull() // Texto a decimal, o null
│   │   │       ├── toIntOrNull() // Texto a entero, o null
│   │   │       ├── calcularTotal() // Función propia
│   │   │       ├── String.format()
│   │   │       └── Toast.makeText()
│   │   ├── XML
│   │   │   ├── LinearLayout
│   │   │   ├── EditText
│   │   │   ├── Button
│   │   │   └── TextView
│   │   ├── build.gradle.kts (Module :app)
│   │   │   └── buildFeatures { viewBinding = true } // Desde S3
│   │   └── Problema nuevo 1: cobro con envío
│   ├── Práctica #2 Calculadora [S4]
│   │   ├── Kotlin
│   │   │   ├── Clases
│   │   │   │   ├── EditText*
│   │   │   │   ├── Button*
│   │   │   │   └── TextView*
│   │   │   └── Métodos y funciones
│   │   │       ├── when // Elegir la operación
│   │   │       ├── toDoubleOrNull()*
│   │   │       └── setOnClickListener()*
│   │   ├── XML
│   │   │   ├── LinearLayout*
│   │   │   ├── EditText*
│   │   │   ├── Button*
│   │   │   └── TextView*
│   │   └── Problema nuevo 2: agregar una operación
│   ├── Práctica #3 Lista de compras [S5 y S6]
│   │   ├── Kotlin
│   │   │   ├── Clases
│   │   │   │   ├── CheckBox
│   │   │   │   ├── EditText*
│   │   │   │   └── List
│   │   │   └── Métodos y funciones
│   │   │       ├── isChecked // Saber si está marcado
│   │   │       ├── listOf()
│   │   │       ├── for // Recorrer y acumular el total
│   │   │       ├── toIntOrNull()*
│   │   │       └── setOnClickListener()*
│   │   ├── XML
│   │   │   ├── LinearLayout*
│   │   │   ├── CheckBox
│   │   │   ├── EditText*
│   │   │   ├── Button*
│   │   │   └── TextView*
│   │   └── Problema nuevo 3: calcular un nuevo dato de la lista
│   ├── Práctica #4 Cotizador [S7 y S8]
│   │   ├── Kotlin
│   │   │   ├── Clases
│   │   │   │   ├── Spinner
│   │   │   │   ├── ArrayAdapter
│   │   │   │   └── Map
│   │   │   └── Métodos y funciones
│   │   │       ├── onItemSelectedListener
│   │   │       │   └── onItemSelected()
│   │   │       ├── mapOf() // Producto y precio
│   │   │       ├── String.format()*
│   │   │       └── setOnClickListener()*
│   │   ├── XML
│   │   │   ├── ConstraintLayout
│   │   │   ├── Spinner
│   │   │   ├── EditText*
│   │   │   ├── Button*
│   │   │   └── TextView*
│   │   ├── values
│   │   │   └── strings.xml
│   │   └── Problema nuevo 4: nuevo criterio de precio
│   ├── Práctica #5 Cajero automático [S9 a S11]
│   │   ├── Kotlin
│   │   │   ├── Clases
│   │   │   │   ├── Intent
│   │   │   │   ├── Bundle
│   │   │   │   └── SharedPreferences
│   │   │   └── Métodos y funciones
│   │   │       ├── startActivity() // Abrir otra pantalla
│   │   │       ├── intent.putExtra() // Enviar datos a otra pantalla
│   │   │       ├── bundle.getString() // Recibir texto
│   │   │       ├── bundle.getDouble() // Recibir el saldo
│   │   │       ├── getSharedPreferences()
│   │   │       ├── edit() // Guardar usuario y saldo
│   │   │       ├── onCreate()
│   │   │       ├── onPause()
│   │   │       └── onResume()
│   │   ├── XML
│   │   │   ├── ConstraintLayout*
│   │   │   ├── EditText*
│   │   │   ├── Button*
│   │   │   └── TextView*
│   │   ├── AndroidManifest.xml
│   │   │   └── <activity> // Una por cada pantalla
│   │   └── Problema nuevo 5: agregar una operación al cajero
│   ├── Repaso integrador y examen bimestral [S12 y S13]
│   │   └── Problema nuevo 6: caso integrador
│   ├── Práctica #6 Registro de estudiantes [S14 y S15]
│   │   ├── Kotlin
│   │   │   ├── Clases
│   │   │   │   ├── class Estudiante // S14
│   │   │   │   ├── data class Estudiante // S15
│   │   │   │   └── MutableList
│   │   │   └── Métodos y funciones
│   │   │       ├── mutableListOf()
│   │   │       ├── add() // Alta
│   │   │       ├── find() // Búsqueda
│   │   │       └── for*
│   │   └── XML
│   │       ├── ConstraintLayout*
│   │       ├── EditText*
│   │       ├── Button*
│   │       └── TextView*
│   ├── Práctica #7 Alumnos con SQLite [S16 a S18]
│   │   ├── Kotlin
│   │   │   ├── Clases
│   │   │   │   ├── SQLiteOpenHelper
│   │   │   │   ├── SQLiteDatabase
│   │   │   │   ├── ContentValues
│   │   │   │   ├── Cursor
│   │   │   │   ├── RecyclerView.Adapter
│   │   │   │   ├── RecyclerView.ViewHolder
│   │   │   │   └── AlertDialog // Confirmar antes de eliminar
│   │   │   └── Métodos y funciones
│   │   │       ├── onCreate() // De SQLiteOpenHelper: crear la tabla
│   │   │       ├── onUpgrade()
│   │   │       ├── insert()
│   │   │       ├── rawQuery() // SELECT
│   │   │       ├── update()
│   │   │       ├── delete()
│   │   │       ├── onCreateViewHolder()
│   │   │       ├── onBindViewHolder()
│   │   │       └── getItemCount()
│   │   ├── XML
│   │   │   ├── ConstraintLayout*
│   │   │   ├── RecyclerView
│   │   │   ├── EditText*
│   │   │   ├── Button*
│   │   │   └── TextView*
│   │   ├── Problema nuevo 7: otro dato y otra consulta
│   │   └── Problema nuevo 8: las cuatro operaciones en otro caso
│   ├── Práctica #8 Agregar contacto [S19 a S21]
│   │   ├── AndroidManifest.xml
│   │   │   ├── android.permission.CAMERA
│   │   │   ├── android.permission.ACCESS_FINE_LOCATION
│   │   │   └── android.permission.ACCESS_COARSE_LOCATION
│   │   ├── build.gradle.kts (Module :app)
│   │   │   └── play-services-location
│   │   ├── Kotlin
│   │   │   ├── Clases
│   │   │   │   ├── Bitmap
│   │   │   │   ├── File
│   │   │   │   ├── FusedLocationProviderClient
│   │   │   │   ├── Location
│   │   │   │   └── Intent* // Abrir el mapa
│   │   │   └── Métodos y funciones
│   │   │       ├── ContextCompat.checkSelfPermission()
│   │   │       ├── registerForActivityResult() // Permiso y foto
│   │   │       ├── openFileOutput() // Guardar
│   │   │       ├── openFileInput() // Leer
│   │   │       ├── getCurrentLocation()
│   │   │       │   ├── addOnSuccessListener()
│   │   │       │   └── addOnFailureListener()
│   │   │       └── startActivity()*
│   │   ├── XML
│   │   │   ├── ConstraintLayout*
│   │   │   ├── ImageView
│   │   │   ├── EditText*
│   │   │   ├── Button*
│   │   │   └── TextView*
│   │   └── Problema nuevo 9: guardar y leer otro archivo
│   ├── Práctica #9 Consulta web [S22 y S23]
│   │   ├── AndroidManifest.xml
│   │   │   └── android.permission.INTERNET
│   │   ├── Kotlin
│   │   │   ├── Clases
│   │   │   │   ├── URL
│   │   │   │   ├── HttpURLConnection
│   │   │   │   ├── JSONObject
│   │   │   │   ├── JSONArray
│   │   │   │   └── data class* // Datos de la respuesta
│   │   │   └── Métodos y funciones
│   │   │       ├── getString()
│   │   │       ├── optString() // Campos que faltan
│   │   │       ├── lifecycleScope.launch
│   │   │       ├── withContext(Dispatchers.IO)
│   │   │       └── try / catch // Sin internet o respuesta lenta
│   │   ├── XML
│   │   │   ├── ConstraintLayout*
│   │   │   ├── ProgressBar
│   │   │   ├── Button*
│   │   │   └── TextView*
│   │   └── Problema nuevo 10: otro servicio web público
│   ├── Práctica #10 Internet de las Cosas, control simulado [S24]
│   │   ├── Kotlin
│   │   │   ├── Clases
│   │   │   │   ├── Switch
│   │   │   │   └── TextView*
│   │   │   └── Métodos y funciones
│   │   │       ├── setOnCheckedChangeListener()
│   │   │       ├── when* // Encendido, apagado o sin conexión
│   │   │       └── lifecycleScope.launch*
│   │   ├── XML
│   │   │   ├── ConstraintLayout*
│   │   │   ├── Switch
│   │   │   └── TextView*
│   │   └── Problema nuevo 11: controlar otro objeto
│   └── Práctica #11 Music Player, proyecto final [S25 y S28]
│       ├── Java a Kotlin
│       │   └── AudioModel.java
│       │       └── data class AudioModel // Clase convertida
│       ├── Kotlin
│       │   ├── Clases
│       │   │   ├── MediaPlayer
│       │   │   ├── SeekBar
│       │   │   └── RecyclerView.Adapter*
│       │   └── Métodos y funciones
│       │       ├── MediaPlayer.create()
│       │       ├── start()
│       │       ├── pause()
│       │       └── release() // Liberar al cerrar
│       └── XML
│           ├── ConstraintLayout*
│           ├── RecyclerView*
│           ├── SeekBar
│           ├── ImageView*
│           └── TextView*
│
└── PARTE VII: Evaluación
    ├── Exámenes semanales: 11 [S2, S4, S6, S8, S10, S12, S16, S18, S20, S22 y S24]
    │   ├── Opción múltiple
    │   └── Seguimiento a mano
    ├── Examen bimestral [S13, 2 de marzo]
    ├── Examen final [S26, 23 de abril]
    ├── Revisión del examen final [S27, 27 de abril]
    └── Presentación del proyecto final [S28, 30 de abril]
```

*Material creado con Claude con supervisión y revisión del docente.*
