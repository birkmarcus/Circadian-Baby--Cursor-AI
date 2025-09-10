<script lang="ts">
	import { createEventDispatcher } from 'svelte';
	
	const dispatch = createEventDispatcher();
	
	// Timer state
	let isRunning = $state(false);
	let startTime = $state<number | null>(null);
	let currentTime = $state(0);
	let intervalId = $state<number | null>(null);
	
	// Constants for sleep cycle
	const BASE_CYCLE = 45 * 60 * 1000; // 45 minutes in milliseconds
	
	// Format time for display
	function formatTime(ms: number): string {
		const totalSeconds = Math.floor(ms / 1000);
		const minutes = Math.floor(totalSeconds / 60);
		const seconds = totalSeconds % 60;
		return `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;
	}
	
	
	// Handle toggle switch
	function handleToggle() {
		if (!isRunning) {
			startTimer();
		} else {
			stopTimer();
		}
	}
	
	// Start timer
	function startTimer() {
		if (!isRunning) {
			startTime = Date.now();
			isRunning = true;
			dispatch('theme-toggle', true);
			
			intervalId = setInterval(() => {
				if (startTime) {
					currentTime = Date.now() - startTime;
					// Dispatch timer update for SkyWheel
					dispatch('timer-update', { currentTime, isRunning });
				}
			}, 100);
		}
	}
	
	// Stop timer
	function stopTimer() {
		if (isRunning) {
			// Clear interval first
			if (intervalId) {
				clearInterval(intervalId);
				intervalId = null;
			}
			
			// Save session to localStorage before resetting
			if (startTime && currentTime > 0) {
				saveSession();
			}
			
			// Reset all state
			isRunning = false;
			startTime = null;
			currentTime = 0;
			
			// Dispatch timer update for SkyWheel
			dispatch('timer-update', { currentTime, isRunning });
			
			// Dispatch theme change
			dispatch('theme-toggle', false);
		}
	}
	
	// Save session to localStorage
	function saveSession() {
		const sessions = JSON.parse(localStorage.getItem('sleepSessions') || '[]');
		const newSession = {
			id: Date.now(),
			startTime: startTime,
			duration: currentTime,
			endTime: Date.now(),
			date: new Date().toISOString()
		};
		
		sessions.push(newSession);
		localStorage.setItem('sleepSessions', JSON.stringify(sessions));
		
		// Dispatch event to update other components
		dispatch('session-saved', newSession);
	}
</script>

<div class="text-center">
	<!-- Timer Display -->
	<div class="mb-8">
		<div class="text-6xl font-mono font-bold {isRunning ? 'text-blue-300' : 'text-yellow-600'}">
			{formatTime(currentTime)}
		</div>
	</div>
	
		<!-- Toggle Switch -->
		<div class="flex flex-col items-center space-y-4">
			<!-- Custom Toggle Switch -->
			<div
				class="relative w-32 h-16 bg-gray-300 dark:bg-gray-600 rounded-full cursor-pointer shadow-lg hover:shadow-xl transition-all duration-200 flex items-center {isRunning ? 'dark:bg-slate-600' : 'bg-gray-300 dark:bg-gray-600'}"
				role="button"
				tabindex="0"
				onclick={handleToggle}
				onkeydown={(e) => e.key === 'Enter' || e.key === ' ' ? handleToggle() : null}
			>
				<!-- Moving Circle with Emoji -->
				<div class="absolute top-1 left-1 h-14 w-14 rounded-full shadow-md transition-all duration-200 flex items-center justify-center {isRunning ? 'translate-x-16' : 'translate-x-0'}" style="background-color: #333333;">
					<span class="text-5xl">{isRunning ? '😴' : '👶'}</span>
				</div>
			</div>
		
		<!-- Status Text -->
		<div class="text-lg font-medium text-center">
			<div class="text-sm text-gray-500 dark:text-gray-400">
				{isRunning ? 'Baby sover...' : 'Baby er vågen'}
			</div>
		</div>
	</div>
</div>
