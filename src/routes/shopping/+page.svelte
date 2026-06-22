<script>
    import { shopping } from '$lib/shopping.js';
</script>

<svelte:head>
    <title>Shopping - The Oberoi Udaivilas</title>
</svelte:head>

<div class="bg-gray-100 py-12">
    <div class="container mx-auto px-4">
        <div class="text-center mb-12">
            <h1 class="text-4xl md:text-5xl font-serif font-bold text-primary mb-4">
                {shopping.intro.title}
            </h1>
            <h2 class="text-lg text-gray-600">
                {shopping.intro.subtitle}
            </h2>
        </div>

        <div class="max-w-4xl mx-auto bg-white rounded-lg shadow-lg p-8 mb-12">
            {#each shopping.intro.paragraphs as paragraph}
                <p class="text-gray-700 mb-4">{@html paragraph}</p>
            {/each}
        </div>

        {#each shopping.categories as category}
            <div class="mb-12">
                <h3 class="text-3xl font-serif font-bold text-primary mb-8 text-center">{category.name}</h3>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                    {#each category.shops as shop}
                        <div class="bg-white rounded-lg shadow-lg overflow-hidden transform hover:scale-105 transition-transform duration-300 ease-in-out">
                            <div class="p-6">
                                <h4 class="text-xl font-bold text-gray-800 mb-2">{shop.name}</h4>
                                <p class="text-gray-700 mb-4 h-48 overflow-y-auto">{@html shop.description}</p>
                                <div class="text-sm text-gray-600 space-y-2 border-t pt-4">
                                    {#if shop.address}
                                        <p><strong>Address:</strong> {shop.address}</p>
                                    {/if}
                                    {#if shop.contact}
                                        <p><strong>Contact:</strong> {shop.contact}</p>
                                    {/if}
                                    {#if shop.contact_person}
                                        <p><strong>Person:</strong> {shop.contact_person}</p>
                                    {/if}
                                     {#if shop.owner}
                                        <p><strong>Owner:</strong> {shop.owner}</p>
                                    {/if}
                                    {#if shop.email}
                                        <p><strong>Email:</strong> <a href="mailto:{shop.email}" class="text-blue-600 hover:underline">{shop.email}</a></p>
                                    {/if}
                                    {#if shop.website}
                                        <p><strong>Website:</strong> <a href="{shop.website}" target="_blank" rel="noopener noreferrer" class="text-blue-600 hover:underline">{shop.website}</a></p>
                                    {/if}
                                    {#if shop.timings}
                                        <p><strong>Timings:</strong> {shop.timings}</p>
                                    {/if}
                                </div>
                            </div>
                        </div>
                    {/each}
                </div>
            </div>
        {/each}
    </div>
</div>
