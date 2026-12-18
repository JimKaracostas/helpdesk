# Αρχιτεκτονική Συστήματος - Αιτήσεις Φοιτητών (Γραμματεία)

Τεκμηρίωση αρχιτεκτονικής (C4 + UML) για το Σύστημα Διαχείρισης Αιτήσεων Φοιτητών (Εργασία #2, Έκδοση 1.5). Κάθε στοιχείο που δεν ανήκει στο R1 σημειώνεται με `#later` (διακεκομμένο περίγραμμα) ή `R2`/`R3` στην περιγραφή.

**Αποφάσεις (ADRs):**
- [ADR-0001: Modular monolith με χωριστό Notification Worker](../adr/0001-modular-monolith.md)
- [ADR-0002: Ασύγχρονη αποστολή email με outbox και RabbitMQ](../adr/0002-async-email-queue.md)
- [ADR-0003: Ενιαίο state machine με σημαία έγκρισης ανά τύπο αίτησης](../adr/0003-approval-routing-by-type.md)
- [ADR-0004: Containers και φιλοξενία σε υποδομή / managed cloud εντός ΕΕ](../adr/0004-containers-eu-hosting.md)
- [ADR-0005: Ανάγνωση φοιτητολογίου κατ' απαίτηση με fallback (R2)](../adr/0005-student-registry-read-fallback.md)

---

## 1. C4: System Context

Το Σύστημα Αιτήσεων Φοιτητών ως ενιαίο σύστημα, οι τέσσερις ρόλοι χρηστών της §2 και οι εξωτερικές διεπαφές της §7.2 (`IF-01`–`IF-05`, με `IF-04` να εμφανίζεται στο επίπεδο Containers). Ο **Υπάλληλος** και ο **Προϊστάμενος** χρησιμοποιούν την ίδια διαδικτυακή κονσόλα και διαφοροποιούνται στα δικαιώματα (`FR-02`, `FR-26` R2), ενώ ο **Πρόεδρος Τμήματος** εμφανίζεται διακριτά λόγω της αποκλειστικής του ενέργειας έγκρισης/απόρριψης (`FR-24`, `BR-13`).

![C4 Context](img/c4-context.png)

| Ρόλος της §2 / Διεπαφή της §7.2 | Στο διάγραμμα | Release |
|---|---|---|
| Φοιτητής | actor «Φοιτητής» | R1 |
| Υπάλληλος γραμματείας, Προϊστάμενος γραμματείας | actor «Υπάλληλος / Προϊστάμενος» | R1 |
| Πρόεδρος Τμήματος | actor «Πρόεδρος Τμήματος» | R1 |
| Διαχειριστής Συστήματος (Admin) | actor «Admin» | R1 |
| `IF-01` Email (SMTP) | «Ιδρυματικός SMTP server» | R1 |
| `IF-02` REST API | «Συστήματα Ιδρύματος» (`#later`) | R2 (`FR-16`) |
| `IF-03` Identity provider | «Identity Provider» (`#later`) | R3 προαιρετικό (`FR-05`) |
| `IF-04` Αποθήκευση αρχείων | «Object Storage», στο Containers (`#later`) | R2 (`FR-14`), R3 (`FR-52`) |
| `IF-05` Φοιτητολόγιο | «Φοιτητολόγιο» (`#later`) | R2 (`FR-27`) |

*(Σημείωση: οι ρόλοι DPO και Ομάδα Ανάπτυξης & Λειτουργίας είναι μη-χρήστες stakeholders, §2.)*

---

## 2. C4: Containers

Τα containers του συστήματος και τα πρωτόκολλα επικοινωνίας τους (`HTTPS`, `JSON/HTTPS`, `REST / API key`, `SQL`, `AMQP`, `SMTP`, `S3 API`, `OIDC`). Η απόφαση διαχωρισμού του `API Application` από τον `Notification Worker` και τον `Message Broker` βασίζεται στα [ADR-0001](../adr/0001-modular-monolith.md), [ADR-0002](../adr/0002-async-email-queue.md) και [ADR-0004](../adr/0004-containers-eu-hosting.md). Η δεύτερη όψη δείχνει το υποσύνολο **μόνο για το R1** (χωρίς στοιχεία `#later`).

![C4 Containers](img/c4-containers.png)

![C4 Containers (Μόνο R1)](img/c4-containers_r1.png)

| Container | Γιατί είναι χωριστό | Αιτιολόγηση |
|---|---|---|
| **Web App** | Εκτελείται στον browser του χρήστη (EL/EN UI, responsive ≥ 360px) | §2, §3, `FR-01`, `C-04`, `NFR-13`, `NFR-14` |
| **API Application** | Ένα deployable (modular monolith) για όλη τη λογική αιτήσεων | [ADR-0001](../adr/0001-modular-monolith.md) |
| **Notification Worker** | Διαφορετικό προφίλ αποτυχίας (SMTP) & περιοδικές εργασίες (§5.2, PDF R3) | [ADR-0001](../adr/0001-modular-monolith.md), [ADR-0002](../adr/0002-async-email-queue.md) |
| **Message Broker (RabbitMQ)** | Τα email δεν καθυστερούν τον χρήστη· εγγυημένη επαναποστολή 24h | [ADR-0002](../adr/0002-async-email-queue.md), `FR-33`, `NFR-06` |
| **Βάση δεδομένων (PostgreSQL)** | Αίτηση, ιστορικό και outbox στην ίδια ACID συναλλαγή | `C-03`, `FR-60`, `FR-61`, [ADR-0002](../adr/0002-async-email-queue.md) |
| **Object Storage** (`#later`) | Δικαιολογητικά (`FR-14`) & βεβαιώσεις PDF (`FR-52`) εκτός βάσης | `IF-04` (R2, R3) |

---

## 3. C4: Components του API Application

Το εσωτερικό του `API Application` (modular monolith κατά [ADR-0001](../adr/0001-modular-monolith.md)): η πρόσβαση στη βάση δεδομένων και η δημοσίευση events στον broker γίνονται μέσω των `Repositories` και του `Outbox Relay` ([ADR-0002](../adr/0002-async-email-queue.md)). Τα `Deadlines & Escalation` (R2), `Student Registry Client` (R2, [ADR-0005](../adr/0005-student-registry-read-fallback.md)) και `Reporting & PDF` (R3) σημειώνονται με `#later`.

![C4 Components](img/c4-components.png)

| Component | Ευθύνη | Κωδικοί / ADR |
|---|---|---|
| **REST Controllers** | Endpoints `/requests`, `/users`, `/departments`· έλεγχος εισόδου | `FR-04`, `FR-10`, `FR-13`, `FR-20–24`, `FR-16` (R2) |
| **Identity & Access** | Σύνδεση, ρόλοι §2, απομόνωση φοιτητή και τμήματος | `FR-01`, `FR-02`, `FR-03`, `NFR-09`, `FR-05` (R3) |
| **Requests** | Υποβολή, αριθμός, ουρά FIFO, κύκλος ζωής §5, έγκριση Προέδρου | `FR-10–25`, `BR-01–05`, [ADR-0003](../adr/0003-approval-routing-by-type.md) |
| **History** | Αμετάβλητο ιστορικό αλλαγών (`RequestEvent`) & GDPR audit log | `FR-60`, `FR-61`, `NFR-10` |
| **Deadlines & Escalation** (`#later`) | Προθεσμίες §6, ειδοποίηση 80% και κλιμάκωση `BR-10–13` | `FR-40–43`, `BR-10–13` (R2) |
| **Student Registry Client** (`#later`) | Ανάγνωση φοιτητολογίου με timeout & fallback | `FR-27`, `IF-05`, [ADR-0005](../adr/0005-student-registry-read-fallback.md) (R2) |
| **Reporting & PDF** (`#later`) | Dashboard προϊσταμένου, CSV και PDF βεβαιώσεις | `FR-50–52` (R3) |
| **Repositories** | Πρόσβαση PostgreSQL· αίτηση, ιστορικό & outbox στην ίδια συναλλαγή | `FR-60`, `FR-61`, [ADR-0001](../adr/0001-modular-monolith.md), [ADR-0002](../adr/0002-async-email-queue.md) |
| **Outbox Relay** | Αποστολή events από outbox στον broker | `FR-30–33`, [ADR-0002](../adr/0002-async-email-queue.md) |

---

## 4. UML Component: Black-box

Τα containers του Επιπέδου 2 που ανταλλάσσουν interfaces (χωρίς τη βάση και το Object Storage), με ονομασμένα interfaces κολλημένα απευθείας στον πάροχο (χωρίς ports) και εξαρτήσεις `<<use>>` από τους καταναλωτές (`student-requests-components.puml`).

![UML Component black-box](img/student-requests-components.png)

| Interface | Το προσφέρει | Το χρειάζεται |
|---|---|---|
| `Requests REST API` | API Application | Web App |
| `Event Bus` | Message Broker | API Application, Notification Worker |
| `SMTP` | Ιδρυματικός SMTP (εξωτερικό, `IF-01`, `C-02`) | Notification Worker |

---

## 5. UML Component: White-box του API Application (προαιρετικό)

Το εσωτερικό του `API Application` με τα R1 components, το εσωτερικό interface `IRequestService` και τα εξωτερικά interfaces (`Requests REST API`, `DataSource (PostgreSQL)`, `Event Bus`) να περνούν μέσω ports με `<<delegate>>` (`student-requests-api-whitebox.puml`).

![UML Component white-box](img/student-requests-api-whitebox.png)

---

## 6. UML Deployment (Παραγωγή)

Η τοπολογία παραγωγής εντός ΕΕ (`C-01`, `NFR-10`) βάσει του [ADR-0004](../adr/0004-containers-eu-hosting.md): Load Balancer (`Traefik · TLS 1.2+`, `NFR-07`), 2 application nodes (`NFR-04` ≥ 99,5% διαθεσιμότητα, `NFR-05` zero-downtime deployment), managed PostgreSQL 17 `primary + standby` (`C-03`), RabbitMQ cluster ×3 quorum queues (`ADR-0002`), καθώς και τα στοιχεία R2 (`Object storage`, `Φοιτητολόγιο`) με διακεκομμένο περίγραμμα (`student-requests-deployment.puml`).

![UML Deployment](img/student-requests-deployment.png)

| Στοιχείο | Στο διάγραμμα | NFR / ADR |
|---|---|---|
| Πλήθος αντιγράφων | 2 app nodes · PostgreSQL primary + standby · RabbitMQ cluster ×3 | `NFR-04`, `NFR-05`, [ADR-0004](../adr/0004-containers-eu-hosting.md) |
| Πρωτόκολλα επικοινωνίας | `HTTPS`, `HTTP`, `SQL/TLS`, `AMQP/TLS`, `S3/HTTPS`, `REST/HTTPS`, `SMTP/STARTTLS (VPN)` | `NFR-07` (TLS τερματίζει στον Traefik· εσωτερικά HTTP στο ιδιωτικό δίκτυο) |
| Τοποθεσία δεδομένων | Όλα εντός Κέντρου Δεδομένων Ιδρύματος / EU Region | `C-01`, `NFR-10`, [ADR-0004](../adr/0004-containers-eu-hosting.md) |
| Εκτός R1 | Object storage (`IF-04`), Φοιτητολόγιο (`IF-05`) με διακεκομμένο περίγραμμα | R2 (`FR-14`, `FR-27`), R3 (`FR-52`) |

### Αντιστοίχιση Artifacts σε Nodes (`«manifest»`)

| Artifact | «manifest» component / container | Nodes |
|---|---|---|
| `student-requests-api:1.0` | API Application (όλα τα εσωτερικά modules) | `app-node-1`, `app-node-2` |
| `student-requests-worker:1.0` | Notification Worker | `app-node-1`, `app-node-2` |
| `SPA (στον browser)` | Web App | PC / κινητό του χρήστη |
| - *(managed υπηρεσία)* | Βάση Δεδομένων | PostgreSQL 17 primary + standby |
| - *(managed υπηρεσία)* | Message Broker | RabbitMQ cluster ×3 |
