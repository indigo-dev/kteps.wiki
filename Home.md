# 🚴‍♂️ Willkommen im Kteps Wiki

**Kteps** ist eine native Erweiterung für den **Hammerhead Karoo** (Karoo 2 & Karoo 3), um Shimano STEPS / EP8 E-Bikes drahtlos über die EW-EN100 Schnittstelle zu koppeln.

---

## 📑 Inhaltsverzeichnis

* 📖 **[[Projektdokumentation]]:** 
  * **Ausgangslage:** Warum EW-EN100 kein ANT+ LEV nutzt, sondern proprietäres Shimano BLE
  * **Projektziele:** Vollständige Integration ohne Zusatz-Hardware
  * **Technische Lösung:** Reverse-Engineering des BLE-Protokolls, Hybrid-Batterie-Management und Hammerhead `BluetoothCoordinator` Lifecycle
* 📦 **[[Installationsanleitung]]:** 
  * Entwickleroptionen & Sideloading (USB-Debugging) auf dem Karoo freischalten
  * APK per ADB oder Companion App installieren
  * Berechtigungen erteilen
  * Sensor koppeln & Datenfelder im Profil anlegen
* 🛠️ **[[Fehleranalyse-und-Logcat|Fehleranalyse & Logcat-Anleitung]]:** 
  * Vorbereitung (Warum Kaltstart/Neustart nötig ist, Sensor vorher entfernen)
  * Schritt-für-Schritt-Aufzeichnung per ADB am PC
  * Was das Log aussagt und wie du es für den Support bereitstellst
