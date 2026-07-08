<script lang="ts">
	import { 
		foods, hobbies, music, spiritAnimals, redFlags, greenFlags, vibes, 
		favoritePlaces, movieGenres, pastLives, superpowers, weapons, trollLoadingTexts 
	} from '$lib/data';
	import { fly } from 'svelte/transition';

	let nameInput = $state('');
	let isLoading = $state(false);
	let loadingText = $state('');
	let result = $state<{
		name: string;
		food: string;
		hobby: string;
		music: string;
		spiritAnimal: string;
		redFlag: string;
		greenFlag: string;
		vibe: string;
		place: string;
		movie: string;
		pastLife: string;
		superpower: string;
		weapon: string;
		bebanKeluarga: number;
		kapasitasOverthinking: number;
		peluangMenikah: number;
	} | null>(null);

	// Pure utility function for hashing string to integer
	function hashName(name: string): number {
		let hash = 0;
		const lowerName = name.trim().toLowerCase();
		if (lowerName.length === 0) return hash;
		for (let i = 0; i < lowerName.length; i++) {
			const char = lowerName.charCodeAt(i);
			hash = (hash << 5) - hash + char;
			hash = hash & hash; // Convert to 32bit integer
		}
		return Math.abs(hash);
	}

	function predict(e?: Event) {
		if (e) e.preventDefault();
		if (!nameInput.trim()) return;

		isLoading = true;
		result = null;
		
		let step = 0;
		loadingText = trollLoadingTexts[0];

		const interval = setInterval(() => {
			step++;
			if (step < trollLoadingTexts.length) {
				loadingText = trollLoadingTexts[step];
			}
		}, 500);

		setTimeout(() => {
			clearInterval(interval);
			const seed = hashName(nameInput);
			
			result = {
				name: nameInput,
				food: foods[seed % foods.length],
				hobby: hobbies[seed % hobbies.length],
				music: music[seed % music.length],
				spiritAnimal: spiritAnimals[seed % spiritAnimals.length],
				redFlag: redFlags[seed % redFlags.length],
				greenFlag: greenFlags[seed % greenFlags.length],
				vibe: vibes[seed % vibes.length],
				place: favoritePlaces[seed % favoritePlaces.length],
				movie: movieGenres[seed % movieGenres.length],
				pastLife: pastLives[seed % pastLives.length],
				superpower: superpowers[seed % superpowers.length],
				weapon: weapons[seed % weapons.length],
				bebanKeluarga: seed % 101, // 0 - 100
				kapasitasOverthinking: (seed * 7) % 101, // 0 - 100
				peluangMenikah: (seed * 13) % 101, // 0 - 100
			};
			isLoading = false;
		}, 2000);
	}
</script>

<svelte:head>
	<title>Personality Predictor ✨</title>
</svelte:head>

