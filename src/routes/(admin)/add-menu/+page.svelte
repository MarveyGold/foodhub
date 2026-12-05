<script lang="ts">
  import { enhance } from "$app/forms";
  import type { SubmitFunction } from "@sveltejs/kit";
  import {
    Block,
    BlockTitle,
    List,
    ListInput,
    ListItem,
    Toggle,
    Button,
  } from "konsta/svelte";

  let name = $state("");
  let category = $state("");
  let price = $state("");
  let size = $state("");
  let layers = $state("");
  let description = $state("");
  let available = $state(true);
  let hasPreview = $state(false);
  let cropping = $state(false);

  let fileInput = $state<HTMLInputElement | null>(null);
  let croppedBlob = $state<Blob | null>(null);
  let croppedPreview = $state("");
  let canvas = $state<HTMLCanvasElement | null>(null);

  // Pan/zoom state
  let img: HTMLImageElement;
  let scale = $state(1);
  let offsetX = $state(0);
  let offsetY = $state(0);
  let dragging = false;
  let lastX = 0;
  let lastY = 0;
  let lastDist = 0;

  const SIZE = 400;

  function handleImage(
    event: Event & { currentTarget: EventTarget & HTMLInputElement },
  ) {
    const file = event.currentTarget.files?.[0];
    if (!file) return;
    const url = URL.createObjectURL(file);
    img = new Image();
    img.onload = () => {
      scale = Math.max(SIZE / img.width, SIZE / img.height);
      offsetX = (SIZE - img.width * scale) / 2;
      offsetY = (SIZE - img.height * scale) / 2;
      cropping = true;
      requestAnimationFrame(drawCanvas);
    };
    img.src = url;
  }

  function drawCanvas() {
    if (!canvas) return;
    const ctx = canvas.getContext("2d");
    if (!ctx) return;
    ctx.clearRect(0, 0, SIZE, SIZE);
    ctx.drawImage(img, offsetX, offsetY, img.width * scale, img.height * scale);
    if (cropping) requestAnimationFrame(drawCanvas);
  }

  function onTouchStart(e: TouchEvent) {
    if (e.touches.length === 1) {
      dragging = true;
      lastX = e.touches[0].clientX;
      lastY = e.touches[0].clientY;
    } else if (e.touches.length === 2) {
      lastDist = Math.hypot(
        e.touches[0].clientX - e.touches[1].clientX,
        e.touches[0].clientY - e.touches[1].clientY,
      );
    }
  }

  function onTouchMove(e: TouchEvent) {
    if (e.touches.length === 1 && dragging) {
      offsetX += e.touches[0].clientX - lastX;
      offsetY += e.touches[0].clientY - lastY;
      lastX = e.touches[0].clientX;
      lastY = e.touches[0].clientY;
    } else if (e.touches.length === 2) {
      const dist = Math.hypot(
        e.touches[0].clientX - e.touches[1].clientX,
        e.touches[0].clientY - e.touches[1].clientY,
      );
      scale *= dist / lastDist;
      lastDist = dist;
    }
  }

  function onTouchEnd() {
    dragging = false;
  }

  function onMouseDown(e: MouseEvent) {
    dragging = true;
    lastX = e.clientX;
    lastY = e.clientY;
  }

  function onMouseMove(e: MouseEvent) {
    if (!dragging) return;
    offsetX += e.clientX - lastX;
    offsetY += e.clientY - lastY;
    lastX = e.clientX;
    lastY = e.clientY;
  }

  function onMouseUp() {
    dragging = false;
  }

  function onWheel(e: WheelEvent) {
    e.preventDefault();
    scale *= e.deltaY < 0 ? 1.1 : 0.9;
  }

  function confirmCrop() {
    if (!canvas) return;
    canvas.toBlob((blob) => {
      if (!blob) return;
      croppedBlob = blob;
      croppedPreview = URL.createObjectURL(blob);
      hasPreview = true;
      cropping = false;
    }, "image/png");
  }

  function cancelCrop() {
    cropping = false;
    hasPreview = false;
    croppedPreview = "";
    croppedBlob = null;
    if (fileInput) fileInput.value = "";
  }

  const handleEnhance: SubmitFunction = ({ formData }) => {
    if (croppedBlob) {
      formData.delete("image");
      formData.append("image", croppedBlob, `${name || "image"}.png`);
    }
  };

  function handleCancel() {
    history.back();
  }
</script>

