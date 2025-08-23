<script>
import { store } from '../store.js';
export default {
  data() {
    return {
      store,
      plans: [
        {
          key: 'basic',
          name: 'Basic',
          price: '$19 / mo',
          icon: 'fa-regular fa-handshake',
          tagline: 'Perfect to get started',
          features: [
            'Access to basic features',
            'Email support',
            'Community access',
            '1 project included',
            'Basic documentation'
          ],
          popular: false
        },
        {
          key: 'premium',
          name: 'Premium',
          price: '$49 / mo',
          icon: 'fa-solid fa-gem',
          tagline: 'Best for growing users',
          features: [
            'Everything in Basic',
            'Priority email support',
            'Advanced analytics',
            '5 projects included',
            'Exclusive tutorials'
          ],
          popular: true // evidenzia il piano centrale
        },
        {
          key: 'pro',
          name: 'Pro',
          price: '$99 / mo',
          icon: 'fa-solid fa-crown',
          tagline: 'For professionals and teams',
          features: [
            'Everything in Premium',
            'Dedicated account manager',
            'Unlimited projects',
            '24/7 phone support',
            'Early access to new features'
          ],
          popular: false
        }
      ]
    };
  },
  methods: {}
};
</script>

<template>
  <div class="scroll-watcher"></div>

  <!-- PACKAGES -->
  <div class="container packages">
    <!-- SPECIAL PACKS -->
    <section class="py-5 text-center container">
      <div class="row py-lg-5">
        <div class="col-lg-6 col-md-8 mx-auto special-packs-header">
          <div class="packs-img-container bg-black">
            <i class="fa-solid fa-medal"></i>
          </div>
          <h1>Special Packs</h1>
          <p>Select pricing plan to get more</p>
        </div>
      </div>
    </section>

    <!-- CARDS -->
    <div class="row">
      <div class="col d-flex justify-content-around flex-wrap gap-4">
        <div
          v-for="plan in plans"
          :key="plan.key"
          class="card shadow-sm carta-flippata"
          :class="{'is-popular': plan.popular}"
        >
          <div class="carta-flippata-inner bg-black">
            <!-- FRONTE: icona + info + lista -->
            <div class="carta-flippata-front">
              <div class="bg-black text-white packs-cards-header">
                <div class="icon">
                  <i :class="plan.icon"></i>
                </div>
                <h5>{{ plan.name }}</h5>
                <p>{{ plan.tagline }}</p>
                <div v-if="plan.popular" class="badge-popular">Most Popular</div>
              </div>
              <div class="card-body packs-card bg-white">
                <ul class="packs-cards-list">
                  <li v-for="(feat, idx) in plan.features" :key="idx">
                    {{ feat }}
                  </li>
                </ul>
              </div>
            </div>

            <!-- RETRO: prezzo + CTA -->
            <div
              class="carta-flippata-back bg-black text-white d-flex flex-column justify-content-center align-items-center"
            >
              <div class="text-white retro-card">
                <h5>{{ plan.name.toUpperCase() }}</h5>
                <h4>{{ plan.price }}</h4>
                <button class="btn text-white">Choose Plan</button>
              </div>
            </div>
          </div>
        </div>
        <!-- /card -->
      </div>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.special-packs-header > h1 {
  font-weight: bold;
  font-size: 2.5rem;
  letter-spacing: 1px;
}

.packages {
  margin-top: 50px;
}

