<script lang="ts">
	import { animate, hover, inView, stagger } from 'motion';
	import { onMount } from 'svelte';

	const text =
		'Начал карьеру в 2022 году, с тех пор попробовал многое и влюбился во frontend. Хотя мой основной фокус по-прежнему веб-разработка, я уже поработал с Rust и многими другими технологиями. Всегда рад находить [новые возможности] и расширять свои знания.';

	const highlights = new Set(['2022', 'frontend']);
	const plainText = text.replace(/[\[\]]/g, '');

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
	<ul id="tech-logo-list" class="">
		<img
			loading="lazy"
			src="/js.svg"
			alt="JavaScript"
			class="tech-logo xs:w-18 w-14 rounded-lg opacity-0 sm:w-24 md:w-28 lg:w-32 xl:w-28 2xl:w-32"
		/>
	</ul>
</section>
