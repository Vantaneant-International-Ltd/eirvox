<script lang="ts">
  // Drag-to-rotate frame scrubber (lockfile §5). Ships static until a
  // turntable frame sequence exists: pass `frames` (ordered image URLs,
  // ~24 for a smooth turn). With <2 frames it renders nothing and the
  // caller falls back to its static hero. Pointer drag / arrow keys
  // scrub the sequence; no autoplay, no loop — interaction only.
  export let frames: string[] = [];
  export let alt = '';

  let idx = 0;
  let dragging = false;
  let startX = 0;
  let startIdx = 0;
  let interacted = false;

  $: count = frames.length;

  function wrap(i: number): number {
    if (count === 0) return 0;
    return ((i % count) + count) % count;
  }
  function onDown(e: PointerEvent) {
    if (count < 2) return;
    dragging = true;
    interacted = true;
    startX = e.clientX;
    startIdx = idx;
    (e.currentTarget as HTMLElement).setPointerCapture?.(e.pointerId);
  }
  function onMove(e: PointerEvent) {
    if (!dragging || count < 2) return;
    const dx = e.clientX - startX;
    const perFrame = 14; // px of drag per frame step
    idx = wrap(startIdx + Math.round(dx / perFrame));
  }
  function onUp(e: PointerEvent) {
    dragging = false;
    (e.currentTarget as HTMLElement).releasePointerCapture?.(e.pointerId);
  }
  function onKey(e: KeyboardEvent) {
    if (count < 2) return;
    if (e.key === 'ArrowRight') { idx = wrap(idx + 1); interacted = true; e.preventDefault(); }
    if (e.key === 'ArrowLeft')  { idx = wrap(idx - 1); interacted = true; e.preventDefault(); }
  }
</script>

{#if count >= 2}
  <div
    class="rot"
    role="img"
    aria-label={alt}
    tabindex="0"
    on:pointerdown={onDown}
    on:pointermove={onMove}
    on:pointerup={onUp}
    on:pointercancel={onUp}
    on:keydown={onKey}
  >
    {#each frames as f, i}
      <img class="rot__frame" class:rot__frame--on={i === idx} src={f} alt="" draggable="false" />
    {/each}
    {#if !interacted}
      <span class="rot__hint">Drag to rotate</span>
    {/if}
  </div>
{/if}

<style>
  .rot {
    position: absolute;
    inset: 0;
    cursor: grab;
    touch-action: pan-y;
    user-select: none;
    -webkit-user-select: none;
    outline: none;
  }
  .rot:active { cursor: grabbing; }
  .rot__frame {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: none;
    pointer-events: none;
  }
  .rot__frame--on { display: block; }
  .rot__hint {
    position: absolute;
    left: 12px;
    bottom: 11px;
    font-family: var(--evx-font-mono);
    font-size: 9.5px;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--evx-ink-soft);
    pointer-events: none;
  }
  .rot:focus-visible { box-shadow: inset 0 0 0 1px var(--evx-fox-orange); }
</style>
