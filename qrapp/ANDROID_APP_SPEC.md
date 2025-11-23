# Frecuenzy QR Scanner - Android App Complete Specification

**Project:** Control de Acceso con Validación QR para Eventos  
**Client:** Frecuenzy Venue  
**Version:** 1.0  
**Date:** 2025-11-23  

---

## 📋 Executive Summary

Aplicación Android nativa para validación de acceso a eventos mediante escaneo de códigos QR. Operación 100% offline tras importación inicial de base de datos. Cumplimiento GDPR, detección de duplicados en tiempo real, y gestión completa de logs de auditoría.

**Tecnologías:** Kotlin, Jetpack Compose, Room Database, ZXing Scanner, SQLCipher

---

## 🎯 Core Requirements

### Functional Requirements
1. ✅ Escaneo de códigos QR con cámara del dispositivo
2. ✅ Validación instantánea contra base de datos local
3. ✅ Detección de tickets duplicados (ya escaneados)
4. ✅ Visualización completa de datos del participante
5. ✅ Registro de logs con timestamp de cada escaneo
6. ✅ Importación inicial de base de datos (JSON)
7. ✅ Exportación de logs de auditoría (CSV)
8. ✅ Borrado seguro de datos post-evento

### Non-Functional Requirements
1. ⚡ Performance: Validación <100ms
2. 🔒 Security: Encriptación SQLCipher para datos personales
3. 📱 Offline-first: Operación sin conexión a internet
4. 🎨 UX: Interfaz simple para porteros sin capacitación
5. 🛡️ Privacy: Cumplimiento GDPR, sin PII en QR codes

---

## 🗄️ Local Database Architecture (Room)

### Entity: Participante

```kotlin
@Entity(tableName = "participantes")
data class Participante(
    @PrimaryKey
    @ColumnInfo(name = "id")
    val id: String,
    
    @ColumnInfo(name = "pedido_id")
    val pedidoId: String,
    
    @ColumnInfo(name = "email")
    val email: String,
    
    @ColumnInfo(name = "telefono")
    val telefono: String?,
    
    @ColumnInfo(name = "tipo_entrada")
    val tipoEntrada: String,
    
    @ColumnInfo(name = "created_at")
    val createdAt: String
)
```

### Entity: Ticket

```kotlin
@Entity(
    tableName = "tickets",
    foreignKeys = [
        ForeignKey(
            entity = Participante::class,
            parentColumns = ["id"],
            childColumns = ["participante_id"],
            onDelete = ForeignKey.CASCADE
        )
    ],
    indices = [Index(value = ["ticket_code"], unique = true)]
)
data class Ticket(
    @PrimaryKey
    @ColumnInfo(name = "id")
    val id: String,
    
    @ColumnInfo(name = "participante_id")
    val participanteId: String,
    
    @ColumnInfo(name = "pedido_id")
    val pedidoId: String,
    
    @ColumnInfo(name = "ticket_code")
    val ticketCode: String,
    
    @ColumnInfo(name = "qr_url")
    val qrUrl: String,
    
    @ColumnInfo(name = "sent_email")
    val sentEmail: Boolean,
    
    @ColumnInfo(name = "sent_sms")
    val sentSms: Boolean,
    
    @ColumnInfo(name = "created_at")
    val createdAt: String,
    
    // Campos adicionales para validación
    @ColumnInfo(name = "estado")
    val estado: String = "pendiente", // pendiente, validado, rechazado
    
    @ColumnInfo(name = "n_lecturas")
    val nLecturas: Int = 0,
    
    @ColumnInfo(name = "asistencia_marcada")
    val asistenciaMarcada: Boolean = false
)
```

### Entity: ScanLog

```kotlin
@Entity(tableName = "scan_logs")
data class ScanLog(
    @PrimaryKey(autoGenerate = true)
    @ColumnInfo(name = "id")
    val id: Long = 0,
    
    @ColumnInfo(name = "ticket_code")
    val ticketCode: String,
    
    @ColumnInfo(name = "timestamp")
    val timestamp: Long,
    
    @ColumnInfo(name = "resultado")
    val resultado: String, // valido, duplicado, no_encontrado
    
    @ColumnInfo(name = "operador")
    val operador: String? = null
)
```

