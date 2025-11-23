# PROMPT PARA ASISTENTE DE CÓDIGO

## Contexto del Proyecto

Necesito crear una **aplicación Android nativa** para validación de acceso a eventos mediante escaneo de códigos QR. La app debe funcionar 100% offline después de importar una base de datos inicial.

## Archivos Adjuntos

Te proporciono 3 archivos con toda la información necesaria:

1. **`DATABASE_SCHEMA.md`** - Esquema completo de la base de datos PostgreSQL de Supabase (69 tickets/participantes)
2. **`frecuenzy_database_export.json`** - Dataset real completo exportado de producción
3. **`ANDROID_APP_SPEC.md`** - Especificación técnica completa de la aplicación Android

## Tecnologías Requeridas

- **Lenguaje:** Kotlin
- **UI Framework:** Jetpack Compose (Material 3)
- **Base de Datos Local:** Room Database + SQLCipher (encriptación)
- **QR Scanner:** ZXing (journeyapps:zxing-android-embedded)
- **JSON Parsing:** Gson
- **Arquitectura:** Repository Pattern + ViewModels

## Tareas a Realizar

### 1. Estructura del Proyecto

Crea la estructura completa del proyecto Android con:

```
app/src/main/java/com/frecuenzy/scanner/
├── data/
│   ├── local/
│   │   ├── AppDatabase.kt
│   │   ├── dao/ (TicketDao, ParticipanteDao, ScanLogDao)
│   │   └── entities/ (Ticket, Participante, ScanLog, TicketConParticipante)
│   ├── repository/
│   │   └── TicketRepository.kt
│   └── managers/
│       ├── DataImportManager.kt
│       └── DataExportManager.kt
├── domain/
│   └── models/ (ValidationResult, EventStats)
├── ui/
│   ├── main/ (MainActivity, MainViewModel, MainScreen)
│   ├── scan/ (ScanActivity, ScanViewModel, ScanScreen)
│   └── components/ (componentes reutilizables)
└── utils/
    └── Constants.kt
```

### 2. Implementación de Entidades Room

Basándote en `DATABASE_SCHEMA.md`, crea:

- **Participante entity** con campos: id, pedido_id, email, telefono, tipo_entrada, created_at
- **Ticket entity** con campos: id, participante_id, pedido_id, ticket_code (UNIQUE), qr_url, sent_email, sent_sms, created_at, **estado**, **n_lecturas**, **asistencia_marcada**
- **ScanLog entity** para auditoría: id (autoincrement), ticket_code, timestamp, resultado, operador
- **TicketConParticipante** data class con @Relation para JOIN queries

### 3. DAOs con Queries Específicas

#### TicketDao:
- `getTicketConParticipanteByCode(ticketCode: String)` - Query JOIN principal
- `updateTicket(ticket: Ticket)` - Actualizar n_lecturas y estado
- `insertTickets(tickets: List<Ticket>)` - Import masivo
- `countTickets()` y `countValidados()` - Estadísticas

#### ParticipanteDao:
- `insertParticipantes(participantes: List<Participante>)` - Import masivo
- `deleteAllParticipantes()` - Clear data

#### ScanLogDao:
- `insertLog(log: ScanLog)` - Registrar cada escaneo
- `getAllLogs()` - Para exportación CSV

### 4. AppDatabase con Encriptación

Implementa la base de datos Room con:
- SQLCipher encryption usando `SupportFactory`
- Passphrase: "frecuenzy_secure_2025"
- Singleton pattern thread-safe

### 5. Repository Pattern - Lógica de Validación

Implementa `TicketRepository` con el método crítico:

```kotlin
suspend fun validateTicket(ticketCode: String, operador: String?): ValidationResult
```

**Lógica:**
1. Buscar ticket por código (JOIN con participante)
2. Si no existe → `ValidationResult.NotFound` + log
3. Si existe y `n_lecturas > 0` → `ValidationResult.Duplicate` + log
4. Si existe y `n_lecturas == 0` → `ValidationResult.Valid` + actualizar estado + log
5. Incrementar `n_lecturas` en todos los casos encontrados

### 6. DataImportManager

Lee el archivo `frecuenzy_database_export.json` y:
- Parsea el array de records denormalizados
- Extrae participantes únicos por `participante_id`
- Crea lista de tickets
- Inserta en Room usando transacciones

### 7. DataExportManager

Genera CSV con formato:
```
ticket_code,timestamp,fecha_hora,resultado,operador
FREQ-1763848684210-TRH7FEHWZ,1732325886132,2025-11-22 21:58:06,valido,N/A
```

