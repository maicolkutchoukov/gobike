<script>
import { store } from '../store.js';
import slider1 from '../assets/img/slider-bike-4.jpg';
import slider2 from '../assets/img/slider-bike-9.jpg';
import slider3 from '../assets/img/slider-bike-12.jpg';

export default {
  data() {
    return {
      store,
      slides: [
        {
          src: slider1,
          alt: 'Road cycling in the mountains',
          title: 'Unforgettable <br> Cycling Experience',
          subtitle: 'Learn cycling from the pros.',
          ctaText: 'Learn More',
          ctaHref: '#'
        },
        {
          src: slider2,
          alt: 'Professional cycling club training',
          title: 'Professional <br> Cycling Club',
          subtitle: 'Learn cycling from the pros',
          ctaText: 'Learn More',
          ctaHref: '#'
        },
        {
          src: slider3,
          alt: 'Mountain bike course in nature',
          title: 'Learn Mountain Bike <br> From The Expert',
          subtitle: 'Learn cycling from the pros',
          ctaText: 'Learn More',
          ctaHref: '#'
        }
      ]
    };
  }
};
</script>


<template>
  <section id="header-carousel-section" class="reveal">
    <div
      id="carouselHeader"
      class="carousel slide carousel-fade mb-5"
      data-bs-ride="carousel"
      data-bs-interval="6000"
    >
      <!-- INDICATORI -->
      <div class="carousel-indicators">
        <button
          v-for="(slide, i) in slides"
          :key="'ind-' + i"
          type="button"
          data-bs-target="#carouselHeader"
          :data-bs-slide-to="i"
          :class="{ active: i === 0 }"
          :aria-current="i === 0 ? 'true' : undefined"
          :aria-label="`Slide ${i+1}`"
        ></button>
      </div>

      <!-- SLIDES -->
      <div class="carousel-inner">
        <div
          v-for="(slide, i) in slides"
          :key="i"
          :class="['carousel-item', { active: i === 0 }]"
        >
          <img
            class="d-block w-100 hero-img"
            :src="slide.src"
            :alt="slide.alt"
            :loading="i === 0 ? 'eager' : 'lazy'"
            decoding="async"
          />
          <div class="slider-text">
            <h1 v-html="slide.title"></h1>
            <p>{{ slide.subtitle }}</p>
            <a :href="slide.ctaHref" class="btn-cta">
              {{ slide.ctaText }} <i class="fa-solid fa-arrow-right"></i>
            </a>
          </div>
        </div>
      </div>

      <!-- CONTROLLI -->
      <button
        class="carousel-control-prev"
        type="button"
        data-bs-target="#carouselHeader"
        data-bs-slide="prev"
        aria-label="Previous slide"
      >
        <span class="carousel-control-prev-icon rounded" aria-hidden="true">
          <i class="fa-solid fa-chevron-left"></i>
        </span>
        <span class="visually-hidden">Previous</span>
      </button>

      <button
        class="carousel-control-next"
        type="button"
        data-bs-target="#carouselHeader"
        data-bs-slide="next"
        aria-label="Next slide"
      >
        <span class="carousel-control-next-icon rounded" aria-hidden="true">
          <i class="fa-solid fa-chevron-right"></i>
        </span>
        <span class="visually-hidden">Next</span>
      </button>
    </div>
  </section>
</template>

<style lang="scss" scoped>
#header-carousel-section {
  margin: clamp(16px, 4vw, 50px) 0;

  /* variabili di comodo per i controlli */
  --ctrl-w: clamp(36px, 6vw, 60px);
  --ctrl-gap: clamp(8px, 2vw, 20px); /* distanza dal bordo */
}

/* --- Layout & immagini --- */
.carousel-inner,
.carousel-item {
  min-height: var(--carousel-h, clamp(340px, 60vh, 740px));
}

.hero-img {
  width: 100%;
  height: 100%;
  min-height: inherit;
  object-fit: cover;
  object-position: center;
  display: block;
}

