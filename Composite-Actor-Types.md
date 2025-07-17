<html>
<body>
<!--StartFragment--><p data-start="0" data-end="263">OpenRA uses <strong data-start="24" data-end="44">composite actors</strong> in several cases — not just tanks — to allow for more complex rendering, animation, and logic. A <strong data-start="142" data-end="161">composite actor</strong> is one composed of multiple independently rendered parts, often with independent behavior or visuals.</p>
<p data-start="265" data-end="330">Here are some <strong data-start="279" data-end="299">notable examples</strong> of composite actors in OpenRA:</p>
<hr data-start="332" data-end="335">
<h2 data-start="337" data-end="380">🔧 1. <strong data-start="346" data-end="380">Turreted Tanks (Body + Turret)</strong></h2>
<p data-start="382" data-end="429"><strong data-start="382" data-end="393">Example</strong>: <code data-start="395" data-end="404">medtank</code>, <code data-start="406" data-end="412">v2rl</code>, <code data-start="414" data-end="420">artl</code> (RA mod)</p>
<ul data-start="431" data-end="600">
<li data-start="431" data-end="538">
<p data-start="433" data-end="444"><strong data-start="433" data-end="443">Traits</strong>:</p>
<ul data-start="447" data-end="538">
<li data-start="447" data-end="494">
<p data-start="449" data-end="494"><code data-start="449" data-end="461">WithFacing</code>, <code data-start="463" data-end="478">RenderSprites</code> – for tank body</p>
</li>
<li data-start="497" data-end="538">
<p data-start="499" data-end="538"><code data-start="499" data-end="509">Turreted</code>, <code data-start="511" data-end="525">TurretRender</code> – for turret</p>
</li>
</ul>
</li>
<li data-start="539" data-end="600">
<p data-start="541" data-end="600"><strong data-start="541" data-end="558">Why composite</strong>: Turret rotates independently of movement</p>
</li>
</ul>
<hr data-start="602" data-end="605">
<h2 data-start="607" data-end="647">💥 2. <strong data-start="616" data-end="647">SAM Sites (Base + Launcher)</strong></h2>
<p data-start="649" data-end="676"><strong data-start="649" data-end="660">Example</strong>: <code data-start="662" data-end="667">sam</code> (RA mod)</p>
<ul data-start="678" data-end="923">
<li data-start="678" data-end="798">
<p data-start="680" data-end="691"><strong data-start="680" data-end="690">Traits</strong>:</p>
<ul data-start="694" data-end="798">
<li data-start="694" data-end="740">
<p data-start="696" data-end="740"><code data-start="696" data-end="708">WithFacing</code>, <code data-start="710" data-end="725">RenderSprites</code> – for the base</p>
</li>
<li data-start="743" data-end="798">
<p data-start="745" data-end="798"><code data-start="745" data-end="755">Turreted</code>, <code data-start="757" data-end="771">TurretRender</code> – for the missile launcher</p>
</li>
</ul>
</li>
<li data-start="799" data-end="857">
<p data-start="801" data-end="857"><strong data-start="801" data-end="814">Animation</strong>: Launcher raises/rotates to track aircraft</p>
</li>
<li data-start="858" data-end="923">
<p data-start="860" data-end="923"><strong data-start="860" data-end="870">Effect</strong>: Realistic turret movement even on static structures</p>
</li>
</ul>
<hr data-start="925" data-end="928">
<h2 data-start="930" data-end="975">🚁 3. <strong data-start="939" data-end="975">Chinook Helicopter (Body + Door)</strong></h2>
<p data-start="977" data-end="1019"><strong data-start="977" data-end="988">Example</strong>: <code data-start="990" data-end="996">tran</code> (Transport helicopter)</p>
<ul data-start="1021" data-end="1279">
<li data-start="1021" data-end="1155">
<p data-start="1023" data-end="1034"><strong data-start="1023" data-end="1033">Traits</strong>:</p>
<ul data-start="1037" data-end="1155">
<li data-start="1037" data-end="1076">
<p data-start="1039" data-end="1076"><code data-start="1039" data-end="1054">RenderSprites</code> – for helicopter body</p>
</li>
<li data-start="1079" data-end="1155">
<p data-start="1081" data-end="1155"><code data-start="1081" data-end="1098">RenderableChild</code> or <code data-start="1102" data-end="1117">RenderSprites</code> with animation states – for side door</p>
</li>
</ul>
</li>
<li data-start="1156" data-end="1209">
<p data-start="1158" data-end="1209"><strong data-start="1158" data-end="1175">Why composite</strong>: Door opens when unloading troops</p>
</li>
<li data-start="1210" data-end="1279">
<p data-start="1212" data-end="1279"><strong data-start="1212" data-end="1225">Sometimes</strong>: Rotors may be animated separately in modded versions</p>
</li>
</ul>
<hr data-start="1281" data-end="1284">
<h2 data-start="1286" data-end="1340">🛠 4. <strong data-start="1295" data-end="1340">Construction Yards (Building + Crane Arm)</strong></h2>
<p data-start="1342" data-end="1388"><strong data-start="1342" data-end="1353">Example</strong>: <code data-start="1355" data-end="1363">yatech</code> (Yard Tech Center in RA)</p>
<ul data-start="1390" data-end="1589">
<li data-start="1390" data-end="1489">
<p data-start="1392" data-end="1403"><strong data-start="1392" data-end="1402">Traits</strong>:</p>
<ul data-start="1406" data-end="1489">
<li data-start="1406" data-end="1430">
<p data-start="1408" data-end="1430"><code data-start="1408" data-end="1423">RenderSprites</code> – base</p>
</li>
<li data-start="1433" data-end="1489">
<p data-start="1435" data-end="1489"><code data-start="1435" data-end="1452">RenderableChild</code> – crane arm, animated when producing</p>
</li>
</ul>
</li>
<li data-start="1490" data-end="1589">
<p data-start="1492" data-end="1589"><strong data-start="1492" data-end="1509">Why composite</strong>: To animate just part of the building independently (like a rotating crane arm)</p>
</li>
</ul>
<hr data-start="1591" data-end="1594">
<h2 data-start="1596" data-end="1645">🚀 5. <strong data-start="1605" data-end="1645">Missile Silos (Silo + Missile Hatch)</strong></h2>
<p data-start="1647" data-end="1681"><strong data-start="1647" data-end="1658">Example</strong>: <code data-start="1660" data-end="1666">mslo</code> (RA nuke silo)</p>
<ul data-start="1683" data-end="1854">
<li data-start="1683" data-end="1798">
<p data-start="1685" data-end="1696"><strong data-start="1685" data-end="1695">Traits</strong>:</p>
<ul data-start="1699" data-end="1798">
<li data-start="1699" data-end="1735">
<p data-start="1701" data-end="1735"><code data-start="1701" data-end="1716">RenderSprites</code> – for the building</p>
</li>
<li data-start="1738" data-end="1798">
<p data-start="1740" data-end="1798"><code data-start="1740" data-end="1757">RenderableChild</code>, <code data-start="1759" data-end="1770">Animation</code> – for missile hatch opening</p>
</li>
</ul>
</li>
<li data-start="1799" data-end="1854">
<p data-start="1801" data-end="1854"><strong data-start="1801" data-end="1818">Why composite</strong>: Hatch opens during launch sequence</p>
</li>
</ul>
<hr data-start="1856" data-end="1859">
<h2 data-start="1861" data-end="1909">🧱 6. <strong data-start="1870" data-end="1909">Gap Generator (Base + Pulse Effect)</strong></h2>
<p data-start="1911" data-end="1934"><strong data-start="1911" data-end="1922">Example</strong>: <code data-start="1924" data-end="1929">gap</code> (RA)</p>
<ul data-start="1936" data-end="2121">
<li data-start="1936" data-end="2054">
<p data-start="1938" data-end="1949"><strong data-start="1938" data-end="1948">Traits</strong>:</p>
<ul data-start="1952" data-end="2054">
<li data-start="1952" data-end="1986">
<p data-start="1954" data-end="1986"><code data-start="1954" data-end="1969">RenderSprites</code> – base structure</p>
</li>
<li data-start="1989" data-end="2054">
<p data-start="1991" data-end="2054"><code data-start="1991" data-end="2008">RenderableChild</code> or special animation – pulsing overlay effect</p>
</li>
</ul>
</li>
<li data-start="2055" data-end="2121">
<p data-start="2057" data-end="2121"><strong data-start="2057" data-end="2074">Why composite</strong>: Constant visual effect rendered independently</p>
</li>
</ul>
<hr data-start="2123" data-end="2126">
<h2 data-start="2128" data-end="2174">🔲 7. <strong data-start="2137" data-end="2174">Mobile Construction Vehicle (MCV)</strong></h2>
<p data-start="2176" data-end="2199"><strong data-start="2176" data-end="2187">Example</strong>: <code data-start="2189" data-end="2194">mcv</code> (RA)</p>
<ul data-start="2201" data-end="2444">
<li data-start="2201" data-end="2362">
<p data-start="2203" data-end="2214"><strong data-start="2203" data-end="2213">Traits</strong>:</p>
<ul data-start="2217" data-end="2362">
<li data-start="2217" data-end="2279">
<p data-start="2219" data-end="2279"><code data-start="2219" data-end="2238">TransformOnDeploy</code> – turns from mobile unit into a building</p>
</li>
<li data-start="2282" data-end="2314">
<p data-start="2284" data-end="2314"><code data-start="2284" data-end="2299">RenderSprites</code> – mobile state</p>
</li>
<li data-start="2317" data-end="2362">
<p data-start="2319" data-end="2362">Deployment state might have different parts</p>
</li>
</ul>
</li>
<li data-start="2363" data-end="2444">
<p data-start="2365" data-end="2444"><strong data-start="2365" data-end="2378">Composite</strong>: If modded, MCVs can show folding animations using multiple parts</p>
</li>
</ul>
<hr data-start="2446" data-end="2449">
<h2 data-start="2451" data-end="2515">🎭 8. <strong data-start="2460" data-end="2515">Modded Units with Add-Ons (Shields, Rotors, Drones)</strong></h2>
<p data-start="2517" data-end="2596">In community mods or Tiberian Sun-inspired mods, composite actors are used for:</p>
<ul data-start="2597" data-end="2736">
<li data-start="2597" data-end="2617">
<p data-start="2599" data-end="2617"><strong data-start="2599" data-end="2617">Energy shields</strong></p>
</li>
<li data-start="2618" data-end="2643">
<p data-start="2620" data-end="2643"><strong data-start="2620" data-end="2643">Hover fans / rotors</strong></p>
</li>
<li data-start="2644" data-end="2676">
<p data-start="2646" data-end="2676"><strong data-start="2646" data-end="2676">Turrets mounted on walkers</strong></p>
</li>
<li data-start="2677" data-end="2736">
<p data-start="2679" data-end="2736"><strong data-start="2679" data-end="2736">Deployable units with parts that animate during setup</strong></p>
</li>
</ul>
<hr data-start="2738" data-end="2741">
<h2 data-start="2743" data-end="2780">📦 How Are Composite Actors Built?</h2>


<!--StartFragment--><p data-start="2782" data-end="2804">Traits often involved:</p>

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/shenj/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/shenj/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<body link="#467886" vlink="#96607D">


RenderSprites | Main body rendering
-- | --
TurretRender | Renders a turret that rotates   independently
RenderableChild | Renders an attached component   (e.g., arm, door)
Turreted | Controls turret rotation
WithFacing | Controls actor's body facing
Animation | Plays frame sequences   (e.g., opening doors)



</body>

</html>


</div></div><!--EndFragment-->

✅ Summary of Composite Actor Types

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/shenj/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/shenj/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<body link="#467886" vlink="#96607D">


Actor Type | Example | Composite   Parts
-- | -- | --
Tank | medtank | Body + turret
SAM Site | sam | Base + rotating launcher
Transport Helicopter | tran | Body + door (or   rotor)
Construction Yard | yatech | Base + crane arm
Missile Silo | mslo | Base + missile   hatch
Gap Generator | gap | Base + pulse effect
Modded Hovercraft | Custom | Hull   + rotor + shadow



</body>

</html>

</body>
</html>