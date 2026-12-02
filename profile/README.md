<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kairodynedynamics/.github/main/assets/kd-logo-dark.png">
  <img src="https://raw.githubusercontent.com/kairodynedynamics/.github/main/assets/kd-logo-light.png" alt="Kairodyne Dynamics" width="88">
</picture>

<h2>Kairodyne Dynamics</h2>

<p><b>Technology that keeps working when infrastructure fails.</b></p>

<p>We build software that runs without the internet, a cell tower or a distant server:<br>
encrypted, auditable systems powered by the device in your pocket and the devices around you.</p>

<p>
<a href="https://kairodynedynamics.com"><b>Website</b></a> &nbsp;·&nbsp;
<a href="https://kairodynedynamics.com/kurumlar"><b>Work with us</b></a> &nbsp;·&nbsp;
<a href="https://kairodynedynamics.com/basin"><b>Press</b></a> &nbsp;·&nbsp;
<a href="mailto:emre@kairodynedynamics.com"><b>Contact</b></a>
</p>

</div>

<br>

<table>
<tr>
<td width="33%" valign="top">
<sub>MEASURED</sub><br>
<b>No claim without a measurement</b><br><br>
Every number we publish comes from a test or simulation anyone can reproduce. What we have not measured, we say so.
</td>
<td width="33%" valign="top">
<sub>AUDITABLE</sub><br>
<b>Security in keys, not secrecy</b><br><br>
Our source is open for inspection. We use published, reviewed protocols and never invent our own cryptography.
</td>
<td width="33%" valign="top">
<sub>LOCAL-FIRST</sub><br>
<b>The device does the work</b><br><br>
Networks and clouds can vanish when they are needed most. Data stays with its owner; our site uses no cookies or tracking.
</td>
</tr>
</table>

<br>

<table>
<thead>
<tr><th align="left">Product</th><th align="left">What it is</th><th align="left">Stage</th></tr>
</thead>
<tbody>
<tr>
<td><a href="https://kairodynedynamics.com/kairomesh"><b>KairoMesh</b></a></td>
<td>When the network is down, the call for help still reaches the authority. Phones carry each other's sealed calls over Bluetooth until one gets online.</td>
<td><code>research prototype</code></td>
</tr>
<tr>
<td><b>Next</b></td>
<td>Further work on systems that keep people connected and informed when infrastructure fails. Announced only when there is something measured to show.</td>
<td><code>in research</code></td>
</tr>
</tbody>
</table>

<br>

<h3>KairoMesh</h3>

<img src="https://raw.githubusercontent.com/kairodynedynamics/.github/main/assets/courier.svg" alt="A sealed message is handed to a passer-by, carried between two neighbourhoods and delivered" width="100%">

<table>
<tr>
<td width="33%" valign="top">
<sub>THE PROBLEM</sub><br>
<b>The network fails first</b><br><br>
In the 6 February 2023 earthquakes, 2,451 of the region's ~8,900 cell sites were heavily damaged. Recovery took five days.
</td>
<td width="33%" valign="top">
<sub>THE IDEA</sub><br>
<b>People become couriers</b><br><br>
A call is copied to a limited number of nearby phones and travels as people move, towards phones that reach the internet.
</td>
<td width="33%" valign="top">
<sub>THE GUARANTEE</sub><br>
<b>Only the authority reads it</b><br><br>
Calls are sealed to the authority's key (Noise X). Couriers cannot read or alter them. A signed receipt travels back.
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

<p><sub>KairoMesh source is available to inspect, audit and reproduce the measurements; it is not open source, and production or commercial use needs a written licence. KairoMesh does not replace 112 or official emergency channels. <a href="https://github.com/kairodynedynamics/kairo-mesh">Source</a> · <a href="https://kairodynedynamics.com/simulasyon.html">Run the simulation</a></sub></p>

<details>
<summary><b>Türkçe</b></summary>

<br>

<p><b>Altyapı çöktüğünde de çalışan teknoloji.</b> İnternet, baz istasyonu ya da uzak bir sunucu olmadan da çalışan sistemler geliştiriyoruz: gücünü cebinizdeki cihazdan ve çevrenizdeki cihazlardan alan, şifreli ve denetlenebilir yazılımlar.</p>

<table>
<tr>
<td width="33%" valign="top">
<sub>ÖLÇÜLMÜŞ</sub><br>
<b>Ölçmeden iddia etmeyiz</b><br><br>
Her rakam yeniden üretilebilir bir testten ya da simülasyondan gelir. Ölçmediklerimizi de açıkça yazarız.
</td>
<td width="33%" valign="top">
<sub>DENETLENEBİLİR</sub><br>
<b>Güvenlik anahtarda, gizli kodda değil</b><br><br>
Kaynak kodumuz incelemeye açıktır. Yayımlanmış ve incelenmiş protokoller kullanırız; kendi şifrelememizi icat etmeyiz.
</td>
<td width="33%" valign="top">
<sub>CİHAZDA</sub><br>
<b>İşi cihazın kendisi yapar</b><br><br>
Şebeke ve bulut en çok gerektiği anda gidebilir. Veri sahibinde kalır; sitemiz çerez ve izleme kullanmaz.
</td>
</tr>
</table>

<p><b>İlk ürünümüz KairoMesh:</b> şebeke çöktüğünde telefonlar Bluetooth ile birbirinin şifreli yardım çağrısını taşır, internete ulaşan ilk telefon çağrıyı afet kurumuna teslim eder. Araştırma prototipi; saha testi ve bağımsız güvenlik denetimi henüz yapılmadı. Sonraki çalışmalarımızı ölçülmüş bir sonuç olduğunda duyururuz.</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kairodynedynamics/.github/main/assets/olcum-tr-dark.svg">
  <img src="https://raw.githubusercontent.com/kairodynedynamics/.github/main/assets/olcum-tr-light.svg" alt="Simülasyon: 12 saatte kuruma ulaşan çağrı oranı bugün %34, KairoMesh telefonların %10'unda %90, %20'sinde %93" width="100%">
</picture>

<p>KairoMesh'in kaynak kodu denetime açıktır; kullanımı lisansa bağlıdır ve 112'nin yerine geçmez. Kurumlar ve iş birlikleri için: <a href="https://kairodynedynamics.com/kurumlar">kairodynedynamics.com/kurumlar</a> · <a href="mailto:emre@kairodynedynamics.com">emre@kairodynedynamics.com</a></p>

</details>
