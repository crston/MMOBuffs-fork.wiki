<html>
<body>
<!--StartFragment--><h1 data-start="210" data-end="223">📘 Overview</h1>
<p data-start="225" data-end="358"><strong data-start="225" data-end="237">MMOBuffs</strong> is a high-performance status effect system for Minecraft servers.<br data-start="303" data-end="306">
It provides customizable <strong data-start="331" data-end="352">buffs and debuffs</strong> with:</p>
<ul data-start="360" data-end="661">
<li data-start="360" data-end="381">
<p data-start="362" data-end="381">Stacking behavior</p>
</li>
<li data-start="382" data-end="413">
<p data-start="384" data-end="413">Timed or permanent duration</p>
</li>
<li data-start="414" data-end="474">
<p data-start="416" data-end="474">Stat modifiers (MythicLib, AureliumSkills, custom stats)</p>
</li>
<li data-start="475" data-end="515">
<p data-start="477" data-end="515">Icons rendered through a custom font</p>
</li>
<li data-start="516" data-end="550">
<p data-start="518" data-end="550">BossBar / ActionBar UI display</p>
</li>
<li data-start="551" data-end="581">
<p data-start="553" data-end="581">PlaceholderAPI integration</p>
</li>
<li data-start="582" data-end="630">
<p data-start="584" data-end="630">Combat-based triggers (attack, hurt, combat)</p>
</li>
<li data-start="631" data-end="661">
<p data-start="633" data-end="661">On-the-fly stat buffs (Fork)</p>
</li>
</ul>
<p data-start="663" data-end="704">These effects are defined in simple YAML:</p>
<pre class="overflow-visible!" data-start="706" data-end="849"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">strong:</span></span><span>
  </span><span><span class="hljs-attr">display-name:</span></span><span> </span><span><span class="hljs-string">"Strong"</span></span><span>
  </span><span><span class="hljs-attr">max-stacks:</span></span><span> </span><span><span class="hljs-number">4</span></span><span>
  </span><span><span class="hljs-attr">stack-type:</span></span><span> </span><span><span class="hljs-string">NORMAL</span></span><span>
  </span><span><span class="hljs-attr">stats:</span></span><span>
    </span><span><span class="hljs-attr">mythiclib:defense:</span></span><span> </span><span><span class="hljs-number">10</span></span><span>
    </span><span><span class="hljs-attr">mythiclib:max_health:</span></span><span> </span><span><span class="hljs-number">2</span></span><span>
</span></span></code></div></div></pre>
<p data-start="851" data-end="937">MMOBuffs powers RPG systems, advanced stat mechanics, and dynamic buff visualizations.</p>
<hr data-start="939" data-end="942">
<h1 data-start="944" data-end="966">🎯 Core Capabilities</h1>
<ul data-start="968" data-end="1276">
<li data-start="968" data-end="1009">
<p data-start="970" data-end="1009">Fully customizable effect definitions</p>
</li>
<li data-start="1010" data-end="1062">
<p data-start="1012" data-end="1062">Stat integration with MythicLib &amp; AureliumSkills</p>
</li>
<li data-start="1063" data-end="1091">
<p data-start="1065" data-end="1091">Six official stack types</p>
</li>
<li data-start="1092" data-end="1128">
<p data-start="1094" data-end="1128">Clean visual UI with glyph icons</p>
</li>
<li data-start="1129" data-end="1170">
<p data-start="1131" data-end="1170">Temporary or permanent effect support</p>
</li>
<li data-start="1171" data-end="1218">
<p data-start="1173" data-end="1218">Dynamic “instant” stat buff creation (Fork)</p>
</li>
<li data-start="1219" data-end="1276">
<p data-start="1221" data-end="1276">PlaceholderAPI compatibility for HUDs and scoreboards</p>
</li>
</ul>
<hr data-start="1278" data-end="1281">
<h1 data-start="1283" data-end="1302">📦 File Structure</h1>
<p data-start="1304" data-end="1329">After running the plugin:</p>
<pre class="overflow-visible!" data-start="1331" data-end="1443"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>/plugins/MMOBuffs/
 ├─ config.yml
 ├─ effects.yml
 ├─ lang/
 ├─ fonts/
 └─ data/             </span><span><span class="hljs-comment"># Fork only</span></span><span>
