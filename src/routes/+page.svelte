<script>
	import { Github, Linkedin, Mail, FileText } from '@lucide/svelte';
</script>

<div class="min-h-screen flex flex-col items-center justify-center py-12 text-center">
	<h1 class="text-6xl font-bold mb-4 text-white">Ansh Verma</h1>
	<h2 class="text-3xl text-blue-400 font-light mb-8">Machine Learning Engineer</h2>

	<p class="text-gray-400 text-lg leading-relaxed mb-12 max-w-lg">
		Passionate about building intelligent systems that solve real-world problems. Experienced in deep
		learning, computer vision, and scalable ML infrastructure. Constantly exploring new frontiers in
		artificial intelligence and machine learning.
	</p>

	<div class="flex justify-center gap-8">
		<a
			href="https://github.com"
			target="_blank"
			rel="noopener noreferrer"
			title="GitHub"
			class="text-gray-400 hover:text-blue-400 transition-colors"
		>
			<Github size={32} />
		</a>
		<a
			href="https://linkedin.com"
			target="_blank"
			rel="noopener noreferrer"
			title="LinkedIn"
			class="text-gray-400 hover:text-blue-400 transition-colors"
		>
			<Linkedin size={32} />
		</a>
		<a
			href="https://medium.com"
			target="_blank"
			rel="noopener noreferrer"
			title="Medium"
			class="text-gray-400 hover:text-blue-400 transition-colors"
		>
			<FileText size={32} />
		</a>
		<a
			href="mailto:sanyam@example.com"
			title="Email"
			class="text-gray-400 hover:text-blue-400 transition-colors"
		>
			<Mail size={32} />
		</a>
	</div>
</div>
