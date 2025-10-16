<template>
  <footer
    class="footer bg-amber-900 text-white p-6 flex flex-col md:flex-row justify-between items-center gap-6"
  >
    <!-- Logo e nomes -->
    <div class="flex flex-col items-center md:items-start gap-2">
      <img
        src="https://static.vecteezy.com/system/resources/previews/017/744/677/original/video-game-icon-png.png"
        alt="Controle de videogame"
        class="w-16 h-16"
      />
      <h3 class="text-lg font-semibold text-center md:text-left">
        Pedro Henrique S. P.<br />
        Vitor Hugo S. C.
      </h3>
    </div>

    <!-- Redes Pedro -->
    <div class="flex flex-col items-center md:items-start gap-2">
      <p class="font-medium">Pedro Henrique</p>
      <div class="flex flex-row gap-2">
        <a
          href="https://www.instagram.com/schenattopires"
          target="_blank"
          rel="noopener noreferrer"
        >
          <img
            src="http://pluspng.com/img-png/instagram-logo-eps-png-instagram-logo1-instagram-logo-1915.png"
            alt="Instagram"
            class="w-6 h-6"
          />
        </a>
        <a
          href="https://wa.me/5567999557447"
          target="_blank"
          rel="noopener noreferrer"
        >
          <img
            src="https://creazilla-store.fra1.digitaloceanspaces.com/icons/3216044/whatsapp-logo-icon-md.png"
            alt="WhatsApp Pedro"
            class="w-6 h-6"
          />
        </a>
      </div>
    </div>

    <!-- Redes Vitor -->
    <div class="flex flex-col items-center md:items-start gap-2">
      <p class="font-medium">Vitor Hugo</p>
      <div class="flex flex-row gap-2">
        <a
          href="https://www.instagram.com/vitor_sestari_carvalho"
          target="_blank"
          rel="noopener noreferrer"
        >
          <img
            src="http://pluspng.com/img-png/instagram-logo-eps-png-instagram-logo1-instagram-logo-1915.png"
            alt="Instagram Vitor"
            class="w-6 h-6"
          />
        </a>
        <a
          href="https://wa.me/5567999308380"
          target="_blank"
          rel="noopener noreferrer"
        >
          <img
            src="https://creazilla-store.fra1.digitaloceanspaces.com/icons/3216044/whatsapp-logo-icon-md.png"
            alt="WhatsApp Vitor"
            class="w-6 h-6"
          />
        </a>
      </div>
    </div>
  </footer>
</template>

<script>
export default {
  name: "Rodape",
};
</script>
