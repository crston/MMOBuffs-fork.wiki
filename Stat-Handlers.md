<html>
<body>
<!--StartFragment--><h1 data-start="275" data-end="288">📘 Overview</h1>
<p data-start="290" data-end="445">MMOBuffs modifies player stats using an external “stat handler.”<br data-start="354" data-end="357">
A stat handler is a system that defines <em data-start="397" data-end="402">how</em> stat keys work and <em data-start="422" data-end="429">where</em> they come from.</p>
<p data-start="447" data-end="467">The plugin supports:</p>
<ul data-start="469" data-end="581">
<li data-start="469" data-end="496">
<p data-start="471" data-end="496"><strong data-start="471" data-end="484">MythicLib</strong> <em data-start="485" data-end="496">(default)</em></p>
</li>
<li data-start="497" data-end="517">
<p data-start="499" data-end="517"><strong data-start="499" data-end="517">AureliumSkills</strong></p>
</li>
<li data-start="518" data-end="581">
<p data-start="520" data-end="581">Custom stat keys defined dynamically (Fork-only via commands)</p>
</li>
</ul>
<p data-start="583" data-end="696">Handlers allow effects to modify attributes such as attack damage, movement speed, defense, or skill-based stats.</p>
<p data-start="698" data-end="801">This page explains the stat-key format, value types, supported handlers, and how MMOBuffs applies them.</p>
<hr data-start="803" data-end="806">
<h1 data-start="808" data-end="837">🗂 Stat Handler Declaration</h1>
<p data-start="839" data-end="887">In <code data-start="842" data-end="854">config.yml</code>, the default handler is defined:</p>
<pre class="overflow-visible!" data-start="889" data-end="934"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">stat-handler:</span></span><span>
  </span><span><span class="hljs-attr">default:</span></span><span> </span><span><span class="hljs-string">mythiclib</span></span><span>
</span></span></code></div></div></pre>
<p data-start="936" data-end="1029">This handler is used when no prefix is provided in <code data-start="987" data-end="1000">effects.yml</code> or command-based stat buffs.</p>
<hr data-start="1031" data-end="1034">
<h1 data-start="1036" data-end="1056">🧩 Stat-Key Format</h1>
<p data-start="1058" data-end="1093">The full format of a stat entry is:</p>
<pre class="overflow-visible!" data-start="1095" data-end="1131"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>&lt;handler&gt;</span><span><span class="hljs-symbol">:&lt;stat-id&gt;</span></span><span>: &lt;value&gt;
</span></span></code></div></div></pre>
<h3 data-start="1133" data-end="1144">Example</h3>
<pre class="overflow-visible!" data-start="1146" data-end="1248"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">stats:</span></span><span>
  </span><span><span class="hljs-attr">mythiclib:defense:</span></span><span> </span><span><span class="hljs-number">10</span></span><span>
  </span><span><span class="hljs-attr">aureliumskills:strength:</span></span><span> </span><span><span class="hljs-number">5</span></span><span>
  </span><span><span class="hljs-attr">mythiclib:movement_speed:</span></span><span> </span><span><span class="hljs-number">15</span></span><span><span class="hljs-string">%</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1250" data-end="1253">
<h1 data-start="1255" data-end="1288">🟦 Handler: MythicLib (Primary)</h1>
<p data-start="1290" data-end="1396">MythicLib is the main handler used by MMOBuffs.<br data-start="1337" data-end="1340">
It provides a wide set of generic attribute-style stats.</p>
<h3 data-start="1398" data-end="1424">Common MythicLib Stats</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Stat Key | Description
-- | --
attack_damage | Flat attack damage increase
movement_speed | Flat or percentage movement speed
defense | General damage reduction
max_health | Additional max HP
attack_speed | Attack speed (percentage recommended)
armor | Armor rating
crit_chance | Critical hit chance (%)
crit_power | Critical hit multiplier (%)

