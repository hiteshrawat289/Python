<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mastering Python: Essential Concepts for Developers</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;700&family=Inter:wght@300;400;500;600;700&family=Fraunces:ital,wght@0,300;0,700;1,300&display=swap');

:root {
  --bg:#0d1117; --bg-card:#161b22; --bg-code:#010409;
  --border:#21262d; --text:#e6edf3; --muted:#8b949e; --dim:#484f58;
  --red:#ff7b72; --blue:#79c0ff; --green:#56d364; --purple:#d2a8ff;
  --orange:#ffa657; --accent:#f78166;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--text);font-family:'Inter',system-ui,sans-serif;font-size:16px;line-height:1.7}

/* NAV */
nav{position:fixed;top:0;left:0;right:0;z-index:100;background:rgba(13,17,23,.95);border-bottom:1px solid var(--border);backdrop-filter:blur(12px);display:flex;align-items:center;gap:1rem;padding:0 1.5rem;height:52px}
.nav-logo{font-family:'JetBrains Mono',monospace;font-size:.82rem;font-weight:700;color:var(--accent);text-decoration:none;white-space:nowrap}
.nav-links{display:flex;gap:.1rem;list-style:none;overflow-x:auto;-webkit-overflow-scrolling:touch;scrollbar-width:none}
.nav-links::-webkit-scrollbar{display:none}
.nav-links a{color:var(--muted);text-decoration:none;font-size:.76rem;font-weight:500;padding:.3rem .6rem;border-radius:5px;transition:color .15s,background .15s;white-space:nowrap}
.nav-links a:hover{color:var(--text);background:var(--bg-card)}
.nav-links a.active{color:var(--blue)}

/* HERO */
.hero{min-height:100vh;display:flex;flex-direction:column;justify-content:center;padding:6rem 2rem 3rem;max-width:900px;margin:0 auto}
.eyebrow{font-family:'JetBrains Mono',monospace;font-size:.72rem;letter-spacing:.18em;color:var(--accent);text-transform:uppercase;margin-bottom:1.25rem}
h1{font-family:'Fraunces',serif;font-size:clamp(2.5rem,6vw,4.5rem);font-weight:700;line-height:1.05;letter-spacing:-.02em;margin-bottom:1.25rem}
h1 span{color:var(--blue)}
.hero-sub{font-size:1.05rem;color:var(--muted);max-width:560px;margin-bottom:2.5rem;line-height:1.8}
.btn{display:inline-flex;align-items:center;gap:.4rem;background:var(--accent);color:#0d1117;font-weight:700;font-size:.88rem;padding:.65rem 1.4rem;border-radius:7px;text-decoration:none;transition:opacity .15s}
.btn:hover{opacity:.85}
.toc{display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:.7rem;margin-top:3rem}
.toc-card{background:var(--bg-card);border:1px solid var(--border);border-radius:8px;padding:.85rem 1rem;text-decoration:none;color:var(--muted);font-size:.8rem;font-weight:500;display:flex;align-items:center;gap:.55rem;transition:border-color .15s,color .15s}
.toc-card:hover{border-color:var(--blue);color:var(--text)}
.toc-n{font-family:'JetBrains Mono',monospace;font-size:.68rem;color:var(--dim)}

/* SECTIONS */
.sec{max-width:900px;margin:0 auto;padding:4.5rem 2rem;border-top:1px solid var(--border)}
.sec-label{font-family:'JetBrains Mono',monospace;font-size:.68rem;letter-spacing:.18em;color:var(--accent);text-transform:uppercase;margin-bottom:.6rem}
h2{font-family:'Fraunces',serif;font-size:clamp(1.6rem,4vw,2.3rem);font-weight:700;line-height:1.15;margin-bottom:1.25rem;letter-spacing:-.01em}
h3{font-size:1.1rem;font-weight:600;margin:2rem 0 .65rem;color:var(--blue)}
h4{font-size:.95rem;font-weight:600;margin:1.4rem 0 .4rem;color:var(--purple)}
p{margin-bottom:.9rem;color:var(--muted)}
p strong{color:var(--text)}
a{color:var(--blue)}

/* CARDS */
.cards{display:grid;grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:.85rem;margin:1.25rem 0}
.card{background:var(--bg-card);border:1px solid var(--border);border-radius:9px;padding:1.15rem}
.card-ico{font-size:1.3rem;margin-bottom:.45rem}
.card h4{font-size:.88rem;font-weight:600;margin:0 0 .3rem;color:var(--text)}
.card p{font-size:.83rem;margin:0}

/* LISTS */
ul.bl{list-style:none;padding:0;margin:.4rem 0 1.1rem}
ul.bl li{position:relative;padding-left:1.3rem;color:var(--muted);margin-bottom:.45rem;font-size:.95rem}
ul.bl li::before{content:'▸';position:absolute;left:0;color:var(--accent);font-size:.68rem;top:.3em}
ul.bl li strong{color:var(--text)}
ol.sl{list-style:none;padding:0;margin:.8rem 0;counter-reset:s}
ol.sl li{counter-increment:s;position:relative;padding-left:2.1rem;margin-bottom:1.2rem;color:var(--muted)}
ol.sl li::before{content:counter(s);position:absolute;left:0;background:var(--bg-card);border:1px solid var(--border);color:var(--blue);font-family:'JetBrains Mono',monospace;font-size:.68rem;font-weight:700;width:1.5rem;height:1.5rem;display:flex;align-items:center;justify-content:center;border-radius:50%;top:.1em}
ol.sl li strong{color:var(--text)}

/* CODE */
.cb{background:var(--bg-code);border:1px solid var(--border);border-radius:9px;margin:.85rem 0 1.3rem;overflow:hidden}
.cb-head{display:flex;align-items:center;justify-content:space-between;padding:.45rem 1rem;border-bottom:1px solid var(--border);background:var(--bg-card)}
.cb-lang{font-family:'JetBrains Mono',monospace;font-size:.68rem;color:var(--dim);letter-spacing:.04em}
.dots{display:flex;gap:.3rem}
.dot{width:10px;height:10px;border-radius:50%}
.dr{background:#ff5f57}.dy{background:#febc2e}.dg{background:#28c840}
pre{padding:1.15rem 1.4rem;overflow-x:auto;font-family:'JetBrains Mono',monospace;font-size:.83rem;line-height:1.7;color:var(--text)}
.kw{color:var(--red)} .fn{color:var(--purple)} .st{color:var(--blue)}
.cm{color:var(--dim);font-style:italic} .nu{color:var(--green)}
.op{color:var(--blue)} .bi{color:var(--orange)}

/* INLINE CODE */
code{font-family:'JetBrains Mono',monospace;font-size:.82em;background:rgba(110,118,129,.12);border:1px solid var(--border);color:var(--accent);padding:.1em .38em;border-radius:4px}

/* TABLE */
table{width:100%;border-collapse:collapse;margin:.85rem 0 1.3rem;font-size:.87rem}
th{background:var(--bg-card);color:var(--muted);font-size:.7rem;font-weight:600;letter-spacing:.07em;text-transform:uppercase;padding:.6rem .9rem;border-bottom:2px solid var(--border);text-align:left}
td{padding:.6rem .9rem;border-bottom:1px solid var(--border);color:var(--muted)}
tr:hover td{background:rgba(255,255,255,.018)}

/* CALLOUT */
.note{background:rgba(121,192,255,.05);border:1px solid rgba(121,192,255,.18);border-radius:9px;padding:.9rem 1.1rem;margin:1.1rem 0;font-size:.9rem;color:var(--muted)}
.note strong{color:var(--blue)}
.warn{background:rgba(255,163,72,.05);border:1px solid rgba(255,163,72,.18);border-radius:9px;padding:.9rem 1.1rem;margin:1.1rem 0;font-size:.9rem;color:var(--muted)}
.warn strong{color:var(--orange)}

hr.div{border:none;border-top:1px solid var(--border);margin:2rem 0}

/* BADGE */
.badge{display:inline-block;font-family:'JetBrains Mono',monospace;font-size:.68rem;font-weight:700;padding:.2em .55em;border-radius:4px;margin-right:.3rem}
.b-builtin{background:rgba(86,211,100,.12);color:var(--green);border:1px solid rgba(86,211,100,.25)}
.b-external{background:rgba(255,166,87,.12);color:var(--orange);border:1px solid rgba(255,166,87,.25)}

footer{text-align:center;padding:2.5rem 2rem;border-top:1px solid var(--border);color:var(--dim);font-size:.8rem}

@media(max-width:600px){
  nav{padding:0 1rem}
  .sec,.hero{padding-left:1.2rem;padding-right:1.2rem}
}
</style>
</head>
<body>

<nav>
  <a class="nav-logo" href="#hero">🐍 Mastering Python</a>
  <ul class="nav-links">
    <li><a href="#intro">Intro</a></li>
    <li><a href="#what">What is Python?</a></li>
    <li><a href="#why">Why Python?</a></li>
    <li><a href="#start">Get Started</a></li>
    <li><a href="#modules">Modules</a></li>
    <li><a href="#comments">Comments</a></li>
    <li><a href="#print">print()</a></li>
    <li><a href="#escape">Escape Seq</a></li>
    <li><a href="#variables">Variables</a></li>
  </ul>
</nav>

<!-- HERO -->
<section class="hero" id="hero">
  <div class="eyebrow">Essential Concepts · Developer Guide</div>
  <h1>Mastering <span>Python</span></h1>
  <p class="hero-sub">A comprehensive guide covering Python fundamentals — from setting up your environment to variables, modules, comments, and the print function, with complete code examples throughout.</p>
  <a class="btn" href="#intro">Start Learning ↓</a>
  <div class="toc">
    <a class="toc-card" href="#intro"><span class="toc-n">01</span> Introduction</a>
    <a class="toc-card" href="#what"><span class="toc-n">02</span> What is Python?</a>
    <a class="toc-card" href="#why"><span class="toc-n">03</span> Why Choose Python?</a>
    <a class="toc-card" href="#start"><span class="toc-n">04</span> Getting Started</a>
    <a class="toc-card" href="#modules"><span class="toc-n">05</span> Modules in Python</a>
    <a class="toc-card" href="#comments"><span class="toc-n">06</span> Comments</a>
    <a class="toc-card" href="#print"><span class="toc-n">07</span> print() Function</a>
    <a class="toc-card" href="#escape"><span class="toc-n">08</span> Escape Sequences</a>
    <a class="toc-card" href="#variables"><span class="toc-n">09</span> Variables</a>
  </div>
</section>

<!-- 01 INTRO -->
<section class="sec" id="intro">
  <div class="sec-label">01 — Introduction</div>
  <h2>Welcome to Python</h2>
  <p>In the world of programming, countless languages are available, each with its unique strengths and uses. Among these, <strong>Python</strong> has gained remarkable popularity as a versatile and beginner-friendly language, known for its simplicity, readability, and wide range of applications.</p>
  <p>Whether you're a seasoned developer or a beginner taking your first steps into programming, Python offers an excellent starting point. Whether you're building a web app, analyzing data, or diving into artificial intelligence, Python provides an amazing foundation.</p>
</section>

<!-- 02 WHAT IS PYTHON -->
<section class="sec" id="what">
  <div class="sec-label">02 — Background</div>
  <h2>What is Python?</h2>
  <ul class="bl">
    <li><strong>Python</strong> is a high-level, interpreted programming language created by <strong>Guido van Rossum</strong> and first released in <strong>1991</strong>. Its design philosophy emphasizes code readability and simplicity, making it ideal for beginners.</li>
    <li>Python supports multiple programming paradigms, including <strong>object-oriented</strong>, <strong>imperative</strong>, and <strong>functional</strong> programming approaches.</li>
    <li>It comes with an extensive <strong>standard library</strong>, and its <strong>third-party ecosystem</strong> (with packages like NumPy, Pandas, and TensorFlow) provides tools for everything from data analysis to web development.</li>
    <li>Python is <strong>dynamically typed</strong> and <strong>garbage-collected</strong>, which makes coding faster and more flexible.</li>
  </ul>
</section>

<!-- 03 WHY PYTHON -->
<section class="sec" id="why">
  <div class="sec-label">03 — Reasons to Choose</div>
  <h2>Why Choose Python?</h2>
  <div class="cards">
    <div class="card"><div class="card-ico">📖</div><h4>Readable Syntax</h4><p>Python's syntax is clear, concise, and often described as "English-like." Easy to read, write, and maintain — ideal for beginners.</p></div>
    <div class="card"><div class="card-ico">⚡</div><h4>Interpreted Language</h4><p>Executes code line by line rather than compiling first. Great for rapid prototyping and quick testing.</p></div>
    <div class="card"><div class="card-ico">🌍</div><h4>Open-Source & Community</h4><p>Free to use and modify, with a large active community continuously contributing to the language's development.</p></div>
    <div class="card"><div class="card-ico">🔧</div><h4>Versatile Applications</h4><p>Used in web development, data science, ML, automation, scripting, robotics, game development, and more.</p></div>
  </div>

  <h3>Extensive Library Support</h3>
  <p>Python provides an impressive array of built-in libraries. Popular libraries include:</p>
  <ul class="bl">
    <li><strong>NumPy</strong> — for numerical computing</li>
    <li><strong>Pandas</strong> — for data manipulation and analysis</li>
    <li><strong>Matplotlib</strong> — for data visualization</li>
    <li><strong>TensorFlow</strong> and <strong>PyTorch</strong> — for machine learning</li>
    <li><strong>Flask</strong> and <strong>Django</strong> — for web development</li>
  </ul>

  <h3>Versatile Applications</h3>
  <ul class="bl">
    <li><strong>Web Development:</strong> Build dynamic websites and web applications using frameworks like Flask and Django.</li>
    <li><strong>Data Science &amp; Machine Learning:</strong> Python is a popular choice for data analysis, machine learning, and artificial intelligence projects.</li>
    <li><strong>Automation &amp; Scripting:</strong> Python excels at automating repetitive tasks, from file handling to system administration.</li>
    <li><strong>Game Development, Robotics, and more:</strong> Python's simplicity and versatility make it a strong candidate for a wide range of applications.</li>
  </ul>
</section>

<!-- 04 GETTING STARTED -->
<section class="sec" id="start">
  <div class="sec-label">04 — Setup</div>
  <h2>Getting Started with Python</h2>
  <p>To start coding in Python, you'll need to set up a development environment. Here's a step-by-step guide to help you get started:</p>

  <ol class="sl">
    <li>
      <strong>Installing Python</strong>
      <ul class="bl" style="margin-top:.5rem">
        <li>Visit the official Python website: <a href="https://www.python.org/" target="_blank">python.org</a></li>
        <li>Download the latest version of Python for your operating system (Windows, macOS, or Linux).</li>
        <li>Follow the installation instructions. On Windows, make sure to check <em>"Add Python to PATH"</em>.</li>
      </ul>
      <div class="cb">
        <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">bash · verify installation</div></div>
        <pre>python --version
<span class="cm"># Output: Python 3.x.x</span></pre>
      </div>
    </li>
    <li>
      <strong>Choosing an Integrated Development Environment (IDE)</strong>
      <p style="margin-top:.5rem">While you can write Python code using a simple text editor, an <strong>IDE</strong> can help by providing features like syntax highlighting, debugging, and code completion. Popular Python IDEs include:</p>
      <ul class="bl">
        <li><strong>PyCharm</strong> — A powerful IDE with excellent support for Python.</li>
        <li><strong>Visual Studio Code (VS Code)</strong> — A lightweight, flexible IDE with great Python support through extensions.</li>
        <li><strong>IDLE</strong> — Python's default IDE, which is simple but works well for beginners.</li>
      </ul>
      <p>You can choose any of these based on your personal preference and the complexity of your projects.</p>
    </li>
    <li>
      <strong>Writing Your First Python Program</strong>
      <p style="margin-top:.5rem">Let's write your very first Python program. Follow these steps:</p>
      <ul class="bl">
        <li>Open your IDE</li>
        <li>Create a new Python file. Make sure to save the file with the <code>.py</code> extension (for example, <code>hello_world.py</code>).</li>
        <li>In the file, type the following code:</li>
      </ul>
      <div class="cb">
        <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python · hello_world.py</div></div>
        <pre><span class="fn">print</span>(<span class="st">"Hello, World!"</span>)</pre>
      </div>
      <p>This is a simple Python statement that prints the message <code>"Hello, World!"</code> to the console.</p>
      <ul class="bl"><li>Save the file.</li></ul>
    </li>
    <li>
      <strong>Running Your Python Program</strong>
      <p style="margin-top:.5rem">Open a terminal or command prompt, navigate to the directory where the file is located using the <code>cd</code> command, and type the following command:</p>
      <div class="cb">
        <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">bash</div></div>
        <pre>python hello_world.py</pre>
      </div>
      <p>If everything is set up correctly, you will see the output <code>Hello, World!</code> printed on the terminal.</p>
      <div class="cb">
        <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">output</div></div>
        <pre>Hello, World!</pre>
      </div>
      <p>Congratulations! You've just executed your first Python program. 🎉</p>
    </li>
  </ol>
</section>

<!-- 05 MODULES -->
<section class="sec" id="modules">
  <div class="sec-label">05 — Code Organization</div>
  <h2>Modules in Python</h2>
  <p>In Python, <strong>modules</strong> are essentially code libraries containing functions, variables, and classes that you can use in your Python programs without having to rewrite them. This makes your code more <strong>organized</strong>, <strong>efficient</strong>, and <strong>reusable</strong>.</p>
  <p>Modules can be classified into two types:</p>
  <ul class="bl">
    <li>Built-in modules <span class="badge b-builtin">built-in</span></li>
    <li>External modules <span class="badge b-external">external</span></li>
  </ul>

  <h3>Built-in Modules <span class="badge b-builtin">built-in</span></h3>
  <p>These modules are pre-installed in Python — you don't need to install them. You can simply import and use them in your code. Some examples of built-in modules are:</p>
  <ul class="bl">
    <li><code>random</code> — for random number generation</li>
    <li><code>datetime</code> — for working with dates and times</li>
    <li><code>math</code> — for mathematical operations</li>
  </ul>

  <h4>Using a built-in module:</h4>
  <p>To use a built-in module, you need to import it at the beginning of your Python script. Here's an example of using the <code>math</code> module:</p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
    <pre><span class="kw">import</span> math

result = math.<span class="fn">sqrt</span>(<span class="nu">9</span>)
<span class="fn">print</span>(result)

<span class="cm"># Output: 3.0</span></pre>
  </div>
  <p>In this example:</p>
  <ul class="bl">
    <li>We import the <code>math</code> module.</li>
    <li>Then, we use the <code>sqrt()</code> function to calculate the square root of 9.</li>
  </ul>

  <p>Here are a few more built-in module examples:</p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python · random module</div></div>
    <pre><span class="kw">import</span> random

num = random.<span class="fn">randint</span>(<span class="nu">1</span>, <span class="nu">10</span>)   <span class="cm"># random int between 1 and 10</span>
<span class="fn">print</span>(num)                      <span class="cm"># e.g. 7</span>

choice = random.<span class="fn">choice</span>([<span class="st">'apple'</span>, <span class="st">'banana'</span>, <span class="st">'cherry'</span>])
<span class="fn">print</span>(choice)                   <span class="cm"># e.g. banana</span></pre>
  </div>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python · datetime module</div></div>
    <pre><span class="kw">import</span> datetime

today = datetime.date.<span class="fn">today</span>()
<span class="fn">print</span>(today)          <span class="cm"># e.g. 2024-06-16</span>

now = datetime.datetime.<span class="fn">now</span>()
<span class="fn">print</span>(now)            <span class="cm"># e.g. 2024-06-16 10:30:00.123456</span></pre>
  </div>

  <hr class="div">

  <h3>External Modules <span class="badge b-external">external</span></h3>
  <p>These modules are third-party modules or libraries that are not included in the Python standard library. These need to be installed separately using a package manager such as <code>pip</code> or <code>conda</code>. Some examples of external modules are:</p>
  <ul class="bl">
    <li><code>pandas</code> — for data manipulation and analysis</li>
    <li><code>numpy</code> — for numerical computations</li>
    <li><code>tensorflow</code> — for machine learning</li>
  </ul>

  <h4>Using an external module</h4>
  <p>To use an external module, you first need to install it using a package manager. Open your terminal or command prompt and run the following command:</p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">bash · install pandas</div></div>
    <pre>pip install pandas</pre>
  </div>

  <p>After installation, you can import and use the module in your Python script. Here's an example of using <code>pandas</code> to read a JSON file:</p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python · pandas example</div></div>
    <pre><span class="kw">import</span> pandas <span class="kw">as</span> pd

df = pd.<span class="fn">read_json</span>(<span class="st">"data.json"</span>)
<span class="fn">print</span>(df)

<span class="cm"># Output: contents of data.json displayed as a DataFrame</span></pre>
  </div>
  <p>In this example:</p>
  <ul class="bl">
    <li>We install and import the <code>pandas</code> library.</li>
    <li>We use the <code>read_json()</code> function to read a JSON file (<code>data.json</code>), which should be in your project directory for this code to work.</li>
  </ul>

  <p>Let's take another example. Open your terminal or command prompt and run the following command:</p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">bash · install numpy</div></div>
    <pre>pip install numpy</pre>
  </div>

  <p>After installation, you can import and use the module in your Python script as follows:</p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python · numpy example</div></div>
    <pre><span class="kw">import</span> numpy <span class="kw">as</span> np

arr = np.<span class="fn">array</span>([<span class="nu">1</span>, <span class="nu">2</span>, <span class="nu">3</span>, <span class="nu">4</span>, <span class="nu">5</span>])
<span class="fn">print</span>(arr)           <span class="cm"># [1 2 3 4 5]</span>
<span class="fn">print</span>(arr.<span class="fn">mean</span>())    <span class="cm"># 3.0</span>
<span class="fn">print</span>(arr.<span class="fn">sum</span>())     <span class="cm"># 15</span></pre>
  </div>
  <p>Similarly you can use other modules as well and go through their documentations for usage instructions.</p>
</section>

<!-- 06 COMMENTS -->
<section class="sec" id="comments">
  <div class="sec-label">06 — Code Clarity</div>
  <h2>Comments in Python</h2>
  <p>If you want to write notes to explain a block of code, or to avoid the execution of a specific part of code while testing, then Python comments come in handy.</p>

  <h3>Single-line Comment</h3>
  <p>To write a single-line comment just add a <code>#</code> at the start of the line.</p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
    <pre><span class="cm"># This is a single-line comment</span>
<span class="fn">print</span>(<span class="st">"Hello, World!"</span>)

x = <span class="nu">10</span>  <span class="cm"># inline comment: x stores the value 10</span></pre>
  </div>
  <p>The line starting with <code>#</code> is ignored by the Python interpreter. It's only there for understanding.</p>

  <h3>Multi-Line Comment</h3>
  <p>In Python, there are two ways to write multi-line comments:</p>

  <h4>1. Using <code>#</code> on each line:</h4>
  <p>You can write comments over multiple lines by starting each line with the <code>#</code> symbol.</p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
    <pre><span class="cm"># This function calculates the area of a rectangle.</span>
<span class="cm"># It takes width and height as inputs</span>
<span class="cm"># and returns their product.</span>
<span class="kw">def</span> <span class="fn">area</span>(width, height):
    <span class="kw">return</span> width * height</pre>
  </div>

  <h4>2. Using a multi-line string (triple quotes):</h4>
  <p>While multi-line strings (<code>"""</code> or <code>'''</code>) are typically used for docstrings (documentation strings), they can also be used to create multi-line comments, as Python will ignore them if they're not assigned to a variable or used in any other way.</p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
    <pre><span class="st">"""
This is a multi-line comment using triple quotes.
Python ignores this block if it's not assigned
to a variable or used as a docstring.
"""</span>

<span class="fn">print</span>(<span class="st">"Hello!"</span>)</pre>
  </div>

  <h4>Best Practices for Comments</h4>

  <p><strong>Use comments to explain "why" rather than "what":</strong> Use comments to explain the <em>reasoning</em> behind your code, especially for more complex sections.</p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python · good comment</div></div>
    <pre><span class="cm"># Using binary search because the list is already sorted — O(log n) vs O(n)</span>
index = <span class="fn">binary_search</span>(sorted_list, target)</pre>
  </div>

  <p><strong>Avoid over-commenting:</strong> Don't add comments for every single line of code. Your code itself should be as readable as possible.</p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python · avoid (over-commented)</div></div>
    <pre>x = <span class="nu">10</span>     <span class="cm"># set x to 10</span>
y = x + <span class="nu">1</span>  <span class="cm"># add 1 to x and store in y</span>
<span class="fn">print</span>(y)   <span class="cm"># print the value of y</span></pre>
  </div>

  <p>Instead, just write clear code:</p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python · prefer (self-documenting)</div></div>
    <pre>score = <span class="nu">10</span>
next_score = score + <span class="nu">1</span>
<span class="fn">print</span>(next_score)</pre>
  </div>
</section>

<!-- 07 PRINT -->
<section class="sec" id="print">
  <div class="sec-label">07 — Output</div>
  <h2>Python <code>print()</code> Function</h2>
  <p>In Python, the <code>print()</code> function is used to display output on the console. It is one of the most commonly used functions in Python for debugging and outputting information.</p>

  <p>For example:</p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
    <pre><span class="fn">print</span>(<span class="st">"Hello, World!"</span>)
<span class="cm"># Output: Hello, World!</span></pre>
  </div>
  <p>In this example, the <code>print()</code> function displays the string <code>"Hello, World!"</code> on the console.</p>

  <p><strong>Syntax</strong></p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python · syntax</div></div>
    <pre><span class="fn">print</span>(object(s), sep=<span class="st">' '</span>, end=<span class="st">'\n'</span>, file=sys.stdout, flush=<span class="kw">False</span>)</pre>
  </div>

  <p>Let's break down the parameters of the <code>print()</code> function:</p>

  <ol class="sl">
    <li>
      <strong>object(s)</strong>
      <p style="margin-top:.4rem">The object(s) to be printed. You can pass any number of objects (strings, integers, lists, etc.), and they will be converted to strings before being printed.</p>
      <p>For example:</p>
      <div class="cb">
        <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
        <pre><span class="fn">print</span>(<span class="st">"Alice"</span>)             <span class="cm"># string</span>
<span class="fn">print</span>(<span class="nu">42</span>)                 <span class="cm"># integer</span>
<span class="fn">print</span>(<span class="nu">3.14</span>)               <span class="cm"># float</span>
<span class="fn">print</span>([<span class="nu">1</span>, <span class="nu">2</span>, <span class="nu">3</span>])          <span class="cm"># list</span>
<span class="fn">print</span>(<span class="st">"Name:"</span>, <span class="st">"Alice"</span>, <span class="nu">30</span>) <span class="cm"># multiple objects</span>

<span class="cm"># Output:</span>
<span class="cm"># Alice</span>
<span class="cm"># 42</span>
<span class="cm"># 3.14</span>
<span class="cm"># [1, 2, 3]</span>
<span class="cm"># Name: Alice 30</span></pre>
      </div>
    </li>
    <li>
      <strong>sep='separator'</strong>
      <p style="margin-top:.4rem">Specifies how to separate the objects, if there is more than one. The default separator is a space <code>' '</code>. You can change this to any string. (This is optional)</p>
      <p>For example:</p>
      <div class="cb">
        <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
        <pre><span class="fn">print</span>(<span class="st">"Hello"</span>, <span class="st">"World"</span>)               <span class="cm"># default sep=' '</span>
<span class="cm"># Output: Hello World</span>

<span class="fn">print</span>(<span class="st">"Hello"</span>, <span class="st">"World"</span>, sep=<span class="st">", "</span>)      <span class="cm"># comma sep</span>
<span class="cm"># Output: Hello, World</span>

<span class="fn">print</span>(<span class="st">"2024"</span>, <span class="st">"06"</span>, <span class="st">"16"</span>, sep=<span class="st">"-"</span>)   <span class="cm"># dash sep</span>
<span class="cm"># Output: 2024-06-16</span></pre>
      </div>
    </li>
    <li>
      <strong>end='end'</strong>
      <p style="margin-top:.4rem">Specifies what to print at the end. By default, it is a newline character (<code>\n</code>), meaning the next output will be printed on a new line. You can change this to any string. (This is optional)</p>
      <p>For example:</p>
      <div class="cb">
        <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
        <pre><span class="fn">print</span>(<span class="st">"Hello"</span>)            <span class="cm"># default end='\n'</span>
<span class="fn">print</span>(<span class="st">"World"</span>)
<span class="cm"># Output:</span>
<span class="cm"># Hello</span>
<span class="cm"># World</span>

<span class="fn">print</span>(<span class="st">"Hello"</span>, end=<span class="st">" "</span>)   <span class="cm"># space instead of newline</span>
<span class="fn">print</span>(<span class="st">"World"</span>)
<span class="cm"># Output: Hello World  (on one line)</span>

<span class="fn">print</span>(<span class="st">"Done"</span>, end=<span class="st">"!\n"</span>) <span class="cm"># exclamation mark</span>
<span class="cm"># Output: Done!</span></pre>
      </div>
    </li>
    <li>
      <strong>file</strong>
      <p style="margin-top:.4rem">An object with a <code>write()</code> method (such as a file object). The default is <code>sys.stdout</code>, meaning output will be printed to the console. (This is optional)</p>
      <p>For example:</p>
      <div class="cb">
        <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
        <pre><span class="kw">import</span> sys

<span class="cm"># Print to a file</span>
<span class="kw">with</span> <span class="fn">open</span>(<span class="st">"output.txt"</span>, <span class="st">"w"</span>) <span class="kw">as</span> f:
    <span class="fn">print</span>(<span class="st">"This goes to a file"</span>, file=f)

<span class="cm"># Print to stderr</span>
<span class="fn">print</span>(<span class="st">"This is an error"</span>, file=sys.stderr)</pre>
      </div>
    </li>
    <li>
      <strong>flush</strong>
      <p style="margin-top:.4rem">A Boolean value, specifying if the output is flushed (<code>True</code>) or buffered (<code>False</code>). Default is <code>False</code>. (This is optional)</p>
      <p>For example:</p>
      <div class="cb">
        <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
        <pre><span class="fn">print</span>(<span class="st">"Processing..."</span>, flush=<span class="kw">True</span>)
<span class="cm"># This will flush the output buffer, meaning</span>
<span class="cm"># it will be printed to the console immediately.</span></pre>
      </div>
    </li>
  </ol>

  <p>Now, let's take a look at the example using <code>sep</code> and <code>end</code> parameters together:</p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python · sep and end combined</div></div>
    <pre><span class="fn">print</span>(<span class="st">"Hello"</span>, <span class="st">"World"</span>, sep=<span class="st">", "</span>, end=<span class="st">"!\n"</span>)
<span class="cm"># Output: Hello, World!</span></pre>
  </div>
  <p>In this example:</p>
  <ul class="bl">
    <li>The <code>sep</code> parameter places a comma and a space between <code>"Hello"</code> and <code>"World"</code>.</li>
    <li>The <code>end</code> parameter changes the default newline to an exclamation mark followed by a newline.</li>
  </ul>
</section>

<!-- 08 ESCAPE SEQUENCES -->
<section class="sec" id="escape">
  <div class="sec-label">08 — Special Characters</div>
  <h2>Python Escape Sequence Characters</h2>
  <p>To insert characters that cannot be used directly in a string, you use an escape character. An example of such a character is a double quote inside a string that is surrounded by double quotes.</p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python · the problem</div></div>
    <pre><span class="cm"># This causes a SyntaxError:</span>
<span class="cm"># text = "He said "hello" to me"</span>

<span class="cm"># Solution — use an escape character:</span>
text = <span class="st">"He said \"hello\" to me"</span>
<span class="fn">print</span>(text)
<span class="cm"># Output: He said "hello" to me</span></pre>
  </div>
  <p>Escape sequence characters are represented with a backslash (<strong>\</strong>) followed by a specific character or combination of characters.</p>

  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python · escape sequence syntax</div></div>
    <pre><span class="cm"># General form: \character</span>
<span class="fn">print</span>(<span class="st">"\n"</span>)   <span class="cm"># newline</span>
<span class="fn">print</span>(<span class="st">"\t"</span>)   <span class="cm"># tab</span>
<span class="fn">print</span>(<span class="st">"\\"</span>)   <span class="cm"># backslash</span></pre>
  </div>

  <h3>Common Escape Sequences in Python</h3>

  <table>
    <thead>
      <tr><th>Sequence</th><th>Name</th><th>Description</th><th>Example</th></tr>
    </thead>
    <tbody>
      <tr><td><code>\\</code></td><td>Backslash</td><td>Prints a literal backslash character</td><td><code>print("C:\\Users")</code> → <code>C:\Users</code></td></tr>
      <tr><td><code>\'</code></td><td>Single Quote</td><td>Insert a single quote in a single-quoted string</td><td><code>print('It\'s fun')</code> → <code>It's fun</code></td></tr>
      <tr><td><code>\"</code></td><td>Double Quote</td><td>Insert a double quote in a double-quoted string</td><td><code>print("Say \"hi\"")</code> → <code>Say "hi"</code></td></tr>
      <tr><td><code>\n</code></td><td>Newline</td><td>Inserts a newline; text appears on a new line</td><td><code>print("A\nB")</code> → A on line 1, B on line 2</td></tr>
      <tr><td><code>\t</code></td><td>Tab</td><td>Inserts a tab space, often used for indentation</td><td><code>print("A\tB")</code> → <code>A    B</code></td></tr>
      <tr><td><code>\b</code></td><td>Backspace</td><td>Removes the character immediately before it</td><td><code>print("AB\bC")</code> → <code>AC</code></td></tr>
      <tr><td><code>\r</code></td><td>Carriage Return</td><td>Moves cursor to the beginning of the line</td><td><code>print("Hello\rWorld")</code> → <code>World</code></td></tr>
    </tbody>
  </table>

  <p>Here are individual examples of each escape sequence:</p>

  <ol class="sl">
    <li>
      <strong><code>\\</code> — Backslash:</strong> The backslash itself is an escape character, so to print a literal backslash, you need to escape it with another backslash.
      <div class="cb">
        <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
        <pre><span class="fn">print</span>(<span class="st">"C:\\Users\\Username\\Documents"</span>)
<span class="cm"># Output: C:\Users\Username\Documents</span></pre>
      </div>
    </li>
    <li>
      <strong><code>\'</code> — Single Quote:</strong> Allows you to insert a single quote inside a string that is enclosed by single quotes.
      <div class="cb">
        <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
        <pre><span class="fn">print</span>(<span class="st">'It\'s a beautiful day!'</span>)
<span class="cm"># Output: It's a beautiful day!</span></pre>
      </div>
    </li>
    <li>
      <strong><code>\"</code> — Double Quote:</strong> Similar to the single quote escape sequence — allows you to insert double quotes inside a string surrounded by double quotes.
      <div class="cb">
        <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
        <pre><span class="fn">print</span>(<span class="st">"He said \"Python is amazing!\""</span>)
<span class="cm"># Output: He said "Python is amazing!"</span></pre>
      </div>
    </li>
    <li>
      <strong><code>\n</code> — Newline:</strong> Inserts a newline, causing the text after it to appear on a new line.
      <div class="cb">
        <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
        <pre><span class="fn">print</span>(<span class="st">"Line 1\nLine 2\nLine 3"</span>)
<span class="cm"># Output:</span>
<span class="cm"># Line 1</span>
<span class="cm"># Line 2</span>
<span class="cm"># Line 3</span></pre>
      </div>
    </li>
    <li>
      <strong><code>\t</code> — Tab:</strong> Inserts a tab space, which is often used for indentation.
      <div class="cb">
        <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
        <pre><span class="fn">print</span>(<span class="st">"Name:\tAlice"</span>)
<span class="fn">print</span>(<span class="st">"Age:\t30"</span>)
<span class="cm"># Output:</span>
<span class="cm"># Name:   Alice</span>
<span class="cm"># Age:    30</span></pre>
      </div>
    </li>
    <li>
      <strong><code>\b</code> — Backspace:</strong> Removes the character immediately before it.
      <div class="cb">
        <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
        <pre><span class="fn">print</span>(<span class="st">"Hello \bWorld"</span>)
<span class="cm"># Output: HelloWorld  (space removed)</span></pre>
      </div>
    </li>
    <li>
      <strong><code>\r</code> — Carriage Return:</strong> Moves the cursor back to the beginning of the line.
      <div class="cb">
        <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
        <pre><span class="fn">print</span>(<span class="st">"Hello\rWorld"</span>)
<span class="cm"># Output: World  (overwrites "Hello" from line start)</span></pre>
      </div>
    </li>
  </ol>

  <div class="note">
    <strong>💡 Tip:</strong> You can also use a raw string by prefixing with <code>r</code> to ignore all escape sequences. This is very useful for Windows file paths and regular expressions.
    <div class="cb" style="margin-top:.6rem">
      <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python · raw strings</div></div>
      <pre>path = <span class="st">r"C:\Users\Username\Documents"</span>
<span class="fn">print</span>(path)
<span class="cm"># Output: C:\Users\Username\Documents</span>
<span class="cm"># (backslashes treated literally)</span></pre>
    </div>
  </div>
</section>

<!-- 09 VARIABLES -->
<section class="sec" id="variables">
  <div class="sec-label">09 — Data Storage</div>
  <h2>Variables in Python</h2>
  <p>In Python, <strong>variables</strong> are used to store data values. They act as containers that hold data, which can be of various types such as integers, strings, lists, etc.</p>

  <p>For example:</p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
    <pre>name = <span class="st">"Alice"</span>
age  = <span class="nu">25</span>
<span class="fn">print</span>(name)   <span class="cm"># Alice</span>
<span class="fn">print</span>(age)    <span class="cm"># 25</span></pre>
  </div>

  <h3>Variable Naming Rules</h3>
  <p>When naming variables in Python, there are a few important rules and guidelines to follow:</p>

  <p><strong>Rule 1 — Variable names must start with a letter or underscore.</strong></p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
    <pre>name   = <span class="st">"Alice"</span>   <span class="cm"># ✅ valid — starts with letter</span>
_score = <span class="nu">100</span>       <span class="cm"># ✅ valid — starts with underscore</span>
__id   = <span class="nu">42</span>        <span class="cm"># ✅ valid — double underscore is fine</span>

<span class="cm"># 1name = "Bob"   ❌ invalid — cannot start with a digit</span></pre>
  </div>

  <p><strong>Rule 2 — They can contain letters, digits, and underscores.</strong></p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
    <pre>first_name = <span class="st">"Alice"</span>   <span class="cm"># ✅ letters and underscore</span>
user_age2  = <span class="nu">30</span>        <span class="cm"># ✅ letters, underscore, digit</span>

<span class="cm"># user-age = 30   ❌ hyphens are not allowed</span>
<span class="cm"># user age = 30   ❌ spaces are not allowed</span></pre>
  </div>

  <p><strong>Rule 3 — Variable names are case-sensitive (<code>a</code> and <code>A</code> are considered different variables).</strong></p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
    <pre>name = <span class="st">"Alice"</span>
Name = <span class="st">"Bob"</span>
NAME = <span class="st">"Charlie"</span>

<span class="fn">print</span>(name)   <span class="cm"># Alice</span>
<span class="fn">print</span>(Name)   <span class="cm"># Bob</span>
<span class="fn">print</span>(NAME)   <span class="cm"># Charlie  — all three are different variables!</span></pre>
  </div>

  <p><strong>Rule 4 — There are specific keywords in Python (such as <code>if</code>, <code>else</code>, <code>for</code>, <code>while</code>, etc.) that cannot be used as variable names</strong> because they have special meanings in the language.</p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
    <pre><span class="cm"># if = "condition"    ❌ SyntaxError — reserved keyword</span>
<span class="cm"># for = 10            ❌ SyntaxError — reserved keyword</span>
<span class="cm"># while = True        ❌ SyntaxError — reserved keyword</span>

<span class="cm"># Valid alternatives:</span>
condition = <span class="st">"ok"</span>
counter   = <span class="nu">10</span>
is_active = <span class="kw">True</span></pre>
  </div>

  <div class="warn">
    <strong>Python Keywords (cannot be used as variable names):</strong><br><br>
    <code>False</code>, <code>None</code>, <code>True</code>, <code>and</code>, <code>as</code>, <code>assert</code>, <code>async</code>, <code>await</code>, <code>break</code>, <code>class</code>, <code>continue</code>, <code>def</code>, <code>del</code>, <code>elif</code>, <code>else</code>, <code>except</code>, <code>finally</code>, <code>for</code>, <code>from</code>, <code>global</code>, <code>if</code>, <code>import</code>, <code>in</code>, <code>is</code>, <code>lambda</code>, <code>nonlocal</code>, <code>not</code>, <code>or</code>, <code>pass</code>, <code>raise</code>, <code>return</code>, <code>try</code>, <code>while</code>, <code>with</code>, <code>yield</code>
  </div>

  <h3>Variable Assignment and Types</h3>
  <p>Variables in Python can store values of different data types. Python automatically determines the type of a variable based on the assigned value. This is known as <strong>dynamic typing</strong>.</p>

  <h4>Example:</h4>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python · common data types</div></div>
    <pre>integer_var  = <span class="nu">10</span>            <span class="cm"># int</span>
float_var    = <span class="nu">3.14</span>          <span class="cm"># float</span>
string_var   = <span class="st">"Hello"</span>       <span class="cm"># str</span>
bool_var     = <span class="kw">True</span>           <span class="cm"># bool</span>
list_var     = [<span class="nu">1</span>, <span class="nu">2</span>, <span class="nu">3</span>]     <span class="cm"># list</span>
tuple_var    = (<span class="nu">1</span>, <span class="nu">2</span>, <span class="nu">3</span>)     <span class="cm"># tuple</span>
dict_var     = {<span class="st">"key"</span>: <span class="st">"val"</span>} <span class="cm"># dict</span>

<span class="fn">print</span>(<span class="fn">type</span>(integer_var))    <span class="cm"># &lt;class 'int'&gt;</span>
<span class="fn">print</span>(<span class="fn">type</span>(string_var))     <span class="cm"># &lt;class 'str'&gt;</span>
<span class="fn">print</span>(<span class="fn">type</span>(list_var))       <span class="cm"># &lt;class 'list'&gt;</span></pre>
  </div>

  <p>Python allows you to assign new values of different types to variables without any issue:</p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python · dynamic typing in action</div></div>
    <pre>x = <span class="nu">10</span>           <span class="cm"># x is an int</span>
<span class="fn">print</span>(<span class="fn">type</span>(x))   <span class="cm"># &lt;class 'int'&gt;</span>

x = <span class="st">"hello"</span>      <span class="cm"># now x is a str — perfectly valid in Python</span>
<span class="fn">print</span>(<span class="fn">type</span>(x))   <span class="cm"># &lt;class 'str'&gt;</span>

x = [<span class="nu">1</span>, <span class="nu">2</span>, <span class="nu">3</span>]    <span class="cm"># now x is a list</span>
<span class="fn">print</span>(<span class="fn">type</span>(x))   <span class="cm"># &lt;class 'list'&gt;</span></pre>
  </div>

  <h3>Multiple Variable Assignment</h3>
  <p>You can also assign values to multiple variables in a single line as follows:</p>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python</div></div>
    <pre><span class="cm"># Assign different values to multiple variables</span>
a, b, c = <span class="nu">1</span>, <span class="nu">2</span>, <span class="nu">3</span>
<span class="fn">print</span>(a, b, c)        <span class="cm"># 1 2 3</span>

<span class="cm"># Assign the same value to multiple variables</span>
x = y = z = <span class="nu">0</span>
<span class="fn">print</span>(x, y, z)        <span class="cm"># 0 0 0</span>

<span class="cm"># Swap variables (Pythonic way — no temp variable needed)</span>
a, b = <span class="nu">10</span>, <span class="nu">20</span>
a, b = b, a
<span class="fn">print</span>(a, b)           <span class="cm"># 20 10</span></pre>
  </div>

  <h3>Best Practices for Naming Variables</h3>
  <div class="cb">
    <div class="cb-head"><div class="dots"><div class="dot dr"></div><div class="dot dy"></div><div class="dot dg"></div></div><div class="cb-lang">python · naming conventions</div></div>
    <pre><span class="cm"># ✅ Use snake_case for variable names</span>
user_name   = <span class="st">"Alice"</span>
total_count = <span class="nu">42</span>
is_logged_in = <span class="kw">True</span>

<span class="cm"># ✅ Use descriptive names that reveal intent</span>
age = <span class="nu">25</span>            <span class="cm"># clear</span>
a   = <span class="nu">25</span>            <span class="cm"># unclear — avoid for non-loop vars</span>

<span class="cm"># ✅ Constants in UPPER_CASE</span>
MAX_SIZE    = <span class="nu">100</span>
PI          = <span class="nu">3.14159</span>
BASE_URL    = <span class="st">"https://api.example.com"</span>

<span class="cm"># ✅ Single-letter names are fine in loops</span>
<span class="kw">for</span> i <span class="kw">in</span> <span class="fn">range</span>(<span class="nu">10</span>):
    <span class="fn">print</span>(i)

<span class="cm"># ❌ Avoid ambiguous names</span>
l  = <span class="nu">1</span>   <span class="cm"># looks like 1</span>
O  = <span class="nu">0</span>   <span class="cm"># looks like 0</span>
I  = <span class="nu">1</span>   <span class="cm"># looks like l or 1</span></pre>
  </div>

  <div class="note">
    <strong>💡 PEP 8 Style Guide:</strong> Python follows <a href="https://peps.python.org/pep-0008/" target="_blank">PEP 8</a> as its official style guide. Following these naming conventions makes your code more readable, maintainable, and professional — especially when working in teams.
  </div>
</section>

<footer>
  <p>Mastering Python: Essential Concepts for Developers</p>
  <p style="margin-top:.35rem">Original content converted to web format · All code examples included</p>
</footer>

<script>
const sections = document.querySelectorAll('.sec, .hero');
const links = document.querySelectorAll('.nav-links a');
const observer = new IntersectionObserver(entries => {
  entries.forEach(e => {
    if (e.isIntersecting) {
      links.forEach(l => l.classList.remove('active'));
      const a = document.querySelector(`.nav-links a[href="#${e.target.id}"]`);
      if (a) a.classList.add('active');
    }
  });
}, { threshold: 0.25 });
sections.forEach(s => observer.observe(s));
</script>
</body>
</html>
