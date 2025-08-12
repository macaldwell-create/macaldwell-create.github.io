# macaldwell-create.github.io
Resume example
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Alex Morgan — Interactive Resume</title>

<!-- Chart.js CDN -->
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<!-- QR generator (minimal) -->
<script src="https://cdn.jsdelivr.net/npm/qrious@4.0.2/dist/qrious.min.js"></script>

<style>
  :root{
    --tcu-purple:#4D1979;
    --tcu-gold:#C5A45F;
    --muted:#6b6b6b;
    --bg:#f9f8fb;
    --card-white:#ffffff;
    --radius:14px;
    font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
  }
  html,body{height:100%;margin:0;background:linear-gradient(180deg,#fbf9fd 0%, #f7f6fb 100%);}
  .container{max-width:1000px;margin:32px auto;padding:24px;display:grid;grid-template-columns:320px 1fr;gap:20px;}
  .card{background:var(--card-white);border-radius:var(--radius);box-shadow:0 6px 18px rgba(18,17,24,0.06);padding:20px;}
  /* header */
  .header{grid-column:1/-1;display:flex;align-items:center;gap:20px;padding:18px;border-radius:18px;color:white;background:linear-gradient(90deg,var(--tcu-purple),#3a125f);}
  .name{font-size:28px;font-weight:700;letter-spacing:0.6px;}
  .job{font-size:14px;opacity:0.95}
  .contact{margin-left:auto;font-size:13px;display:flex;gap:12px;align-items:center;}
  .pill{background:rgba(255,255,255,0.08);padding:6px 10px;border-radius:999px;font-weight:600}
  /* sidebar */
  .sidebar {display:flex;flex-direction:column;gap:18px;}
  .photo{width:86px;height:86px;border-radius:12px;background:linear-gradient(135deg,#6a32a8,#8b59c9);display:flex;align-items:center;justify-content:center;color:white;font-weight:700;font-size:20px;}
  h3{margin:0;font-size:14px;color:var(--tcu-purple);display:flex;align-items:center;gap:8px;}
  .muted{color:var(--muted);font-size:13px}
  .skills-list{display:flex;flex-direction:column;gap:8px}
  .skill-row{display:flex;flex-direction:column;gap:6px}
  .skill-label{display:flex;justify-content:space-between;font-size:12px}
  .bar{height:8px;background:#eee;border-radius:999px;overflow:hidden}
  .bar > i{display:block;height:100%;background:linear-gradient(90deg,var(--tcu-purple),#7b3aa6);border-radius:999px}
  /* content */
  .content h4{margin-top:4px;margin-bottom:10px;color:var(--tcu-purple);font-size:15px}
  .section{margin-bottom:14px}
  .exp-item{margin-bottom:12px}
  .project-list{display:flex;flex-direction:column;gap:10px}
  .meta{color:var(--muted);font-size:13px}
  /* charts */
  .chart-card{padding:12px;border-radius:12px;background:linear-gradient(180deg,#fff,#fbfaff);border:1px solid rgba(77,25,121,0.04)}
  .controls{display:flex;gap:10px;align-items:center;margin-bottom:10px;flex-wrap:wrap}
  .btn{background:var(--tcu-purple);color:white;padding:8px 10px;border-radius:8px;border:0;cursor:pointer;font-weight:600}
  .btn.secondary{background:transparent;color:var(--tcu-purple);border:1px solid rgba(77,25,121,0.12)}
  .small{font-size:13px;padding:6px 8px}
  footer{grid-column:1/-1;text-align:center;color:var(--muted);font-size:13px;margin-top:6px}
  /* responsive */
  @media (max-width:900px){
    .container{grid-template-columns:1fr; padding:14px}
    .header{flex-wrap:wrap}
    .contact{order:3;width:100%;justify-content:flex-start}
  }
</style>
</head>
<body>

<div class="container" role="main">
  <!-- header -->
  <div class="header card" aria-label="Header">
    <div style="display:flex;flex-direction:column;">
      <div class="name">ALEX MORGAN</div>
      <div class="job">TCU Computer Science — B.S. (Minor: Finance) • Expected May 2026</div>
    </div>
    <div class="contact" aria-hidden="false">
      <div class="pill">Fort Worth, TX</div>
      <div class="pill">alex.morgan@tcu.edu</div>
      <div class="pill">github.com/alexmorgan</div>
    </div>
  </div>

  <!-- sidebar -->
  <aside class="card sidebar" aria-label="Sidebar with skills and projects">
    <div style="display:flex;gap:12px;align-items:center">
      <div class="photo" aria-hidden="true">AM</div>
      <div>
        <div style="font-weight:700">Alex Morgan</div>
        <div class="muted">Software Developer • Data Enthusiast</div>
      </div>
    </div>

    <div>
      <h3>🎯 Profile</h3>
      <p class="muted" style="margin-top:8px">Innovative TCU CS junior focused on building data-driven tools, dashboards, and campus solutions — mixing design with backend engineering.</p>
    </div>

    <div>
      <h3>🛠 Skills</h3>
      <div class="skills-list" id="skillsList" aria-live="polite">
        <!-- Dynamic skill bars inserted by JS -->
      </div>
    </div>

    <div>
      <h3>🚀 Projects</h3>
      <div class="project-list">
        <div>
          <div style="font-weight:700">HornedFrog Tracker</div>
          <div class="meta">Django web app • Google Maps • TCU Innovation Showcase — 1st place</div>
        </div>
        <div>
          <div style="font-weight:700">Personal Finance Visualizer</div>
          <div class="meta">Python + Tableau interactive budgeting tool</div>
        </div>
      </div>
    </div>

    <div style="display:flex;gap:10px;flex-direction:column">
      <button class="btn small" onclick="window.print()">Print / Save as PDF</button>
      <button class="btn secondary small" id="downloadHtmlBtn">Download HTML</button>
    </div>
  </aside>

  <!-- main content -->
  <main class="card content" aria-label="Main content with experience and charts">
    <div class="section">
      <h4>💼 Experience</h4>

      <div class="exp-item">
        <div style="display:flex;justify-content:space-between;align-items:center">
          <div><strong>Software Development Intern — Fidelity Investments</strong><div class="meta">May 2024 — Aug 2024</div></div>
          <div class="meta">Westlake, TX</div>
        </div>
        <ul>
          <li>Automated reconciliation reports with Python, reducing processing time by <strong>60%</strong>.</li>
          <li>Built a React dashboard integrating live financial APIs; deployed to staging.</li>
        </ul>
      </div>

      <div class="exp-item">
        <div style="display:flex;justify-content:space-between;align-items:center">
          <div><strong>Career Services Student Assistant — TCU Center for Career & Professional Development</strong><div class="meta">Jan 2023 — Present</div></div>
          <div class="meta">Fort Worth, TX</div>
        </div>
        <ul>
          <li>Designed an Airtable + Zapier event registration pipeline, cutting manual entry by <strong>75%</strong>.</li>
          <li>Coordinated campus career events including a 900+ attendee fair.</li>
        </ul>
      </div>
    </div>

    <div class="section chart-card" aria-label="Interactive charts">
      <div style="display:flex;justify-content:space-between;align-items:center">
        <h4>📊 Interactive Visuals</h4>
        <div style="display:flex;gap:8px;align-items:center">
          <label for="chartType" class="muted" style="font-size:13px">Chart view</label>
          <select id="chartType" class="small" aria-label="Chart type selector">
            <option value="bar">Skill Bars</option>
            <option value="radar">Skill Radar</option>
            <option value="timeline">Project Timeline</option>
          </select>
        </div>
      </div>

      <div class="controls" aria-hidden="false">
        <label><input type="checkbox" id="showTechnical" checked> Technical</label>
        <label><input type="checkbox" id="showProfessional" checked> Professional</label>
        <button id="regenQR" class="btn small">Generate QR</button>
        <div style="margin-left:auto;display:flex;gap:10px;align-items:center">
          <div id="qrcode" aria-hidden="true"></div>
        </div>
      </div>

      <div id="chartWrap" style="min-height:260px">
        <canvas id="mainChart" aria-label="Interactive chart showing skills or timeline"></canvas>
      </div>

      <div style="margin-top:12px;color:var(--muted);font-size:13px">
        Tip: hover or tap chart elements to see details. Use the checkboxes to toggle datasets.
      </div>
    </div>

    <div class="section">
      <h4>📚 Education</h4>
      <div style="display:flex;justify-content:space-between">
        <div>
          <strong>Texas Christian University</strong><div class="meta">B.S. Computer Science — Minor: Finance • GPA 3.8</div>
          <div class="meta">Expected May 2026 — Chancellor’s Scholar</div>
        </div>
        <div style="text-align:right">
          <div class="meta">Relevant coursework:</div>
          <div class="muted">Data Structures • Software Engineering • Financial Analytics • Machine Learning</div>
        </div>
      </div>
    </div>

  </main>

  <footer class="muted">Interactive resume • Built with Chart.js • TCU colors • Tips: host on GitHub Pages for sharing</footer>
</div>

<script>
/* ---------------------------
   DATA: change these values
   --------------------------- */
const resumeData = {
  contact: {
    name: "Alex Morgan",
    location: "Fort Worth, TX",
    email: "alex.morgan@tcu.edu",
    github: "github.com/alexmorgan",
    linkedin: "linkedin.com/in/alexmorgan"
  },
  skills: {
    technical: [
      {name:"Python", level:92},
      {name:"React", level:82},
      {name:"SQL", level:78},
      {name:"Java", level:74},
      {name:"HTML/CSS", level:86},
      {name:"Tableau", level:68}
    ],
    professional: [
      {name:"Event Planning", level:88},
      {name:"Data Viz", level:84},
      {name:"Agile", level:80},
      {name:"Public Speaking", level:72}
    ],
    projects: [
      {name:"HornedFrog Tracker", start:"2023-08-01", end:"2023-12-01", impact:9},
      {name:"Personal Finance Visualizer", start:"2024-01-15", end:"2024-04-01", impact:7}
    ]
  }
};

/* ---------------------------
   Build skill bars in sidebar
   --------------------------- */
function buildSkillBars(){
  const container = document.getElementById('skillsList');
  container.innerHTML = '';
  resumeData.skills.technical.slice(0,6).forEach(s=>{
    const el = document.createElement('div');
    el.className='skill-row';
    el.innerHTML = `<div class="skill-label"><span>${s.name}</span><span>${s.level}%</span></div>
      <div class="bar" aria-hidden="true"><i style="width:${s.level}%;"></i></div>`;
    container.appendChild(el);
  });
}

/* ---------------------------
   Chart.js instances
   --------------------------- */
let chart = null;

function createBarChart(includeTechnical=true, includeProfessional=true){
  const labels = [];
  const datasets = [];
  if(includeTechnical){
    labels.push(...resumeData.skills.technical.map(s=>s.name));
    datasets.push({
      label:'Technical',
      data: resumeData.skills.technical.map(s=>s.level),
      backgroundColor: resumeData.skills.technical.map(()=> 'rgba(77,25,121,0.85)'),
      borderRadius:6,
      barThickness:18
    });
  }
  if(includeProfessional){
    // merge labels (avoid duplicates)
    resumeData.skills.professional.forEach(s=>{
      if(!labels.includes(s.name)) labels.push(s.name);
    });
    // build data array aligned with labels
    const profData = labels.map(l=>{
      const item = resumeData.skills.professional.find(x=>x.name===l);
      return item ? item.level : 0;
    });
    datasets.push({
      label:'Professional',
      data: profData,
      backgroundColor: labels.map(()=> 'rgba(197,164,95,0.95)'),
      borderRadius:6,
      barThickness:18
    });
  }

  const ctx = document.getElementById('mainChart').getContext('2d');
  if(chart) chart.destroy();
  chart = new Chart(ctx, {
    type:'bar',
    data:{labels, datasets},
    options:{
      responsive:true,
      maintainAspectRatio:false,
      plugins:{legend:{position:'top'},tooltip:{mode:'index', intersect:false}},
      scales:{
        x:{ticks:{color:'#222'}},
        y:{beginAtZero:true, max:100}
      }
    }
  });
}

function createRadarChart(includeTechnical=true, includeProfessional=true){
  const labels = [];
  const datasets = [];
  if(includeTechnical){
    const techLabels = resumeData.skills.technical.map(s=>s.name);
    labels.push(...techLabels);
    datasets.push({
      label:'Technical',
      data: resumeData.skills.technical.map(s=>s.level),
      backgroundColor:'rgba(77,25,121,0.15)',
      borderColor:'rgba(77,25,121,0.9)',
      pointBackgroundColor:'rgba(77,25,121,0.9)'
    });
  }
  if(includeProfessional){
    const profLabels = resumeData.skills.professional.map(s=>s.name);
    profLabels.forEach(l=>{ if(!labels.includes(l)) labels.push(l); });
    // data aligned with labels
    const profData = labels.map(l=>{
      const item = resumeData.skills.professional.find(x=>x.name===l);
      return item ? item.level : 0;
    });
    datasets.push({
      label:'Professional',
      data: profData,
      backgroundColor:'rgba(197,164,95,0.15)',
      borderColor:'rgba(197,164,95,0.95)',
      pointBackgroundColor:'rgba(197,164,95,0.95)'
    });
  }

  const ctx = document.getElementById('mainChart').getContext('2d');
  if(chart) chart.destroy();
  chart = new Chart(ctx, {
    type:'radar',
    data:{labels,datasets},
    options:{responsive:true, maintainAspectRatio:false, plugins:{legend:{position:'top'}}}
  });
}

function createTimelineChart(){
  // timeline using horizontal bar showing duration in days
  const labels = resumeData.skills.projects.map(p=>p.name);
  const startDates = resumeData.skills.projects.map(p=>new Date(p.start));
  const endDates = resumeData.skills.projects.map(p=>new Date(p.end));
  const durations = endDates.map((ed,i)=>Math.round((ed - startDates[i])/(1000*60*60*24)));
  const startsAsDays = startDates.map(d=>Math.round(d/ (1000*60*60*24)));

  // create dataset visualized as stacked bars: offset (in days) and duration
  const ctx = document.getElementById('mainChart').getContext('2d');
  if(chart) chart.destroy();
  chart = new Chart(ctx, {
    type:'bar',
    data:{
      labels,
      datasets:[
        {label:'Start offset (days)', data: startsAsDays, backgroundColor:'rgba(0,0,0,0)', stack:'a'},
        {label:'Duration (days)', data:durations, backgroundColor:'rgba(77,25,121,0.9)', stack:'a', borderRadius:6}
      ]
    },
    options:{
      indexAxis:'y',
      responsive:true,
      maintainAspectRatio:false,
      plugins:{tooltip:{callbacks:{
        label:function(ctx){
          if(ctx.dataset.label==='Duration (days)'){
            const idx=ctx.dataIndex;
            const start = resumeData.skills.projects[idx].start;
            const end = resumeData.skills.projects[idx].end;
            return `${ctx.dataset.label}: ${ctx.raw} days • ${start} → ${end}`;
          }
          return ctx.dataset.label+': '+ctx.raw;
        }
      }},legend:{display:false}},
      scales:{
        x:{stacked:true, ticks:{color:'#222'}},
        y:{stacked:true}
      }
    }
  });
}

/* ---------------------------
   UI wiring
   --------------------------- */
document.getElementById('chartType').addEventListener('change', e=>{
  renderChart();
});
document.getElementById('showTechnical').addEventListener('change', renderChart);
document.getElementById('showProfessional').addEventListener('change', renderChart);

function renderChart(){
  const type = document.getElementById('chartType').value;
  const tech = document.getElementById('showTechnical').checked;
  const prof = document.getElementById('showProfessional').checked;
  if(type==='bar') createBarChart(tech,prof);
  else if(type==='radar') createRadarChart(tech,prof);
  else if(type==='timeline') createTimelineChart();
}

/* ---------------------------
   QR code generation
   --------------------------- */
function generateQRCode(){
  const q = new QRious({element: document.createElement('canvas'), size:80});
  // prefer current location href (works when hosted); fallback to text
  let url = location.href || 'Interactive Resume';
  q.set({value: url});
  const holder = document.getElementById('qrcode');
  holder.innerHTML = ''; holder.appendChild(q.element);
}
document.getElementById('regenQR').addEventListener('click', generateQRCode);

/* ---------------------------
   Download HTML button
   --------------------------- */
document.getElementById('downloadHtmlBtn').addEventListener('click', ()=>{
  const blob = new Blob([document.documentElement.outerHTML], {type:'text/html'});
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'alex-morgan-interactive-resume.html';
  document.body.appendChild(a); a.click(); a.remove();
});

/* ---------------------------
   Init
   --------------------------- */
buildSkillBars();
renderChart();
generateQRCode();

/* Accessibility: keyboard focus for chart controls */
document.querySelectorAll('input,select,button').forEach(el=>el.setAttribute('tabindex','0'));
</script>
</body>
</html>