</div></div>
<h3 data-start="1843" data-end="1862">Example Effects</h3>
<pre class="overflow-visible!" data-start="1864" data-end="1975"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">stats:</span></span><span>
  </span><span><span class="hljs-attr">mythiclib:attack_speed:</span></span><span> </span><span><span class="hljs-number">50</span></span><span><span class="hljs-string">%</span></span><span>
  </span><span><span class="hljs-attr">mythiclib:movement_speed:</span></span><span> </span><span><span class="hljs-number">10</span></span><span><span class="hljs-string">%</span></span><span>
  </span><span><span class="hljs-attr">mythiclib:attack_damage:</span></span><span> </span><span><span class="hljs-number">-30</span></span><span><span class="hljs-string">%</span></span><span>
</span></span></code></div></div></pre>
<p data-start="1977" data-end="2029">MythicLib supports both flat values and percentages.</p>
<hr data-start="2031" data-end="2034">
<h1 data-start="2036" data-end="2064">🟩 Handler: AureliumSkills</h1>
<p data-start="2066" data-end="2131">AureliumSkills adds stat-based modifiers related to RPG profiles.</p>
<h3 data-start="2133" data-end="2145">Example:</h3>
<pre class="overflow-visible!" data-start="2147" data-end="2222"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">stats:</span></span><span>
  </span><span><span class="hljs-attr">aureliumskills:strength:</span></span><span> </span><span><span class="hljs-number">10</span></span><span>
  </span><span><span class="hljs-attr">aureliumskills:health:</span></span><span> </span><span><span class="hljs-number">20</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2224" data-end="2245">This integrates with:</p>
<ul data-start="2247" data-end="2333">
<li data-start="2247" data-end="2259">
<p data-start="2249" data-end="2259">Strength</p>
</li>
<li data-start="2260" data-end="2270">
<p data-start="2262" data-end="2270">Health</p>
</li>
<li data-start="2271" data-end="2287">
<p data-start="2273" data-end="2287">Regeneration</p>
</li>
<li data-start="2288" data-end="2301">
<p data-start="2290" data-end="2301">Toughness</p>
</li>
<li data-start="2302" data-end="2315">
<p data-start="2304" data-end="2315">Dexterity</p>
</li>
<li data-start="2316" data-end="2326">
<p data-start="2318" data-end="2326">Wisdom</p>
</li>
<li data-start="2327" data-end="2333">
<p data-start="2329" data-end="2333">etc.</p>
</li>
</ul>
<p data-start="2335" data-end="2401">AureliumSkills bonuses apply to the player’s internal stat system.</p>
<hr data-start="2403" data-end="2406">
<h1 data-start="2408" data-end="2434">🟧 Default Handler Usage</h1>
<p data-start="2436" data-end="2509">If the handler is omitted, the default handler from <code data-start="2488" data-end="2500">config.yml</code> is used.</p>
<h3 data-start="2511" data-end="2543">Example (default: mythiclib)</h3>
<pre class="overflow-visible!" data-start="2545" data-end="2581"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">stats:</span></span><span>
  </span><span><span class="hljs-attr">attack_damage:</span></span><span> </span><span><span class="hljs-number">3</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2583" data-end="2598">Interpreted as:</p>