### Relationship Data Class

```kotlin
data class TicketConParticipante(
    @Embedded val ticket: Ticket,
    @Relation(
        parentColumn = "participante_id",
        entityColumn = "id"
    )
    val participante: Participante
)
```

---

## 🔄 Data Access Layer (DAOs)

### TicketDao

```kotlin
@Dao
interface TicketDao {
    
    @Query("SELECT * FROM tickets WHERE ticket_code = :ticketCode LIMIT 1")
    suspend fun getTicketByCode(ticketCode: String): Ticket?
    
    @Transaction
    @Query("SELECT * FROM tickets WHERE ticket_code = :ticketCode LIMIT 1")
    suspend fun getTicketConParticipanteByCode(ticketCode: String): TicketConParticipante?
    
    @Update
    suspend fun updateTicket(ticket: Ticket)
    
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertTickets(tickets: List<Ticket>)
    
    @Query("DELETE FROM tickets")
    suspend fun deleteAllTickets()
    
    @Query("SELECT COUNT(*) FROM tickets")
    suspend fun countTickets(): Int
    
    @Query("SELECT COUNT(*) FROM tickets WHERE estado = 'validado'")
    suspend fun countValidados(): Int
}
```

### ParticipanteDao

```kotlin
@Dao
interface ParticipanteDao {
    
    @Query("SELECT * FROM participantes WHERE id = :id LIMIT 1")
    suspend fun getParticipanteById(id: String): Participante?
    
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertParticipantes(participantes: List<Participante>)
    
    @Query("DELETE FROM participantes")
    suspend fun deleteAllParticipantes()
}
```

### ScanLogDao

```kotlin
@Dao
interface ScanLogDao {
    
    @Insert
    suspend fun insertLog(log: ScanLog): Long
    
    @Query("SELECT * FROM scan_logs ORDER BY timestamp DESC")
    suspend fun getAllLogs(): List<ScanLog>
    
    @Query("SELECT * FROM scan_logs WHERE ticket_code = :ticketCode ORDER BY timestamp DESC")
    suspend fun getLogsByTicketCode(ticketCode: String): List<ScanLog>
    
    @Query("DELETE FROM scan_logs")
    suspend fun deleteAllLogs()
}
```

---

## 🧠 Business Logic Layer (Repository)

### TicketRepository

```kotlin
class TicketRepository(private val database: AppDatabase) {
    
    private val ticketDao = database.ticketDao()
    private val scanLogDao = database.scanLogDao()
    
    suspend fun validateTicket(ticketCode: String, operador: String?): ValidationResult {
        return withContext(Dispatchers.IO) {
            // 1. Buscar ticket con participante
            val ticketConParticipante = ticketDao.getTicketConParticipanteByCode(ticketCode)
            
            if (ticketConParticipante == null) {
                // Ticket no encontrado - registrar intento
                scanLogDao.insertLog(
                    ScanLog(
                        ticketCode = ticketCode,
                        timestamp = System.currentTimeMillis(),
                        resultado = "no_encontrado",
                        operador = operador
                    )
                )
                return@withContext ValidationResult.NotFound
            }
            
            val ticket = ticketConParticipante.ticket
            val participante = ticketConParticipante.participante
            
            // 2. Detectar duplicados
            val isDuplicate = ticket.nLecturas > 0
            
            // 3. Actualizar ticket
            val updatedTicket = ticket.copy(
                nLecturas = ticket.nLecturas + 1,
                estado = if (!isDuplicate) "validado" else ticket.estado,
                asistenciaMarcada = true
            )
            ticketDao.updateTicket(updatedTicket)
            
            // 4. Registrar log
            scanLogDao.insertLog(
                ScanLog(
                    ticketCode = ticketCode,
                    timestamp = System.currentTimeMillis(),
                    resultado = if (isDuplicate) "duplicado" else "valido",
                    operador = operador
                )
            )
            
            // 5. Retornar resultado
            if (isDuplicate) {
                ValidationResult.Duplicate(updatedTicket, participante, ticket.nLecturas + 1)
            } else {
                ValidationResult.Valid(updatedTicket, participante)
            }
        }
    }
    
    suspend fun getStats(): EventStats {
        return withContext(Dispatchers.IO) {
            EventStats(
                totalTickets = ticketDao.countTickets(),
                validados = ticketDao.countValidados(),
                totalScans = scanLogDao.getAllLogs().size
            )
        }
    }
}

sealed class ValidationResult {
    data class Valid(val ticket: Ticket, val participante: Participante) : ValidationResult()
    data class Duplicate(val ticket: Ticket, val participante: Participante, val lecturas: Int) : ValidationResult()
    object NotFound : ValidationResult()
}

data class EventStats(
    val totalTickets: Int,
    val validados: Int,
    val totalScans: Int
)
```

