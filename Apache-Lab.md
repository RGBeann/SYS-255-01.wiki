<html>
<body>
<!--StartFragment--><h1 data-start="418" data-end="455"> Apache config Lab </h1>
<p data-start="456" data-end="642"><strong data-start="456" data-end="470">Lab Title:</strong> Linux Domain Integration and Apache Configuration<br data-start="520" data-end="523">
<strong data-start="548" data-end="557">Date:</strong> October 2025<br data-start="570" data-end="573">
<strong data-start="573" data-end="584">System:</strong> Rocky Linux 9.5 (<code data-start="602" data-end="614">web01-bran</code>)<br data-start="615" data-end="618">
<strong data-start="618" data-end="629">Domain:</strong> bran.local</p>
<hr data-start="644" data-end="647">
<h2 data-start="649" data-end="664">🧩 Objective</h2>
<p data-start="666" data-end="1065">The objective of this lab was to install and configure the Apache web server on a Rocky Linux host, verify PHP functionality, and successfully join the Linux system to an Active Directory (AD) domain managed by Windows Server 2022.<br data-start="897" data-end="900">
This included verifying DNS functionality, configuring realm membership, troubleshooting Kerberos authentication errors, and testing SSH logins using AD credentials.</p>
🌐 Network Information

Domain Controller (AD02-BRAN)

Role: Active Directory / DNS / DHCP Server

IP: 10.0.5.6

OS: Windows Server 2022

Web Server (WEB01-BRAN)

Role: Apache / PHP / Domain Client

IP: 10.0.5.4

OS: Rocky Linux 9.5

File Server (FS01-BRAN)

Role: Network File Storage

IP: 10.0.5.8

OS: Windows Server 2022

Workstation (WKS02-BRAN)

Role: Windows 10 Client for SSH and Domain Testing

IP: 10.0.5.150

OS: Windows 10

DHCP Server (DHCP02-BRAN)

Role: Backup DHCP / Secondary DNS

IP: 10.0.5.5

OS: Windows Server 2022

Domain: bran.local
Realm (Kerberos): BRAN.LOCAL
Primary DNS Server: 10.0.5.6

</div></div>
<p data-start="1475" data-end="1561"><strong data-start="1475" data-end="1486">Domain:</strong> bran.local<br data-start="1497" data-end="1500">
<strong data-start="1500" data-end="1521">Realm (Kerberos):</strong> BRAN.LOCAL<br data-start="1532" data-end="1535">
<strong data-start="1535" data-end="1550">DNS Server:</strong> 10.0.5.6</p>
<hr data-start="1563" data-end="1566">
<h2 data-start="1568" data-end="1583">🧠 Procedure</h2>
<h3 data-start="1585" data-end="1626">Phase 1: Install and Configure Apache</h3>
<ol data-start="1628" data-end="2215">
<li data-start="1628" data-end="1785">
<p data-start="1631" data-end="1677">Updated and installed the Apache web server.</p>
<ul data-start="1682" data-end="1785">
<li data-start="1682" data-end="1785">
<p data-start="1684" data-end="1701">Command sequence:</p>
<ul data-start="1710" data-end="1785">
<li data-start="1710" data-end="1739">
<p data-start="1712" data-end="1739"><code data-start="1712" data-end="1739">sudo dnf install httpd -y</code></p>
</li>
<li data-start="1748" data-end="1785">
<p data-start="1750" data-end="1785"><code data-start="1750" data-end="1785">sudo systemctl enable --now httpd</code></p>
</li>
</ul>
</li>
</ul>
</li>
<li data-start="1787" data-end="2026">
<p data-start="1790" data-end="1848">Configured the firewall to allow HTTP and HTTPS traffic.</p>
<ul data-start="1853" data-end="2026">
<li data-start="1853" data-end="2026">
<p data-start="1855" data-end="1864">Commands:</p>
<ul data-start="1873" data-end="2026">
<li data-start="1873" data-end="1925">
<p data-start="1875" data-end="1925"><code data-start="1875" data-end="1925">sudo firewall-cmd --permanent --add-service=http</code></p>
</li>
<li data-start="1934" data-end="1987">
<p data-start="1936" data-end="1987"><code data-start="1936" data-end="1987">sudo firewall-cmd --permanent --add-service=https</code></p>
</li>
<li data-start="1996" data-end="2026">
<p data-start="1998" data-end="2026"><code data-start="1998" data-end="2026">sudo firewall-cmd --reload</code></p>
</li>
</ul>
</li>
</ul>
</li>
<li data-start="2028" data-end="2215">
<p data-start="2031" data-end="2059">Verified Apache operation.</p>
<ul data-start="2064" data-end="2215">
<li data-start="2064" data-end="2107">
<p data-start="2066" data-end="2107">Command: <code data-start="2075" data-end="2105">sudo firewall-cmd --list-all</code></p>
</li>
<li data-start="2112" data-end="2215">
<p data-start="2114" data-end="2215">Browser test: accessed <code data-start="2137" data-end="2154">http://10.0.5.4</code> to confirm the default Apache test page loaded successfully.</p>
</li>
</ul>
</li>
</ol>
<hr data-start="2217" data-end="2220">
<h3 data-start="2222" data-end="2265">Phase 2: PHP Functionality Verification</h3>
<ol data-start="2267" data-end="2814">
<li data-start="2267" data-end="2364">
<p data-start="2270" data-end="2317">Installed PHP and created a simple test page.</p>
<ul data-start="2322" data-end="2364">
<li data-start="2322" data-end="2364">
<p data-start="2324" data-end="2364">File location: <code data-start="2339" data-end="2364">/var/www/html/index.php</code></p>
</li>
</ul>
</li>
<li data-start="2366" data-end="2532">
<p data-start="2369" data-end="2382">Page content:</p>
<pre class="overflow-visible!" data-start="2387" data-end="2532"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span> </span><span><span class="hljs-meta">&lt;?php</span></span><span>
 </span><span><span class="hljs-keyword">echo</span></span><span> </span><span><span class="hljs-string">"&lt;h2&gt;HELLO SYS255&lt;/h2&gt;"</span></span><span>;
 </span><span><span class="hljs-keyword">for</span></span><span> (</span><span><span class="hljs-variable">$x</span></span><span> = </span><span><span class="hljs-number">1</span></span><span>; </span><span><span class="hljs-variable">$x</span></span><span> &lt;= </span><span><span class="hljs-number">10</span></span><span>; </span><span><span class="hljs-variable">$x</span></span><span>++) {
     </span><span><span class="hljs-keyword">echo</span></span><span> </span><span><span class="hljs-string">"X is now: <span class="hljs-subst">$x</span></span></span><span>&lt;br&gt;";
 }
 </span><span><span class="hljs-meta">?&gt;</span></span><span>