<pre class="overflow-visible!" data-start="2600" data-end="2634"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-section">mythiclib:attack_damage: 3</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2636" data-end="2686">This keeps effects.yml cleaner and easier to read.</p>
<hr data-start="2688" data-end="2691">
<h1 data-start="2693" data-end="2709">🟥 Value Types</h1>
<p data-start="2711" data-end="2729">MMOBuffs supports:</p>
<h3 data-start="2731" data-end="2749">✔ Flat numbers</h3>
<pre class="overflow-visible!" data-start="2750" data-end="2767"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>10
</span><span><span class="hljs-deletion">-5</span></span><span>
2.5
</span></span></code></div></div></pre>
<h3 data-start="2769" data-end="2786">✔ Percentages</h3>
<pre class="overflow-visible!" data-start="2787" data-end="2808"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-number">10</span></span><span><span class="hljs-comment">%</span></span><span>
</span><span><span class="hljs-number">-30</span></span><span><span class="hljs-comment">%</span></span><span>
</span><span><span class="hljs-number">2.5</span></span><span><span class="hljs-comment">%</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="2810" data-end="2842">✔ Multiplier-friendly values</h3>
<p data-start="2843" data-end="2871">Used in on-the-fly commands:</p>
<pre class="overflow-visible!" data-start="2873" data-end="2926"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>1.2     → multiply
</span><span><span class="hljs-deletion">-0.5    → negative scaling</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2928" data-end="2931">
<h1 data-start="2933" data-end="2958">⚙ How Stats Are Applied</h1>
<p data-start="2960" data-end="3029">Effects modify stats on a player <strong data-start="2993" data-end="3028">as long as the effect is active</strong>:</p>
<ul data-start="3031" data-end="3187">
<li data-start="3031" data-end="3079">
<p data-start="3033" data-end="3079">temporary effects → removed when they expire</p>
</li>
<li data-start="3080" data-end="3131">
<p data-start="3082" data-end="3131">permanent effects → saved in persistent storage</p>
</li>
<li data-start="3132" data-end="3187">
<p data-start="3134" data-end="3187">stacking effects → multiplied based on <code data-start="3173" data-end="3185">stack-type</code></p>
</li>
</ul>
<p data-start="3189" data-end="3241">MMOBuffs recalculates and applies stats dynamically.</p>
<hr data-start="3243" data-end="3246">
<h1 data-start="3248" data-end="3289">⚡ On-the-Fly Stat Modifiers (Fork Only)</h1>
<p data-start="3291" data-end="3411">The fork version of MMOBuffs allows applying stat modifiers directly through commands <strong data-start="3377" data-end="3410">without defining them in YAML</strong>.</p>
<h3 data-start="3413" data-end="3424">Format:</h3>
<pre class="overflow-visible!" data-start="3426" data-end="3503"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="language-xml">/mmobuff give <span class="hljs-tag">&lt;<span class="hljs-name">player</span></span></span></span><span>&gt; </span><span><span class="hljs-tag">&lt;<span class="hljs-name">stat-key</span></span></span><span>&gt; </span><span><span class="hljs-tag">&lt;<span class="hljs-name">duration</span></span></span><span>&gt; </span><span><span class="hljs-tag">&lt;<span class="hljs-name">operation</span></span></span><span>&gt; </span><span><span class="hljs-tag">&lt;<span class="hljs-name">value</span></span></span><span>&gt; [-s]
</span></span></code></div></div></pre>
<h3 data-start="3505" data-end="3530">Supported operations:</h3>
<ul data-start="3532" data-end="3560">
<li data-start="3532" data-end="3539">
<p data-start="3534" data-end="3539"><code data-start="3534" data-end="3539">ADD</code></p>
</li>
<li data-start="3540" data-end="3552">
<p data-start="3542" data-end="3552"><code data-start="3542" data-end="3552">MULTIPLY</code></p>
</li>
<li data-start="3553" data-end="3560">
<p data-start="3555" data-end="3560"><code data-start="3555" data-end="3560">SET</code></p>
</li>
</ul>
<h3 data-start="3562" data-end="3574">Example:</h3>
<pre class="overflow-visible!" data-start="3576" data-end="3686"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>/mmobuff give Varus attack_damage 1 ADD 10
/mmobuff give Varus movement_speed 10s ADD 10% MULTIPLY 1.2
</span></span></code></div></div></pre>
<p data-start="3688" data-end="3715">Permanent on-the-fly buffs:</p>
<pre class="overflow-visible!" data-start="3717" data-end="3763"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>/mmobuff permanent Varus defense ADD 5
</span></span></code></div></div></pre>
<p data-start="3765" data-end="3847">These directly modify MythicLib or AureliumSkills stats based on the <code data-start="3834" data-end="3846">&lt;stat-key&gt;</code>.</p>
<hr data-start="3849" data-end="3852">
<h1 data-start="3854" data-end="3895">🧪 Example: Combined Stats in an Effect</h1>
<pre class="overflow-visible!" data-start="3897" data-end="4152"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">berserk:</span></span><span>
  </span><span><span class="hljs-attr">display-name:</span></span><span> </span><span><span class="hljs-string">"&lt;red&gt;Berserk"</span></span><span>
  </span><span><span class="hljs-attr">max-stacks:</span></span><span> </span><span><span class="hljs-number">5</span></span><span>
  </span><span><span class="hljs-attr">stack-type:</span></span><span> </span><span><span class="hljs-string">CASCADING</span></span><span>
  </span><span><span class="hljs-attr">stats:</span></span><span>
    </span><span><span class="hljs-attr">mythiclib:attack_damage:</span></span><span> </span><span><span class="hljs-number">3</span></span><span>
    </span><span><span class="hljs-attr">aureliumskills:strength:</span></span><span> </span><span><span class="hljs-number">2</span></span><span>
    </span><span><span class="hljs-attr">mythiclib:movement_speed:</span></span><span> </span><span><span class="hljs-number">15</span></span><span><span class="hljs-string">%</span></span><span>
  </span><span><span class="hljs-attr">display:</span></span><span>
    </span><span><span class="hljs-attr">icon:</span></span><span> </span><span><span class="hljs-string">"\uE045"</span></span><span>
    </span><span><span class="hljs-attr">text:</span></span><span> </span><span><span class="hljs-string">"&lt;icon&gt; &lt;duration&gt;"</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="4154" data-end="4157">
