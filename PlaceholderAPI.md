<html>
<body>
<!--StartFragment--><h1 data-start="243" data-end="256">📘 Overview</h1>
<p data-start="258" data-end="337">MMOBuffs integrates with <strong data-start="283" data-end="308">PlaceholderAPI (PAPI)</strong> to expose information about:</p>
<ul data-start="339" data-end="439">
<li data-start="339" data-end="357">
<p data-start="341" data-end="357">Active effects</p>
</li>
<li data-start="358" data-end="370">
<p data-start="360" data-end="370">Duration</p>
</li>
<li data-start="371" data-end="381">
<p data-start="373" data-end="381">Stacks</p>
</li>
<li data-start="382" data-end="391">
<p data-start="384" data-end="391">Icons</p>
</li>
<li data-start="392" data-end="422">
<p data-start="394" data-end="422">Permanent/temporary status</p>
</li>
<li data-start="423" data-end="439">
<p data-start="425" data-end="439">Effect lists</p>
</li>
</ul>
<p data-start="441" data-end="475">These placeholders can be used in:</p>
<ul data-start="477" data-end="565">
<li data-start="477" data-end="492">
<p data-start="479" data-end="492">Scoreboards</p>
</li>
<li data-start="493" data-end="507">
<p data-start="495" data-end="507">ActionBars</p>
</li>
<li data-start="508" data-end="516">
<p data-start="510" data-end="516">GUIs</p>
</li>
<li data-start="517" data-end="532">
<p data-start="519" data-end="532">NPC dialogs</p>
</li>
<li data-start="533" data-end="548">
<p data-start="535" data-end="548">Custom HUDs</p>
</li>
<li data-start="549" data-end="565">
<p data-start="551" data-end="565">Server menus</p>
</li>
</ul>
<p data-start="567" data-end="642">This page lists all known MMOBuffs placeholders (original + fork-specific).</p>
<hr data-start="644" data-end="647">
<h1 data-start="649" data-end="666">🎯 Installation</h1>
<p data-start="668" data-end="701">To enable PlaceholderAPI support:</p>
<ol data-start="703" data-end="785">
<li data-start="703" data-end="734">
<p data-start="706" data-end="734">Install <strong data-start="714" data-end="732">PlaceholderAPI</strong></p>
</li>
<li data-start="735" data-end="785">
<p data-start="738" data-end="785">Install the <strong data-start="750" data-end="784">MMOBuffs placeholder expansion</strong>:</p>
</li>
</ol>
<pre class="overflow-visible!" data-start="787" data-end="838"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>/papi ecloud download MMOBuffs
/papi reload
</span></span></code></div></div></pre>
<p data-start="840" data-end="937">If the expansion isn't available in the cloud, MMOBuffs will register placeholders automatically.</p>
<hr data-start="939" data-end="942">
<h1 data-start="944" data-end="976">🧩 Placeholder Format Overview</h1>
<p data-start="978" data-end="1016">MMOBuffs uses the following structure:</p>
<pre class="overflow-visible!" data-start="1018" data-end="1059"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="language-xml">%mmobuffs_<span class="hljs-tag">&lt;<span class="hljs-name">effect-id</span></span></span></span><span>&gt;_</span><span><span class="hljs-tag">&lt;<span class="hljs-name">property</span></span></span><span>&gt;%
</span></span></code></div></div></pre>
<p data-start="1061" data-end="1103">Global placeholders (no effect ID) follow:</p>
<pre class="overflow-visible!" data-start="1105" data-end="1134"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>%mmobuffs_&lt;property&gt;%
</span></span></code></div></div></pre>
<p data-start="1136" data-end="1213">Fork-specific on-the-fly stat buffs also appear the same way as YAML effects.</p>
<hr data-start="1215" data-end="1218">
<h1 data-start="1220" data-end="1244">📦 Global Placeholders</h1>
<p data-start="1246" data-end="1292">These do <strong data-start="1255" data-end="1262">not</strong> require a specific effect ID.</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Placeholder | Description
-- | --
%mmobuffs_active_count% | Number of active effects on the player
%mmobuffs_list% | List of active effects (simple text output)
%mmobuffs_list_formatted% | Formatted list (icon + duration + stack)
%mmobuffs_has_<effect>% | Returns true or false

</div></div>
<p data-start="3909" data-end="3931">Server HUDs often use:</p>
<pre class="overflow-visible!" data-start="3933" data-end="3966"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>%mmobuffs_list_formatted%
</span></span></code></div></div></pre>
<hr data-start="3968" data-end="3971">
<h1 data-start="3973" data-end="4007">🛠 Formatting Example (Full HUD)</h1>
<pre class="overflow-visible!" data-start="4009" data-end="4041"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="language-xml"><span class="hljs-tag">&lt;<span class="hljs-name">mobuffs_list_formatted</span></span></span></span><span>&gt;
</span></span></code></div></div></pre>
<p data-start="4043" data-end="4067">Produces something like:</p>
<pre class="overflow-visible!" data-start="4069" data-end="4101"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span> 12s  |   3s  |   45s
</span></span></code></div></div></pre>
<p data-start="4103" data-end="4161">(assuming those unicode glyphs exist in the resource pack)</p>
<hr data-start="4163" data-end="4166">
<h1 data-start="4168" data-end="4191">⚠ Notes &amp; Limitations</h1>
<ul data-start="4193" data-end="4468">
<li data-start="4193" data-end="4263">
<p data-start="4195" data-end="4263">If the resource pack is disabled, <code data-start="4229" data-end="4237">&lt;icon&gt;</code> will not render properly.</p>
</li>
<li data-start="4264" data-end="4348">
<p data-start="4266" data-end="4348">Permanent effects show <code data-start="4289" data-end="4293">0s</code> duration unless you use the <code data-start="4322" data-end="4335">_permanent%</code> placeholder.</p>
</li>
<li data-start="4349" data-end="4418">
<p data-start="4351" data-end="4418">For custom scoreboard plugins, ensure unicode rendering is allowed.</p>
</li>
<li data-start="4419" data-end="4468">
<p data-start="4421" data-end="4468">Some placeholders require PlaceholderAPI 2.11+.</p>
</li>
</ul>
<hr data-start="4470" data-end="4473">
<h1 data-start="4475" data-end="4486">✔ Summary</h1>
<p data-start="4488" data-end="4541">MMOBuffs provides robust PlaceholderAPI support with:</p>
<ul data-start="4543" data-end="4680">
<li data-start="4543" data-end="4563">
<p data-start="4545" data-end="4563">global buff info</p>
</li>
<li data-start="4564" data-end="4584">
<p data-start="4566" data-end="4584">per-effect stats</p>
</li>
<li data-start="4585" data-end="4615">
<p data-start="4587" data-end="4615">icon &amp; duration formatting</p>
</li>
<li data-start="4616" data-end="4636">
<p data-start="4618" data-end="4636">permanent checks</p>
</li>
<li data-start="4637" data-end="4680">
<p data-start="4639" data-end="4680">full on-the-fly stat buff compatibility</p>
</li>
</ul>
<p data-start="4682" data-end="4727">This enables rich HUDs, scoreboards, and UIs.</p>
<!--EndFragment-->
</body>
</html>