Usa `FileProvider` para compartir archivo.

### 8. UI - MainActivity (Dashboard)

Pantalla principal con Jetpack Compose:
- **Card de estadísticas** (Total tickets, Validados, Total lecturas)
- **Botón primario grande:** "ESCANEAR CÓDIGO QR" (lanza ScanActivity)
- **Botones secundarios:** Importar DB, Exportar Logs
- **Botón de peligro:** Borrar todos los datos (con confirmación)

Obtén estadísticas usando `TicketRepository.getStats()`

### 9. UI - ScanActivity (Scanner QR)

Implementa scanner con ZXing:
- **Camera preview** fullscreen con `CompoundBarcodeView`
- **Overlay de escaneo** con marco blanco centrado
- **Callback `decodeContinuous`** que llama a `viewModel.validateTicket(qrText)`

### 10. UI - Result Overlay

Mostrar overlay modal según resultado:

**✓ VÁLIDO (verde #4CAF50):**
- Icono CheckCircle grande
- Texto "ACCESO VÁLIDO"
- Mostrar: Email, Teléfono, Tipo entrada, Código ticket

**⚠ DUPLICADO (naranja #FF9800):**
- Icono Warning grande
- Texto "QR YA LEÍDO"
- Mostrar: Número de lecturas + datos participante

**✗ NO ENCONTRADO (rojo #F44336):**
- Icono Error grande
- Texto "TICKET NO ENCONTRADO"

Botón "Continuar Escaneando" que cierra overlay.

### 11. build.gradle.kts

Configura dependencias:
```kotlin
// Room
implementation("androidx.room:room-runtime:2.6.1")
implementation("androidx.room:room-ktx:2.6.1")
ksp("androidx.room:room-compiler:2.6.1")

// SQLCipher
implementation("net.zetetic:android-database-sqlcipher:4.5.4")
implementation("androidx.sqlite:sqlite-ktx:2.4.0")

// ZXing Scanner
implementation("com.journeyapps:zxing-android-embedded:4.3.0")

// Gson
implementation("com.google.code.gson:gson:2.10.1")

// Compose
implementation(platform("androidx.compose:compose-bom:2023.10.01"))
implementation("androidx.compose.material3:material3")
```

### 12. AndroidManifest.xml

Configura:
- Permisos: CAMERA, READ_EXTERNAL_STORAGE, WRITE_EXTERNAL_STORAGE
- MainActivity con LAUNCHER intent-filter
- ScanActivity con screenOrientation="portrait"
- FileProvider para compartir exports

### 13. Testing

Crea casos de prueba básicos:
- Unit test para `validateTicket()` con mock database
- Integration test para import JSON
- UI test para navegación básica

## Criterios de Éxito

✅ **Funcional:**
- App compila sin errores
- Import JSON carga 64 registros correctamente
- Scanner detecta QR y valida contra Room
- Duplicados detectados correctamente (n_lecturas incrementa)
- Export genera CSV descargable

✅ **Performance:**
- Validación de ticket < 100ms
- UI responsive (60fps)

✅ **Seguridad:**
- Base de datos encriptada con SQLCipher
- Sin datos sensibles en logs

## Entregables Esperados

1. **Código fuente completo** del proyecto Android
2. **APK compilado** (debug version)
3. **README.md** con instrucciones de build
4. **Notas de implementación** sobre decisiones técnicas

## Datos de Prueba

Usa estos códigos del dataset para testing:
- `FREQ-1763848684210-TRH7FEHWZ` (Borja, último ticket registrado)
- `FREQ-1762811119194-K172X135W` (Mario, primer ticket registrado)
- `FREQ-INVALID-CODE` (debe dar error "no encontrado")

## Consideraciones Importantes

⚠️ **Offline-first:** La app NO debe intentar conectarse a internet durante validación
⚠️ **Encriptación obligatoria:** Usar SQLCipher, no Room sin encriptar
⚠️ **QR contiene solo ticket_code:** No datos personales en el QR
⚠️ **Transacciones atómicas:** Import debe ser todo-o-nada

## Siguiente Paso

Por favor, comienza creando la estructura del proyecto y las entidades Room. Una vez confirmadas las entidades, procederemos con los DAOs y el Repository.

¿Necesitas alguna aclaración sobre la arquitectura o requisitos antes de comenzar?

---

**Archivos de referencia adjuntos:**
- `DATABASE_SCHEMA.md`
- `frecuenzy_database_export.json`
- `ANDROID_APP_SPEC.md`
