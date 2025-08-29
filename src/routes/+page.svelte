<script lang='ts'>
  import { m } from '$lib/paraglide/messages.js'
  import { getLocale, setLocale } from '$lib/paraglide/runtime'
  import { onMount } from 'svelte'

  let currentTime = new Date()
  let isDarkMode = false
  let currentLocale = getLocale()

  // Available locales
  const availableLocales = ['en', 'ru', 'da', 'ko']
  const localeNames = {
    en: 'EN',
    ru: 'RU',
    da: 'DA',
    ko: 'KO',
  }

  onMount(() => {
    const interval = setInterval(() => {
      currentTime = new Date()
    }, 1000)

    return () => clearInterval(interval)
  })

  function toggleDarkMode() {
    isDarkMode = !isDarkMode
    if (isDarkMode) {
      document.documentElement.classList.add('dark')
    }
    else {
      document.documentElement.classList.remove('dark')
    }
  }

  function switchToNextLocale() {
    const currentIndex = availableLocales.indexOf(currentLocale)
    const nextIndex = (currentIndex + 1) % availableLocales.length
    const nextLocale = availableLocales[nextIndex]
    setLocale(nextLocale)
    currentLocale = nextLocale
  }
</script>

<svelte:head>
  <title>Velte - Modern SvelteKit Starter</title>
  <meta name='description' content='A modern SvelteKit starter with TailwindCSS, TypeScript, ESLint, and i18n (Paraglide)' />
</svelte:head>

<div class='justify-evenly flex flex-col min-h-screen bg-white dark:bg-zinc-800 transition-colors duration-300'>
  <header class=''>
    <div class='max-w-4xl mx-auto px-6 py-4'>
      <div class='flex justify-between items-center'>
        <div class='flex items-center space-x-3'>
          <h1 class='text-xl font-semibold text-zinc-900 dark:text-white'>
            Velte
          </h1>
        </div>

        <div class='flex items-center space-x-3'>
          <!-- Language Switcher -->
          <div class='flex bg-zinc-100 dark:bg-zinc-800 rounded-md p-1'>
            {#each availableLocales as locale}
              <button
                class="px-3 py-1 rounded text-sm font-medium transition-colors {currentLocale === locale ? 'bg-white dark:bg-zinc-700 text-zinc-900 dark:text-white shadow-sm' : 'text-zinc-600 dark:text-zinc-300 hover:text-zinc-900 dark:hover:text-white'}"
                on:click={switchToNextLocale}
              >
                {localeNames[locale]}
              </button>
            {/each}
          </div>

          <!-- Dark Mode Toggle -->
          <button
            on:click={toggleDarkMode}
            class='p-2 rounded-md text-zinc-600 dark:text-zinc-300 hover:bg-zinc-100 dark:hover:bg-zinc-800 transition-colors'
          >
            {#if isDarkMode}
              <svg class='w-4 h-4' fill='currentColor' viewBox='0 0 20 20'>
                <path fill-rule='evenodd' d='M10 2a1 1 0 011 1v1a1 1 0 11-2 0V3a1 1 0 011-1zm4 8a4 4 0 11-8 0 4 4 0 018 0zm-.464 4.95l.707.707a1 1 0 001.414-1.414l-.707-.707a1 1 0 00-1.414 1.414zm2.12-10.607a1 1 0 010 1.414l-.706.707a1 1 0 11-1.414-1.414l.707-.707a1 1 0 011.414 0zM17 11a1 1 0 100-2h-1a1 1 0 100 2h1zm-7 4a1 1 0 011 1v1a1 1 0 11-2 0v-1a1 1 0 011-1zM5.05 6.464A1 1 0 106.465 5.05l-.708-.707a1 1 0 00-1.414 1.414l.707.707zm1.414 8.486l-.707.707a1 1 0 01-1.414-1.414l.707-.707a1 1 0 011.414 1.414zM4 11a1 1 0 100-2H3a1 1 0 000 2h1z' clip-rule='evenodd'></path>
              </svg>
            {:else}
              <svg class='w-4 h-4' fill='currentColor' viewBox='0 0 20 20'>
                <path d='M17.293 13.293A8 8 0 016.707 2.707a8.001 8.001 0 1010.586 10.586z'></path>
              </svg>
            {/if}
          </button>
        </div>
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class='max-w-4xl mx-auto px-6 py-12'>
    <!-- Hero Section -->
    <div class='text-center mb-16'>
      <h2 class='text-4xl md:text-5xl font-bold text-zinc-900 dark:text-white mb-6'>
        {m.welcome_title()}
      </h2>
      <p class='text-lg text-zinc-600 dark:text-zinc-300 max-w-2xl mx-auto leading-relaxed'>
        {m.welcome_subtitle()}
      </p>
    </div>

    <!-- Current Time -->
    <div class='text-center mb-12'>
      <div class='inline-block bg-zinc-50 dark:bg-zinc-800 rounded-lg px-6 py-4'>
        <p class='text-sm text-zinc-500 dark:text-zinc-400 mb-1'>{m.current_time()}</p>
        <p class='text-2xl font-mono font-semibold text-zinc-900 dark:text-white'>
          {currentTime.toLocaleTimeString()}
        </p>
      </div>
    </div>

    <!-- Links -->
    <div class='text-center'>
      <div class='flex flex-wrap justify-center gap-4'>
        <a
          href='https://svelte.dev/docs/kit'
          target='_blank'
          rel='noopener noreferrer'
          class='inline-flex items-center px-4 py-2 bg-zcin-900 dark:bg-white text-white dark:text-zinc-900 rounded-md hover:bg-zinc-800 dark:hover:bg-zinc-100 transition-colors'
        >
          <svg class='w-4 h-4 mr-2' fill='currentColor' viewBox='0 0 20 20'>
            <path d='M11 3a1 1 0 100 2h2.586l-6.293 6.293a1 1 0 101.414 1.414L15 6.414V9a1 1 0 102 0V4a1 1 0 00-1-1h-5z'></path>
            <path d='M5 5a2 2 0 00-2 2v8a2 2 0 002 2h8a2 2 0 002-2v-3a1 1 0 10-2 0v3H5V7h3a1 1 0 000-2H5z'></path>
          </svg>
          SvelteKit Docs
        </a>
        <a
          href='/demo/paraglide'
          class='inline-flex items-center px-4 py-2 bg-blue-600 text-white rounded-md hover:bg-blue-700 transition-colors'
        >
          <svg class='w-4 h-4 mr-2' fill='currentColor' viewBox='0 0 20 20'>
            <path fill-rule='evenodd' d='M10 18a8 8 0 100-16 8 8 0 000 16zm1-12a1 1 0 10-2 0v4a1 1 0 00.293.707l2.828 2.829a1 1 0 101.415-1.415L11 9.586V6z' clip-rule='evenodd'></path>
          </svg>
          i18n Demo
        </a>
      </div>
    </div>
  </main>

  <!-- Footer -->
  <footer class='mt-16 py-2 '>
    <div class='max-w-4xl mx-auto px-6 text-center'>
      <p class='text-zinc-600 dark:text-zinc-400'>
        {m.built_with_love()}
      </p>
      <p class='text-sm text-zinc-500 dark:text-zinc-500 mt-2'>
        {m.current_locale()}: <span class='font-mono font-semibold'>{currentLocale}</span>
      </p>
    </div>
  </footer>
</div>
