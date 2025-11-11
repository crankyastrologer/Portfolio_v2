<script lang="ts">
	import ExperienceCard from '$lib/components/ExperienceCard.svelte';
	import { fly } from 'svelte/transition';

	const experiences = [
		{
			title: 'AI/ML Engineer Intern',
			company: 'Wasserstoff',
			dates: 'June 2025',
			responsibilities: [
				'Engineered a High-Performance Recommendation System for UAE credit card offers by building a custom LLM data parser (using Marker and OpenAI) to process complex credit card statements.',
				'Dramatically Reduced Latency in the recommendation chat, cutting the first token response time from approximately 5 minutes to 20 seconds for resource-intensive queries via optimized streaming structured responses.',
				'Created an Internal UI Fault Detector Tool by leveraging LLMs to simulate and inject random, erroneous code changes into React application components, significantly enhancing front-end testing and component robustness.',
				'Pioneered Advanced Browser Automation on complex government portals by integrating cutting-edge open source Vision and Grounding Models with Playwright, PyTorch, and the OpenAI API, automating previously manual web workflows.'
			]
		},
		{
			title: 'Intern',
			company: 'IIIT Delhi',
			dates: 'June 2023 - Aug 2023',
			responsibilities: [
				'Deployed local servers acting as interface between the supercomputer and frontend to make available trajectory predictor functions',
				'Created new data processing pipelines to speed website load time by up to 500%',
				'Developed the front end of the website to incorporate new features as well as refining the old ones helping push user engagement',
				'Setting a Local MongoDB server to feed data to the supercomputer along with automating the data mining process'
			]
		}
	];
</script>

<svelte:head>
	<title>Work Experience - Ansh Verma</title>
	<meta name="description" content="My work experience as an AI/ML engineer, including internships at Wasserstoff and IIIT Delhi." />
</svelte:head>

<div class="py-12" in:fly={{ y: 20, duration: 500, delay: 300 }}>
	<h1
		class="text-4xl font-bold mb-12 text-white"
		in:fly={{ y: -20, duration: 500, delay: 500 }}
	>
		Work Experience
	</h1>

	<div class="space-y-0">
		{#each experiences as exp, i}
			<div in:fly={{ y: 20, duration: 500, delay: 700 + i * 100 }}>
				<ExperienceCard
					title={exp.title}
					company={exp.company}
					dates={exp.dates}
					responsibilities={exp.responsibilities}
				/>
			</div>
		{/each}
	</div>
</div>
