<div class="about-page">
	<div class="container">
		<div class="about-header">
			<h1>About Me</h1>
			<p class="subtitle">Learn more about my background and experience</p>
		</div>

		<div class="about-content">
			<div class="about-section">
				<h2>Who I Am</h2>
				<p>
					I'm a passionate developer with a love for creating elegant solutions to complex problems.
					With experience in both frontend and backend development, I enjoy working across the full stack
					to bring ideas to life.
				</p>
				<p>
					When I'm not coding, you can find me exploring new technologies, contributing to open source,
					or sharing knowledge with the developer community.
				</p>
			</div>

			<div class="about-section">
				<h2>Skills & Technologies</h2>
				<div class="skills-list">
					<div class="skill-category">
						<h3>Frontend</h3>
						<ul>
							<li>HTML, CSS, JavaScript/TypeScript</li>
							<li>Svelte, React, Vue.js</li>
							<li>TailwindCSS, Sass</li>
							<li>Responsive Design</li>
						</ul>
					</div>
					<div class="skill-category">
						<h3>Backend</h3>
						<ul>
							<li>Node.js, Express</li>
							<li>Python, Django, FastAPI</li>
							<li>PostgreSQL, MongoDB</li>
							<li>REST APIs, GraphQL</li>
						</ul>
					</div>
					<div class="skill-category">
						<h3>Tools & Others</h3>
						<ul>
							<li>Git, GitHub</li>
							<li>Docker, CI/CD</li>
							<li>AWS, Vercel</li>
							<li>Agile Methodologies</li>
						</ul>
					</div>
				</div>
			</div>

			<div class="about-section">
				<h2>Experience</h2>
				<div class="timeline">
					<div class="timeline-item">
						<div class="timeline-marker"></div>
						<div class="timeline-content">
							<h3>Senior Developer</h3>
							<p class="company">Company Name • 2022 - Present</p>
							<p>Leading development of modern web applications and mentoring junior developers.</p>
						</div>
					</div>
					<div class="timeline-item">
						<div class="timeline-marker"></div>
						<div class="timeline-content">
							<h3>Full Stack Developer</h3>
							<p class="company">Another Company • 2020 - 2022</p>
							<p>Developed and maintained multiple client-facing applications using modern tech stack.</p>
						</div>
					</div>
					<div class="timeline-item">
						<div class="timeline-marker"></div>
						<div class="timeline-content">
							<h3>Junior Developer</h3>
							<p class="company">First Company • 2018 - 2020</p>
							<p>Started my professional journey building web applications and learning best practices.</p>
						</div>
					</div>
				</div>
			</div>
		</div>
	</div>
</div>

<style>
	.about-page {
		padding: 4rem 2rem;
	}

	.container {
		max-width: 900px;
		margin: 0 auto;
	}

	.about-header {
		text-align: center;
		margin-bottom: 4rem;
	}

	.about-header h1 {
		font-size: 3rem;
		margin-bottom: 1rem;
		color: #fff;
	}

	.subtitle {
		font-size: 1.2rem;
		color: #aaa;
	}

	.about-section {
		margin-bottom: 4rem;
	}

	.about-section h2 {
		font-size: 2rem;
		margin-bottom: 1.5rem;
		color: #4a9eff;
		border-bottom: 2px solid #333;
		padding-bottom: 0.5rem;
	}

	.about-section p {
		color: #ccc;
		line-height: 1.8;
		margin-bottom: 1rem;
		font-size: 1.1rem;
	}

	.skills-list {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
		gap: 2rem;
		margin-top: 2rem;
	}

	.skill-category {
		background: #1a1a1a;
		padding: 1.5rem;
		border-radius: 8px;
		border: 1px solid #333;
	}

	.skill-category h3 {
		color: #4a9eff;
		margin-bottom: 1rem;
		font-size: 1.3rem;
	}

	.skill-category ul {
		list-style: none;
		padding: 0;
		margin: 0;
	}

	.skill-category li {
		color: #ccc;
		padding: 0.5rem 0;
		border-bottom: 1px solid #2a2a2a;
	}

	.skill-category li:last-child {
		border-bottom: none;
	}

	.timeline {
		position: relative;
		padding-left: 2rem;
		margin-top: 2rem;
	}

	.timeline::before {
		content: '';
		position: absolute;
		left: 0;
		top: 0;
		bottom: 0;
		width: 2px;
		background: #333;
	}

	.timeline-item {
		position: relative;
		margin-bottom: 2rem;
		padding-left: 2rem;
	}

	.timeline-marker {
		position: absolute;
		left: -2rem;
		top: 0.5rem;
		width: 12px;
		height: 12px;
		background: #4a9eff;
		border-radius: 50%;
		border: 2px solid #0f0f0f;
	}

	.timeline-content h3 {
		color: #fff;
		margin-bottom: 0.5rem;
		font-size: 1.3rem;
	}

	.company {
		color: #4a9eff;
		font-size: 0.9rem;
		margin-bottom: 0.5rem;
	}

	.timeline-content p:last-child {
		color: #ccc;
		margin-bottom: 0;
	}

	@media (max-width: 768px) {
		.about-header h1 {
			font-size: 2rem;
		}

		.skills-list {
			grid-template-columns: 1fr;
		}

		.timeline {
			padding-left: 1rem;
		}

		.timeline-item {
			padding-left: 1.5rem;
		}

		.timeline-marker {
			left: -1.5rem;
		}
	}
</style>
