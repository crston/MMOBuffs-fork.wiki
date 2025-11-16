<html>
<body>
<!--StartFragment--><h1 data-start="254" data-end="267">📘 Overview</h1>
<p data-start="269" data-end="401">MMOBuffs uses a <strong data-start="285" data-end="328">custom font and glyph-based icon system</strong> to render effect icons in the BossBar, ActionBar, and other UI elements.</p>
<p data-start="403" data-end="455">Effects can display icons using Unicode glyphs like:</p>
<pre class="overflow-visible!" data-start="457" data-end="485"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>\uE021
\uE025
\uE040
</span></span></code></div></div></pre>
<p data-start="487" data-end="632">These glyphs come from a custom resource pack.<br data-start="533" data-end="536">
If the resource pack is not enabled, icons will not render and may appear as missing characters.</p>
<hr data-start="634" data-end="637">
<h1 data-start="639" data-end="673">🎨 1. Enabling the Resource Pack</h1>
<p data-start="675" data-end="691">In <code data-start="678" data-end="690">config.yml</code>:</p>
<pre class="overflow-visible!" data-start="693" data-end="761"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">resource-pack:</span></span><span>
  </span><span><span class="hljs-attr">enabled:</span></span><span> </span><span><span class="hljs-literal">true</span></span><span>
  </span><span><span class="hljs-attr">font:</span></span><span> </span><span><span class="hljs-string">"mmobuffs:default"</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="763" data-end="778"><strong data-start="767" data-end="778">enabled</strong></h3>
<ul data-start="779" data-end="935">
<li data-start="779" data-end="854">
<p data-start="781" data-end="854"><code data-start="781" data-end="787">true</code>: MMOBuffs expects a valid font and glyph set in the resource pack.</p>
</li>
<li data-start="855" data-end="935">
<p data-start="857" data-end="935"><code data-start="857" data-end="864">false</code>: icons will not display; <code data-start="890" data-end="898">&lt;icon&gt;</code> will show as blank or unknown glyph.</p>
</li>
</ul>
<h3 data-start="937" data-end="949"><strong data-start="941" data-end="949">font</strong></h3>
<p data-start="950" data-end="994">The namespace and font file used for glyphs.</p>
<p data-start="996" data-end="1007">If you set:</p>
<pre class="overflow-visible!" data-start="1009" data-end="1033"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-symbol">mmobuffs:</span></span><span><span class="hljs-keyword">default</span></span><span>
</span></span></code></div></div></pre>
<p data-start="1035" data-end="1054">MMOBuffs looks for:</p>
<pre class="overflow-visible!" data-start="1056" data-end="1097"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>assets</span><span><span class="hljs-regexp">/mmobuffs/</span></span><span>font</span><span><span class="hljs-operator">/</span></span><span><span class="hljs-keyword">default</span></span><span>.json
</span></span></code></div></div></pre>
<hr data-start="1099" data-end="1102">
<h1 data-start="1104" data-end="1140">📁 2. Resource Pack File Structure</h1>
<p data-start="1142" data-end="1174">Your resource pack must contain:</p>
<pre class="overflow-visible!" data-start="1176" data-end="1244"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>assets/
 └─ mmobuffs/
     └─ font/
         └─ </span><span><span class="hljs-keyword">default</span></span><span>.json
</span></span></code></div></div></pre>
<p data-start="1246" data-end="1297">This JSON file defines glyphs used as effect icons.</p>
<p data-start="1299" data-end="1317">Example structure:</p>
<pre class="overflow-visible!" data-start="1319" data-end="1521"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"providers"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span>
    </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"bitmap"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"file"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"mmobuffs:icons/effects.png"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"height"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">16</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"ascent"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">16</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"chars"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-string">"\uE021"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-string">"\uE025"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-string">"\uE040"</span></span><span><span class="hljs-punctuation">]</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span>
  </span><span><span class="hljs-punctuation">]</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1523" data-end="1526">
<h1 data-start="1528" data-end="1557">✨ 3. Using Icons in Effects</h1>
<p data-start="1559" data-end="1609">In <code data-start="1562" data-end="1575">effects.yml</code>, each effect may specify an icon:</p>
<pre class="overflow-visible!" data-start="1611" data-end="1675"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">display:</span></span><span>
  </span><span><span class="hljs-attr">icon:</span></span><span> </span><span><span class="hljs-string">"\uE040"</span></span><span>
  </span><span><span class="hljs-attr">text:</span></span><span> </span><span><span class="hljs-string">"&lt;icon&gt; &lt;duration&gt;"</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="1677" data-end="1714">Available placeholders in <code data-start="1707" data-end="1713">text</code>:</h3>
