<script lang="ts">
	let name = $state('');
	let email = $state('');
	let message = $state('');
	let isSubmitting = $state(false);
	let submitMessage = $state('');

	async function handleSubmit(e: Event) {
		e.preventDefault();
		isSubmitting = true;
		submitMessage = '';

		// Simulate form submission
		// In a real application, you would send this to an API endpoint
		await new Promise(resolve => setTimeout(resolve, 1000));

		// Reset form
		name = '';
		email = '';
		message = '';
		isSubmitting = false;
		submitMessage = 'Thank you for your message! I\'ll get back to you soon.';

		// Clear success message after 5 seconds
		setTimeout(() => {
			submitMessage = '';
		}, 5000);
	}
</script>

<div class="contact-page">
	<div class="container">
		<div class="contact-header">
			<h1>Get In Touch</h1>
			<p class="subtitle">Have a question or want to work together? Feel free to reach out!</p>
		</div>

		<div class="contact-content">
			<div class="contact-info">
				<div class="info-card">
					<h2>Contact Information</h2>
					<div class="info-items">
						<div class="info-item">
							<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor">
								<path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"></path>
								<polyline points="22,6 12,13 2,6"></polyline>
							</svg>
							<div>
								<h3>Email</h3>
								<a href="mailto:your.email@example.com">your.email@example.com</a>
							</div>
						</div>

						<div class="info-item">
							<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor">
								<path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"></path>
								<circle cx="12" cy="10" r="3"></circle>
							</svg>
							<div>
								<h3>Location</h3>
								<p>Your City, Country</p>
							</div>
						</div>
					</div>
				</div>

				<div class="social-links">
					<h3>Connect With Me</h3>
					<div class="social-grid">
						<a href="https://github.com/yourusername" target="_blank" rel="noopener noreferrer" class="social-link">
							<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor">
								<path d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22"></path>
							</svg>
							GitHub
						</a>
						<a href="https://linkedin.com/in/yourusername" target="_blank" rel="noopener noreferrer" class="social-link">
							<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor">
								<path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z"></path>
								<rect x="2" y="9" width="4" height="12"></rect>
								<circle cx="4" cy="4" r="2"></circle>
							</svg>
							LinkedIn
						</a>
						<a href="https://twitter.com/yourusername" target="_blank" rel="noopener noreferrer" class="social-link">
							<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor">
								<path d="M23 3a10.9 10.9 0 0 1-3.14 1.53 4.48 4.48 0 0 0-7.86 3v1A10.66 10.66 0 0 1 3 4s-4 9 5 13a11.64 11.64 0 0 1-7 2c9 5 20 0 20-11.5a4.5 4.5 0 0 0-.08-.83A7.72 7.72 0 0 0 23 3z"></path>
							</svg>
							Twitter
						</a>
					</div>
				</div>
			</div>

			<div class="contact-form-wrapper">
				<form onsubmit={handleSubmit} class="contact-form">
					<h2>Send a Message</h2>

					<div class="form-group">
						<label for="name">Name</label>
						<input
							type="text"
							id="name"
							bind:value={name}
							required
							placeholder="Your name"
						/>
					</div>

					<div class="form-group">
						<label for="email">Email</label>
						<input
							type="email"
							id="email"
							bind:value={email}
							required
							placeholder="your.email@example.com"
						/>
					</div>

					<div class="form-group">
						<label for="message">Message</label>
						<textarea
							id="message"
							bind:value={message}
							required
							rows="6"
							placeholder="Your message..."
						></textarea>
					</div>

					{#if submitMessage}
						<div class="success-message">{submitMessage}</div>
					{/if}

					<button type="submit" class="submit-btn" disabled={isSubmitting}>
						{isSubmitting ? 'Sending...' : 'Send Message'}
					</button>
				</form>
			</div>
		</div>
	</div>
</div>

<style>
	.contact-page {
		padding: 4rem 2rem;
	}

	.container {
		max-width: 1200px;
		margin: 0 auto;
	}

	.contact-header {
		text-align: center;
		margin-bottom: 4rem;
	}

	.contact-header h1 {
		font-size: 3rem;
		margin-bottom: 1rem;
		color: #fff;
	}

	.subtitle {
		font-size: 1.2rem;
		color: #aaa;
	}

	.contact-content {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 3rem;
	}

	.contact-info {
		display: flex;
		flex-direction: column;
		gap: 2rem;
	}

	.info-card {
		background: #1a1a1a;
		padding: 2rem;
		border-radius: 12px;
		border: 1px solid #333;
	}

	.info-card h2 {
		color: #4a9eff;
		margin-bottom: 2rem;
		font-size: 1.5rem;
	}

	.info-items {
		display: flex;
		flex-direction: column;
		gap: 2rem;
	}

	.info-item {
		display: flex;
		gap: 1rem;
		align-items: flex-start;
	}

	.info-item svg {
		color: #4a9eff;
		stroke-width: 2;
		flex-shrink: 0;
		margin-top: 0.2rem;
	}

	.info-item h3 {
		color: #fff;
		margin-bottom: 0.5rem;
		font-size: 1.1rem;
	}

	.info-item p,
	.info-item a {
		color: #ccc;
		text-decoration: none;
	}

	.info-item a:hover {
		color: #4a9eff;
	}

	.social-links {
		background: #1a1a1a;
		padding: 2rem;
		border-radius: 12px;
		border: 1px solid #333;
	}

	.social-links h3 {
		color: #4a9eff;
		margin-bottom: 1.5rem;
		font-size: 1.3rem;
	}

	.social-grid {
		display: flex;
		flex-direction: column;
		gap: 1rem;
	}

	.social-link {
		display: flex;
		align-items: center;
		gap: 1rem;
		color: #ccc;
		text-decoration: none;
		padding: 1rem;
		background: #0f0f0f;
		border-radius: 8px;
		border: 1px solid #2a2a2a;
		transition: all 0.3s;
	}

	.social-link:hover {
		border-color: #4a9eff;
		color: #4a9eff;
		transform: translateX(4px);
	}

	.social-link svg {
		stroke-width: 2;
	}

	.contact-form-wrapper {
		background: #1a1a1a;
		padding: 2rem;
		border-radius: 12px;
		border: 1px solid #333;
	}

	.contact-form h2 {
		color: #4a9eff;
		margin-bottom: 2rem;
		font-size: 1.5rem;
	}

	.form-group {
		margin-bottom: 1.5rem;
	}

	.form-group label {
		display: block;
		color: #ccc;
		margin-bottom: 0.5rem;
		font-weight: 500;
	}

	.form-group input,
	.form-group textarea {
		width: 100%;
		padding: 0.75rem;
		background: #0f0f0f;
		border: 1px solid #333;
		border-radius: 6px;
		color: #fff;
		font-family: inherit;
		font-size: 1rem;
		transition: border-color 0.3s;
	}

	.form-group input:focus,
	.form-group textarea:focus {
		outline: none;
		border-color: #4a9eff;
	}

	.form-group textarea {
		resize: vertical;
	}

	.success-message {
		background: #1a4d2e;
		color: #4ade80;
		padding: 1rem;
		border-radius: 6px;
		margin-bottom: 1rem;
		border: 1px solid #22c55e;
	}

	.submit-btn {
		width: 100%;
		padding: 1rem;
		background: #4a9eff;
		color: #fff;
		border: none;
		border-radius: 6px;
		font-size: 1rem;
		font-weight: 600;
		cursor: pointer;
		transition: all 0.3s;
	}

	.submit-btn:hover:not(:disabled) {
		background: #2563eb;
		transform: translateY(-2px);
		box-shadow: 0 4px 12px rgba(74, 158, 255, 0.4);
	}

	.submit-btn:disabled {
		opacity: 0.6;
		cursor: not-allowed;
	}

	@media (max-width: 968px) {
		.contact-content {
			grid-template-columns: 1fr;
		}

		.contact-header h1 {
			font-size: 2rem;
		}
	}
</style>
