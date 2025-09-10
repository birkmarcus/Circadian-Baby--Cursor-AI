<script lang="ts">
	import { onMount } from 'svelte';
	
	// Props
	let { isDarkMode = false, refreshKey = 0 } = $props();
	
	// State
	let currentEmoji = $state('😌');
	let averageSleep = $state(0);
	let sessions = $state<any[]>([]);
	
	// Constants
	const BASE_CYCLE = 45 * 60 * 1000; // 45 minutes in milliseconds
	
	// Load sessions from localStorage
	function loadSessions() {
		const stored = localStorage.getItem('sleepSessions');
		if (stored) {
			sessions = JSON.parse(stored);
			calculateAverage();
		}
	}
	
	// Calculate average sleep time with cycle normalization
	function calculateAverage() {
		if (sessions.length === 0) {
			averageSleep = 0;
			return;
		}
		
		const normalizedSessions = sessions.map(session => normalizeSession(session.duration));
		const sum = normalizedSessions.reduce((a, b) => a + b, 0);
		averageSleep = sum / normalizedSessions.length;
	}
	
	// Normalize session duration based on sleep cycles
	function normalizeSession(duration: number): number {
		const cycles = Math.round(duration / BASE_CYCLE);
		if (cycles < 1) return duration;
		return duration / cycles;
	}
	
	// Update emoji based on current session and average
	function updateEmoji(currentDuration: number) {
		if (currentDuration === 0) {
			currentEmoji = '😌'; // Stille - tæt på vågnetid
			return;
		}
		
		const normalizedCurrent = normalizeSession(currentDuration);
		const cycleProgress = (normalizedCurrent % BASE_CYCLE) / BASE_CYCLE;
		
		if (cycleProgress < 0.3) {
			currentEmoji = '😌'; // Stille - tæt på vågnetid
		} else if (cycleProgress < 0.7) {
			currentEmoji = '😴'; // Sover
		} else {
			currentEmoji = '💤'; // Sover tungt
		}
	}
	
	// Format time for display
	function formatTime(ms: number): string {
		const minutes = Math.floor(ms / (1000 * 60));
		return `${minutes} min`;
	}
	
	// Listen for session updates
	function handleSessionSaved(event: CustomEvent) {
		loadSessions();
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

<div class="text-center space-y-4">
	<!-- Current Emoji -->
	<div class="text-8xl mb-4">
		{currentEmoji}
	</div>
	
	<!-- Average Sleep Time -->
	{#if averageSleep > 0}
		<div class="text-lg {isDarkMode ? 'text-slate-300' : 'text-slate-600'}">
			Gennemsnitlig søvntid: {formatTime(averageSleep)}
		</div>
	{:else}
		<div class="text-lg {isDarkMode ? 'text-slate-300' : 'text-slate-600'}">
			Ingen data endnu
		</div>
	{/if}
	
	<!-- Session Count -->
	{#if sessions.length > 0}
		<div class="text-sm {isDarkMode ? 'text-slate-400' : 'text-slate-500'}">
			{sessions.length} session{sessions.length !== 1 ? 'er' : ''} registreret
		</div>
	{/if}
</div>
