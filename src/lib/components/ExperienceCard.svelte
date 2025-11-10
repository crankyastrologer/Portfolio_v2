<script lang="ts">
	interface Props {
		title?: string;
		company?: string;
		dates?: string;
		responsibilities?: any;
	}

	let {
		title = '',
		company = '',
		dates = '',
		responsibilities = []
	}: Props = $props();
</script>

<div class="border-l-2 border-blue-400 pl-6 py-6">
	<h3 class="text-lg font-semibold text-white">{title}</h3>
	<p class="text-gray-400 text-sm">{company}</p>
	<p class="text-gray-500 text-xs mb-3">{dates}</p>
	<ul class="space-y-1">
		{#each responsibilities as responsibility}
			<li class="text-gray-400 text-sm flex gap-2">
				<span class="text-blue-400 mt-0.5">•</span>
				<span>{responsibility}</span>
			</li>
		{/each}
	</ul>
</div>
