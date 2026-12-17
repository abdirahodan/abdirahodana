---
## This file is the whole About page. Edit the text between the HTML tags.
title: "" # leave blank to exclude
number_categories: 0 # set to zero to exclude
---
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
  <p class="ha-bio">I’m a Business Analytics graduate student at UMass Lowell with a B.S. in Economics and a concentration in Data Science. My background includes environmental data analysis, quantitative research, and reporting automation. At Schneider Electric, I built KPI dashboards for executives and automated reporting workflows, and today I also tutor English language learners.</p>
</div>

<!-- Projects: copy one <a class="ha-card"> block to add a new project.
     data-t sets which filter it shows under: dash, health, equity or econ -->
<div class="ha-section" id="work" style="scroll-margin-top:30px">
  <h2>Things I’ve made</h2>
  <p class="ha-lead">Dashboards, research, models and data stories. Pick a topic.</p>
  <div class="ha-chips" id="ha-chips">
    <button class="ha-chip" type="button" data-f="all" aria-pressed="true">All</button>
    <button class="ha-chip" type="button" data-f="dash" aria-pressed="false">Dashboards</button>
    <button class="ha-chip" type="button" data-f="health" aria-pressed="false">Health &amp; environment</button>
    <button class="ha-chip" type="button" data-f="equity" aria-pressed="false">Cities &amp; equity</button>
    <button class="ha-chip" type="button" data-f="econ" aria-pressed="false">Economics &amp; modeling</button>
  </div>
  <div class="ha-grid">
    <a class="ha-card" data-t="dash" target="_blank" rel="noopener" href="https://public.tableau.com/app/profile/abdirahodan/viz/CompanyComplaints_16859066571650/Dashboard1">
      <div class="ha-art"><svg viewBox="0 0 48 48"><rect x="5" y="8" width="38" height="32" rx="5"/><path d="M5 17h38M14 33v-7M24 33V23M34 33v-5"/></svg></div>
      <div class="ha-body"><span class="ha-meta">Tableau dashboard · 2023</span><h3>Financial complaints</h3><p>75,000+ consumer complaints from 2011 to 2020, broken down by issue, product, state and channel, with response and dispute rates.</p><span class="ha-go">View dashboard →</span></div>
    </a>
    <a class="ha-card" data-t="dash" target="_blank" rel="noopener" href="https://public.tableau.com/app/profile/abdirahodan/viz/CustomerAnalysis_16842652385060/Dashboard1">
      <div class="ha-art"><svg viewBox="0 0 48 48"><circle cx="24" cy="24" r="18"/><circle cx="24" cy="24" r="8"/><path d="M24 6v10M31 28l9 5"/></svg></div>
      <div class="ha-body"><span class="ha-meta">Tableau dashboard · 2023</span><h3>Customer analysis</h3><p>$233M in revenue broken down by state, region, month, age group, product category and gender.</p><span class="ha-go">View dashboard →</span></div>
    </a>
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

<!-- Skills: each <li> is one skill -->
<div class="ha-section">
  <h2>What I work with</h2>
  <div class="ha-skills">
    <div><h3>Data &amp; automation</h3><ul><li>SQL</li><li>R</li><li>Python</li><li>Tableau</li><li>Power BI</li><li>Excel</li><li>Power Automate</li><li>VBA</li><li>Microsoft Forms</li></ul></div>
    <div><h3>Reporting</h3><ul><li>Executive dashboards</li><li>KPI monitoring</li><li>Data validation</li><li>Process documentation</li><li>EHS risk assessment</li></ul></div>
    <div><h3>Research &amp; collaboration</h3><ul><li>Quantitative research</li><li>Stakeholder communication</li><li>Cross-functional coordination</li><li>Workflow standardization</li></ul></div>
  </div>
</div>

<!-- Timeline: each <li> is one step -->
<div class="ha-section">
  <h2>How I got here</h2>
  <ul class="ha-tl">
    <li><small>Now · Expected Dec 2027</small><h3>M.S. in Business Analytics, UMass Lowell</h3><p>Coursework in business intelligence, data mining and data quality. I’m also expanding my knowledge of healthcare analytics: how data can improve operations, resource allocation and patient outcomes.</p></li>
    <li><small>Now</small><h3>English language (ELL) tutor</h3><p>Helping English learners build confidence, and getting very good at explaining complicated things simply, which is half the job of a data analyst.</p></li>
    <li><small>Mar 2025 – Apr 2026</small><h3>Substitute and Long-Term Business Teacher, Mechanicsburg Area School District</h3><p>Supported middle and high school classrooms, adapting instruction to what students needed while keeping an organized, welcoming place to learn.</p></li>
    <li><small>Aug 2023 – Jan 2025</small><h3>Environmental, Health and Safety Intern, Schneider Electric</h3><p>Built KPI dashboards and executive-ready visuals to track risk and safety metrics, automated data collection and reporting with Excel, Power Automate, Microsoft Forms and VBA, and helped develop a North America risk assessment protocol. <a href="https://blog.se.com/life-at-schneider-electric/2024/07/25/interns-making-an-impact/" target="_blank" rel="noopener">Featured in their Intern Impact campaign →</a></p></li>
    <li><small>Dec 2024</small><h3>B.S. in Economics and Data Science, Shippensburg University</h3><p>Dean’s List, Spring and Fall 2023. Coursework in statistics, environmental economics, microeconomics, macroeconomics, R, Python and Java.</p></li>
  </ul>
</div>

<!-- Contact -->
<div class="ha-contact">
  <h2>Let’s talk data</h2>
  <p>Want to talk data, research or a project? I’d love to hear from you.</p>
  <div class="ha-links">
    <a href="mailto:abdirahodan@gmail.com">Email me</a>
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
  var box=document.getElementById('ha-chips');
  if(location.hash==='#dashboards')setTimeout(function(){box.querySelector('[data-f=dash]').click();document.getElementById('work').scrollIntoView();},0);
  box.addEventListener('click',function(e){
    var c=e.target.closest('.ha-chip');if(!c)return;
    var f=c.getAttribute('data-f');
    box.querySelectorAll('.ha-chip').forEach(function(x){x.setAttribute('aria-pressed',x===c);});
    document.querySelectorAll('.ha-card').forEach(function(k){k.hidden=f!=='all'&&k.getAttribute('data-t').split(' ').indexOf(f)<0;});
  });
})();
</script>
