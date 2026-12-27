<script lang="ts">
	interface Props {
		title: string;
		id: string;
	}
	let { title, id }: Props = $props();
</script>

<div>
	<h2 class="text-xl font-bold tracking-tight text-foreground">
		{title}
	</h2>
	<p class="mt-0.5 text-xs text-muted-foreground">
		ID Ref: <span class="rounded bg-muted px-1 py-0.5 font-mono text-[11px]">{id}</span>
	</p>
</div>
