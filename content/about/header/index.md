---
## This file is the whole About page. Edit the text between the HTML tags.
title: "" # leave blank to exclude
number_categories: 0 # set to zero to exclude
---
<style>
.ha{--ha-accent:#7B1E2E;--ha-olive:#40453A;--ha-muted:#5C625F;--ha-line:#E3E5E2;--ha-soft:#ECEDE8;max-width:1000px;margin:0 auto;line-height:1.65}
.ha *{box-sizing:border-box}
.ha h1,.ha h2,.ha h3{line-height:1.15;color:var(--ha-olive);font-weight:400;margin:0}
.ha h2{font-size:clamp(28px,4vw,40px)}
.ha-hero{text-align:center;padding:40px 0 30px}
.ha-frame{position:relative;width:min(330px,76vw);margin:0 auto 46px;animation:ha-rise .9s ease both}
.ha-frame::before{content:"";position:absolute;inset:-18px;border:1.5px solid var(--ha-accent);border-radius:999px 999px 38px 38px;opacity:.4}
.ha-pic{overflow:hidden;border-radius:999px 999px 24px 24px;aspect-ratio:4/5;box-shadow:0 22px 50px -20px rgba(30,40,60,.5);background:var(--ha-soft);isolation:isolate}
.ha-pic img{width:100%;height:100%;object-fit:cover;display:block;transition:transform .8s ease}
.ha-pic:hover img{transform:scale(1.06)}
.ha-tag{position:absolute;background:#fff;color:#2E3230;border:1px solid var(--ha-line);border-radius:999px;padding:8px 15px;font-size:14px;font-weight:500;line-height:1.4;box-shadow:0 8px 22px -10px rgba(0,0,0,.35);animation:ha-bob 5s ease-in-out infinite;white-space:nowrap}
.ha-tag.a{left:-92px;top:32%}.ha-tag.b{right:-106px;top:55%;animation-delay:1.4s}.ha-tag.c{left:-108px;top:80%;animation-delay:2.6s}
@keyframes ha-bob{50%{transform:translateY(-9px)}}
@keyframes ha-rise{from{opacity:0;transform:translateY(22px)}}
.ha .ha-name{font-size:clamp(42px,7vw,72px);font-weight:300;color:var(--ha-accent)}
.ha-place{letter-spacing:.11em;text-transform:uppercase;color:var(--ha-accent);margin:18px 0 0}
.ha-say{font-size:clamp(23px,3.4vw,34px);line-height:1.35;color:var(--ha-olive);margin:26px 0 0}
.ha-rot{display:inline-block;color:var(--ha-accent);border-bottom:2px solid var(--ha-olive);transition:opacity .35s,transform .35s}
.ha-rot.out{opacity:0;transform:translateY(8px)}
.ha-social{display:flex;gap:8px;justify-content:center;margin-top:18px}
.ha-social a{display:grid;place-items:center;width:42px;height:42px;border-radius:50%;color:var(--ha-accent);transition:background .2s}
.ha-social a:hover{background:var(--ha-soft)}
.ha-bio{max-width:60ch;margin:12px auto 0}
.ha-section{padding:60px 0 10px}
.ha-lead{color:var(--ha-muted);margin:10px 0 28px}
.ha-chips{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:24px}
.ha-chip{font:inherit;font-size:15px;color:#2E3230;border:1px solid var(--ha-line);background:#fff;border-radius:999px;padding:9px 16px;cursor:pointer;transition:.2s}
.ha-chip[aria-pressed=true]{background:var(--ha-olive);color:#fff;border-color:var(--ha-olive)}
.ha-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(min(280px,100%),1fr));gap:18px}
.ha-card{display:flex;flex-direction:column;text-decoration:none;color:inherit;background:#fff;border:1px solid var(--ha-line);border-radius:20px;overflow:hidden;transition:transform .25s,box-shadow .25s}
.ha-card[hidden]{display:none}
.ha-card:hover{transform:translateY(-6px);box-shadow:0 18px 34px -20px rgba(30,40,60,.55)}
.ha-art{height:122px;display:grid;place-items:center;background:var(--ha-soft);color:var(--ha-accent)}
.ha-card:nth-child(even) .ha-art{color:var(--ha-olive)}
.ha-art svg{width:66px;height:66px;fill:none;stroke:currentColor;stroke-width:1.6;stroke-linecap:round;stroke-linejoin:round;transition:transform .35s}
.ha-card:hover .ha-art svg{transform:scale(1.18) rotate(-6deg)}
.ha-body{padding:16px 18px 20px;display:flex;flex-direction:column;gap:8px;flex:1}
.ha-meta{font-size:12px;letter-spacing:.1em;text-transform:uppercase;color:var(--ha-muted)}
.ha .ha-card h3{font-size:21px}
.ha-card p{margin:0;font-size:15px;line-height:1.55;color:var(--ha-muted)}
.ha-go{margin-top:auto;font-weight:500;color:var(--ha-accent);font-size:15px}
.ha-tl{list-style:none;margin:28px 0 0;padding:0 0 0 9px;max-width:720px}
.ha-tl li{position:relative;padding:0 0 28px 28px;border-left:2px solid var(--ha-line)}
.ha-tl li::before{content:"";position:absolute;left:-9px;top:7px;width:16px;height:16px;border-radius:50%;background:#fff;border:3px solid var(--ha-accent)}
.ha-tl small{color:var(--ha-muted);letter-spacing:.09em;text-transform:uppercase;font-size:12px}
.ha .ha-tl h3{font-size:21px;margin:3px 0 5px}
.ha-tl p{margin:0;font-size:15px;color:var(--ha-muted)}
.ha-tl a{color:var(--ha-accent)}
.ha-contact{text-align:center;color:#fff;background:#7B1E2E;box-shadow:0 0 0 100vmax #7B1E2E;clip-path:inset(0 -100vmax);padding:60px 0 48px;margin-top:50px}
.ha .ha-contact h2{color:#fff}
.ha-contact p{margin:12px auto 24px;max-width:50ch}
.ha-links{display:flex;gap:10px;justify-content:center;flex-wrap:wrap}
.ha .ha-links a,.ha .ha-links button{font:inherit;color:#fff;text-decoration:none;background:none;border:1.5px solid #fff;border-radius:999px;padding:10px 20px;cursor:pointer;transition:background .2s,color .2s}
.ha .ha-links a:hover,.ha .ha-links button:hover{background:#fff;color:#7B1E2E}
.ha-contact .ha-mail{font-size:14px;margin:18px auto 0;opacity:.85}
@media(max-width:640px){.ha-tag.a{left:-14px;top:14%}.ha-tag.b{right:-14px;top:61%}.ha-tag.c{left:-14px;top:87%}.ha-tag{font-size:12px;padding:6px 10px}}
@media (prefers-reduced-motion:reduce){.ha *,.ha *::before,.ha *::after{animation:none!important;transition:none!important}}
</style>
<div class="ha">

<!-- Top: photo, skills and intro -->
<div class="ha-hero">
  <div class="ha-frame">
    <div class="ha-pic"><img src="/img/me-about.jpg" alt="Hodan, wearing a gray-blue hijab and a striped shirt, with a lighthouse and the ocean behind her"></div>
    <span class="ha-tag a">R + SQL + Python</span>
    <span class="ha-tag b">Tableau + Power BI</span>
    <span class="ha-tag c">Business Intelligence</span>
  </div>
  <h1 class="ha-name">Hello, I’m Hodan</h1>
  <p class="ha-place">Greater Boston Area</p>
  <p class="ha-say">I use data to improve <span class="ha-rot" id="ha-rot">decisions</span></p>
  <div class="ha-social">
    <a target="_blank" rel="noopener" href="https://www.linkedin.com/in/hodanabdirahman" aria-label="LinkedIn"><svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M20.5 2h-17A1.5 1.5 0 0 0 2 3.500v17A1.500 1.500 0 0 0 3.500 22h17a1.500 1.500 0 0 0 1.500-1.500v-17A1.500 1.500 0 0 0 20.500 2zM8 19H5v-9h3zM6.500 8.250a1.750 1.750 0 1 1 0-3.500 1.750 1.750 0 0 1 0 3.500zM19 19h-3v-4.700c0-1.400-.6-2-1.600-2-1.100 0-1.900.800-1.900 2.200V19h-3v-9h2.900v1.300c.400-.8 1.400-1.500 2.800-1.500 2 0 3.800 1.200 3.800 3.900z"/></svg></a>
    <a href="mailto:abdirahodan@gmail.com" aria-label="Email"><svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M3 4h18a1 1 0 0 1 1 1v.500l-10 6.300L2 5.500V5a1 1 0 0 1 1-1zM2 7.900l10 6.300 10-6.300V19a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1z"/></svg></a>
    <a target="_blank" rel="noopener" href="https://public.tableau.com/app/profile/abdirahodan/vizzes" aria-label="Tableau"><svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M3 20h18v2H3zM4 11h4v7H4zM10 3h4v15h-4zM16 7h4v11h-4z"/></svg></a>
  </div>
  <p class="ha-bio">I’m a Business Analytics graduate student with a B.S. in Economics and a concentration in Data Science. My background includes environmental data analysis, quantitative research, and reporting automation. I’m looking for a role in business intelligence, ideally in pharma or healthcare, but I love a good data problem in any industry.</p>
</div>

<!-- Projects: copy one <a class="ha-card"> block to add a new project.
     data-t sets which filter it shows under: health, equity or econ -->
<div class="ha-section">
  <h2>Things I’ve made</h2>
  <p class="ha-lead">Research, models and data stories. Pick a topic.</p>
  <div class="ha-chips" id="ha-chips">
    <button class="ha-chip" type="button" data-f="all" aria-pressed="true">All</button>
    <button class="ha-chip" type="button" data-f="health" aria-pressed="false">Health &amp; environment</button>
    <button class="ha-chip" type="button" data-f="equity" aria-pressed="false">Cities &amp; equity</button>
    <button class="ha-chip" type="button" data-f="econ" aria-pressed="false">Economics &amp; modeling</button>
  </div>
  <div class="ha-grid">
    <a class="ha-card" data-t="health" href="/talk/climate-change-imr/">
      <div class="ha-art"><svg viewBox="0 0 48 48"><path d="M24 40S7 30 7 18a9 9 0 0 1 17-4 9 9 0 0 1 17 4c0 12-17 22-17 22z"/><path d="M10 25h9l3-7 5 13 3-6h8"/></svg></div>
      <div class="ha-body"><span class="ha-meta">Research · 2024</span><h3>Climate change and infant mortality</h3><p>A two-way fixed effects model of how environmental stressors relate to infant health and gender-based violence in the U.S.</p><span class="ha-go">Read it →</span></div>
    </a>
    <a class="ha-card" data-t="equity" href="/talk/nyc-subway/">
      <div class="ha-art"><svg viewBox="0 0 48 48"><rect x="11" y="6" width="26" height="31" rx="7"/><path d="M11 22h26M16 37l-5 6M32 37l5 6"/><circle cx="18" cy="29" r="2"/><circle cx="30" cy="29" r="2"/></svg></div>
      <div class="ha-body"><span class="ha-meta">Research · 2023</span><h3>Subway lines and social divides</h3><p>Using a decision tree to find who gets left out of subway access across New York’s five boroughs.</p><span class="ha-go">Read it →</span></div>
    </a>
    <a class="ha-card" data-t="health" href="/blog/beez-in-the-trap/">
      <div class="ha-art"><svg viewBox="0 0 48 48"><ellipse cx="24" cy="30" rx="11" ry="14"/><path d="M14 25h20M14 34h20M20 16c-14-2-15-13-5-12 7 1 8 8 8 12M28 16c14-2 15-13 5-12-7 1-8 8-8 12"/></svg></div>
      <div class="ha-body"><span class="ha-meta">Data story · 2023</span><h3>Lost buzz: bee colony losses</h3><p>Maps, correlations and clustering on USDA data to see what’s happening to America’s honeybees.</p><span class="ha-go">Read it →</span></div>
    </a>
    <a class="ha-card" data-t="equity" href="/blog/hate-crime-nypd/">
      <div class="ha-art"><svg viewBox="0 0 48 48"><path d="M24 4l17 7v12c0 10-7 17-17 21C14 40 7 33 7 23V11z"/><path d="M17 31V22M24 31V15M31 31V25"/></svg></div>
      <div class="ha-body"><span class="ha-meta">Data story · 2023</span><h3>NYPD hate crimes</h3><p>Exploring hate crime data in New York City and what it means for community safety.</p><span class="ha-go">Read it →</span></div>
    </a>
    <a class="ha-card" data-t="econ" href="/blog/astronaut-mission/">
      <div class="ha-art"><svg viewBox="0 0 48 48"><path d="M24 4c9 7 11 18 8 29H16C13 22 15 11 24 4zM16 25l-7 8v7l9-6M32 25l7 8v7l-9-6M24 38v6"/><circle cx="24" cy="18" r="4"/></svg></div>
      <div class="ha-body"><span class="ha-meta">Modeling · 2023</span><h3>Astronaut missions</h3><p>Comparing regression techniques on astronaut mission data.</p><span class="ha-go">Read it →</span></div>
    </a>
    <a class="ha-card" data-t="econ" href="/blog/tech-stocks/">
      <div class="ha-art"><svg viewBox="0 0 48 48"><path d="M6 6v36h36M12 17l9 9 7-7 13 15M41 23v11H30"/></svg></div>
      <div class="ha-body"><span class="ha-meta">Data story · 2023</span><h3>Tech giants tumble</h3><p>Have mega-cap tech stocks reached their limit? A look at the market in R.</p><span class="ha-go">Read it →</span></div>
    </a>
    <a class="ha-card" data-t="equity econ" href="/blog/racial-disparities/">
      <div class="ha-art"><svg viewBox="0 0 48 48"><path d="M2 17L24 7l22 10-22 10zM11 22v12c8 7 18 7 26 0V22M46 17v15"/></svg></div>
      <div class="ha-body"><span class="ha-meta">Data story · 2019</span><h3>Race and student loan debt</h3><p>Patterns and trends in student debt across racial groups, explored and visualized in R.</p><span class="ha-go">Read it →</span></div>
    </a>
  </div>
</div>

<!-- Timeline: each <li> is one step -->
<div class="ha-section">
  <h2>How I got here</h2>
  <ul class="ha-tl">
    <li><small>Now</small><h3>Master’s in Business Analytics</h3><p>Working toward a career in business intelligence, with a special interest in pharma and healthcare.</p></li>
    <li><small>Now</small><h3>English language (ELL) tutor</h3><p>Helping English learners build confidence, and getting very good at explaining complicated things simply, which is half the job of a data analyst.</p></li>
    <li><small>Aug 2023 – Jan 2025</small><h3>Environmental, Health and Safety Intern, Schneider Electric</h3><p>Built centralized datasets, automated reporting, analyzed risk trends and made dashboards for executives. <a href="https://blog.se.com/life-at-schneider-electric/2024/07/25/interns-making-an-impact/" target="_blank" rel="noopener">Featured in their Intern Impact campaign →</a></p></li>
    <li><small>Undergrad</small><h3>B.S. in Economics</h3><p>Concentration in Data Science.</p></li>
  </ul>
</div>

<!-- Contact -->
<div class="ha-contact">
  <h2>Let’s talk data</h2>
  <p>I’m looking for a role in business intelligence, ideally in pharma or healthcare. I’d love to hear what you’re working on.</p>
  <div class="ha-links">
    <a href="mailto:abdirahodan@gmail.com">Email me</a>
    <button type="button" id="ha-copy">Copy email</button>
    <a target="_blank" rel="noopener" href="https://www.linkedin.com/in/hodanabdirahman">LinkedIn</a>
    <a target="_blank" rel="noopener" href="https://public.tableau.com/app/profile/abdirahodan/vizzes">Tableau</a>
  </div>
  <p class="ha-mail">abdirahodan@gmail.com</p>
</div>

</div>
<script>
(function(){
  var words=['decisions','businesses','healthcare','communities'],r=document.getElementById('ha-rot'),i=0;
  if(!window.matchMedia('(prefers-reduced-motion: reduce)').matches)
    setInterval(function(){r.classList.add('out');setTimeout(function(){i=(i+1)%words.length;r.textContent=words[i];r.classList.remove('out');},360);},2600);
  document.getElementById('ha-copy').addEventListener('click',function(e){
    var b=e.currentTarget,done=function(t){b.textContent=t;setTimeout(function(){b.textContent='Copy email';},2200);};
    try{navigator.clipboard.writeText('abdirahodan@gmail.com').then(function(){done('Copied!');},function(){done('abdirahodan@gmail.com');});}catch(x){done('abdirahodan@gmail.com');}
  });
  var box=document.getElementById('ha-chips');
  box.addEventListener('click',function(e){
    var c=e.target.closest('.ha-chip');if(!c)return;
    var f=c.getAttribute('data-f');
    box.querySelectorAll('.ha-chip').forEach(function(x){x.setAttribute('aria-pressed',x===c);});
    document.querySelectorAll('.ha-card').forEach(function(k){k.hidden=f!=='all'&&k.getAttribute('data-t').split(' ').indexOf(f)<0;});
  });
})();
</script>
