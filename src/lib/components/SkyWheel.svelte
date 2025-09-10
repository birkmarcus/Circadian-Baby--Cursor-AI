<script lang="ts">
	import { createEventDispatcher } from 'svelte';
	
	const dispatch = createEventDispatcher();
	
	// Props
	let { isDarkMode = false, refreshKey = 0, currentTime = 0, isRunning = false } = $props();
	
	// State - using props instead of local state
	
	// Constants for sleep cycle
	const BASE_CYCLE = 45 * 60 * 1000; // 45 minutes in milliseconds
	
	// Calculate rotation based on timer state
	function getRotation(): number {
		if (!isRunning) {
			return 0; // Sol øverst når timer er deaktiveret
		}
		
		// Måne øverst når timer er aktiveret
		return 180; // 180° rotation til måne
	}
	
	
</script>

<div class="sky-wrapper">
	<!-- Sky mask with rotation -->
	<div 
		class="sky-mask"
		style="--rot: {getRotation()}deg;"
	>
		<!-- Anchor point that rotates -->
		<div class="anchor {(isRunning && currentTime < 1000) || (!isRunning && currentTime > 0) ? 'initial-rotation' : ''}" style="transform: rotate({getRotation()}deg);">
			<!-- Two icons: sol og måne -->
			<span class="icon icon-sun" aria-hidden="true">🌞</span>
			<span class="icon icon-moon" aria-hidden="true">🌚</span>
		</div>
	</div>
</div>

<style>
	/* Justér størrelser og timings hér */
	:root {
		--anchor-size: 300px;          /* 50% større: 200px -> 300px */
		--duration-fast: 800ms;        /* Langsommere animation når timeren aktiveres: 300ms -> 800ms */
		--duration-slow: 2000ms;       /* Langsom animation når timeren kører */
		--easing: cubic-bezier(.2,.7,.2,1);
	}

	.sky-wrapper {
		display: inline-block;
		font-family: system-ui, -apple-system, Segoe UI, Roboto, Inter, sans-serif;
	}

	/* MASKEN: halvt så høj som anchor, så "horisonten" klipper */
	.sky-mask {
		--half: calc(var(--anchor-size) / 2);
		width: var(--anchor-size);
		height: var(--half);
		display: block;
		position: relative;
		overflow: hidden;
		background: transparent;
	}

	/* ANCHOR POINT: dobbelt højde, roterer omkring sit center */
	.anchor {
		width: 100%;
		height: calc(var(--anchor-size));
		position: absolute;
		left: 0;
		top: 0; /* centrer anchor i maskens højde */
		transform-origin: 50% 50%;
		transition: transform var(--duration-slow) var(--easing);
	}
	
	/* Hurtig animation når timeren starter/stopper */
	.anchor.initial-rotation {
		transition: transform var(--duration-fast) var(--easing);
	}

	/* Icons positioned around the circle */
	.icon {
		position: absolute;
		font-size: calc(var(--anchor-size) * 0.4); /* Større: 0.25 -> 0.4 */
		line-height: 1;
		transition:
			transform var(--duration-slow) var(--easing),
			opacity var(--duration-slow) var(--easing),
			filter var(--duration-slow) var(--easing);
	}

	/* Position sol øverst (0°) og måne nederst (180°) */
	.icon-sun {
		top: 0;
		left: 50%;
		transform: translateX(-50%) rotate(0deg);
	}

	.icon-moon {
		bottom: 0;
		left: 50%;
		transform: translateX(-50%) rotate(180deg);
	}
</style>
