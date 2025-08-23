<script>
import { store } from '../store.js';
import { Swiper, SwiperSlide } from 'swiper/vue';

// Import Swiper styles
import 'swiper/css';
import 'swiper/css/navigation';
import 'swiper/css/pagination';

// import required modules
import { Pagination, Navigation } from 'swiper/modules';

export default {
  data() {
    return {
      store,
      swiperOptions: {
        loop: true,
        breakpoints: {
          320: { slidesPerView: 1, spaceBetween: 12 },
          560: { slidesPerView: 2, spaceBetween: 20 },
          992: { slidesPerView: 3, spaceBetween: 24 },
          1200: { slidesPerView: 4, spaceBetween: 28 }
        }
      }
    };
  },
  components: {
    Swiper,
    SwiperSlide
  },
  setup() {
    return {
      modules: [Pagination, Navigation]
    };
  }
};
</script>

<template>
  <section id="professionalTrainingsSection" class="swiper-section mb-5 py-5">
    <div class="container">
      <div class="text-center mb-5">
        <h2 class="fw-bold in-page">Our Professional Cycling Trainings</h2>
        <p class="text-muted">Learn from the mountain biking expert.</p>
      </div>

      <Swiper
        :loop="true"
        :breakpoints="swiperOptions.breakpoints"
        :navigation="{ nextEl: '.swiper-button-next', prevEl: '.swiper-button-prev' }"
        :modules="modules"
        class="mySwiper"
      >
        <SwiperSlide>
          <div class="carousel_card">
            <img class="img-fluid" src="../assets/img/training-box-1.jpg" alt="Riding Lesson 1" />
            <div class="card_content">
              <h3>Riding Lesson</h3>
              <a href="#">View</a>
            </div>
          </div>
        </SwiperSlide>
        <SwiperSlide>
          <div class="carousel_card">
            <img class="img-fluid" src="../assets/img/training-box-2.jpg" alt="Safe Driving 2" />
            <div class="card_content">
              <h3>Safe Driving</h3>
              <a href="#">View</a>
            </div>
          </div>
        </SwiperSlide>
        <SwiperSlide>
          <div class="carousel_card">
            <img class="img-fluid" src="../assets/img/training-box-3.jpg" alt="Mountain Bike 3" />
            <div class="card_content">
              <h3>Mountain Bike</h3>
              <a href="#">View</a>
            </div>
          </div>
        </SwiperSlide>
        <SwiperSlide>
          <div class="carousel_card">
            <img class="img-fluid" src="../assets/img/training-box-4.jpg" alt="Trail Drive 4" />
            <div class="card_content">
              <h3>Trail Drive</h3>
              <a href="#">View</a>
            </div>
          </div>
        </SwiperSlide>
        <SwiperSlide>
          <div class="carousel_card">
            <img class="img-fluid" src="../assets/img/training-box-5.jpg" alt="Pedaling 5" />
            <div class="card_content">
              <h3>Pedaling</h3>
              <a href="#">View</a>
            </div>
          </div>
        </SwiperSlide>
      </Swiper>

      <!-- Navigation -->
      <div class="d-flex justify-content-center align-items-center mt-4">
        <div class="swiper-button-prev me-3"></div>
        <div class="swiper-button-next"></div>
      </div>
    </div>
  </section>
</template>

<style lang="scss" scoped>
/* CARD */
.carousel_card {
  position: relative;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.15);
  transition: transform 0.25s ease, box-shadow 0.25s ease;

  &:hover {
    transform: translateY(-6px);
    box-shadow: 0 8px 25px rgba(0, 0, 0, 0.25);
    cursor: grab;
  }
  &:active {
    cursor: grabbing;
  }

  img {
    width: 100%;
    height: 460px;
    object-fit: cover;
  }

  .card_content {
    position: absolute;
    inset: 0;
    background: rgba(0, 0, 0, 0.35);
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
    padding: 20px;
    transition: background 0.3s ease;

    h3 {
      font-weight: 700;
      font-size: 1.1rem;
      color: #fff;
      margin-bottom: 12px;
    }

    a {
      align-self: flex-start;
      text-decoration: none;
      font-weight: 600;
      font-size: 0.95rem;
      background: #000;
      color: #fff;
      padding: 8px 18px;
      border-radius: 999px;
      opacity: 0;
      transform: translateY(10px);
      transition: all 0.3s ease;
    }

    &:hover {
      background: rgba(0, 0, 0, 0.25);

      a {
        opacity: 1;
        transform: translateY(0);
      }
    }
  }
}

/* SWIPER NAVIGATION */
.swiper-button-next,
.swiper-button-prev {
  position: unset !important;
  width: 46px;
  height: 46px;
  border-radius: 50%;
  background: #f0f0f0;
  border: 2px solid #000;
  color: #000;
  display: flex;
  justify-content: center;
  align-items: center;
  transition: background 0.25s ease;

  &::after {
    font-size: 18px;
    font-weight: bold;
  }

  &:hover {
    background: #000;
    color: #fff;
  }
}

/* Responsive fix: cards proporzionate */
@media (max-width: 575.98px) {
  .carousel_card img {
    height: 560px;
  }
}
</style>
