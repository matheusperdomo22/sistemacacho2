<template>
  <div
    class="card card-border bg-base-100 m-4 shadow-md hover:shadow-lg transition-shadow duration-300 rounded-2xl border border-gray-200"
  >
    <!-- CONTAINER DA IMAGEM AJUSTADO PARA PAISAGEM -->
    <div
      class="w-full h-60 flex items-center justify-center overflow-hidden bg-gray-50 rounded-t-2xl"
    >
      <img
        :src="jogos.imagem"
        alt="Imagem do produto"
        class="w-full h-full object-contain hover:scale-105 transition-transform duration-500"
      />
    </div>

    <div class="card-body p-5">
      <h2 class="card-title text-lg font-semibold text-gray-800">
        {{ jogos.nome }}
      </h2>
      <p class="text-sm text-gray-600 leading-snug">
        {{ jogos.descricao }}
      </p>
      <p class="font-semibold text-amber-800 mt-1 uppercase text-sm">
        {{ jogos.categoria }}
      </p>
      <p class="font-bold text-xl text-gray-900 mt-2">
        R$ {{ jogos.preco.toFixed(2) }}
      </p>

      <div class="card-actions justify-end mt-3">
        <button
          class="btn bg-amber-900 hover:bg-amber-800 border-0 text-white px-6 py-2 rounded-full transition-transform duration-300 hover:scale-105"
        >
          Comprar
        </button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "Card",
  props: {
    jogos: Object,
  },
};
</script>
