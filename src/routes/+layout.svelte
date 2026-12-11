<!-- src/routes/+layout.svelte -->
<script lang="ts">
  import { App } from "konsta/svelte";
  import "../app.css";
  import { Toaster } from "@yusufceng1z/ding-svelte";
  let { children } = $props();
</script>

<svelte:head>
  <title>Hadeva Bakes</title>
  <meta
    name="description"
    content="Order fresh custom cakes, snacks and drinks from Hadeva Bakes. Fast delivery in Benin City."
  />
</svelte:head>
<Toaster />
<main class="light">
  <App theme="ios" safeAreas>
    {@render children()}
  </App>
</main>
