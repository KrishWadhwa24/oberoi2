<script>
    const experiences = [
        {
            name: "Lakeside Dome",
            image: "im.png",
            description: "An exquisite poolside dining experience under an intricately carved dome decorated with a curtain of fresh marigold and candle lit. Looking across Lake Pichola to the City Palace and Jagmandir guests can savour bespoke dishes curated by our master chefs for the special occasion!",
            inclusions: [
                "Specially curated 4-course menu",
                "One round of sparkling wine or cocktails",
                "Live traditional musician",
            ],
            charges: "INR 50,000 + taxes per couple<br />INR 8,500 + taxes for every additional guest",
        },
        {
            name: "Lakeside Pavilion",
            image: "lp.png",
            description: "Guests will delight in a private dinner beside unparalleled views of the night-lit City Palace and Jagmandir looking over Lake Pichola and savour a specially curated menu by our master chefs for the special occasion!",
            inclusions: [
                "Specially curated 4-course menu",
                "One round of sparkling wine or cocktails",
                "Live traditional musician",
            ],
            charges: "INR 50,000 + taxes per couple<br />INR 8,500 + taxes for every additional guest",
        },
        {
            name: "Cook with Chef",
            image: "cook.png",
            description: "Culinary enthusiasts will enjoy a tour of our exquisite kitchen garden followed by a connoisseur’s guide to spice and a demonstration of local Rajasthani cuisine by one of our masterchefs. Guests are invited to participate in an interactive cooking session or sit back and enjoy a meal of specially curated dishes from our kitchen.",
            charges: "INR 15,000+ taxes per person",
        },
    ];
</script>

<div class="bg-light py-12">
    <div class="container mx-auto px-6">
        <div class="text-center mb-12">
            <h1 class="text-4xl md:text-5xl font-serif font-bold text-primary leading-tight">
                Unique Dining Experiences At Udaivilas
            </h1>
            <p class="text-lg text-gray-700 max-w-2xl mx-auto mt-4">
                At Unique dining, we aim at creating an extraordinary dining experience
                for you! The idea is to create an enjoyable atmosphere that is the ideal
                setting for unwinding and sharing a specially curated romantic supper
                with your significant other.
            </p>
             <p class="text-lg text-gray-700 max-w-2xl mx-auto mt-4">
                The venue is decorated with Indian marigolds and roses complimenting
                candles all around. This classic Indian look goes amazingly well with
                the backdrop of the City Palace and overall ambience.
            </p>
        </div>

        <div class="space-y-12">
            {#each experiences as experience}
                <div class="bg-white rounded-lg shadow-md overflow-hidden flex flex-col md:flex-row">
                    <div class="md:w-1/2">
                        <img src={experience.image} alt={experience.name} class="object-cover h-full w-full" />
                    </div>
                    <div class="p-8 md:w-1/2 flex flex-col justify-center">
                        <h3 class="text-3xl font-serif font-bold text-primary mb-4">{experience.name}</h3>
                        <p class="text-gray-700 mb-6">{experience.description}</p>
                        
                        {#if experience.inclusions}
                            <div class="mb-6">
                                <h4 class="text-xl font-serif font-bold text-primary mb-2">Inclusions</h4>
                                <ul class="list-disc list-inside text-gray-700">
                                    {#each experience.inclusions as inclusion}
                                        <li>{inclusion}</li>
                                    {/each}
                                </ul>
                            </div>
                        {/if}

                        <div>
                            <h4 class="text-xl font-serif font-bold text-primary mb-2">Charges</h4>
                            <p class="text-gray-700">{@html experience.charges}</p>
                        </div>
                    </div>
                </div>
            {/each}
        </div>
    </div>
</div>
