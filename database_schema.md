
## Database Architecture

**PostgreSQL + Prisma ORM**

```mermaid
flowchart TB

    %% =========================
    %% AUTHENTICATION
    %% =========================
    subgraph AUTH["01 · AUTHENTICATION & USERS"]
        direction LR

        U["USER<br/>━━━━━━━━━━━━<br/>PK id : UUID<br/>UK phone : String<br/>password : String<br/>role : UserRole<br/>createdAt : DateTime<br/>updatedAt : DateTime"]

        P["PATIENT<br/>━━━━━━━━━━━━<br/>PK id : UUID<br/>FK · UK userId : UUID<br/>firstName : String<br/>lastName : String<br/>email : String?<br/>dateOfBirth : DateTime?<br/>gender : String?<br/>address : String?<br/>emergencyContact : String?<br/>bloodGroup : String?<br/>allergies : String?<br/>createdAt / updatedAt"]

        D["DOCTOR<br/>━━━━━━━━━━━━<br/>PK id : UUID<br/>FK · UK userId : UUID<br/>firstName : String<br/>lastName : String<br/>email : String?<br/>specialization : String<br/>qualification : String<br/>experience : Int<br/>consultationFee : Decimal<br/>isActive : Boolean<br/>createdAt / updatedAt"]

        R["RECEPTIONIST<br/>━━━━━━━━━━━━<br/>PK id : UUID<br/>FK · UK userId : UUID<br/>firstName : String<br/>lastName : String<br/>email : String?<br/>isActive : Boolean<br/>permissions : Json<br/>createdById : String?<br/>createdAt / updatedAt"]

        U ---|"1 : 0..1"| P
        U ---|"1 : 0..1"| D
        U ---|"1 : 0..1"| R
    end

    %% =========================
    %% APPOINTMENTS
    %% =========================
    subgraph BOOK["02 · APPOINTMENT MANAGEMENT"]
        direction LR

        A["APPOINTMENT<br/>━━━━━━━━━━━━<br/>PK id : UUID<br/>FK patientId : UUID<br/>FK doctorId : UUID<br/>appointmentDate : DateTime<br/>appointmentTime : String<br/>reason : String?<br/>status : AppointmentStatus<br/>notes : String?<br/>createdAt / updatedAt"]
    end

    P ---|"1 : N"| A
    D ---|"1 : N"| A

    %% =========================
    %% MEDICAL RECORDS
    %% =========================
    subgraph MED["03 · MEDICAL RECORDS & PRESCRIPTIONS"]
        direction LR

        V["VISIT<br/>━━━━━━━━━━━━<br/>PK id : UUID<br/>FK · UK appointmentId : UUID<br/>FK patientId : UUID<br/>FK doctorId : UUID<br/>visitDate : DateTime<br/>chiefComplaint : String<br/>symptoms : String?<br/>vitalSigns : Json?<br/>diagnosis : String<br/>notes : String?<br/>followUpDate : DateTime?<br/>isCompleted : Boolean<br/>visitFee : Decimal<br/>createdAt / updatedAt"]

        PR["PRESCRIPTION<br/>━━━━━━━━━━━━<br/>PK id : UUID<br/>FK visitId : UUID<br/>FK medicineId : UUID<br/>dosage : String<br/>frequency : String<br/>duration : String<br/>instructions : String?<br/>createdAt / updatedAt"]

        M["MEDICINE<br/>━━━━━━━━━━━━<br/>PK id : UUID<br/>name : String<br/>genericName : String?<br/>manufacturer : String?<br/>category : String?<br/>dosageForm : String<br/>strength : String<br/>price : Decimal<br/>stockQuantity : Int<br/>isActive : Boolean<br/>createdAt / updatedAt"]

        A ---|"1 : 0..1"| V
        V ---|"1 : N"| PR
        M ---|"1 : N"| PR
    end

    P ---|"1 : N"| V
    D ---|"1 : N"| V

    %% =========================
    %% BILLING
    %% =========================
    subgraph BILL["04 · BILLING & PAYMENTS"]
        direction LR

        I["INVOICE<br/>━━━━━━━━━━━━<br/>PK id : UUID<br/>FK · UK visitId : UUID<br/>FK patientId : UUID<br/>UK invoiceNumber : String<br/>invoiceDate : DateTime<br/>consultationFee : Decimal<br/>medicineCharges : Decimal<br/>otherCharges : Decimal<br/>totalAmount : Decimal<br/>discount : Decimal<br/>finalAmount : Decimal<br/>notes : String?<br/>status : InvoiceStatus<br/>createdAt / updatedAt"]

        PAY["PAYMENT<br/>━━━━━━━━━━━━<br/>PK id : UUID<br/>FK invoiceId : UUID<br/>amount : Decimal<br/>paymentMethod : PaymentMethod<br/>paymentDate : DateTime<br/>transactionId : String?<br/>notes : String?<br/>createdAt / updatedAt"]

        V ---|"1 : 0..1"| I
        I ---|"1 : N"| PAY
    end

    P ---|"1 : N"| I

    %% =========================
    %% AI CHAT
    %% =========================
    subgraph AI["05 · AI CHATBOT"]
        direction LR

        CHAT["AI CHAT MESSAGE<br/>━━━━━━━━━━━━<br/>PK id : UUID<br/>FK patientId : UUID<br/>message : String<br/>reply : String<br/>createdAt : DateTime"]
    end

    P ---|"1 : N"| CHAT

    %% =========================
    %% STYLING
    %% =========================

    classDef auth fill:#172554,stroke:#60A5FA,color:#EFF6FF,stroke-width:2px
    classDef patient fill:#064E3B,stroke:#34D399,color:#ECFDF5,stroke-width:2px
    classDef appointment fill:#713F12,stroke:#FBBF24,color:#FEF3C7,stroke-width:2px
    classDef medical fill:#4C1D95,stroke:#A78BFA,color:#F5F3FF,stroke-width:2px
    classDef billing fill:#7F1D1D,stroke:#F87171,color:#FEF2F2,stroke-width:2px
    classDef chatbot fill:#164E63,stroke:#22D3EE,color:#ECFEFF,stroke-width:2px

    class U auth
    class P,D,R patient
    class A appointment
    class V,PR,M medical
    class I,PAY billing
    class CHAT chatbot

    style AUTH fill:#0F172A,stroke:#3B82F6,color:#BFDBFE
    style BOOK fill:#1C1917,stroke:#F59E0B,color:#FDE68A
    style MED fill:#1E1B4B,stroke:#8B5CF6,color:#DDD6FE
    style BILL fill:#450A0A,stroke:#EF4444,color:#FECACA
    style AI fill:#083344,stroke:#06B6D4,color:#A5F3FC
```

### Legend

- **PK** — Primary Key
- **FK** — Foreign Key
- **UK** — Unique Constraint
- **?** — Nullable field
- **1 : N** — One-to-many
- **1 : 0..1** — One-to-zero-or-one
- **UUID** — Universally Unique Identifier
```
