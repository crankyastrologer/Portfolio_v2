<script>
	import { page } from '$app/stores';
</script>

<nav class="sticky top-0 border-b border-gray-900 bg-black z-50">
	<div class="mx-auto max-w-3xl px-4 py-4 flex items-center justify-between">
		<a href="/" class="font-bold text-white hover:text-blue-400 transition-colors">
			Ansh Verma
		</a>

		<div class="flex gap-6 text-sm">
			<a
				href="/"
				class={$page.url.pathname === '/' ? 'text-white font-semibold' : 'text-gray-400 hover:text-white'}
			>
				Home
			</a>
			<a
				href="/experience"
				class={$page.url.pathname === '/experience'
					? 'text-white font-semibold'
					: 'text-gray-400 hover:text-white'}
			>
				Experience
			</a>
			<a
				href="/projects"
				class={$page.url.pathname === '/projects'
					? 'text-white font-semibold'
					: 'text-gray-400 hover:text-white'}
			>
				Projects
			</a>
			<a
				href="/blogs"
				class={$page.url.pathname === '/blogs'
					? 'text-white font-semibold'
					: 'text-gray-400 hover:text-white'}
			>
				Blogs
			</a>
			<a
				href="/education"
				class={$page.url.pathname === '/education'
					? 'text-white font-semibold'
					: 'text-gray-400 hover:text-white'}
			>
				Education
			</a>
		</div>
	</div>
</nav>

<style>
	nav {
		backdrop-filter: blur(10px);
	}
</style>