---

## 📱 UI Layer (Jetpack Compose)

### 1. MainActivity - Dashboard

```kotlin
@Composable
fun MainScreen(
    stats: EventStats,
    onScanClick: () -> Unit,
    onImportClick: () -> Unit,
    onExportClick: () -> Unit,
    onClearDataClick: () -> Unit
) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        // Header
        Text(
            text = "Control de Acceso Frecuenzy",
            style = MaterialTheme.typography.headlineLarge,
            fontWeight = FontWeight.Bold
        )
        
        // Stats Card
        Card(
            modifier = Modifier.fillMaxWidth(),
            elevation = CardDefaults.cardElevation(4.dp)
        ) {
            Column(modifier = Modifier.padding(16.dp)) {
                StatRow("Total Tickets:", stats.totalTickets.toString())
                StatRow("Validados:", stats.validados.toString())
                StatRow("Total Lecturas:", stats.totalScans.toString())
            }
        }
        
        // Primary Action
        Button(
            onClick = onScanClick,
            modifier = Modifier
                .fillMaxWidth()
                .height(56.dp),
            colors = ButtonDefaults.buttonColors(
                containerColor = MaterialTheme.colorScheme.primary
            )
        ) {
            Icon(Icons.Default.QrCodeScanner, contentDescription = null)
            Spacer(modifier = Modifier.width(8.dp))
            Text("ESCANEAR CÓDIGO QR", fontSize = 16.sp)
        }
        
        Spacer(modifier = Modifier.height(8.dp))
        
        // Secondary Actions
        OutlinedButton(
            onClick = onImportClick,
            modifier = Modifier.fillMaxWidth()
        ) {
            Icon(Icons.Default.Upload, contentDescription = null)
            Spacer(modifier = Modifier.width(8.dp))
            Text("Importar Base de Datos")
        }
        
        OutlinedButton(
            onClick = onExportClick,
            modifier = Modifier.fillMaxWidth()
        ) {
            Icon(Icons.Default.Download, contentDescription = null)
            Spacer(modifier = Modifier.width(8.dp))
            Text("Exportar Logs de Acceso")
        }
        
        Spacer(modifier = Modifier.weight(1f))
        
        // Danger Zone
        OutlinedButton(
            onClick = onClearDataClick,
            modifier = Modifier.fillMaxWidth(),
            colors = ButtonDefaults.outlinedButtonColors(
                contentColor = MaterialTheme.colorScheme.error
            )
        ) {
            Icon(Icons.Default.Delete, contentDescription = null)
            Spacer(modifier = Modifier.width(8.dp))
            Text("Borrar Todos los Datos")
        }
    }
}

@Composable
fun StatRow(label: String, value: String) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .padding(vertical = 4.dp),
        horizontalArrangement = Arrangement.SpaceBetween
    ) {
        Text(label, style = MaterialTheme.typography.bodyLarge)
        Text(
            value,
            style = MaterialTheme.typography.bodyLarge,
            fontWeight = FontWeight.Bold
        )
    }
}
```

