# Αρχιτεκτονικές Αποφάσεις (ADRs) - Αιτήσεις Φοιτητών (Γραμματεία)

Κατάλογος των Architectural Decision Records (δομή Nygard) για το Σύστημα Διαχείρισης Αιτήσεων Φοιτητών (Εργασία #2, Έκδοση 1.5):

| # | Απόφαση | Κύριες απαιτήσεις | Αρχείο |
|---|---|---|---|
| **ADR-0001** | Modular monolith με χωριστό Notification Worker | `NFR-01`, `NFR-03`, `NFR-16`, `FR-60`, `FR-61`, `C-02` | [0001-modular-monolith.md](0001-modular-monolith.md) |
| **ADR-0002** | Ασύγχρονη αποστολή email (και μελλοντικά PDF) με outbox και RabbitMQ | `NFR-01`, `NFR-06`, `FR-30`–`FR-33`, `FR-52`, `C-02` | [0002-async-email-queue.md](0002-async-email-queue.md) |
| **ADR-0003** | Ενιαίο state machine με σημαία έγκρισης ανά τύπο αίτησης | `BR-01`, `BR-05`, `§5.2`, `§6`, `FR-22`, `FR-24` | [0003-approval-routing-by-type.md](0003-approval-routing-by-type.md) |
| **ADR-0004** | Containers και φιλοξενία σε υποδομή / managed cloud εντός ΕΕ | `NFR-04`, `NFR-05`, `NFR-07`, `NFR-10`, `NFR-16`, `C-01`, `C-03` | [0004-containers-eu-hosting.md](0004-containers-eu-hosting.md) |
| **ADR-0005** | Ανάγνωση φοιτητολογίου κατ' απαίτηση με ανεκτική υποβάθμιση (R2) | `FR-27`, `IF-05`, `NFR-01`, `NFR-04` | [0005-student-registry-read-fallback.md](0005-student-registry-read-fallback.md) |

## Κανόνες συντήρησης ADRs
1. Ένα αρχείο ανά απόφαση, συνεχής αρίθμηση από `0001`.
2. Μετά την αποδοχή ένα ADR δεν διορθώνεται: για αλλαγή γράφεται νέο ADR και το παλιό σημειώνεται ως `Superseded`.
3. Κάθε επιχείρημα παραπέμπει ρητά σε κωδικό απαίτησης της προδιαγραφής (`FR`, `NFR`, `BR`, `C`, `IF`) και περιλαμβάνει υποχρεωτικά θετικές και αρνητικές συνέπειες.
