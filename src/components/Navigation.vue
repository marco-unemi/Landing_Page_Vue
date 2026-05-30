<script setup>
const navItems = [
  { href: "#servicios", label: "Especialidades" },
  { href: "#proceso", label: "Proceso" },
  { href: "#contacto", label: "Contacto" },
];
</script>

<template>
  <header class="site-header">
    <nav class="container nav" aria-label="Navegación principal">
      <a 
        class="brand"
        href="#inicio"
        aria-label="Forma Arquitectura inicio"
      >
        Forma Arquitectura
      </a>

      <ul class="nav-links">
        <li v-for="item in navItems" :key="item.href">
          <a :href="item.href">{{ item.label }}</a>
        </li>
      </ul>
    </nav>
  </header>
</template>