### 2. ScanActivity - QR Scanner

```kotlin
@Composable
fun ScanScreen(
    scanResult: ValidationResult?,
    onQrScanned: (String) -> Unit,
    onDismiss: () -> Unit
) {
    Box(modifier = Modifier.fillMaxSize()) {
        // Camera Preview with ZXing
        AndroidView(
            factory = { context ->
                CompoundBarcodeView(context).apply {
                    decodeContinuous { result ->
                        onQrScanned(result.text)
                    }
                    resume()
                }
            },
            modifier = Modifier.fillMaxSize()
        )
        
        // Scanning Overlay
        Box(
            modifier = Modifier
                .fillMaxSize()
                .background(Color.Black.copy(alpha = 0.3f))
        ) {
            // Scanning Frame
            Canvas(modifier = Modifier.fillMaxSize()) {
                val frameSize = size.minDimension * 0.7f
                val left = (size.width - frameSize) / 2
                val top = (size.height - frameSize) / 2
                
                drawRect(
                    color = Color.White,
                    topLeft = Offset(left, top),
                    size = Size(frameSize, frameSize),
                    style = Stroke(width = 4.dp.toPx())
                )
            }
            
            Text(
                text = "Enfoca el código QR",
                color = Color.White,
                fontSize = 18.sp,
                modifier = Modifier
                    .align(Alignment.TopCenter)
                    .padding(top = 100.dp)
            )
        }
        
        // Result Overlay
        scanResult?.let { result ->
            ResultOverlay(
                result = result,
                onContinue = onDismiss
            )
        }
    }
}

@Composable
fun ResultOverlay(result: ValidationResult, onContinue: () -> Unit) {
    Box(
        modifier = Modifier
            .fillMaxSize()
            .background(Color.Black.copy(alpha = 0.9f)),
        contentAlignment = Alignment.Center
    ) {
        Card(
            modifier = Modifier
                .fillMaxWidth(0.9f)
                .padding(16.dp),
            elevation = CardDefaults.cardElevation(8.dp)
        ) {
            Column(
                modifier = Modifier.padding(24.dp),
                horizontalAlignment = Alignment.CenterHorizontally
            ) {
                when (result) {
                    is ValidationResult.Valid -> {
                        Icon(
                            imageVector = Icons.Default.CheckCircle,
                            contentDescription = null,
                            tint = Color(0xFF4CAF50),
                            modifier = Modifier.size(80.dp)
                        )
                        Spacer(modifier = Modifier.height(16.dp))
                        Text(
                            text = "✓ ACCESO VÁLIDO",
                            style = MaterialTheme.typography.headlineMedium,
                            color = Color(0xFF4CAF50),
                            fontWeight = FontWeight.Bold
                        )
                        Spacer(modifier = Modifier.height(24.dp))
                        ParticipantInfo(result.participante, result.ticket)
                    }
                    
                    is ValidationResult.Duplicate -> {
                        Icon(
                            imageVector = Icons.Default.Warning,
                            contentDescription = null,
                            tint = Color(0xFFFF9800),
                            modifier = Modifier.size(80.dp)
                        )
                        Spacer(modifier = Modifier.height(16.dp))
                        Text(
                            text = "⚠ QR YA LEÍDO",
                            style = MaterialTheme.typography.headlineMedium,
                            color = Color(0xFFFF9800),
                            fontWeight = FontWeight.Bold
                        )
                        Text(
                            text = "Lecturas: ${result.lecturas}",
                            style = MaterialTheme.typography.titleLarge,
                            color = Color(0xFFFF9800)
                        )
                        Spacer(modifier = Modifier.height(24.dp))
                        ParticipantInfo(result.participante, result.ticket)
                    }
                    
                    is ValidationResult.NotFound -> {
                        Icon(
                            imageVector = Icons.Default.Error,
                            contentDescription = null,
                            tint = Color(0xFFF44336),
                            modifier = Modifier.size(80.dp)
                        )
                        Spacer(modifier = Modifier.height(16.dp))
                        Text(
                            text = "✗ TICKET NO ENCONTRADO",
                            style = MaterialTheme.typography.headlineMedium,
                            color = Color(0xFFF44336),
                            fontWeight = FontWeight.Bold,
                            textAlign = TextAlign.Center
                        )
                    }
                }
                
                Spacer(modifier = Modifier.height(32.dp))
                
                Button(
                    onClick = onContinue,
                    modifier = Modifier.fillMaxWidth()
                ) {
                    Text("Continuar Escaneando", fontSize = 16.sp)
                }
            }
        }
    }
}

@Composable
fun ParticipantInfo(participante: Participante, ticket: Ticket) {
    Column(
        modifier = Modifier.fillMaxWidth(),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        InfoRow("Email:", participante.email)
        InfoRow("Teléfono:", participante.telefono ?: "N/A")
        InfoRow("Tipo Entrada:", participante.tipoEntrada)
        InfoRow("Código Ticket:", ticket.ticketCode)
    }
}

@Composable
fun InfoRow(label: String, value: String) {
    Column {
        Text(
            text = label,
            style = MaterialTheme.typography.labelMedium,
            color = MaterialTheme.colorScheme.onSurface.copy(alpha = 0.6f)
        )
        Text(
            text = value,
            style = MaterialTheme.typography.bodyLarge,
            fontWeight = FontWeight.Medium
        )
    }
}
```

