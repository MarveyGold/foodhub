<script lang="ts">
  import { enhance } from "$app/forms";
  import { BlockTitle, Block, List, ListItem } from "konsta/svelte";

  let { data } = $props();
</script>

<svelte:head>
  <title>Manage Menu | Hadeva Bakes</title>
</svelte:head>

<main class="mx-auto w-full max-w-lg pb-24">
  <BlockTitle large>Manage Menu</BlockTitle>

  {#if data.menu.length === 0}
    <Block strongIos insetIos class="text-center text-sm opacity-70">
      No items on the menu yet
    </Block>
  {:else}
    <List strongIos insetIos>
      {#each data.menu as product (product._id)}
        <ListItem
          title={product.name}
          subtitle="{product.category} · ₦{product.price.toLocaleString()}"
          text={product.size
            ? `${product.size} inches · ${product.layers} layers`
            : undefined}
        >
          {#snippet media()}
            <img
              src={product.imageUrl}
              alt={product.name}
              class="size-16 rounded-xl object-cover"
            />
          {/snippet}
          {#snippet after()}
            <form method="POST" action="?/delete" use:enhance>
              <input type="hidden" name="_id" value={product._id} />
              <button
                type="submit"
                aria-label="Delete {product.name}"
                class="flex size-10 items-center justify-center rounded-full bg-red-500/10 text-red-400 transition active:bg-red-500/30"
              >
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  width="18"
                  height="18"
                  fill="currentColor"
                  viewBox="0 0 24 24"
                >
                  <path
                    d="M9 3v1H4v2h1v13a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V6h1V4h-5V3H9zm0 5h2v9H9V8zm4 0h2v9h-2V8z"
                  />
                </svg>
              </button>
            </form>
          {/snippet}
        </ListItem>
      {/each}
    </List>
  {/if}
</main>
