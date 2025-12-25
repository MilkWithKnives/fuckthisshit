<script lang="ts">
	import { page } from '$app/stores';
	import './styles.css';

	let { children } = $props();
</script>

<svelte:head>
	<title>Photography Studio - Professional Photography Services</title>
	<meta name="description" content="Professional photography studio offering portrait, event, and commercial photography services. Book studio sessions or rent our fully equipped studio space." />
	<meta property="og:title" content="PhotoStudio - Professional Photography Services" />
	<meta property="og:description" content="Professional photography studio offering portrait, event, and commercial photography services. Book studio sessions or rent our fully equipped studio space." />
	<meta property="og:url" content="https://photostudio.com" />
	<meta name="twitter:title" content="PhotoStudio - Professional Photography Services" />
	<meta name="twitter:description" content="Professional photography studio offering portrait, event, and commercial photography services." />
</svelte:head>

<nav role="navigation" aria-label="Main navigation">
	<div class="nav-container">
		<a href="/" class="logo" aria-label="PhotoStudio Home">PhotoStudio</a>
		<ul class="nav-links" role="menubar">
			<li role="none"><a href="/" role="menuitem" class:active={$page.url.pathname === '/'} aria-current={$page.url.pathname === '/' ? 'page' : undefined}>Home</a></li>
			<li role="none"><a href="/portfolio" role="menuitem" class:active={$page.url.pathname === '/portfolio'} aria-current={$page.url.pathname === '/portfolio' ? 'page' : undefined}>Portfolio</a></li>
			<li role="none"><a href="/about" role="menuitem" class:active={$page.url.pathname === '/about'} aria-current={$page.url.pathname === '/about' ? 'page' : undefined}>About</a></li>
			<li role="none"><a href="/book-session" role="menuitem" class:active={$page.url.pathname === '/book-session'} aria-current={$page.url.pathname === '/book-session' ? 'page' : undefined}>Book Session</a></li>
			<li role="none"><a href="/studio-rental" role="menuitem" class:active={$page.url.pathname === '/studio-rental'} aria-current={$page.url.pathname === '/studio-rental' ? 'page' : undefined}>Studio Rental</a></li>
		</ul>
	</div>
</nav>

<main role="main">
	{@render children()}
</main>

<footer role="contentinfo">
	<div class="footer-content">
		<div class="footer-section">
			<h3>PhotoStudio</h3>
			<p>Professional photography services for all your needs. Capturing moments that last forever.</p>
		</div>
		<div class="footer-section">
			<h3>Quick Links</h3>
			<nav aria-label="Footer navigation">
				<p><a href="/">Home</a></p>
				<p><a href="/portfolio">Portfolio</a></p>
				<p><a href="/about">About</a></p>
			</nav>
		</div>
		<div class="footer-section">
			<h3>Services</h3>
			<nav aria-label="Services navigation">
				<p><a href="/book-session">Book a Session</a></p>
				<p><a href="/studio-rental">Studio Rental</a></p>
			</nav>
		</div>
		<div class="footer-section">
			<h3>Contact</h3>
			<p><a href="mailto:info@photostudio.com">Email: info@photostudio.com</a></p>
			<p><a href="tel:+15551234567">Phone: (555) 123-4567</a></p>
			<address>Location: 123 Photography St, City</address>
		</div>
	</div>
	<div class="footer-bottom">
		<p>&copy; {new Date().getFullYear()} PhotoStudio. All rights reserved.</p>
	</div>
</footer>