---

## 📥 Data Import/Export Managers

### DataImportManager

```kotlin
class DataImportManager(
    private val database: AppDatabase,
    private val context: Context
) {
    
    suspend fun importFromJson(uri: Uri): ImportResult {
        return withContext(Dispatchers.IO) {
            try {
                // Leer archivo JSON
                val jsonString = context.contentResolver.openInputStream(uri)?.use {
                    it.bufferedReader().readText()
                }
                
                if (jsonString == null) {
                    return@withContext ImportResult.Error("No se pudo leer el archivo")
                }
                
                // Parse JSON usando Gson
                val gson = Gson()
                val jsonObject = gson.fromJson(jsonString, JsonObject::class.java)
                
                // Extraer records
                val recordsArray = jsonObject.getAsJsonArray("records")
                
                val participantesMap = mutableMapOf<String, Participante>()
                val tickets = mutableListOf<Ticket>()
                
                // Procesar cada record
                recordsArray.forEach { element ->
                    val obj = element.asJsonObject
                    
                    val participanteId = obj.get("participante_id").asString
                    
                    // Crear participante si no existe
                    if (!participantesMap.containsKey(participanteId)) {
                        participantesMap[participanteId] = Participante(
                            id = participanteId,
                            pedidoId = obj.get("pedido_id").asString,
                            email = obj.get("email").asString,
                            telefono = obj.get("telefono")?.asString,
                            tipoEntrada = obj.get("tipo_entrada").asString,
                            createdAt = obj.get("participante_created_at").asString
                        )
                    }
                    
                    // Crear ticket
                    tickets.add(
                        Ticket(
                            id = obj.get("ticket_id").asString,
                            participanteId = participanteId,
                            pedidoId = obj.get("pedido_id").asString,
                            ticketCode = obj.get("ticket_code").asString,
                            qrUrl = obj.get("qr_url").asString,
                            sentEmail = obj.get("sent_email").asBoolean,
                            sentSms = obj.get("sent_sms").asBoolean,
                            createdAt = obj.get("ticket_created_at").asString
                        )
                    )
                }
                
                // Insertar en base de datos
                database.participanteDao().insertParticipantes(participantesMap.values.toList())
                database.ticketDao().insertTickets(tickets)
                
                ImportResult.Success(participantesMap.size, tickets.size)
                
            } catch (e: Exception) {
                ImportResult.Error(e.message ?: "Error desconocido")
            }
        }
    }
}

sealed class ImportResult {
    data class Success(val participantes: Int, val tickets: Int) : ImportResult()
    data class Error(val message: String) : ImportResult()
}
```

