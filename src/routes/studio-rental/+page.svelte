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

	const rentalPackages = [
		{
			title: 'Hourly Rental',
			price: '$75/hour',
			minDuration: '2 hours minimum',
			description: 'Perfect for quick shoots and small projects.',
			includes: [
				'Access to main studio space',
				'Basic lighting equipment',
				'Backdrop options',
				'Props and accessories'
			]
		},
		{
			title: 'Half Day',
			price: '$300',
			duration: '4 hours',
			description: 'Ideal for medium-sized projects with setup time.',
			includes: [
				'Everything in hourly package',
				'Advanced lighting setup',
				'Multiple backdrop changes',
				'Makeup area access',
				'Client waiting area'
			]
		},
		{
			title: 'Full Day',
			price: '$500',
			duration: '8 hours',
			description: 'Best value for extensive shoots and productions.',
			includes: [
				'Everything in half-day package',
				'Full studio exclusive use',
				'Video recording equipment',
				'Editing suite access',
				'Kitchen and lounge access',
				'Extended setup time'
			]
		}
	];

	const studioFeatures = [
		{ icon: '📏', title: 'Spacious Area', desc: '1500 sq ft open studio space' },
		{ icon: '💡', title: 'Pro Lighting', desc: 'Professional lighting kits and modifiers' },
		{ icon: '🎨', title: 'Backdrops', desc: 'Multiple colors and textures available' },
		{ icon: '📸', title: 'Equipment', desc: 'Tripods, stands, and accessories' },
		{ icon: '🛋️', title: 'Amenities', desc: 'Comfortable waiting and changing areas' },
		{ icon: '🚗', title: 'Parking', desc: 'Free on-site parking and loading area' }
	];
</script>

<svelte:head>
	<title>Studio Rental - Professional Photography Studio</title>
</svelte:head>

