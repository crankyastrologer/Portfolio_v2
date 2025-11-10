<script>
	import ProjectCard from '$lib/components/ProjectCard.svelte';

	const projects = [
		{
			title: 'Deep Vision Analytics',
			description:
				'A computer vision framework for real-time object detection and classification. Built with PyTorch and optimized for edge deployment.',
			tags: ['Python', 'PyTorch', 'OpenCV', 'FastAPI'],
			githubUrl: 'https://github.com',
			demoUrl: 'https://example.com'
		},
		{
			title: 'ML Pipeline Orchestrator',
			description:
				'Distributed training framework for managing complex ML workflows. Supports multi-GPU training and automatic hyperparameter tuning.',
			tags: ['Python', 'Kubernetes', 'Ray', 'TensorFlow'],
			githubUrl: 'https://github.com',
			demoUrl: 'https://example.com'
		},
		{
			title: 'Time Series Forecasting API',
			description:
				'Production-ready REST API for time series prediction. Handles 100k+ requests daily with sub-100ms latency.',
			tags: ['FastAPI', 'PostgreSQL', 'Spark', 'Docker'],
			githubUrl: 'https://github.com',
			demoUrl: 'https://example.com'
		},
		{
			title: 'NLP Text Classifier',
			description:
				'Fine-tuned BERT model for multi-class text classification. Achieves state-of-the-art results on custom dataset.',
			tags: ['Transformers', 'BERT', 'Python', 'Hugging Face'],
			githubUrl: 'https://github.com',
			demoUrl: 'https://example.com'
		}
	];
</script>

<div class="py-12">
	<h1 class="text-4xl font-bold mb-12 text-white">Projects</h1>

	<div class="grid grid-cols-1 md:grid-cols-2 gap-6">
		{#each projects as project}
			<ProjectCard
				title={project.title}
				description={project.description}
				tags={project.tags}
				githubUrl={project.githubUrl}
				demoUrl={project.demoUrl}
			/>
		{/each}
	</div>
</div>
