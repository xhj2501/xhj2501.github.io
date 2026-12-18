---
permalink: /Gallery/
title: "Gallery"
author_profile: true
---
<!--### Welcome to follow me on social media!
[Instagram](https://www.instagram.com/marvellousxhj/)

[Xiaohongshu](https://www.xiaohongshu.com/user/profile/5e7073c70000000001000b5f)-->

<style>
  .travel-gallery {
    max-width: 960px;
    margin-inline: auto;
    --photo-gap: 16px;
  }

  .travel-gallery__trip + .travel-gallery__trip {
    margin-top: clamp(32px, 5vw, 56px);
    padding-top: clamp(18px, 3vw, 28px);
    border-top: 1px solid currentColor;
    border-top-color: color-mix(in srgb, currentColor 18%, transparent);
  }

  .travel-gallery .travel-gallery__trip h2 {
    margin: 0 0 1rem;
    padding: 0;
    border: 0;
    font-size: clamp(1.05rem, 2.2vw, 1.35rem);
    line-height: 1.35;
  }

  .travel-gallery__photos,
  .travel-gallery__row {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    gap: var(--photo-gap);
  }

  .travel-gallery__row {
    justify-items: center;
    width: 100%;
    margin-inline: auto;
  }

  .travel-gallery__row img {
    display: block;
    width: 100%;
    height: auto;
    aspect-ratio: auto var(--photo-ratio);
    max-width: min(100%, calc(520px * var(--photo-ratio)));
    max-width: min(100%, calc(520px * var(--photo-ratio)), calc(76svh * var(--photo-ratio)));
    margin: 0;
    border-radius: 4px;
  }

  @media (min-width: 650px) {
    .travel-gallery__row--pair {
      /* Column widths follow the original image ratios for equal row heights. */
      grid-template-columns: minmax(0, var(--first)) minmax(0, var(--second));
      max-width: var(--row-width);
    }

    .travel-gallery__row--pair img {
      max-width: 100%;
    }
  }
</style>

<div class="travel-gallery">
  <section class="travel-gallery__trip" aria-labelledby="202612-sydney-australia">
    <h2 id="202612-sydney-australia">2026.12 Sydney, Australia</h2>
    <div class="travel-gallery__photos">
      <div class="travel-gallery__row travel-gallery__row--pair" style="--first: 0.66667fr; --second: 1.43817fr; --row-width: calc(968px + var(--photo-gap))">
        <img src="{{ '/_pages/PXHJ0600.jpg' | relative_url }}" alt="Sydney 1" width="3950" height="5925" style="--photo-ratio: 0.666667" decoding="async">
        <img src="{{ '/_pages/PXHJ0722.jpg' | relative_url }}" alt="Sydney 2" width="5675" height="3946" style="--photo-ratio: 1.438165" decoding="async" loading="lazy">
      </div>
      <div class="travel-gallery__row travel-gallery__row--pair" style="--first: 0.75075fr; --second: 0.75075fr; --row-width: calc(690px + var(--photo-gap))">
        <img src="{{ '/_pages/PXHJ0913.jpg' | relative_url }}" alt="Sydney 3" width="4000" height="5328" style="--photo-ratio: 0.750751" decoding="async" loading="lazy">
        <img src="{{ '/_pages/PXHJ1239.jpg' | relative_url }}" alt="Sydney 4" width="4000" height="5328" style="--photo-ratio: 0.750751" decoding="async" loading="lazy">
      </div>
    </div>
  </section>

  <section class="travel-gallery__trip" aria-labelledby="202602-fukuoka-japan">
    <h2 id="202602-fukuoka-japan">2026.02 Fukuoka, Japan</h2>
    <div class="travel-gallery__photos">
      <div class="travel-gallery__row travel-gallery__row--pair" style="--first: 0.75075fr; --second: 1.50280fr; --row-width: calc(1036px + var(--photo-gap))">
        <img src="{{ '/_pages/jp_4.jpg' | relative_url }}" alt="Fukuoka 1" width="4000" height="5328" style="--photo-ratio: 0.750751" decoding="async" loading="lazy">
        <img src="{{ '/_pages/jp_5.jpg' | relative_url }}" alt="Fukuoka 2" width="4032" height="2683" style="--photo-ratio: 1.502795" decoding="async" loading="lazy">
      </div>
    </div>
  </section>

  <section class="travel-gallery__trip" aria-labelledby="202507-tokyo-japan">
    <h2 id="202507-tokyo-japan">2025.07 Tokyo, Japan</h2>
    <div class="travel-gallery__photos">
      <div class="travel-gallery__row travel-gallery__row--pair" style="--first: 1.33200fr; --second: 1.33200fr; --row-width: calc(1225px + var(--photo-gap))">
        <img src="{{ '/_pages/jp_3.jpg' | relative_url }}" alt="Tokyo 1" width="5328" height="4000" style="--photo-ratio: 1.332000" decoding="async" loading="lazy">
        <img src="{{ '/_pages/jp_0.jpg' | relative_url }}" alt="Tokyo 2" width="5328" height="4000" style="--photo-ratio: 1.332000" decoding="async" loading="lazy">
      </div>
      <div class="travel-gallery__row travel-gallery__row--pair" style="--first: 1.33200fr; --second: 0.66667fr; --row-width: calc(919px + var(--photo-gap))">
        <img src="{{ '/_pages/jp_1.jpg' | relative_url }}" alt="Tokyo 3" width="5328" height="4000" style="--photo-ratio: 1.332000" decoding="async" loading="lazy">
        <img src="{{ '/_pages/jp_2.jpg' | relative_url }}" alt="Tokyo 4" width="4000" height="6000" style="--photo-ratio: 0.666667" decoding="async" loading="lazy">
      </div>
    </div>
  </section>

  <section class="travel-gallery__trip" aria-labelledby="202504-paris-france">
    <h2 id="202504-paris-france">2025.04 Paris, France</h2>
    <div class="travel-gallery__photos">
      <div class="travel-gallery__row travel-gallery__row--pair" style="--first: 0.75075fr; --second: 0.75075fr; --row-width: calc(690px + var(--photo-gap))">
        <img src="{{ '/_pages/PXHJ6750.jpg' | relative_url }}" alt="Paris 1" width="4000" height="5328" style="--photo-ratio: 0.750751" decoding="async" loading="lazy">
        <img src="{{ '/_pages/PXHJ7047.jpg' | relative_url }}" alt="Paris 2" width="4000" height="5328" style="--photo-ratio: 0.750751" decoding="async" loading="lazy">
      </div>
    </div>
  </section>

  <section class="travel-gallery__trip" aria-labelledby="202504-lucerne-switzerland">
    <h2 id="202504-lucerne-switzerland">2025.04 Lucerne, Switzerland</h2>
    <div class="travel-gallery__photos">
      <div class="travel-gallery__row travel-gallery__row--pair" style="--first: 1.33200fr; --second: 1.33200fr; --row-width: calc(1225px + var(--photo-gap))">
        <img src="{{ '/_pages/PXHJ6238.jpg' | relative_url }}" alt="Lucerne 1" width="5328" height="4000" style="--photo-ratio: 1.332000" decoding="async" loading="lazy">
        <img src="{{ '/_pages/PXHJ6260.jpg' | relative_url }}" alt="Lucerne 2" width="5328" height="4000" style="--photo-ratio: 1.332000" decoding="async" loading="lazy">
      </div>
    </div>
  </section>

  <section class="travel-gallery__trip" aria-labelledby="202504-interlaken-switzerland">
    <h2 id="202504-interlaken-switzerland">2025.04 Interlaken, Switzerland</h2>
    <div class="travel-gallery__photos">
      <div class="travel-gallery__row travel-gallery__row--pair" style="--first: 0.75075fr; --second: 0.75075fr; --row-width: calc(690px + var(--photo-gap))">
        <img src="{{ '/_pages/PXHJ5784.jpg' | relative_url }}" alt="Interlaken 1" width="4000" height="5328" style="--photo-ratio: 0.750751" decoding="async" loading="lazy">
        <img src="{{ '/_pages/PXHJ5845.jpg' | relative_url }}" alt="Interlaken 2" width="4000" height="5328" style="--photo-ratio: 0.750751" decoding="async" loading="lazy">
      </div>
      <div class="travel-gallery__row">
        <img src="{{ '/_pages/PXHJ6170.jpg' | relative_url }}" alt="Interlaken 3" width="5328" height="4000" style="--photo-ratio: 1.332000" decoding="async" loading="lazy">
      </div>
    </div>
  </section>

  <section class="travel-gallery__trip" aria-labelledby="202504-zermatt-switzerland">
    <h2 id="202504-zermatt-switzerland">2025.04 Zermatt, Switzerland</h2>
    <div class="travel-gallery__photos">
      <div class="travel-gallery__row travel-gallery__row--pair" style="--first: 0.75075fr; --second: 1.33200fr; --row-width: calc(958px + var(--photo-gap))">
        <img src="{{ '/_pages/PXHJ5471.jpg' | relative_url }}" alt="Zermatt 1" width="4000" height="5328" style="--photo-ratio: 0.750751" decoding="async" loading="lazy">
        <img src="{{ '/_pages/PXHJ5720.jpg' | relative_url }}" alt="Zermatt 2" width="5328" height="4000" style="--photo-ratio: 1.332000" decoding="async" loading="lazy">
      </div>
      <div class="travel-gallery__row">
        <img src="{{ '/_pages/PXHJ5565-HDR.jpg' | relative_url }}" alt="Zermatt 3" width="3979" height="5968" style="--photo-ratio: 0.666723" decoding="async" loading="lazy">
      </div>
    </div>
  </section>

  <section class="travel-gallery__trip" aria-labelledby="202504-genevalausanne-switzerland">
    <h2 id="202504-genevalausanne-switzerland">2025.04 Geneva/Lausanne, Switzerland</h2>
    <div class="travel-gallery__photos">
      <div class="travel-gallery__row travel-gallery__row--pair" style="--first: 0.75075fr; --second: 0.75075fr; --row-width: calc(690px + var(--photo-gap))">
        <img src="{{ '/_pages/PXHJ4858.jpg' | relative_url }}" alt="Geneva" width="4000" height="5328" style="--photo-ratio: 0.750751" decoding="async" loading="lazy">
        <img src="{{ '/_pages/PXHJ5058.jpg' | relative_url }}" alt="Lausanne" width="4000" height="5328" style="--photo-ratio: 0.750751" decoding="async" loading="lazy">
      </div>
    </div>
  </section>

  <section class="travel-gallery__trip" aria-labelledby="202504-lyon-france">
    <h2 id="202504-lyon-france">2025.04 Lyon, France</h2>
    <div class="travel-gallery__photos">
      <div class="travel-gallery__row travel-gallery__row--pair" style="--first: 1.33200fr; --second: 1.33200fr; --row-width: calc(1225px + var(--photo-gap))">
        <img src="{{ '/_pages/PXHJ4616.jpg' | relative_url }}" alt="Lyon 1" width="5328" height="4000" style="--photo-ratio: 1.332000" decoding="async" loading="lazy">
        <img src="{{ '/_pages/PXHJ4733.jpg' | relative_url }}" alt="Lyon 2" width="5328" height="4000" style="--photo-ratio: 1.332000" decoding="async" loading="lazy">
      </div>
      <div class="travel-gallery__row">
        <img src="{{ '/_pages/PXHJ4776.jpg' | relative_url }}" alt="Lyon 3" width="5328" height="4000" style="--photo-ratio: 1.332000" decoding="async" loading="lazy">
      </div>
    </div>
  </section>

  <section class="travel-gallery__trip" aria-labelledby="202501-kansai-japan">
    <h2 id="202501-kansai-japan">2025.01 Kansai, Japan</h2>
    <div class="travel-gallery__photos">
      <div class="travel-gallery__row travel-gallery__row--pair" style="--first: 0.75075fr; --second: 1.43883fr; --row-width: calc(1007px + var(--photo-gap))">
        <img src="{{ '/_pages/PXHJ3765.jpg' | relative_url }}" alt="Osaka Castle" width="4000" height="5328" style="--photo-ratio: 0.750751" decoding="async" loading="lazy">
        <img src="{{ '/_pages/PXHJ3825.jpg' | relative_url }}" alt="Nara Park" width="5328" height="3703" style="--photo-ratio: 1.438833" decoding="async" loading="lazy">
      </div>
      <div class="travel-gallery__row travel-gallery__row--pair" style="--first: 0.77116fr; --second: 1.33200fr; --row-width: calc(967px + var(--photo-gap))">
        <img src="{{ '/_pages/PXHJ3883.jpg' | relative_url }}" alt="Kyoto Street" width="4000" height="5187" style="--photo-ratio: 0.771159" decoding="async" loading="lazy">
        <img src="{{ '/_pages/PXHJ3933.jpg' | relative_url }}" alt="Birdhouse" width="5328" height="4000" style="--photo-ratio: 1.332000" decoding="async" loading="lazy">
      </div>
      <div class="travel-gallery__row travel-gallery__row--pair" style="--first: 1.33200fr; --second: 1.33200fr; --row-width: calc(1225px + var(--photo-gap))">
        <img src="{{ '/_pages/PXHJ3977.jpg' | relative_url }}" alt="Kiyomizu Temple" width="5328" height="4000" style="--photo-ratio: 1.332000" decoding="async" loading="lazy">
        <img src="{{ '/_pages/PXHJ4042.jpg' | relative_url }}" alt="Yasaka Shrine" width="5328" height="4000" style="--photo-ratio: 1.332000" decoding="async" loading="lazy">
      </div>
      <div class="travel-gallery__row travel-gallery__row--pair" style="--first: 1.33200fr; --second: 1.33200fr; --row-width: calc(1225px + var(--photo-gap))">
        <img src="{{ '/_pages/PXHJ4160.jpg' | relative_url }}" alt="Kinkakuji Temple" width="5328" height="4000" style="--photo-ratio: 1.332000" decoding="async" loading="lazy">
        <img src="{{ '/_pages/PXHJ4384.jpg' | relative_url }}" alt="Kobe Bridge" width="5328" height="4000" style="--photo-ratio: 1.332000" decoding="async" loading="lazy">
      </div>
    </div>
  </section>

  <section class="travel-gallery__trip" aria-labelledby="202408-taiwan-prc">
    <h2 id="202408-taiwan-prc">2024.08 Taiwan, PRC</h2>
    <div class="travel-gallery__photos">
      <div class="travel-gallery__row travel-gallery__row--pair" style="--first: 1.49725fr; --second: 1.59236fr; --row-width: calc(1421px + var(--photo-gap))">
        <img src="{{ '/_pages/PXHJ2465.jpg' | relative_url }}" alt="Taipei" width="5989" height="4000" style="--photo-ratio: 1.497250" decoding="async" loading="lazy">
        <img src="{{ '/_pages/PXHJ2598.jpg' | relative_url }}" alt="Penghu" width="6000" height="3768" style="--photo-ratio: 1.592357" decoding="async" loading="lazy">
      </div>
      <div class="travel-gallery__row">
        <img src="{{ '/_pages/PXHJ2931.jpg' | relative_url }}" alt="Alishan" width="4000" height="6000" style="--photo-ratio: 0.666667" decoding="async" loading="lazy">
      </div>
    </div>
  </section>

  <section class="travel-gallery__trip" aria-labelledby="202404-taiwan-prc">
    <h2 id="202404-taiwan-prc">2024.04 Taiwan, PRC</h2>
    <div class="travel-gallery__photos">
      <div class="travel-gallery__row travel-gallery__row--pair" style="--first: 1.58437fr; --second: 0.80548fr; --row-width: calc(1099px + var(--photo-gap))">
        <img src="{{ '/_pages/B3005B7DFB58BBAD60F6512FE762A986.png' | relative_url }}" alt="Taidong" width="6000" height="3787" style="--photo-ratio: 1.584368" decoding="async" loading="lazy">
        <img src="{{ '/_pages/11AD57B0A927D49E639482D176183EF1.png' | relative_url }}" alt="Kending" width="4000" height="4966" style="--photo-ratio: 0.805477" decoding="async" loading="lazy">
      </div>
    </div>
  </section>

  <section class="travel-gallery__trip" aria-labelledby="202401-taiwan-prc">
    <h2 id="202401-taiwan-prc">2024.01 Taiwan, PRC</h2>
    <div class="travel-gallery__photos">
      <div class="travel-gallery__row travel-gallery__row--pair" style="--first: 1.54088fr; --second: 0.57393fr; --row-width: calc(972px + var(--photo-gap))">
        <img src="{{ '/_pages/561D96C34A54C759AAC1841A2DB19E7C.png' | relative_url }}" alt="Taipei" width="5692" height="3694" style="--photo-ratio: 1.540877" decoding="async" loading="lazy">
        <img src="{{ '/_pages/2CD1D96B3AB29A46E9BEEB1353C9237A.png' | relative_url }}" alt="Alishan" width="3443" height="5999" style="--photo-ratio: 0.573929" decoding="async" loading="lazy">
      </div>
    </div>
  </section>
</div>
