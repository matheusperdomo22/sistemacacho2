<template>
  <div class="navbar bg-base-100 shadow-sm">
    <div class="flex-1 flex items-center gap-2">
      <img
        src="https://static.vecteezy.com/system/resources/previews/017/744/677/original/video-game-icon-png.png"
        alt="Controle de videogame"
        class="w-15 h-15"
      />

      <a class="btn btn-ghost text-xl">Steam</a>
    </div>

    <div class="flex-none">
      <ul class="menu menu-horizontal px-1">
        <li>
          <details>
            <summary>Categorias</summary>
            <ul class="bg-base-100 rounded-t-none p-2">
              <li><a>Ação</a></li>
              <li><a>Aventura</a></li>
              <li><a>RPG</a></li>
            </ul>
          </details>
        </li>
      </ul>
    </div>
  </div>
</template>

<script>
export default {
  name: "NavBar",
};
</script>
