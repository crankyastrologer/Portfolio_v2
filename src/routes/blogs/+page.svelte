<script lang="ts">
	import BlogListItem from '$lib/components/BlogListItem.svelte';
	import { fly } from 'svelte/transition';

	const blogs = [];
</script>

<svelte:head>
	<title>Blogs - Ansh Verma</title>
	<meta name="description" content="A collection of my thoughts and writings on AI, ML, and web development." />
</svelte:head>

<div class="py-12" in:fly={{ y: 20, duration: 500, delay: 300 }}>
	<h1
		class="text-4xl font-bold mb-12 text-white"
		in:fly={{ y: -20, duration: 500, delay: 500 }}
	>
		Writing & Blogs
	</h1>

	<div class="max-w-2xl">
		{#if blogs.length === 0}
			<p class="text-gray-400">No blogs yet. Stay tuned!</p>
		{:else}
			{#each blogs as blog, i}
				<div in:fly={{ y: 20, duration: 500, delay: 700 + i * 100 }}>
					<BlogListItem title={blog.title} date={blog.date} url={blog.url} />
				</div>
			{/each}
		{/if}
	</div>
</div>

