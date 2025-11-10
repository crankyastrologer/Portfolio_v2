<script>
	import BlogListItem from '$lib/components/BlogListItem.svelte';

	const blogs = [
		{
			title: 'Optimizing Deep Learning Models for Production',
			date: 'Nov 2024',
			url: 'https://medium.com'
		},
		{
			title: 'A Deep Dive into Distributed Training',
			date: 'Oct 2024',
			url: 'https://medium.com'
		},
		{
			title: 'Computer Vision Best Practices 2024',
			date: 'Sep 2024',
			url: 'https://medium.com'
		},
		{
			title: 'Building Scalable ML Pipelines',
			date: 'Aug 2024',
			url: 'https://medium.com'
		},
		{
			title: 'From Notebook to Production: ML Deployment Guide',
			date: 'Jul 2024',
			url: 'https://medium.com'
		}
	];
</script>

<div class="py-12">
	<h1 class="text-4xl font-bold mb-12 text-white">Writing & Blogs</h1>

	<div class="max-w-2xl">
		{#each blogs as blog}
			<BlogListItem title={blog.title} date={blog.date} url={blog.url} />
		{/each}
	</div>
</div>
