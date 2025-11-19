<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Konnaxion – Civic Workflows &amp; Module Interactions </h1>
<p>This page complements the repository README by focusing less on <em>what</em> each module is and more on <em>how they work together</em> in end‑to‑end civic workflows, how the KOA modules align, and which technical invariants hold across the stack. </p>
<hr>
<h2>1. How this differs from the README</h2>
<p>The README introduces:</p>
<ul>
<li>
<p>the KOA module model (KonnectED, Ethikos, Kreative, keenKonnect, EkoH, Smart Vote)</p>
</li>
<li>
<p>the Konvergence mythos and narrative layer</p>
</li>
<li>
<p>high‑level capabilities of each module</p>
</li>
<li>
<p>the general roadmap and conceptual foundations</p>
</li>
</ul>
<p>This wiki page instead emphasizes:</p>
<ul>
<li>
<p>end‑to‑end <strong>civic workflows</strong> (proposal → deliberation → decision → action → preservation)</p>
</li>
<li>
<p><strong>inter‑module flows</strong> of information, reputation, and decisions</p>
</li>
<li>
<p><strong>platform‑wide invariants</strong>: routes, services, real‑time stack, and analytics</p>
</li>
<li>
<p>concrete <strong>entry points</strong> for different personas (learner, facilitator, institution, developer)</p>
</li>
</ul>
<p>Use this as a “system map” to navigate both the code and the other wiki pages.</p>
<hr>
<h2>2. End‑to‑end civic workflow</h2>
<p>A typical Konnaxion cycle can be read as a pipeline:</p>
<ol>
<li>
<p><strong>Learn &amp; skill‑up — KonnectED</strong></p>
<ul>
<li>
<p>People discover resources and co‑create materials via <strong>Knowledge</strong> (<code inline="">/learn</code>, <code inline="">/course/[slug]</code>). </p>
</li>
<li>
<p>Skills are assessed and certified through <strong>CertifiKation</strong> (<code inline="">/certs</code>), feeding portfolios and credential records. </p>
</li>
</ul>
</li>
<li>
<p><strong>Frame questions &amp; deliberate — Ethikos (Korum)</strong></p>
<ul>
<li>
<p>Facilitation teams open structured debates in <strong>Korum</strong> (<code inline="">/debate</code>), where participants express nuanced stances (−3…+3) and exchange arguments. </p>
</li>
</ul>
</li>
<li>
<p><strong>Consult &amp; crowdsource proposals — Ethikos (Konsultations)</strong></p>
<ul>
<li>
<p>Institutions run <strong>Konsultations</strong> (<code inline="">/consult</code>) to gather citizen suggestions, triage proposals, and capture feedback at scale. </p>
</li>
</ul>
</li>
<li>
<p><strong>Vote &amp; prioritize — Smart Vote + EkoH</strong></p>
<ul>
<li>
<p>Decisions or rankings over options (policies, projects, proposals) are expressed as votes handled by <strong>Smart Vote</strong>, using multiple modalities (approval, ranking, rating, preferential). </p>
</li>
<li>
<p><strong>EkoH</strong> provides merit‑ and ethics‑weighted influence by computing domain‑specific expertise and ethical multipliers for voters and contributors. </p>
</li>
</ul>
</li>
<li>
<p><strong>Execute projects &amp; coordinate work — keenKonnect</strong></p>
<ul>
<li>
<p>Adopted proposals and decisions turn into concrete projects under <strong>Konstruct</strong> (<code inline="">/projects</code>), with tasks, chat, AI summaries, and collaboration spaces. </p>
</li>
<li>
<p>Documents, blueprints, and assets for those projects are stored and versioned through <strong>Stockage</strong> (“Blueprints” under <code inline="">/projects/[slug]</code>). </p>
</li>
</ul>
</li>
<li>
<p><strong>Preserve outcomes &amp; grow networks — Kreative</strong></p>
<ul>
<li>
<p>Cultural, artistic, and heritage outputs are archived and exhibited via <strong>Konservation</strong> (<code inline="">/kreative</code>, <code inline="">/archive</code>, <code inline="">/art/[id]</code>). </p>
</li>
<li>
<p>Professional relationships, opportunities, and lighter collaboration spaces run through <strong>Kontact</strong> (<code inline="">/connect</code>, <code inline="">/profile/[user]</code>). </p>
</li>
</ul>
</li>
<li>
<p><strong>Close the loop — Knowledge &amp; EkoH</strong></p>
<ul>
<li>
<p>New knowledge, artefacts, and practices feed back into <strong>Knowledge</strong> (library, forums, co‑creation). </p>
</li>
<li>
<p>Contributions and behavior across all modules update <strong>EkoH</strong>, which in turn reshapes weights in future debates and votes. </p>
</li>
</ul>
</li>
</ol>
<p>The result is a multi‑step civic pipeline: <strong>learn → deliberate → consult → decide → build → preserve → learn again</strong>, with merit‑sensitive feedback loops.</p>
<hr>
<h2>3. KOA modules on two axes</h2>
<p>A helpful mental model is to locate each module along two axes:</p>
<ul>
<li>
<p><strong>Knowledge ↔ Action</strong></p>
</li>
<li>
<p><strong>Individual ↔ Collective</strong></p>
</li>
</ul>

  | Knowledge‑centric | Action‑centric
