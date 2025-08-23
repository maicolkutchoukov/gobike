<script>
import { store } from '../store.js';
export default {
  data() {
    return { store };
  },
  methods: {
    invertGridToLine() {
      store.flagEvents = true;
    },
    invertLineToGrid() {
      store.flagEvents = false;
    },
  },
};
</script>

<template>
  <section class="events-section py-5">
    <div class="container">
      <!-- Toggle buttons -->
      <div class="d-flex justify-content-end mb-4 gap-2">
        <button
          @click="invertLineToGrid"
          class="toggle-btn"
          :class="{ active: !store.flagEvents }"
        >
          <i class="fa-solid fa-square"></i>
        </button>
        <button
          @click="invertGridToLine"
          class="toggle-btn"
          :class="{ active: store.flagEvents }"
        >
          <i class="fa-solid fa-bars-staggered"></i>
        </button>
      </div>

      <!-- GRID VIEW -->
      <div v-if="!store.flagEvents" class="grid-event-container">
        <div class="row g-4">
          <div
            class="col-12 col-sm-6 col-lg-4"
            v-for="(cardEvent, i) in store.events"
            :key="'grid-' + i"
          >
            <div class="event-card card shadow-sm h-100">
              <div
                class="event-grid-img"
                :style="{
                  backgroundImage: 'url(../src/assets/img/' + cardEvent.img + ')',
                }"
              >
                <div class="inside-card-date shadow-sm">
                  <p>
                    {{ cardEvent.firstDate.split('@')[0].split('/')[2] }} <br />
                    {{ cardEvent.firstDate.split('@')[0].split('/')[1] }}
                  </p>
                </div>
              </div>
              <div class="card-body">
                <h5 class="fw-bold">{{ cardEvent.name }}</h5>
                <p class="text-muted mb-1">
                  <i class="fa-regular fa-clock"></i>
                  {{ cardEvent.firstDate }} - {{ cardEvent.lastDate }}
                </p>
                <p class="text-muted mb-1">
                  <i class="fa-solid fa-location-dot"></i> {{ cardEvent.city }}
                </p>
                <span class="badge bg-light text-dark border">
                  {{ cardEvent.type }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- LIST VIEW -->
      <div v-else class="inline-event-container">
        <div
          class="inline-event row g-0 mb-4 shadow-sm border rounded overflow-hidden"
          v-for="(cardEvent, i) in store.events"
          :key="'line-' + i"
        >
          <!-- Img -->
          <div class="col-12 col-md-5">
            <div
              class="event-line-img h-100"
              :style="{
                backgroundImage: 'url(../src/assets/img/' + cardEvent.img + ')',
              }"
            ></div>
          </div>

          <!-- Date -->
          <div class="col-12 col-md-2 d-flex align-items-center justify-content-center date-col py-3 py-md-0">
            <div class="text-center px-2">
              <h2 class="fw-bold mb-0">
                {{ cardEvent.firstDate.split('@')[0].split('/')[2] }}
              </h2>
              <small class="text-uppercase">
                {{ cardEvent.firstDate.split('@')[0].split('/')[1] }}
              </small>
            </div>
            <div class="text-center px-2">
              <h2 class="fw-bold mb-0">
                {{ cardEvent.lastDate.split('@')[0].split('/')[2] }}
              </h2>
              <small class="text-uppercase">
                {{ cardEvent.lastDate.split('@')[0].split('/')[1] }}
              </small>
            </div>
          </div>

          <!-- Content -->
          <div class="col-12 col-md-5 p-3 d-flex flex-column justify-content-center">
            <h5 class="fw-bold">{{ cardEvent.name }}</h5>
            <p class="text-muted mb-1">
              <i class="fa-regular fa-clock"></i>
              {{ cardEvent.firstDate }} - {{ cardEvent.lastDate }}
            </p>
            <p class="text-muted mb-2">
              <i class="fa-solid fa-location-dot"></i> {{ cardEvent.city }}
            </p>
            <span class="badge bg-light text-dark border align-self-start">
              {{ cardEvent.type }}
            </span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style lang="scss" scoped>
/* Section spacing */
.events-section {
  background: #fafafa;
}

/* Toggle buttons */
.toggle-btn {
  border: 1px solid #ccc;
  background: #fff;
  padding: 6px 12px;
  border-radius: 6px;
  color: #555;
  transition: all 0.25s ease;

  &.active,
  &:hover {
    background: #000;
    color: #fff;
  }
}

/* Grid cards */
.event-card {
  border-radius: 12px;
  overflow: hidden;
  transition: transform 0.25s ease, box-shadow 0.25s ease;

  &:hover {
    transform: translateY(-4px);
    box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
  }
}

.event-grid-img {
  height: 220px;
  background-size: cover;
  background-position: center;
  position: relative;
}

.inside-card-date {
  background: #fff;
  width: 64px;
  height: 64px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 0.9rem;
  position: absolute;
  top: 12px;
  left: 12px;
}

/* List view */
.inline-event {
  background: #fff;

  .event-line-img {
    background-size: cover;
    background-position: center;
    min-height: 200px;
  }

  .date-col h2 {
    font-size: 2rem;
  }

  small {
    display: block;
    font-weight: 600;
    font-size: 0.75rem;
  }
}

/* Responsive tweaks */
@media (max-width: 767.98px) {
  .inline-event .date-col {
    flex-direction: row;
    justify-content: space-around !important;
    width: 100%;
    padding: 1rem;
    border-top: 1px solid #eee;
  }
}
</style>