</span></span></code></div></div></pre>
<p data-start="1445" data-end="1619"><strong data-start="1445" data-end="1459">config.yml</strong> — global settings<br data-start="1477" data-end="1480">
<strong data-start="1480" data-end="1495">effects.yml</strong> — effect definitions<br data-start="1516" data-end="1519">
<strong data-start="1519" data-end="1528">lang/</strong> — messages<br data-start="1539" data-end="1542">
<strong data-start="1542" data-end="1552">fonts/</strong> — custom font glyphs<br data-start="1573" data-end="1576">
<strong data-start="1576" data-end="1585">data/</strong> — permanent effect storage (Fork)</p>
<hr data-start="1621" data-end="1624">
<h1 data-start="1626" data-end="1653">🧩 Effect System Overview</h1>
<p data-start="1655" data-end="1671">Effects support:</p>
<ul data-start="1673" data-end="1877">
<li data-start="1673" data-end="1707">
<p data-start="1675" data-end="1707">Names, descriptions, and icons</p>
</li>
<li data-start="1708" data-end="1735">
<p data-start="1710" data-end="1735">Stat gains &amp; reductions</p>
</li>
<li data-start="1736" data-end="1765">
<p data-start="1738" data-end="1765">Stacking and timing rules</p>
</li>
<li data-start="1766" data-end="1798">
<p data-start="1768" data-end="1798">BossBar/ActionBar formatting</p>
</li>
<li data-start="1799" data-end="1825">
<p data-start="1801" data-end="1825">Event-based activation</p>
</li>
<li data-start="1826" data-end="1855">
<p data-start="1828" data-end="1855">PlaceholderAPI visibility</p>
</li>
<li data-start="1856" data-end="1877">
<p data-start="1858" data-end="1877">Permanent storage</p>
</li>
</ul>
<p data-start="1879" data-end="1903">Each effect can control:</p>
<ul data-start="1905" data-end="2021">
<li data-start="1905" data-end="1926">
<p data-start="1907" data-end="1926">how long it lasts</p>
</li>
<li data-start="1927" data-end="1944">
<p data-start="1929" data-end="1944">how it stacks</p>
</li>
<li data-start="1945" data-end="1963">
<p data-start="1947" data-end="1963">how it appears</p>
</li>
<li data-start="1964" data-end="1990">
<p data-start="1966" data-end="1990">what stats it modifies</p>
</li>
<li data-start="1991" data-end="2021">
<p data-start="1993" data-end="2021">what triggers it reacts to</p>
</li>
</ul>
<p data-start="2023" data-end="2091">All powered by a lightweight engine designed for RPG-style gameplay.</p>
<hr data-start="2093" data-end="2096">
<h1 data-start="2098" data-end="2113">📄 Wiki Index</h1>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Page | Description
-- | --
Overview (Home) | You are here.
effects.yml | How to define effects: names, stats, icons, stack rules.
config.yml | Global options: resource pack, font, bossbar, sorting, handler.
Stack Types | NORMAL, CASCADING, TIMESTACK, ATTACK, HURT, COMBAT.
Commands | give, permanent, clear, list, stack, time, reload, -s.
Stats & Handlers | MythicLib / AureliumSkills syntax, percentages.
Resource Pack System | Glyph icons, custom fonts, unicode usage.
PlaceholderAPI | Duration, stacks, icons, lists, effect checks.
Permanent Effects | Storage, removal, cross-server persistence.
Developer API (Optional) | Hooks, listeners, integration.

</div></div>
<hr data-start="2813" data-end="2816">
<h1 data-start="2818" data-end="2841">⚠ Notes &amp; Limitations</h1>
<ul data-start="2843" data-end="3091">
<li data-start="2843" data-end="2894">
<p data-start="2845" data-end="2894">A resource pack is required for icon rendering.</p>
</li>
<li data-start="2895" data-end="2962">
<p data-start="2897" data-end="2962">MythicLib or AureliumSkills must be installed for stat systems.</p>
</li>
<li data-start="2963" data-end="3033">
<p data-start="2965" data-end="3033">Permanent effects require the Fork version for persistent storage.</p>
</li>
<li data-start="3034" data-end="3091">
<p data-start="3036" data-end="3091">YAML formatting must follow strict indentation rules.</p>
</li>
</ul>
<hr data-start="3093" data-end="3096">
<h1 data-start="3098" data-end="3109">✔ Summary</h1>
<p data-start="3111" data-end="3137">MMOBuffs enables powerful:</p>
<ul data-start="3139" data-end="3248">
<li data-start="3139" data-end="3156">
<p data-start="3141" data-end="3156">custom buffs,</p>
</li>
<li data-start="3157" data-end="3176">
<p data-start="3159" data-end="3176">visual effects,</p>
</li>
<li data-start="3177" data-end="3200">
<p data-start="3179" data-end="3200">stat modifications,</p>
</li>
<li data-start="3201" data-end="3225">
<p data-start="3203" data-end="3225">combat interactions,</p>
</li>
<li data-start="3226" data-end="3248">
<p data-start="3228" data-end="3248">and HUD integration.</p>
</li>
</ul>
<p data-start="3250" data-end="3377">This wiki restores all lost documentation and serves as a complete reference for both original and fork versions of the plugin.</p><!--EndFragment-->
</body>
</html>