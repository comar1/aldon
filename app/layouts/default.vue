<template>
  <div class="min-h-screen flex flex-col bg-black text-gray-800">
    <Header />

    <main class="flex-1">
      <slot />
    </main>

    <Footer />
  </div>
</template>