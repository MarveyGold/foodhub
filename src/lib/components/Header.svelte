<script lang="ts">
  import { Menu } from "@boxicons/svelte";
  import { Popover, List, Link, ListItem, Navbar } from "konsta/svelte";
  import { page } from "$app/state";

  let { mode } = $props();
  let data = $derived(page.data);
  let active = $derived(page.url.pathname.slice(1));

  let popoverOpened = $state(false);
  let popoverTarget = $state<string | HTMLElement | null>(null);

  const openPopover = (target: string | HTMLElement) => {
    popoverTarget = target;
    popoverOpened = true;
  };
  const closePopover = () => (popoverOpened = false);
</script>

<Navbar class="backdrop-blur-sm bg-black-0">
  {#snippet left()}
    <a href="/menu" class="flex items-center gap-2">
      <img
        src="/images/logo.png"
        alt="Hadeva Bakes logo"
        class="size-8 object-contain"
      />
      <span class="text-lg font-extrabold tracking-tight text-primary"
        >Hadeva Bakes</span
      >
    </a>
  {/snippet}

  {#snippet right()}
    <span class="icon-btn">
      <Link
        iconOnly
        class="account-link"
        aria-label="Account"
        onClick={() => openPopover(".account-link")}
      >
        <svg
          xmlns="http://www.w3.org/2000/svg"
          width="24"
          height="24"
          fill="#0a0a0a"
          viewBox="0 0 24 24"
        >
          <path
            d="M12 12c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5m0-8c1.65 0 3 1.35 3 3s-1.35 3-3 3-3-1.35-3-3 1.35-3 3-3M4 22h16c.55 0 1-.45 1-1v-1c0-3.86-3.14-7-7-7h-4c-3.86 0-7 3.14-7 7v1c0 .55.45 1 1 1m6-7h4c2.76 0 5 2.24 5 5H5c0-2.76 2.24-5 5-5"
          ></path>
        </svg>
      </Link>
    </span>
  {/snippet}
</Navbar>

<Popover
  class="w-40"
  opened={popoverOpened}
  target={popoverTarget}
  onBackdropClick={closePopover}
>
  <List nested>
    {#if data.user}
      <ListItem title={data.user.name} subtitle={data.user.username} />
    {:else}
      <ListItem link title="Sign In" href="/login" onClick={closePopover} />
    {/if}

    <Link href="/menu" class="md:hidden flex" onClick={closePopover}
      >Customer Mode</Link
    >
  </List>
</Popover>

<style>
  header {
    position: sticky;
    top: 0;
    z-index: 50;
    box-shadow: 0 1px 4px rgba(0, 0, 0, 0.07);
    display: flex;
    justify-content: space-between;
    align-items: center;
    height: 80px;
  }
  .header-right {
    width: 10vw;
  }
  .header-left,
  .header-right {
    display: flex;
    align-items: center;
    gap: var(--spacing-sm);
  }

  .brand {
    font-family: var(--font-brand);
    font-size: 24px;
    font-weight: 700;
    color: var(--color-primary);
  }

  .icon-btn {
    background: none;
    border: none;
    cursor: pointer;
    padding: 8px;
    border-radius: var(--radius-full);
    display: flex;
    transition: background 0.15s;
    color: var(--color-on-surface-variant);
  }

  .icon-btn:hover {
    background: color-mix(
      in srgb,
      var(--color-surface-variant) 40%,
      transparent
    );
  }

  .primary-icon {
    color: var(--color-primary);
  }
</style>
