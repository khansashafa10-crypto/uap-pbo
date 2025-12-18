# Advanced Parking Management System (Multi-level Parking) — Soal 3

Simulasi sistem manajemen parkir gedung bertingkat dengan beberapa zona slot (**Regular, EV, VIP**). Program berbasis terminal dan menerapkan OOP lengkap (inheritance, overriding/overloading, polymorphism) serta exception handling.

---

## Fitur Utama
- **Multi-floor**: parkir terdiri dari beberapa lantai (ParkingFloor) dengan kumpulan slot (ParkingSlot).
- **Tipe slot**:
  - `RegularSlot` → untuk **Motorcycle** dan **Car**
  - `EVSlot` → khusus **EV**
  - `VIPSlot` → khusus **Car** dan wajib **reservasi** terlebih dulu
- **Tipe kendaraan**:
  - `Motorcycle`, `Car`, `EV` (turunan dari abstract class `Vehicle`)
- **Operasi (menu terminal)**:
  1. Register vehicle and park
  2. Unpark (input ticket id)
  3. Reserve VIP slot
  4. Show current occupation
  5. Generate daily report
- **Tarif & aturan**:
  - Motorcycle: Rp 2000 / jam  
  - Car: Rp 5000 / jam  
  - EV: Rp 4000 / jam + **charging fee Rp 3000/sesi** jika `chargingRequired = true`
  - VIP surcharge: **+50% per jam** (hourly portion)
  - Diskon: **durasi > 24 jam → diskon 10%**
- **Exception handling (custom exceptions)**:
  - `ParkingException` (base)
  - `NoAvailableSlotException`
  - `InvalidTicketException`
  - `ReservationException`
  - `PaymentException`
  - Ada demonstrasi **throw + rethrow** pada alur park

---

## Struktur Kelas Singkat
- **Vehicle (abstract)** → `Motorcycle`, `Car`, `EV`  
  Menggunakan **overriding** dan **overloading** (`calculateRate(int)` dan `calculateRate(startTime,endTime)`).
- **ParkingSlot (abstract)** → `RegularSlot`, `EVSlot`, `VIPSlot`  
  `VIPSlot` memiliki reservasi dan surcharge.
- **ParkingFloor** → kumpulan slot dan fungsi cari slot kosong.
- **ParkingGarage** → mengelola floor, tiket, park/unpark, reservasi VIP, report.

---

## Cara Menjalankan

### Compile (g++)
Pastikan semua file berada di satu folder project, lalu:

```bash
g++ -std=c++17 main.cpp Vehicle.cpp ParkingSlot.cpp ParkingFloor.cpp ParkingGarage.cpp -o parking
# uap-pbo