-- | -- | --
Individual | KonnectED (learning paths, certifications), EkoH (personal reputation profile) | Konstruct (individual tasks, project roles), Kontact (one‑to‑one sessions, opportunities)
Collective | Ethikos debates and consultations (shared understanding, common frames) | Smart Vote (collective decisions), keenKonnect projects, Konservation exhibitions and archives


<p>This grid highlights that Konnaxion is not just a set of features: it is an ecosystem where <strong>individual capacity‑building</strong> and <strong>collective coordination</strong> reinforce each other.</p>
<hr>
<h2>4. Shared platform invariants</h2>
<p>Across modules, several technical and design patterns repeat. This makes the platform predictable to work with.</p>
<h3>4.1 Service code‑names</h3>
<p>Each sub‑module defines a small set of stable service code‑names that map 1:1 to backend service modules. Examples:</p>
<ul>
<li>
<p><code inline="">structured_debate</code>, <code inline="">ai_clone_management</code>, <code inline="">automated_debate_summary</code> under Korum </p>
</li>
<li>
<p><code inline="">dynamic_weighted_vote</code>, <code inline="">voting_modalities</code>, <code inline="">vote_transparency</code> under Smart Vote </p>
</li>
<li>
<p><code inline="">multidimensional_scoring</code>, <code inline="">contextual_analysis</code>, <code inline="">privacy_settings</code> under EkoH </p>
</li>
<li>
<p><code inline="">library_resource_management</code>, <code inline="">personalized_recommendation</code> under Knowledge </p>
</li>
<li>
<p><code inline="">collaboration_space</code>, <code inline="">project_task_management</code>, <code inline="">integrated_communication</code> under Konstruct </p>
</li>
</ul>
<p>This convention makes it straightforward to locate the implementation of a given functional capability.</p>
<h3>4.2 Route ownership and navigation</h3>
<p>Top‑level routes are “owned” by specific modules and are treated as invariants:</p>
<ul>
<li>
<p><code inline="">/learn</code>, <code inline="">/course/[slug]</code> → KonnectED (Knowledge) </p>
</li>
<li>
<p><code inline="">/certs</code> → KonnectED (CertifiKation) </p>
</li>
<li>
<p><code inline="">/debate</code>, <code inline="">/ethikos/insights</code> → Ethikos (Korum) </p>
</li>
<li>
<p><code inline="">/consult</code> → Ethikos (Konsultations) </p>
</li>
<li>
<p><code inline="">/projects</code> → keenKonnect (Konstruct + Stockage)</p>
</li>
<li>
<p><code inline="">/kreative</code>, <code inline="">/archive</code>, <code inline="">/art/[id]</code> → Kreative (Konservation) </p>
</li>
<li>
<p><code inline="">/connect</code>, <code inline="">/profile/[user]</code> → Kreative (Kontact) </p>
</li>
<li>
<p><code inline="">/konsensus</code>, <code inline="">/reports/smart-vote</code> → Kollective Intelligence (Smart Vote) </p>
</li>
</ul>
<p>This routing map is a good starting point for exploring the front‑end or adding new UI flows.</p>
<h3>4.3 Real‑time and background processing</h3>
<p>Several cross‑cutting infrastructure choices show up repeatedly:</p>
<ul>
<li>
<p><strong>Django Channels + Redis</strong> for real‑time updates</p>
<ul>
<li>
<p>stance/result updates in Korum and Konsultations</p>
</li>
<li>
<p>live vote tallies in Smart Vote </p>
</li>
<li>
<p>project chat and collaboration sessions in Konstruct and Kontact</p>
</li>
</ul>
</li>
<li>
<p><strong>Celery tasks and ETL</strong></p>
<ul>
<li>
<p>EkoH periodic score recomputation </p>
</li>
<li>
<p>Smart Vote ETL (<code inline="">etl_smart_vote</code>) every 10 minutes for analytics </p>
</li>
<li>
<p>Image/AI pipelines and partner ingest for Konservation </p>
</li>
<li>
<p>Offline packaging for Knowledge (<code inline="">OFFLINE_PACKAGE_CRON</code>) </p>
</li>
</ul>
</li>
</ul>
<h3>4.4 Storage, search, and media</h3>
<p>The platform standardizes:</p>
<ul>
<li>
<p><strong>Object storage</strong> anchored at <code inline="">/app/media/</code> for documents, artworks, and other assets (Konstruct, Stockage, Konservation, Kontact).</p>
</li>
<li>
<p><strong>PostgreSQL full‑text search</strong> as the common search backend for Knowledge and Stockage (and other content).</p>
</li>
</ul>
<p>This consistency simplifies deployment, indexing, and cross‑module search.</p>
<hr>
<h2>5. Example personas and entry points</h2>
<h3>5.1 Learner / Citizen</h3>
<ul>
<li>
<p>Starts in <strong>Knowledge</strong> to explore resources and join discussions. </p>
</li>
<li>
<p>Optionally follows <strong>CertifiKation</strong> paths to get recognized for skills. </p>
</li>
<li>
<p>Participates in <strong>Korum</strong> debates and <strong>Konsultations</strong> to influence policy or community direction.</p>
</li>
</ul>
<h3>5.2 Facilitator / Moderator</h3>
<ul>
<li>
<p>Defines certification paths and oversees evaluations in <strong>CertifiKation</strong>. </p>
</li>
<li>
<p>Sets up debates in <strong>Korum</strong> and runs public processes via <strong>Konsultations</strong>.</p>
</li>
<li>
<p>Uses <strong>Smart Vote</strong> dashboards and <code inline="">/ethikos/insights</code> to monitor consensus and participation patterns.</p>
</li>
</ul>
<h3>5.3 Institution / Collective</h3>
<ul>
<li>
<p>Publishes calls and opportunities via <strong>Kontact</strong>’s opportunities board. </p>
</li>
<li>
<p>Initiates collaborative projects in <strong>Konstruct</strong>, storing blueprints in <strong>Stockage</strong>.</p>
</li>
<li>
<p>Archives cultural output and exhibitions with <strong>Konservation</strong>. </p>
</li>
</ul>
<h3>5.4 Developer / Researcher</h3>
<ul>
<li>
<p>Uses the <strong>service code‑names</strong> and route map above to locate the relevant Django services and DRF endpoints.</p>
</li>
<li>
<p>Extends analytics by connecting to Smart Vote’s fact tables and EkoH aggregates.</p>
</li>
</ul>
<hr>
<h2>6. Suggested wiki structure</h2>
<p>This page can act as a “hub” for the rest of the Konnaxion wiki. A simple structure could be:</p>
<ul>
<li>
<p><strong>Konnaxion – Civic Workflows &amp; Module Interactions</strong> (this page)</p>
</li>
<li>
<p>KonnectED</p>
<ul>
<li>
<p>Knowledge (Collaborative Learning Library)</p>
</li>
<li>
<p>CertifiKation (Skills &amp; Certification)</p>
</li>
</ul>
</li>
<li>
<p>Ethikos</p>
<ul>
<li>
<p>Korum (Structured Debates)</p>
</li>
<li>
<p>Konsultations (Public Consultations &amp; Feedback)</p>
</li>
</ul>
</li>
<li>
<p>Kreative</p>
<ul>
<li>
<p>Konservation (Creative Content &amp; Cultural Preservation)</p>
</li>
<li>
<p>Kontact (Collaboration &amp; Networking)</p>
</li>
</ul>
</li>
<li>
<p>keenKonnect</p>
<ul>
<li>
<p>Konstruct (Project Collaboration Spaces)</p>
</li>
<li>
<p>Stockage (Secure Repository &amp; Versioned Storage)</p>
</li>
</ul>
</li>
<li>
<p>Kollective Intelligence</p>
<ul>
<li>
<p>EkoH (Reputation &amp; Expertise)</p>
</li>
<li>
<p>Smart Vote (Weighted Voting System)</p>
</li>
</ul>
</li>
</ul>
<p>Together with the README’s mythological and conceptual context, this provides both a <strong>narrative view</strong> and a <strong>systems view</strong> of Konnaxion.</p></body></html><!--EndFragment-->
</body>
</html>