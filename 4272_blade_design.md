---
layout: page
title: "Blade Design"
permalink: /blade-design/
description: "Wind turbine blade design, CAD development, and wind-tunnel evaluation by John Apessos and his MAE 4272 team at Cornell."
---

<style>
.blade-project { color: #242b33; }
.blade-project .blade-eyebrow { color: #496479; font-size: .8rem; font-weight: 650; letter-spacing: .09em; text-transform: uppercase; margin-bottom: 10px; }
.blade-project h1 { color: #163b54; font-size: clamp(2rem, 5vw, 2.7rem); line-height: 1.12; letter-spacing: -.025em; margin-bottom: 18px; }
.blade-project h2 { color: #163b54; font-size: 1.3rem; font-weight: 600; margin: 28px 0 10px; }
.blade-project p { line-height: 1.7; margin-bottom: 18px; }
.blade-project .blade-stats { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 12px; margin: 24px 0 30px; }
.blade-project .blade-stat { padding: 16px 13px; background: #f3f7fa; border-top: 3px solid #386885; border-radius: 0 0 6px 6px; }
.blade-project .blade-stat dt { color: #163b54; font-size: 1.55rem; font-weight: 650; line-height: 1.2; }
.blade-project .blade-stat dd { margin: 7px 0 0; font-size: .8rem; line-height: 1.45; color: #4c5b68; }
.blade-project .blade-figures { display: grid; grid-template-columns: 1fr 1fr; gap: 18px; margin: 22px 0 28px; }
.blade-project figure { margin: 0; min-width: 0; }
.blade-project .blade-figure-image { background: #fff; border: 1px solid #dde4e9; border-radius: 6px; overflow: hidden; }
.blade-project .blade-figures img { width: 100%; height: 235px; object-fit: contain; display: block; }
.blade-project .blade-plot img { width: 100%; height: auto; display: block; }
.blade-project figcaption { color: #586571; font-size: .8rem; line-height: 1.55; margin-top: 9px; }
.blade-project .blade-contribution { border-left: 3px solid #386885; padding-left: 18px; margin-top: 30px; }
.blade-project .blade-contribution h2 { margin-top: 0; }
.blade-project .blade-back { display: inline-block; margin-top: 16px; font-size: .9rem; }
@media (max-width: 600px) {
  .blade-project .blade-stats { gap: 8px; }
  .blade-project .blade-stat { padding: 12px 9px; }
  .blade-project .blade-stat dt { font-size: 1.25rem; }
  .blade-project .blade-figures { grid-template-columns: 1fr; }
  .blade-project .blade-figures img { height: auto; max-height: 340px; }
}
</style>

<article class="blade-project">
  <div class="blade-eyebrow">Cornell Mechanical Engineering · MAE 4272 · Team project</div>
  <h1>Wind turbine blade design</h1>
  <p>Our four-person team designed and tested a small wind turbine rotor to target maximum shaft power at <strong>7 m/s and 1,000 RPM</strong>. We developed a twisted NACA 6412 blade within a 6-inch span and a strict 2-inch axial-clearance limit, then evaluated the three-blade assembly in Cornell's Big Blue wind tunnel. The project connected aerodynamic design, CAD, structural screening, and experimental performance assessment.</p>

  <dl class="blade-stats" aria-label="Project results">
    <div class="blade-stat"><dt>2.962 W</dt><dd>Highest measured shaft power</dd></div>
    <div class="blade-stat"><dt>8 sweeps</dt><dd>Wind-speed targets from 4 to 9 m/s</dd></div>
    <div class="blade-stat"><dt>1.68 in</dt><dd>Axial extent, below the 2-inch limit</dd></div>
  </dl>

  <h2>From airfoil selection to blade geometry</h2>
  <p>We selected NACA 6412 using available low-Reynolds-number XFOIL predictions and targeted a 3.75° angle of attack. A MATLAB model specified pitch at 20 radial stations, decreasing toward the tip as tangential speed increased. We retained a constant 2-inch chord to preserve planform area and simplify the design. The team's preliminary loading calculations and ANSYS modal analysis screened structural feasibility and highlighted vibration as a consideration for testing.</p>

  <div class="blade-figures">
    <figure>
      <div class="blade-figure-image"><img src="{{ '/assets/images/blade-design/blade-cad.png' | relative_url }}" alt="CAD model of the twisted wind turbine blade with its cylindrical root attachment" width="1080" height="922"></div>
      <figcaption><strong>CAD development.</strong> The spanwise twist and root attachment translated the team's aerodynamic inputs into the blade geometry.</figcaption>
    </figure>
    <figure>
      <div class="blade-figure-image"><img src="{{ '/assets/images/blade-design/blade-modal.png' | relative_url }}" alt="Team ANSYS simulation showing the blade's second bending mode, with displacement increasing toward the tip" width="1314" height="554" loading="lazy"></div>
      <figcaption><strong>Team structural analysis.</strong> The second bending mode was approximately 52 Hz. This was a modeling result; resonance was not experimentally confirmed.</figcaption>
    </figure>
  </div>

  <h2>Testing the design point</h2>
  <p>We tested eight wind-speed targets from 4 to 9 m/s and increased braking load in 0.5 V steps, recording steady-state wind speed, RPM, and shaft power. The highest measured output was <strong>2.962 W at 7.39 m/s and 1,747 RPM</strong>. Near 7 m/s, a lower-speed operating point produced more power than the 1,000 RPM design point. The supply limit stopped every sweep before a complete power maximum could be bracketed, so these results identify the best observed condition, not a verified optimum. Our next step would be to obtain complete, repeated curves before changing the geometry.</p>

  <figure class="blade-plot">
    <div class="blade-figure-image"><a href="{{ '/assets/images/blade-design/blade-power-curves.png' | relative_url }}" aria-label="Open the full-resolution measured power plot"><img src="{{ '/assets/images/blade-design/blade-power-curves.png' | relative_url }}" alt="Measured shaft power versus wind speed and rotor RPM for eight brake sweeps; a star marks 2.962 watts and a dashed line marks the 1,000 RPM design point" width="2048" height="942" loading="lazy"></a></div>
    <figcaption><strong>Measured performance.</strong> Each color represents one wind-speed sweep; the star marks the highest recorded power. Select the plot to view the full-resolution data graphic.</figcaption>
  </figure>

  <div class="blade-contribution">
    <h2>My contribution</h2>
    <p>My primary responsibility was CAD development. I translated the team's selected airfoil and radial pitch inputs into the twisted blade model, incorporated the root attachment, and checked the span and axial clearance. Working with teammates responsible for aerodynamics, blade geometry, and structural analysis, I helped turn separate design inputs into a blade ready for fabrication and wind-tunnel evaluation.</p>
  </div>
  <a class="blade-back" href="{{ '/' | relative_url }}">← Back to my portfolio</a>
</article>
