<script setup>
import { ref, computed } from "vue";
import { categories, services } from "./data/services.js";
import { faqs } from "./data/faq.js";

const selectedCategory = ref("All");
const showUnavailable = ref(true);
const openFaqId = ref(null);

const visibleServices = computed(() =>
  services.filter((service) => {
    const matchesCategory = selectedCategory.value === "All" || service.category === selectedCategory.value;
    const matchesAvailability = showUnavailable.value || service.available;
    return matchesCategory && matchesAvailability;
  })
);

function toggleFaq(id) {
  openFaqId.value = openFaqId.value === id ? null : id;
}
</script>

<template>
  <header class="site-header">
    <h1 class="logo">Harborview</h1>
    <nav aria-label="Main">
      <a href="#services">Services</a>
      <a href="#faq">FAQ</a>
    </nav>
  </header>
  <main>
    <section id="services">
      <h2>Our Services</h2>
      <div class="filters" role="group" aria-label="Filter services by category">
        <button
          v-for="category in categories"
          :key="category"
          type="button"
          :class="{ active: category === selectedCategory }"
          :aria-pressed="category === selectedCategory"
          @click="selectedCategory = category"
        >
          {{ category }}
        </button>
      </div>
      <label class="toggle">
        <input v-model="showUnavailable" type="checkbox" />
        Show unavailable services
      </label>
      <p v-if="visibleServices.length === 0">No services match your filters.</p>
      <ul v-else class="card-grid">
        <li v-for="service in visibleServices" :key="service.id" class="card" :class="{ unavailable: !service.available }">
          <h3>{{ service.name }}</h3>
          <p>{{ service.description }}</p>
          <span v-if="!service.available" class="badge">Unavailable</span>
        </li>
      </ul>
    </section>
    <section id="faq">
      <h2>Frequently Asked Questions</h2>
      <div v-for="faq in faqs" :key="faq.id" class="faq-item">
        <h3>
          <button type="button" :aria-expanded="openFaqId === faq.id" :aria-controls="`faq-${faq.id}`" @click="toggleFaq(faq.id)">
            {{ faq.question }}
          </button>
        </h3>
        <p v-show="openFaqId === faq.id" :id="`faq-${faq.id}`">{{ faq.answer }}</p>
      </div>
    </section>
  </main>
</template>