### DataExportManager

```kotlin
class DataExportManager(
    private val database: AppDatabase,
    private val context: Context
) {
    
    suspend fun exportLogsToCSV(): Uri? {
        return withContext(Dispatchers.IO) {
            try {
                val logs = database.scanLogDao().getAllLogs()
                
                val timestamp = SimpleDateFormat("yyyyMMdd_HHmmss", Locale.getDefault())
                    .format(Date())
                val fileName = "frecuenzy_logs_$timestamp.csv"
                
                val file = File(
                    context.getExternalFilesDir(Environment.DIRECTORY_DOCUMENTS),
                    fileName
                )
                
                file.bufferedWriter().use { writer ->
                    // CSV Header
                    writer.write("ticket_code,timestamp,fecha_hora,resultado,operador\n")
                    
                    // CSV Data
                    logs.forEach { log ->
                        val dateTime = SimpleDateFormat("yyyy-MM-dd HH:mm:ss", Locale.getDefault())
                            .format(Date(log.timestamp))
                        
                        writer.write(
                            "${log.ticketCode},${log.timestamp},$dateTime,${log.resultado},${log.operador ?: "N/A"}\n"
                        )
                    }
                }
                
                // Return shareable URI
                FileProvider.getUriForFile(
                    context,
                    "${context.packageName}.fileprovider",
                    file
                )
                
            } catch (e: Exception) {
                null
            }
        }
    }
}
```

---

## 🔒 Security Implementation

### Database Encryption (SQLCipher)

```kotlin
@Database(
    entities = [Ticket::class, Participante::class, ScanLog::class],
    version = 1,
    exportSchema = false
)
abstract class AppDatabase : RoomDatabase() {
    
    abstract fun ticketDao(): TicketDao
    abstract fun participanteDao(): ParticipanteDao
    abstract fun scanLogDao(): ScanLogDao
    
    companion object {
        @Volatile
        private var INSTANCE: AppDatabase? = null
        
        fun getDatabase(context: Context): AppDatabase {
            return INSTANCE ?: synchronized(this) {
                // Encryption key
                val passphrase = SQLiteDatabase.getBytes("frecuenzy_secure_2025".toCharArray())
                val factory = SupportFactory(passphrase)
                
                val instance = Room.databaseBuilder(
                    context.applicationContext,
                    AppDatabase::class.java,
                    "frecuenzy_event_encrypted.db"
                )
                .openHelperFactory(factory)
                .fallbackToDestructiveMigration()
                .build()
                
                INSTANCE = instance
                instance
            }
        }
        
        fun clearInstance() {
            INSTANCE = null
        }
    }
}
```

---

## 📦 Dependencies (build.gradle.kts)

```kotlin
dependencies {
    // Core Android
    implementation("androidx.core:core-ktx:1.12.0")
    implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.7.0")
    implementation("androidx.activity:activity-compose:1.8.2")
    
    // Jetpack Compose
    implementation(platform("androidx.compose:compose-bom:2023.10.01"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.material:material-icons-extended")
    implementation("androidx.compose.ui:ui-tooling-preview")
    debugImplementation("androidx.compose.ui:ui-tooling")
    
    // Room Database
    val roomVersion = "2.6.1"
    implementation("androidx.room:room-runtime:$roomVersion")
    implementation("androidx.room:room-ktx:$roomVersion")
    ksp("androidx.room:room-compiler:$roomVersion")
    
    // SQLCipher for encryption
    implementation("net.zetetic:android-database-sqlcipher:4.5.4")
    implementation("androidx.sqlite:sqlite-ktx:2.4.0")
    
    // QR Code Scanner (ZXing)
    implementation("com.journeyapps:zxing-android-embedded:4.3.0")
    implementation("com.google.zxing:core:3.5.2")
    
    // JSON Parsing (Gson)
    implementation("com.google.code.gson:gson:2.10.1")
    
    // Coroutines
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")
    
    // ViewModel Compose
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.7.0")
    
    // File Provider
    implementation("androidx.core:core-ktx:1.12.0")
}
```

