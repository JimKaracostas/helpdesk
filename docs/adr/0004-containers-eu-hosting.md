# ADR-0004: Containers και φιλοξενία σε υποδομή / managed cloud εντός ΕΕ

## Κατάσταση
Accepted (Sprint 0)

## Πλαίσιο
- Κάθε υπηρεσία του συστήματος πρέπει να εκτελείται σε container και το σύνολο να ξεκινά τοπικά με μία εντολή (`NFR-16`).
- Τα προσωπικά δεδομένα φοιτητών (ΑΜ, στοιχεία φοίτησης, ιατρικά/προσωπικά δικαιολογητικά στο R2) υπόκεινται σε GDPR και πρέπει να αποθηκεύονται εντός ΕΕ (`C-01`, `NFR-10`).
- Απαιτείται σχεσιακή βάση δεδομένων ανοιχτού κώδικα (`C-03`), όλη η επικοινωνία μέσω HTTPS TLS 1.2+ (`NFR-07`), διαθεσιμότητα `≥ 99,5%` σε εργάσιμες ώρες (`NFR-04`) και zero-downtime deployment (`NFR-05`).
- Η ομάδα είναι 5μελής χωρίς ξεχωριστή ομάδα DevOps/SRE (`ADR-0001`).

## Απόφαση
- **Τοπικά & στο CI:** ενορχήστρωση μέσω Docker Compose (`compose.yaml`) με `web`, `api`, `worker`, `db` (PostgreSQL), `broker` (RabbitMQ) και `mail` (mock SMTP) (`NFR-16`).
- **Παραγωγή εντός ΕΕ (`C-01`, `NFR-10`):**
  - Reverse proxy / TLS termination (`Traefik` με TLS 1.2+, `NFR-07`) μπροστά από **2 app nodes (VMs)** με Docker (`NFR-04`, `NFR-05` rolling deploy χωρίς διακοπή).
  - **Managed PostgreSQL 17** (`C-03`) σε διάταξη `primary + standby` εντός ΕΕ.
  - **RabbitMQ cluster ×3** (quorum queues) για ανθεκτικότητα ειδοποιήσεων (`ADR-0002`).
  - **Object Storage (S3 συμβατό, π.χ. MinIO)** εντός ΕΕ για δικαιολογητικά (`IF-04`, `FR-14` R2) και εκδοθέντα PDF (`FR-52` R3).

## Συνέπειες
- **+** Ίδια container images από το laptop του developer έως την παραγωγή (`NFR-16`).
- **+** Υψηλή διαθεσιμότητα (`NFR-04`), zero-downtime αναβαθμίσεις (`NFR-05`) και αυτόματα backups/failover από managed DB χωρίς αφιέρωση ξεχωριστής ομάδας λειτουργίας.
- **+** Πλήρης συμμόρφωση GDPR εντός ΕΕ (`C-01`, `NFR-10`) και κρυπτογραφημένη επικοινωνία (`NFR-07`).
- **−** Εξάρτηση από managed υπηρεσίες cloud/υποδομής (vendor lock-in σε S3/managed PostgreSQL).
- **−** Κάθε αλλαγή τοπολογίας απαιτεί ταυτόχρονη ενημέρωση του `compose.yaml` και του UML Deployment diagram.

## Εναλλακτικές
- **Εγκατάσταση χωρίς containers απευθείας σε VMs:** δημιουργεί αποκλίσεις περιβαλλόντων, παραβιάζει το `NFR-16` και δυσκολεύει το zero-downtime (`NFR-05`).
- **Αυτοδιαχειριζόμενο Kubernetes cluster:** υπερβολικό λειτουργικό κόστος συντήρησης για 2 app containers (`API Application` + `Notification Worker`).
