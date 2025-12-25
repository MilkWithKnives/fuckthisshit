<svelte:head>
	<title>About Us - Professional Photography Studio | PhotoStudio</title>
	<meta name="description" content="Learn about PhotoStudio - professional photography services with over 10 years of experience. State-of-the-art studio and equipment for all your photography needs." />
	<meta property="og:title" content="About PhotoStudio - Professional Photography Services" />
	<meta property="og:description" content="Professional photography services with over 10 years of experience. State-of-the-art studio and equipment." />
</svelte:head>

<div class="container">
	<h1 style="text-align: center; margin-bottom: 3rem;">About Us</h1>

	<section class="about-hero">
		<div class="about-content">
			<div class="about-text">
				<h2>Capturing Life's Beautiful Moments</h2>
				<p>
					Welcome to PhotoStudio, where passion meets professionalism. For over a decade, 
					we've been dedicated to creating stunning visual stories that last a lifetime.
				</p>
				<p>
					Our team of experienced photographers brings creativity, technical expertise, and 
					a personal touch to every project. Whether it's a family portrait, corporate event, 
					or commercial shoot, we approach each assignment with the same level of dedication 
					and artistry.
				</p>
			</div>
			<div class="about-image">
				<div style="background-color: #e0e0e0; height: 400px; display: flex; align-items: center; justify-content: center; color: #999; font-size: 1.2rem;">
					Studio Photo
				</div>
			</div>
		</div>
	</section>

	<section style="margin-top: 6rem;">
		<h2 style="text-align: center; margin-bottom: 3rem;">Our Values</h2>
		<div class="grid grid-2">
			<div class="card">
				<h3>🎨 Creativity</h3>
				<p>
					We believe every photo tells a story. Our creative approach ensures that 
					your images are unique, meaningful, and beautifully composed.
				</p>
			</div>
			<div class="card">
				<h3>💎 Quality</h3>
				<p>
					Using professional-grade equipment and advanced editing techniques, we deliver 
					images that exceed expectations in clarity, color, and composition.
				</p>
			</div>
			<div class="card">
				<h3>🤝 Partnership</h3>
				<p>
					We work closely with our clients to understand their vision and bring it to life. 
					Your satisfaction is our success.
				</p>
			</div>
			<div class="card">
				<h3>⚡ Reliability</h3>
				<p>
					From punctual arrivals to timely delivery of final images, we pride ourselves 
					on being dependable professionals you can trust.
				</p>
			</div>
		</div>
	</section>

	<section style="margin-top: 6rem;">
		<h2 style="text-align: center; margin-bottom: 3rem;">Our Studio</h2>
		<div class="studio-info">
			<p style="text-align: center; font-size: 1.1rem; max-width: 800px; margin: 0 auto 3rem;">
				Our state-of-the-art studio features professional lighting equipment, multiple backdrop 
				options, and a comfortable environment for all types of photography sessions.
			</p>
			<div class="grid grid-3">
				<div class="feature-card">
					<h3>📸 Professional Equipment</h3>
					<p>Top-tier cameras, lenses, and lighting systems for exceptional results</p>
				</div>
				<div class="feature-card">
					<h3>🎭 Multiple Backdrops</h3>
					<p>Wide selection of backgrounds to suit any style or theme</p>
				</div>
				<div class="feature-card">
					<h3>🛋️ Comfortable Space</h3>
					<p>Spacious, climate-controlled environment with amenities for clients</p>
				</div>
				<div class="feature-card">
					<h3>🎥 Video Capabilities</h3>
					<p>Full HD video recording equipment available for multimedia projects</p>
				</div>
				<div class="feature-card">
					<h3>💻 Editing Suite</h3>
					<p>Professional post-production facilities with latest software</p>
				</div>
				<div class="feature-card">
					<h3>🚗 Easy Access</h3>
					<p>Convenient location with ample parking and loading area</p>
				</div>
			</div>
		</div>
	</section>

	<section style="margin-top: 6rem;">
		<h2 style="text-align: center; margin-bottom: 2rem;">Our Services</h2>
		<div class="services-list">
			<div class="service-item">
				<h3>Portrait Photography</h3>
				<p>Individual, family, senior, and professional headshots</p>
			</div>
			<div class="service-item">
				<h3>Event Photography</h3>
				<p>Weddings, parties, corporate events, and special occasions</p>
			</div>
			<div class="service-item">
				<h3>Commercial Photography</h3>
				<p>Product shoots, real estate, food photography, and brand campaigns</p>
			</div>
			<div class="service-item">
				<h3>Studio Rental</h3>
				<p>Fully equipped studio space available for rent by the hour or day</p>
			</div>
		</div>
	</section>

	<section style="margin-top: 6rem; text-align: center; padding: 3rem; background-color: var(--secondary-color);">
		<h2>Ready to Work Together?</h2>
		<p style="font-size: 1.2rem; margin-bottom: 2rem;">
			Contact us to discuss your photography needs
		</p>
		<a href="/book-session" class="cta-button" style="margin-right: 1rem;">Book a Session</a>
		<a href="/studio-rental" class="cta-button">Rent Our Studio</a>
	</section>
</div>

<style>
	.about-content {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 3rem;
		align-items: center;
		margin-bottom: 3rem;
	}

	.about-text {
		padding-right: 2rem;
	}

	.about-text p {
		font-size: 1.1rem;
		line-height: 1.8;
		margin-bottom: 1.5rem;
	}

	.feature-card {
		text-align: center;
		padding: 2rem;
		background-color: #fff;
		border: 1px solid var(--border-color);
	}

	.feature-card h3 {
		font-size: 1.3rem;
		margin-bottom: 1rem;
	}

	.services-list {
		max-width: 800px;
		margin: 0 auto;
		display: grid;
		gap: 1.5rem;
	}

	.service-item {
		background-color: #fff;
		border-left: 4px solid var(--accent-color);
		padding: 1.5rem;
		box-shadow: 0 2px 10px rgba(0,0,0,0.05);
	}

	.service-item h3 {
		margin-bottom: 0.5rem;
		font-size: 1.3rem;
	}

	@media (max-width: 768px) {
		.about-content {
			grid-template-columns: 1fr;
		}

		.about-text {
			padding-right: 0;
		}
	}
</style>
