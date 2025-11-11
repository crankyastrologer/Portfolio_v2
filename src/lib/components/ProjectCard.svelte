<script lang="ts">
	import { Github, ExternalLink } from '@lucide/svelte';

	interface Props {
		title?: string;
		description?: string;
		tags?: any;
		githubUrl?: string;
		demoUrl?: string;
	}

	let {
		title = '',
		description = '',
		tags = [],
		githubUrl = '',
		demoUrl = ''
	}: Props = $props();
</script>

<div class="border border-gray-800 rounded-lg p-6 hover:border-blue-400 transition-colors">
	<h3 class="text-lg font-semibold text-white mb-2">{title}</h3>
	<p class="text-gray-400 text-sm mb-4 leading-relaxed">{description}</p>

	<div class="flex flex-wrap gap-2 mb-4">
		{#each tags as tag}
			<span class="px-2 py-1 bg-gray-900 text-gray-300 text-xs rounded">{tag}</span>
		{/each}
	</div>

	<div class="flex gap-4">
		{#if githubUrl}
			<a
				href={githubUrl}
				target="_blank"
				rel="noopener noreferrer"
				class="text-gray-400 hover:text-blue-400 transition-colors"
			>
				<Github size={20} />
			</a>
		{/if}
		{#if demoUrl}
			<a
				href={demoUrl}
				target="_blank"
				rel="noopener noreferrer"
				class="text-gray-400 hover:text-blue-400 transition-colors"
			>
				<ExternalLink size={20} />
			</a>
		{/if}
	</div>
</div>
