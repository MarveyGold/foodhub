<script lang="ts">
  import { enhance } from "$app/forms";
  import { goto } from "$app/navigation";
  import {
    BlockTitle,
    Block,
    List,
    ListItem,
    ListInput,
    Button,
  } from "konsta/svelte";
  import type { PageData, ActionData } from "./$types";

  let { data, form }: { data: PageData; form: ActionData } = $props();

  const ROLES = ["admin", "manager", "staff", "customer"];

  let name = $state(data.user.name);
  let role = $state(data.user.role);

  let saving = $state(false);
  let deleting = $state(false);
  let confirmingDelete = $state(false);
</script>

<svelte:head>
  <title>{data.user.name} | Hadeva Bakes</title>
</svelte:head>

<main class="mx-auto w-full max-w-lg pb-24">
  <Block class="!mb-0">
    <a href="/users" class="text-sm font-medium text-primary">&larr; Back to users</a>
  </Block>

  <BlockTitle large>{data.user.name}</BlockTitle>

  {#if form?.error}
    <Block class="!my-2 text-sm text-red-500">{form.error}</Block>
  {/if}
  {#if form?.success}
    <Block class="!my-2 text-sm text-green-500">Saved.</Block>
  {/if}

  <List strongIos insetIos>
    <ListItem title="Phone number" after={data.user.username ?? "—"} />
    <ListItem title="Email" after={data.user.email} />
    <ListItem
      title="Joined"
      after={new Date(data.user.createdAt).toLocaleDateString()}
    />
  </List>

  <!-- Update name -->
  <form
    method="POST"
    action="?/updateUser"
    use:enhance={() => {
      saving = true;
      return async ({ update }) => {
        await update();
        saving = false;
      };
    }}
  >
    <input type="hidden" name="userId" value={data.user.id} />
    <List strongIos insetIos>
      <ListInput label="Name" type="text" name="name" bind:value={name} />
    </List>
    <Block>
      <Button rounded type="submit" disabled={saving}>
        {saving ? "Saving…" : "Save name"}
      </Button>
    </Block>
  </form>

  <!-- Role -->
  <form method="POST" action="?/setRole" use:enhance>
    <input type="hidden" name="userId" value={data.user.id} />
    <List strongIos insetIos>
      <ListInput
        label="Role"
        type="select"
        name="role"
        dropdown
        bind:value={role}
      >
        {#each ROLES as r}
          <option value={r}>{r}</option>
        {/each}
      </ListInput>
    </List>
    <Block>
      <Button rounded type="submit">Update role</Button>
    </Block>
  </form>

  <!-- Delete -->
  <Block>
    {#if !confirmingDelete}
      <Button
        rounded
        outline
        type="button"
        onclick={() => (confirmingDelete = true)}
      >
        Delete user
      </Button>
    {:else}
      <form
        method="POST"
        action="?/deleteUser"
        use:enhance={() => {
          deleting = true;
          return async ({ result }) => {
            if (result.type === "success") {
              await goto("/users");
            } else {
              deleting = false;
            }
          };
        }}
      >
        <input type="hidden" name="userId" value={data.user.id} />
        <p class="mb-3 text-sm opacity-70">
          This permanently deletes {data.user.name}. This can't be undone.
        </p>
        <div class="flex gap-3">
          <button
            type="submit"
            disabled={deleting}
            class="flex-1 rounded-full bg-red-600 py-3 text-sm font-medium text-white disabled:opacity-50"
          >
            {deleting ? "Deleting…" : "Confirm delete"}
          </button>
          <Button
            rounded
            outline
            type="button"
            class="flex-1"
            onclick={() => (confirmingDelete = false)}
          >
            Cancel
          </Button>
        </div>
      </form>
    {/if}
  </Block>
</main>
