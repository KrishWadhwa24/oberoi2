<script>
    import { sightseeing } from '$lib/sightseeing.js';
</script>

<svelte:head>
    <title>Sightseeing - The Oberoi Udaivilas</title>
</svelte:head>

<div class="bg-gray-100 py-12">
    <div class="container mx-auto px-4">
        <h1 class="text-4xl md:text-5xl font-serif font-bold text-center text-primary mb-12">
            Sightseeing In & Around Udaipur
        </h1>

        {#each sightseeing as tour}
            <div class="mb-12 bg-white rounded-lg shadow-lg overflow-hidden">
                <div class="p-8">
                    <h2 class="text-3xl font-serif font-bold text-primary mb-2">{tour.title}</h2>
                    <p class="text-lg text-gray-600 mb-6">{tour.recommendation}</p>

                    <div class="space-y-6">
                        {#each tour.items as item}
                            <div class="flex items-start">
                                <div class="flex-shrink-0 w-24 text-right mr-6">
                                    <p class="font-bold text-gray-800">{item.time}</p>
                                </div>
                                <div class="flex-1 border-l-2 border-primary pl-6">
                                    {#if item.title}
                                        <h4 class="text-xl font-bold text-gray-800 mb-1">{item.title}</h4>
                                    {/if}
                                    <p class="text-gray-700">{@html item.description}</p>
                                    {#if item.timings}
                                        <p class="text-sm text-gray-600 mt-2"><strong>Timings:</strong> {item.timings}</p>
                                    {/if}
                                    {#if item.fee}
                                        <p class="text-sm text-gray-600"><strong>Fee:</strong> {item.fee}</p>
                                    {/if}
                                    {#if item.phone}
                                        <p class="text-sm text-gray-600"><strong>Phone:</strong> {item.phone}</p>
                                    {/if}
                                    {#if item.camera_charges}
                                        <p class="text-sm text-gray-600"><strong>Camera:</strong> {item.camera_charges}</p>
                                    {/if}
                                </div>
                            </div>
                        {/each}
                    </div>

                    {#if tour.guide_charges}
                        <div class="mt-8 pt-6 border-t border-gray-200">
                            <h4 class="text-lg font-bold text-gray-800 mb-2">Guide Charges</h4>
                            <p class="text-gray-700">{tour.guide_charges}</p>
                        </div>
                    {/if}

                    {#if tour.transport_charges}
                        <div class="mt-4">
                            <h4 class="text-lg font-bold text-gray-800 mb-2">Transport Charges</h4>
                            <ul class="list-disc list-inside text-gray-700">
                                {#each tour.transport_charges as charge}
                                    <li>{charge}</li>
                                {/each}
                            </ul>
                        </div>
                    {/if}
                </div>
                {#if tour.image}
                    <img src={tour.image.src} alt={tour.image.alt} class="w-full h-auto object-cover">
                {/if}
            </div>
        {/each}
    </div>
</div>
