# kavinsridhar0.github.io
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MIS 301 – Midterm 2 Practice Questions</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=Source+Serif+4:ital,opsz,wght@0,8..60,300;0,8..60,400;0,8..60,600;1,8..60,300&display=swap" rel="stylesheet">
<style>
  :root {
    --burnt-orange: #BF5700;
    --dark: #1a1008;
    --cream: #FAF6EF;
    --parchment: #F0E8D8;
    --ink: #2c1f0e;
    --muted: #7a6a55;
    --rule: #d4c4a8;
    --correct-bg: #f5f0e8;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'Source Serif 4', Georgia, serif;
    background: var(--cream);
    color: var(--ink);
    font-size: 15.5px;
    line-height: 1.75;
  }

  header {
    background: var(--burnt-orange);
    color: white;
    padding: 3rem 4rem 2.5rem;
    position: relative;
    overflow: hidden;
  }
  header::before {
    content: 'CH6–10';
    font-family: 'Playfair Display', serif;
    font-size: 11rem;
    font-weight: 900;
    color: rgba(255,255,255,0.06);
    position: absolute;
    right: -1rem;
    top: -1rem;
    line-height: 1;
    pointer-events: none;
  }
  header .eyebrow {
    font-size: 0.75rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    opacity: 0.85;
    margin-bottom: 0.4rem;
  }
  header h1 {
    font-family: 'Playfair Display', serif;
    font-size: 2.2rem;
    line-height: 1.15;
    margin-bottom: 0.6rem;
  }
  header p {
    opacity: 0.88;
    font-size: 0.95rem;
    font-style: italic;
  }

  main {
    max-width: 820px;
    margin: 0 auto;
    padding: 3rem 2rem 5rem;
  }

  .topic-strip {
    background: var(--parchment);
    border: 1px solid var(--rule);
    border-radius: 4px;
    padding: 1.2rem 1.6rem;
    margin-bottom: 3rem;
    font-size: 0.85rem;
    color: var(--muted);
  }
  .topic-strip strong { color: var(--ink); }
  .topic-strip ul {
    list-style: none;
    display: flex; flex-wrap: wrap; gap: 0.3rem 1.2rem;
    margin-top: 0.5rem;
  }
  .topic-strip ul li::before { content: '▸ '; color: var(--burnt-orange); }

  .question {
    margin-bottom: 3.2rem;
    padding-bottom: 3rem;
    border-bottom: 1px solid var(--rule);
    page-break-inside: avoid;
  }
  .question:last-child { border-bottom: none; }

  .q-header {
    display: flex;
    align-items: baseline;
    gap: 0.9rem;
    margin-bottom: 0.8rem;
  }
  .q-number {
    font-family: 'Playfair Display', serif;
    font-size: 1.7rem;
    font-weight: 700;
    color: var(--burnt-orange);
    line-height: 1;
    min-width: 2.2rem;
  }
  .q-topic {
    font-size: 0.72rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--muted);
    border: 1px solid var(--rule);
    padding: 0.15rem 0.55rem;
    border-radius: 2px;
  }

  .scenario {
    background: var(--parchment);
    border-left: 3px solid var(--burnt-orange);
    padding: 0.9rem 1.2rem;
    margin-bottom: 1rem;
    font-size: 0.97rem;
    color: var(--ink);
    font-style: italic;
  }

  .stem {
    font-weight: 600;
    font-style: normal;
    margin-bottom: 0.9rem;
    font-size: 1rem;
  }

  .options { list-style: none; }
  .options li {
    display: flex;
    gap: 0.7rem;
    padding: 0.45rem 0.6rem;
    border-radius: 3px;
    margin-bottom: 0.25rem;
  }
  .opt-label {
    font-weight: 700;
    color: var(--burnt-orange);
    min-width: 1.2rem;
    font-size: 0.95rem;
  }

  .answer-block {
    margin-top: 1.2rem;
    background: var(--correct-bg);
    border: 1px solid var(--rule);
    border-radius: 4px;
    padding: 1rem 1.3rem;
    font-size: 0.93rem;
  }
  .answer-line {
    font-family: 'Playfair Display', serif;
    font-size: 1rem;
    color: var(--burnt-orange);
    margin-bottom: 0.5rem;
    font-weight: 700;
  }
  .explanation { color: var(--ink); line-height: 1.7; }

  @media print {
    body { background: white; font-size: 11pt; }
    header { background: #BF5700 !important; -webkit-print-color-adjust: exact; }
    .answer-block { break-inside: avoid; }
    .question { break-inside: avoid; }
  }
</style>
</head>
<body>

<header>
  <div class="eyebrow">The University of Texas at Austin · McCombs School of Business</div>
  <h1>MIS 301: Midterm 2 Practice Exam<br>Chapters 6–10 · 20 Scenario-Based Questions</h1>
  <p>Moore's Law · Software · Open Source · Cloud &amp; SaaS · Software Development · Application &amp; Analysis Level</p>
</header>

<main>

  <div class="topic-strip">
    <strong>Topics covered (Chapters 6–10):</strong>
    <ul>
      <li>Moore's Law &amp; Price Elasticity</li>
      <li>Volatile vs. Non-Volatile Memory</li>
      <li>Storage Capacity vs. Bandwidth</li>
      <li>Parallel Computing</li>
      <li>eWaste</li>
      <li>Operating Systems</li>
      <li>ERP, CRM, SCM, BI Systems</li>
      <li>DBMS</li>
      <li>Open Source Software (OSS)</li>
      <li>Total Cost of Ownership (TCO)</li>
      <li>Cloud Computing / SaaS / PaaS / IaaS</li>
      <li>Service Level Agreements (SLA)</li>
      <li>Entry Barriers &amp; Cloud</li>
      <li>Agile vs. Waterfall</li>
      <li>Triple Constraint</li>
      <li>Feature Creep / Scope Creep</li>
      <li>Citizen Developer / LCNC</li>
      <li>Software Development Lifecycle</li>
    </ul>
  </div>

  <!-- ═══════════════════════════════════════════════════
       Q1 — Moore's Law & Price Elasticity (Ch 6)
  ════════════════════════════════════════════════════ -->
  <div class="question">
    <div class="q-header">
      <span class="q-number">1</span>
      <span class="q-topic">Ch 6 — Moore's Law &amp; Price Elasticity</span>
    </div>
    <div class="scenario">
      In 2005, a basic digital camera that could store about 500 photos cost roughly $400 and was mostly bought by photography enthusiasts. By 2015, a smartphone with far greater image quality and storage cost around $150, and nearly every college student owned one. The price drop did not simply reflect smarter marketing — it reflected a fundamental change in the cost of the processors and memory chips inside those devices. That lower cost pulled millions of new buyers into the market who had not considered buying a camera before.
    </div>
    <p class="stem">Which combination of concepts BEST explains both the dramatic price decline and the surge in new buyers?</p>
    <ul class="options">
      <li><span class="opt-label">A.</span> Open source software and SaaS, because making the device software free to use drove down the cost and attracted more customers.</li>
      <li><span class="opt-label">B.</span> Moore's Law and price elasticity of demand, because the doubling of processing power per dollar over time lowered hardware costs, and the lower price brought a much larger and more price-sensitive group of buyers into the market.</li>
      <li><span class="opt-label">C.</span> The software development lifecycle and total cost of ownership, because shorter development cycles reduced device prices and lower ongoing costs attracted budget-conscious buyers.</li>
      <li><span class="opt-label">D.</span> Parallel computing and service level agreements, because chips that ran multiple processes simultaneously lowered production costs and guaranteed buyers a minimum level of device performance.</li>
    </ul>
    <div class="answer-block">
      <div class="answer-line">Correct Answer: B</div>
      <div class="explanation">Moore's Law describes the trend of computing power roughly doubling every two years while cost per unit of performance falls — exactly what drove the dramatic price decline in the scenario. Price elasticity of demand explains why that price drop expanded the market so significantly: when price falls, the quantity demanded rises, particularly among buyers who were previously priced out. Option A is wrong because OSS and SaaS describe software delivery models, not the chip-cost trend that made the hardware affordable. Option C misapplies the software development lifecycle and TCO, which are project and IT management concepts, not explanations for consumer hardware price trends. Option D misuses parallel computing and SLA; while parallel chips contribute to performance improvements, SLAs are contractual service guarantees, not market-demand phenomena.</div>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════════
       Q2 — Volatile vs. Non-Volatile Memory (Ch 6)
  ════════════════════════════════════════════════════ -->
  <div class="question">
    <div class="q-header">
      <span class="q-number">2</span>
      <span class="q-topic">Ch 6 — Volatile vs. Non-Volatile Memory</span>
    </div>
    <div class="scenario">
      Jasmine is working on a 20-page group paper the night before it is due. She has been typing for two hours and has not saved her work. Suddenly, the power goes out. When the power comes back on and she restarts her laptop, she discovers that everything she typed is gone, even though the document she originally opened is still in her folder on the hard drive. Her roommate, who is a CS major, explains that this happened because of a difference in how two types of memory work.
    </div>
    <p class="stem">Which explanation BEST describes why Jasmine lost her unsaved work but not her original file?</p>
    <ul class="options">
      <li><span class="opt-label">A.</span> Her operating system crashed and deleted her active document, but the hard drive preserved the original because it uses a different file format.</li>
      <li><span class="opt-label">B.</span> Her unsaved work was held in volatile memory (RAM), which loses all data when power is cut, while her original file was stored in non-volatile memory (the hard drive), which retains data without power.</li>
      <li><span class="opt-label">C.</span> Her laptop's bandwidth was too low to save the file before the power cut, while the hard drive stores data using a faster storage protocol that is unaffected by outages.</li>
      <li><span class="opt-label">D.</span> Her document was stored in non-volatile RAM, which cannot save changes made during an active session, while the hard drive uses volatile storage that preserves the last confirmed version.</li>
    </ul>
    <div class="answer-block">
      <div class="answer-line">Correct Answer: B</div>
      <div class="explanation">Volatile memory (RAM) requires continuous power to hold data; when power is lost, everything in RAM — including unsaved work in progress — is erased. Non-volatile memory (hard drives, SSDs) retains data without a power source, so the original saved file remained intact. Option A incorrectly blames an OS crash and invents a file-format explanation that has nothing to do with memory type. Option C misuses "bandwidth," which describes data transfer speed between components or networks, not the reason unsaved work disappears during a power outage. Option D reverses the definitions — RAM is volatile, and hard drives are non-volatile — which is the exact misconception this question is designed to catch.</div>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════════
       Q3 — Storage Capacity vs. Bandwidth (Ch 6)
  ════════════════════════════════════════════════════ -->
  <div class="question">
    <div class="q-header">
      <span class="q-number">3</span>
      <span class="q-topic">Ch 6 — Storage Capacity vs. Bandwidth</span>
    </div>
    <div class="scenario">
      Marcus works part-time at a video production company. The company has a server room with twelve huge hard drives that together hold 500 terabytes of raw video footage. However, when editors try to pull a large video file from the server to work on it, they complain that loading it takes several minutes, even though the storage system has more than enough room to hold thousands of such files. The IT manager explains that the problem is not how much the system can hold — it is how fast data can move from the storage system to the editor's workstation.
    </div>
    <p class="stem">Which concept does the IT manager's explanation illustrate?</p>
    <ul class="options">
      <li><span class="opt-label">A.</span> The company has a volatile memory problem, because the server loses the file data before it finishes transferring to the editor's computer.</li>
      <li><span class="opt-label">B.</span> The company has a Moore's Law problem, because the server's processors are too old to keep up with modern video file sizes.</li>
      <li><span class="opt-label">C.</span> The company has a bandwidth problem, because storage capacity (how much data can be stored) has grown faster than bandwidth (how fast data can move), creating a bottleneck during file transfers.</li>
      <li><span class="opt-label">D.</span> The company has a parallel computing problem, because the server is processing each editor's request one at a time instead of running them simultaneously.</li>
    </ul>
    <div class="answer-block">
      <div class="answer-line">Correct Answer: C</div>
      <div class="explanation">Storage capacity refers to how much data a system can hold, while bandwidth refers to how fast data can be transferred. The scenario explicitly contrasts the large amount of space available (capacity) with the slow transfer speed (bandwidth limitation) — a classic illustration of the gap between these two concepts. Option A misapplies volatile memory; volatile memory concerns data retention without power, not transfer speed. Option B incorrectly applies Moore's Law; the scenario is about a data-movement bottleneck, not about processor age or computing speed. Option D partially fits (parallel requests are a real concern in multi-user environments) but the IT manager's diagnosis focuses on the data-movement rate, not on request queuing — parallel computing describes how tasks are distributed across processors, not network or storage throughput.</div>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════════
       Q4 — eWaste (Ch 6)
  ════════════════════════════════════════════════════ -->
  <div class="question">
    <div class="q-header">
      <span class="q-number">4</span>
      <span class="q-topic">Ch 6 — eWaste</span>
    </div>
    <div class="scenario">
      A student named Priya has been replacing her smartphone every two years because newer models are dramatically faster and cheaper. After her MIS class covers Moore's Law, she starts thinking about what happens to all the old phones she has discarded. Her professor mentions that the accelerating pace of technology improvement — which makes devices feel outdated quickly — has a hidden environmental cost that most consumers do not consider when they upgrade their devices.
    </div>
    <p class="stem">Which concept MOST directly describes the environmental concern Priya's professor is raising?</p>
    <ul class="options">
      <li><span class="opt-label">A.</span> Price elasticity of demand, because lower device prices encourage more frequent buying cycles and generate more discarded products.</li>
      <li><span class="opt-label">B.</span> eWaste, because the rapid pace of technology improvement driven by Moore's Law causes consumers to discard functional electronic devices frequently, creating hazardous disposal and recycling challenges.</li>
      <li><span class="opt-label">C.</span> The consumerization of technology, because devices originally designed for business use are now being adopted by individual consumers who upgrade them more often.</li>
      <li><span class="opt-label">D.</span> Total cost of ownership, because the true cost of owning a smartphone includes the environmental cleanup costs of disposed devices that consumers do not pay directly.</li>
    </ul>
    <div class="answer-block">
      <div class="answer-line">Correct Answer: B</div>
      <div class="explanation">eWaste refers to discarded electronic devices — smartphones, laptops, tablets — that contain hazardous materials and create serious environmental and recycling challenges. The connection to Moore's Law is direct: because computing power improves so rapidly, devices become obsolete faster, encouraging consumers to replace them more frequently and discard the old ones. Option A correctly identifies a mechanism (price elasticity → more purchases → more discards) but names a different concept; the professor is naming the environmental phenomenon, not the demand curve. Option C describes the consumerization of technology, which is about enterprise tools migrating to personal use — not about disposal of old devices. Option D's use of TCO is partially interesting but TCO is an organizational IT cost concept, and the scenario describes a broader environmental policy issue, not a firm's software procurement decision.</div>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════════
       Q5 — Operating Systems (Ch 7)
  ════════════════════════════════════════════════════ -->
  <div class="question">
    <div class="q-header">
      <span class="q-number">5</span>
      <span class="q-topic">Ch 7 — Operating Systems</span>
    </div>
    <div class="scenario">
      Tyler is a sophomore who just started learning to build simple apps. He notices that when he writes code to display a window on screen, he does not have to write instructions telling the computer how to talk to the graphics card, manage the screen's pixels, or allocate memory. His CS tutor explains that Tyler does not need to do any of that because another layer of software handles all those low-level hardware interactions automatically, letting Tyler focus on what the app should do rather than on how the computer's physical components work.
    </div>
    <p class="stem">Which concept BEST describes the "layer of software" the tutor is referring to?</p>
    <ul class="options">
      <li><span class="opt-label">A.</span> A database management system (DBMS), because it manages how data is organized and retrieved from storage so the programmer does not have to write storage instructions manually.</li>
      <li><span class="opt-label">B.</span> An operating system, because it manages hardware resources — such as memory, processors, and display — and provides a standard interface so programmers can build applications without writing hardware-specific code.</li>
      <li><span class="opt-label">C.</span> An ERP system, because it integrates the different functional components of Tyler's application so they work together without manual configuration.</li>
      <li><span class="opt-label">D.</span> A low code/no code (LCNC) environment, because it allows non-technical users to build applications by abstracting away the complexity of hardware interaction.</li>
    </ul>
    <div class="answer-block">
      <div class="answer-line">Correct Answer: B</div>
      <div class="explanation">An operating system (OS) sits between the hardware and the application layer. It manages physical resources — CPU, memory, display, storage — and provides standardized interfaces (APIs) so that programmers can write applications without worrying about the details of each hardware component. This is exactly what the tutor describes. Option A confuses a DBMS with an OS; a DBMS manages structured data storage and retrieval, not hardware resources or screen rendering. Option C misidentifies an ERP system, which is enterprise business software that integrates organizational functions like HR, finance, and supply chain — not a hardware management layer. Option D is partially plausible but misses the mark: LCNC tools abstract application logic for non-technical users, while the tutor is specifically describing hardware abstraction for a programmer — that is the OS's role.</div>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════════
       Q6 — ERP Systems (Ch 7)
  ════════════════════════════════════════════════════ -->
  <div class="question">
    <div class="q-header">
      <span class="q-number">6</span>
      <span class="q-topic">Ch 7 — ERP Systems</span>
    </div>
    <div class="scenario">
      Sofia just started an internship at a mid-size manufacturing company. She is surprised to discover that when the sales team confirms a large order, that information automatically updates the inventory levels, triggers a purchase request for raw materials, adjusts the production schedule, and creates an invoice in the accounting system — all without anyone re-entering the data. Her manager tells her this is not magic; it is the result of a decision the company made years ago to consolidate all of its core business functions into a single, integrated software platform.
    </div>
    <p class="stem">Which type of software MOST directly enables the automatic, cross-functional data flow Sofia observes?</p>
    <ul class="options">
      <li><span class="opt-label">A.</span> A database management system (DBMS), because it stores and retrieves data from all of the company's departments using a single structured query language.</li>
      <li><span class="opt-label">B.</span> A business intelligence (BI) system, because it analyzes data from multiple departments and automatically triggers operational actions based on what it finds.</li>
      <li><span class="opt-label">C.</span> An enterprise resource planning (ERP) system, because it integrates core business processes — sales, inventory, procurement, production, and accounting — into a unified platform that shares data across all functions in real time.</li>
      <li><span class="opt-label">D.</span> A customer relationship management (CRM) system, because it tracks all customer interactions and automatically routes order information to the other departments that need it.</li>
    </ul>
    <div class="answer-block">
      <div class="answer-line">Correct Answer: C</div>
      <div class="explanation">An ERP system integrates an organization's core business functions — sales, inventory, procurement, production, finance — into a single platform with a shared database, so that an event in one area (a confirmed sale) automatically updates all other affected areas. That is the exact behavior Sofia observes. Option A is partially right in that ERP relies on a database, but a standalone DBMS only stores and retrieves data; it does not orchestrate cross-functional business workflows. Option B misidentifies BI; BI systems analyze historical data and support decision-making, but they do not automatically trigger procurement requests or update production schedules. Option D describes a CRM, which manages customer-facing data and interactions — it does not natively integrate procurement, production, and accounting the way an ERP does.</div>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════════
       Q7 — OSS: "Enough Eyeballs" (Ch 8)
  ════════════════════════════════════════════════════ -->
  <div class="question">
    <div class="q-header">
      <span class="q-number">7</span>
      <span class="q-topic">Ch 8 — Open Source Software</span>
    </div>
    <div class="scenario">
      A small nonprofit is considering switching its website to an open source content management system. One board member is worried: "If anyone can see the source code, won't hackers find the vulnerabilities more easily?" A volunteer with a software background responds: "Actually, having thousands of independent developers around the world able to read, test, and submit fixes to the code means security flaws are usually spotted and patched much faster than in software where only a small internal team can see the code."
    </div>
    <p class="stem">Which principle from the open source software movement does the volunteer's response BEST illustrate?</p>
    <ul class="options">
      <li><span class="opt-label">A.</span> Total cost of ownership (TCO), because open source software's lower licensing fees mean the nonprofit can afford better security consultants to find and fix bugs.</li>
      <li><span class="opt-label">B.</span> "Given enough eyeballs, all bugs are shallow," because a large, distributed community of developers reviewing the code makes it more likely that flaws will be identified and corrected quickly.</li>
      <li><span class="opt-label">C.</span> The consumerization of technology, because software originally built for enterprise security teams is now being made available to non-technical nonprofit users.</li>
      <li><span class="opt-label">D.</span> A service level agreement (SLA), because the open source community commits to maintaining a minimum standard of security and uptime for organizations that adopt the software.</li>
    </ul>
    <div class="answer-block">
      <div class="answer-line">Correct Answer: B</div>
      <div class="explanation">"Given enough eyeballs, all bugs are shallow" is a foundational principle of the open source movement, attributed to Eric Raymond. It means that when source code is publicly accessible, a large global community of developers can inspect it, which increases the probability that security flaws and bugs will be found and fixed quickly — the exact argument the volunteer makes. Option A raises a real TCO benefit of OSS but TCO is about total cost of ownership over time, not the security-through-transparency argument the volunteer is making. Option C misapplies consumerization of technology, which describes enterprise tools migrating to personal/consumer devices, not community-based security review. Option D misidentifies an SLA; SLAs are formal contractual commitments from a vendor, not a community norm, and open source projects generally do not provide SLAs.</div>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════════
       Q8 — OSS: TCO & Risks (Ch 8)
  ════════════════════════════════════════════════════ -->
  <div class="question">
    <div class="q-header">
      <span class="q-number">8</span>
      <span class="q-topic">Ch 8 — OSS &amp; Total Cost of Ownership</span>
    </div>
    <div class="scenario">
      A student-run e-commerce club is building an online store for a charity project. One member suggests using a well-known open source shopping platform because it is free to download and has thousands of free plug-in extensions. Another member points out that someone will still need to spend time installing it, customizing it, keeping it updated, and fixing problems when they break — and that none of them have done this before, so they might need to pay a developer for help eventually.
    </div>
    <p class="stem">The second member is raising a concern about which concept?</p>
    <ul class="options">
      <li><span class="opt-label">A.</span> Feature creep, because adding too many free plug-ins will make the project grow beyond its original scope and cause delays.</li>
      <li><span class="opt-label">B.</span> Total cost of ownership (TCO), because the true cost of using the software includes not just the zero purchase price but also installation, customization, maintenance, and potential support costs over its entire useful life.</li>
      <li><span class="opt-label">C.</span> The triple constraint, because the club cannot manage scope, time, and cost simultaneously when dealing with a complex open source platform.</li>
      <li><span class="opt-label">D.</span> A service level agreement (SLA), because the open source platform does not guarantee uptime or technical support the way a paid vendor would.</li>
    </ul>
    <div class="answer-block">
      <div class="answer-line">Correct Answer: B</div>
      <div class="explanation">Total cost of ownership (TCO) captures all costs associated with a system over its full life — not just the purchase price, but also installation, configuration, training, maintenance, upgrades, and support. The second member is specifically pointing out that "free to download" does not mean free to own and operate, which is the classic TCO argument against treating the sticker price as the full cost. Option A (feature creep) describes the uncontrolled expansion of project requirements, not the hidden ongoing costs of a software platform. Option C (triple constraint) is about the trade-off between scope, time, and cost in project management, which is a related but distinct concept — the second member is not describing a project trade-off; they are identifying hidden costs. Option D is partially correct in spirit but SLA is a contractual concept, not the right label for a cost-structure analysis.</div>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════════
       Q9 — OSS: Business Models (Ch 8)
  ════════════════════════════════════════════════════ -->
  <div class="question">
    <div class="q-header">
      <span class="q-number">9</span>
      <span class="q-topic">Ch 8 — OSS Business Models</span>
    </div>
    <div class="scenario">
      Diego's uncle runs a small regional bank and is evaluating software options for the bank's internal data systems. A sales rep visits and proposes a solution built on a well-known open source database, but the company charges a substantial annual fee for a hardened, certified version with guaranteed security patches, 24/7 phone support, and legal liability coverage in case of a data breach. The uncle is confused: "I thought open source was free. Why should I pay them?" Diego, who just finished his MIS class, tries to explain the business model.
    </div>
    <p class="stem">Which explanation BEST describes why the company can charge for a product built on free open source software?</p>
    <ul class="options">
      <li><span class="opt-label">A.</span> The company is violating open source licensing terms by charging for software that is supposed to be free, and the bank should negotiate a lower price.</li>
      <li><span class="opt-label">B.</span> The company is using a common OSS business model in which the base software is free, but the firm charges for value-added services like enterprise support, certified builds, security guarantees, and legal protection that the community version does not provide.</li>
      <li><span class="opt-label">C.</span> The company is practicing vertical integration by owning both the open source code and the support services, which allows it to charge a premium for a bundled product.</li>
      <li><span class="opt-label">D.</span> The company is offering a SaaS product, and the annual fee is a subscription that gives the bank access to the software over the cloud rather than requiring a permanent license purchase.</li>
    </ul>
    <div class="answer-block">
      <div class="answer-line">Correct Answer: B</div>
      <div class="explanation">A common and legitimate OSS business model is to offer the core software freely while charging for enterprise-grade services: security-hardened builds, certified patches, guaranteed uptime, 24/7 support, and legal indemnification. Companies like Red Hat (Linux) made billions this way. The bank is not paying for the code — it is paying for professional accountability and risk management around that code. Option A is incorrect; most OSS licenses explicitly permit commercial distribution and value-added services. Option C misapplies vertical integration, which describes a firm controlling multiple supply chain stages, not a software-plus-support bundle. Option D may partially describe the delivery model, but the question is about why a fee exists on top of free software — which is the support/services business model, not specifically a SaaS distinction.</div>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════════
       Q10 — SaaS vs. Traditional Licensing (Ch 9)
  ════════════════════════════════════════════════════ -->
  <div class="question">
    <div class="q-header">
      <span class="q-number">10</span>
      <span class="q-topic">Ch 9 — SaaS vs. Traditional Licensing</span>
    </div>
    <div class="scenario">
      Aaliyah manages operations for a ten-person marketing startup. She needs project management software for the team. Option 1 is a traditional software package: a one-time payment of $3,000 for a permanent license, installed on each computer. Updates cost extra, and each computer needs IT setup time. Option 2 is a subscription service: $50 per user per month, accessible through any web browser, with automatic updates included and no installation required. Aaliyah prefers Option 2 even though it will cost more over three years.
    </div>
    <p class="stem">Option 2 is BEST described as which type of software delivery model, and what is the PRIMARY reason a startup like Aaliyah's might prefer it despite the higher long-term cost?</p>
    <ul class="options">
      <li><span class="opt-label">A.</span> Platform as a Service (PaaS); startups prefer PaaS because it gives developers a ready-made environment to build and test new applications without managing the underlying servers.</li>
      <li><span class="opt-label">B.</span> Software as a Service (SaaS); startups prefer SaaS because it eliminates large upfront capital costs, reduces IT maintenance burden, and allows the team to access the software from any device with predictable monthly expenses.</li>
      <li><span class="opt-label">C.</span> Infrastructure as a Service (IaaS); startups prefer IaaS because renting virtual computing infrastructure month-to-month is more flexible than owning physical servers outright.</li>
      <li><span class="opt-label">D.</span> Open source software; startups prefer OSS because it carries no licensing fees and can be customized by the team's developers without restriction.</li>
    </ul>
    <div class="answer-block">
      <div class="answer-line">Correct Answer: B</div>
      <div class="explanation">Software as a Service (SaaS) delivers applications over the internet on a subscription basis, with no local installation and automatic updates managed by the vendor. The key appeal for small firms and startups is that SaaS eliminates a large upfront purchase (capital expenditure), turns software cost into a predictable operating expense, removes the need for internal IT setup and maintenance, and allows users to access it from any browser. Option A describes PaaS, which is a developer-focused service for building and deploying applications — not a finished, ready-to-use project management tool for end users. Option C describes IaaS, which is virtual computing infrastructure (servers, storage, networking) rented by IT teams, not packaged business applications for end users. Option D describes OSS; nothing in the scenario indicates the software is open source, and OSS typically requires installation and internal maintenance.</div>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════════
       Q11 — Cloud & Entry Barriers (Ch 9)
  ════════════════════════════════════════════════════ -->
  <div class="question">
    <div class="q-header">
      <span class="q-number">11</span>
      <span class="q-topic">Ch 9 — Cloud Computing &amp; Entry Barriers</span>
    </div>
    <div class="scenario">
      In 2005, starting an online video streaming service required buying millions of dollars of servers, building data centers, hiring infrastructure engineers, and signing contracts with internet service providers — all before serving a single customer. By 2015, a small team of three people launched a niche streaming service in a weekend by renting all the computing power, storage, and networking they needed from a major cloud provider, paying only for what they used with no upfront hardware purchase.
    </div>
    <p class="stem">Which effect of cloud computing does the 2015 example MOST directly illustrate?</p>
    <ul class="options">
      <li><span class="opt-label">A.</span> Cloud computing increases entry barriers, because startups must now compete with established cloud providers like AWS who have massive economies of scale advantages.</li>
      <li><span class="opt-label">B.</span> Cloud computing decreases capital intensity as a barrier to entry, because startups can access enterprise-grade infrastructure on demand without large upfront hardware investments, allowing new competitors to enter markets more easily.</li>
      <li><span class="opt-label">C.</span> Cloud computing increases switching costs for startups, because once they migrate their data to a cloud provider it becomes very difficult and expensive to move to a different infrastructure.</li>
      <li><span class="opt-label">D.</span> Cloud computing lowers total cost of ownership by reducing the number of employees a firm needs to maintain its technology infrastructure over the long term.</li>
    </ul>
    <div class="answer-block">
      <div class="answer-line">Correct Answer: B</div>
      <div class="explanation">One of the most important competitive effects of cloud computing is that it dramatically lowers capital-intensity barriers to entry. In 2005, a new streaming company had to make enormous upfront hardware investments before launching — a classic capital-intensity barrier. By 2015, the same infrastructure was available as a pay-as-you-go service, meaning a small team could compete without that capital requirement. This lowers the barrier for new entrants and increases competitive pressure on incumbents. Option A is a valid market observation but reverses the directional effect on new entrants — cloud lowers barriers for startups, even if AWS itself is a giant. Option C correctly identifies that cloud vendor lock-in is a real switching-cost concern, but the scenario asks about the entry-barrier effect, not the exit-cost effect. Option D describes a TCO benefit, which is a real advantage but is not the primary competitive-market concept the scenario is testing.</div>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════════
       Q12 — Service Level Agreement (Ch 9)
  ════════════════════════════════════════════════════ -->
  <div class="question">
    <div class="q-header">
      <span class="q-number">12</span>
      <span class="q-topic">Ch 9 — Service Level Agreement (SLA)</span>
    </div>
    <div class="scenario">
      Destiny's small online tutoring platform uses a cloud hosting service to keep her website running. When she signed up, she agreed to a contract that guaranteed her website would be available and functioning at least 99.9% of the time each month. The contract also stated that if the provider failed to meet that threshold, Destiny would receive a credit on her next bill. Last month the site went down for six hours during finals week, causing her to lose bookings. She contacted the provider demanding the credit she was promised.
    </div>
    <p class="stem">Which concept does the guarantee Destiny is referring to BEST represent?</p>
    <ul class="options">
      <li><span class="opt-label">A.</span> Total cost of ownership (TCO), because the credit she is owed is part of the true cost of using the cloud service and must be factored into her technology budget.</li>
      <li><span class="opt-label">B.</span> A service level agreement (SLA), because it is a formal contract between Destiny and the cloud provider that defines the minimum performance standard (uptime) the provider must deliver and the remedy if it fails.</li>
      <li><span class="opt-label">C.</span> Open source licensing, because cloud providers that use open source infrastructure are contractually obligated to share their uptime performance data with customers.</li>
      <li><span class="opt-label">D.</span> Feature creep, because the provider added uptime guarantees and credit clauses to the contract beyond the original scope of the hosting service Destiny expected to receive.</li>
    </ul>
    <div class="answer-block">
      <div class="answer-line">Correct Answer: B</div>
      <div class="explanation">A Service Level Agreement (SLA) is a formal contract between a service provider and a customer that specifies the level of service the customer can expect — commonly including uptime percentage, response time, and remedies for failure to meet those standards. Destiny's 99.9% uptime guarantee with a credit remedy is a textbook SLA. Option A describes TCO, which is a framework for evaluating all costs of a technology decision over time — not the contractual uptime guarantee. Option C invents a connection between OSS and uptime disclosure that has no basis in MIS course content. Option D misapplies feature creep, which is the uncontrolled addition of features to a software project — the contractual clauses in an SLA are standard terms, not scope expansion.</div>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════════
       Q13 — PaaS vs IaaS (Ch 9)
  ════════════════════════════════════════════════════ -->
  <div class="question">
    <div class="q-header">
      <span class="q-number">13</span>
      <span class="q-topic">Ch 9 — PaaS vs. IaaS</span>
    </div>
    <div class="scenario">
      Two student teams are building apps for a class project. Team A wants the most flexibility possible: they want to choose their own operating system, configure their own web server software, and control every layer of their environment, even though it means more setup work. Team B wants to focus entirely on writing their application code and not worry about any server configuration, operating system updates, or runtime environments — they just want to deploy their code and have it run.
    </div>
    <p class="stem">Which cloud service models BEST match Team A's and Team B's needs, respectively?</p>
    <ul class="options">
      <li><span class="opt-label">A.</span> Team A should use SaaS, and Team B should use IaaS, because SaaS offers maximum configuration flexibility and IaaS provides a pre-built application environment for developers.</li>
      <li><span class="opt-label">B.</span> Team A should use IaaS, and Team B should use PaaS, because IaaS provides raw virtual infrastructure that can be configured at every layer, while PaaS provides a managed development and deployment environment so developers can focus only on code.</li>
      <li><span class="opt-label">C.</span> Team A should use PaaS, and Team B should use SaaS, because PaaS allows teams to configure their own infrastructure, while SaaS gives developers a pre-built coding environment in the browser.</li>
      <li><span class="opt-label">D.</span> Both teams should use SaaS, because it is the most flexible cloud model and supports both infrastructure configuration and application development in a single platform.</li>
    </ul>
    <div class="answer-block">
      <div class="answer-line">Correct Answer: B</div>
      <div class="explanation">IaaS (Infrastructure as a Service) provides virtualized computing resources — servers, storage, networking — that users can configure from the OS level up, offering maximum control. Team A's desire to choose their OS and configure their web server is a classic IaaS use case. PaaS (Platform as a Service) provides a managed environment — runtime, middleware, development tools — where developers deploy code without managing the underlying infrastructure. Team B's desire to just write and deploy code without server configuration is a classic PaaS use case. Option A reverses the definitions: SaaS is a finished application (like Gmail), not a configurable infrastructure layer. Option C also reverses the definitions: PaaS does not allow teams to configure their own infrastructure at the OS level — that is IaaS. Option D is wrong because SaaS is the least flexible model for developers; it is a finished product, not an infrastructure or development platform.</div>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════════
       Q14 — Agile vs. Waterfall (Ch 10)
  ════════════════════════════════════════════════════ -->
  <div class="question">
    <div class="q-header">
      <span class="q-number">14</span>
      <span class="q-topic">Ch 10 — Agile vs. Waterfall</span>
    </div>
    <div class="scenario">
      Two software teams at a company are each building a new internal tool. Team X is building a payroll system for a government contractor. The project has very strict legal requirements that cannot change, a fixed budget, and a hard deadline. Once specifications are agreed upon and approved by regulators, making changes would require a lengthy re-approval process. Team Y is building a new customer-facing mobile app. The marketing team is unsure exactly which features users will want, and they expect user feedback during development to shape the final product significantly.
    </div>
    <p class="stem">Which development methodology is MOST appropriate for Team X, and which is MOST appropriate for Team Y?</p>
    <ul class="options">
      <li><span class="opt-label">A.</span> Team X should use Agile, and Team Y should use Waterfall, because Agile handles fixed legal requirements well and Waterfall adapts easily to changing customer feedback.</li>
      <li><span class="opt-label">B.</span> Both teams should use Agile, because iterative development and frequent feedback loops produce better software outcomes in all project types.</li>
      <li><span class="opt-label">C.</span> Team X should use Waterfall, and Team Y should use Agile, because Waterfall suits projects with stable, fully defined requirements and regulatory constraints, while Agile suits projects where requirements are expected to evolve based on user feedback.</li>
      <li><span class="opt-label">D.</span> Team X should use Agile, and Team Y should use Waterfall, because Agile's short sprints help meet government deadlines and Waterfall's rigid phases give the marketing team time to finalize requirements before development begins.</li>
    </ul>
    <div class="answer-block">
      <div class="answer-line">Correct Answer: C</div>
      <div class="explanation">Waterfall is a sequential, phase-by-phase methodology that works best when requirements are clearly defined, stable, and unlikely to change — making it well-suited for regulatory environments like Team X's government payroll system. Agile uses short iterative development cycles (sprints) with frequent user feedback, making it ideal when requirements are uncertain and expected to evolve — exactly Team Y's situation. Option A reverses the two methodologies; Agile is poorly suited to environments where regulatory constraints prohibit mid-project changes. Option B overstates Agile's universality; for strictly regulated, fixed-scope systems, the sequential control of Waterfall is often more appropriate. Option D also reverses the methods and mischaracterizes both: Agile's short sprints do not specifically help with government-deadline compliance, and Waterfall is not designed to wait for marketing teams to "finalize requirements" in a customer-discovery context.</div>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════════
       Q15 — Feature Creep / Scope Creep (Ch 10)
  ════════════════════════════════════════════════════ -->
  <div class="question">
    <div class="q-header">
      <span class="q-number">15</span>
      <span class="q-topic">Ch 10 — Feature Creep (Scope Creep)</span>
    </div>
    <div class="scenario">
      A student club's tech committee agreed in September to build a simple event sign-up website by October 15th. The original plan was a homepage, a calendar, and a sign-up form. By mid-October, the project was three weeks behind schedule. When the committee reviewed what had happened, they found that the club president had added a live chat feature in week two, the treasurer had requested an automatic dues-collection tool in week three, and the social chair had asked for an event photo gallery in week four — none of which were in the original plan. The developer had tried to accommodate every request.
    </div>
    <p class="stem">Which concept BEST describes the primary reason the project fell behind schedule?</p>
    <ul class="options">
      <li><span class="opt-label">A.</span> A violation of the software development lifecycle, because the team skipped the testing phase and moved directly to adding new features requested by stakeholders.</li>
      <li><span class="opt-label">B.</span> Feature creep (scope creep), because the project's requirements grew continuously beyond the original agreed-upon scope, adding work and pushing back the deadline without a formal change process.</li>
      <li><span class="opt-label">C.</span> An Agile methodology failure, because the team did not hold proper sprint retrospectives to manage stakeholder requests between iterations.</li>
      <li><span class="opt-label">D.</span> A triple constraint problem caused by reducing the budget, because fewer resources forced the developer to take longer to complete each new feature that was added.</li>
    </ul>
    <div class="answer-block">
      <div class="answer-line">Correct Answer: B</div>
      <div class="explanation">Feature creep (also called scope creep) is the gradual, uncontrolled expansion of a project's requirements beyond what was originally agreed upon. The scenario is a textbook example: three separate stakeholders each added new features informally, and the developer tried to accommodate all of them, causing the project to grow in scope and fall behind. Option A incorrectly identifies an SDLC failure; there is no mention of skipping testing — the problem is the uncontrolled addition of new requirements. Option C misidentifies this as an Agile failure; the scenario does not describe an Agile process at all, and the retrospective is a specific Agile ceremony, not a universal project requirement. Option D invents a budget cut that the scenario never mentions; the triple constraint involves scope, time, and cost, but the scenario does not describe a resource reduction — it describes scope expansion.</div>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════════
       Q16 — Triple Constraint (Ch 10)
  ════════════════════════════════════════════════════ -->
  <div class="question">
    <div class="q-header">
      <span class="q-number">16</span>
      <span class="q-topic">Ch 10 — Triple Constraint</span>
    </div>
    <div class="scenario">
      Kenji is the student project manager for a campus app that lets students report broken equipment in campus buildings. With two weeks left before launch, the university's facilities director asks the team to add a feature that automatically routes each report to the correct department based on the type of equipment. Kenji's developer says the new feature is doable but will take at least two extra weeks of work. Kenji tells the director: "We can add that feature, but we will need to either push the launch back by two weeks, hire an additional developer for the next two weeks, or remove two other planned features to make room."
    </div>
    <p class="stem">Kenji's response BEST illustrates which concept in software project management?</p>
    <ul class="options">
      <li><span class="opt-label">A.</span> The Agile methodology, because Kenji is offering the director a choice between sprint options in an iterative development cycle.</li>
      <li><span class="opt-label">B.</span> The triple constraint, because adding scope (a new feature) forces a trade-off with time (delay the launch), cost (hire more help), or quality/scope (remove other features) — and all three cannot be kept fixed simultaneously.</li>
      <li><span class="opt-label">C.</span> Feature creep, because the facilities director is requesting an addition that was not in the original project plan, and the team should refuse to add it to protect the original timeline.</li>
      <li><span class="opt-label">D.</span> A service level agreement, because Kenji is negotiating performance commitments with the facilities director before agreeing to deliver the new functionality.</li>
    </ul>
    <div class="answer-block">
      <div class="answer-line">Correct Answer: B</div>
      <div class="explanation">The triple constraint (also called the project management triangle) states that a project is bounded by three interdependent factors: scope, time, and cost. If one changes, at least one of the others must also change. Kenji's three options — delay the launch (time), hire more help (cost), or cut other features (scope) — are a direct application of this principle. Option A incorrectly labels this as Agile; Kenji is describing a constraint trade-off, not selecting sprint tasks. Option C correctly identifies that the director's request is an addition (scope creep risk), but the question asks which concept Kenji's specific response illustrates — the three-way trade-off is the triple constraint, not feature creep itself. Option D misidentifies an SLA; SLAs are formal service contracts with uptime or performance standards, not internal project trade-off discussions.</div>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════════
       Q17 — Citizen Developer / LCNC (Ch 10)
  ════════════════════════════════════════════════════ -->
  <div class="question">
    <div class="q-header">
      <span class="q-number">17</span>
      <span class="q-topic">Ch 10 — Citizen Developer &amp; LCNC</span>
    </div>
    <div class="scenario">
      Rachel is an HR coordinator at a mid-size company with no coding background. Her department tracks employee training completions using a shared spreadsheet, which is error-prone and hard to update. She hears about a visual drag-and-drop tool that lets non-technical employees build simple internal apps using pre-built templates and connectors — no writing of code required. After a few hours of practice, Rachel builds a basic training tracker app that automatically sends reminder emails, logs completions, and generates a weekly summary report.
    </div>
    <p class="stem">Which two concepts does Rachel's situation BEST illustrate?</p>
    <ul class="options">
      <li><span class="opt-label">A.</span> Parallel computing and volatile memory, because the app processes multiple employee records at the same time and the data is stored temporarily during each session.</li>
      <li><span class="opt-label">B.</span> A citizen developer using a low code/no code (LCNC) environment, because Rachel is a non-technical business user who built a functional application without writing traditional code, using a visual tool designed for that purpose.</li>
      <li><span class="opt-label">C.</span> SaaS and an ERP system, because Rachel is subscribing to a cloud-delivered software service that integrates HR, email, and reporting functions across the organization.</li>
      <li><span class="opt-label">D.</span> The Waterfall methodology and a DBMS, because Rachel followed a sequential planning process and used a database system to store and retrieve the training completion records.</li>
    </ul>
    <div class="answer-block">
      <div class="answer-line">Correct Answer: B</div>
      <div class="explanation">A citizen developer is a non-technical business user who builds applications or automates workflows using tools designed for that purpose. A low code/no code (LCNC) environment is exactly such a tool — it allows users to build functional apps through visual interfaces and pre-built components without writing traditional programming code. Rachel is a citizen developer, and the drag-and-drop tool is an LCNC environment. Option A misapplies parallel computing and volatile memory, which are hardware concepts unrelated to a non-technical user building an HR app. Option C partially fits (the tool might be SaaS-delivered), but an ERP system is a large-scale enterprise platform that integrates an entire organization's core processes — Rachel's training tracker is a focused departmental tool, not an ERP. Option D is unsupported; the scenario gives no evidence of Waterfall planning phases, and a DBMS is a structured database management system, not the same as a drag-and-drop app builder.</div>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════════
       Q18 — Why Tech Projects Fail (Ch 10)
  ════════════════════════════════════════════════════ -->
  <div class="question">
    <div class="q-header">
      <span class="q-number">18</span>
      <span class="q-topic">Ch 10 — Why Technology Projects Fail</span>
    </div>
    <div class="scenario">
      A regional grocery chain spent two years and $4 million building a custom inventory management system. When it launched, employees refused to use it because the interface was confusing, it did not match the way store managers actually tracked stock, and no one had asked the store-level staff for input during the design process. Within six months the company scrapped the system and went back to spreadsheets, losing the entire investment. An outside consultant concluded that the system failed not because the technology was bad, but because the people who would use it were never consulted.
    </div>
    <p class="stem">Which factor in technology project failure does this scenario MOST directly illustrate?</p>
    <ul class="options">
      <li><span class="opt-label">A.</span> Feature creep, because the development team added too many complex features that made the interface confusing and went beyond what store managers needed.</li>
      <li><span class="opt-label">B.</span> A violation of Moore's Law, because the system was built on hardware that became outdated during the two-year development period, making it too slow for frontline employees to use effectively.</li>
      <li><span class="opt-label">C.</span> Failure to involve end users in the design and development process, because the system was built to technical specifications without input from the store managers and employees who would rely on it daily, resulting in a tool that did not match real workflows or needs.</li>
      <li><span class="opt-label">D.</span> A total cost of ownership miscalculation, because the company did not budget for the training and change management costs needed to get employees to adopt the new system.</li>
    </ul>
    <div class="answer-block">
      <div class="answer-line">Correct Answer: C</div>
      <div class="explanation">One of the most consistently cited causes of technology project failure is the lack of end-user involvement during design and development. When systems are built without input from the people who will use them daily, the result frequently fails to match real workflows, leading to resistance and abandonment. The consultant's conclusion — the technology was fine but users were never consulted — directly names this failure mode. Option A (feature creep) suggests excessive features were added, but the scenario describes a usability mismatch, not scope expansion. Option B misapplies Moore's Law; Moore's Law is about processing improvement over time, not about hardware becoming too slow during a two-year project. Option D raises a valid secondary concern (TCO and change management costs), but the root cause identified by the consultant is the absence of user input — a design and development failure, not a budgeting failure.</div>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════════
       Q19 — Consumerization of Technology + SaaS (Ch 9, integrated)
  ════════════════════════════════════════════════════ -->
  <div class="question">
    <div class="q-header">
      <span class="q-number">19</span>
      <span class="q-topic">Ch 9 — Consumerization of Technology (Integrated)</span>
    </div>
    <div class="scenario">
      Five years ago, if an employee at a large company needed a project management tool, they submitted a request to the IT department, waited several weeks for approval, and used whatever software IT selected and installed. Today, many employees simply sign up for a cloud-based tool using their work email and start using it that same afternoon — often without telling IT at all. One manager noted: "The tools employees use at home for personal projects are often just as powerful as anything the company provides, and they expect the same ease of use at work."
    </div>
    <p class="stem">Which concept MOST directly describes the trend the manager is observing?</p>
    <ul class="options">
      <li><span class="opt-label">A.</span> The software development lifecycle, because employees are now moving through the design, build, and deployment phases of their own personal software tools without IT oversight.</li>
      <li><span class="opt-label">B.</span> Vertical integration, because employees are taking control of both the selection and the use of technology tools, bypassing the traditional IT department supply chain.</li>
      <li><span class="opt-label">C.</span> The consumerization of technology, because consumer-grade tools have become powerful enough to meet business needs, leading employees to bring their personal technology preferences and expectations into the workplace.</li>
      <li><span class="opt-label">D.</span> Open source software adoption, because employees are using free, community-developed tools instead of the expensive proprietary software that IT departments historically purchased.</li>
    </ul>
    <div class="answer-block">
      <div class="answer-line">Correct Answer: C</div>
      <div class="explanation">The consumerization of technology describes the trend in which consumer devices, apps, and platforms — originally designed for personal use — become powerful and polished enough to be used for professional business tasks, and employees begin expecting the same quality and accessibility at work as in their personal lives. The manager's observation ("tools employees use at home are just as powerful as anything the company provides") is a direct description of this trend. Option A misapplies the SDLC; employees signing up for a SaaS tool is not the same as going through a formal software development process. Option B misuses vertical integration, which is a supply chain ownership concept, not a description of employee technology autonomy. Option D may describe one channel of this trend but is too narrow — the consumerization of technology encompasses all consumer software types, not only OSS.</div>
    </div>
  </div>

  <!-- ═══════════════════════════════════════════════════
       Q20 — Integrated: Agile, TCO, Cloud (Ch 9 + 10)
  ════════════════════════════════════════════════════ -->
  <div class="question">
    <div class="q-header">
      <span class="q-number">20</span>
      <span class="q-topic">Ch 9 &amp; 10 — Cloud + Software Development (Integrated)</span>
    </div>
    <div class="scenario">
      A student-run food delivery startup is deciding how to build its ordering platform. Option 1 is to hire a developer to build a fully custom app from scratch, paying a flat fee of $20,000, with the team controlling every design decision up front before any code is written. The team finalizes all features, the developer builds it in one long phase, and then it launches. Option 2 is to use a cloud-based SaaS platform designed for food delivery startups that charges $200 per month, launches in a week, and releases new features based on customer feedback every two weeks. The team lead recommends Option 2.
    </div>
    <p class="stem">Which TWO concepts MOST directly support the team lead's recommendation of Option 2?</p>
    <ul class="options">
      <li><span class="opt-label">A.</span> Waterfall methodology and capital intensity, because Option 2 avoids the rigid up-front planning of the custom build and eliminates the need for a large initial investment.</li>
      <li><span class="opt-label">B.</span> Moore's Law and volatile memory, because cloud platforms are faster due to continuously improving processors, and the monthly subscription model means no data is permanently stored on the startup's own hardware.</li>
      <li><span class="opt-label">C.</span> SaaS and Agile principles, because Option 2 provides a cloud-delivered application on a subscription model with no upfront infrastructure cost, and its two-week feature release cycle based on customer feedback mirrors iterative, user-driven development.</li>
      <li><span class="opt-label">D.</span> Open source software and a service level agreement, because Option 2 is built on community-supported code and includes contractual uptime guarantees that protect the startup if the platform goes down.</li>
    </ul>
    <div class="answer-block">
      <div class="answer-line">Correct Answer: C</div>
      <div class="explanation">Option 2 is a SaaS product: it is delivered over the cloud on a subscription basis with no large upfront investment, automatic updates, and immediate deployment — all classic SaaS characteristics. It also reflects Agile principles: rather than planning everything up front (as Option 1's single-phase build does), Option 2 releases features in short cycles based on customer feedback, which is the core idea behind iterative, user-driven development. Option A incorrectly names Waterfall, which actually describes Option 1's single-phase, fully-planned approach — not Option 2. Capital intensity correctly identifies Option 1's large upfront cost, but that labels the problem, not the concept supporting Option 2. Option B misapplies Moore's Law and volatile memory; the recommendation is not based on processor speed or memory type. Option D may contain a true secondary benefit (SaaS platforms often include SLAs) but OSS is not established in the scenario, and the question asks which concepts MOST directly support the recommendation — SaaS and Agile are the precise and primary answers.</div>
    </div>
  </div>

</main>
</body>
</html>
