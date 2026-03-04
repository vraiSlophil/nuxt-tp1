<template>
  <div class="app-shell">
    <NuxtRouteAnnouncer />

    <header class="site-header">
      <h1>TP1 - Premier projet Nuxt</h1>

      <nav class="site-nav" aria-label="Navigation principale">
        <NuxtLink to="/">Accueil</NuxtLink>
        <NuxtLink to="/bonjour">Bonjour</NuxtLink>
        <NuxtLink to="/a-propos">A propos</NuxtLink>
        <NuxtLink to="/posts/1">Post 1</NuxtLink>
        <NuxtLink to="/posts/2">Post 2</NuxtLink>
      </nav>
    </header>

    <main class="site-main">
      <NuxtPage />
    </main>
  </div>
</template>

<style>
.app-shell {
  margin: 0 auto;
  max-width: 920px;
  padding: 2rem 1rem 3rem;
}

.site-header h1 {
  margin: 0;
}

.site-nav {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-top: 1rem;
}

.site-nav a {
  border: 1px solid #1f2937;
  border-radius: 9999px;
  color: #111827;
  padding: 0.35rem 0.8rem;
  text-decoration: none;
}

.site-nav a.router-link-active {
  background: #111827;
  color: #f9fafb;
}

.site-main {
  margin-top: 1.5rem;
}
</style>
