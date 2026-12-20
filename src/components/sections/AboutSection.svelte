<script lang="ts">
	import { animate, hover, inView, stagger } from 'motion';
	import { onMount } from 'svelte';

	const text =
		'Начал карьеру в 2022 году, с тех пор попробовал многое и влюбился во frontend. Хотя мой основной фокус по-прежнему веб-разработка, я уже поработал с Rust и многими другими технологиями. Всегда рад находить [новые возможности] и расширять свои знания.';

	const highlights = new Set(['2022', 'frontend']);
	const plainText = text.replace(/[\[\]]/g, '');
	const technologies = [
		{ name: 'TypeScript', icon: '/ts.svg' },
		{ name: 'JavaScript', icon: '/js.svg' },
		{ name: 'React', icon: '/react.svg' },
		{ name: 'Python', icon: '/python.svg' },
		{ name: 'Rust', icon: '/rust.svg' },
		{ name: 'Svelte', icon: '/svelte.svg' },
		{ name: 'Tailwind CSS', icon: '/tailwindcss.svg' },
		{ name: 'Django REST Framework', icon: '/drf.svg' },
		{ name: 'PocketBase', icon: '/pocketbase.svg' },
		{ name: 'SQLite', icon: '/sqlite.svg' }
	];

	const toToken = (raw: string) => ({
		raw,
		highlight: highlights.has(raw.toLowerCase().replace(/[^\p{L}\p{N}]/gu, ''))
	});

	// every item is a group of words; "[...]" parts get an underline
	const items = text
		.split(/(\[[^\]]+\])/)
		.filter(Boolean)
		.flatMap((part) => {
			const isPhrase = part.startsWith('[');
			const words = (isPhrase ? part.slice(1, -1) : part).split(' ').filter(Boolean).map(toToken);
			return isPhrase
				? [{ underline: true, words }]
				: words.map((w) => ({ underline: false, words: [w] }));
		});

	onMount(() => {
		const aboutText = document.querySelector('#about-text');
		const wordEls = document.querySelectorAll('#about-text .word');
		const underlines = document.querySelectorAll('.wavy-underline');
		const techLogos = document.querySelectorAll('.tech-logo');
		const logoHeading = document.querySelector('#logo-heading');

		if (!aboutText || !wordEls.length || !techLogos.length || !logoHeading) return;

		const stopAbout = inView(
			aboutText,
			() => {
				animate(
					wordEls,
					{ opacity: [0, 1] },
					{ ease: 'easeOut', delay: stagger(0.03), duration: 1 }
				);

				// wipe the underline in from the left once the words are in
				animate(
					underlines,
					{ opacity: [0, 1], clipPath: ['inset(0 100% 0 0)', 'inset(0 0% 0 0)'] },
					{ ease: 'easeOut', duration: 0.8, delay: wordEls.length * 0.03 + 0.2 }
				);
			},
			{ amount: 0.5 }
		);

		const stopLogos = inView(
			'#tech-logo-list',
			() => {
				animate(
					logoHeading,
					{ x: ['-10%', 0], opacity: [0, 1] },
					{ type: 'spring', duration: 1.5 }
				);
				animate(
					techLogos,
					{ opacity: [0, 1] },
					{ ease: 'easeOut', delay: stagger(0.06), duration: 1 }
				);
			},
			{ amount: 0.5 }
		);

		const stopHover = hover('.tech-logo', (el) => {
			animate(el, { scale: 1.2 }, { type: 'spring', duration: 0.35 });
			return () => {
				animate(el, { scale: 1 }, { ease: 'easeOut', duration: 0.2 });
			};
		});

		return () => {
			stopAbout();
			stopLogos();
			stopHover();
		};
	});
</script>

