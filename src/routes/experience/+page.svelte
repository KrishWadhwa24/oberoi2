<script>
    const experiences = [
        {
            name: "Heritage Walk",
            about: "Guests are invited to climb aboard a private boat and enjoy a short ride to a traditional ghat near the old city. From here, a local guide will regale you with stories of Udaipur’s colourful history, on a gentle walking tour through narrow lanes, past haveli (mansions), ancient shrines of folk deities and magnificent tributes to fabled Mewar heroes.",
            duration: "Approximately 2 Hours",
            price: "INR 4,000 per couple plus taxes",
            imageLocation: "/a1.png",
        },
        {
            name: "Safa Tying",
            about: "Guests who admire our team’s perfect turbans may be interested to know that they tie these themselves, by hand, every day before they start work. Each turban consists of a length of traditional Rajasthani fabric, 30 feet (9 metres) long and 4 feet (1.2 metres) wide. It takes great skill to tie these perfectly and we would be delighted to guide you in tying your own.",
            duration: "30 minutes",
            price: "INR 1700 per person",
            imageLocation: "/a2.png",
            note: "Guests may also purchase their own safa at extra charge.",
        },
        {
            name: "Temple Tour Through Tribal Villages",
            about: "This delightful experience begins with an early morning drive to fort Kumbhalgarh, followed by an exciting guided excursion through the Aravalli mountain ranges to the famous Ranakpur Jain temples. On the way, guests can stop to enjoy a gourmet picnic lunch, before visiting the adivasi (indigenous tribes) villages of Bheels, Meenas and Garasivas.",
            duration: "Price and Duration are Customized",
            imageLocation: "/a3.png",
        },
        {
            name: "Miniature painting school",
            about: "Art lovers will enjoy the short scenic drive and guided visit to Udaipur’s renowned organization of Mewar School of arts. On an interactive tour with a local art expert, guest will learn about the history of this area’s signature miniature paintings and try their hand at creating some art of their own.",
            duration: "2 hours (gallery is a 15-minute drive)",
            price: "Car charges as applicable.",
            imageLocation: "/a4.png",
            note: "Art work as priced.",
        },
        {
            name: "Traditional Thekri Workshop",
            about: "Thekri is the traditional, highly-skilled rajasthani art of creating elaborate glass inlaid designs on wall, boxes, and furniture. A visit to the traditional thekri workshop near our luxury resort is a must for art lovers or guest wishing to find the perfect souvenir of their vacations in Rajasthan",
            duration: " As per guest preference",
            price: "Car charges as applicable.",
            imageLocation: "/a5.png",
        },
        {
            name: "Private Yoga Session",
            about: "Experience a journey of wellbeing with a yoga and meditation session held in the serene environ of The Oberoi Udaivilas. Our private yoga sessions can be tailored to suit guests of all ages, with any level of experience. According to individual needs, our expert instructors teach breathing and meditation techniques, stretching, yoga postures and Sanskrit mantras that help rejuvenate body and mind.",
            duration: "",
            price: "45 minutes price at INR 4,500 plus applicable taxes per person, 60 minute price at INR 4,900 plus applicable taxes per person",
            imageLocation: "/a6.png",
        },
        {
            name: "Heena Painting",
            about: "An intricate painting style typically used to decorate one’s hands and feet for weddings and festive celebrations, henna painting is a traditional practice linked to Hindu beliefs. After choosing a design, guests can sit back, relax and marvel at the skilled work of the professional local artist as they create elaborate, temporary pattern",
            duration:
                "Approximately 30 minutes per hand, depending on the design.",
            imageLocation: "/a7.png",
        },
        {
            name: "Blessing Ceremony",
            about: "Receive auspicious blessings from a Hindu priest in a private ceremony at our onsite temple to the Goddess Tripura Sundari, a goddess who symbolizes the unity of creation. Blessings overseen by her are believed to bring peace and harmony in all aspects of your mind, body, soul and life. Shaded by a 300-year old Banyan tree, with views of Lake Pichola and utter tranquility, this truly is an unforgettable experience.",
            duration: "1 hour",
            price: "INR 25000 plus taxes.",
            imageLocation: "/a8.png",
        },
        {
            name: "Play with Clay",
            about: "Guests can get their hands dirty in a fun, creative pottery making session with a rural artisan. Guests will learn how to mould and shape natural clay into a bespoke design, using a traditional potters’ wheel",
            duration: "60 minutes",
            price: "INR 3500 plus taxes",
            imageLocation: "/a9.png",
            note: "Designs are left all day and overnight and the same can be collected the following day",
        },
        {
            name: "Off the Track",
            about: "A bicycle round around the world begins with a single pedal stroke. As they say you never forget how to ride a bike. Let’s find out. Guest are invited to enjoy bicycling in our premises",
            price: "INR 850 all inclusive of taxes per cycle for 6 hours",
            imageLocation: "/a10.png",
        },
        {
            name: "Dinner at the Lakeside Pavillion",
            about: "Guests will relish a private dinner beside unparalleled views of the night-lit City Palace and Jagmandir looking over Lake Pichola and savour a specially curated menu by our master chefs for the special occasion!",
            price: "INR 50,000 + taxes per couple <br> INR 8,500 + taxes for every additional guest",
            imageLocation: "/a10.png",
        },
        {
            name: "Cook with Chef",
            about: "Culinary enthusiasts can delight in a guided tour of our beautiful kitchen garden, followed by an expert-led introduction to the rich world of Indian spices and a live demonstration of authentic Rajasthani cuisine by one of our master chefs. Guests may choose to join in an interactive cooking session, learning traditional techniques and recipes firsthand, or simply relax and savour a specially curated meal featuring the vibrant flavours of Rajasthan, freshly prepared from our garden’s seasonal produce. *The availability of the venue is subject to weather conditions.",
            duration: "2 hours",
            price: "INR 15,000 plus applicable taxes per guest",
            imageLocation: "/a10.png",
        },
        {
            name: "Astrology Session",
            about: "Using precise mathematical calculations that map the alignment of the planets at the exact time and place of birth, our professional astrologer offers deep insights into each guest’s personality, physical and emotional traits, and life path. Through this personalized reading, guests can gain a clearer understanding of their inner nature and discover how the cosmic influences at their birth may shape their future.",
            duration: "45 minutes per person",
            price: "INR 3000 plus applicable taxes per hand",
            imageLocation: "/a10.png",
        },
        {
            name: "Maharaja Ride",
            about: "Young guests will be enchanted by the unique experience of riding a camel along the driveway of The Oberoi Udaivilas. Guided by experienced handlers, they can enjoy the gentle sway and rhythm of these majestic animals while exploring the scenic surroundings. This charming adventure offers children a memorable way to connect with Rajasthan’s traditional desert culture, creating a fun and immersive experience that is both exciting and safe.",
            duration: "30 minutes",
            price: "INR 3,500 plus applicable taxes per camel",
            imageLocation: "/a10.png",
        },
        {
            name: "Block Printing",
            about: "Within our beautiful gardens, children are given the opportunity to try their hand at traditional, Rajasthani block printing, or decorating fabric by hand. Using non-allergenic vegetable dyes and wooden blocks carved in the shape of tiger’s face, paws and traditional Rajasthani patterns our young guests can create their own unique design to take home.",
            duration: "1 hour",
            price: "INR 3,500 plus applicable taxes.",
            imageLocation: "/a10.png",
        },
        {
            name: "Puppet Show",
            about: "Young guests will be captivated by a traditional puppet show set in our picturesque gardens. This ancient form of storytelling, a cherished part of Rajasthani folk culture, comes to life through the skilful performances of local marionette artists. With enchanting tales brought to life through song and dialogue in the local language, these talented puppeteers never fail to enthral and delight young audiences, offering a magical glimpse into Rajasthan’s vibrant cultural heritage.",
            duration: "1 hour",
            price: "Price: INR 3,500 plus applicable taxes.",
            imageLocation: "/a10.png",
        },
        {
            name: "Treasure Hunt",
            about: "A fun-filled and adventurous experience designed for children, where our young guests, accompanied by a member of The Oberoi Udaivilas staff, can explore the sprawling woods, gardens, and orchards of the property. As they search high and low for cleverly hidden clues, they are guided along an exciting trail that ultimately leads to a hidden treasure, making for an unforgettable and engaging outdoor adventure.",
            duration: "Approximately 1 hour",
            price: "INR 3000 plus applicable taxes per child",
            imageLocation: "/a10.png",
        },
    ];
