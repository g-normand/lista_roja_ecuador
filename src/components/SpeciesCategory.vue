<template>
<b-container fluid class="h-100 bg-light overflow-auto" id="specieslist">
  <b-row class="h-100">
    <b-col class="h-100 d-flex flex-column py-2">
       <b-card v-if="filtered_name">
        <b-card-body>
          <h3> {{ filtered_name }} ({{ filtered_list.length }})</h3>
          <!-- Species grid: 3 per row on phones, 4 per row otherwise -->
          <div class="species-grid">
            <div
              v-for="sp in pagedList"
              :key="sp.species_code || sp.scientific_name"
              class="species-tile"
              role="button"
              tabindex="0"
              @click="openDetail(sp)"
              @keyup.enter="openDetail(sp)"
            >
              <div class="species-tile-img">
                <img
                  :src="'https://birdalbum.com/img/t/' + lowerName(sp.english_name) + '.webp?v=db557466'"
                  alt="No illustración en BirdAlbum"
                >
              </div>
              <div class="species-tile-name">{{ sp.english_name }}</div>
              <div class="species-tile-sci">{{ sp.scientific_name }}</div>
              <div class="species-tile-badges">
                EC :
                <span v-if="sp.category && badgeEC(sp)" class="ebirdBadge" :class="badgeEC(sp).cls">
                  <span class="Badge-label">{{ badgeEC(sp).label }}</span>
                </span> / mundo :
                <span class="ebirdBadge" :class="badgeWorld(sp).cls">
                  <span class="Badge-label">{{ badgeWorld(sp).label }}</span>
                </span>
              </div>
            </div>
          </div>

          <!-- Detail popup for a clicked species -->
          <b-modal
            id="species-detail"
            v-model="showDetail"
            size="md"
            centered
            scrollable
            hide-footer
            :title="selected ? selected.spanish_name : ''"
          >
            <div v-if="selected">
             <p class="mb-1">
                  <b-link :href="selected.species_code + '/EC'" target="_blank">{{ selected.english_name }}</b-link>  <i>{{ selected.scientific_name }}</i>                
              </p>
              <div v-if="selected.notes" class="mb-2">
                <b>Nota</b> : {{selected.notes}} 
              </div>
              <p class="mb-2">
                EC :
                <span v-if="badgeEC(selected)" class="ebirdBadge" :class="badgeEC(selected).cls">
                  <span class="Badge-label">{{ badgeEC(selected).label }}</span>
                </span>
                &nbsp; Mundo :
                <span class="ebirdBadge" :class="badgeWorld(selected).cls">
                  <span class="Badge-label">{{ badgeWorld(selected).label }}</span>
                </span>
              </p>
              <div v-if="!selected.ebird_picture">No hay imágenes</div>
              <iframe
                v-else
                :src="selected.ebird_picture + '/embed'"
                class="detail-iframe"
                frameborder="0"
                allowfullscreen
              ></iframe>
            </div>
          </b-modal>

           <b-pagination
              v-if="filtered_list.length > perPage"
              v-model="currentPage"
              :total-rows="filtered_list.length"
              :per-page="perPage"
              align="center"
              class="my-2"
            />
        </b-card-body>
      </b-card>
      <b-card fluid class="h-100 bg-light" v-if="!filtered_name">
        <h3>Lista roja de las aves del Ecuador</h3>
        Por cada especie, se puede ver detalles, dando un click sobre la illustración.<br />
        <br />
        Los datos provienen de : 
        <a href="https://avesconservacion.org/wp-content/uploads/2021/11/1-LR-lista_roja_avesEC.pdf" target="_blank"><img src="https://multimedia20stg.blob.core.windows.net/post/post1732post1732Lista%20roja-min.png" width="300px" /></a><br />Freile, J. F., T. Santander G., G. Jiménez-Uzcátegui, L. Carrasco, D. F. Cisneros-Heredia, E. A. Guevara, M. Sánchez-Nivicela y B. A. Tinoco. (2019). <b>Lista roja de las aves del Ecuador.</b><br /> Ministerio del Ambiente, Aves y Conservación, Comité Ecuatoriano de Registros Ornitológicos, Fundación Charles Darwin, Universidad del Azuay, Red Aves Ecuador y Universidad San Francisco de Quito.
<br /><br />
        Illustracions: <a href="https://birdalbum.com/" target="_blank">Bird Album</a>  (<a href="https://github.com/alchaincyf/huashu-bird-sticker" target="_blank">ver github</a>), CC BY 4.0<br />
        Hay 1 illustración que falta (Lemon-bellied Tufted Flycatcher / Mitrephanes aurantiiventris)<br />
        Fotos : <a href="https://macaulaylibrary.org" target="_blank">Macaulay Library</a><br /><br />
        No se incluyen especies de Preocupación Menor (LC) ni especies no evaluables (NE).
      </b-card>
    </b-col>
  </b-row>
</b-container>
</template>
<script setup>
import { eventBus } from "../main";
import species_list from "../assets/species_list.json";
</script>

<script>
export default {
  data() {
    return {
      species_list: species_list,
      filtered_list: [],
      filtered_name: '',
      currentPage: 1,
      selected: null,
      showDetail: false,
    }
  },
  props: ['category', 'searchQuery'],
  computed: {
    perPage() {
      return 160;
    },
    pagedList() {
      const start = (this.currentPage - 1) * this.perPage;
      return this.filtered_list.slice(start, start + this.perPage);
    },
  },
  methods: {
    openDetail(sp) {
      this.selected = sp;
      this.showDetail = true;
    },
    badgeEC(sp) {
      const map = {
        'NT': ['nt', 'NT'], 'VU': ['vu', 'VU'], 'EN': ['en', 'EN'], 'CR': ['cr', 'CR'],
        'CA-PE': ['ex', 'CR-PE'], 'RE': ['ew', 'RE'], 'DD': ['dd', 'DD'],
      };
      const m = map[sp.category];
      return m ? { cls: 'u-color-constatus-' + m[0], label: m[1] } : null;
    },
    badgeWorld(sp) {
      if (!sp.iucn_status) return { cls: 'u-color-constatus-dd', label: '?' };
      const code = sp.iucn_status.replace('IUCN_', '');
      return { cls: 'u-color-constatus-' + code.toLowerCase(), label: code };
    },
    species_list_table() {
      const normalize = (str) => (str || '').toLowerCase().normalize("NFD").replace(/[\u0300-\u036f]/g, "");

      const q = normalize(this.searchQuery);
      if ((q.length) > 0) {
        this.filtered_list = this.species_list
          .filter((s) => !q || 
            normalize(s.scientific_name).includes(q) ||
            normalize(s.english_name).includes(q) ||
            normalize(s.spanish_name).includes(q) ||
            normalize(s.family).includes(q)
          );
        this.filtered_name = `Busqueda : ${this.searchQuery}`;
      } else {
        this.filtered_list = this.species_list
          .filter((s) => s.category.includes(this.category.code))
        this.filtered_name = this.category.name;
      }
    },
    lowerName(name) {
	    return name.toLowerCase()
		.replace(/['’]/g, '').replace('ñ', 'n')
		.replace(/\s+/g, '-');
     },
  },
  created: function() {
    eventBus.$on("userdata-changed", (data) => {
      this.species_list_table();
    });
  },
  watch: { 
    searchQuery() {
      this.species_list_table();
    },
    category: function(newVal, oldVal) { // watch it
      this.currentPage = 1;
      this.species_list_table();
    },
  },
  mounted: function () {   
  },

};

</script>
