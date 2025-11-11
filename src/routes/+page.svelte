<script lang="ts">
	import { Github, Linkedin, Mail, FileText } from '@lucide/svelte';
	import { fly } from 'svelte/transition';
</script>

<svelte:head>
	<title>Ansh Verma - AI/ML Engineer</title>
	<meta
		name="description"
		content="Passionate AI/ML Engineer with expertise in building high-performance recommendation systems, optimizing LLM data parsing, and pioneering advanced browser automation."
	/>
</svelte:head>

<div
	class="min-h-screen flex flex-col items-center justify-center py-12 text-center"
	in:fly={{ y: 20, duration: 500, delay: 300 }}
>
	<h1
		class="text-6xl font-bold mb-4 text-white"
		in:fly={{ y: -20, duration: 500, delay: 500 }}
	>
		Ansh Verma
	</h1>
	<h2
		class="text-3xl text-blue-400 font-light mb-8"
		in:fly={{ y: -20, duration: 500, delay: 700 }}
	>
		Specialization Artificial Intelligence and Machine learning
	</h2>

	<p
		class="text-gray-400 text-lg leading-relaxed mb-12 max-w-lg"
		in:fly={{ y: -20, duration: 500, delay: 900 }}
	>
		Passionate AI/ML Engineer with expertise in building high-performance recommendation systems,
		optimizing LLM data parsing, and pioneering advanced browser automation. Experienced in deep
		learning, computer vision, and scalable ML infrastructure.
	</p>

	<div
		class="flex justify-center gap-8"
		in:fly={{ y: -20, duration: 500, delay: 1100 }}
	>
		<a
			href="https://github.com/crankyastrologer"
			target="_blank"
			rel="noopener noreferrer"
			title="GitHub"
			class="text-gray-400 hover:text-blue-400 transition-colors"
		>
			<Github size={32} />
		</a>
		<a
			href="https://linkedin.com/in/ansh-vermaai/"
			target="_blank"
			rel="noopener noreferrer"
			title="LinkedIn"
			class="text-gray-400 hover:text-blue-400 transition-colors"
		>
			<Linkedin size={32} />
		</a>
		<a
			href="https://ansh.site"
			target="_blank"
			rel="noopener noreferrer"
			title="Ansh.site"
			class="text-gray-400 hover:text-blue-400 transition-colors"
		>
			<FileText size={32} />
		</a>
		<a
			href="mailto:ansh0verma@gmail.com"
			title="Email"
			class="text-gray-400 hover:text-blue-400 transition-colors"
		>
			<Mail size={32} />
		</a>
	</div>
</div>