### Plugin Configuration

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("com.google.devtools.ksp") version "1.9.20-1.0.14"
}

android {
    namespace = "com.frecuenzy.scanner"
    compileSdk = 34
    
    defaultConfig {
        applicationId = "com.frecuenzy.scanner"
        minSdk = 24
        targetSdk = 34
        versionCode = 1
        versionName = "1.0"
    }
    
    buildFeatures {
        compose = true
    }
    
    composeOptions {
        kotlinCompilerExtensionVersion = "1.5.4"
    }
}
```

---

## 🗂️ Project Structure

```
app/src/main/java/com/frecuenzy/scanner/
├── data/
│   ├── local/
│   │   ├── AppDatabase.kt
│   │   ├── dao/
│   │   │   ├── TicketDao.kt
│   │   │   ├── ParticipanteDao.kt
│   │   │   └── ScanLogDao.kt
│   │   └── entities/
│   │       ├── Ticket.kt
│   │       ├── Participante.kt
│   │       ├── ScanLog.kt
│   │       └── TicketConParticipante.kt
│   ├── repository/
│   │   └── TicketRepository.kt
│   └── managers/
│       ├── DataImportManager.kt
│       └── DataExportManager.kt
├── domain/
│   └── models/
│       ├── ValidationResult.kt
│       └── EventStats.kt
├── ui/
│   ├── main/
│   │   ├── MainActivity.kt
│   │   ├── MainViewModel.kt
│   │   └── MainScreen.kt
│   ├── scan/
│   │   ├── ScanActivity.kt
│   │   ├── ScanViewModel.kt
│   │   └── ScanScreen.kt
│   └── components/
│       ├── StatCard.kt
│       ├── ParticipantInfoCard.kt
│       └── ResultOverlay.kt
└── utils/
    └── Constants.kt

app/src/main/res/
├── xml/
│   └── file_paths.xml
└── values/
    ├── strings.xml
    ├── colors.xml
    └── themes.xml
```

---

## 📋 AndroidManifest.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    
    <!-- Permissions -->
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" 
                     android:maxSdkVersion="32" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" 
                     android:maxSdkVersion="32" 
                     tools:ignore="ScopedStorage" />
    <uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />
    
    <uses-feature android:name="android.hardware.camera" android:required="true" />
    <uses-feature android:name="android.hardware.camera.autofocus" android:required="false" />
    
    <application
        android:name=".FrecuenzyApp"
        android:allowBackup="false"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/Theme.FrecuenzyScanner">
        
        <!-- Main Activity -->
        <activity
            android:name=".ui.main.MainActivity"
            android:exported="true"
            android:theme="@style/Theme.FrecuenzyScanner"
            android:screenOrientation="portrait">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        
        <!-- Scan Activity -->
        <activity
            android:name=".ui.scan.ScanActivity"
            android:screenOrientation="portrait"
            android:theme="@style/Theme.FrecuenzyScanner.Fullscreen" />
        
        <!-- File Provider for sharing exports -->
        <provider
            android:name="androidx.core.content.FileProvider"
            android:authorities="${applicationId}.fileprovider"
            android:exported="false"
            android:grantUriPermissions="true">
            <meta-data
                android:name="android.support.FILE_PROVIDER_PATHS"
                android:resource="@xml/file_paths" />
        </provider>
        
    </application>
    
</manifest>
```

---

## 🧪 Testing Checklist

### Unit Tests
- [ ] TicketRepository validation logic
- [ ] Duplicate detection algorithm
- [ ] Import JSON parsing
- [ ] Export CSV generation

### Integration Tests
- [ ] Database CRUD operations
- [ ] Transaction integrity
- [ ] Foreign key constraints

