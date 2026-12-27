<script lang="ts">
	import * as Card from '#lib/components/ui/card/index.js';
	import Markdown from './Markdown.svelte';
	let {
		message = '',
		timestamp
	}: {
		message: string;
		timestamp: string;
	} = $props();
</script>

<div class="my-2 flex max-w-[95%] items-start space-x-3">
	<div
		class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-muted text-xs font-bold text-muted-foreground shadow-sm"
	>
		AI
	</div>

	<Card.Root
		class="overflow-hidden rounded-2xl rounded-tl-none border border-border bg-card text-card-foreground shadow-sm"
	>
		<Card.Content class="flex flex-col p-2 text-sm leading-relaxed">
			<Markdown content={message} />
			<span class="text-[10px] text-muted-foreground selection:bg-transparent">
				{timestamp}
			</span>
		</Card.Content>
	</Card.Root>
</div>
