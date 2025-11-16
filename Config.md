<html>
<body>
<!--StartFragment--><h1 data-start="136" data-end="149">📘 Overview</h1>
<p data-start="151" data-end="280"><strong data-start="151" data-end="163">MMOBuffs</strong> is a high-performance status effect system for Minecraft servers.<br data-start="229" data-end="232">
It provides customizable buffs and debuffs with:</p>
<ul data-start="282" data-end="583">
<li data-start="282" data-end="303">
<p data-start="284" data-end="303">Stacking behavior</p>
</li>
<li data-start="304" data-end="335">
<p data-start="306" data-end="335">Timed or permanent duration</p>
</li>
<li data-start="336" data-end="396">
<p data-start="338" data-end="396">Stat modifiers (MythicLib, AureliumSkills, custom stats)</p>
</li>
<li data-start="397" data-end="437">
<p data-start="399" data-end="437">Icons rendered through a custom font</p>
</li>
<li data-start="438" data-end="472">
<p data-start="440" data-end="472">BossBar / ActionBar UI display</p>
</li>
<li data-start="473" data-end="503">
<p data-start="475" data-end="503">PlaceholderAPI integration</p>
</li>
<li data-start="504" data-end="552">
<p data-start="506" data-end="552">Combat-based triggers (attack, hurt, combat)</p>
</li>
<li data-start="553" data-end="583">
<p data-start="555" data-end="583">On-the-fly stat buffs (Fork)</p>
</li>
</ul>
<p data-start="585" data-end="626">These effects are defined in simple YAML:</p>
<pre class="overflow-visible!" data-start="628" data-end="771"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">strong:</span></span><span>
  </span><span><span class="hljs-attr">display-name:</span></span><span> </span><span><span class="hljs-string">"Strong"</span></span><span>
  </span><span><span class="hljs-attr">max-stacks:</span></span><span> </span><span><span class="hljs-number">4</span></span><span>
  </span><span><span class="hljs-attr">stack-type:</span></span><span> </span><span><span class="hljs-string">NORMAL</span></span><span>
  </span><span><span class="hljs-attr">stats:</span></span><span>
    </span><span><span class="hljs-attr">mythiclib:defense:</span></span><span> </span><span><span class="hljs-number">10</span></span><span>
    </span><span><span class="hljs-attr">mythiclib:max_health:</span></span><span> </span><span><span class="hljs-number">2</span></span><span>
</span></span></code></div></div></pre>
<p data-start="773" data-end="859">MMOBuffs powers RPG systems, advanced stat mechanics, and dynamic buff visualizations.</p>
<hr data-start="861" data-end="864">
<h1 data-start="866" data-end="888">🎯 Core Capabilities</h1>
<ul data-start="890" data-end="1198">
<li data-start="890" data-end="931">
<p data-start="892" data-end="931">Fully customizable effect definitions</p>
</li>
<li data-start="932" data-end="984">
<p data-start="934" data-end="984">Stat integration with MythicLib &amp; AureliumSkills</p>
</li>
<li data-start="985" data-end="1013">
<p data-start="987" data-end="1013">Six official stack types</p>
</li>
<li data-start="1014" data-end="1050">
<p data-start="1016" data-end="1050">Clean visual UI with glyph icons</p>
</li>
<li data-start="1051" data-end="1092">
<p data-start="1053" data-end="1092">Temporary or permanent effect support</p>
</li>
<li data-start="1093" data-end="1140">
<p data-start="1095" data-end="1140">Dynamic “instant” stat buff creation (Fork)</p>
</li>
<li data-start="1141" data-end="1198">
<p data-start="1143" data-end="1198">PlaceholderAPI compatibility for HUDs and scoreboards</p>
</li>
</ul>
<hr data-start="1200" data-end="1203">
<h1 data-start="1205" data-end="1224">📦 File Structure</h1>
<p data-start="1226" data-end="1251">After running the plugin:</p>
<pre class="overflow-visible!" data-start="1253" data-end="1365"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>/plugins/MMOBuffs/
 ├─ config.yml
 ├─ effects.yml
 ├─ lang/
 ├─ fonts/
 └─ data/             </span><span><span class="hljs-comment"># Fork only</span></span><span>