<div class="container">
	<h1 style="text-align: center; margin-bottom: 1rem;">Rent Our Studio</h1>
	<p style="text-align: center; font-size: 1.2rem; margin-bottom: 4rem;">
		Professional photography studio available for your creative projects
	</p>

	<!-- Studio Features -->
	<section style="margin-bottom: 5rem;">
		<h2 style="text-align: center; margin-bottom: 3rem;">Studio Features</h2>
		<div class="grid grid-3">
			{#each studioFeatures as feature}
				<div class="feature-box">
					<div class="feature-icon">{feature.icon}</div>
					<h3>{feature.title}</h3>
					<p>{feature.desc}</p>
				</div>
			{/each}
		</div>
	</section>

	<!-- Rental Packages -->
	<section style="margin-bottom: 5rem;">
		<h2 style="text-align: center; margin-bottom: 3rem;">Rental Packages</h2>
		<div class="grid grid-3">
			{#each rentalPackages as package}
				<div class="rental-card">
					<div class="rental-header">
						<h3>{package.title}</h3>
						<div class="rental-price">{package.price}</div>
						<div class="rental-duration">
							{package.duration || package.minDuration}
						</div>
					</div>
					<p class="rental-description">{package.description}</p>
					<div class="rental-includes">
						<strong>Includes:</strong>
						<ul>
							{#each package.includes as item}
								<li>✓ {item}</li>
							{/each}
						</ul>
					</div>
				</div>
			{/each}
		</div>
	</section>

	<!-- Studio Gallery -->
	<section style="margin-bottom: 5rem;">
		<h2 style="text-align: center; margin-bottom: 3rem;">Studio Space</h2>
		<div class="studio-gallery">
			<div class="studio-image">
				<div style="background-color: #e0e0e0; height: 300px; display: flex; align-items: center; justify-content: center; color: #999;">
					Main Studio Area
				</div>
			</div>
			<div class="studio-image">
				<div style="background-color: #d5d5d5; height: 300px; display: flex; align-items: center; justify-content: center; color: #999;">
					Lighting Setup
				</div>
			</div>
			<div class="studio-image">
				<div style="background-color: #e8e8e8; height: 300px; display: flex; align-items: center; justify-content: center; color: #999;">
					Client Lounge
				</div>
			</div>
		</div>
	</section>

	<!-- Calendly Widget -->
	<section>
		<h2 style="text-align: center; margin-bottom: 2rem;">Book Your Studio Time</h2>
		<p style="text-align: center; margin-bottom: 3rem; color: var(--light-text);">
			Select your preferred date and time to rent our studio
		</p>
		
		<div class="calendly-container">
			{#if calendlyLoaded}
				<!-- Replace 'your-calendly-username' with your actual Calendly username -->
				<div 
					class="calendly-inline-widget" 
					data-url="https://calendly.com/your-calendly-username/studio-rental?hide_gdpr_banner=1" 
					style="min-width:320px;height:700px;"
				></div>
			{:else}
				<div style="text-align: center; padding: 3rem; background-color: var(--secondary-color);">
					<p>Loading booking calendar...</p>
				</div>
			{/if}
		</div>

		<div class="rental-notes">
			<h3>📋 Rental Guidelines</h3>
			<ul>
				<li><strong>Booking:</strong> Please book at least 48 hours in advance</li>
				<li><strong>Setup:</strong> Your rental time includes setup and breakdown</li>
				<li><strong>Equipment:</strong> All studio equipment must remain on-site</li>
				<li><strong>Cleaning:</strong> Please leave the studio as you found it</li>
				<li><strong>Cancellation:</strong> Free cancellation up to 24 hours before rental time</li>
			</ul>
		</div>
	</section>

	<!-- Contact -->
	<section style="margin-top: 4rem; text-align: center; padding: 3rem; background-color: var(--secondary-color);">
		<h2>Questions About Studio Rental?</h2>
		<p style="font-size: 1.1rem; margin-bottom: 2rem;">
			Contact us for custom packages or special requirements
		</p>
		<p><strong>Email:</strong> studio@photostudio.com</p>
		<p><strong>Phone:</strong> (555) 123-4567</p>
	</section>
</div>

<style>
	.feature-box {
		text-align: center;
		padding: 2rem;
		background-color: #fff;
		border: 1px solid var(--border-color);
		transition: all 0.3s ease;
	}

	.feature-box:hover {
		box-shadow: 0 5px 20px rgba(0,0,0,0.1);
		transform: translateY(-3px);
	}

	.feature-icon {
		font-size: 3rem;
		margin-bottom: 1rem;
	}

	.feature-box h3 {
		font-size: 1.2rem;
		margin-bottom: 0.5rem;
	}

	.rental-card {
		background: #fff;
		border: 2px solid var(--border-color);
		padding: 0;
		overflow: hidden;
		transition: all 0.3s ease;
	}

	.rental-card:hover {
		border-color: var(--accent-color);
		box-shadow: 0 10px 30px rgba(0,0,0,0.15);
		transform: translateY(-5px);
	}

	.rental-header {
		background-color: var(--primary-color);
		color: #fff;
		padding: 2rem;
		text-align: center;
	}

	.rental-header h3 {
		color: #fff;
		font-size: 1.5rem;
		margin-bottom: 1rem;
	}

	.rental-price {
		font-size: 2rem;
		font-weight: 600;
		color: var(--accent-color);
		margin-bottom: 0.5rem;
	}

	.rental-duration {
		font-size: 0.9rem;
		color: #ccc;
	}

	.rental-description {
		padding: 1.5rem 2rem 1rem;
		font-size: 1rem;
		line-height: 1.6;
	}

	.rental-includes {
		padding: 0 2rem 2rem;
	}

	.rental-includes strong {
		display: block;
		margin-bottom: 0.5rem;
		color: var(--primary-color);
	}

	.rental-includes ul {
		list-style: none;
		padding: 0;
	}

	.rental-includes li {
		padding: 0.4rem 0;
		color: var(--text-color);
	}

	.studio-gallery {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
		gap: 1.5rem;
	}

	.rental-notes {
		margin-top: 3rem;
		padding: 2rem;
		background-color: #f9f9f9;
		border-left: 4px solid var(--accent-color);
	}

	.rental-notes h3 {
		margin-bottom: 1rem;
	}

	.rental-notes ul {
		list-style: none;
		padding: 0;
	}

	.rental-notes li {
		padding: 0.5rem 0;
		color: var(--text-color);
	}

	@media (max-width: 768px) {
		.rental-price {
			font-size: 1.5rem;
		}
	}
</style>
