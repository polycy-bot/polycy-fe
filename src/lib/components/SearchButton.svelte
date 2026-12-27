<script lang="ts">
	import { Search } from '@lucide/svelte';
	import { uiState } from '#lib/stores/uiState.svelte.ts';
</script>

<button
	onclick={() => {
		uiState.open = true;
		uiState.activeView = 'list';
	}}
	class="ml-auto inline-flex items-center justify-center rounded-lg border border-border bg-muted p-2 text-sm text-muted-foreground shadow-sm transition-all hover:bg-accent hover:text-accent-foreground md:px-3 md:py-1.5"
	aria-label="Search"
>
	<Search class="h-4 w-4" />

	<span class="ml-2 hidden md:inline">Search...</span>

	<kbd
		class="pointer-events-none ml-2 hidden h-5 items-center gap-1 rounded border bg-background px-1.5 font-medium opacity-100 shadow-sm select-none lg:inline-flex"
	>
		<span class="text-xs">⌘</span>K
	</kbd>
</button>
