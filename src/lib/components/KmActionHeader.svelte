<script lang="ts">
	import { uiState } from '#lib/stores/uiState.svelte.ts';
	import { ArrowLeft } from '@lucide/svelte';
</script>

<div class="flex items-center justify-between border-b border-border bg-muted/30 px-4 py-5">
	<button
		onclick={uiState.backToList}
		class="inline-flex items-center space-x-1.5 text-xs font-medium text-muted-foreground transition-colors hover:text-foreground"
	>
		<ArrowLeft class="h-3.5 w-3.5" />
		<span>Back to search</span>
	</button>
</div>