</script>

<svelte:head>
    <title>Guest Experiences - The Oberoi Udaivilas</title>
</svelte:head>

<div class="bg-gradient-to-br from-gray-100 to-gray-200 py-16">
    <div class="container mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-14">
            <h1
                class="text-5xl md:text-6xl font-serif font-extrabold text-gray-800 leading-tight"
            >
                Unforgettable Experiences
            </h1>
            <p class="mt-4 text-lg text-gray-600 max-w-2xl mx-auto">
                Discover a curated selection of unique activities and cultural
                immersions designed to make your stay truly memorable.
            </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-10">
            {#each experiences as exp, i}
                <div
                    class="bg-white rounded-xl shadow-lg overflow-hidden transform hover:scale-105 transition-transform duration-300 ease-in-out"
                >
                    <div class="relative">
                        <img
                            src={exp.imageLocation}
                            alt={exp.name}
                            class="w-full h-64 object-cover"
                        />
                        <div
                            class="absolute top-0 right-0 bg-blue-900 text-white font-bold text-sm px-3 py-1 m-4 rounded-full"
                        >
                            #{i + 1}
                        </div>
                    </div>
                    <div class="p-6">
                        <h3
                            class="text-2xl font-serif font-bold text-gray-800 mb-3"
                        >
                            {exp.name}
                        </h3>
                        <p class="text-gray-600 mb-4 h-32 overflow-y-auto">
                            {@html exp.about}
                        </p>

                        <div
                            class="border-t border-gray-200 pt-4 text-sm text-gray-500 space-y-2"
                        >
                            {#if exp.duration}
                                <div class="flex items-center">
                                    <svg
                                        class="w-4 h-4 mr-2 text-blue-800"
                                        fill="none"
                                        stroke="currentColor"
                                        viewBox="0 0 24 24"
                                        xmlns="http://www.w3.org/2000/svg"
                                        ><path
                                            stroke-linecap="round"
                                            stroke-linejoin="round"
                                            stroke-width="2"
                                            d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"
                                        ></path></svg
                                    >
                                    <p>
                                        <span class="font-semibold"
                                            >Duration:</span
                                        >
                                        {exp.duration}
                                    </p>
                                </div>
                            {/if}
                            {#if exp.price}
                                <div class="flex items-center">
                                    <svg
                                        class="w-4 h-4 mr-2 text-blue-800"
                                        fill="none"
                                        stroke="currentColor"
                                        viewBox="0 0 24 24"
                                        xmlns="http://www.w3.org/2000/svg"
                                        ><path
                                            stroke-linecap="round"
                                            stroke-linejoin="round"
                                            stroke-width="2"
                                            d="M3 10h18M7 15h1m4 0h1m-7 4h12a3 3 0 003-3V8a3 3 0 00-3-3H7a3 3 0 00-3 3v8a3 3 0 003 3z"
                                        ></path></svg
                                    >
                                    <p>
                                        <span class="font-semibold">Price:</span
                                        >
                                        {@html exp.price}
                                    </p>
                                </div>
                            {/if}
                            {#if exp.note}
                                <div class="flex items-start">
                                    <svg
                                        class="w-4 h-4 mr-2 mt-1 text-blue-800"
                                        fill="none"
                                        stroke="currentColor"
                                        viewBox="0 0 24 24"
                                        xmlns="http://www.w3.org/2000/svg"
                                        ><path
                                            stroke-linecap="round"
                                            stroke-linejoin="round"
                                            stroke-width="2"
                                            d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"
                                        ></path></svg
                                    >
                                    <p>
                                        <span class="font-semibold">Note:</span>
                                        {exp.note}
                                    </p>
                                </div>
                            {/if}
                        </div>
                    </div>
                </div>
            {/each}
        </div>
    </div>
</div>
