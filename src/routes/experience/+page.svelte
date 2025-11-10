<script>
	import ExperienceCard from '$lib/components/ExperienceCard.svelte';

	const experiences = [
		{
			title: 'Senior Machine Learning Engineer',
			company: 'Tech Corp',
			dates: 'Jan 2023 - Present',
			responsibilities: [
				'Led development of ML pipeline processing 10M+ daily records',
				'Reduced model inference latency by 40% through optimization',
				'Mentored team of 3 junior ML engineers'
			]
		},
		{
			title: 'Machine Learning Engineer',
			company: 'AI Startup',
			dates: 'Jun 2021 - Dec 2022',
			responsibilities: [
				'Developed computer vision models achieving 95% accuracy',
				'Implemented distributed training pipeline using PyTorch',
				'Collaborated with product team to ship features to 50k+ users'
			]
		},
		{
			title: 'Data Scientist',
			company: 'Analytics Inc',
			dates: 'Aug 2020 - May 2021',
			responsibilities: [
				'Built predictive models for customer churn with 88% precision',
				'Created automated reporting dashboards',
				'Conducted A/B testing for 20+ experiments'
			]
		}
	];
</script>

<div class="py-12">
	<h1 class="text-4xl font-bold mb-12 text-white">Work Experience</h1>

	<div class="space-y-0">
		{#each experiences as exp}
			<ExperienceCard
				title={exp.title}
				company={exp.company}
				dates={exp.dates}
				responsibilities={exp.responsibilities}
			/>
		{/each}
	</div>
</div>
