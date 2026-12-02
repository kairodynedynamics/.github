<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kairodynedynamics/.github/main/assets/kairomesh-logo-dark.svg">
  <img src="https://raw.githubusercontent.com/kairodynedynamics/.github/main/assets/kairomesh-logo-light.svg" alt="KairoMesh" width="340">
</picture>

<h3>When the network is down, the call for help still reaches the authority.</h3>

<p>Phones carry each other's sealed calls for help over Bluetooth, with no internet and no cell tower.<br>
The first phone that gets online hands the call to the disaster authority. Only the authority can open it.</p>

<p>
<a href="https://kairodynedynamics.com"><b>Website</b></a> &nbsp;·&nbsp;
<a href="https://kairodynedynamics.com/kairomesh"><b>KairoMesh</b></a> &nbsp;·&nbsp;
<a href="https://kairodynedynamics.com/kurumlar"><b>For authorities</b></a> &nbsp;·&nbsp;
<a href="https://kairodynedynamics.com/simulasyon.html"><b>Run the simulation</b></a> &nbsp;·&nbsp;
<a href="https://github.com/kairodynedynamics/kairo-mesh"><b>Source</b></a>
</p>

<img src="https://raw.githubusercontent.com/kairodynedynamics/.github/main/assets/courier.svg" alt="A sealed message is handed to a passer-by, carried between two neighbourhoods and delivered" width="720">

</div>

<br>

<table>
<tr>
<td width="33%" valign="top">
<sub>THE PROBLEM</sub><br>
<b>The network fails first</b><br><br>
In the 6 February 2023 earthquakes, 2,451 of the region's ~8,900 cell sites were heavily damaged. Recovery took five days. Phones under the rubble still worked; there was no tower to reach.
</td>
<td width="33%" valign="top">
<sub>THE IDEA</sub><br>
<b>People become couriers</b><br><br>
A call is copied to a limited number of nearby phones and travels as people move, towards phones that reach the internet often. Store, carry, forward.
</td>
<td width="33%" valign="top">
<sub>THE GUARANTEE</sub><br>
<b>Only the authority reads it</b><br><br>
Calls are sealed to the authority's key (Noise X). Couriers carry ciphertext they cannot read or alter. A signed receipt travels back to the sender.
</td>
</tr>
</table>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kairodynedynamics/.github/main/assets/olcum-en-dark.svg">
  <img src="https://raw.githubusercontent.com/kairodynedynamics/.github/main/assets/olcum-en-light.svg" alt="Simulation: calls reaching the authority within 12 hours rise from 34% today to 90% with KairoMesh on 10% of phones and 93% on 20%" width="100%">
</picture>

<br><br>

<table>
<thead>
<tr><th align="left">Component</th><th align="left">What it does</th><th align="left">State</th></tr>
</thead>
<tbody>
<tr><td><b>Android app</b></td><td>BLE transport, courier routing, emergency call screen</td><td><code>prototype</code></td></tr>
<tr><td><b>iOS core</b></td><td>Same protocol in Swift, interoperable with Android</td><td><code>prototype</code></td></tr>
<tr><td><b>Authority server &amp; dashboard</b></td><td>Opens sealed calls, sends receipts, flags suspicious calls without hiding them</td><td><code>prototype</code></td></tr>
<tr><td><b>Abuse protection</b></td><td>Root-approved authority codes, proof of work, courier quotas, rotating IDs</td><td><code>built</code></td></tr>
<tr><td><b>Earthquake simulator</b></td><td>Runs the product's own node code on a 4,000-person district</td><td><code>built</code></td></tr>
<tr><td><b>Field drill &amp; independent audit</b></td><td>With a municipality or provincial disaster unit</td><td><code>planned</code></td></tr>
</tbody>
</table>

<br>

<table>
<tr>
<td valign="top">
<sub>LICENCE</sub><br>
The source is available to <b>inspect, audit and reproduce the measurements</b>. KairoMesh is not open source: production, commercial use, redistribution and embedding need a written licence. KairoMesh does not replace 112 or official emergency channels.
</td>
<td valign="top" width="34%">
<sub>CONTACT</sub><br>
Authority and SDK licences<br>
<a href="mailto:emre@kairodynedynamics.com">emre@kairodynedynamics.com</a>
</td>
</tr>
</table>

<details>
<summary><b>Türkçe</b></summary>

<br>

<table>
<tr>
<td width="33%" valign="top">
<sub>SORUN</sub><br>
<b>Önce şebeke çöker</b><br><br>
6 Şubat 2023 depremlerinde bölgedeki ~8.900 baz istasyonundan 2.451'i ağır hasar gördü; toparlanma beş gün sürdü.
</td>
<td width="33%" valign="top">
<sub>FİKİR</sub><br>
<b>İnsanlar kurye olur</b><br><br>
Çağrı yakındaki sınırlı sayıda telefona kopyalanır ve insanlar yürüdükçe internete ulaşan telefona doğru taşınır.
</td>
<td width="33%" valign="top">
<sub>GÜVENCE</sub><br>
<b>Yalnız kurum okur</b><br><br>
Çağrı kurumun anahtarıyla mühürlenir. Kuryeler okuyamaz, değiştiremez. Kurumun makbuzu aynı yoldan geri döner.
</td>
</tr>
</table>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kairodynedynamics/.github/main/assets/olcum-tr-dark.svg">
  <img src="https://raw.githubusercontent.com/kairodynedynamics/.github/main/assets/olcum-tr-light.svg" alt="Simülasyon: 12 saatte kuruma ulaşan çağrı oranı bugün %34, KairoMesh telefonların %10'unda %90, %20'sinde %93" width="100%">
</picture>

Kaynak kodu denetime açıktır; kullanımı Kairodyne Dynamics lisansına bağlıdır. KairoMesh 112'nin yerine geçmez. Belediyeler, il afet birimleri ve kurumlar için: <a href="https://kairodynedynamics.com/kurumlar">kairodynedynamics.com/kurumlar</a> · <a href="mailto:emre@kairodynedynamics.com">emre@kairodynedynamics.com</a>

</details>
