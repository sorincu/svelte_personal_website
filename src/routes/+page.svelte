<div class="hero">
	<div class="hero-content">
		<h1 class="hero-title">Hi, I'm <span class="highlight">Your Name</span></h1>
		<p class="hero-subtitle">Full Stack Developer | UI/UX Enthusiast | Problem Solver</p>
		<p class="hero-description">
			I build modern web applications with a focus on clean code, great user experiences,
			and scalable solutions.
		</p>
		<div class="hero-cta">
			<a href="/projects" class="btn btn-primary">View My Work</a>
			<a href="/contact" class="btn btn-secondary">Get In Touch</a>
		</div>
	</div>
</div>

<section class="intro">
	<div class="container">
		<h2>What I Do</h2>
		<div class="skills-grid">
			<div class="skill-card">
				<h3>Frontend Development</h3>
				<p>Building responsive and interactive user interfaces with modern frameworks like Svelte, React, and Vue.</p>
			</div>
			<div class="skill-card">
				<h3>Backend Development</h3>
				<p>Creating robust APIs and server-side applications with Node.js, Python, and modern databases.</p>
			</div>
			<div class="skill-card">
				<h3>UI/UX Design</h3>
				<p>Designing intuitive and beautiful user experiences with attention to detail and accessibility.</p>
			</div>
		</div>
	</div>
</section>

<style>
	.hero {
		background: linear-gradient(135deg, #1a1a1a 0%, #2d2d2d 100%);
		padding: 8rem 2rem;
		text-align: center;
		border-bottom: 2px solid #333;
	}

	.hero-content {
		max-width: 800px;
		margin: 0 auto;
	}

	.hero-title {
		font-size: 3.5rem;
		margin-bottom: 1rem;
		font-weight: 700;
		line-height: 1.2;
	}

	.highlight {
		color: #4a9eff;
		background: linear-gradient(135deg, #4a9eff 0%, #2563eb 100%);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
	}

	.hero-subtitle {
		font-size: 1.5rem;
		color: #aaa;
		margin-bottom: 1.5rem;
	}

	.hero-description {
		font-size: 1.1rem;
		color: #ccc;
		margin-bottom: 2rem;
		line-height: 1.8;
	}

	.hero-cta {
		display: flex;
		gap: 1rem;
		justify-content: center;
		flex-wrap: wrap;
	}

	.btn {
		padding: 0.875rem 2rem;
		border-radius: 6px;
		text-decoration: none;
		font-weight: 600;
		transition: all 0.3s;
		font-size: 1rem;
	}

	.btn-primary {
		background: #4a9eff;
		color: #fff;
	}

	.btn-primary:hover {
		background: #2563eb;
		transform: translateY(-2px);
		box-shadow: 0 4px 12px rgba(74, 158, 255, 0.4);
	}

	.btn-secondary {
		background: transparent;
		color: #4a9eff;
		border: 2px solid #4a9eff;
	}

	.btn-secondary:hover {
		background: #4a9eff;
		color: #fff;
		transform: translateY(-2px);
	}

	.intro {
		padding: 4rem 2rem;
	}

	.container {
		max-width: 1200px;
		margin: 0 auto;
	}

	h2 {
		text-align: center;
		font-size: 2.5rem;
		margin-bottom: 3rem;
		color: #fff;
	}

	.skills-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
		gap: 2rem;
	}

	.skill-card {
		background: #1a1a1a;
		padding: 2rem;
		border-radius: 8px;
		border: 1px solid #333;
		transition: all 0.3s;
	}

	.skill-card:hover {
		border-color: #4a9eff;
		transform: translateY(-4px);
		box-shadow: 0 8px 24px rgba(74, 158, 255, 0.2);
	}

	.skill-card h3 {
		color: #4a9eff;
		margin-bottom: 1rem;
		font-size: 1.5rem;
	}

	.skill-card p {
		color: #ccc;
		line-height: 1.6;
	}

	@media (max-width: 768px) {
		.hero {
			padding: 4rem 1.5rem;
		}

		.hero-title {
			font-size: 2.5rem;
		}

		.hero-subtitle {
			font-size: 1.2rem;
		}

		.skills-grid {
			grid-template-columns: 1fr;
		}
	}
</style>
