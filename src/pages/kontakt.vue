<template>
  <!-- tutaj uzywam tailwind css -->
  <div class="min-h-screen flex items-center justify-center from-black via-zinc-900 to-purple-900 bg-gradient-to-br p-6 text-white">
    <div
      v-motion
      :initial="{ opacity: 0, y: 40 }"
      :enter="{ opacity: 1, y: 0, transition: { duration: 0.8 } }"
      class="max-w-xl w-full border border-white/10 rounded-2xl bg-zinc-900/70 p-8 shadow-xl backdrop-blur-md"
    >
      <h1 class="mb-4 text-center text-3xl text-purple-300 font-bold">
        Skontaktuj się z nami
      </h1>

      <p class="mb-8 text-center text-zinc-300">
        Masz pytania? Napisz wiadomość, odpowiemy możliwie szybko.
      </p>
      <form class="space-y-5">
        <div class="flex flex-col">
          <label class="mb-1 text-sm text-zinc-400">Imię</label>
          <input
            type="text"
            class="border border-zinc-700 rounded-md bg-zinc-800 p-3 outline-none focus:border-purple-500"
            placeholder="Twoje imię"
          >
        </div>

        <div class="flex flex-col">
          <label class="mb-1 text-sm text-zinc-400">Email</label>
          <input
            type="email"
            class="border border-zinc-700 rounded-md bg-zinc-800 p-3 outline-none focus:border-purple-500"
            placeholder="example@mail.com"
          >
        </div>

        <div class="flex flex-col">
          <label class="mb-1 text-sm text-zinc-400">Wiadomość</label>
          <textarea
            rows="4"
            class="border border-zinc-700 rounded-md bg-zinc-800 p-3 outline-none focus:border-purple-500"
            placeholder="Napisz wiadomość…"
          />
        </div>

        <button
          type="submit"
          class="w-full rounded-md bg-purple-600 p-3 font-semibold shadow-md transition hover:bg-purple-700"
        >
          Wyślij wiadomość
        </button>
      </form>

      <div class="mt-10 text-center">
        <p class="mb-2 text-zinc-400">
          Lub skontaktuj się bezpośrednio:
        </p>
        <p class="text-lg text-purple-300 font-medium leading-relaxed">
          kontakt@kontakt.pl<br>
          +48 111 222 333
        </p>
      </div>
    </div>
  </div>
</template>
