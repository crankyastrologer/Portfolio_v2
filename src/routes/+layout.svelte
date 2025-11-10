<script lang="ts">
	import Navigation from '$lib/components/Navigation.svelte';
	import '../app.css';
	interface Props {
		children?: import('svelte').Snippet;
	}

	let { children }: Props = $props();
</script>

<svelte:head>
	<title>Ansh Verma - Machine Learning Engineer</title>
	<meta name="description" content="Portfolio of Ansh Verma, Machine Learning Engineer" />
</svelte:head>

<div class="min-h-screen bg-black text-white">
	<Navigation />
	<main class="mx-auto max-w-3xl px-4 py-8">
		{@render children?.()}
	</main>
</div>

<style>
	:global(body) {
		margin: 0;
		padding: 0;
		font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial,
			sans-serif;
		background-color: #000000;
		color: #ffffff;
	}

	:global(html) {
		scroll-behavior: smooth;
	}

	:global(*) {
		box-sizing: border-box;
	}
</style>
