<script lang="ts">
	// Sample portfolio data - in a real app, this would come from a CMS or API
	const portfolioCategories = [
		{
			id: 'portraits',
			name: 'Portraits',
			items: [
				{ id: 1, title: 'Professional Headshot', category: 'Corporate' },
				{ id: 2, title: 'Family Portrait', category: 'Family' },
				{ id: 3, title: 'Senior Portrait', category: 'Graduation' },
				{ id: 4, title: 'Couple Session', category: 'Romance' },
				{ id: 5, title: 'Creative Portrait', category: 'Artistic' },
				{ id: 6, title: 'Business Executive', category: 'Corporate' }
			]
		},
		{
			id: 'events',
			name: 'Events',
			items: [
				{ id: 7, title: 'Wedding Ceremony', category: 'Wedding' },
				{ id: 8, title: 'Corporate Event', category: 'Business' },
				{ id: 9, title: 'Birthday Celebration', category: 'Party' },
				{ id: 10, title: 'Engagement Session', category: 'Wedding' },
				{ id: 11, title: 'Conference Coverage', category: 'Business' },
				{ id: 12, title: 'Anniversary Party', category: 'Celebration' }
			]
		},
		{
			id: 'commercial',
			name: 'Commercial',
			items: [
				{ id: 13, title: 'Product Photography', category: 'Product' },
				{ id: 14, title: 'Restaurant Interior', category: 'Architecture' },
				{ id: 15, title: 'Fashion Shoot', category: 'Fashion' },
				{ id: 16, title: 'Real Estate', category: 'Property' },
				{ id: 17, title: 'Food Photography', category: 'Culinary' },
				{ id: 18, title: 'Brand Campaign', category: 'Marketing' }
			]
		}
	];

	let selectedCategory = $state('all');
	let filteredItems = $derived(
		selectedCategory === 'all'
			? portfolioCategories.flatMap(cat => cat.items)
			: portfolioCategories.find(cat => cat.id === selectedCategory)?.items || []
	);

	// Generate placeholder images with different colors for visual variety
	function getPlaceholderImage(id: number): string {
		const colors = ['#8e9aaf', '#cbc0d3', '#efd3d7', '#dee2ff', '#feeafa', '#f0efeb'];
		const color = colors[id % colors.length];
		return `data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 300"><rect fill="${encodeURIComponent(color)}" width="400" height="300"/><text x="50%25" y="50%25" dominant-baseline="middle" text-anchor="middle" font-size="16" fill="%23666" font-family="Arial">Photo ${id}</text></svg>`;
	}
</script>

<svelte:head>
	<title>Portfolio - Professional Photography Studio</title>
</svelte:head>

<div class="container">
	<h1 style="text-align: center; margin-bottom: 1rem;">Our Portfolio</h1>
	<p style="text-align: center; font-size: 1.2rem; margin-bottom: 3rem;">
		Explore our collection of professional photography work
	</p>

	<!-- Category Filter -->
	<div style="text-align: center; margin-bottom: 3rem;">
		<button 
			class="filter-btn" 
			class:active={selectedCategory === 'all'}
			onclick={() => selectedCategory = 'all'}
		>
			All
		</button>
		{#each portfolioCategories as category}
			<button 
				class="filter-btn" 
				class:active={selectedCategory === category.id}
				onclick={() => selectedCategory = category.id}
			>
				{category.name}
			</button>
		{/each}
	</div>

	<!-- Gallery -->
	<div class="gallery">
		{#each filteredItems as item (item.id)}
			<div class="gallery-item">
				<img src={getPlaceholderImage(item.id)} alt={item.title} />
				<div class="gallery-overlay">
					<h3>{item.title}</h3>
					<p>{item.category}</p>
				</div>
			</div>
		{/each}
	</div>

	<section style="margin-top: 6rem; text-align: center; padding: 3rem; background-color: var(--secondary-color);">
		<h2>Love What You See?</h2>
		<p style="font-size: 1.2rem; margin-bottom: 2rem;">Let's create beautiful memories together</p>
		<a href="/book-session" class="cta-button">Book Your Session</a>
	</section>
</div>

<style>
	.filter-btn {
		padding: 0.75rem 1.5rem;
		margin: 0 0.5rem;
		background-color: #fff;
		border: 2px solid var(--border-color);
		color: var(--text-color);
		font-size: 1rem;
		text-transform: uppercase;
		letter-spacing: 1px;
		cursor: pointer;
		transition: all 0.3s ease;
	}

	.filter-btn:hover {
		border-color: var(--accent-color);
		color: var(--accent-color);
	}

	.filter-btn.active {
		background-color: var(--accent-color);
		border-color: var(--accent-color);
		color: var(--primary-color);
	}
</style>