{#if cropping}
  <div
    class="fixed inset-0 z-[100] bg-black flex flex-col"
    style="height: 100dvh;"
  >
    <div class="flex-1 flex items-center justify-center min-h-0">
      <canvas
        bind:this={canvas}
        width={SIZE}
        height={SIZE}
        style="touch-action: none; max-width: 100vw; max-height: 100%;"
        ontouchstart={onTouchStart}
        ontouchmove={onTouchMove}
        ontouchend={onTouchEnd}
        onmousedown={onMouseDown}
        onmousemove={onMouseMove}
        onmouseup={onMouseUp}
        onwheel={onWheel}
      ></canvas>
    </div>
    <p class="text-center text-stone-400 text-sm pb-2">
      Pinch to zoom · Drag to pan
    </p>
    <div class="flex gap-3 p-4 pb-8 bg-stone-950 shrink-0">
      <Button large rounded onclick={confirmCrop}>Use Photo</Button>
      <Button large rounded outline onclick={cancelCrop}>Cancel</Button>
    </div>
  </div>
{/if}

<svelte:head>
  <title>Add Menu Item | Hadeva Bakes</title>
</svelte:head>

<main class="mx-auto w-full max-w-lg pb-24">
  <h2 class="px-4 pt-4 text-2xl font-bold">Add New Menu Item</h2>

  <form method="POST" enctype="multipart/form-data" use:enhance={handleEnhance}>
    <input
      bind:this={fileInput}
      type="file"
      name="image"
      accept="image/*"
      hidden
      onchange={handleImage}
    />
    {#if available}
      <input type="hidden" name="stock" value="on" />
    {/if}

    <BlockTitle>Photo</BlockTitle>
    <Block strong inset>
      <button
        type="button"
        aria-label="Upload dish photo"
        onclick={() => fileInput?.click()}
        class="relative w-full aspect-video rounded-xl overflow-hidden flex items-center justify-center border-2 border-dashed border-primary/40 bg-primary/5 active:bg-primary/10 transition-colors {hasPreview
          ? 'border-solid border-primary'
          : ''}"
      >
        {#if hasPreview}
          <img
            src={croppedPreview}
            alt="Dish preview"
            class="absolute inset-0 w-full h-full object-cover"
          />
          <span
            class="absolute bottom-2 right-2 bg-black/60 text-white text-xs px-3 py-1 rounded-full"
          >
            Change
          </span>
        {:else}
          <span class="flex flex-col items-center gap-2 text-primary">
            <svg
              xmlns="http://www.w3.org/2000/svg"
              width="28"
              height="28"
              fill="currentColor"
              viewBox="0 0 24 24"
            >
              <path d="M19 11h-6V5h-2v6H5v2h6v6h2v-6h6z" />
            </svg>
            <span class="text-sm font-semibold">Tap to upload dish photo</span>
            <span class="text-xs opacity-60">High-res JPG or PNG preferred</span
            >
          </span>
        {/if}
      </button>
    </Block>

    <List strongIos insetIos>
      <ListInput
        label="Name"
        type="text"
        name="name"
        placeholder="e.g. Chocolate Fudge Cake"
        bind:value={name}
      />
      <ListInput
        label="Category"
        type="select"
        name="category"
        dropdown
        bind:value={category}
      >
        <option value="" disabled>Select</option>
        <option value="cake">Cakes</option>
        <option value="snacks">Snacks</option>
        <option value="drinks">Drinks</option>
      </ListInput>
      <ListInput
        label="Price (₦)"
        type="number"
        name="price"
        inputmode="decimal"
        placeholder="0.00"
        bind:value={price}
      />
      <ListInput
        label="Inches"
        type="number"
        name="size"
        inputmode="numeric"
        bind:value={size}
      />
      <ListInput
        label="Layers"
        type="number"
        name="layers"
        inputmode="numeric"
        bind:value={layers}
      />
      <ListInput
        label="Description"
        type="textarea"
        name="description"
        placeholder="Describe the flavors, ingredients, and soul of this dish..."
        inputClass="!h-20 resize-none"
        bind:value={description}
      />
    </List>

    <List strongIos insetIos>
      <ListItem
        title="Item Availability"
        footer="Visible to customers immediately"
      >
        {#snippet after()}
          <Toggle
            checked={available}
            onChange={() => (available = !available)}
          />
        {/snippet}
      </ListItem>
    </List>

    <Block class="space-y-3 pb-10">
      <Button large rounded type="submit">Save to Menu</Button>
      <Button large rounded outline type="button" onclick={handleCancel}
        >Cancel</Button
      >
    </Block>
  </form>
</main>
