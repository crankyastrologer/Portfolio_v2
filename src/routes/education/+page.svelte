<script>
	const degrees = [
		{
			degree: 'Master of Science in Computer Science',
			university: 'Stanford University',
			dates: '2018 - 2020'
		},
		{
			degree: 'Bachelor of Technology in Information Technology',
			university: 'Indian Institute of Technology',
			dates: '2014 - 2018'
		}
	];

	const certifications = [
		'Deep Learning Specialization - Andrew Ng',
		'TensorFlow Developer Certificate',
		'AWS Certified Machine Learning - Specialty',
		'Coursera Data Science Professional Certificate'
	];
</script>

<div class="py-12">
	<h1 class="text-4xl font-bold mb-12 text-white">Education & Certifications</h1>

	<div class="space-y-12">
		<section>
			<h2 class="text-2xl font-semibold mb-8 text-white">Education</h2>
			<div class="space-y-6">
				{#each degrees as degree}
					<div class="border-l-2 border-blue-400 pl-6">
						<h3 class="text-lg font-semibold text-white">{degree.degree}</h3>
						<p class="text-gray-400">{degree.university}</p>
						<p class="text-gray-500 text-sm">{degree.dates}</p>
					</div>
				{/each}
			</div>
		</section>

		<section>
			<h2 class="text-2xl font-semibold mb-8 text-white">Certifications</h2>
			<ul class="space-y-3">
				{#each certifications as cert}
					<li class="text-gray-400 flex gap-3">
						<span class="text-blue-400 font-bold">•</span>
						<span>{cert}</span>
					</li>
				{/each}
			</ul>
		</section>
	</div>
</div>