<!-- <script lang="ts"> -->
<!-- 	import { animate, hover, inView, stagger } from 'motion'; -->
<!-- 	import { onMount } from 'svelte'; -->
<!---->
<!-- 	const text = -->
<!-- 		'Started career in 2022, since then tried and fell in love with frontend. Although my primary focus still is web development, I have dipped my toes into Rust and many more technologies. I always look forward towards discovering new opportunities and expanding my knowledge.'; -->
<!-- 	const highlights = new Set(['2022', 'frontend', 'web', 'development']); -->
<!---->
<!-- 	const words = text.split(' ').map((raw) => ({ -->
<!-- 		raw, -->
<!-- 		highlight: highlights.has(raw.toLowerCase().replace(/[^\p{L}\p{N}]/gu, '')) -->
<!-- 	})); -->
<!---->
<!-- 	onMount(() => { -->
<!-- 		const aboutText = document.querySelector('#about-text'); -->
<!-- 		const wordEls = document.querySelectorAll('#about-text .word'); -->
<!-- 		const techLogos = document.querySelectorAll('.tech-logo'); -->
<!-- 		const logoHeading = document.querySelector('#logo-heading'); -->
<!---->
<!-- 		if (!aboutText || !wordEls.length || !techLogos.length || !logoHeading) return; -->
<!---->
<!-- 		const stopAbout = inView( -->
<!-- 			aboutText, -->
<!-- 			() => { -->
<!-- 				animate( -->
<!-- 					wordEls, -->
<!-- 					{ opacity: [0, 1] }, -->
<!-- 					{ ease: 'easeOut', delay: stagger(0.03), duration: 1 } -->
<!-- 				); -->
<!-- 			}, -->
<!-- 			{ amount: 0.5 } -->
<!-- 		); -->
<!---->
<!---->
<!-- 		return () => { -->
<!-- 			stopAbout(); -->
<!-- 			stopLogos(); -->
<!-- 			stopHover(); -->
<!-- 		}; -->
<!-- 	}); -->
<!-- </script> -->

<section
	id="about"
	class="flex h-screen w-full flex-col overflow-hidden px-2.5 py-3.5 font-stretch-150%"
>
	<p
		id="about-text"
		aria-label={plainText}
		class="xs:text-xl flex flex-wrap gap-x-[0.3em] text-sm font-extrabold sm:text-4xl lg:text-5xl 2xl:text-6xl"
	>
		{#each items as { words, underline }}
			<span class="relative inline-flex gap-x-[0.3em]" aria-hidden="true">
				{#each words as { raw, highlight }}
					<span
						class={`word opacity-0 ${highlight ? 'tracking-tighter text-indigo-500 uppercase' : ''}`}
						>{raw}</span
					>
				{/each}
				{#if underline}
					<span
						class="wavy-underline shadow-wavy-dash-container pointer-events-none absolute inset-x-0 -bottom-[0.2em] flex justify-center overflow-clip pt-5 opacity-0 md:-bottom-[0.3em]"
					>
						{#each Array(30) as _}
							<img src="/wavy-dash.svg" alt="" class="animate-marquee w-[0.5em] shrink-0" />
						{/each}
					</span>
				{/if}
			</span>
		{/each}
	</p>
	<h1 id="logo-heading" class="mt-5 text-3xl">Стек:</h1>
	<ul
		id="tech-logo-list"
		aria-label="Technologies and languages"
		class="mt-3 flex flex-wrap gap-2 md:gap-5 lg:gap-8"
	>
		{#each technologies as { name, icon }}
			<li>
				<img
					loading="lazy"
					src={icon}
					alt={name}
					class="tech-logo h-16 w-16 rounded-lg object-contain opacity-0 sm:h-20 sm:w-20 md:h-24 md:w-24"
				/>
			</li>
		{/each}
	</ul>
	<p class="mt-3 text-sm text-zinc-500 sm:text-base">
		Также: React Native (Expo), Next.js, MUI, Three.js, React Query, Flask, REST API, Git, Docker,
		GitHub Actions, Vite и Vercel.
	</p>
</section>
