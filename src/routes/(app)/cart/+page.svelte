<script lang="ts">
  import { cartStore, syncCart, removeItem } from "#lib/cart";
  import { BlockTitle } from "konsta/svelte";
  $effect(() => syncCart());
  console.log($cartStore);
  let total = $derived($cartStore.reduce((sum, i) => sum + i.cost, 0));
</script>

{#if $cartStore.length === 0}
  <section
    id="cart"
    class="py-20 px-6 h-[80vh] w-[95vw] mx-auto flex flex-col text-(--color-on-background) items-center justify-between"
  >
    <BlockTitle>Cart Is Empty</BlockTitle>
    <div>
      <p>Oops! Looks like your cart is empty.</p>
      <p>Check out the menu and add your favourite items to the cart</p>
    </div>

    <a href="/menu" class="mt-4 inline-block text-amber-500 underline"
      >Browse the menu</a
    >
  </section>
{:else}
  <div class="p-4 pb-38 md:pb-49 max-w-3xl mx-auto">
    <div class="flex flex-col gap-4">
      {#each $cartStore as item (item.id)}
        <div
          class="flex items-center gap-3 rounded-2xl border border-surface-container bg-surface p-3"
        >
          <img
            src={item.imageUrl}
            alt={item.name}
            class="h-16 w-16 rounded-xl object-cover"
          />
          <div class="flex-1">
            <h3 class="font-bold text-primary">
              {item.name}
              {#if item.flavour}
                <span class="text-primary font-normal text-sm"
                  >({item.flavour})</span
                >
              {/if}
            </h3>
            <p class="text-xs text-amber-500 font-bold">
              ₦{item.cost.toLocaleString()}
            </p>
            <p class="text-xs text-surface-tint">Qty: {item.quantity}</p>
          </div>
          <button
            onclick={() => removeItem(item)}
            aria-label="Remove item"
            class="flex items-center justify-center h-10 w-10 rounded-full bg-red-500/10 text-red-400 active:bg-red-500/30 transition"
          >
            <svg
              xmlns="http://www.w3.org/2000/svg"
              width="18"
              height="18"
              fill="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                d="M9 3v1H4v2h1v13a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V6h1V4h-5V3H9zm0 5BlockTitlev9H9V8zm4 0BlockTitlev9h-2V8z"
              />
            </svg>
          </button>
        </div>
      {/each}
    </div>

    <div
      class="fixed bottom-20 md:bottom-0 inset-x-0
  w-full max-w-3xl mx-auto
  bg-surface border-t border-surface-container
  p-4 flex flex-col gap-3"
    >
      <div class="flex justify-between font-bold text-surface-tint">
        <span>Total</span>
        <span>₦{total.toLocaleString()}</span>
      </div>
      <a href="/cart/checkout">
        <button
          class="w-full rounded-xl bg-amber-500 text-black font-bold px-6 py-4 active:scale-95 transition"
        >
          Checkout
        </button>
      </a>
    </div>
  </div>
{/if}
