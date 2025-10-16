<template>
  <NavBar />
  <Carrossel />
  <div class="grid md:grid-cols-2 lg:grid-cols-4">
    <Card :jogos="jogos" v-for="jogos in produtos" :key="jogos.id" />
  </div>
  <Rodape />
</template>

<script>
import NavBar from "./components/Navbar.vue";
import Card from "./components/Card.vue";
import produtos from "./assets/produtos.json";
import Carrossel from "./components/Carrossel.vue";
import Rodape from "./components/Rodape.vue";

export default {
  name: "App",
  components: {
    NavBar,
    Card,
    Carrossel,
    Rodape,
  },
  data() {
    return { produtos };
  },
};
</script>
