<script>
    import Section from "./section.svelte";

    const hotels = [
        {
            name: "THE OBEROI UDAIVILAS",
            contact: "+91 0294-2433300",
            restaurants: [
                {
                    name: "Suryamahal",
                    about: "A daytime dining space, crowned with a sky blue, cloud brushed dome.Tables nestled in interconnecting domes afford spectacular views of the hotel's gardens.",
                    more: "Operational for breakfast (07A.M.– 10:30 A.M.) and Lunch (12P.M. – 03:30P.M.).",
                    imageLocation: "/dining/a.png",
                },
                {
                    name: "Chandni",
                    about: "Offers stunning views of the City Palace and Lake Pichola. The menu spans Western and Indian cuisine.",
                    more: "Operational from 7P.M. – 11P.M.",
                    imageLocation: "/dining/b.png",
                },
                {
                    name: "Mewar",
                    about: "In addition to the all-day dining, our specialty restaurant MEWAR by Vineet, is the newest culinary offering, which is in collaboration with Chef Vineet Bhatia.The restaurant offers modern interpretations of regional and royal delicacies, from the region of Mewar , and is open for Lunch and Dinner.",
                    more: " Lunch : 12:30 PM - 2:30 PM <br> Dinner : operates in two seating <br> First seating : 7:00 PM <br> Second seating : 9:00 PM",
                    imageLocation: "/dining/c.jpg",
                },
                {
                    name: "Bar",
                    about: "Has an almost labyrinthine layout between domes and through arches that offer uninterrupted views of the lake and gardens. An intricate geometric pattern of green and white marble, sandstone and black granite ornaments the floor, while the antique finish bar is framed by an intricate Mewar arch.",
                    more: "Operational from 12P.M. – 12A.M.",
                    imageLocation: "/dining/d.png",
                },
            ],
        },
        {
            name: "TRIDENT UDAIPUR",
            contact: "+91 294 243 2200",
            restaurants: [
                {
                    name: "Aravalli",
                    about: " Aravalli restaurant is the perfect setting for an early breakfast, a long leisurely start to your day at Trident, Udaipur, lunch with family, friends or business associates, and dinner at the end of a fulfilling day of sightseeing or work.",
                    imageLocation: "/dining/e.png",
                },
                {
                    name: "The Terrace",
                    about: "In the warm evening air, open to the stars and furnished with candlelit tables, The Terrace is a lovely setting for an intimate dinner with the one you love, a relaxed evening meal with family, or a special business dinner with clients.",
                    imageLocation: "/dining/f.png",
                },
                {
                    name: "Amrit Mahal",
                    about: "The Amrit Mahal bar at Trident, Udaipur provides the perfect setting for a quiet night cap or some high-spirited conversations with friends. Hand-picked traditional artefacts dot the contemporary and cheerful décor of Amrit Mahal. Choose from an extensive selection of spirits, wines and cocktails, expertly mixed and paired with delicious appetizers, freshly prepared just for you. Our cocktail and mocktail lists include some vintage creations which are a must try when you visit.",
                    imageLocation: "/dining/g.png",
                },
            ],
        },
        {
            name: "THE LEELA PALACE",
            contact: "+91 0294 - 6701234",
            restaurants: [
                 {
                    name: "The Dining Room",
                    about: "Walk into the all-day dining restaurant that overlooks the outer courtyard and the Pichola Lake for the most refreshing and expansive breakfasts and flavoursome lunches and dinners.",
                    more: "Operational for Lunch (12P.M. – 3P.M.) and <br>Dinner (07P.M. – 10:30P.M.)<br><br>Minimum spend- INR 2500 plus taxes per person.",
                    imageLocation: "/dining/h.png",
                },
                {
                    name: "Sheeshmahal",
                    about: " Using recipes mastered in royal kitchens, with contemporary nuances added to them, the two-level restaurant takes diners through a journey of exquisite Indian flavours",
                    more: "Available in 02 slots: 07:30P.M. and 09:30P.M. for dinner<br>Minimum spend- INR 3500 plus taxes per person.",
                    imageLocation: "/dining/i.png",
                },
                {
                    name: "Library Bar",
                    about: "Walk into this intimate lounge designed like a luxury den, complete with dark wood paneling, fireplaces, fine art, books, and collectible artifacts for guests. The Library Bar is the place for unwinding. Discover the finest selections of whiskies and liquors around the world.",
                    more: "12 A.M to 12 P.M<br><br>Minimum spend- INR 2500 plus taxes per person.",
                    imageLocation: "/dining/k.png",
                },
            ]
        },
        {
            name: "DEVIGARH",
            contact: "+91 2953 289211",
            restaurants: [
                {
                    name: "",
                    imageLocation: "/dining/j.png",
                    about: "Devigarh offers a range of local and international cuisine to suit all tastes, and in a range of settings that show off the hidden jewels of the palace. Breakfast and Dinner are served in our restaurant, whilst Lunch can be enjoyed in the Bar.",
                    more: "Multi cuisine restaurant, 27 km from the hotel."
                }
            ]
        },
        {
            name: "STAND ALONE RESTAURANTS",
            restaurants: [
                {
                    name: "THE ROYAL REPAST<br><p class = 'text-xl text-center'>(from the house of bedla)</p>",
                    about: "The Royal Repast from THE HOUSE OF BEDLA, is a specialty restaurant and it is an attempt to link and reconcile food with history and heritage. It attempts to show you a glimpse of traditional Mewar Style cooking that is counted among the legends of this glorious lands.",
                    more: "Operational from (11A.M.– 10:30P.M.)",
                    imageLocation: "/dining/l.png",
                    contact: "Contact: +91 0294 2522362 ",
                },
                {
                    name: "AMBRAI",
                    about: "Ideally located on the banks of Pichola Lake with panoramic view of Jagdish Temple, Gangaur Ghat, City Palace, Lake Palace, Jag Mandir and Sajjangarh Fort. Ambrai serves excellent multi cuisine delicacies to the guests",
                    more: "Operational for Lunch (12P.M. – 03P.M.) <br>Dinner (07P.M. – 10P.M.)",
                    imageLocation: "/dining/m.png",
                    contact: "Contact: +91 0294 243 1589 ext. +91 0294 2431085 ",
                },
                {
                    name: "UPRE BY 1559",
                    about: "Upré is located on the terrace of Lake Pichola Hotel with a colossal water frontage. It is an informal, open-air bar and terrace restaurant offering a selection of international and local cuisines, cocktails and wines. Operational for dinner (07P.M. -10P.M.).",
                    imageLocation: "/dining/n.png",
                    contact: "Telephone: +91 294 5100198",
                },
                {
                    name: "1559 A.D BISTRO LOUNGE",
                    about: " The idea is to provide a memorable experience to the guests in hospitality, ambience and architecture and last but not a least mouth watering cuisines. Operational for dinner (07P.M. – 10P.M.)",
                    imageLocation: "/dining/o.png",
                    contact: "Telephone: +91 294 2433559/ 2432355",
                },
            ]
        }

    ];
