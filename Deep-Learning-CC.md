Supervised learning is a type of machine learning that trains a model on labeled data. In supervised learning, each input is associated with an output, or target, and the neural network learns by iteratively adjusting its parameters to minimize the difference between its predictions and the actual outputs.

A single neuron learns one hyperplane.
Non-convex data requires multiple hyperplanes or higher dimensions.

Ask yourself:

Can I draw one straight line that separates the classes?

If not:

❌ Single neuron

❌ Logistic regression

❌ Linear SVM

You need:

MLP

Kernel method

Feature map

Backpropagation is just the chain rule applied repeatedly from the loss back to the weights.

<html>
<body>
<!--StartFragment--><h2 data-start="807" data-end="836">3️⃣ Tiny math example (1D)</h2>
<p data-start="838" data-end="842">Let:</p>
<pre class="overflow-visible! px-0!" data-start="844" data-end="869"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>y = (3x + 1)²
</span></span></code></div></div></pre>
<p data-start="871" data-end="891">There are two steps:</p>
<ol data-start="892" data-end="919">
<li data-start="892" data-end="907">
<p data-start="895" data-end="907"><code data-start="895" data-end="907">u = 3x + 1</code></p>
</li>
<li data-start="908" data-end="919">
<p data-start="911" data-end="919"><code data-start="911" data-end="919">y = u²</code></p>
</li>
</ol>
<p data-start="921" data-end="945">How does <code data-start="930" data-end="933">x</code> affect <code data-start="941" data-end="944">y</code>?</p>
<ul data-start="947" data-end="1015">
<li data-start="947" data-end="980">
<p data-start="949" data-end="980">Changing <code data-start="958" data-end="961">x</code> changes <code data-start="970" data-end="973">u</code> by <code data-start="977" data-end="980">3</code></p>
</li>
<li data-start="981" data-end="1015">
<p data-start="983" data-end="1015">Changing <code data-start="992" data-end="995">u</code> changes <code data-start="1004" data-end="1007">y</code> by <code data-start="1011" data-end="1015">2u</code></p>
</li>
</ul>
<p data-start="1017" data-end="1020">So:</p>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mfrac><mrow><mi>d</mi><mi>y</mi></mrow><mrow><mi>d</mi><mi>x</mi></mrow></mfrac><mo>=</mo><mfrac><mrow><mi>d</mi><mi>y</mi></mrow><mrow><mi>d</mi><mi>u</mi></mrow></mfrac><mo>⋅</mo><mfrac><mrow><mi>d</mi><mi>u</mi></mrow><mrow><mi>d</mi><mi>x</mi></mrow></mfrac><mo>=</mo><mn>2</mn><mi>u</mi><mo>⋅</mo><mn>3</mn></mrow><annotation encoding="application/x-tex">\frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx} = 2u \cdot 3</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord"><span class="mopen nulldelimiter"></span><span class="mfrac"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord"><span class="mord mathnormal">d</span><span class="mord mathnormal">x</span></span></span><span><span class="pstrut"></span><span class="frac-line"></span></span><span><span class="pstrut"></span><span class="mord"><span class="mord mathnormal">d</span><span class="mord mathnormal">y</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mclose nulldelimiter"></span></span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord"><span class="mopen nulldelimiter"></span><span class="mfrac"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord"><span class="mord mathnormal">d</span><span class="mord mathnormal">u</span></span></span><span><span class="pstrut"></span><span class="frac-line"></span></span><span><span class="pstrut"></span><span class="mord"><span class="mord mathnormal">d</span><span class="mord mathnormal">y</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mclose nulldelimiter"></span></span><span class="mspace"></span><span class="mbin">⋅</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord"><span class="mopen nulldelimiter"></span><span class="mfrac"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord"><span class="mord mathnormal">d</span><span class="mord mathnormal">x</span></span></span><span><span class="pstrut"></span><span class="frac-line"></span></span><span><span class="pstrut"></span><span class="mord"><span class="mord mathnormal">d</span><span class="mord mathnormal">u</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mclose nulldelimiter"></span></span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord">2</span><span class="mord mathnormal">u</span><span class="mspace"></span><span class="mbin">⋅</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord">3</span></span></span></span></span>
<p data-start="1092" data-end="1114">That’s the chain rule.</p>
<hr data-start="1116" data-end="1119">
<h2 data-start="1121" data-end="1159">4️⃣ Now apply it to <strong data-start="1144" data-end="1159">your neuron</strong></h2>
<p data-start="1161" data-end="1176">Your neuron is:</p>
<pre class="overflow-visible! px-0!" data-start="1178" data-end="1204"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>x → z → ŷ → L
</span></span></code></div></div></pre>
<p data-start="1206" data-end="1212">Where:</p>
<ul data-start="1213" data-end="1268">
<li data-start="1213" data-end="1228">
<p data-start="1215" data-end="1228"><code data-start="1215" data-end="1228">z = w·x + b</code></p>
</li>
<li data-start="1229" data-end="1248">
<p data-start="1231" data-end="1248"><code data-start="1231" data-end="1248">ŷ = sigmoid(z)</code></p>
</li>
<li data-start="1249" data-end="1268">
<p data-start="1251" data-end="1268"><code data-start="1251" data-end="1268">L = loss(ŷ, y)</code></p>
</li>
</ul>
<p data-start="1270" data-end="1287">You want to know:</p>
<blockquote data-start="1289" data-end="1331">
<p data-start="1291" data-end="1331">“How does changing <code data-start="1310" data-end="1313">w</code> change the loss?”</p>
</blockquote>
<p data-start="1333" data-end="1373">But <code data-start="1337" data-end="1340">w</code> doesn’t touch the loss directly.</p>
<p data-start="1375" data-end="1407">It goes through <strong data-start="1391" data-end="1406">three links</strong>.</p>
<hr data-start="1409" data-end="1412">
<h2 data-start="1414" data-end="1448">5️⃣ The chain rule for learning</h2>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mfrac><mrow><mi mathvariant="normal">∂</mi><mi>L</mi></mrow><mrow><mi mathvariant="normal">∂</mi><mi>w</mi></mrow></mfrac><mo>=</mo><mfrac><mrow><mi mathvariant="normal">∂</mi><mi>L</mi></mrow><mrow><mi mathvariant="normal">∂</mi><mover accent="true"><mi>y</mi><mo>^</mo></mover></mrow></mfrac><mo>⋅</mo><mfrac><mrow><mi mathvariant="normal">∂</mi><mover accent="true"><mi>y</mi><mo>^</mo></mover></mrow><mrow><mi mathvariant="normal">∂</mi><mi>z</mi></mrow></mfrac><mo>⋅</mo><mfrac><mrow><mi mathvariant="normal">∂</mi><mi>z</mi></mrow><mrow><mi mathvariant="normal">∂</mi><mi>w</mi></mrow></mfrac></mrow><annotation encoding="application/x-tex">\frac{\partial L}{\partial w}
=
\frac{\partial L}{\partial ŷ}
\cdot
\frac{\partial ŷ}{\partial z}
\cdot
\frac{\partial z}{\partial w}</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord"><span class="mopen nulldelimiter"></span><span class="mfrac"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord mathnormal">w</span></span></span><span><span class="pstrut"></span><span class="frac-line"></span></span><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord mathnormal">L</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mclose nulldelimiter"></span></span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord"><span class="mopen nulldelimiter"></span><span class="mfrac"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord accent"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord mathnormal">y</span></span><span><span class="pstrut"></span><span class="accent-body"><span class="mord">^</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span></span></span><span><span class="pstrut"></span><span class="frac-line"></span></span><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord mathnormal">L</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mclose nulldelimiter"></span></span><span class="mspace"></span><span class="mbin">⋅</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord"><span class="mopen nulldelimiter"></span><span class="mfrac"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord mathnormal">z</span></span></span><span><span class="pstrut"></span><span class="frac-line"></span></span><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord accent"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord mathnormal">y</span></span><span><span class="pstrut"></span><span class="accent-body"><span class="mord">^</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mclose nulldelimiter"></span></span><span class="mspace"></span><span class="mbin">⋅</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord"><span class="mopen nulldelimiter"></span><span class="mfrac"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord mathnormal">w</span></span></span><span><span class="pstrut"></span><span class="frac-line"></span></span><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord mathnormal">z</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mclose nulldelimiter"></span></span></span></span></span></span>
<p data-start="1593" data-end="1622">Each term answers a question:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Term | Meaning
-- | --
∂L/∂ŷ | “How wrong is the output?”
∂ŷ/∂z | “How sensitive is the activation?”
∂z/∂w | “How much does this weight influence z?”

