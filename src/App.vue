<script setup>
import { ref } from 'vue'
import SpeciesCategory from './components/SpeciesCategory.vue'
import categories from "./assets/categories.json";
import logo_guiguide from "./assets/logo_guiguide.png";
import logo_zoziologie from "./assets/logo_zoziologie.svg";

const searchQuery = ref('')
</script>

<template>
  <input
    v-model="searchQuery"
    type="search"
    placeholder="Buscar especie"
    class="search-input"
  />

  <!-- Categories, right under the search bar -->
  <nav class="category-bar" aria-label="Categorías">
    <b-button
      squared
      size="sm"
      v-for="r in categories"
      :key="r.category"
      :class="r.code === current_category.code ? 'current-categories-button' : 'categories-button'"
      @click="changeCategory(r); searchQuery = ''">
      <b-icon icon="binoculars" />
      {{ r.name }}
    </b-button>
  </nav>

  <SpeciesCategory :category="current_category" :searchQuery="searchQuery" />

  <footer class="app-footer">
    <div class="bg-dark text-light align-items-center px-3 py-2 w-100 justify-content-between">
      Made with <b-icon icon="heart" /> by
      <a href="https://guiguide.alwaysdata.net/" target="_blank" title="guiguide.alwaysdata.net"
        ><b-img :src="logo_guiguide" class="zozio"></b-img>
      Guillaume Normand</a>. Inspired by 
      <a href="https://zoziologie.raphaelnussbaumer.com/see-your-observations/" target="_blank" title="zoziologie.com"
        ><b-img :src="logo_zoziologie" class="zozio"></b-img></a> and <a href="https://everybird.app/">Everybird</a>
    </div>
  </footer>
</template>

<script>
export default {
  data() {
    return {
      logo_zoziologie: logo_zoziologie,
      logo_guiguide: logo_guiguide,
      categories: categories,
      current_category: {},
    }
  },
  methods: {
    changeCategory(r) {
      this.current_category = r;
    }
  },
}
</script>
