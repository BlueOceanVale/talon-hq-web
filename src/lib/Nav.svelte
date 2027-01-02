<script lang="ts">
	import hbg from '$lib/assets/newuntitled_half_opacity.webp';
	import { base } from '$app/paths';
	import {
		LayoutGridCircles,
		FolderGit2,
		BookOpen,
		Terminal,
		Mail,
		Sparkles,
		Compass,
		TruckElectric
	} from '@lucide/svelte';

	const navDeck = [
		{ name: 'Projects', href: `${base}/projects`, icon: FolderGit2 },
		{ name: 'Blog', href: `${base}/blog`, icon: BookOpen },
		{ name: 'Stack', href: `${base}/stack`, icon: Terminal },
		{ name: 'Explore', href: `${base}/explore`, icon: Compass },
		{ name: 'Showcase', href: `${base}/showcase`, icon: Sparkles },
		{ name: 'Contact', href: `${base}/contact`, icon: Mail }
	];
	let deckOpen = $state(false);
	function handleclick() {
		deckOpen = !deckOpen;
	}
</script>

<!--Nav-->
<section
	class="relative z-50 flex w-full flex-row items-center justify-between bg-cover pb-2"
	style="background-image: url('{hbg}');"
>
	<a href="{base}/" class="mt-2 ml-8 text-lg">Ocean</a>

	<div class="mt-2 mr-4 flex gap-4 text-lg">
		<a href="{base}/">Home</a>
		<a href="{base}/about">About</a>
		<a href="{base}/work">Work</a>
		<div class="relative flex items-center">
			<button
				type="button"
				aria-expanded={deckOpen}
				aria-label="Open navigation menu"
				class="group cursor-pointer p-1"
				onclick={() => (deckOpen = !deckOpen)}
			>
				<LayoutGridCircles class="size-6 transition-transform duration-200 group-hover:scale-110" />
			</button>

			{#if deckOpen}
				<ul
					class="absolute top-full right-0 z-50 mt-2 w-48 rounded-xl border border-slate-200 bg-white p-2 shadow-lg"
				>
					{#each navDeck as item}
						{@const Icon = item.icon}
						<li>
							<a
								href={item.href}
								class="flex items-center gap-3 rounded-lg px-3 py-2 text-base text-slate-700 transition-colors hover:bg-slate-100"
							>
								<Icon class="size-4 text-cyan-600" />
								<span>{item.name}</span>
							</a>
						</li>
					{/each}
				</ul>
			{/if}
		</div>
	</div>
</section>

<hr class="border-0 border-t border-slate-400 shadow-[2px_2px_5px_rgba(0,0,0,0.08)]" />
