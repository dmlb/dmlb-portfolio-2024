<script lang="ts">
	/**
	 * tech stack icon list component
	 */
	import SkillIcon from './skill-icon.svelte';

	let { techStack = [], iconSize = 32}: { techStack: string[]; iconSize?: number } = $props();
</script>

{#if techStack}
	<ul data-testid="scmp-tech-stack" class="tech-stack-list">
		{#each techStack as icon}
			<li><SkillIcon size={iconSize} icon={icon} /></li>
		{/each}
	</ul>
{/if}

<style>
	.tech-stack-list {
		margin: var(--spacer) 0;
		padding: unset;
		list-style: none;
		display: flex;
		flex-wrap: wrap;
		gap: var(--spacer);
	}
</style>