</span></span></code></div></div></pre>
</li>
<li data-start="2534" data-end="2646">
<p data-start="2537" data-end="2592">Tested syntax using <code data-start="2557" data-end="2589">php -l /var/www/html/index.php</code>.</p>
<ul data-start="2597" data-end="2646">
<li data-start="2597" data-end="2646">
<p data-start="2599" data-end="2646">Output confirmed “No syntax errors detected.”</p>
</li>
</ul>
</li>
<li data-start="2648" data-end="2814">
<p data-start="2651" data-end="2719">Verified by accessing <code data-start="2673" data-end="2703">http://web01-bran.bran.local</code> in a browser.</p>
<ul data-start="2724" data-end="2814">
<li data-start="2724" data-end="2814">
<p data-start="2726" data-end="2814">The PHP script displayed the message “HELLO SYS255” followed by an incrementing counter.</p>
</li>
</ul>
</li>
</ol>
<hr data-start="2816" data-end="2819">
<h3 data-start="2821" data-end="2857">Phase 3: Domain Join Preparation</h3>
<ol data-start="2859" data-end="3266">
<li data-start="2859" data-end="3001">
<p data-start="2862" data-end="2912">Installed necessary packages for AD integration.</p>
<ul data-start="2917" data-end="3001">
<li data-start="2917" data-end="3001">
<p data-start="2919" data-end="3001"><code data-start="2919" data-end="3001">sudo dnf install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd adcli</code></p>
</li>
</ul>
</li>
<li data-start="3003" data-end="3086">
<p data-start="3006" data-end="3038">Ensured services were enabled.</p>
<ul data-start="3043" data-end="3086">
<li data-start="3043" data-end="3086">
<p data-start="3045" data-end="3086"><code data-start="3045" data-end="3086">sudo systemctl enable --now realmd sssd</code></p>
</li>
</ul>
</li>
<li data-start="3088" data-end="3266">
<p data-start="3091" data-end="3133">Verified hostname and DNS configuration.</p>
<ul data-start="3138" data-end="3266">
<li data-start="3138" data-end="3221">
<p data-start="3140" data-end="3221">Checked <code data-start="3148" data-end="3166">/etc/resolv.conf</code> to ensure the AD DNS server (<code data-start="3196" data-end="3206">10.0.5.6</code>) was listed.</p>
</li>
<li data-start="3226" data-end="3266">
<p data-start="3228" data-end="3266">Confirmed hostname with <code data-start="3252" data-end="3265">hostnamectl</code>.</p>
</li>
</ul>
</li>
</ol>
<hr data-start="3268" data-end="3271">
<h3 data-start="3273" data-end="3325">Phase 4: Troubleshooting DNS and Realm Discovery</h3>
<ol data-start="3327" data-end="4231">
<li data-start="3327" data-end="3432">
<p data-start="3330" data-end="3432"><strong data-start="3330" data-end="3350">Initial Problem:</strong><br data-start="3350" data-end="3353">
<code data-start="3356" data-end="3432">realm: Couldn't authenticate as user: KDC reply did not match expectations</code></p>
</li>
<li data-start="3434" data-end="3590">
<p data-start="3437" data-end="3590"><strong data-start="3437" data-end="3452">Root Cause:</strong><br data-start="3452" data-end="3455">
The system was attempting to resolve the incorrect domain controller hostname (<code data-start="3537" data-end="3554">ad02.bran.local</code> instead of <code data-start="3566" data-end="3588">ad02-bran.bran.local</code>).</p>
</li>
<li data-start="3592" data-end="3809">
<p data-start="3595" data-end="3621"><strong data-start="3595" data-end="3621">Diagnostics Performed:</strong></p>
<ul data-start="3625" data-end="3809">
<li data-start="3625" data-end="3704">
<p data-start="3627" data-end="3704">Used <code data-start="3632" data-end="3664">nslookup ad02-bra​n.bran.local</code> to confirm the correct IP (10.0.5.6).</p>
</li>
<li data-start="3708" data-end="3809">
<p data-start="3710" data-end="3809">Verified SRV records under <code data-start="3737" data-end="3753">_kerberos._tcp</code> and <code data-start="3758" data-end="3770">_ldap._tcp</code> zones in DNS Manager on the AD server.</p>
</li>
</ul>
</li>
<li data-start="3811" data-end="4039">
<p data-start="3814" data-end="3842"><strong data-start="3814" data-end="3842">Corrections Implemented:</strong></p>
<ul data-start="3846" data-end="4039">
<li data-start="3846" data-end="3957">
<p data-start="3848" data-end="3903">Added an entry to <code data-start="3866" data-end="3878">/etc/hosts</code> for hostname resolution:</p>
<ul data-start="3912" data-end="3957">
<li data-start="3912" data-end="3957">
<p data-start="3914" data-end="3957"><code data-start="3914" data-end="3957">10.0.5.4 web01-bran.bran.local web01-bran</code></p>
</li>
</ul>
</li>
<li data-start="3961" data-end="4039">
<p data-start="3963" data-end="4001">Verified proper realm discovery using:</p>
<ul data-start="4010" data-end="4039">
<li data-start="4010" data-end="4039">
<p data-start="4012" data-end="4039"><code data-start="4012" data-end="4039">realm discover bran.local</code></p>
</li>
</ul>
</li>
</ul>
</li>
<li data-start="4041" data-end="4231">
<p data-start="4044" data-end="4231"><strong data-start="4044" data-end="4076">Successful Discovery Output:</strong><br>
bran.local<br data-start="4095" data-end="4098">
type: kerberos<br data-start="4120" data-end="4123">
realm-name: BRAN.LOCAL<br data-start="4153" data-end="4156">
server-software: active-directory<br data-start="4197" data-end="4200">
client-software: sssd</p>
</li>
</ol>
<hr data-start="4233" data-end="4236">
<h3 data-start="4238" data-end="4269">Phase 5: Joining the Domain</h3>
<ol data-start="4271" data-end="4812">
<li data-start="4271" data-end="4408">
<p data-start="4274" data-end="4408">Executed the domain join command using administrative credentials:<br>
sudo realm join --user=<a data-start="4372" data-end="4397" class="decorated-link cursor-pointer" rel="noopener">BRAN.JAMES-ADM@BRAN.LOCAL<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a> bran.local</p>
</li>
<li data-start="4410" data-end="4459">
<p data-start="4413" data-end="4459">Verified domain membership:<br>
realm list</p>
</li>
<li data-start="4461" data-end="4666">
<p data-start="4464" data-end="4666">Successful configuration output confirmed:<br>
bran.local<br data-start="4525" data-end="4528">
type: kerberos<br data-start="4550" data-end="4553">
configured: kerberos-member<br data-start="4588" data-end="4591">
server-software: active-directory<br data-start="4632" data-end="4635">
client-software: sssd</p>
</li>
<li data-start="4668" data-end="4812">
<p data-start="4671" data-end="4812">Enabled automatic home directory creation:<br>
sudo authselect select sssd with-mkhomedir --force<br data-start="4772" data-end="4775">
sudo systemctl restart sssd</p>
</li>
</ol>
<hr data-start="4814" data-end="4817">
<h3 data-start="4819" data-end="4861">Phase 6: Testing Domain Authentication</h3>
<ol data-start="4863" data-end="5218">
<li data-start="4863" data-end="4965">
<p data-start="4866" data-end="4965">From a Windows host or AD server, initiated an SSH session:<br>
ssh <a data-start="4938" data-end="4954" class="decorated-link cursor-pointer" rel="noopener">alice@bran.local<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a>@web01-bran</p>
</li>
<li data-start="4967" data-end="5080">
<p data-start="4970" data-end="5080">Upon successful connection, verified login and directory creation:<br>
id<br data-start="5047" data-end="5050">
whoami<br data-start="5064" data-end="5067">
pwd</p>
</li>
<li data-start="5082" data-end="5218">
<p data-start="5085" data-end="5218">Example output:<br>
uid=1454010813(<a data-start="5124" data-end="5140" class="decorated-link cursor-pointer" rel="noopener">alice@bran.local<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a>)<br data-start="5141" data-end="5144">
whoami → <a data-start="5161" data-end="5177" class="decorated-link cursor-pointer" rel="noopener">alice@bran.local<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a><br data-start="5177" data-end="5180">
pwd → /home/alice@bran.local</p></li></ol><!--EndFragment-->
</body>
</html>