.packs-img-container {
  height: 100px;
  width: 100px;
  margin: 0 auto;
  padding: 10px;
  border-radius: 15px;
  background: linear-gradient(135deg, #111, #333);
  display: flex;
  align-items: center;
  justify-content: center;
}
.packs-img-container > * {
  font-size: 70px;
  color: white;
}

.packs-cards-header > h5 {
  font-size: 2em;
  text-align: center;
  margin: 15px 0 0;
}
.packs-cards-header p {
  margin: 8px 0 0;
  opacity: 0.85;
  font-size: 0.95rem;
}

.carta-flippata {
  perspective: 1000px;
  background-color: transparent;
  width: 300px;
  height: 500px;
  margin: 0 15px;
  border-radius: 20px;
  position: relative;
}
.carta-flippata-inner {
  position: relative;
  width: 100%;
  height: 100%;
  transition: transform 0.8s ease-in-out;
  transform-style: preserve-3d;
  border-radius: 20px;
  box-shadow: 0 10px 28px rgba(0, 0, 0, 0.22);
}
.carta-flippata:hover .carta-flippata-inner {
  transform: rotateY(180deg);
}

.carta-flippata-front,
.carta-flippata-back {
  position: absolute;
  width: 100%;
  height: 100%;
  border-radius: 20px;
  backface-visibility: hidden;
  overflow: hidden;
}

/* FRONTE (info piano, con icona e lista) */
.carta-flippata-front {
  background: #fff;
  color: #333;
  transform: rotateY(0deg);
  display: flex;
  flex-direction: column;
}

.packs-cards-header {
  position: relative;
  padding: 22px 20px 18px;
  background: linear-gradient(135deg, #000, #222);
  text-align: center;
  color: white;
  border-bottom: 2px solid #eee;
}
.packs-cards-header .icon > * {
  font-size: 60px;
  margin-bottom: 10px;
}

/* Badge evidenziatore per il piano centrale */
.badge-popular {
  position: absolute;
  top: 12px;
  right: 12px;
  font-size: 0.75rem;
  padding: 6px 10px;
  background: #ffd166;
  color: #111;
  border-radius: 999px;
  font-weight: 700;
  letter-spacing: 0.3px;
}

/* RETRO (prezzo + CTA) */
.carta-flippata-back {
  transform: rotateY(180deg);
  background: linear-gradient(135deg, #000, #222);
  color: white;
  display: flex;
  justify-content: center;
  align-items: center;
}

.retro-card h5 {
  font-size: 1.4rem;
  margin-bottom: 10px;
  font-weight: bold;
  letter-spacing: 1px;
  text-align: center;
}
.retro-card h4 {
  font-size: 2rem;
  font-weight: 700;
  margin-bottom: 15px;
  text-align: center;
}
.retro-card button {
  border: 2px solid white;
  padding: 10px 20px;
  border-radius: 30px;
  background: transparent;
  transition: all 0.25s ease;
  width: 180px;
}
.retro-card button:hover {
  background: white;
  color: black !important;
}

/* Lista feature */
.card-body.packs-card {
  flex: 1;
  display: flex;
  align-items: center;
}
.packs-cards-list {
  width: 100%;
  padding: 0;
  margin: 0;
}
.packs-cards-list > li {
  list-style-type: none;
  text-align: center;
  padding: 12px 10px;
  border-bottom: 1px solid #eee;
  font-size: 0.95rem;
}
.packs-cards-list > li:last-child {
  border-bottom: none;
}

/* Effetto evidenza piano "popular" (bordo e glow) */
.carta-flippata.is-popular .carta-flippata-inner {
  box-shadow: 0 14px 34px rgba(255, 209, 102, 0.25), 0 0 0 2px #ffd166;
}

/* Scroll watcher */
.scroll-watcher {
  height: 5px;
  position: fixed;
  top: 0;
  z-index: 9999;
  background-color: black;
  width: 100%;
  scale: 0 1;
  transform-origin: left;
  animation: scroll-watcher linear;
  animation-timeline: scroll(y);
}
@keyframes scroll-watcher {
  to {
    scale: 1 1;
  }
}

/* Responsive */
@media (max-width: 992px) {
  .carta-flippata {
    width: 320px;
    height: 500px;
    margin-bottom: 24px;
  }
}
@media (max-width: 576px) {
  .carta-flippata {
    width: 100%;
    max-width: 360px;
    margin-left: auto;
    margin-right: auto;
  }
}
</style>
