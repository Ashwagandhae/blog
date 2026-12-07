<script lang="ts">
  import InlineIcon from "./InlineIcon.svelte";
  import { type Snippet } from "svelte";

  let {
    children,
    left,
    right,
  }: { children: Snippet; left?: string; right?: string } = $props();
</script>

<div class="webring">
  {#if left != null}
    <a class="webring-link" href={left} aria-label="Left link">
      <InlineIcon name="triangleLeft" />
    </a>
  {/if}
  <div>{@render children()}</div>
  {#if right != null}
    <a class="webring-link" href={right} aria-label="Right link">
      <InlineIcon name="triangleRight" />
    </a>
  {/if}
</div>

<style>
  a.webring-link {
    color: var(--text-weak);
    display: grid;
    width: 3ch;
    text-decoration: none;
    place-content: center;

    gap: var(--pad-small);
    max-width: 100%;
    box-sizing: border-box;
  }

  a.webring-link:hover {
    color: var(--text);
  }
  a.webring-link:active {
    color: var(--text-strong);
  }
  .webring {
    display: flex;
    align-items: center;
    flex-direction: row;
  }
</style>
