---


---

<h1 id="🏢-mascondominios-especificación-v7">🏢 MasCondominios (Especificación V7)</h1>
<h2 id="¿qué-es-esto">1. ¿Qué es esto?</h2>
<p>Es la “biblia” técnica del proyecto. Aquí definimos cómo funciona el SaaS para que no se nos olvide ninguna regla de negocio.</p>
<h2 id="reglas-de-juego-lógica-crítica">2. Reglas de Juego (Lógica Crítica)</h2>
<h3 id="💵-el-dólar-vs.-bolívar-bimoneda">💵 El Dólar vs. Bolívar (Bimoneda)</h3>
<p>El sistema usa una <strong>Tasa Ancla</strong>.</p>
<ol>
<li><strong>Deuda:</strong> Se calcula en USD.</li>
<li><strong>Pago:</strong> El usuario paga en Bolívares.</li>
<li><strong>Conversión:</strong> El sistema agarra la tasa del BCV del momento exacto (<code>datetime.now</code>) y calcula cuántos dólares pagó realmente.</li>
</ol>
<blockquote>
<p><strong>Ejemplo:</strong> Deuda $10. Pagó 400 Bs (Tasa 40). El sistema registra $10 pagados.</p>
</blockquote>
<h3 id="👮‍♂️-seguridad-offline-sin-internet">👮‍♂️ Seguridad Offline (Sin Internet)</h3>
<p>La App de los guardias <strong>NO</strong> puede depender de internet.</p>
<ul>
<li><strong>Tecnología:</strong> WatermelonDB (Base de datos local).</li>
<li><strong>Funcionamiento:</strong>
<ol>
<li>App descarga lista de inquilinos cuando hay Wi-Fi.</li>
<li>Si llega un visitante, valida contra la lista local.</li>
<li>Guarda el log y lo sube cuando vuelva el internet.</li>
</ol>
</li>
</ul>
<h2 id="código-y-estructura">3. Código y Estructura</h2>
<h3 id="base-de-datos-tablas-principales">Base de Datos (Tablas Principales)</h3>
<p><strong>Tabla: <code>Unit</code> (Apartamento)</strong></p>
<pre class=" language-sql"><code class="prism  language-sql"><span class="token keyword">CREATE</span> <span class="token keyword">TABLE</span> Unit <span class="token punctuation">(</span>
    id UUID <span class="token keyword">PRIMARY</span> <span class="token keyword">KEY</span><span class="token punctuation">,</span>
    code <span class="token keyword">VARCHAR</span><span class="token punctuation">(</span><span class="token number">10</span><span class="token punctuation">)</span><span class="token punctuation">,</span>       <span class="token comment">-- "A-52"</span>
    aliquot <span class="token keyword">DECIMAL</span><span class="token punctuation">(</span><span class="token number">5</span><span class="token punctuation">,</span><span class="token number">4</span><span class="token punctuation">)</span><span class="token punctuation">,</span>   <span class="token comment">-- % de Deuda</span>
    balance_usd <span class="token keyword">DECIMAL</span><span class="token punctuation">(</span><span class="token number">10</span><span class="token punctuation">,</span><span class="token number">2</span><span class="token punctuation">)</span> <span class="token comment">-- Saldo pendiente</span>
<span class="token punctuation">)</span><span class="token punctuation">;</span>
</code></pre>

