<script>
export default {
  data() {
    return {};
  },
  methods: {}
};
</script>

<template>
  <header class="site-header fixed-top shadow-sm">
    <nav class="navbar navbar-expand-lg bg-white w-100">
      <div class="container-fluid d-flex align-items-center justify-content-between">
        
        <!-- Logo -->
        <router-link :to="{ name: 'home' }" class="navbar-brand d-flex align-items-center">
          <img class="logo" src="../assets/img/logo-gobike.png" alt="GoBike logo" />
        </router-link>

        <!-- Desktop nav (centrato) -->
        <div class="d-none d-lg-flex flex-grow-1 justify-content-center">
          <ul class="navbar-nav gap-3">
            <li class="nav-item">
              <router-link :to="{ name: 'about' }" class="nav-link">About Us</router-link>
            </li>
            <li class="nav-item dropdown">
              <a class="nav-link dropdown-toggle" href="#" role="button" data-bs-toggle="dropdown" aria-expanded="false">
                Training
              </a>
              <ul class="dropdown-menu">
                <li><a class="dropdown-item" href="#">Riding Lesson</a></li>
                <li><a class="dropdown-item" href="#">Safe Driving</a></li>
                <li><a class="dropdown-item" href="#">Mountain Bike</a></li>
                <li><a class="dropdown-item" href="#">Trail Drive</a></li>
                <li><a class="dropdown-item" href="#">Pedaling</a></li>
                <li><a class="dropdown-item" href="#">All Training</a></li>
              </ul>
            </li>
            <li class="nav-item">
              <router-link :to="{ name: 'packages' }" class="nav-link">Packages</router-link>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#">Blog</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#">Contact</a>
            </li>
          </ul>
        </div>

        <!-- Desktop CTA (a destra) -->
        <div class="d-none d-lg-flex">
          <div class="button-upcoming-events d-flex align-items-center">
            <img src="../assets/img/racing-helmet.png" alt="Helmet" />
            <p class="m-0">
              <router-link :to="{ name: 'events'}" class="text-white text-decoration-none fw-bold">
                Upcoming events
              </router-link>
            </p>
            <i class="fa-solid fa-arrow-right ms-2"></i>
          </div>
        </div>

        <!-- Toggler (mobile) -->
        <button
          class="navbar-toggler d-lg-none"
          type="button"
          data-bs-toggle="offcanvas"
          data-bs-target="#mainNavbar"
          aria-controls="mainNavbar"
          aria-label="Toggle navigation"
        >
          <span class="navbar-toggler-icon"></span>
        </button>

        <!-- Offcanvas (mobile menu) -->
        <div class="offcanvas offcanvas-end main-offcanvas d-lg-none" tabindex="-1" id="mainNavbar">
          <div class="offcanvas-header">
            <h5 class="m-0">Menu</h5>
            <button type="button" class="btn-close" data-bs-dismiss="offcanvas" aria-label="Close"></button>
          </div>
          <div class="offcanvas-body">
            <ul class="navbar-nav">
              <li class="nav-item">
                <router-link :to="{ name: 'about' }" class="nav-link">About Us</router-link>
              </li>
              <li class="nav-item dropdown">
                <a class="nav-link dropdown-toggle" href="#" role="button" data-bs-toggle="dropdown" aria-expanded="false">
                  Training
                </a>
                <ul class="dropdown-menu">
                  <li><a class="dropdown-item" href="#">Riding Lesson</a></li>
                  <li><a class="dropdown-item" href="#">Safe Driving</a></li>
                  <li><a class="dropdown-item" href="#">Mountain Bike</a></li>
                  <li><a class="dropdown-item" href="#">Trail Drive</a></li>
                  <li><a class="dropdown-item" href="#">Pedaling</a></li>
                  <li><a class="dropdown-item" href="#">All Training</a></li>
                </ul>
              </li>
              <li class="nav-item">
                <router-link :to="{ name: 'packages' }" class="nav-link">Packages</router-link>
              </li>
              <li class="nav-item">
                <a class="nav-link" href="#">Blog</a>
              </li>
              <li class="nav-item">
                <a class="nav-link" href="#">Contact</a>
              </li>

              <!-- CTA in offcanvas -->
              <li class="nav-item mt-3">
                <div class="button-upcoming-events d-flex align-items-center justify-content-center">
                  <img src="../assets/img/racing-helmet.png" alt="Helmet" />
                  <p class="m-0">
                    <router-link :to="{ name: 'events'}" class="text-white text-decoration-none fw-bold">
                      Upcoming events
                    </router-link>
                  </p>
                  <i class="fa-solid fa-arrow-right ms-2"></i>
                </div>
              </li>
            </ul>
          </div>
        </div>
      </div>
    </nav>
  </header>
</template>

<style lang="scss" scoped>
.site-header {
  width: 100vw;
  max-width: 100vw;
  top: 0;
  left: 0;
  background: #fff;
  z-index: 1030;
  padding-left: env(safe-area-inset-left);
  padding-right: env(safe-area-inset-right);
}

.logo {
  width: clamp(120px, 16vw, 220px);
  height: auto;
}

/* Navbar links */
.nav-link {
  font-weight: 500;
  padding: 0.5rem 1rem;
  color: #000;
  transition: color 0.2s ease;

  &:hover,
  &.router-link-active {
    color: #e63946;
  }
}

/* CTA */
.button-upcoming-events {
  background-color: #000;
  color: #fff;
  padding: 10px 18px;
  border-radius: 50px;
  transition: all 0.3s ease;
  min-width: 200px;

  img {
    width: 28px;
    height: auto;
  }

  a {
    color: #fff;
    font-size: 0.9rem;
  }

  &:hover {
    background-color: #e63946;
  }
}

/* Toggler */
.navbar-toggler {
  margin: 0;
  padding: 0.5rem 0.6rem;
  max-width: 56px;
  border: 1px solid rgba(0, 0, 0, 0.1);
}

/* Offcanvas mobile */
.main-offcanvas {
  position: fixed;
  top: 0;
  right: 0;
  width: 100vw;
  max-width: 100vw;
  height: 100vh;
  overflow-x: hidden;
}

@media (min-width: 576px) {
  .main-offcanvas {
    width: min(90vw, 320px);
    max-width: 90vw;
  }
}
</style>
