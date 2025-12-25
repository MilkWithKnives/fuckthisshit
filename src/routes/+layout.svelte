<script lang="ts">
	import { page } from '$app/stores';
	import './styles.css';

	let { children } = $props();
</script>

<svelte:head>
	<title>Photography Studio - Professional Photography Services</title>
	<meta name="description" content="Professional photography studio offering portfolio services, studio session bookings, and studio rental options." />
</svelte:head>

<nav>
	<div class="nav-container">
		<a href="/" class="logo">PhotoStudio</a>
		<ul class="nav-links">
			<li><a href="/" class:active={$page.url.pathname === '/'}>Home</a></li>
			<li><a href="/portfolio" class:active={$page.url.pathname === '/portfolio'}>Portfolio</a></li>
			<li><a href="/about" class:active={$page.url.pathname === '/about'}>About</a></li>
			<li><a href="/book-session" class:active={$page.url.pathname === '/book-session'}>Book Session</a></li>
			<li><a href="/studio-rental" class:active={$page.url.pathname === '/studio-rental'}>Studio Rental</a></li>
		</ul>
	</div>
</nav>

<main>
	{@render children()}
</main>

<footer>
	<div class="footer-content">
		<div class="footer-section">
			<h3>PhotoStudio</h3>
			<p>Professional photography services for all your needs. Capturing moments that last forever.</p>
		</div>
		<div class="footer-section">
			<h3>Quick Links</h3>
			<p><a href="/">Home</a></p>
			<p><a href="/portfolio">Portfolio</a></p>
			<p><a href="/about">About</a></p>
		</div>
		<div class="footer-section">
			<h3>Services</h3>
			<p><a href="/book-session">Book a Session</a></p>
			<p><a href="/studio-rental">Studio Rental</a></p>
		</div>
		<div class="footer-section">
			<h3>Contact</h3>
			<p>Email: info@photostudio.com</p>
			<p>Phone: (555) 123-4567</p>
			<p>Location: 123 Photography St, City</p>
		</div>
	</div>
	<div class="footer-bottom">
		<p>&copy; {new Date().getFullYear()} PhotoStudio. All rights reserved.</p>
	</div>
</footer>
