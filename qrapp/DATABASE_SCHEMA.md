# Frecuenzy Event Database Schema

## Overview
Sistema completo de venta y validación de entradas digitales para eventos de música electrónica. Base de datos PostgreSQL en Supabase con gestión de tickets mediante códigos QR únicos.

---

## Database Information

**Platform:** Supabase (PostgreSQL)  
**URL:** `https://hvszfjmnqukpdlmbwnzc.supabase.co`  
**Total Records:** 69 tickets | 69 participantes  
**Date Range:** 2025-11-10 a 2025-11-22  

---

## Table Structure

### Table: `participantes`

Almacena información de cada asistente individual al evento.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | UUID | PRIMARY KEY | Identificador único del participante |
| `pedido_id` | UUID | FOREIGN KEY | Referencia al pedido de compra |
| `email` | VARCHAR | NOT NULL | Email del participante |
| `telefono` | VARCHAR | NULL | Teléfono con código país (ej: +34657596700) |
| `tipo_entrada` | VARCHAR | NOT NULL | Tipo de entrada (general, vip, etc.) |
| `created_at` | TIMESTAMP | NOT NULL | Fecha de registro del participante |

**Indexes:**
- Primary key on `id`
- Index on `pedido_id` for foreign key relationship

**Notes:**
- El campo `telefono` puede incluir prefijo internacional (+34)
- Actualmente todos los tipos de entrada son "general"
- Un `pedido_id` puede tener múltiples participantes

---

### Table: `tickets`

Almacena los códigos QR únicos generados para cada entrada.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | UUID | PRIMARY KEY | Identificador único del ticket |
| `participante_id` | UUID | FOREIGN KEY → participantes(id) | ID del participante asociado |
| `pedido_id` | UUID | FOREIGN KEY | ID del pedido de compra |
| `ticket_code` | VARCHAR | UNIQUE, NOT NULL | Código único del ticket (FREQ-timestamp-random) |
| `qr_url` | VARCHAR | NOT NULL | URL pública del código QR en Supabase Storage |
| `sent_email` | BOOLEAN | DEFAULT false | Indica si se envió el ticket por email |
| `sent_sms` | BOOLEAN | DEFAULT false | Indica si se envió el ticket por SMS |
| `created_at` | TIMESTAMP | NOT NULL | Fecha de creación del ticket |

**Indexes:**
- Primary key on `id`
- Unique index on `ticket_code`
- Index on `participante_id` for foreign key relationship

**Notes:**
- Formato del `ticket_code`: `FREQ-[timestamp_ms]-[random_string]`
- Ejemplo: `FREQ-1763848684210-TRH7FEHWZ`
- Los códigos QR se almacenan en Supabase Storage bucket: `ticket-qr-codes`
- Actualmente `sent_email` es siempre `true`, `sent_sms` es siempre `false`

---

## Relationships

```
participantes (1) ──< (N) tickets
    ↓
  pedido_id (común para múltiples participantes del mismo pedido)
```

**Business Logic:**
- Un participante tiene **exactamente 1 ticket**
- Un pedido puede tener **múltiples participantes**
- Cada ticket tiene un **código QR único e irrepetible**
- El QR solo contiene el `ticket_code`, nunca datos personales

---

## Data Distribution

### By Entry Type
| Tipo Entrada | Count |
|--------------|-------|
| general      | 69    |

### By Date Range
- **Primer ticket:** 2025-11-10 21:45:19
- **Último ticket:** 2025-11-22 21:58:06
- **Periodo activo:** 12 días

### Email Delivery Status
- **Emails enviados:** 69 (100%)
- **SMS enviados:** 0 (0%)

---

## Sample Data

### Participante
```json
{
  "id": "4152836c-4908-4171-b435-d586907e5e99",
  "pedido_id": "c3cf5ee1-71e1-4e4d-84e3-5979013a3525",
  "email": "borjaeza@gmail.com",
  "telefono": "649988789",
  "tipo_entrada": "general",
  "created_at": "2025-11-22T21:58:04.093166Z"
}
```

### Ticket
```json
{
  "id": "de9cb647-4977-4512-99e0-ee0e3bca8fec",
  "participante_id": "4152836c-4908-4171-b435-d586907e5e99",
  "pedido_id": "c3cf5ee1-71e1-4e4d-84e3-5979013a3525",
  "ticket_code": "FREQ-1763848684210-TRH7FEHWZ",
  "qr_url": "https://hvszfjmnqukpdlmbwnzc.supabase.co/storage/v1/object/public/ticket-qr-codes/c3cf5ee1-71e1-4e4d-84e3-5979013a3525/FREQ-1763848684210-TRH7FEHWZ.png",
  "sent_email": true,
  "sent_sms": false,
  "created_at": "2025-11-22T21:58:06.132997Z"
}
```

---

## SQL Query Examples

### Get ticket with participant info (JOIN)
```sql
SELECT 
    t.ticket_code,
    t.qr_url,
    p.email,
    p.telefono,
    p.tipo_entrada,
    t.sent_email,
    t.created_at as ticket_created_at
FROM tickets t
JOIN participantes p ON t.participante_id = p.id
WHERE t.ticket_code = 'FREQ-1763848684210-TRH7FEHWZ';
```

### Count tickets by entry type
```sql
SELECT 
    p.tipo_entrada,
    COUNT(*) as total_tickets
FROM tickets t
JOIN participantes p ON t.participante_id = p.id
GROUP BY p.tipo_entrada;
```

### Find all tickets from a specific order
```sql
SELECT 
    t.ticket_code,
    p.email,
    p.telefono
FROM tickets t
JOIN participantes p ON t.participante_id = p.id
WHERE t.pedido_id = 'c3cf5ee1-71e1-4e4d-84e3-5979013a3525';
```

### Export all data (for Android app import)
```sql
SELECT 
    t.id as ticket_id,
    t.ticket_code,
    t.qr_url,
    t.sent_email,
    t.sent_sms,
    t.created_at as ticket_created_at,
    p.id as participante_id,
    p.email,
    p.telefono,
    p.tipo_entrada,
    p.pedido_id,
    p.created_at as participante_created_at
FROM tickets t
JOIN participantes p ON t.participante_id = p.id
ORDER BY t.created_at DESC;
```

---

## Android App Integration Notes

### Fields Required for Validation
When scanning a QR code, the app will:
1. Read `ticket_code` from QR
2. Query local database for matching ticket
3. Display `email`, `telefono`, `tipo_entrada` from participante
4. Log scan timestamp and increment read counter

### Local Database Schema (Room)
The Android app should replicate this structure with:
- **Participante entity** (all fields)
- **Ticket entity** (all fields + `n_lecturas`, `estado`)
- **ScanLog entity** (new table for audit trail)

### Import Format
JSON array format with denormalized data (ticket + participante in each record) for efficient import.

---

## Security Considerations

✅ **Privacy-First Design:**
- QR codes contain ONLY `ticket_code`, never personal data
- Personal information stored locally on device, encrypted
- No PII transmitted over network during validation

✅ **Fraud Prevention:**
- Unique `ticket_code` per ticket
- Scan history logged with timestamps
- Duplicate scan detection

✅ **Data Protection:**
- Secure deletion after event completion
- Access control for venue staff only
- GDPR compliant data handling

---

## Version History

**v1.0** (2025-11-23)
- Initial schema documentation
- 69 tickets for Frecuenzy event
- Single entry type (general)
- Email delivery confirmed

---

**End of Schema Documentation**