</div></div>
<p data-start="1797" data-end="1829">Multiply them → total influence.</p>
<hr data-start="1831" data-end="1834">
<h2 data-start="1836" data-end="1883">6️⃣ The beautiful simplification (important)</h2>
<p data-start="1885" data-end="1944">For <strong data-start="1889" data-end="1916">sigmoid + cross-entropy</strong>, something magical happens:</p>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mfrac><mrow><mi mathvariant="normal">∂</mi><mi>L</mi></mrow><mrow><mi mathvariant="normal">∂</mi><mover accent="true"><mi>y</mi><mo>^</mo></mover></mrow></mfrac><mo>⋅</mo><mfrac><mrow><mi mathvariant="normal">∂</mi><mover accent="true"><mi>y</mi><mo>^</mo></mover></mrow><mrow><mi mathvariant="normal">∂</mi><mi>z</mi></mrow></mfrac><mo>=</mo><mover accent="true"><mi>y</mi><mo>^</mo></mover><mo>−</mo><mi>y</mi></mrow><annotation encoding="application/x-tex">\frac{\partial L}{\partial ŷ}
\cdot
\frac{\partial ŷ}{\partial z}
= ŷ - y</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord"><span class="mopen nulldelimiter"></span><span class="mfrac"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord accent"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord mathnormal">y</span></span><span><span class="pstrut"></span><span class="accent-body"><span class="mord">^</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span></span></span><span><span class="pstrut"></span><span class="frac-line"></span></span><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord mathnormal">L</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mclose nulldelimiter"></span></span><span class="mspace"></span><span class="mbin">⋅</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord"><span class="mopen nulldelimiter"></span><span class="mfrac"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord mathnormal">z</span></span></span><span><span class="pstrut"></span><span class="frac-line"></span></span><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord accent"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord mathnormal">y</span></span><span><span class="pstrut"></span><span class="accent-body"><span class="mord">^</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mclose nulldelimiter"></span></span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord accent"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord mathnormal">y</span></span><span><span class="pstrut"></span><span class="accent-body"><span class="mord">^</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mspace"></span><span class="mbin">−</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord mathnormal">y</span></span></span></span></span>
<p data-start="2030" data-end="2062">So the whole chain collapses to:</p>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mfrac><mrow><mi mathvariant="normal">∂</mi><mi>L</mi></mrow><mrow><mi mathvariant="normal">∂</mi><mi>w</mi></mrow></mfrac><mo>=</mo><mo stretchy="false">(</mo><mover accent="true"><mi>y</mi><mo>^</mo></mover><mo>−</mo><mi>y</mi><mo stretchy="false">)</mo><mi>x</mi></mrow><annotation encoding="application/x-tex">\frac{\partial L}{\partial w} = (ŷ - y) x</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord"><span class="mopen nulldelimiter"></span><span class="mfrac"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord mathnormal">w</span></span></span><span><span class="pstrut"></span><span class="frac-line"></span></span><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord mathnormal">L</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mclose nulldelimiter"></span></span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mopen">(</span><span class="mord accent"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord mathnormal">y</span></span><span><span class="pstrut"></span><span class="accent-body"><span class="mord">^</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mspace"></span><span class="mbin">−</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord mathnormal">y</span><span class="mclose">)</span><span class="mord mathnormal">x</span></span></span></span></span>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mfrac><mrow><mi mathvariant="normal">∂</mi><mi>L</mi></mrow><mrow><mi mathvariant="normal">∂</mi><mi>b</mi></mrow></mfrac><mo>=</mo><mo stretchy="false">(</mo><mover accent="true"><mi>y</mi><mo>^</mo></mover><mo>−</mo><mi>y</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">\frac{\partial L}{\partial b} = (ŷ - y)</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord"><span class="mopen nulldelimiter"></span><span class="mfrac"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord mathnormal">b</span></span></span><span><span class="pstrut"></span><span class="frac-line"></span></span><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord mathnormal">L</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mclose nulldelimiter"></span></span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mopen">(</span><span class="mord accent"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord mathnormal">y</span></span><span><span class="pstrut"></span><span class="accent-body"><span class="mord">^</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mspace"></span><span class="mbin">−</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord mathnormal">y</span><span class="mclose">)</span></span></span></span></span>
<p data-start="2162" data-end="2205">That’s why your update rule looks <em data-start="2196" data-end="2204">simple</em>.</p>
<p data-start="2207" data-end="2260">But it’s not a hack — it’s <strong data-start="2234" data-end="2259">compressed chain rule</strong>.</p>
<hr data-start="2262" data-end="2265">
<h2 data-start="2267" data-end="2306">7️⃣ Why <code data-start="2278" data-end="2281">x</code> appears (deep intuition)</h2>
<p data-start="2308" data-end="2316">Look at:</p>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mfrac><mrow><mi mathvariant="normal">∂</mi><mi>z</mi></mrow><mrow><mi mathvariant="normal">∂</mi><mi>w</mi></mrow></mfrac><mo>=</mo><mi>x</mi></mrow><annotation encoding="application/x-tex">\frac{\partial z}{\partial w} = x</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord"><span class="mopen nulldelimiter"></span><span class="mfrac"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord mathnormal">w</span></span></span><span><span class="pstrut"></span><span class="frac-line"></span></span><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord mathnormal">z</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mclose nulldelimiter"></span></span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord mathnormal">x</span></span></span></span></span>
<p data-start="2359" data-end="2367">Because:</p>
<ul data-start="2368" data-end="2428">
<li data-start="2368" data-end="2383">
<p data-start="2370" data-end="2383"><code data-start="2370" data-end="2383">z = w·x + b</code></p>
</li>
<li data-start="2384" data-end="2428">
<p data-start="2386" data-end="2428">Each weight scales its corresponding input</p>
</li>
</ul>
<p data-start="2430" data-end="2433">So:</p>
<ul data-start="2434" data-end="2503">
<li data-start="2434" data-end="2466">
<p data-start="2436" data-end="2466">Big input → big responsibility</p>
</li>
<li data-start="2467" data-end="2503">
<p data-start="2469" data-end="2503">Small input → small responsibility</p>
</li>
</ul>
<p data-start="2505" data-end="2535">This is <strong data-start="2513" data-end="2534">credit assignment</strong>.</p>
<hr data-start="2537" data-end="2540">
<h2 data-start="2542" data-end="2577">8️⃣ Why we subtract the gradient</h2>
<p data-start="2579" data-end="2648">The gradient points in the direction of <strong data-start="2619" data-end="2639">maximum increase</strong> of loss.</p>
<p data-start="2650" data-end="2672">You want the opposite.</p>
<p data-start="2674" data-end="2677">So:</p>
<pre class="overflow-visible! px-0!" data-start="2679" data-end="2713"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>w = w - η * gradient
</span></span></code></div></div></pre>
<p data-start="2715" data-end="2721">Means:</p>
<blockquote data-start="2722" data-end="2740">
<p data-start="2724" data-end="2740">“Walk downhill.”</p>
</blockquote>
<hr data-start="2742" data-end="2745">
<h2 data-start="2747" data-end="2786">9️⃣ One picture to keep in your head</h2>
<pre class="overflow-visible! px-0!" data-start="2788" data-end="2851"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>w ──▶ z ──▶ </span><span><span class="hljs-attribute">y</span></span><span>̂ ──▶ L
      ↑       ↑
     </span><span><span class="hljs-attribute">x</span></span><span>     sigmoid
</span></span></code></div></div></pre>
<p data-start="2853" data-end="2923">Each arrow contributes a derivative.<br data-start="2889" data-end="2892">
Multiply them all = chain rule.</p>
<!--EndFragment-->
</body>
</html>



This two-layer neural network is an example of a dense neural network. A
dense neural network consists of multiple stacked layers of neurons. Each
neuron in a layer receives inputs from all neurons in the previous layer and
sends outputs to all neurons in the following layer, in a classical feed-forward
architecture. Dense neural networks are also known as fully connected neural
networks or multilayer perceptrons.