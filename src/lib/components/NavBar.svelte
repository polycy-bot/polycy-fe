<script lang="ts">
	import SiteTitle from '#lib/components/SiteTitle.svelte';
	import ModeToggle from './ModeToggle.svelte';
	import KnowledgeModal from './KnowledgeModal.svelte';
</script>

<nav class="flex w-full">
	<ul class="flex w-full items-center gap-4 rounded-t-2xl bg-gbluedark-500 p-4">
		<SiteTitle />
		<KnowledgeModal />
		<ModeToggle />
	</ul>
</nav>