### UI Tests
- [ ] Main screen navigation
- [ ] QR scanner camera initialization
- [ ] Result overlay display
- [ ] Import/export file pickers

### E2E Tests
1. **Happy Path:** Import → Scan valid ticket → See green confirmation
2. **Duplicate Detection:** Scan same ticket twice → See warning
3. **Invalid Ticket:** Scan non-existent code → See error
4. **Export:** Generate logs → Verify CSV format
5. **Clear Data:** Delete all → Verify empty database

---

## 🚀 Deployment Checklist

### Pre-Build
- [ ] Update version code and name
- [ ] Configure signing key
- [ ] Enable ProGuard/R8 obfuscation
- [ ] Remove debug logs

### Build APK
```bash
./gradlew assembleRelease
```

### Testing on Device
- [ ] Install on multiple Android versions (24-34)
- [ ] Test offline functionality
- [ ] Verify database encryption
- [ ] Check camera permissions flow
- [ ] Test file import/export

### Distribution
- [ ] Generate signed APK
- [ ] Test on target devices
- [ ] Prepare user documentation
- [ ] Train venue staff

---

## 📱 User Flow Diagram

```
┌─────────────────┐
│   APP START     │
│  (MainActivity) │
└────────┬────────┘
         │
         ├─→ [Importar DB]
         │   └─→ Selector archivo JSON
         │       └─→ Parse y guardar en Room
         │
         ├─→ [Escanear QR] ⭐ PRIMARY ACTION
         │   └─→ ScanActivity
         │       ├─→ Cámara ZXing
         │       ├─→ Lee ticket_code
         │       ├─→ Valida en Repository
         │       │   ├─→ ✓ VÁLIDO (verde) → n_lecturas++
         │       │   ├─→ ⚠ DUPLICADO (naranja) → mostrar n_lecturas
         │       │   └─→ ✗ NO ENCONTRADO (rojo)
         │       └─→ Mostrar overlay con resultado
         │           └─→ [Continuar] → volver a escanear
         │
         ├─→ [Exportar Logs]
         │   └─→ Generar CSV
         │       └─→ Compartir archivo
         │
         └─→ [Borrar Datos]
             └─→ Confirmación
                 └─→ DELETE ALL → estadísticas = 0
```

---

## 🎨 Design Guidelines

### Color Palette
- **Success Green:** `#4CAF50` (ticket válido)
- **Warning Orange:** `#FF9800` (duplicado)
- **Error Red:** `#F44336` (no encontrado)
- **Primary Blue:** `#2196F3` (botones principales)
- **Background:** `#FAFAFA` (Material Design)

### Typography
- **Headline:** Roboto Bold 24sp
- **Body:** Roboto Regular 16sp
- **Caption:** Roboto Light 12sp

### Spacing
- **Base Unit:** 8dp
- **Card Padding:** 16dp
- **Button Height:** 56dp
- **Icon Size:** 24dp (small), 80dp (result icons)

---

## 📝 Final Notes

### Performance Targets
- ⚡ Scan-to-result latency: <100ms
- 💾 Database query time: <50ms
- 📷 Camera preview FPS: ≥30fps
- 🔋 Battery impact: Minimal (efficient Room queries)

### Privacy Compliance (GDPR)
✅ Data minimization: Only essential fields stored  
✅ Purpose limitation: Event access control only  
✅ Storage limitation: Deleted after event  
✅ Security: Encrypted database  
✅ Transparency: Clear data usage disclosure  

### Known Limitations
- No online sync during event (by design - offline-first)
- Single device operation (no multi-porter sync)
- Manual database import required

### Future Enhancements (v2.0)
- Real-time Supabase sync
- Multi-device coordination
- Advanced analytics dashboard
- Facial recognition backup
- Printer integration for wristbands

---

**END OF SPECIFICATION**

---

## 📞 Support

**Developer Contact:** [Tu email/contacto]  
**Project Repository:** [GitHub URL si aplica]  
**Version:** 1.0  
**Last Updated:** 2025-11-23
