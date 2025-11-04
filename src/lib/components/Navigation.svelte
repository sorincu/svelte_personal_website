<script lang="ts">
	import { page } from '$app/stores';

	const navItems = [
		{ href: '/', label: 'Home' },
		{ href: '/about', label: 'About' },
		{ href: '/projects', label: 'Projects' },
		{ href: '/contact', label: 'Contact' }
	];
</script>

<nav>
	<div class="nav-container">
		<a href="/" class="logo">Your Name</a>
		<ul class="nav-links">
			{#each navItems as item}
				<li>
					<a
						href={item.href}
						class:active={$page.url.pathname === item.href}
					>
						{item.label}
					</a>
				</li>
			{/each}
		</ul>
	</div>
</nav>

<style>
	nav {
		background: #1a1a1a;
		padding: 1rem 0;
		position: sticky;
		top: 0;
		z-index: 100;
		box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
	}

	.nav-container {
		max-width: 1200px;
		margin: 0 auto;
		padding: 0 2rem;
		display: flex;
		justify-content: space-between;
		align-items: center;
	}

	.logo {
		font-size: 1.5rem;
		font-weight: bold;
		color: #fff;
		text-decoration: none;
		transition: color 0.3s;
	}

	.logo:hover {
		color: #4a9eff;
	}

	.nav-links {
		display: flex;
		list-style: none;
		gap: 2rem;
		margin: 0;
		padding: 0;
	}

	.nav-links a {
		color: #ddd;
		text-decoration: none;
		font-size: 1rem;
		transition: color 0.3s;
		padding: 0.5rem 0;
		border-bottom: 2px solid transparent;
	}

	.nav-links a:hover,
	.nav-links a.active {
		color: #4a9eff;
		border-bottom-color: #4a9eff;
	}

	@media (max-width: 768px) {
		.nav-container {
			flex-direction: column;
			gap: 1rem;
		}

		.nav-links {
			gap: 1rem;
		}
	}
</style>