<h1 data-start="4159" data-end="4192">🗂 Custom Stat Keys (Fork Only)</h1>
<p data-start="4194" data-end="4269">The fork supports any stat key that MythicLib recognizes, even custom ones:</p>
<pre class="overflow-visible!" data-start="4271" data-end="4323"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attribute">amulet1</span></span><span>
amulet_fire
boss_damage
mining_speed
</span></span></code></div></div></pre>
<p data-start="4325" data-end="4397">As long as MythicLib exposes it as an attribute, MMOBuffs can modify it.</p>
<p data-start="4399" data-end="4407">Example:</p>
<pre class="overflow-visible!" data-start="4409" data-end="4457"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>/mmobuff give crston amulet1 1 ADD 10 -s
</span></span></code></div></div></pre>
<hr data-start="4459" data-end="4462">
<h1 data-start="4464" data-end="4476">📌 Summary</h1>
<ul data-start="4478" data-end="4784">
<li data-start="4478" data-end="4524">
<p data-start="4480" data-end="4524">Stat keys follow <code data-start="4497" data-end="4524">&lt;handler&gt;:&lt;stat&gt;: &lt;value&gt;</code></p>
</li>
<li data-start="4525" data-end="4570">
<p data-start="4527" data-end="4570">Handlers: <strong data-start="4537" data-end="4550">mythiclib</strong>, <strong data-start="4552" data-end="4570">aureliumskills</strong></p>
</li>
<li data-start="4571" data-end="4623">
<p data-start="4573" data-end="4623">If handler is omitted, the default handler is used</p>
</li>
<li data-start="4624" data-end="4671">
<p data-start="4626" data-end="4671">Supports flat, percent, and multiplier values</p>
</li>
<li data-start="4672" data-end="4726">
<p data-start="4674" data-end="4726">On-the-fly stat commands allow dynamic buff creation</p>
</li>
<li data-start="4727" data-end="4784">
<p data-start="4729" data-end="4784">All stats integrate with the MythicLib attribute system</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>