<ul data-start="1716" data-end="1829">
<li data-start="1716" data-end="1748">
<p data-start="1718" data-end="1748"><code data-start="1718" data-end="1726">&lt;icon&gt;</code> — renders the glyph</p>
</li>
<li data-start="1749" data-end="1794">
<p data-start="1751" data-end="1794"><code data-start="1751" data-end="1763">&lt;duration&gt;</code> — dynamically formatted time</p>
</li>
<li data-start="1795" data-end="1829">
<p data-start="1797" data-end="1829"><code data-start="1797" data-end="1805">&lt;name&gt;</code> — effect display-name</p>
</li>
</ul>
<h3 data-start="1831" data-end="1859">Example Output (BossBar)</h3>
<pre class="overflow-visible!" data-start="1861" data-end="1879"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>[</span><span><span class="hljs-meta">E040</span></span><span>] </span><span><span class="hljs-number">12</span></span><span>s
</span></span></code></div></div></pre>
<p data-start="1881" data-end="1914">(where <code data-start="1888" data-end="1894">E040</code> is the glyph image)</p>
<hr data-start="1916" data-end="1919">
<h1 data-start="1921" data-end="1957">🖼 4. Glyph Code Format (<code data-start="1948" data-end="1956">\uEXXX</code>)</h1>
<p data-start="1959" data-end="2015">MMOBuffs uses the <strong data-start="1977" data-end="2003">Private Use Area (PUA)</strong> of Unicode:</p>
<pre class="overflow-visible!" data-start="2017" data-end="2040"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>\uE000 - \uF8FF
</span></span></code></div></div></pre>
<p data-start="2042" data-end="2130">This range is safe for custom icons, as vanilla Minecraft does not use these characters.</p>
<p data-start="2132" data-end="2141">Examples:</p>
<pre class="overflow-visible!" data-start="2143" data-end="2212"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>\uE021 → Damage </span><span><span class="hljs-attribute">icon</span></span><span>
\uE025 → Speed </span><span><span class="hljs-attribute">icon</span></span><span>
\uE040 → </span><span><span class="hljs-selector-tag">Strong</span></span><span> </span><span><span class="hljs-attribute">icon</span></span><span>
</span></span></code></div></div></pre>
<blockquote data-start="2214" data-end="2277">
<p data-start="2216" data-end="2277">Note: The actual meaning depends on your resource pack image.</p>
</blockquote>
<hr data-start="2279" data-end="2282">
<h1 data-start="2284" data-end="2315">🏷 5. Creating Your Own Icons</h1>
<h3 data-start="2317" data-end="2347">1) Create a sprite sheet</h3>
<p data-start="2348" data-end="2365">Most servers use:</p>
<pre class="overflow-visible!" data-start="2367" data-end="2417"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>assets</span><span><span class="hljs-regexp">/mmobuffs/</span></span><span>textures</span><span><span class="hljs-regexp">/icons/</span></span><span>effects.png
</span></span></code></div></div></pre>
<p data-start="2419" data-end="2451">with 16×16 or 32×32 pixel icons.</p>
<h3 data-start="2453" data-end="2481">2) Add a font provider</h3>
<p data-start="2482" data-end="2502">Edit <code data-start="2487" data-end="2501">default.json</code>:</p>
<pre class="overflow-visible!" data-start="2504" data-end="2756"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"providers"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span>
    </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"bitmap"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"file"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"mmobuffs:icons/effects.png"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"height"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">16</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"ascent"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">16</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"chars"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span>
        </span><span><span class="hljs-string">"\uE021"</span></span><span><span class="hljs-punctuation">,</span></span><span>
        </span><span><span class="hljs-string">"\uE022"</span></span><span><span class="hljs-punctuation">,</span></span><span>
        </span><span><span class="hljs-string">"\uE023"</span></span><span><span class="hljs-punctuation">,</span></span><span>
        </span><span><span class="hljs-string">"\uE024"</span></span><span>
      </span><span><span class="hljs-punctuation">]</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span>
  </span><span><span class="hljs-punctuation">]</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2758" data-end="2819">Each entry in <code data-start="2772" data-end="2781">"chars"</code> corresponds to a frame in your image.</p>
<h3 data-start="2821" data-end="2855">3) Reference it in effects.yml</h3>
<pre class="overflow-visible!" data-start="2857" data-end="2921"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">display:</span></span><span>
  </span><span><span class="hljs-attr">icon:</span></span><span> </span><span><span class="hljs-string">"\uE022"</span></span><span>
  </span><span><span class="hljs-attr">text:</span></span><span> </span><span><span class="hljs-string">"&lt;icon&gt; &lt;duration&gt;"</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2923" data-end="2926">
<h1 data-start="2928" data-end="2958">📊 6. Displaying Icons in UI</h1>
<p data-start="2960" data-end="2983">MMOBuffs uses icons in:</p>
<h3 data-start="2985" data-end="3000">✔ BossBar</h3>
<p data-start="3001" data-end="3015">Displayed via:</p>
<pre class="overflow-visible!" data-start="3017" data-end="3060"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">bossbar-display:</span></span><span>
  </span><span><span class="hljs-attr">enabled:</span></span><span> </span><span><span class="hljs-literal">true</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="3062" data-end="3079">✔ ActionBar</h3>