</script>

<div class="bg-light py-12">
    <div class="container mx-auto px-6">
        <h1 class="text-4xl font-serif font-bold text-center text-primary mb-12">
            Dining options in Udaipur
        </h1>

        <div class="flex flex-col md:flex-row gap-8">
            <aside class="md:w-1/4">
                <div class="sticky top-24">
                    <h3 class="text-xl font-serif font-bold text-primary mb-4">Hotels</h3>
                    <ul class="space-y-2">
                        {#each hotels as hotel}
                            <li>
                                <a href="#{hotel.name.replace(/\\s+/g, '-')}" class="block text-gray-700 hover:text-secondary transition-colors duration-300">
                                    {hotel.name}
                                </a>
                            </li>
                        {/each}
                    </ul>
                </div>
            </aside>

            <main class="md:w-3/4">
                {#each hotels as hotel (hotel.name)}
                    <section id={hotel.name.replace(/\\s+/g, '-')} class="mb-12">
                        <h2 class="text-3xl font-serif font-bold text-primary mb-2">{hotel.name}</h2>
                        {#if hotel.contact}
                            <p class="text-gray-600 mb-6">{hotel.contact}</p>
                        {/if}

                        <div class="space-y-8">
                            {#each hotel.restaurants as restaurant}
                                <Section {...restaurant} />
                            {/each}
                        </div>
                    </section>
                {/each}

                 <p class="text-lg text-center text-gray-700 mt-12">
                    Our concierge would be delighted to make a reservation in any of the
                    above mentioned restaurants.
                </p>
            </main>
        </div>
    </div>
</div>
