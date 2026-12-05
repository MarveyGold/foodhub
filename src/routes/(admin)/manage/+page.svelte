<script lang="ts">
  import { List, ListItem, BlockTitle } from "konsta/svelte";

  const links = [
    {
      href: "/add-menu",
      title: "Add Product",
      subtitle: "Add a new item to the menu",
      tint: "bg-[#f54504]/10 text-[#f54504]",
      path: "M19 11h-6V5h-2v6H5v2h6v6h2v-6h6z",
    },
    {
      href: "/delete",
      title: "Manage Menu",
      subtitle: "Delete existing items",
      tint: "bg-red-500/10 text-red-400",
      path: "M9 3v1H4v2h1v13a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V6h1V4h-5V3H9zm0 5h2v9H9V8zm4 0h2v9h-2V8z",
    },
    {
      href: "/manage/orders",
      title: "Orders",
      subtitle: "View incoming orders",
      tint: "bg-amber-500/10 text-amber-400",
      path: "M17.31 14H9.72L5.95 2.68A1 1 0 0 0 5 2H2v2h2.28l3.54 10.63A2 2 0 0 0 9.72 16h7.59a2 2 0 0 0 1.87-1.3l2.76-7.35-1.87-.7zM10 18a2 2 0 1 0 0 4 2 2 0 1 0 0-4m7 0a2 2 0 1 0 0 4 2 2 0 1 0 0-4",
    },
    {
      href: "/menu/api",
      title: "Menu Backup",
      subtitle: "Get a local backup of the menu",
      tint: "bg-amber-500/10 text-amber-400",
      path: "M19 9h-4V3H9v6H5l7 7 7-7zM5 18v2h14v-2H5z",
    },
  ];
</script>

<svelte:head>
  <title>Admin | Hadeva Bakes</title>
</svelte:head>

<main class="mx-auto w-full max-w-lg pb-24">
  <BlockTitle large>Admin Panel</BlockTitle>
  <p class="px-4 pb-2 text-sm opacity-70">Manage Hadeva Bakes</p>

  <List strongIos insetIos>
    {#each links as l (l.href)}
      <ListItem link href={l.href} title={l.title} subtitle={l.subtitle}>
        {#snippet media()}
          <div
            class="flex size-10 items-center justify-center rounded-full {l.tint}"
          >
            <svg
              xmlns="http://www.w3.org/2000/svg"
              width="20"
              height="20"
              fill="currentColor"
              viewBox="0 0 24 24"
            >
              <path d={l.path} />
            </svg>
          </div>
        {/snippet}
      </ListItem>
    {/each}
  </List>
</main>
