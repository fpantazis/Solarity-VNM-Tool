# Solarity VNM Tool — Υπολογισμός λογαριασμού ΔΕΗ, σύγκριση προγραμμάτων & εικονικός ενεργειακός συμψηφισμός (VNM)

**Δωρεάν εφαρμογή για Windows** που υπολογίζει τι πληρώνετε στη ΔΕΗ και τι θα πληρώνατε σε κάθε άλλο
οικιακό πρόγραμμα, με βάση τη **δική σας πραγματική κατανάλωση** και τις **επίσημες τιμές της ΔΕΗ για
κάθε μήνα**.

Απευθύνεται σε **κάθε οικιακό πελάτη της ΔΕΗ** — όχι μόνο σε μέλη ενεργειακών κοινοτήτων.

> **Greek electricity bill calculator (ΔΕΗ / PPC) for Windows.** Reads your own bills, compares
> residential tariff plans against your real consumption, analyses dynamic (day-ahead / spot)
> pricing, and audits Virtual Net Metering (VNM) allocations for energy-community members.
> Optional ΔΕΔΔΗΕ (HEDNO) smart-meter integration for 15-minute interval data.

<img width="560" height="599" alt="image" src="https://github.com/user-attachments/assets/0117dc2b-82c3-4f2b-acf0-6aab01d5fb94" />

---

## Λειτουργίες

### 1. Σύγκριση Προγραμμάτων ΔΕΗ — για οποιονδήποτε πελάτη

Σύγκριση των **σταθερών και κυμαινόμενων οικιακών προγραμμάτων** της ΔΕΗ πάνω στη δική σας πραγματική
κατανάλωση, ώστε να δείτε τι θα πληρώνατε σε κάθε ένα. Καμία σχέση με συμψηφισμό ή φωτοβολταϊκά —
λειτουργεί για κάθε νοικοκυριό.

### 2. Δυναμικά Προγράμματα (Προ-Ημερήσια Αγορά)

Ανάλυση **δυναμικού τιμολογίου** με τις ωριαίες τιμές της Προ-Ημερήσιας Αγοράς (ENEX / ENTSO-E), για να
διαπιστώσετε αν το δυναμικό τιμολόγιο συμφέρει στο δικό σας προφίλ κατανάλωσης.

### 3. Έλεγχος Συμψηφισμού (VNM) — για μέλη ενεργειακών κοινοτήτων

Επαλήθευση του **εικονικού ενεργειακού συμψηφισμού**, έλεγχος ορθότητας των λογαριασμών και
παρακολούθηση της απόσβεσης της επένδυσης.

---

## Πώς παίρνει τα δεδομένα σας

- **Αυτόματα από τον ιστότοπο της ΔΕΗ** (`mydei.dei.gr`) — η εφαρμογή κατεβάζει μόνη της τους
  λογαριασμούς σας και τους διαβάζει.
- **Ή από αρχείο ZIP** με τα PDF των λογαριασμών, αν προτιμάτε.
- **Προαιρετικά, από τον έξυπνο μετρητή σας** μέσω API κλειδιού του **ΔΕΔΔΗΕ**: η ανάλυση αξιοποιεί τα
  πραγματικά δεδομένα ανά **15 λεπτά**, για τη μέγιστη δυνατή ακρίβεια.

Τα αποτελέσματα βγαίνουν σε **αναλυτικές αναφορές Excel**.

![github app screenshot](https://github.com/user-attachments/assets/17753113-8c63-49ae-b238-9302b41ee209)

---

## Λήψη

Κατεβάστε το τελευταίο `Solarity-VNM.exe` από τις
[**Εκδόσεις (Releases)**](https://github.com/fpantazis/Solarity-VNM-Tool/releases/latest).
Δεν απαιτείται εγκατάσταση — ένα αρχείο, τρέχει απευθείας σε Windows.

Οδηγίες χρήσης: [`Solarity-VNM-Οδηγίες-v2.0.pdf`](Solarity-VNM-Οδηγίες-v2.0.pdf)

---

## English

**Solarity VNM Tool** is a free Windows desktop application that calculates and audits Greek
electricity bills.

- **ΔΕΗ / PPC bill calculation** — reads your own bills (automatically from the ΔΕΗ customer portal,
  or from a ZIP of PDFs) and reproduces the charges month by month using the official published rates.
- **Tariff comparison** — models every residential ΔΕΗ plan (fixed and floating) against your actual
  consumption, so you can see what each one would have cost you.
- **Dynamic / spot tariff analysis** — hourly day-ahead market prices (ENEX, ENTSO-E) applied to your
  own load profile.
- **Virtual Net Metering (VNM)** — verifies the net-metering allocation for members of Greek energy
  communities, checks the supplier's arithmetic and tracks payback on the investment.
- **Smart-meter data (optional)** — with a ΔΕΔΔΗΕ (HEDNO) API key, the analysis uses real 15-minute
  interval readings instead of estimates.

Output is a detailed Excel workbook. All application text and reports are in Greek.

---

## Σχετικές αναζητήσεις / Related searches

υπολογισμός λογαριασμού ΔΕΗ · σύγκριση προγραμμάτων ΔΕΗ · εικονικός ενεργειακός συμψηφισμός ·
net metering Ελλάδα · ενεργειακή κοινότητα · δυναμικό τιμολόγιο ρεύματος · έξυπνος μετρητής ΔΕΔΔΗΕ ·
Greek electricity bill calculator · PPC bill calculator · virtual net metering Greece ·
Greek energy community · day-ahead electricity price Greece · HEDNO smart meter

---

© Fotis Pantazis. Η εφαρμογή διανέμεται ως εκτελέσιμο· ο πηγαίος κώδικας δεν δημοσιεύεται.
