<script>
    export let name;
    export let about;
    export let more = "";
    export let imageLocation;
    export let contact = "";
</script>

<div class="bg-white rounded-lg shadow-md overflow-hidden flex flex-col md:flex-row">
    <div class="md:w-1/3">
        <img src={imageLocation} alt={name} class="object-cover h-full w-full" />
    </div>
    <div class="p-6 md:w-2/3">
        <h3 class="text-2xl font-serif font-bold text-primary mb-2">{@html name}</h3>
        {#if contact}
            <p class="text-sm text-gray-600 mb-4">{contact}</p>
        {/if}
        <p class="text-gray-700 mb-4">{about}</p>
        {#if more}
            <div class="text-sm text-gray-600">
                <p class="font-bold mb-1">Hours:</p>
                <p>{@html more}</p>
            </div>
        {/if}
    </div>
</div>