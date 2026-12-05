<script lang="ts">
  import { enhance } from "$app/forms";
  import {
    BlockTitle,
    Block,
    List,
    ListInput,
    ListItem,
    Button,
  } from "konsta/svelte";
  import type { PageData, ActionData } from "./$types";

  let { data, form }: { data: PageData; form: ActionData } = $props();

  // prefer the action result (after a search submit) over the load data
  let users = $derived(form?.users ?? data.users);
  let total = $derived(form?.total ?? data.total);
  let searchValue = $state(data.search ?? "");

  let searching = $state(false);
</script>

<svelte:head>
  <title>Users | Hadeva Bakes</title>
</svelte:head>

<main class="mx-auto w-full max-w-2xl pb-24">
  <BlockTitle large>Users</BlockTitle>

  <form
    method="POST"
    action="?/searchUser"
    use:enhance={() => {
      searching = true;
      return async ({ update }) => {
        await update();
        searching = false;
      };
    }}
  >
    <List strongIos insetIos>
      <ListInput
        label="Search"
        type="text"
        name="q"
        placeholder="Search by username"
        bind:value={searchValue}
      />
    </List>
    <Block>
      <Button rounded type="submit" disabled={searching}>
        {searching ? "Searching…" : "Search"}
      </Button>
    </Block>
  </form>

  <Block class="!my-2 text-sm opacity-70">
    {total} user{total === 1 ? "" : "s"}
  </Block>

  {#if users.length === 0}
    <Block class="py-8 text-center text-sm opacity-70">No users found</Block>
  {:else}
    <List strongIos insetIos>
      {#each users as user (user.id)}
        <ListItem
          link
          href="/users/{user.username}"
          title={user.name}
          subtitle={user.username ?? "—"}
          text="Joined {new Date(user.createdAt).toLocaleDateString()}"
        >
          {#snippet after()}
            <span
              class="rounded-full bg-stone-500/10 px-2 py-0.5 text-xs text-stone-400"
              >{user.role}</span
            >
          {/snippet}
        </ListItem>
      {/each}
    </List>
  {/if}
</main>
