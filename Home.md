<html>
<body>
<!--StartFragment--><h1 data-start="312" data-end="336">MMOBuffs — Stack Types</h1>
<p data-start="338" data-end="526">MMOBuffs supports several stack behaviors that define how an effect accumulates, refreshes, or interacts with player combat events.<br data-start="469" data-end="472">
Each effect in <code data-start="487" data-end="500">effects.yml</code> may specify a stack type:</p>
<pre class="overflow-visible!" data-start="528" data-end="557"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yml"><span><span><span class="hljs-attr">stack-type:</span></span><span> </span><span><span class="hljs-string">NORMAL</span></span><span>
</span></span></code></div></div></pre>
<p data-start="559" data-end="603">Below are all official stack types found in:</p>
<pre class="overflow-visible!" data-start="605" data-end="660"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>com.ehhthan.mmobuffs.api.effect.stack.StackType
</span></span></code></div></div></pre>
<hr data-start="662" data-end="665">
<h1 data-start="667" data-end="693">📚 Available Stack Types</h1>
<p data-start="695" data-end="743">The plugin contains exactly <strong data-start="723" data-end="730">six</strong> stack types:</p>
<pre class="overflow-visible!" data-start="745" data-end="848"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-java"><span><span>NORMAL(</span><span><span class="hljs-literal">true</span></span><span>),
CASCADING(</span><span><span class="hljs-literal">true</span></span><span>),
TIMESTACK(</span><span><span class="hljs-literal">false</span></span><span>),
ATTACK(</span><span><span class="hljs-literal">false</span></span><span>),
HURT(</span><span><span class="hljs-literal">false</span></span><span>),
COMBAT(</span><span><span class="hljs-literal">false</span></span><span>);
</span></span></code></div></div></pre>
<p data-start="850" data-end="982">Each type also has a <code data-start="871" data-end="881">stacking</code> boolean used internally to determine whether the stats of an effect should <em data-start="957" data-end="964">scale</em> with stack count.</p>
<hr data-start="984" data-end="987">
<h1 data-start="989" data-end="1007">🔍 Summary Table</h1>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Stack Type | stacking flag | Description
-- | -- | --
NORMAL | true | Standard stacking. Stats scale linearly with the stack count.
CASCADING | true | Stacking with cascading amplification. Each stack may trigger additional or stronger effects.
TIMESTACK | false | Duration-based stacking. Applying the effect again increases remaining time instead of stacking stats.
ATTACK | false | Stacks or triggers when the holder attacks.
HURT | false | Stacks or triggers when the holder takes damage.
COMBAT | false | Active while the player is in combat. Combat events control stacks or duration.

</div></div>
<!--EndFragment-->
</body>
</html>