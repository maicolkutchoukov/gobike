<script>
import { store } from '../store.js';

// Import delle immagini locali (affidabile con Vite/Webpack)
import bikerPng from '../assets/img/bike-player.png';
import circlePng from '../assets/img/bike-circle.png';
import dividerJpg from '../assets/img/divider.jpg';

export default {
  data() {
    return {
      store,
      assets: {
        biker: bikerPng,
        circle: circlePng,
        divider: dividerJpg
      }
    };
  }
};
</script>

<template>
  <section id="mainCircle" class="reveal">
    <div class="container">
      <div class="row align-items-center g-4">
        <!-- IMG -->
        <div class="col-lg-8 col-md-12 d-flex justify-content-center">
          <div class="biker-wrapper position-relative">
            <!-- cerchio -->
            <div class="circle-rotate">
              <img
                :src="assets.circle"
                alt="Rotating circle graphic"
                class="rotate"
              />
            </div>
            <!-- biker -->
            <img
              class="biker-img scroll-view"
              :src="assets.biker"
              alt="Professional biker"
            />
          </div>
        </div>

        <!-- TESTO -->
        <div class="col-lg-4 col-md-12">
          <h2 class="title">
            Do you want to be a professional cyclist?
          </h2>
          <p class="lead-text">
            We offer 6 courses of varying difficulty and beautiful scenery that cyclists of all levels can enjoy.
            You will learn cycling from professionals with our competent and experienced staff.
            You will have a lot of fun with our amazing space.
          </p>

          <img class="divider" :src="assets.divider" alt="divider" />

          <!-- Feature 1 -->
          <div class="row gx-3 gy-2 align-items-start feature">
            <div class="col-3 col-md-3">
              <img
                src="https://img.freepik.com/premium-vector/full-face-helmet-motocross-downhill-mtb-hemet-vector-sketch-ilustration_379823-644.jpg"
                alt="Full face helmet illustration"
                class="img-fluid feature-icon"
                loading="lazy"
                decoding="async"
              />
            </div>
            <div class="col-9 col-md-9">
              <h3 class="feature-title">Professional Team</h3>
              <p class="feature-text">
                We make you professional by adding your sincerity as well as professionalism.
              </p>
            </div>
          </div>

          <!-- Feature 2 -->
          <div class="row gx-3 gy-2 align-items-start feature">
            <div class="col-3 col-md-3">
              <img
                src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRiEkXijI-Wb0tmGAK8AhkPkBdb_qm_8FCF5w&usqp=CAU"
                alt="Stopwatch for pro trainings"
                class="img-fluid feature-icon"
                loading="lazy"
                decoding="async"
              />
            </div>
            <div class="col-9 col-md-9">
              <h3 class="feature-title">Professional Trainings</h3>
              <p class="feature-text">
                We always ride with the best equipment, respecting nature and fun.
              </p>
            </div>
          </div>

          <a class="btn-know" href="#">
            Get to know us
            <i class="fa-solid fa-arrow-right"></i>
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<style lang="scss" scoped>
#mainCircle {
    margin-bottom: 10rem;
    @media (max-width: 991.98px) {
    margin-bottom: 0;
  }
}
/* ---------- Layout base ---------- */
.container {
  max-width: 1140px;
}

/* ---------- Wrapper immagini ---------- */
.biker-wrapper {
  width: min(100%, 820px);
  aspect-ratio: 16 / 10; /* area sempre proporzionata */
  position: relative;
}

/* Cerchio rotante sempre centrato dietro al biker */
.circle-rotate {
  position: absolute;
  inset: 0;
  display: grid;
  place-items: center;
  z-index: 0;
}
.circle-rotate img {
  width: min(95%, 700px);
  height: auto;
  opacity: 0.85;
}

/* Biker in primo piano */
.biker-img {
  position: absolute;
  inset: 0;
  margin: auto;
  max-width: 85%;
  height: auto;
  z-index: 1;
  object-fit: contain;
}

/* ---------- Tipografia ---------- */
.title {
  font-size: clamp(1.5rem, 2.4vw, 2rem);
  font-weight: 700;
  margin-bottom: clamp(12px, 2vw, 16px);
  text-align: left;

  @media (max-width: 991.98px) {
    text-align: center;
  }
}
.lead-text {
  font-size: clamp(1rem, 1.4vw, 1.0625rem);
  margin-bottom: clamp(12px, 2vw, 16px);
  text-align: left;

  @media (max-width: 991.98px) {
    text-align: center;
  }
}

.divider {
  display: block;
  width: 120px;
  height: auto;
  margin: clamp(12px, 3vw, 24px) 0 clamp(20px, 3vw, 32px);
}

/* ---------- Feature items ---------- */
.feature {
  margin-bottom: clamp(12px, 2.2vw, 18px);
}
.feature-icon {
  max-width: 100%;
  border-radius: 8px;
}
.feature-title {
  font-size: clamp(1.0625rem, 1.6vw, 1.25rem);
  font-weight: 700;
  margin-bottom: 6px;
}
.feature-text {
  margin: 0;
  font-size: clamp(0.95rem, 1.2vw, 1rem);
  opacity: 0.9;
}

/* ---------- Pulsante ---------- */
.btn-know {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  background-color: #000;
  text-decoration: none;
  color: #fff;
  font-weight: 700;
  padding: clamp(12px, 1.6vw, 16px) clamp(18px, 3vw, 28px);
  border-radius: 999px;
  margin-top: clamp(10px, 2vw, 18px);
  transition: all 0.25s ease;

  &:hover,
  &:focus-visible {
    background-color: #e63946;
    box-shadow: 0 8px 24px rgba(230, 57, 70, 0.35);
    color: #fff;
  }
}

/* ---------- Animazioni ---------- */
/* Rotazione cerchio */
.rotate {
  animation: rotate 15s linear infinite;
}
@keyframes rotate {
  from { transform: rotate(0); }
  to   { transform: rotate(360deg); }
}

/* Scroll-view (fallback-friendly) */
.scroll-view {
  transform: scale(0.9);
  opacity: 0;
  animation: fade-in 0.8s ease-out forwards;
  /* Se supportato, triggera con la view timeline */
  animation-timeline: view();
  animation-range: entry 20% cover 35%;
}
@supports not (animation-timeline: view()) {
  /* Fallback: appare comunque morbido senza scroll timeline */
  .scroll-view {
    animation-delay: 0.1s;
  }
}
@keyframes fade-in {
  to { transform: scale(1); opacity: 1; }
}

/* ---------- Responsive fine tuning ---------- */
@media (max-width: 991.98px) {
  .biker-wrapper {
    width: 100%;
    aspect-ratio: 16 / 11;
  }
  .biker-img {
    max-width: 88%;
  }
}

@media (max-width: 575.98px) {
  .biker-wrapper {
    aspect-ratio: 1; /* quadrato su schermi molto piccoli per evitare overflow */
  }
  .circle-rotate img {
    width: 92%;
  }
  .biker-img {
    max-width: 90%;
  }
}
</style>
