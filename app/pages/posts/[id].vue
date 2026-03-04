<script setup lang="ts">
const route = useRoute()
// Lorsque vous accedez a /posts/1, route.params.id vaudra 1
console.log(route.params.id)

const postId = computed(() => String(route.params.id ?? ''))

const title = computed(() => {
  if (postId.value === '1') {
    return "C'est l'heure du duel"
  }

  if (postId.value === '2') {
    return 'En avant Pikachu'
  }

  return `Post numero ${postId.value}`
})
</script>

<template>
  <article class="card">
    <h2>{{ title }}</h2>
    <p>Vous consultez le post ID: <strong>{{ postId }}</strong></p>

    <nav class="post-nav" aria-label="Navigation entre les articles">
      <NuxtLink to="/posts/1">Article 1</NuxtLink>
      <NuxtLink to="/posts/2">Article 2</NuxtLink>
      <NuxtLink to="/posts/3">Article 3</NuxtLink>
    </nav>
  </article>
</template>
