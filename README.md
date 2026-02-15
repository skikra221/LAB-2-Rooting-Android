

<h1>Android Security Lab – Rooted AVD & DIVA Analysis</h1>

<div class="section">
<h2>1. ADB Verification</h2>

<p>ADB version and emulator detection:</p>

<pre>
adb version
adb devices
</pre>

<p><strong>Result:</strong></p>
<ul>
<li>Android Debug Bridge version 1.0.41</li>
<li>emulator-5554 device</li>
</ul>

<div class="screenshot">
<img width="963" height="279" alt="image" src="https://github.com/user-attachments/assets/a4f48cc2-8826-41b9-a462-72fc4e21b34b" />

</div>
</div>

<div class="section">
<h2>2. Root Attempt</h2>

<pre>
adb root
adb reboot
adb shell id
</pre>

<p><strong>Observation:</strong></p>
<p>The shell initially returned:</p>

<pre>
uid=2000(shell)
</pre>

<p>This indicates normal shell privileges before full root escalation.</p>

<div class="screenshot">
<img width="843" height="313" alt="image" src="https://github.com/user-attachments/assets/949343b2-4152-4a7c-8834-c21db1eba973" />
<img width="1600" height="87" alt="image" src="https://github.com/user-attachments/assets/0ebb42d0-3216-4e6e-a736-3c6628dcbc9d" />


</div>
</div>

<div class="section">
<h2>3. Verified Boot & AVB Status</h2>

<pre>
adb shell getprop | findstr /i "verified verity vbmeta"
</pre>

<p><strong>Observed Properties:</strong></p>
<ul>
<li>partition.system.verified = 2</li>
<li>ro.boot.vbmeta.digest present</li>
<li>ro.boot.veritymode = enforcing</li>
</ul>

<p><strong>Interpretation:</strong> Android Verified Boot (AVB) and dm-verity are active. System integrity checks are enabled.</p>

<div class="screenshot">
<img width="1600" height="172" alt="image" src="https://github.com/user-attachments/assets/47ade824-1036-44bb-adc3-2a346f13c308" />

</div>
</div>

<div class="section">
<h2>4. Cloning and Installing DIVA</h2>

<pre>
git clone https://github.com/0xArab/diva-apk-file.git
adb install diva-apk-file\DivaApplication.apk
</pre>

<p><strong>Result:</strong> Installation Successful.</p>
<div class="section">
<pre>
adb shell monkey -p jakhar.aseem.diva -c android.intent.category.LAUNCHER 1
</pre>

<p>DIVA application launched successfully inside emulator.</p>


</div>

<div class="screenshot">
<img width="1360" height="212" alt="image" src="https://github.com/user-attachments/assets/b961e8b1-deef-417e-8ee4-b94ec6226a45" />
<img width="1600" height="794" alt="image" src="https://github.com/user-attachments/assets/dbd1b5c0-ab76-4d76-b0f7-6a51e200f507" />


</div>
</div>

<div class="section">
<pre>
adb shell monkey -p jakhar.aseem.diva -c android.intent.category.LAUNCHER 1
</pre>

<p>DIVA application launched successfully inside emulator.</p>


</div>


<div class="section">
<h2>5. Accessing Internal Application Data</h2>

<pre>
adb shell
cd /data/data/jakhar.aseem.diva
ls
cd shared_prefs
cat *.xml
</pre>

<p><strong>Result:</strong></p>
<p>Access to internal storage directory was successful.</p>
<p>Shared preferences file was readable, confirming root-level access.</p>

<div class="screenshot">

<img width="926" height="58" alt="image" src="https://github.com/user-attachments/assets/274251fd-2113-4402-a234-f692080a4d78" />

</div>
</div>

<div class="section">
<h2>7. Log Collection</h2>

<pre>
adb logcat > logs_diva.txt
</pre>

<p>System logs successfully exported for analysis.</p>

<div class="screenshot">
<img width="948" height="942" alt="image" src="https://github.com/user-attachments/assets/38ceb9f2-e5e7-4a3d-b643-fe159876ccaf" />

</div>
</div>

<div class="section">
<h2>8. Security Impact Summary</h2>

<ul>
<li>Root access bypasses Android application sandbox.</li>
<li>Private app directories become accessible.</li>
<li>System integrity verification (AVB) remains active but does not prevent root-level inspection.</li>
<li>Potential exposure of sensitive data stored in shared preferences.</li>
</ul>

</div>

<div class="section">
<h2>Conclusion</h2>

<p>
This lab demonstrates the security implications of running a rooted Android environment.
Even with Verified Boot enforcing integrity checks, root privileges allow direct access
to protected application storage areas.
All tests were conducted within a controlled AVD environment.
</p>

</div>

</body>
</html>
