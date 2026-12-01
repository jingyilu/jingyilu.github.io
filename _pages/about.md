---
permalink: /
title: "Research on plant evolution and pollination ecology"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
--- 

<link rel="stylesheet" href="{{ '/assets/css/research.css' | relative_url }}">


<br> <!-- Empty lines added here -->

Hello, I’m Jing-Yi Lu, a botanist and evolutionary biologist working with Dr. Rick Ree at the Field Museum in Chicago. I study how interactions between plants and their pollinators vary across geographic range and how the variation shapes floral evolution and species origins. Much of my work focuses on _Aeschynanthus_ (Gesneriaceae) in East and Southeast Asia. 

I’m originally from Taiwan and earned my PhD in Evolutionary Biology at the University of Chicago.

<!-- Block: research highlight — image right -->
<section class="research-block image-right">
  <div class="research-block__text">
    <h3>Research Highlight</h3>

    <p>
    <strong>Why does a sunbird-pollinated lineage have a species in Taiwan, where sunbirds are absent?</strong> In Taiwan, generalist passerines pollinate <em>Aeschynanthus acuminatus</em>. Did the species originate when a sunbird-pollinated ancestor reached the island? Genomic evidence instead placed the species’ origin on the mainland Asia, where both sunbirds and generalist passerines visit its flowers. How did this broader pollinator niche shape the plant’s geographic history? <strong><a href="{{ '/research/' | relative_url }}">Explore the research →</a></strong>
    </p>
  </div>

  <figure class="research-block__image">
    <button
      type="button"
      class="research-image-button"
      aria-label="Enlarge photo of a White-eared Sibia visiting Aeschynanthus acuminatus"
      aria-haspopup="dialog"
      data-caption="A generalist passerine, White-eared Sibia (<em>Heterophasia auricularis</em>), visits <em>Aeschynanthus acuminatus</em> in Taiwan.">
      <img
        src="/images/Heterophasia-acuminatus.jpg"
        alt="White-eared Sibia visiting Aeschynanthus acuminatus in Taiwan"
        loading="lazy">
    </button>
  </figure>
</section>

<figure class="expedition-photo">
  <img src="{{ '/images/Lu_01.jpg' | relative_url }}"
       alt="Field expedition in southwestern China in search of Aeschynanthus acuminatus"
       width="800" loading="lazy">
  <figcaption>
    Searching for <em>Aeschynanthus acuminatus</em> in southwestern China.
    Comparing populations across mainland Asia and Taiwan helped us trace
    the species’ geographic origin. <strong><a href="{{ '/fieldwork/' | relative_url }}">More from the field →</a></strong>
  </figcaption>
</figure>

<dialog
  id="research-lightbox"
  class="research-lightbox"
  aria-label="Enlarged research image">

  <form method="dialog" class="research-lightbox__toolbar">
    <button
      class="research-lightbox__close"
      aria-label="Close enlarged image"
      autofocus>
      Close ×
    </button>
  </form>

  <figure>
    <img class="research-lightbox__image" alt="">
    <figcaption class="research-lightbox__caption"></figcaption>
  </figure>
</dialog>

<script src="{{ '/assets/js/research.js' | relative_url }}" defer></script>
