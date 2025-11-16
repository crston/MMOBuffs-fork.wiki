<html>
<body>
<!--StartFragment--><h1 data-start="178" data-end="191">📘 Overview</h1>
<p data-start="193" data-end="341"><strong data-start="193" data-end="205">MMOBuffs</strong> is a high-performance <strong data-start="228" data-end="254">buff and debuff system</strong> for Minecraft servers.<br data-start="277" data-end="280">
It provides a flexible way to create <strong data-start="317" data-end="335">custom effects</strong> with:</p>
<ul data-start="343" data-end="603">
<li data-start="343" data-end="364">
<p data-start="345" data-end="364">Stacking behavior</p>
</li>
<li data-start="365" data-end="396">
<p data-start="367" data-end="396">Timed or permanent duration</p>
</li>
<li data-start="397" data-end="457">
<p data-start="399" data-end="457">Stat modifiers (MythicLib, AureliumSkills, custom stats)</p>
</li>
<li data-start="458" data-end="492">
<p data-start="460" data-end="492">Icon-based UI via custom fonts</p>
</li>
<li data-start="493" data-end="525">
<p data-start="495" data-end="525">BossBar / ActionBar displays</p>
</li>
<li data-start="526" data-end="556">
<p data-start="528" data-end="556">PlaceholderAPI integration</p>
</li>
<li data-start="557" data-end="603">
<p data-start="559" data-end="603">Combat event triggers (attack, hurt, combat)</p>
</li>
</ul>
<p data-start="605" data-end="647">Effects are defined in a simple YAML file:</p>
<pre class="overflow-visible!" data-start="649" data-end="792"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">strong:</span></span><span>
  </span><span><span class="hljs-attr">display-name:</span></span><span> </span><span><span class="hljs-string">"Strong"</span></span><span>
  </span><span><span class="hljs-attr">max-stacks:</span></span><span> </span><span><span class="hljs-number">4</span></span><span>
  </span><span><span class="hljs-attr">stack-type:</span></span><span> </span><span><span class="hljs-string">NORMAL</span></span><span>
  </span><span><span class="hljs-attr">stats:</span></span><span>
    </span><span><span class="hljs-attr">mythiclib:defense:</span></span><span> </span><span><span class="hljs-number">10</span></span><span>
    </span><span><span class="hljs-attr">mythiclib:max_health:</span></span><span> </span><span><span class="hljs-number">2</span></span><span>
</span></span></code></div></div></pre>
<p data-start="794" data-end="913">This system allows servers to build RPG-style mechanics, scaling effects, combo-based buffs, and advanced stat systems.</p>
<hr data-start="915" data-end="918">
<h1 data-start="920" data-end="937">🚀 Key Features</h1>
<h3 data-start="939" data-end="969">✔ Fully Custom Buff System</h3>
<p data-start="970" data-end="1064">Define effect names, stats, icons, stack rules, duration, event triggers, and text formatting.</p>
<h3 data-start="1066" data-end="1095">✔ Stat System Integration</h3>
<p data-start="1096" data-end="1107">Works with:</p>
<ul data-start="1108" data-end="1176">
<li data-start="1108" data-end="1123">
<p data-start="1110" data-end="1123"><strong data-start="1110" data-end="1123">MythicLib</strong></p>
</li>
<li data-start="1124" data-end="1144">
<p data-start="1126" data-end="1144"><strong data-start="1126" data-end="1144">AureliumSkills</strong></p>
</li>
<li data-start="1145" data-end="1176">
<p data-start="1147" data-end="1176">Custom stat attributes (Fork)</p>
</li>
</ul>
<h3 data-start="1178" data-end="1208">✔ Multiple Stack Behaviors</h3>
<p data-start="1209" data-end="1311">Supports the six official stack types:<br>
<code data-start="1248" data-end="1256">NORMAL</code>, <code data-start="1258" data-end="1269">CASCADING</code>, <code data-start="1271" data-end="1282">TIMESTACK</code>, <code data-start="1284" data-end="1292">ATTACK</code>, <code data-start="1294" data-end="1300">HURT</code>, <code data-start="1302" data-end="1310">COMBAT</code>.</p>
<h3 data-start="1313" data-end="1348">✔ Permanent &amp; Temporary Effects</h3>
<p data-start="1349" data-end="1419">Apply effects permanently or for a duration using commands or configs.</p>
<h3 data-start="1421" data-end="1444">✔ Modern UI Display</h3>
<p data-start="1445" data-end="1546">Effects can appear in the BossBar or ActionBar using a glyph-based icon system through a custom font.</p>
<h3 data-start="1548" data-end="1587">✔ On-The-Fly Stat Buffs (Fork Only)</h3>
<p data-start="1588" data-end="1629">Create buff effects without editing YAML:</p>
<pre class="overflow-visible!" data-start="1631" data-end="1684"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>/mmobuff give Varus attack_damage 5 ADD 10 -s
</span></span></code></div></div></pre>
<h3 data-start="1686" data-end="1714">✔ PlaceholderAPI Support</h3>
<p data-start="1715" data-end="1788">Display icons, durations, stack counts, and more in scoreboards and HUDs.</p>
<hr data-start="1790" data-end="1793">
<h1 data-start="1795" data-end="1814">📦 File Structure</h1>
<p data-start="1816" data-end="1841">After running the plugin:</p>
<pre class="overflow-visible!" data-start="1843" data-end="1959"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>/plugins/MMOBuffs/
 ├─ config.yml
 ├─ effects.yml
 ├─ lang/
 ├─ fonts/
 └─ data/               </span><span><span class="hljs-comment"># (Fork only)</span></span><span>
