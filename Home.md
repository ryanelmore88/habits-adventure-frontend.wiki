
<h1 data-start="0" data-end="43">HabitsAdventure &amp; DiceQuest Documentation</h1>
<hr data-start="45" data-end="48">
<h2 data-start="50" data-end="70">Table of Contents</h2>
<ol data-start="72" data-end="1136">
<li data-start="72" data-end="98">
<p data-start="75" data-end="98"><a data-start="75" data-end="96" class="" rel="noopener" href="#overview">Overview</a></p>
</li>
<li data-start="99" data-end="129">
<p data-start="102" data-end="129"><a data-start="102" data-end="127" class="" rel="noopener" href="#tech-stack">Tech Stack</a></p>
</li>
<li data-start="130" data-end="226">
<p data-start="133" data-end="170"><a data-start="133" data-end="168" class="" rel="noopener" href="#getting-started">Getting Started</a></p>
<ul data-start="174" data-end="226">
<li data-start="174" data-end="197">
<p data-start="176" data-end="197"><a data-start="176" data-end="195" class="" rel="noopener" href="#backend">Backend</a></p>
</li>
<li data-start="201" data-end="226">
<p data-start="203" data-end="226"><a data-start="203" data-end="224" class="" rel="noopener" href="#frontend">Frontend</a></p>
</li>
</ul>
</li>
<li data-start="227" data-end="261">
<p data-start="230" data-end="261"><a data-start="230" data-end="259" class="" rel="noopener" href="#architecture">Architecture</a></p>
</li>
<li data-start="262" data-end="439">
<p data-start="265" data-end="294"><a data-start="265" data-end="292" class="" rel="noopener" href="#data-models">Data Models</a></p>
<ul data-start="298" data-end="439">
<li data-start="298" data-end="325">
<p data-start="300" data-end="325"><a data-start="300" data-end="323" class="" rel="noopener" href="#character">Character</a></p>
</li>
<li data-start="329" data-end="373">
<p data-start="331" data-end="373"><a data-start="331" data-end="371" class="" rel="noopener" href="#attribute--levels">Attribute &amp; Levels</a></p>
</li>
<li data-start="377" data-end="396">
<p data-start="379" data-end="396"><a data-start="379" data-end="394" class="" rel="noopener" href="#habit">Habit</a></p>
</li>
<li data-start="400" data-end="439">
<p data-start="402" data-end="439"><a data-start="402" data-end="437" class="" rel="noopener" href="#habitcompletion">HabitCompletion</a></p>
</li>
</ul>
</li>
<li data-start="440" data-end="603">
<p data-start="443" data-end="476"><a data-start="443" data-end="474" class="" rel="noopener" href="#api-endpoints">API Endpoints</a></p>
<ul data-start="480" data-end="603">
<li data-start="480" data-end="517">
<p data-start="482" data-end="517"><a data-start="482" data-end="515" class="" rel="noopener" href="#character-endpoints">Character</a></p>
</li>
<li data-start="521" data-end="550">
<p data-start="523" data-end="550"><a data-start="523" data-end="548" class="" rel="noopener" href="#habit-endpoints">Habit</a></p>
</li>
<li data-start="554" data-end="603">
<p data-start="556" data-end="603"><a data-start="556" data-end="601" class="" rel="noopener" href="#habitcompletion-endpoints">HabitCompletion</a></p>
</li>
</ul>
</li>
<li data-start="604" data-end="844">
<p data-start="607" data-end="667"><a data-start="607" data-end="665" class="" rel="noopener" href="#frontend-pages--components">Frontend Pages &amp; Components</a></p>
<ul data-start="671" data-end="844">
<li data-start="671" data-end="710">
<p data-start="673" data-end="710"><a data-start="673" data-end="708" class="" rel="noopener" href="#characterprompt">CharacterPrompt</a></p>
</li>
<li data-start="714" data-end="751">
<p data-start="716" data-end="751"><a data-start="716" data-end="749" class="" rel="noopener" href="#charactersheet">CharacterSheet</a></p>
</li>
<li data-start="755" data-end="784">
<p data-start="757" data-end="784"><a data-start="757" data-end="782" class="" rel="noopener" href="#habitspage">HabitsPage</a></p>
</li>
<li data-start="788" data-end="844">
<p data-start="790" data-end="844"><a data-start="790" data-end="842" class="" rel="noopener" href="#adventurepage--dicepage">AdventurePage / DicePage</a></p>
</li>
</ul>
</li>
<li data-start="845" data-end="1036">
<p data-start="848" data-end="883"><a data-start="848" data-end="881" class="" rel="noopener" href="#game-mechanics">Game Mechanics</a></p>
<ul data-start="887" data-end="1036">
<li data-start="887" data-end="959">
<p data-start="889" data-end="959"><a data-start="889" data-end="957" class="" rel="noopener" href="#attribute-levels--dice-notation">Attribute Levels → Dice Notation</a></p>
</li>
<li data-start="963" data-end="994">
<p data-start="965" data-end="994"><a data-start="965" data-end="992" class="" rel="noopener" href="#battle-flow">Battle Flow</a></p>
</li>
<li data-start="998" data-end="1036">
<p data-start="1000" data-end="1036"><a data-start="1000" data-end="1034" class="" rel="noopener" href="#health--damage">Health &amp; Damage</a></p>
</li>
</ul>
</li>
<li data-start="1037" data-end="1100">
<p data-start="1040" data-end="1100"><a data-start="1040" data-end="1098" class="" rel="noopener" href="#development-roadmap--todos">Development Roadmap / TODOs</a></p>
</li>
<li data-start="1101" data-end="1136">
<p data-start="1105" data-end="1136"><a data-start="1105" data-end="1134" class="" rel="noopener" href="#contributing">Contributing</a></p>
</li>
</ol>
<hr data-start="1138" data-end="1141">
<h2 data-start="1143" data-end="1154">Overview</h2>
<p data-start="1156" data-end="1235"><strong data-start="1156" data-end="1175">HabitsAdventure</strong> is a full-stack habit–RPG-meets-TTRPG application in which:</p>
<ul data-start="1237" data-end="1581">
<li data-start="1237" data-end="1285">
<p data-start="1239" data-end="1285"><strong data-start="1239" data-end="1253">Characters</strong> have six core <strong data-start="1268" data-end="1282">attributes</strong>.</p>
</li>
<li data-start="1286" data-end="1346">
<p data-start="1288" data-end="1346">Each attribute has a <strong data-start="1309" data-end="1318">level</strong> that maps to a dice pool.</p>
</li>
<li data-start="1347" data-end="1436">
<p data-start="1349" data-end="1436">Users create and track <strong data-start="1372" data-end="1382">habits</strong>, tied to attributes, with daily completion history.</p>
</li>
<li data-start="1437" data-end="1581">
<p data-start="1439" data-end="1581">A light <strong data-start="1447" data-end="1464">battle system</strong> lets characters duel monsters (or each other), rolling dice based on attribute levels, tracking <strong data-start="1561" data-end="1567">HP</strong> across duels.</p>
</li>
</ul>
<hr data-start="1583" data-end="1586">
<h2 data-start="1588" data-end="1601">Tech Stack</h2>
<ul data-start="1603" data-end="1867">
<li data-start="1603" data-end="1681">
<p data-start="1605" data-end="1681"><strong data-start="1605" data-end="1616">Backend</strong>: Python 3.13, FastAPI, Gremlin (Amazon Neptune local), uvicorn</p>
</li>
<li data-start="1682" data-end="1795">
<p data-start="1684" data-end="1795"><strong data-start="1684" data-end="1696">Frontend</strong>: React 18, Vite, Tailwind CSS (via shadcn/ui), @3d-dice/dice-box, @3d-dice/dice-parser-interface</p>
</li>
<li data-start="1796" data-end="1867">
<p data-start="1798" data-end="1867"><strong data-start="1798" data-end="1814">Data Storage</strong>: Graph DB (TinkerPop/Gremlin) for vertices &amp; edges</p>
</li>
</ul>
<hr data-start="1869" data-end="1872">
<h2 data-start="1874" data-end="1892">Getting Started</h2>
<h3 data-start="1894" data-end="1905">Backend</h3>
<ol data-start="1907" data-end="2476">
<li data-start="1907" data-end="1986">
<p data-start="1910" data-end="1936"><strong data-start="1910" data-end="1934">Enter backend folder</strong></p>
<pre class="overflow-visible!" data-start="1940" data-end="1986"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">cd</span></span><span> HabitsAdventure/backend
</span></span></code></div></div></pre>
</li>
<li data-start="1987" data-end="2098">
<p data-start="1990" data-end="2024"><strong data-start="1990" data-end="2022">Create &amp; activate virtualenv</strong></p>
<pre class="overflow-visible!" data-start="2028" data-end="2098"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>python3 -m venv .venv
</span><span><span class="hljs-built_in">source</span></span><span> .venv/bin/activate
</span></span></code></div></div></pre>
</li>
<li data-start="2099" data-end="2183">
<p data-start="2102" data-end="2128"><strong data-start="2102" data-end="2126">Install dependencies</strong></p>
<pre class="overflow-visible!" data-start="2132" data-end="2183"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pip install -r requirements.txt
</span></span></code></div></div></pre>
</li>
<li data-start="2184" data-end="2286">
<p data-start="2187" data-end="2217"><strong data-start="2187" data-end="2215">Run local Gremlin server</strong></p>
<pre class="overflow-visible!" data-start="2221" data-end="2286"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>tinkerpop/gremlin-server docker image on 8182
</span></span></code></div></div></pre>
</li>
<li data-start="2287" data-end="2389">
<p data-start="2290" data-end="2309"><strong data-start="2290" data-end="2307">Start FastAPI</strong></p>
<pre class="overflow-visible!" data-start="2313" data-end="2389"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
</span></span></code></div></div></pre>
</li>
<li data-start="2390" data-end="2476">
<p data-start="2393" data-end="2476"><strong data-start="2393" data-end="2418">Open interactive docs</strong>: <a data-start="2420" data-end="2476" rel="noopener" target="_new" class="" href="http://localhost:8000/docs">http://localhost:8000/docs</a></p>
</li>
</ol>
<h3 data-start="2478" data-end="2490">Frontend</h3>
<ol data-start="2492" data-end="2857">
<li data-start="2492" data-end="2565">
<p data-start="2495" data-end="2522"><strong data-start="2495" data-end="2520">Enter frontend folder</strong></p>
<pre class="overflow-visible!" data-start="2526" data-end="2565"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">cd</span></span><span> habits_front_end
</span></span></code></div></div></pre>
</li>
<li data-start="2566" data-end="2617">
<p data-start="2569" data-end="2582"><strong data-start="2569" data-end="2580">Install</strong></p>
<pre class="overflow-visible!" data-start="2586" data-end="2617"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>npm install
</span></span></code></div></div></pre>
</li>
<li data-start="2618" data-end="2739">
<p data-start="2621" data-end="2643"><strong data-start="2621" data-end="2641">Copy dice assets</strong></p>
<pre class="overflow-visible!" data-start="2647" data-end="2739"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">cp</span></span><span> -R node_modules/@3d-dice/dice-box/dist/assets public/assets/dice-box/
</span></span></code></div></div></pre>
</li>
<li data-start="2740" data-end="2798">
<p data-start="2743" data-end="2763"><strong data-start="2743" data-end="2761">Run dev server</strong></p>
<pre class="overflow-visible!" data-start="2767" data-end="2798"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>npm run dev
</span></span></code></div></div></pre>
</li>
<li data-start="2799" data-end="2857">
<p data-start="2802" data-end="2857"><strong data-start="2802" data-end="2810">Open</strong> <a data-start="2811" data-end="2857" rel="noopener" target="_new" class="" href="http://localhost:5173">http://localhost:5173</a></p>
</li>
</ol>
<hr data-start="2859" data-end="2862">
<h2 data-start="2864" data-end="2879">Architecture</h2>
<pre class="overflow-visible!" data-start="2881" data-end="3148"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">scss</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>┌─────────────┐      ┌───────────────────┐      ┌──────────────┐
│   Frontend  │ ⇄ 🔗 │    FastAPI API    │ ⇄ 🔗 │  Gremlin DB  │
│ (React/Vite)│      │ (routers/models)  │      │ (Neptune)    │
└─────────────┘      └───────────────────┘      └──────────────┘
</span></span></code></div></div></pre>
<ul data-start="3150" data-end="3434">
<li data-start="3150" data-end="3214">
<p data-start="3152" data-end="3214"><strong data-start="3152" data-end="3163">Routers</strong> define endpoints (character, habit, completion).</p>
</li>
<li data-start="3215" data-end="3308">
<p data-start="3217" data-end="3308"><strong data-start="3217" data-end="3227">Models</strong> contain Gremlin-query builders &amp; business logic (attributes, bonuses, levels).</p>
</li>
<li data-start="3309" data-end="3434">
<p data-start="3311" data-end="3434"><strong data-start="3311" data-end="3327">Dice Service</strong> (DiceBox.js) wraps two <code data-start="3351" data-end="3360">DiceBox</code> instances—one for character, one for opponent—with separate theme colors.</p>
</li>
</ul>
<hr data-start="3436" data-end="3439">
<h2 data-start="3441" data-end="3455">Data Models</h2>
<h3 data-start="3457" data-end="3470">Character</h3>
<ul data-start="3472" data-end="3564">
<li data-start="3472" data-end="3491">
<p data-start="3474" data-end="3491"><strong data-start="3474" data-end="3480">id</strong> (string)</p>
</li>
<li data-start="3492" data-end="3513">
<p data-start="3494" data-end="3513"><strong data-start="3494" data-end="3502">name</strong> (string)</p>
</li>
<li data-start="3514" data-end="3564">
<p data-start="3516" data-end="3564"><strong data-start="3516" data-end="3530">attributes</strong>: map of six <code data-start="3543" data-end="3554">Attribute</code> objects</p>
</li>
</ul>
<h3 data-start="3566" data-end="3588">Attribute &amp; Levels</h3>
<ul data-start="3590" data-end="3742">
<li data-start="3590" data-end="3632">
<p data-start="3592" data-end="3632"><strong data-start="3592" data-end="3606">base_score</strong>: initial stat (e.g. 12)</p>
</li>
<li data-start="3633" data-end="3685">
<p data-start="3635" data-end="3685"><strong data-start="3635" data-end="3644">level</strong>: renamed from “bonus”—drives dice pool</p>
</li>
<li data-start="3686" data-end="3742">
<p data-start="3688" data-end="3742"><strong data-start="3688" data-end="3704">habit_points</strong>: extra earned via habit completions</p>
</li>
</ul>
<pre class="overflow-visible!" data-start="3744" data-end="3801"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">py</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-py"><span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">Attribute</span></span><span>:
    </span><span><span class="hljs-keyword">def</span></span><span> </span><span><span class="hljs-title function_">total_bonus</span></span><span>(</span><span><span class="hljs-params">self</span></span><span>): ...
