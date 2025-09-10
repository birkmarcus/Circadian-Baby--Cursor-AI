<script lang="ts">
	import { onMount } from 'svelte';
	
	// Props
	let { isDarkMode = false, refreshKey = 0 } = $props();
	
	// State
	let sessions = $state<any[]>([]);
	let showHistory = $state(false);
	
	// Load sessions from localStorage
	function loadSessions() {
		const stored = localStorage.getItem('sleepSessions');
		if (stored) {
			sessions = JSON.parse(stored).reverse(); // Show newest first
		}
	}
	
	// Format time for display
	function formatTime(ms: number): string {
		const totalSeconds = Math.floor(ms / 1000);
		const minutes = Math.floor(totalSeconds / 60);
		const seconds = totalSeconds % 60;
		return `${minutes}:${seconds.toString().padStart(2, '0')}`;
	}
	
	// Format date for display
	function formatDate(dateString: string): string {
		const date = new Date(dateString);
		return date.toLocaleDateString('da-DK', {
			day: '2-digit',
			month: '2-digit',
			year: '2-digit',
			hour: '2-digit',
			minute: '2-digit'
		});
	}
	
	// Clear all sessions
	function clearHistory() {
		if (confirm('Er du sikker på, at du vil slette al historik?')) {
			localStorage.removeItem('sleepSessions');
			sessions = [];
		}
	}
	
	// Toggle history visibility
	function toggleHistory() {
		showHistory = !showHistory;
		if (showHistory) {
			loadSessions();
		}
	}
	
	// Listen for storage changes
	function handleStorageChange() {
		loadSessions();
	}
	
	// React to session updates via refreshKey
	let lastRefreshKey = 0;
	
	// Watch for refreshKey changes using $effect
	$effect(() => {
		if (refreshKey > lastRefreshKey) {
			lastRefreshKey = refreshKey;
			loadSessions();
		}
	});
	
	onMount(() => {
		loadSessions();
	});
</script>

<svelte:window on:storage={handleStorageChange} />

<div class="space-y-4">
	<!-- Toggle Button -->
	<button
		onclick={toggleHistory}
		class="w-full py-3 px-4 rounded-lg font-medium transition-colors duration-200
			{isDarkMode 
				? 'bg-slate-700 hover:bg-slate-600 text-white' 
				: 'bg-yellow-200 hover:bg-yellow-300 text-slate-800'
			}"
	>
		{showHistory ? 'Skjul historik' : 'Vis historik'} ({sessions.length})
	</button>
	
	<!-- History List -->
	{#if showHistory}
		<div class="space-y-2 max-h-64 overflow-y-auto">
			{#if sessions.length > 0}
				{#each sessions as session (session.id)}
					<div class="p-3 rounded-lg {isDarkMode ? 'bg-slate-800' : 'bg-white'} shadow-sm">
						<div class="flex justify-between items-center">
							<div>
								<div class="font-medium text-lg">
									{formatTime(session.duration)}
								</div>
								<div class="text-sm {isDarkMode ? 'text-slate-400' : 'text-slate-500'}">
									{formatDate(session.date)}
								</div>
							</div>
							<div class="text-2xl">
								{#if session.duration < 30 * 60 * 1000}
									😌
								{:else if session.duration < 60 * 60 * 1000}
									😴
								{:else}
									💤
								{/if}
							</div>
						</div>
					</div>
				{/each}
				
				<!-- Clear Button -->
				<button
					onclick={clearHistory}
					class="w-full py-2 px-4 rounded-lg text-sm font-medium transition-colors duration-200
						{isDarkMode 
							? 'bg-red-600 hover:bg-red-700 text-white' 
							: 'bg-red-100 hover:bg-red-200 text-red-800'
						}"
				>
					Ryd historik
				</button>
			{:else}
				<div class="text-center py-8 {isDarkMode ? 'text-slate-400' : 'text-slate-500'}">
					Ingen sessioner endnu
				</div>
			{/if}
		</div>
	{/if}
</div>
