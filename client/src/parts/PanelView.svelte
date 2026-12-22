<script lang="ts">
  import type { Panel } from "../lib/protocol";
  import Node from "./Node.svelte";

  let { panel, press, wide = false }: { panel: Panel; press: (button: string) => void; wide?: boolean } = $props();

  // A panel down the side folds up under its title, and stays so the next time,
  // in any game with a panel of that name ("How to play").
  const folds = $derived(!wide && !!panel.title && (panel.place === "left" || panel.place === "right"));
  const kept = $derived(`opentabletop.folded.${panel.title}`);
  let folded = $derived(folds && localStorage.getItem(kept) === "yes");
  function fold() {
    folded = !folded;
    if (folded) localStorage.setItem(kept, "yes");
    else localStorage.removeItem(kept);
  }
</script>

<section class={wide ? "paper wide" : "chit"} class:folded>
  {#if folds}
    <h3>
      <button class="fold" onclick={fold} aria-expanded={!folded}>{panel.title}<span class="caret" class:shut={folded}>▾</span></button>
    </h3>
  {:else if panel.title}<h3>{panel.title}</h3>{/if}
  {#if !folded}
    <div class="body">
      {#each panel.body as node, i (i)}
        <Node {node} {press} />
      {/each}
    </div>
  {/if}
</section>

<style>
  section {
    padding: 0.85rem 0.95rem;
  }
  .wide {
    min-width: min(22rem, calc(100vw - 2rem));
    padding: 1.4rem 1.5rem;
    animation: pop 0.25s both;
  }
  h3 {
    margin: 0 0 0.5rem;
    font-size: 1.05rem;
  }
  .folded h3 {
    margin: 0;
  }
  .fold {
    display: flex;
    justify-content: space-between;
    align-items: center;
    width: 100%;
    padding: 0;
    border: 0;
    background: none;
    color: inherit;
    font: inherit;
    text-align: left;
    cursor: pointer;
  }
  .caret {
    color: var(--muted);
    transition: transform 0.15s;
  }
  .caret.shut {
    transform: rotate(-90deg);
  }
  .wide h3 {
    font-size: 1.4rem;
    margin-bottom: 0.8rem;
  }
  .body {
    display: grid;
    gap: 0.45rem;
  }
</style>