<p data-start="3080" data-end="3137">Some versions or addons allow actionbar/overlay displays.</p>
<h3 data-start="3139" data-end="3161">✔ PlaceholderAPI</h3>
<p data-start="3162" data-end="3209">Effects can be included in scoreboards or HUDs:</p>
<pre class="overflow-visible!" data-start="3211" data-end="3243"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>%mmobuffs_&lt;effect&gt;_icon%
</span></span></code></div></div></pre>
<p data-start="3245" data-end="3287">(if the placeholder expansion provides it)</p>
<hr data-start="3289" data-end="3292">
<h1 data-start="3294" data-end="3319">⚠ Troubleshooting Icons</h1>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Problem | Cause | Fix
-- | -- | --
Glyph shows as □ | Resource pack not enabled | Set resource-pack.enabled: true
Wrong icon | Glyph index mismatch | Check chars[] order in font JSON
Invisible icon | Missing ascent/height | Use height: 16 and ascent: 16
Icon too large/small | Wrong sprite resolution | Scale texture to 16×16 or adjust height

</div></div>
<hr data-start="3707" data-end="3710">
<h1 data-start="3712" data-end="3751">🧪 Practical Example — Complete Setup</h1>
<h3 data-start="3753" data-end="3770"><code data-start="3757" data-end="3770">effects.yml</code></h3>
<pre class="overflow-visible!" data-start="3772" data-end="3955"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">strong:</span></span><span>
  </span><span><span class="hljs-attr">display-name:</span></span><span> </span><span><span class="hljs-string">"&lt;yellow&gt;Strong"</span></span><span>
  </span><span><span class="hljs-attr">max-stacks:</span></span><span> </span><span><span class="hljs-number">4</span></span><span>
  </span><span><span class="hljs-attr">stack-type:</span></span><span> </span><span><span class="hljs-string">NORMAL</span></span><span>
  </span><span><span class="hljs-attr">stats:</span></span><span>
    </span><span><span class="hljs-attr">mythiclib:defense:</span></span><span> </span><span><span class="hljs-number">10</span></span><span>
  </span><span><span class="hljs-attr">display:</span></span><span>
    </span><span><span class="hljs-attr">icon:</span></span><span> </span><span><span class="hljs-string">"\uE040"</span></span><span>
    </span><span><span class="hljs-attr">text:</span></span><span> </span><span><span class="hljs-string">"&lt;icon&gt; &lt;duration&gt;"</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="3957" data-end="3973"><code data-start="3961" data-end="3973">config.yml</code></h3>
<pre class="overflow-visible!" data-start="3975" data-end="4043"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">resource-pack:</span></span><span>
  </span><span><span class="hljs-attr">enabled:</span></span><span> </span><span><span class="hljs-literal">true</span></span><span>
  </span><span><span class="hljs-attr">font:</span></span><span> </span><span><span class="hljs-string">"mmobuffs:default"</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="4045" data-end="4063"><code data-start="4049" data-end="4063">default.json</code></h3>
<pre class="overflow-visible!" data-start="4065" data-end="4263"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"providers"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span>
    </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"bitmap"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"file"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"mmobuffs:icons/effects.png"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"height"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">16</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"ascent"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">16</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"chars"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span>
        </span><span><span class="hljs-string">"\uE040"</span></span><span>
      </span><span><span class="hljs-punctuation">]</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span>
  </span><span><span class="hljs-punctuation">]</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<p data-start="4265" data-end="4329">Now <code data-start="4269" data-end="4277">&lt;icon&gt;</code> will display the custom glyph assigned to <code data-start="4320" data-end="4328">\uE040</code>.</p>
<hr data-start="4331" data-end="4334">
<h1 data-start="4336" data-end="4347">✔ Summary</h1>
<p data-start="4349" data-end="4383">The MMOBuffs icon system provides:</p>
<ul data-start="4385" data-end="4554">
<li data-start="4385" data-end="4420">
<p data-start="4387" data-end="4420">Fully customizable effect icons</p>
</li>
<li data-start="4421" data-end="4454">
<p data-start="4423" data-end="4454">Unicode glyph-based rendering</p>
</li>
<li data-start="4455" data-end="4488">
<p data-start="4457" data-end="4488">Reliable BossBar &amp; UI support</p>
</li>
<li data-start="4489" data-end="4525">
<p data-start="4491" data-end="4525">Server resource pack integration</p>
</li>
<li data-start="4526" data-end="4554">
<p data-start="4528" data-end="4554">Clean YAML configuration</p>
</li>
</ul>
<p data-start="4556" data-end="4613">This system enables stylish and flexible visual buff UIs.</p><!--EndFragment-->
</body>
</html>