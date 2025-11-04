<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';
	import Navigation from '$lib/components/Navigation.svelte';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<Navigation />

<main>
	{@render children()}
</main>

<footer>
	<div class="footer-content">
		<p>&copy; {new Date().getFullYear()} Your Name. All rights reserved.</p>
	</div>
</footer>

<style>
	:global(body) {
		margin: 0;
		padding: 0;
		font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu,
			Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
		background: #0f0f0f;
		color: #e0e0e0;
		line-height: 1.6;
	}

	:global(*) {
		box-sizing: border-box;
	}

	main {
		min-height: calc(100vh - 200px);
	}

	footer {
		background: #1a1a1a;
		padding: 2rem 0;
		margin-top: 4rem;
		border-top: 1px solid #333;
	}

	.footer-content {
		max-width: 1200px;
		margin: 0 auto;
		padding: 0 2rem;
		text-align: center;
		color: #888;
	}
</style>
