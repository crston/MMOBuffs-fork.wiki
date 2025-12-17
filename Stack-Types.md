<html>
<body>
<!--StartFragment--><h1 data-start="206" data-end="219">📘 Overview</h1>
<p data-start="221" data-end="379">Effects in MMOBuffs can behave differently depending on how they accumulate (stack).<br data-start="305" data-end="308">
This behavior is controlled by the <code data-start="343" data-end="355">stack-type</code> field in <code data-start="365" data-end="378">effects.yml</code>.</p>
<p data-start="381" data-end="426">All stack types come directly from this enum:</p>
<pre class="overflow-visible!" data-start="428" data-end="581"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-java"><span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">enum</span></span><span> </span><span><span class="hljs-title class_">StackType</span></span><span> {
    NORMAL(</span><span><span class="hljs-literal">true</span></span><span>),
    CASCADING(</span><span><span class="hljs-literal">true</span></span><span>),
    TIMESTACK(</span><span><span class="hljs-literal">false</span></span><span>),
    ATTACK(</span><span><span class="hljs-literal">false</span></span><span>),
    HURT(</span><span><span class="hljs-literal">false</span></span><span>),
    COMBAT(</span><span><span class="hljs-literal">false</span></span><span>);
}
</span></span></code></div></div></pre>
<p data-start="583" data-end="649">There are <strong data-start="593" data-end="621">six official stack types</strong>, each with unique behavior.</p>
<hr data-start="651" data-end="654">

</div></div>
<hr data-start="4466" data-end="4469">
<h1 data-start="4471" data-end="4488">✔ YAML Examples</h1>
<h3 data-start="4490" data-end="4514">Normal stacking buff</h3>
<pre class="overflow-visible!" data-start="4515" data-end="4600"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">strong:</span></span><span>
  </span><span><span class="hljs-attr">max-stacks:</span></span><span> </span><span><span class="hljs-number">4</span></span><span>
  </span><span><span class="hljs-attr">stack-type:</span></span><span> </span><span><span class="hljs-string">NORMAL</span></span><span>
  </span><span><span class="hljs-attr">stats:</span></span><span>
    </span><span><span class="hljs-attr">attack_damage:</span></span><span> </span><span><span class="hljs-number">3</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="4602" data-end="4624">Time-stacking buff</h3>
<pre class="overflow-visible!" data-start="4625" data-end="4682"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">focus:</span></span><span>
  </span><span><span class="hljs-attr">stack-type:</span></span><span> </span><span><span class="hljs-string">TIMESTACK</span></span><span>
  </span><span><span class="hljs-attr">max-stacks:</span></span><span> </span><span><span class="hljs-number">1</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="4684" data-end="4709">Attack-triggered buff</h3>
<pre class="overflow-visible!" data-start="4710" data-end="4750"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">berserk:</span></span><span>
  </span><span><span class="hljs-attr">stack-type:</span></span><span> </span><span><span class="hljs-string">ATTACK</span></span><span>
</span></span></code></div></div></pre>
<!--EndFragment-->
</body>
</html>