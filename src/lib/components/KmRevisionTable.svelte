<script lang="ts">
	import type { RevisionEntry } from '#lib/stores/uiState.svelte.ts';

	interface Props {
		revisionHistory: RevisionEntry[];
	}

	let { revisionHistory }: Props = $props();
</script>

<div class="space-y-2 rounded-lg border border-foreground p-3.5">
	<h3 class="px-1 text-xs font-semibold tracking-wide uppercase">Document Revision Timeline</h3>

	<div class="max-h-32 overflow-y-auto pr-1">
		<table class="w-full border-collapse text-left text-xs">
			<thead>
				<tr class="h-8 items-center bg-gbluelight-500 font-semibold text-white">
					<th class="px-2">Date</th>
					<th>Status</th>
					<th>Actions / View</th>
				</tr>
			</thead>
			<tbody class="divide-y divide-border/30">
				{#each revisionHistory as history (`${history.date}-${history.status}`)}
					<tr class="transition-colors hover:bg-muted/20">
						<td class="py-2 pl-1 font-medium text-muted-foreground">
							{history.date}
						</td>
						<td class="py-2 text-foreground">
							{history.status || 'Initial Release'}
						</td>
						<td class="py-2 pr-1 text-right">
							<div class="flex items-center justify-end space-x-2">
								{#if history.is_current_view}
									<span
										class="rounded bg-primary/10 px-1.5 py-0.5 text-[9px] font-medium whitespace-nowrap text-primary"
									>
										Active View
									</span>
								{/if}
							</div>
						</td>
					</tr>
				{/each}
			</tbody>
		</table>
	</div>
</div>
