<script>
import { Swiper, SwiperSlide } from "swiper/vue";

// Import Swiper core styles
import "swiper/css";
import "swiper/css/navigation";
import "swiper/css/pagination";

// Import required modules
import { Pagination, Navigation } from "swiper/modules";

export default {
  data() {
    return {
      Experts: [
        { image: "biker1.jpg", name: "Michael Lee", profession: "Biker" },
        { image: "biker2.jpg", name: "Emily Brown", profession: "Biker" },
        { image: "biker3.jpg", name: "John Doe", profession: "Biker" },
        { image: "biker4.jpg", name: "Robert Nick", profession: "Biker" },
      ],
      swiperBreakpoints: {
        320: { slidesPerView: 1, spaceBetween: 16 },
        576: { slidesPerView: 2, spaceBetween: 18 },
        992: { slidesPerView: 3, spaceBetween: 22 },
        1200: { slidesPerView: 4, spaceBetween: 26 },
      },
    };
  },
  components: { Swiper, SwiperSlide },
  setup() {
    return { modules: [Pagination, Navigation] };
  },
  methods: {
    getImagePath(imgPath) {
      return new URL(`../assets/img/${imgPath}`, import.meta.url).href;
    },
  },
};
</script>

<template>
  <section id="expert-staff" class="py-5">
    <div class="container">
      <div class="text-center mb-5">
        <h2 class="fw-bold in-page pt-3">Our Expert Staff</h2>
        <p class="text-muted">Learn cycling from the pros.</p>
      </div>

      <Swiper
        class="experts-swiper"
        :modules="modules"
        :loop="true"
        :grabCursor="true"
        :breakpoints="swiperBreakpoints"
        :navigation="{ nextEl: '.experts-next', prevEl: '.experts-prev' }"
        :pagination="{ el: '.experts-pagination text-center', clickable: true }"
      >
        <SwiperSlide v-for="(elem, i) in Experts" :key="'exp-' + i">
          <article class="expert-card">
            <div class="image-wrap">
              <img
                :src="getImagePath(elem.image)"
                :alt="`${elem.name}, ${elem.profession}`"
                loading="lazy"
                decoding="async"
              />
              <div class="overlay"></div>
            </div>

            <footer class="info">
              <h3 class="name">{{ elem.name }}</h3>
              <p class="role">{{ elem.profession }}</p>

              <nav class="socials" aria-label="Social links">
                <a href="#" aria-label="Facebook" class="social-btn">
                  <i class="fa-brands fa-facebook-f"></i>
                </a>
                <a href="#" aria-label="Instagram" class="social-btn">
                  <i class="fa-brands fa-instagram"></i>
                </a>
                <a href="#" aria-label="Twitter" class="social-btn">
                  <i class="fa-brands fa-twitter"></i>
                </a>
              </nav>
            </footer>
          </article>
        </SwiperSlide>
      </Swiper>

      <!-- Controls -->
      <div
        class="experts-controls d-flex align-items-center justify-content-center gap-3 mt-4"
      >
        <button
          type="button"
          class="experts-prev ctrl-btn"
          aria-label="Previous slide"
        ><i class="fa-solid fa-chevron-left"></i></button>
       

        <div class="experts-pagination"></div>
        <button
          type="button"
          class="experts-next ctrl-btn"
          aria-label="Next slide"
        ><i class="fa-solid fa-chevron-right"></i></button>
      </div>
    </div>
  </section>
</template>

<style lang="scss" scoped>
.container {
  max-width: 1140px;
}

.experts-swiper {
  overflow: visible;
}

/* Card */
.expert-card {
  border-radius: 16px;
  overflow: hidden;
  background: #fff;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.12);
  transition: transform 0.25s ease, box-shadow 0.25s ease;

  &:hover {
    transform: translateY(-6px);
    box-shadow: 0 12px 28px rgba(0, 0, 0, 0.18);
  }
}

.image-wrap {
  position: relative;
  width: 100%;
  aspect-ratio: 4 / 5;
  overflow: hidden;

  img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
    transform: scale(1);
    transition: transform 0.35s ease;
  }

  .overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(
      to top,
      rgba(0, 0, 0, 0.55) 0%,
      rgba(0, 0, 0, 0.15) 60%,
      transparent 100%
    );
    opacity: 0.85;
    transition: opacity 0.35s ease;
  }
}

.expert-card:hover .image-wrap img {
  transform: scale(1.08);
}
.expert-card:hover .image-wrap .overlay {
  opacity: 0.65;
}

/* Info */
.info {
  background: #0f0f0f;
  color: #fff;
  padding: clamp(14px, 2.3vw, 18px);
  text-align: center;
}

.name {
  font-size: clamp(1rem, 2vw, 1.125rem);
  font-weight: 700;
  margin-bottom: 4px;
}

.role {
  font-size: 0.9rem;
  opacity: 0.7;
  margin-bottom: 10px;
}

/* Socials */
.socials {
  display: flex;
  justify-content: center;
  gap: 12px;
}

.social-btn {
  width: 38px;
  height: 38px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  background: #1a1a1a;
  border: 1px solid rgba(255, 255, 255, 0.15);
  color: #fff;
  font-size: 0.85rem;
  transition: all 0.25s ease;

  &:hover,
  &:focus-visible {
    background: #e63946;
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(230, 57, 70, 0.4);
  }
}

/* Controls */
.ctrl-btn {
  --s: clamp(42px, 5vw, 50px);
  width: var(--s);
  height: var(--s);
  border-radius: 50%;
  border: 2px solid #111;
  background: #f5f5f5;
  position: relative;
  transition: background 0.25s ease;

  &::after {
    font-size: 16px;
    color: #111;
  }

  &:hover {
    background: #111;
  }
  &:hover::after {
    color: #fff;
  }
}

/* Pagination */
.experts-pagination :deep(.swiper-pagination-bullet) {
  width: 8px;
  height: 8px;
  background: #bbb;
  opacity: 0.7;
  margin: 0 4px !important;
}
.experts-pagination :deep(.swiper-pagination-bullet-active) {
  background: #111;
  opacity: 1;
  transform: scale(1.2);
}

/* Responsive */
@media (max-width: 575.98px) {
  .info {
    padding: 14px;
  }
  .social-btn {
    width: 34px;
    height: 34px;
  }
}
</style>