</span></span></code></div></div></pre>
<ul data-start="1367" data-end="1558">
<li data-start="1367" data-end="1403">
<p data-start="1369" data-end="1403"><strong data-start="1369" data-end="1383">config.yml</strong> — global settings</p>
</li>
<li data-start="1404" data-end="1444">
<p data-start="1406" data-end="1444"><strong data-start="1406" data-end="1421">effects.yml</strong> — effect definitions</p>
</li>
<li data-start="1445" data-end="1474">
<p data-start="1447" data-end="1474"><strong data-start="1447" data-end="1456">lang/</strong> — message files</p>
</li>
<li data-start="1475" data-end="1510">
<p data-start="1477" data-end="1510"><strong data-start="1477" data-end="1487">fonts/</strong> — custom font glyphs</p>
</li>
<li data-start="1511" data-end="1558">
<p data-start="1513" data-end="1558"><strong data-start="1513" data-end="1522">data/</strong> — permanent effect storage (Fork)</p>
</li>
</ul>
<hr data-start="1560" data-end="1563">
<h1 data-start="1565" data-end="1592">🧩 Effect System Overview</h1>
<p data-start="1594" data-end="1610">Effects support:</p>
<ul data-start="1612" data-end="1816">
<li data-start="1612" data-end="1646">
<p data-start="1614" data-end="1646">Names, descriptions, and icons</p>
</li>
<li data-start="1647" data-end="1674">
<p data-start="1649" data-end="1674">Stat gains &amp; reductions</p>
</li>
<li data-start="1675" data-end="1704">
<p data-start="1677" data-end="1704">Stacking and timing rules</p>
</li>
<li data-start="1705" data-end="1737">
<p data-start="1707" data-end="1737">BossBar/ActionBar formatting</p>
</li>
<li data-start="1738" data-end="1764">
<p data-start="1740" data-end="1764">Event-based activation</p>
</li>
<li data-start="1765" data-end="1794">
<p data-start="1767" data-end="1794">PlaceholderAPI visibility</p>
</li>
<li data-start="1795" data-end="1816">
<p data-start="1797" data-end="1816">Permanent storage</p>
</li>
</ul>
<p data-start="1818" data-end="1842">Each effect can control:</p>
<ul data-start="1844" data-end="1960">
<li data-start="1844" data-end="1865">
<p data-start="1846" data-end="1865">how long it lasts</p>
</li>
<li data-start="1866" data-end="1883">
<p data-start="1868" data-end="1883">how it stacks</p>
</li>
<li data-start="1884" data-end="1902">
<p data-start="1886" data-end="1902">how it appears</p>
</li>
<li data-start="1903" data-end="1929">
<p data-start="1905" data-end="1929">what stats it modifies</p>
</li>
<li data-start="1930" data-end="1960">
<p data-start="1932" data-end="1960">what triggers it reacts to</p>
</li>
</ul>
<p data-start="1962" data-end="2030">All powered by a lightweight engine designed for RPG-style gameplay.</p>
<hr data-start="2032" data-end="2035">
<h1 data-start="2037" data-end="2052">📄 Wiki Index</h1>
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
<hr data-start="2811" data-end="2814">
<h1 data-start="2816" data-end="2839">⚠ Notes &amp; Limitations</h1>
<ul data-start="2841" data-end="3089">
<li data-start="2841" data-end="2892">
<p data-start="2843" data-end="2892">A resource pack is required for icon rendering.</p>
</li>
<li data-start="2893" data-end="2960">
<p data-start="2895" data-end="2960">MythicLib or AureliumSkills must be installed for stat systems.</p>
</li>
<li data-start="2961" data-end="3031">
<p data-start="2963" data-end="3031">Permanent effects require the Fork version for persistent storage.</p>
</li>
<li data-start="3032" data-end="3089">
<p data-start="3034" data-end="3089">YAML formatting must follow strict indentation rules.</p>
</li>
</ul>
<hr data-start="3091" data-end="3094">
<h1 data-start="3096" data-end="3107">✔ Summary</h1>
<p data-start="3109" data-end="3135">MMOBuffs enables powerful:</p>
<ul data-start="3137" data-end="3239">
<li data-start="3137" data-end="3153">
<p data-start="3139" data-end="3153">custom buffs</p>
</li>
<li data-start="3154" data-end="3172">
<p data-start="3156" data-end="3172">visual effects</p>
</li>
<li data-start="3173" data-end="3195">
<p data-start="3175" data-end="3195">stat modifications</p>
</li>
<li data-start="3196" data-end="3219">
<p data-start="3198" data-end="3219">combat interactions</p>
</li>
<li data-start="3220" data-end="3239">
<p data-start="3222" data-end="3239">HUD integration</p>
</li>
</ul>
<p data-start="3241" data-end="3368">This wiki restores all lost documentation and serves as a complete reference for both original and fork versions of the plugin.</p>
<!--EndFragment-->
</body>
</html>