/* Overlay per leggibilità del testo */
.carousel-item {
  position: relative;
}
.carousel-item::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to bottom,
    rgba(0, 0, 0, 0.35) 0%,
    rgba(0, 0, 0, 0.25) 40%,
    rgba(0, 0, 0, 0.45) 100%
  );
  pointer-events: none;
}

/* --- Testo slider --- */
.slider-text {
  position: absolute;
  inset: 0;
  z-index: 2; /* sopra i controlli */
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: flex-start;
  text-align: left;

  /* padding + rispetto delle safe area */
  padding: max(16px, env(safe-area-inset-top))
    max(16px, env(safe-area-inset-right))
    max(20px, env(safe-area-inset-bottom))
    max(16px, env(safe-area-inset-left));

  color: #fff;
  font-weight: bold;

  /* sposto il contenuto verso l'interno tenendo conto del pulsante sinistro */
  margin-left: calc(var(--ctrl-w) + var(--ctrl-gap) + clamp(12px, 4vw, 40px));
  width: min(90%, 980px);

  gap: clamp(16px, 3vh, 32px); /* spazio uniforme tra titolo, testo, pulsante */

  h1 {
    font-size: clamp(1.75rem, 4.5vw, 3.5rem);
    line-height: 1.1;
    letter-spacing: 0.5px;
    margin: 0;
  }

  p {
    font-size: clamp(0.95rem, 1.5vw, 1.25rem);
    margin: 0;
    font-weight: 600;
    opacity: 0.95;
  }

  .btn-cta {
    margin-top: clamp(12px, 2vh, 24px);
    text-decoration: none;
    color: #fff;
    background-color: #000;
    border: 2px solid #000;
    padding: clamp(10px, 1.6vw, 16px) clamp(18px, 3.6vw, 36px);
    border-radius: 999px;
    display: inline-flex;
    align-items: center;
    gap: 10px;
    font-weight: 700;
    letter-spacing: 0.3px;
    transition: all 0.25s ease;

    &:hover,
    &:focus-visible {
      background-color: #fff;
      color: #000 !important;
      border-color: #fff;
      box-shadow: 0 0 0 4px rgba(255, 255, 255, 0.3);
    }
  }
}

/* --- Controlli --- */
.carousel-control-prev,
.carousel-control-next {
  height: auto;
  top: 50%;
  transform: translateY(-50%);
  z-index: 1; /* sotto al testo */
}

.carousel-control-prev {
  left: var(--ctrl-gap);
}
.carousel-control-next {
  right: var(--ctrl-gap);
}

.carousel-control-prev-icon,
.carousel-control-next-icon {
  background-color: rgba(0, 0, 0, 0.85);
  background-image: none;
  cursor: pointer;
  width: var(--ctrl-w);
  height: var(--ctrl-w);
  line-height: var(--ctrl-w);
  font-size: clamp(1rem, 2.2vw, 1.5rem);
  display: grid;
  place-items: center;
  border-radius: 50%;
  border: 1px solid rgba(255, 255, 255, 0.35);
  transition: transform 0.2s ease, background-color 0.2s ease;
}

.carousel-control-prev-icon:hover,
.carousel-control-next-icon:hover {
  transform: scale(1.05);
  background-color: rgba(0, 0, 0, 0.95);
}

/* --- Indicatori --- */
.carousel-indicators [data-bs-target] {
  background-color: #fff;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  opacity: 0.6;
}
.carousel-indicators .active {
  opacity: 1;
}

/* --- Responsive --- */
@media (max-width: 992px) {
  .slider-text {
    /* su tablet riduco leggermente lo spostamento */
    margin-left: calc(var(--ctrl-w) + var(--ctrl-gap) + clamp(8px, 3vw, 24px));
    width: 92%;
  }
}

@media (max-width: 768px) {
  .slider-text {
    align-items: center;
    text-align: center;
    margin-left: 0; /* al centro su mobile */
    width: 90%;
  }
}

/* Riduzione motion: evita transizioni invadenti */
@media (prefers-reduced-motion: reduce) {
  .carousel-fade .carousel-item {
    transition-duration: 0.001s !important;
  }
  .carousel-control-prev-icon,
  .carousel-control-next-icon {
    transition: none;
  }
}

</style>
