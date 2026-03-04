<script setup lang="ts">
import logoAsset from '~/assets/images/logo-assets.svg'
</script>

<template>
  <section class="card">
    <h2>Accueil</h2>
    <p>
      Ce mini site valide le TD Nuxt: pages statiques, route dynamique et gestion des
      ressources.
    </p>

    <div class="logos-grid">
      <figure>
        <figcaption>Logo depuis <code>public/</code></figcaption>
        <img
          src="/logo-public.svg"
          alt="Logo servi depuis public"
          width="120"
          height="120"
        >
        <code>/logo-public.svg</code>
      </figure>

      <figure>
        <figcaption>Logo depuis <code>assets/</code></figcaption>
        <img
          :src="logoAsset"
          alt="Logo importe depuis assets"
          width="120"
          height="120"
        >
        <code>{{ logoAsset }}</code>
      </figure>
    </div>
  </section>
</template>
