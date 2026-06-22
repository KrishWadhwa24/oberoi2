<script>
    let contents = [
        {
            title: "Dining options in Udaipur",
            path: "/dining",
            image: "/dining/a.png",
        },
        {
            title: "Elevated Dining experience at Udaivilas",
            path: "/elevated",
            image: "/dining/b.png",
        },
        {
            title: "Guest experiences",
            path: "/experience",
            image: "/a1.png",
        },
        {
            title: "Shopping options",
            path: "/shopping",
            image: "/a2.png",
        },
        {
            title: "Sightseeing options",
            path: "/sightseeing",
            image: "/palace.png",
        },
        {
            title: "The Oberoi Spa",
            path: "/spa.pdf",
            image: "/spa1.png",
        },
    ];
</script>

<section class="bg-light py-20">
    <div class="container mx-auto px-6">
        <h2 class="text-4xl font-serif font-bold text-center text-primary mb-12">
            Navigating Your Stay
        </h2>
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            {#each contents as content}
                <a href={content.path} class="group block bg-white rounded-lg shadow-md overflow-hidden transform hover:-translate-y-2 transition-transform duration-300">
                    <div class="relative h-64">
                        <img class="absolute inset-0 w-full h-full object-cover" src={content.image} alt={content.title} />
                        <div class="absolute inset-0 bg-black opacity-40 group-hover:opacity-30 transition-opacity duration-300"></div>
                        <div class="relative h-full flex items-end justify-center text-center p-4">
                            <h3 class="text-2xl font-serif font-bold text-white">
                                {content.title}
                            </h3>
                        </div>
                    </div>
                </a>
            {/each}
        </div>
        <div class="text-center mt-12">
            <p class="text-lg text-gray-700 max-w-2xl mx-auto">
                If you require assistance with booking any of these experiences or would
                like further information, please don't hesitate to reach out to our
                concierge team.
            </p>
            <a href="https://wa.me/9257052525" class="inline-block bg-secondary text-white font-bold py-3 px-6 rounded-lg mt-6 hover:bg-opacity-90 transition-colors duration-300">
                Contact Concierge
            </a>
        </div>
    </div>
</section>
