<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kairodynedynamics/.github/main/assets/kairomesh-logo-dark.svg">
  <img src="https://raw.githubusercontent.com/kairodynedynamics/.github/main/assets/kairomesh-logo-light.svg" alt="KairoMesh" width="360">
</picture>

### When the network is down, the call for help still reaches the authority.

Phones carry each other's sealed calls for help over Bluetooth, with no internet and no cell tower.<br>
The first phone that gets online hands the call to the disaster authority. Only the authority can open it.

[**Website**](https://kairodynedynamics.com) · [**KairoMesh**](https://kairodynedynamics.com/kairomesh) · [**For authorities**](https://kairodynedynamics.com/kurumlar) · [**Run the simulation**](https://kairodynedynamics.com/simulasyon.html) · [**Source**](https://github.com/kairodynedynamics/kairo-mesh)

<img src="https://raw.githubusercontent.com/kairodynedynamics/.github/main/assets/courier.svg" alt="A sealed message is handed to a passer-by, carried between two neighbourhoods and delivered" width="720">

</div>

---

## The problem

In the 6 February 2023 earthquakes, 2,451 of the roughly 8,900 cell sites in the region were heavily damaged and the network took five days to recover. Phones under the rubble often still worked, but had no tower to talk to.

## What KairoMesh does

| | |
|---|---|
| 🧭 **Courier routing** | A call is copied to a limited number of nearby phones and carried as people move, towards phones that reach the internet often. |
| 🔒 **Sealed to the authority** | Calls are sealed with the authority's key (standard Noise X). Couriers carry ciphertext they cannot read or alter. |
| 🧾 **Receipts** | The authority's receipt travels back through the mesh, so the sender sees *"the authority has your call"* and couriers drop their copies. |
| 🛡️ **Abuse-resistant** | Root-approved authority codes, proof of work on every call, courier quotas and warning signals on the dispatcher dashboard. Nothing is ever hidden from the dispatcher. |

## Measured, not claimed

In an earthquake simulation of a 2 × 2 km district with 4,000 people, running the product's own node code:

| Calls from under the rubble reaching the authority | 3 hours | 12 hours |
|---|---|---|
| Today (own phone must find the network) | 0% | 34% |
| KairoMesh on 10% of phones | 53% | 90% |
| KairoMesh on 20% of phones | 72% | 93% |

These are simulation results. Field tests on real phones and an independent security audit have **not** been done yet. KairoMesh does not replace 112 or official emergency channels.

## Status

![status](https://img.shields.io/badge/status-research_prototype-f2b134) ![android](https://img.shields.io/badge/Android-BLE_transport-2da77a) ![ios](https://img.shields.io/badge/iOS-Swift_core-2da77a) ![licence](https://img.shields.io/badge/licence-source--available-8b949e)

Android app, iOS core, authority server and dashboard, earthquake simulator. **Next:** field drill with a municipality, independent audit.

## Licence

The source is open for anyone to **inspect, audit and reproduce the measurements**. KairoMesh is **not open source**: production, commercial use, redistribution and embedding need a written licence. Authority and SDK licences: [emre@kairodynedynamics.com](mailto:emre@kairodynedynamics.com)

---

<details>
<summary><b>🇹🇷 Türkçe</b></summary>

<br>

**Şebeke çöktüğünde yardım çağrısı yine kuruma ulaşır.** Telefonlar Bluetooth ile birbirinin şifreli yardım çağrısını taşır; internete ulaşan ilk telefon çağrıyı afet kurumuna teslim eder. Çağrıyı yalnız kurum açabilir, kurumun makbuzu aynı yoldan geri döner.

4.000 kişilik deprem simülasyonunda, uygulama nüfusun %10'unda yüklüyken enkaz altından gelen çağrıların 12 saatte kuruma ulaşma oranı %34'ten %90'a çıkıyor. Sonuçlar simülasyondur; saha testi ve bağımsız güvenlik denetimi henüz yapılmadı. KairoMesh 112'nin yerine geçmez.

Kaynak kodu denetime açıktır; kullanımı Kairodyne Dynamics lisansına bağlıdır. Belediyeler, il afet birimleri ve kurumlar için: [kairodynedynamics.com/kurumlar](https://kairodynedynamics.com/kurumlar) · [emre@kairodynedynamics.com](mailto:emre@kairodynedynamics.com)

</details>
