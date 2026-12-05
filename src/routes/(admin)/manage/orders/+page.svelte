<script lang="ts">
  import { enhance } from "$app/forms";
  import {
    BlockTitle,
    Block,
    List,
    ListInput,
    Button,
  } from "konsta/svelte";

  let { data, form } = $props();
  let start = $state(data.startDate ?? "");
  let end = $state(data.endDate ?? "");
  let toast = $state(false);

  $effect(() => {
    if (form?.success || form?.error) {
      toast = true;
      const t = setTimeout(() => (toast = false), 2000);
      return () => clearTimeout(t);
    }
  });

  function statusColor(status: (typeof data.statuses)[number]) {
    if (status === "completed") return "bg-green-500/10 text-green-400";
    if (status === "cancelled") return "bg-red-500/10 text-red-400";
    if (status === "pending") return "bg-stone-500/10 text-stone-400";
    return "bg-amber-500/10 text-amber-400";
  }
</script>

<svelte:head>
  <title>Orders | Hadeva Bakes</title>
</svelte:head>

<main class="mx-auto w-full max-w-lg pb-24">
  <form method="GET">
    <List strongIos insetIos>
      <ListInput
        label="From"
        type="date"
        name="start"
        inputClass="!border-0 !bg-transparent"
        bind:value={start}
      />
      <ListInput
        label="To"
        type="date"
        name="end"
        inputClass="!border-0 !bg-transparent"
        bind:value={end}
      />
    </List>
    <Block class="flex gap-3">
      <Button rounded type="submit">Filter</Button>
      {#if data.startDate || data.endDate}
        <Button rounded outline component="a" href="?">Clear</Button>
      {/if}
    </Block>
  </form>

  <BlockTitle large>Orders</BlockTitle>
  <p class="px-4 pb-2 text-sm opacity-70">{data.orders.length} total</p>

  {#each data.orders as order (order._id)}
    <div class="mx-4 my-3 rounded-2xl border border-surface-container bg-surface p-4">
      <div class="mb-2 flex items-center justify-between">
        <div>
          <span class="text-sm font-bold text-primary">
            #{order._id.slice(-6).toUpperCase()}
          </span>
          <p class="text-xs text-surface-tint">
            {order.customerName} · {order.customerPhone}
          </p>
        </div>
        <span
          class="rounded-full px-2 py-0.5 text-[10px] font-medium uppercase tracking-wide {statusColor(order.status)}"
        >
          {order.status}
        </span>
      </div>

      <div class="flex flex-col gap-1">
        {#each order.items as item}
          <p class="text-xs text-surface-tint">
            {item.quantity}x {item.name}{item.flavour
              ? ` (${item.flavour})`
              : ""} — ₦{item.cost.toLocaleString()}
          </p>
        {/each}
      </div>

      <div
        class="mt-3 flex items-center justify-between border-t border-surface-container pt-3"
      >
        <div class="flex items-center gap-3">
          <span class="text-sm font-bold text-amber-500"
            >₦{order.total.toLocaleString()}</span
          >
          <a
            href="/manage/orders/{order._id}/receipt"
            class="text-xs font-semibold text-primary underline"
          >
            Receipt
          </a>
        </div>
        <form method="POST" action="?/updateStatus" use:enhance>
          <input type="hidden" name="_id" value={order._id} />
          <select
            name="status"
            value={order.status}
            aria-label="Order status"
            onchange={(e) => e.currentTarget.form?.requestSubmit()}
            class="rounded-lg border border-surface-container bg-surface px-2 py-1 text-xs text-primary focus:outline-none"
          >
            {#each data.statuses as status}
              <option value={status}>{status}</option>
            {/each}
          </select>
        </form>
      </div>
    </div>
  {:else}
    <Block class="py-12 text-center text-sm opacity-70">No orders yet</Block>
  {/each}
</main>

{#if toast}
  <div
    class="fixed bottom-24 left-1/2 z-50 -translate-x-1/2 rounded-full bg-stone-900 px-4 py-2 text-sm text-white shadow-lg"
  >
    {form?.error ?? "Updated"}
  </div>
{/if}
