<script lang="ts">
	interface Project {
		title: string;
		description: string;
		technologies: string[];
		github?: string;
		demo?: string;
	}

	const projects: Project[] = [
		{
			title: 'E-Commerce Platform',
			description: 'A full-featured e-commerce platform with shopping cart, payment integration, and admin dashboard.',
			technologies: ['SvelteKit', 'Node.js', 'PostgreSQL', 'Stripe'],
			github: 'https://github.com/yourusername/project1',
			demo: 'https://demo.example.com'
		},
		{
			title: 'Task Management App',
			description: 'Real-time collaborative task management application with drag-and-drop functionality.',
			technologies: ['React', 'Firebase', 'TailwindCSS'],
			github: 'https://github.com/yourusername/project2',
			demo: 'https://demo.example.com'
		},
		{
			title: 'Weather Dashboard',
			description: 'Beautiful weather dashboard with forecasts, maps, and historical data visualization.',
			technologies: ['Vue.js', 'Chart.js', 'OpenWeather API'],
			github: 'https://github.com/yourusername/project3',
			demo: 'https://demo.example.com'
		},
		{
			title: 'Blog Platform',
			description: 'Modern blogging platform with markdown support, comments, and SEO optimization.',
			technologies: ['Next.js', 'MongoDB', 'MDX'],
			github: 'https://github.com/yourusername/project4'
		},
		{
			title: 'Portfolio CMS',
			description: 'Headless CMS designed specifically for developer portfolios and personal websites.',
			technologies: ['SvelteKit', 'Prisma', 'MySQL'],
			github: 'https://github.com/yourusername/project5'
		},
		{
			title: 'Chat Application',
			description: 'Real-time chat application with rooms, direct messaging, and file sharing.',
			technologies: ['Socket.io', 'Express', 'Redis'],
			github: 'https://github.com/yourusername/project6'
		}
	];
</script>

<div class="projects-page">
	<div class="container">
		<div class="projects-header">
			<h1>My Projects</h1>
			<p class="subtitle">A collection of projects I've worked on</p>
		</div>

		<div class="projects-grid">
			{#each projects as project}
				<div class="project-card">
					<div class="project-content">
						<h3>{project.title}</h3>
						<p class="description">{project.description}</p>

						<div class="technologies">
							{#each project.technologies as tech}
								<span class="tech-tag">{tech}</span>
							{/each}
						</div>

						<div class="project-links">
							{#if project.github}
								<a href={project.github} target="_blank" rel="noopener noreferrer" class="project-link">
									<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor">
										<path d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22"></path>
									</svg>
									GitHub
								</a>
							{/if}
							{#if project.demo}
								<a href={project.demo} target="_blank" rel="noopener noreferrer" class="project-link">
									<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor">
										<path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"></path>
										<polyline points="15 3 21 3 21 9"></polyline>
										<line x1="10" y1="14" x2="21" y2="3"></line>
									</svg>
									Live Demo
								</a>
							{/if}
						</div>
					</div>
				</div>
			{/each}
		</div>
	</div>
</div>

<style>
	.projects-page {
		padding: 4rem 2rem;
	}

	.container {
		max-width: 1200px;
		margin: 0 auto;
	}

	.projects-header {
		text-align: center;
		margin-bottom: 4rem;
	}

	.projects-header h1 {
		font-size: 3rem;
		margin-bottom: 1rem;
		color: #fff;
	}

	.subtitle {
		font-size: 1.2rem;
		color: #aaa;
	}

	.projects-grid {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
		gap: 2rem;
	}

	.project-card {
		background: #1a1a1a;
		border-radius: 12px;
		border: 1px solid #333;
		overflow: hidden;
		transition: all 0.3s;
		height: 100%;
	}

	.project-card:hover {
		border-color: #4a9eff;
		transform: translateY(-4px);
		box-shadow: 0 8px 24px rgba(74, 158, 255, 0.2);
	}

	.project-content {
		padding: 2rem;
		display: flex;
		flex-direction: column;
		height: 100%;
	}

	.project-card h3 {
		color: #fff;
		font-size: 1.5rem;
		margin-bottom: 1rem;
	}

	.description {
		color: #ccc;
		line-height: 1.6;
		margin-bottom: 1.5rem;
		flex-grow: 1;
	}

	.technologies {
		display: flex;
		flex-wrap: wrap;
		gap: 0.5rem;
		margin-bottom: 1.5rem;
	}

	.tech-tag {
		background: #2a2a2a;
		color: #4a9eff;
		padding: 0.25rem 0.75rem;
		border-radius: 4px;
		font-size: 0.85rem;
		border: 1px solid #333;
	}

	.project-links {
		display: flex;
		gap: 1rem;
		flex-wrap: wrap;
	}

	.project-link {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		color: #4a9eff;
		text-decoration: none;
		padding: 0.5rem 1rem;
		border: 1px solid #4a9eff;
		border-radius: 6px;
		transition: all 0.3s;
		font-size: 0.9rem;
	}

	.project-link:hover {
		background: #4a9eff;
		color: #fff;
	}

	.project-link svg {
		stroke-width: 2;
	}

	@media (max-width: 768px) {
		.projects-header h1 {
			font-size: 2rem;
		}

		.projects-grid {
			grid-template-columns: 1fr;
		}
	}
</style>
