<script lang="ts">
	import { ChevronRight } from '@lucide/svelte';

	interface Props {
		title?: string;
		date?: string;
		url?: string;
	}

	let { title = '', date = '', url = '' }: Props = $props();
</script>

<a href={url} target="_blank" rel="noopener noreferrer" class="group">
	<div
		class="flex items-center justify-between py-4 border-b border-gray-800 hover:border-blue-400 transition-colors"
	>
		<div>
			<h3 class="text-white font-medium group-hover:text-blue-400 transition-colors">{title}</h3>
			<p class="text-gray-500 text-sm">{date}</p>
		</div>
		<ChevronRight
			size={20}
			class="text-gray-600 group-hover:text-blue-400 transition-colors"
		/>
	</div>
</a>

