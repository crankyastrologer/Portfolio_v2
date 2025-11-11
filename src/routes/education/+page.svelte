<script lang="ts">
	import { fly } from 'svelte/transition';

	const degrees = [
		{
			degree: 'B.Tech, Computer Science and Engineering',
			university: 'Northcap University',
			dates: '2021-2025'
		}
	];

	const certifications = [
		'AWS Cloud Practitioner',
		'NPTEL Business Analytics and Data Mining (Silver Medal | Top 5%)',
		'NPTEL Programming in Modern C++ (Silver Medal | Top 2%)'
	];
</script>

<svelte:head>
	<title>Education & Certifications - Ansh Verma</title>
	<meta name="description" content="My educational background and certifications in the field of computer science and machine learning." />
</svelte:head>

<div class="py-12" in:fly={{ y: 20, duration: 500, delay: 300 }}>
	<h1
		class="text-4xl font-bold mb-12 text-white"
		in:fly={{ y: -20, duration: 500, delay: 500 }}
	>
		Education & Certifications
	</h1>

	<div class="space-y-12">
		<section in:fly={{ y: 20, duration: 500, delay: 700 }}>
			<h2 class="text-2xl font-semibold mb-8 text-white">Education</h2>
			<div class="space-y-6">
				{#each degrees as degree, i}
					<div
						class="border-l-2 border-blue-400 pl-6"
						in:fly={{ y: 20, duration: 500, delay: 900 + i * 100 }}
					>
						<h3 class="text-lg font-semibold text-white">{degree.degree}</h3>
						<p class="text-gray-400">{degree.university}</p>
						<p class="text-gray-500 text-sm">{degree.dates}</p>
					</div>
				{/each}
			</div>
		</section>

		<section in:fly={{ y: 20, duration: 500, delay: 1100 }}>
			<h2 class="text-2xl font-semibold mb-8 text-white">Certifications</h2>
			<ul class="space-y-3">
				{#each certifications as cert, i}
					<li
						class="text-gray-400 flex gap-3"
						in:fly={{ y: 20, duration: 500, delay: 1300 + i * 100 }}
					>
						<span class="text-blue-400 font-bold">•</span>
						<span>{cert}</span>
					</li>
				{/each}
			</ul>
		</section>
	</div>
</div>
