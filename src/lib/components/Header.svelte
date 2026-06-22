<script>
    let links = [
        { name: "Dining", path: "/dining" },
        { name: "Experiences", path: "/experience" },
        { name: "Shopping", path: "/shopping" },
        { name: "Sightseeing", path: "/sightseeing" },
        { name: "Spa", path: "/spa.pdf" },
    ];
</script>

<header class="bg-gray-900 text-white shadow-md">
    <nav class="container mx-auto px-6 py-4 flex justify-between items-center">
        <a href="/" class="text-2xl font-bold text-white">The Oberoi Udaivilas</a>
        <div class="hidden md:flex space-x-6">
            {#each links as link}
                <a href={link.path} class="hover:text-gray-300">{link.name}</a>
            {/each}
        </div>
        <div class="md:hidden">
            <button class="text-white focus:outline-none">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path>
                </svg>
            </button>
        </div>
    </nav>
</header>
