<script lang="ts">
	import ProjectCard from '$lib/components/ProjectCard.svelte';
	import { fly } from 'svelte/transition';

	const projects = [
		{
			title: 'Dineleap',
			description:
				'Developed a QR-based ordering system using the Hono web framework, and deployed dynamic QR code menus for the initial client restaurant. Established robust API contracts using Zod and OpenAPI documentation, while integrating Redis caching for ultra low latency order and menu delivery. Managed all customer data and generated real-time analytics (sales, popular items) using MongoDB and integrated CDN services for dynamic image optimization.',
			tags: ['Hono', 'Zod', 'OpenAPI', 'Redis', 'MongoDB', 'CDN'],
			githubUrl: '',
			demoUrl: ''
		},
		{
			title: 'Document Processing & Retrieval System',
			description:
				'Built a secure, responsive Svelte frontend for the FastAPI backend, utilizing Supabase for user authentication and JWT session management. Engineered a multi-stage ingestion pipeline (PyMuPDF/PyTesseract) with an LLM-powered corrective pass for accurate OCR refinement of research documents. Architected a dual-storage system: indexing contextual chunks in Qdrant (RAG) and persisting original data in MongoDB for full reconstruction and analytics. Developed a Groq (LLaMA 3 8B) RAG engine to deliver precise answers, featuring exact citation lookup (document page/paragraph) and multi-stage Theme Summarization.',
			tags: [
				'Svelte',
				'FastAPI',
				'Supabase',
				'JWT',
				'PyMuPDF',
				'PyTesseract',
				'LLM',
				'Qdrant',
				'MongoDB',
				'Groq',
				'LLaMA 3 8B',
				'RAG'
			],
			githubUrl: '',
			demoUrl: ''
		}
	];
</script>

<svelte:head>
	<title>Projects - Ansh Verma</title>
	<meta name="description" content="A showcase of my projects, including Dineleap and a Document Processing & Retrieval System." />
</svelte:head>

<div class="py-12" in:fly={{ y: 20, duration: 500, delay: 300 }}>
	<h1
		class="text-4xl font-bold mb-12 text-white"
		in:fly={{ y: -20, duration: 500, delay: 500 }}
	>
		Projects
	</h1>

	<div class="grid grid-cols-1 md:grid-cols-2 gap-6">
		{#each projects as project, i}
			<div in:fly={{ y: 20, duration: 500, delay: 700 + i * 100 }}>
				<ProjectCard
					title={project.title}
					description={project.description}
					tags={project.tags}
					githubUrl={project.githubUrl}
					demoUrl={project.demoUrl}
				/>
			</div>
		{/each}
	</div>
</div>
