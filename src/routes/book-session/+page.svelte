<script lang="ts">
	import { onMount } from 'svelte';

	let calendlyLoaded = $state(false);

	onMount(() => {
		// Load Calendly widget script
		const script = document.createElement('script');
		script.src = 'https://assets.calendly.com/assets/external/widget.js';
		script.async = true;
		script.onload = () => {
			calendlyLoaded = true;
		};
		document.body.appendChild(script);

		// Load Calendly CSS
		const link = document.createElement('link');
		link.href = 'https://assets.calendly.com/assets/external/widget.css';
		link.rel = 'stylesheet';
		document.head.appendChild(link);

		return () => {
			// Cleanup
			if (script.parentNode) {
				document.body.removeChild(script);
			}
			if (link.parentNode) {
				document.head.removeChild(link);
			}
		};
	});

	const sessionTypes = [
		{
			title: 'Portrait Session',
			duration: '1 hour',
			price: '$150',
			description: 'Perfect for individual or family portraits. Includes multiple outfit changes and various poses.',
			features: ['Professional lighting', 'Multiple backdrop options', '20+ edited photos', 'Online gallery']
		},
		{
			title: 'Event Photography',
			duration: '3-4 hours',
			price: '$500+',
			description: 'Comprehensive coverage of your special event. Ideal for weddings, parties, and corporate events.',
			features: ['Full event coverage', 'Unlimited shots', 'Professional editing', 'Digital delivery']
		},
		{
			title: 'Commercial Shoot',
			duration: '2-3 hours',
			price: '$400+',
			description: 'Professional product, real estate, or brand photography for your business needs.',
			features: ['Product styling', 'Multiple angles', 'High-resolution files', 'Commercial usage rights']
		},
		{
			title: 'Headshot Session',
			duration: '30 minutes',
			price: '$100',
			description: 'Quick professional headshots perfect for LinkedIn, resumes, or corporate directories.',
			features: ['Multiple poses', '5 edited photos', 'Quick turnaround', 'Professional retouching']
		}
	];
</script>

<svelte:head>
	<title>Book a Session - Professional Photography Studio</title>
</svelte:head>

<div class="container">
	<h1 style="text-align: center; margin-bottom: 1rem;">Book Your Photography Session</h1>
	<p style="text-align: center; font-size: 1.2rem; margin-bottom: 4rem;">
		Choose the perfect photography package for your needs
	</p>

	<!-- Session Types -->
	<section style="margin-bottom: 5rem;">
		<h2 style="text-align: center; margin-bottom: 3rem;">Session Packages</h2>
		<div class="grid grid-2">
			{#each sessionTypes as session}
				<div class="session-card">
					<div class="session-header">
						<h3>{session.title}</h3>
						<div class="session-meta">
							<span class="duration">⏱️ {session.duration}</span>
							<span class="price">{session.price}</span>
						</div>
					</div>
					<p class="session-description">{session.description}</p>
					<ul class="features-list">
						{#each session.features as feature}
							<li>✓ {feature}</li>
						{/each}
					</ul>
				</div>
			{/each}
		</div>
	</section>

	<!-- Calendly Widget -->
	<section>
		<h2 style="text-align: center; margin-bottom: 2rem;">Schedule Your Session</h2>
		<p style="text-align: center; margin-bottom: 3rem; color: var(--light-text);">
			Select a convenient date and time from our calendar below
		</p>
		
		<div class="calendly-container">
			{#if calendlyLoaded}
				<!-- Replace 'your-calendly-username' with your actual Calendly username -->
				<div 
					class="calendly-inline-widget" 
					data-url="https://calendly.com/your-calendly-username/photography-session?hide_gdpr_banner=1" 
					style="min-width:320px;height:700px;"
				></div>
			{:else}
				<div style="text-align: center; padding: 3rem; background-color: var(--secondary-color);">
					<p>Loading booking calendar...</p>
				</div>
			{/if}
		</div>

		<div class="booking-note">
			<h3>📝 Before Your Session</h3>
			<p>
				Once you book, you'll receive a confirmation email with details about your session. 
				We recommend planning your outfits in advance and arriving 10 minutes early to settle in.
			</p>
		</div>
	</section>

	<!-- Contact Alternative -->
	<section style="margin-top: 4rem; text-align: center; padding: 3rem; background-color: var(--secondary-color);">
		<h2>Prefer to Talk First?</h2>
		<p style="font-size: 1.1rem; margin-bottom: 2rem;">
			Have questions about our services? Contact us directly!
		</p>
		<p><strong>Email:</strong> info@photostudio.com</p>
		<p><strong>Phone:</strong> (555) 123-4567</p>
	</section>
</div>

<style>
	.session-card {
		background: #fff;
		border: 1px solid var(--border-color);
		padding: 2rem;
		transition: all 0.3s ease;
	}

	.session-card:hover {
		box-shadow: 0 10px 30px rgba(0,0,0,0.1);
		transform: translateY(-5px);
	}

	.session-header {
		margin-bottom: 1.5rem;
		padding-bottom: 1rem;
		border-bottom: 2px solid var(--accent-color);
	}

	.session-header h3 {
		font-size: 1.5rem;
		margin-bottom: 0.5rem;
	}

	.session-meta {
		display: flex;
		justify-content: space-between;
		align-items: center;
		font-size: 0.95rem;
	}

	.duration {
		color: var(--light-text);
	}

	.price {
		font-size: 1.3rem;
		font-weight: 600;
		color: var(--accent-color);
	}

	.session-description {
		margin-bottom: 1.5rem;
		line-height: 1.7;
	}

	.features-list {
		list-style: none;
		padding: 0;
	}

	.features-list li {
		padding: 0.5rem 0;
		color: var(--text-color);
	}

	.booking-note {
		margin-top: 3rem;
		padding: 2rem;
		background-color: #f9f9f9;
		border-left: 4px solid var(--accent-color);
	}

	.booking-note h3 {
		margin-bottom: 1rem;
	}
</style>
