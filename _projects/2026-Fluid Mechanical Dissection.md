---
layout: project
title: Fluid Mechanical Dissection
description: We took apart a Troy-Bilt lawn mower to see how a 0.8 mm fuel jet feeds a 190 cc engine.
image: /assets/carburetor/carburetor.webp
imagealt: The team's carburetor viewed through the opening, with the butterfly valve visible inside.
technologies: [MAE 3230, Fluid Dynamics]
---

{% assign carb = '/assets/carburetor' | relative_url %}
<link rel="stylesheet" href="{{ carb }}/entry.css">

## Our videos

<div class="fmd-pair">
  <section class="fmd-video" aria-labelledby="teardown-heading">
    <div class="fmd-player">
      <a href="https://youtu.be/Tte5f8Mz_nY" data-video="Tte5f8Mz_nY" aria-label="Play our lawn mower teardown">
        <img src="{{ carb }}/teardown.webp" width="960" height="540" alt="">
        <span class="fmd-play" aria-hidden="true">▶</span>
      </a>
    </div>
    <h3 id="teardown-heading">Teardown</h3>
    <p>Follow us from the mower deck to the workbench, where we finally get a look inside the float bowl.</p>
    <a href="https://youtu.be/Tte5f8Mz_nY">Watch the teardown on YouTube</a> <span class="fmd-time">(7:30)</span>
  </section>
  <section class="fmd-video" aria-labelledby="dissection-heading">
    <div class="fmd-player">
      <a href="https://youtu.be/IA9wC3ZTEX0" data-video="IA9wC3ZTEX0" aria-label="Play our fluid-mechanical dissection">
        <img src="{{ carb }}/dissection.webp" width="960" height="540" alt="">
        <span class="fmd-play" aria-hidden="true">▶</span>
      </a>
    </div>
    <h3 id="dissection-heading">Fluid-mechanical dissection</h3>
    <p>We trace the air and fuel through the carburetor, then ask what would happen if we changed its size, surface, or fuel.</p>
    <a href="https://youtu.be/IA9wC3ZTEX0">Watch the dissection on YouTube</a> <span class="fmd-time">(4:42)</span>
  </section>
</div>

## What we found

With the bowl off, we could see that the gasoline has to travel uphill. The jet opens about 8 mm above the fuel level. Air speeds up as it goes from the 25 mm inlet into the 15 mm throat. That lowers the static pressure at the jet, so the higher pressure in the bowl pushes fuel up into the airstream.

At the same estimated airflow, making the throat just 10% narrower took our calculated pressure drop from about 275 Pa to 440 Pa. Doubling the whole carburetor went the other way. Our model predicted that it could lift the fuel only 2.4 mm, and now the fuel would have to climb 16 mm to reach the jet.

<div class="fmd-pair fmd-slides">
  <figure>
    <a href="{{ carb }}/venturi-flow.webp">
      <img src="{{ carb }}/venturi-flow.webp" width="1440" height="810" loading="lazy" alt="Roman’s sketch shows air flowing left to right, with streamlines closest together at the throat and fuel entering from below.">
    </a>
    <figcaption>Roman’s flow sketch. The purple dots show where fuel enters the air.</figcaption>
  </figure>
  <figure>
    <a href="{{ carb }}/throat-sizing.webp">
      <img src="{{ carb }}/throat-sizing.webp" width="1440" height="810" loading="lazy" alt="Our sizing slide compares a measured 15 mm throat at 275 Pa with a hypothetical 13.5 mm throat at 440 Pa, both at 4.05 liters per second.">
    </a>
    <figcaption>My sizing slide compares the throat we measured with one just 1.5 mm narrower.</figcaption>
  </figure>
</div>

## Who did what

All five of us worked on the teardown. I’m **Grant Corso**, and I handled the two sizing calculations, narrated those slides, and recorded our conclusion.

- **Roman Bicknell** measured the passages and drew the sketch of the air and fuel moving through the venturi.
- **Daasabre McPhee-Djan** used continuity and Bernoulli’s equation to explain why the pressure drops at the throat and how that draws fuel from the bowl.
- **Bishesh Shah** looked at wall roughness and viscosity, including what would happen if the jet had to draw honey instead of gasoline.
- **Asher Ciardiello** estimated Reynolds numbers for the air and fuel and explained why the choke helps when you pull-start the mower.

<script src="{{ carb }}/players.js" defer></script>