</span></span></code></div></div></pre>
<ul data-start="1961" data-end="2170">
<li data-start="1961" data-end="2004">
<p data-start="1963" data-end="2004"><strong data-start="1963" data-end="1977">config.yml</strong> — Global plugin settings</p>
</li>
<li data-start="2005" data-end="2049">
<p data-start="2007" data-end="2049"><strong data-start="2007" data-end="2022">effects.yml</strong> — All effect definitions</p>
</li>
<li data-start="2050" data-end="2079">
<p data-start="2052" data-end="2079"><strong data-start="2052" data-end="2061">lang/</strong> — Message files</p>
</li>
<li data-start="2080" data-end="2124">
<p data-start="2082" data-end="2124"><strong data-start="2082" data-end="2092">fonts/</strong> — Custom font for glyph icons</p>
</li>
<li data-start="2125" data-end="2170">
<p data-start="2127" data-end="2170"><strong data-start="2127" data-end="2136">data/</strong> — Permanent effect storage (Fork)</p>
</li>
</ul>
<hr data-start="2172" data-end="2175">
<h1 data-start="2177" data-end="2192">📄 Wiki Index</h1>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Page | Description
-- | --
1. Overview (Home) | You are here
2. effects.yml — Effect Definitions | Syntax for defining effects, stats, icons, stacks
3. config.yml — Global Settings | Resource pack config, bossbar display, sorting
4. Stack Types | NORMAL, CASCADING, TIMESTACK, ATTACK, HURT, COMBAT
5. Commands | give, permanent, clear, list, stack, time, reload
6. Stats & Handlers | MythicLib, AureliumSkills, default handler
7. Resource Pack / Icons System | Glyphs, fonts, unicode ranges, icon usage
8. PlaceholderAPI Support | Duration, stacks, icons, lists, active checks
9. Permanent Effects | Storage, behavior, management
10. Developer API (Optional) | Listeners, integration tips

</div></div>
<hr data-start="2983" data-end="2986">
<h1 data-start="2988" data-end="2999">✔ Summary</h1>
<p data-start="3001" data-end="3035">MMOBuffs enables servers to build:</p>
<ul data-start="3037" data-end="3240">
<li data-start="3037" data-end="3064">
<p data-start="3039" data-end="3064">custom RPG buff systems</p>
</li>
<li data-start="3065" data-end="3090">
<p data-start="3067" data-end="3090">scalable stat effects</p>
</li>
<li data-start="3091" data-end="3110">
<p data-start="3093" data-end="3110">clean visual UI</p>
</li>
<li data-start="3111" data-end="3156">
<p data-start="3113" data-end="3156">advanced event-triggered combat mechanics</p>
</li>
<li data-start="3157" data-end="3200">
<p data-start="3159" data-end="3200">dynamic stat or attribute modifications</p>
</li>
<li data-start="3201" data-end="3240">
<p data-start="3203" data-end="3240">detailed HUD/scoreboard integration</p>
</li>
</ul>
<p data-start="3242" data-end="3359">This wiki fully documents every feature of the plugin and its modern forks, restoring all missing official materials.</p>
<!--EndFragment-->
</body>
</html>