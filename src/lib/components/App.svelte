<script lang="ts">
	import Timer from './Timer.svelte';
	import SkyWheel from './SkyWheel.svelte';
	import History from './History.svelte';
	
	// State for theme switching
	let isDarkMode = $state(false);
	let refreshKey = $state(0);
	
	// State for SkyWheel
	let currentTime = $state(0);
	let isRunning = $state(false);
	
	// Toggle theme when timer is active
	function handleThemeToggle(event: CustomEvent) {
		isDarkMode = event.detail;
	}
	
	// Handle session saved event
	function handleSessionSaved(event: CustomEvent) {
		// Force refresh of child components
		refreshKey++;
	}
	
	// Handle timer update event
	function handleTimerUpdate(event: CustomEvent) {
		currentTime = event.detail.currentTime;
		isRunning = event.detail.isRunning;
	}
</script>

<div class="min-h-screen transition-all duration-500 {isDarkMode ? 'bg-slate-900 text-white' : 'bg-yellow-50 text-slate-800'}">
	<div class="container mx-auto px-4 py-8">
		<!-- Header -->
		<header class="text-center mb-8">
			<h1 class="text-4xl font-bold mb-2 {isDarkMode ? 'text-yellow-200' : 'text-yellow-600'}">
				Cicadian Baby
			</h1>
			<p class="text-lg {isDarkMode ? 'text-slate-300' : 'text-slate-600'}">
				Track din babys søvncyklusser
			</p>
		</header>

		<!-- Main Content -->
		<main class="max-w-md mx-auto space-y-8">
			
			<!-- Sky Wheel Component - Centered -->
			<div class="flex justify-center">
				<SkyWheel {isDarkMode} {refreshKey} {currentTime} {isRunning} />
			</div>

			<!-- Timer Component -->
			<Timer on:theme-toggle={handleThemeToggle} on:session-saved={handleSessionSaved} on:timer-update={handleTimerUpdate} />
			
			<!-- History Component -->
			<History {isDarkMode} {refreshKey} />
		</main>
	</div>
</div>