<div class="min-h-screen bg-slate-50 flex items-center justify-center p-4 sm:p-6 md:p-8 font-sans text-slate-900">
	<div class="max-w-4xl w-full">
		
		<!-- Header Area -->
		<div class="text-center mb-8">
			<h1 class="text-3xl sm:text-5xl font-extrabold tracking-tight mb-3 text-slate-900">
				✨ Personality Predictor
			</h1>
			<p class="text-base sm:text-lg text-slate-500 font-medium">
				Masukkan nama kamu dan temukan jati diri yang sebenarnya (kalau berani).
			</p>
		</div>

		<!-- Input Area -->
		<div class="bg-white rounded-3xl shadow-sm border border-slate-200 p-6 sm:p-8 mb-8">
			<form onsubmit={predict} class="flex flex-col sm:flex-row gap-4">
				<input
					type="text"
					bind:value={nameInput}
					placeholder="Ketik namamu di sini..."
					class="flex-1 px-6 py-4 rounded-2xl bg-slate-100 border-2 border-transparent text-slate-900 placeholder-slate-400 focus:outline-none focus:border-indigo-500 focus:bg-white transition-all text-lg font-medium"
					required
					disabled={isLoading}
				/>
				<button
					type="submit"
					disabled={isLoading || !nameInput.trim()}
					class="px-8 py-4 rounded-2xl bg-indigo-600 text-white font-bold text-lg hover:bg-indigo-700 hover:shadow-lg active:scale-95 transition-all disabled:opacity-50 disabled:active:scale-100 flex justify-center items-center gap-3 sm:w-auto w-full"
				>
					{#if isLoading}
						<svg class="animate-spin h-5 w-5 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
							<circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
							<path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
						</svg>
						Memproses...
					{:else}
						🔮 Prediksi
					{/if}
				</button>
			</form>
		</div>

		<!-- Loading Area (Hacker Troll) -->
		{#if isLoading}
			<div class="bg-slate-900 rounded-3xl shadow-xl border border-slate-700 p-8 sm:p-12 text-center animate-pulse">
				<div class="text-green-400 font-mono text-lg sm:text-xl font-bold tracking-wide">
					> {loadingText}
				</div>
				<div class="mt-4 flex justify-center space-x-2">
					<div class="w-3 h-3 bg-green-500 rounded-full animate-bounce" style="animation-delay: 0s"></div>
					<div class="w-3 h-3 bg-green-500 rounded-full animate-bounce" style="animation-delay: 0.2s"></div>
					<div class="w-3 h-3 bg-green-500 rounded-full animate-bounce" style="animation-delay: 0.4s"></div>
				</div>
			</div>
		{/if}

		<!-- Result Area -->
		{#if result && !isLoading}
			<div in:fly={{ y: 30, duration: 500, delay: 100 }} class="bg-white rounded-3xl shadow-xl border border-slate-200 p-6 sm:p-8 overflow-hidden relative">
				<!-- Cheerful decorative circles (Minimalist) -->
				<div class="absolute top-0 right-0 w-32 h-32 bg-amber-300 rounded-bl-full -mr-16 -mt-16 opacity-20"></div>
				<div class="absolute bottom-0 left-0 w-32 h-32 bg-indigo-300 rounded-tr-full -ml-16 -mb-16 opacity-20"></div>
				
				<div class="relative z-10">
					<h2 class="text-2xl sm:text-3xl font-extrabold text-center mb-8 text-slate-800">
						Data Fakta untuk <span class="text-indigo-600 underline decoration-wavy decoration-indigo-300 underline-offset-4">{result.name}</span>
					</h2>
					
					<!-- Combined Result Grid -->
					<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 mb-8">
						<div class="p-4 rounded-2xl bg-slate-50 border border-slate-100 hover:border-indigo-300 hover:shadow-sm transition-all group">
							<div class="text-xs text-slate-500 font-bold uppercase tracking-wider mb-2 flex items-center gap-2"><span class="text-lg group-hover:scale-110 transition-transform">🍜</span> Comfort Food</div>
							<div class="font-bold text-slate-800 text-base">{result.food}</div>
						</div>
						
						<div class="p-4 rounded-2xl bg-slate-50 border border-slate-100 hover:border-emerald-300 hover:shadow-sm transition-all group">
							<div class="text-xs text-slate-500 font-bold uppercase tracking-wider mb-2 flex items-center gap-2"><span class="text-lg group-hover:scale-110 transition-transform">🎮</span> Hobi Favorit</div>
							<div class="font-bold text-slate-800 text-base">{result.hobby}</div>
						</div>
						
						<div class="p-4 rounded-2xl bg-slate-50 border border-slate-100 hover:border-pink-300 hover:shadow-sm transition-all group">
							<div class="text-xs text-slate-500 font-bold uppercase tracking-wider mb-2 flex items-center gap-2"><span class="text-lg group-hover:scale-110 transition-transform">🎧</span> Genre Musik</div>
							<div class="font-bold text-slate-800 text-base">{result.music}</div>
						</div>
						
						<div class="p-4 rounded-2xl bg-slate-50 border border-slate-100 hover:border-amber-300 hover:shadow-sm transition-all group">
							<div class="text-xs text-slate-500 font-bold uppercase tracking-wider mb-2 flex items-center gap-2"><span class="text-lg group-hover:scale-110 transition-transform">🐾</span> Spirit Animal</div>
							<div class="font-bold text-slate-800 text-base">{result.spiritAnimal}</div>
						</div>
						
						<div class="p-4 rounded-2xl bg-slate-50 border border-slate-100 hover:border-red-300 hover:shadow-sm transition-all group">
							<div class="text-xs text-slate-500 font-bold uppercase tracking-wider mb-2 flex items-center gap-2"><span class="text-lg group-hover:scale-110 transition-transform">🚩</span> Red Flag</div>
							<div class="font-bold text-slate-800 text-base">{result.redFlag}</div>
						</div>
						
						<div class="p-4 rounded-2xl bg-slate-50 border border-slate-100 hover:border-teal-300 hover:shadow-sm transition-all group">
							<div class="text-xs text-slate-500 font-bold uppercase tracking-wider mb-2 flex items-center gap-2"><span class="text-lg group-hover:scale-110 transition-transform">✅</span> Green Flag</div>
							<div class="font-bold text-slate-800 text-base">{result.greenFlag}</div>
						</div>

						<div class="p-4 rounded-2xl bg-slate-50 border border-slate-100 hover:border-sky-300 hover:shadow-sm transition-all group">
							<div class="text-xs text-slate-500 font-bold uppercase tracking-wider mb-2 flex items-center gap-2"><span class="text-lg group-hover:scale-110 transition-transform">📍</span> Tempat Favorit</div>
							<div class="font-bold text-slate-800 text-base">{result.place}</div>
						</div>

						<div class="p-4 rounded-2xl bg-slate-50 border border-slate-100 hover:border-purple-300 hover:shadow-sm transition-all group">
							<div class="text-xs text-slate-500 font-bold uppercase tracking-wider mb-2 flex items-center gap-2"><span class="text-lg group-hover:scale-110 transition-transform">🍿</span> Genre Film</div>
							<div class="font-bold text-slate-800 text-base">{result.movie}</div>
						</div>
						
						<div class="p-4 rounded-2xl bg-slate-50 border border-slate-100 hover:border-fuchsia-300 hover:shadow-sm transition-all group">
							<div class="text-xs text-slate-500 font-bold uppercase tracking-wider mb-2 flex items-center gap-2"><span class="text-lg group-hover:scale-110 transition-transform">👻</span> Kehidupan Masa Lalu</div>
							<div class="font-bold text-slate-800 text-base">{result.pastLife}</div>
						</div>
						
						<div class="p-4 rounded-2xl bg-slate-50 border border-slate-100 hover:border-yellow-300 hover:shadow-sm transition-all group lg:col-span-1 sm:col-span-2">
							<div class="text-xs text-slate-500 font-bold uppercase tracking-wider mb-2 flex items-center gap-2"><span class="text-lg group-hover:scale-110 transition-transform">⚡</span> Superpower</div>
							<div class="font-bold text-slate-800 text-base">{result.superpower}</div>
						</div>
						
						<div class="p-4 rounded-2xl bg-slate-50 border border-slate-100 hover:border-orange-300 hover:shadow-sm transition-all group lg:col-span-2 sm:col-span-2">
							<div class="text-xs text-slate-500 font-bold uppercase tracking-wider mb-2 flex items-center gap-2"><span class="text-lg group-hover:scale-110 transition-transform">🗡️</span> Senjata Andalan</div>
							<div class="font-bold text-slate-800 text-base">{result.weapon}</div>
						</div>
					</div>

					<!-- Vibe Check (Full Width) -->
					<div class="mb-8 bg-indigo-50 border-2 border-indigo-100 p-6 rounded-2xl text-center transform hover:scale-[1.01] transition-transform">
						<div class="text-sm text-indigo-500 font-bold mb-2 uppercase tracking-widest flex justify-center items-center gap-2">🌟 Aura Vibe Keseluruhan 🌟</div>
						<div class="text-2xl sm:text-3xl font-black text-indigo-700">{result.vibe}</div>
					</div>

					<!-- Fake Statistics Progress Bars -->
					<div class="space-y-6 bg-slate-50 p-6 rounded-2xl border border-slate-100 mb-8">
						<h3 class="text-center font-bold text-slate-700 uppercase tracking-widest text-sm mb-4">Statistik Kepribadian</h3>
						
						<div>
							<div class="flex justify-between items-center mb-2">
								<span class="text-sm font-bold text-slate-600 flex items-center gap-2">🏋️ Kadar Beban Keluarga</span>
								<span class="text-sm font-black text-rose-600">{result.bebanKeluarga}%</span>
							</div>
							<div class="w-full bg-gray-200 rounded-full h-4 overflow-hidden">
								<div class="bg-rose-500 h-4 rounded-full transition-all duration-1000 ease-out" style="width: {result.bebanKeluarga}%"></div>
							</div>
						</div>
						
						<div>
							<div class="flex justify-between items-center mb-2">
								<span class="text-sm font-bold text-slate-600 flex items-center gap-2">🌀 Kapasitas Overthinking</span>
								<span class="text-sm font-black text-indigo-600">{result.kapasitasOverthinking}%</span>
							</div>
							<div class="w-full bg-gray-200 rounded-full h-4 overflow-hidden">
								<div class="bg-indigo-500 h-4 rounded-full transition-all duration-1000 ease-out" style="width: {result.kapasitasOverthinking}%"></div>
							</div>
						</div>
						
						<div>
							<div class="flex justify-between items-center mb-2">
								<span class="text-sm font-bold text-slate-600 flex items-center gap-2">💍 Peluang Menikah sama Bias</span>
								<span class="text-sm font-black text-teal-600">{result.peluangMenikah}%</span>
							</div>
							<div class="w-full bg-gray-200 rounded-full h-4 overflow-hidden">
								<div class="bg-teal-500 h-4 rounded-full transition-all duration-1000 ease-out" style="width: {result.peluangMenikah}%"></div>
							</div>
						</div>
					</div>
					
					<!-- Troll Button -->
					<div class="text-center mt-6">
						<button 
							onclick={() => predict()} 
							class="px-6 py-3 rounded-xl bg-red-100 text-red-600 font-bold hover:bg-red-200 active:scale-95 transition-all shadow-sm border border-red-200"
						>
							Gak Terima Hasilnya! Coba Lagi 😡
						</button>
						<p class="text-xs text-slate-400 mt-3 font-medium">*Hasil prediksi tidak dapat diganggu gugat oleh hukum alam manapun.</p>
					</div>
				</div>
			</div>
		{/if}
	</div>
</div>
