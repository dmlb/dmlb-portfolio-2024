<script lang="ts">
	import type { Snippet } from 'svelte';
	/**
	 * accordion component
	 * animate open close of details summary element
	 */
	import { fade } from 'svelte/transition';

	let { children, title, isOpen = false }: { children: Snippet; title: string; isOpen?: boolean } = $props();
</script>

<details data-testid="scmp-accordion" bind:open={isOpen}>
	<summary>{title}</summary>

	{#if isOpen}
		<div transition:fade class="details__content">
			{@render children()}
		</div>
	{/if}
</details>

<style>
	details {
		border: 1px solid var(--clr-primary);
		padding: var(--spacer);
		border-radius: var(--radi);
		margin-bottom: var(--spacer);
	}

	summary {
		font-size: var(--size-h3);
		padding: var(--spacer-s);
		border-bottom: 2px solid transparent;
		cursor: pointer;
	}

	details[open] summary {
		border-color: var(--clr-secondary);
	}

	.details__content {
		padding: var(--spacer-m) var(--spacer-m) var(--spacer-m);
	}
</style>
