<script lang="ts">
	import * as Command from '#lib/components/ui/command/index.js';
	import { uiState } from '#lib/stores/uiState.svelte.ts';
	import { CircleQuestionMark, FileText } from '@lucide/svelte';
	let filteredKnowledge = $derived(
		uiState.knowledgeBase.filter((item) => {
			const query = uiState.searchInput.toLowerCase().trim();
			if (!query) return true;
			return (
				item.title.toLowerCase().includes(query) ||
				item.id.toLowerCase().includes(query) ||
				item.content.toLowerCase().includes(query) ||
				item.category.toLowerCase().includes(query)
			);
		})
	);
	function getMatchedSnippet(content: string, query: string): string {
		if (!query) return content.slice(0, 120) + (content.length > 120 ? '...' : '');
		const cleanQuery = query.toLowerCase().trim();
		const cleanContent = content.toLowerCase();
		const matchIndex = cleanContent.indexOf(cleanQuery);
		if (matchIndex === -1) {
			return content.slice(0, 120) + (content.length > 120 ? '...' : '');
		}
		const start = Math.max(0, matchIndex - 40);
		const end = Math.min(content.length, matchIndex + cleanQuery.length + 60);
		let snippet = content.slice(start, end);
		if (start > 0) snippet = '...' + snippet;
		if (end < content.length) snippet = snippet + '...';
		return snippet;
	}
</script>

<Command.List class="space-y-1 overflow-y-auto p-2">
	{#if uiState.isLoading}
		<div class="p-6 text-center text-sm text-muted-foreground">Loading knowledge library...</div>
	{:else}
		{#if filteredKnowledge.length === 0}
			<Command.Empty class="p-6 text-center text-sm text-muted-foreground">
				No knowledge matching your query found.
			</Command.Empty>
		{:else}
			<Command.Group
				heading="Available System Knowledge"
				class="px-2 py-1.5 text-xs text-muted-foreground"
			>
				{#each filteredKnowledge as item (item.id)}
					{const snippet = $derived(getMatchedSnippet(item.content, uiState.searchInput))}
					<Command.Item
						value="{item.id} {item.title} {item.category} {snippet}"
						onSelect={() => uiState.navigateToDetail(item)}
						class="flex cursor-pointer items-start space-x-3 rounded-lg px-3 py-2 text-sm transition-colors aria-selected:bg-accent aria-selected:text-accent-foreground"
					>
						{#if item.category.toLowerCase().includes('rule') || item.id
								.toLowerCase()
								.includes('rule')}
							<CircleQuestionMark class="mt-0.5 h-4 w-4 shrink-0 text-primary" />
						{:else}
							<FileText class="mt-0.5 h-4 w-4 shrink-0 text-muted-foreground" />
						{/if}

						<div class="flex flex-1 flex-col">
							<span class="font-medium text-foreground">{item.title}</span>
							<span
								class="mt-1 line-clamp-2 rounded border border-border/40 bg-muted/30 px-1.5 py-1 font-mono text-xs text-muted-foreground italic"
							>
								{snippet}
							</span>
						</div>
					</Command.Item>
				{/each}
			</Command.Group>
		{/if}
	{/if}
</Command.List>