</span></span></code></div></div></pre>
<h3 data-start="3803" data-end="3812">Habit</h3>
<ul data-start="3814" data-end="3992">
<li data-start="3814" data-end="3830">
<p data-start="3816" data-end="3830"><strong data-start="3816" data-end="3828">habit_id</strong></p>
</li>
<li data-start="3831" data-end="3860">
<p data-start="3833" data-end="3860"><strong data-start="3833" data-end="3849">character_id</strong> (string)</p>
</li>
<li data-start="3861" data-end="3908">
<p data-start="3863" data-end="3908"><strong data-start="3863" data-end="3876">attribute</strong> (one of strength|dexterity|…)</p>
</li>
<li data-start="3909" data-end="3928">
<p data-start="3911" data-end="3928"><strong data-start="3911" data-end="3926">description</strong></p>
</li>
<li data-start="3929" data-end="3992">
<p data-start="3931" data-end="3992"><strong data-start="3931" data-end="3953">completion_history</strong> (legacy; now edges to HabitCompletion)</p>
</li>
</ul>
<h3 data-start="3994" data-end="4013">HabitCompletion</h3>
<ul data-start="4015" data-end="4148">
<li data-start="4015" data-end="4036">
<p data-start="4017" data-end="4036"><strong data-start="4017" data-end="4034">completion_id</strong></p>
</li>
<li data-start="4037" data-end="4053">
<p data-start="4039" data-end="4053"><strong data-start="4039" data-end="4051">habit_id</strong></p>
</li>
<li data-start="4054" data-end="4077">
<p data-start="4056" data-end="4077"><strong data-start="4056" data-end="4075">completion_date</strong></p>
</li>
<li data-start="4078" data-end="4102">
<p data-start="4080" data-end="4102"><strong data-start="4080" data-end="4093">completed</strong> (bool)</p>
</li>
<li data-start="4103" data-end="4148">
<p data-start="4105" data-end="4148">edge: <code data-start="4111" data-end="4126">hasCompletion</code> → links back to Habit</p>
</li>
</ul>
<hr data-start="4150" data-end="4153">
<h2 data-start="4155" data-end="4171">API Endpoints</h2>
<h3 data-start="4173" data-end="4196">Character Endpoints</h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Method | Path | Description
-- | -- | --
POST | /api/character | Create new character
GET | /api/character/{id} | Fetch character + computed bonuses
GET | /api/characters | List all characters (id & name)
DELETE | /api/character/{id} | Remove character vertex

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<p data-start="6969" data-end="7020">The <code data-start="6973" data-end="7001">getDiceNotation(character)</code> util builds a map:</p>
<pre class="overflow-visible!" data-start="7021" data-end="7084"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">js</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-js"><span><span>{
  </span><span><span class="hljs-attr">strength</span></span><span>: </span><span><span class="hljs-string">'1d8+1d4'</span></span><span>,
  </span><span><span class="hljs-attr">wisdom</span></span><span>:   </span><span><span class="hljs-string">'1d12'</span></span><span>,
  </span><span><span class="hljs-comment">// …</span></span><span>
}
</span></span></code></div></div></pre>
<h3 data-start="7086" data-end="7101">Battle Flow</h3>
<ol data-start="7103" data-end="7359">
<li data-start="7103" data-end="7152">
<p data-start="7106" data-end="7152"><strong data-start="7106" data-end="7122">Start Battle</strong> → freeze <code data-start="7132" data-end="7149">diceNotationMap</code>.</p>
</li>
<li data-start="7153" data-end="7233">
<p data-start="7156" data-end="7233"><strong data-start="7156" data-end="7164">Roll</strong> Character &amp; Opponent dice pools once (or on-demand per attribute).</p>
</li>
<li data-start="7234" data-end="7294">
<p data-start="7237" data-end="7294"><strong data-start="7237" data-end="7244">Sum</strong> rolled values → compare → determine <strong data-start="7281" data-end="7291">winner</strong>.</p>
</li>
<li data-start="7295" data-end="7359">
<p data-start="7298" data-end="7359"><strong data-start="7298" data-end="7308">Damage</strong> = |charRoll − oppRoll| → subtract from loser’s HP.</p>
</li>
</ol>
<h3 data-start="7361" data-end="7380">Health &amp; Damage</h3>
<ul data-start="7382" data-end="7576">
<li data-start="7382" data-end="7443">
<p data-start="7384" data-end="7443">Characters &amp; opponents track <strong data-start="7413" data-end="7426">currentHP</strong> and <strong data-start="7431" data-end="7440">maxHP</strong>.</p>
</li>
<li data-start="7444" data-end="7510">
<p data-start="7446" data-end="7510">On each duel, the <strong data-start="7464" data-end="7479">losing side</strong> loses HP equal to the delta.</p>
</li>
<li data-start="7511" data-end="7576">
<p data-start="7513" data-end="7576">HP persists across duels until either side hits 0 → fight over.</p>
</li>
</ul>
<hr data-start="7578" data-end="7581">
<h2 data-start="7583" data-end="7613">Development Roadmap / TODOs</h2>
<ul class="contains-task-list" data-start="7615" data-end="7970">
<li class="task-list-item" data-start="7615" data-end="7676">
<p data-start="7617" data-end="7676"><input disabled="" type="checkbox"> <strong data-start="7621" data-end="7635">Persist HP</strong> in Character vertex &amp; Opponent vertex.</p>
</li>
<li class="task-list-item" data-start="7677" data-end="7722">
<p data-start="7679" data-end="7722"><input disabled="" type="checkbox"> <strong data-start="7683" data-end="7689">UI</strong>: Health bars on AdventurePage.</p>
</li>
<li class="task-list-item" data-start="7723" data-end="7792">
<p data-start="7725" data-end="7792"><input disabled="" type="checkbox"> <strong data-start="7729" data-end="7752">More battle actions</strong>: multiple attribute checks per fight.</p>
</li>
<li class="task-list-item" data-start="7793" data-end="7849">
<p data-start="7795" data-end="7849"><input disabled="" type="checkbox"> <strong data-start="7799" data-end="7812">User auth</strong> &amp; multiple characters per account.</p>
</li>
<li class="task-list-item" data-start="7850" data-end="7907">
<p data-start="7852" data-end="7907"><input disabled="" type="checkbox"> <strong data-start="7856" data-end="7866">Themes</strong>: custom dice-box themes per character.</p>
</li>
<li class="task-list-item" data-start="7908" data-end="7970">
<p data-start="7910" data-end="7970"><input disabled="" type="checkbox"> <strong data-start="7914" data-end="7924">Mobile</strong>: expose Vite host &amp; enable QR-code pairing.</p>
</li>
</ul>
<hr data-start="7972" data-end="7975">
<h2 data-start="7977" data-end="7992">Contributing</h2>
<ol data-start="7994" data-end="8106">
<li data-start="7994" data-end="8011">
<p data-start="7997" data-end="8011">Fork &amp; clone</p>
</li>
<li data-start="8012" data-end="8038">
<p data-start="8015" data-end="8038">Create a topic branch</p>
</li>
<li data-start="8039" data-end="8074">
<p data-start="8042" data-end="8074">Write tests (where applicable)</p>
</li>
<li data-start="8075" data-end="8106">
<p data-start="8078" data-end="8106">Submit a PR against <code data-start="8098" data-end="8104">main</code></p>
</li>
</ol>
<hr data-start="8108" data-end="8111">
<p data-start="8113" data-end="8133" data-is-last-node="" data-is-only-node=""><em data-start="8113" data-end="8133" data-is-last-node="">Happy adventuring!</em></p>HabitsAdventure & DiceQuest Documentation
Table of Contents
[Overview](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#overview)

[Tech Stack](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#tech-stack)

[Getting Started](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#getting-started)

[Backend](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#backend)

[Frontend](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#frontend)

[Architecture](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#architecture)

[Data Models](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#data-models)

[Character](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#character)

[Attribute & Levels](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#attribute--levels)

[Habit](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#habit)

[HabitCompletion](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#habitcompletion)

[API Endpoints](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#api-endpoints)

[Character](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#character-endpoints)

[Habit](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#habit-endpoints)

[HabitCompletion](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#habitcompletion-endpoints)

[Frontend Pages & Components](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#frontend-pages--components)

[CharacterPrompt](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#characterprompt)

[CharacterSheet](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#charactersheet)

[HabitsPage](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#habitspage)

[AdventurePage / DicePage](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#adventurepage--dicepage)

[Game Mechanics](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#game-mechanics)

[Attribute Levels → Dice Notation](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#attribute-levels--dice-notation)

[Battle Flow](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#battle-flow)

[Health & Damage](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#health--damage)

[Development Roadmap / TODOs](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#development-roadmap--todos)

[Contributing](https://github.com/ryanelmore88/habits-adventure-frontend/wiki/_new#contributing)

Overview
HabitsAdventure is a full-stack habit–RPG-meets-TTRPG application in which:

Characters have six core attributes.

Each attribute has a level that maps to a dice pool.

Users create and track habits, tied to attributes, with daily completion history.

A light battle system lets characters duel monsters (or each other), rolling dice based on attribute levels, tracking HP across duels.

Tech Stack
Backend: Python 3.13, FastAPI, Gremlin (Amazon Neptune local), uvicorn

Frontend: React 18, Vite, Tailwind CSS (via shadcn/ui), @3d-dice/dice-box, @3d-dice/dice-parser-interface

Data Storage: Graph DB (TinkerPop/Gremlin) for vertices & edges

Getting Started
Backend
Enter backend folder

bash
Copy
Edit
cd HabitsAdventure/backend
Create & activate virtualenv

bash
Copy
Edit
python3 -m venv .venv
source .venv/bin/activate
Install dependencies

bash
Copy
Edit
pip install -r requirements.txt
Run local Gremlin server

bash
Copy
Edit
tinkerpop/gremlin-server docker image on 8182
Start FastAPI

bash
Copy
Edit
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
Open interactive docs: http://localhost:8000/docs

Frontend
Enter frontend folder

bash
Copy
Edit
cd habits_front_end
Install

bash
Copy
Edit
npm install
Copy dice assets

bash
Copy
Edit
cp -R node_modules/@3d-dice/dice-box/dist/assets public/assets/dice-box/
Run dev server

bash
Copy
Edit
npm run dev
Open http://localhost:5173/

Architecture
scss
Copy
Edit
┌─────────────┐      ┌───────────────────┐      ┌──────────────┐
│   Frontend  │ ⇄ 🔗 │    FastAPI API    │ ⇄ 🔗 │  Gremlin DB  │
│ (React/Vite)│      │ (routers/models)  │      │ (Neptune)    │
└─────────────┘      └───────────────────┘      └──────────────┘
Routers define endpoints (character, habit, completion).

Models contain Gremlin-query builders & business logic (attributes, bonuses, levels).

Dice Service (DiceBox.js) wraps two DiceBox instances—one for character, one for opponent—with separate theme colors.

Data Models
Character
id (string)

name (string)

attributes: map of six Attribute objects

Attribute & Levels
base_score: initial stat (e.g. 12)

level: renamed from “bonus”—drives dice pool

habit_points: extra earned via habit completions

py
Copy
Edit
class Attribute:
    def total_bonus(self): ...
Habit
habit_id

character_id (string)

attribute (one of strength|dexterity|…)

description

completion_history (legacy; now edges to HabitCompletion)

HabitCompletion
completion_id

habit_id

completion_date

completed (bool)

edge: hasCompletion → links back to Habit

API Endpoints
Character Endpoints
Method	Path	Description
POST	/api/character	Create new character
GET	/api/character/{id}	Fetch character + computed bonuses
GET	/api/characters	List all characters (id & name)
DELETE	/api/character/{id}	Remove character vertex

Habit Endpoints
Method	Path	Description
POST	/api/habit	Create habit (tie to character & attr)
GET	/api/habit?character_id=&attribute=	List habits for char+attr
GET	/api/habit/{id}	Fetch a single habit
DELETE	/api/habit/{id}	Remove habit

HabitCompletion Endpoints
Method	Path	Description
POST	/api/habit/completion	Add or update a completion (defaults to today)
GET	/api/habit/{id}/completions	List all completions for a habit
GET	/api/habit/completions?character_id=&date=	Get per-day or per-week completions

Frontend Pages & Components
CharacterPrompt
Purpose: Prompt user for existing characterId or “Create New”.

Hooks into CharacterContext for global state.

CharacterSheet
Displays: CharacterCard (name/id), grid of AttributeCards.

On click attribute → opens AttributeModal to view/add habits & mark completion.

HabitsPage
Shows daily & weekly views (checkbox grid) per attribute.

Uses DayActivity & WeekActivity components.

AdventurePage / DicePage
Battle UI: “Start Duel” button → rolls Character vs Opponent dice using two DiceBox instances.

Shows result overlay via @3d-dice/dice-ui.

Tracks charRoll, oppRoll, winner, and persists HP across duels.

Game Mechanics
Attribute Levels → Dice Notation
Each attribute’s level maps to dice notation:

Level	Dice Pool
1	1d4
2	1d6
3	1d8
4	1d12
5	1d12+1d4
6	1d12+1d6
7	1d12+1d8
8	2d12
9	2d12+1d4
⋯	⋯

The getDiceNotation(character) util builds a map:

js
Copy
Edit
{
  strength: '1d8+1d4',
  wisdom:   '1d12',
  // …
}
Battle Flow
Start Battle → freeze diceNotationMap.

Roll Character & Opponent dice pools once (or on-demand per attribute).

Sum rolled values → compare → determine winner.

Damage = |charRoll − oppRoll| → subtract from loser’s HP.

Health & Damage
Characters & opponents track currentHP and maxHP.

On each duel, the losing side loses HP equal to the delta.

HP persists across duels until either side hits 0 → fight over.

Development Roadmap / TODOs
 Persist HP in Character vertex & Opponent vertex.

 UI: Health bars on AdventurePage.

 More battle actions: multiple attribute checks per fight.

 User auth & multiple characters per account.

 Themes: custom dice-box themes per character.

 Mobile: expose Vite host & enable QR-code pairing.

Contributing
Fork & clone

Create a topic branch

Write tests (where applicable)

Submit a PR against main

Happy adventuring!