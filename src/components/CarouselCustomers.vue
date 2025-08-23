<script>
import { Swiper, SwiperSlide } from 'swiper/vue';

// Core + moduli
import 'swiper/css';
import 'swiper/css/navigation';
import 'swiper/css/pagination';
import { Pagination, Navigation } from 'swiper/modules';

export default {
  data() {
    return {
      customersReview: [
      { 
        review: "I really wanted to ride a mountain bike, but I couldn't do it because I had no training. Thanks to this club I can now enjoy mountain sports professionally and safely. The coaches are incredibly supportive!", 
        image: 'biker2.jpg', 
        name: 'Jane' 
      },
      { 
        review: "Cycling in the city used to be stressful, but since I became a member I discovered new safe routes and I’m constantly experiencing new adventures. The community here makes every ride exciting.", 
        image: 'biker3.jpg', 
        name: 'Michael' 
      },
      { 
        review: "I just couldn't get enough of riding a bike. Signing up here was the best decision ever. A friendly and competent team, professional trainers, and a lot of fun activities. Thank you for everything!", 
        image: 'biker1.jpg', 
        name: 'Cristian' 
      },
      { 
        review: "This cycling club really changed my life. I met amazing people, improved my endurance, and discovered stunning landscapes. The events are always well organized and motivating.", 
        image: 'biker4.jpg', 
        name: 'Francis' 
      },
      { 
        review: "Professional staff, excellent environment, and top equipment. I feel stronger and more confident every day. It’s not just about training, it’s about being part of a real family.", 
        image: 'biker4.jpg', 
        name: 'Alex' 
      },
      { 
        review: "Before joining, I thought cycling was just a hobby. Now it’s a lifestyle. The personalized coaching sessions, safety focus, and friendly atmosphere are what make this club unique.", 
        image: 'biker2.jpg', 
        name: 'Sophie' 
      },
    ],
      breakpoints: {
        0:    { slidesPerView: 1, spaceBetween: 16 },
        576:  { slidesPerView: 1, spaceBetween: 20 },
        768:  { slidesPerView: 2, spaceBetween: 24 },
        992:  { slidesPerView: 3, spaceBetween: 28 },
        1200: { slidesPerView: 4, spaceBetween: 40 }, // 4 in desktop
        1400: { slidesPerView: 4, spaceBetween: 56 }, // anche su schermi enormi restano 4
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
  <section id="customer-review" class="py-5">
    <div class="container">
      <div class="text-center mb-5">
        <h2 class="fw-bold in-page pt-3">What Are Our Customers Saying?</h2>
        <p class="text-muted">
          Every customer is valuable to us. Here are the reviews of some of our customers who chose us.
        </p>
      </div>

      <Swiper
        class="reviews-swiper"
        :modules="modules"
        :loop="true"
        :grabCursor="true"
        :round-lengths="true"
        :slides-per-view="4"
        :space-between="32"
        :breakpoints="breakpoints" 
        :centered-slides="false"
        :navigation="{ nextEl: '.reviews-next', prevEl: '.reviews-prev' }"
        :pagination="{ el: '.reviews-pagination', clickable: true }"
        :watch-overflow="true"
      >
        <SwiperSlide v-for="(elem, i) in customersReview" :key="'rev-' + i">
          <article class="review-card h-100 d-flex flex-column">
            <div class="quote-icon">“</div>

            <div class="review-content flex-fill d-flex flex-column justify-content-between">
              <p class="review-text">
                {{ elem.review }}
              </p>

              <div class="reviewer mt-4">
                <div class="avatar">
                  <img
                    :src="getImagePath(elem.image)"
                    :alt="`${elem.name} photo`"
                    loading="lazy"
                    decoding="async"
                  />
                </div>
                <div class="name">{{ elem.name }}</div>
              </div>
            </div>
          </article>
        </SwiperSlide>
      </Swiper>

      <!-- Controls -->
      <div class="reviews-controls d-flex align-items-center justify-content-center gap-3 mt-4">
        <button type="button" class="reviews-prev ctrl-btn" aria-label="Previous review"></button>
        <div class="reviews-pagination text-center"></div>
        <button type="button" class="reviews-next ctrl-btn" aria-label="Next review"></button>
      </div>
    </div>
  </section>
</template>

<style lang="scss" scoped>
.container { max-width: 1140px; }
#customer-review { background: #fbfbfb; }

/* *** STOP peeking: niente 5ª card visibile *** */
.reviews-swiper { overflow: hidden; } /* prima era visible → mostrava una slide in più */

/* Uniformo le altezze delle slide */
.reviews-swiper :deep(.swiper-wrapper) { align-items: stretch; }
.reviews-swiper :deep(.swiper-slide) {
  display: flex;          /* per far riempire h-100 */
  box-sizing: border-box; /* sicurezza */
  /* niente margin:0 !important */
}


/* Card */
.review-card {
  min-height: 320px;               /* altezza minima uniforme */
  border-radius: 16px;
  background: #fff;
  padding: clamp(16px, 3vw, 24px);
  box-shadow: 0 6px 16px rgba(0,0,0,.08);
  transition: transform .25s ease, box-shadow .25s ease;

  &:hover {
    transform: translateY(-4px);
    box-shadow: 0 12px 28px rgba(0,0,0,.12);
  }
}

.quote-icon {
  position: absolute;
  top: 12px; left: 16px;
  font-size: 64px;
  color: rgba(0,0,0,.08);
  user-select: none; pointer-events: none;
}

.review-content { display: flex; flex-direction: column; height: 100%; }
.review-text { margin: 0; color: #333; font-size: clamp(.95rem,1.2vw,1.05rem); line-height: 1.7; flex-grow: 1; }

.reviewer { display: flex; align-items: center; gap: 12px; }
.avatar { width: 56px; height: 56px; border-radius: 50%; overflow: hidden; border: 2px solid #111;
  img { width: 100%; height: 100%; object-fit: cover; }
}
.name { font-weight: 700; font-size: 1rem; }

/* Controls */
.ctrl-btn {
  --s: clamp(42px, 5vw, 50px);
  width: var(--s); height: var(--s);
  border-radius: 50%;
  border: 2px solid #111;
  background: #f5f5f5;

  &::after { font-size: 16px; color: #111; }
  &:hover { background: #111; }
  &:hover::after { color: #fff; }
}

/* Pagination */
.reviews-pagination :deep(.swiper-pagination-bullet) {
  width: 8px; height: 8px; background: #bbb; opacity: .75; margin: 0 4px !important;
}
.reviews-pagination :deep(.swiper-pagination-bullet-active) {
  background: #111; opacity: 1; transform: scale(1.2);
}
</style>
