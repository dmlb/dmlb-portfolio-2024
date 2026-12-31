<script lang="ts">
	import { onNavigate } from '$app/navigation';

	/**
	 * view transitions API hook for route animations
	 */
	onNavigate((navigation) => {
		if (navigation.shallow && navigation.type === 'goto') return;

		if (!document.startViewTransition) return;

		return new Promise((resolve) => {
			document.startViewTransition(async () => {
				resolve();
				await navigation.complete;
			});
		});
	});
</script>
