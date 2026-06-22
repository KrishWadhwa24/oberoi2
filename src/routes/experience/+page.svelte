<script>
    import Imp from "../experience/imp.svelte";
    let data = [
        {
            name: "Heritage Walk",
            about: "Guests are invited to climb aboard a private boat and enjoy a short ride to a traditional ghat near the old city. From here, a local guide will regale you with stories of Udaipur’s colourful history, on a gentle walking tour through narrow lanes, past haveli (mansions), ancient shrines of folk deities and magnificent tributes to fabled Mewar heroes.",
            duration: "Duration: Approximately 2 Hours",
            price: "Price: INR 4,000 plus applicable taxes per couple",
            imageLocation: "/a1.png",
            note: "",
        },
        {
            name: "Safa Tying",
            about: "Guests who admire our team’s perfect turbans may be interested to know that they tie these themselves, by hand, every day before they start work. Each turban consists of a length of traditional Rajasthani fabric, 30 feet (9 metres) long and 4 feet (1.2 metres) wide. It takes great skill to tie these perfectly and we would be delighted to guide you in tying your own.",
            duration: "Duration: 30 minutes",
            price: "Price: INR 1700 plus applicable taxes per person",
            imageLocation: "/a2.png",
            note: "Note: Guests may also purchase their own safa at extra charge.",
        },

        {
            name: "Temple Tour Through Tribal Villages",
            about: "This delightful experience begins with an early morning drive to fort Kumbhalgarh, followed by an exciting guided excursion through the Aravalli mountain ranges to the famous Ranakpur Jain temples. On the way, guests can stop to enjoy a gourmet picnic lunch, before visiting the adivasi (indigenous tribes) villages of Bheels, Meenas and Garasivas.",
            duration: "Price and Duration are Customized",
            price: "",
            imageLocation: "/a3.png",
            note: "",
        },
        {
            name: "Miniature painting school",
            about: "Art lovers will enjoy the short scenic drive and guided visit to Udaipur’s renowned organization of Mewar School of arts. On an interactive tour with a local art expert, guest will learn about the history of this area’s signature miniature paintings and try their hand at creating some art of their own.",
            duration: "The gallery is 15 minute drive away, Duration: 2 hours",
            price: "Price: Car charges as applicable.",
            imageLocation: "/a4.png",
            note: "Art work as priced.",
        },
        {
            name: "Traditional Thekri Workshop",
            about: "Thekri is the traditional, highly-skilled rajasthani art of creating elaborate glass inlaid designs on wall, boxes, and furniture. A visit to the traditional thekri workshop near our luxury resort is a must for art lovers or guest wishing to find the perfect souvenir of their vacations in Rajasthan",
            duration: "Duration: As per guest preference",
            price: "Price: Car charges as applicable.",
            imageLocation: "/a5.png",
            note: "",
        },
        {
            name: "Private Yoga Session",
            about: "Experience a journey of wellbeing with a yoga and meditation session held in the serene environ of The Oberoi Udaivilas. Our private yoga sessions can be tailored to suit guests of all ages, with any level of experience. According to individual needs, our expert instructors teach breathing and meditation techniques, stretching, yoga postures and Sanskrit mantras that help rejuvenate body and mind.",
            duration:
                "Duration & Price: 45 minutes price at INR 4,500 plus applicable taxes per person, 60 minute price at INR 4,900 plus applicable taxes per person",
            price: "",
            imageLocation: "/a6.png",
            note: "",
        },
        {
            name: "Heena Painting",
            about: "An intricate painting style typically used to decorate one’s hands and feet for weddings and festive celebrations, henna painting is a traditional practice linked to Hindu beliefs. After choosing a design, guests can sit back, relax and marvel at the skilled work of the professional local artist as they create elaborate, temporary pattern",
            duration: "Duration:30 minutes per hand depending on the design",
            price: "Price: INR 1,700 plus applicable taxes per hand",
            imageLocation: "/a7.png",
            note: "",
        },
        {
            name: "Blessing Ceremony",
            about: "Receive auspicious blessings from a Hindu priest in a private ceremony at our onsite temple to the Goddess Tripura Sundari, a goddess who symbolizes the unity of creation. Blessings overseen by her are believed to bring peace and harmony in all aspects of your mind, body, soul and life. Shaded by a 300-year old Banyan tree, with views of Lake Pichola and utter tranquility, this truly is an unforgettable experience.",
            duration: "Duration: 1 hour.",
            price: "Price: INR 25000 plus applicable taxes.",
            imageLocation: "/a8.png",
            note: "",
        },
        {
            name: "Play with Clay",
            about: "Guests can get their hands dirty in a fun, creative pottery making session with a rural artisan. Guests will learn how to mould and shape natural clay into a bespoke design, using a traditional potters’ wheel",
            duration: "Duration: 60 minutes",
            price: "Price: INR 3,500 plus applicable taxes",
            imageLocation: "/a9.png",
            note: "Note: Designs are left all day and overnight and the same can be collected the following day",
        },
        {
            name: "Off the Track",
            about: "A bicycle round around the world begins with a single pedal stroke. As they say you never forget how to ride a bike. Let’s find out. Guest are invited to enjoy bicycling in our premises",
            duration: "",
            price: "Price: INR 950 all inclusive of taxes per cycle for 6 hours",
            imageLocation: "/a10.png",
            note: "",
        },
        {
            name: "Dinner at the Lakeside Pavillion",
            about: "Guests will relish a private dinner beside unparalleled views of the night-lit City Palace and Jagmandir looking over Lake Pichola and savour a specially curated menu by our master chefs for the special occasion!",
            duration: "",
            price: "Price: INR 50,000 + taxes per couple <br> INR 8,500 + taxes for every additional guest",
            imageLocation: "/a10.png",
            note: "",
        },
        {
            name: "Cook with Chef",
            about: "Culinary enthusiasts can delight in a guided tour of our beautiful kitchen garden, followed by an expert-led introduction to the rich world of Indian spices and a live demonstration of authentic Rajasthani cuisine by one of our master chefs. Guests may choose to join in an interactive cooking session, learning traditional techniques and recipes firsthand, or simply relax and savour a specially curated meal featuring the vibrant flavours of Rajasthan, freshly prepared from our garden’s seasonal produce. *The availability of the venue is subject to weather conditions.",
            duration: "Duration: 2 hours",
            price: "Price: INR 15,000 plus applicable taxes per guest",
            imageLocation: "/a10.png",
            note: "",
        },
        {
            name: "Astrology Session",
            about: "Using precise mathematical calculations that map the alignment of the planets at the exact time and place of birth, our professional astrologer offers deep insights into each guest’s personality, physical and emotional traits, and life path. Through this personalized reading, guests can gain a clearer understanding of their inner nature and discover how the cosmic influences at their birth may shape their future.",
            duration: "Duration: 45 minutes per person",
            price: "Price: INR 3000 plus applicable taxes per hand",
            imageLocation: "/a10.png",
            note: "",
        },
        {
            name: "Maharaja Ride",
            about: "Young guests will be enchanted by the unique experience of riding a camel along the driveway of The Oberoi Udaivilas. Guided by experienced handlers, they can enjoy the gentle sway and rhythm of these majestic animals while exploring the scenic surroundings. This charming adventure offers children a memorable way to connect with Rajasthan’s traditional desert culture, creating a fun and immersive experience that is both exciting and safe.",
            duration: "Duration: 30 minutes",
            price: "Price: INR 3,500 plus applicable taxes per camel",
            imageLocation: "/a10.png",
            note: "",
        },
        {
            name: "Block Printing",
            about: "Within our beautiful gardens, children are given the opportunity to try their hand at traditional, Rajasthani block printing, or decorating fabric by hand. Using non-allergenic vegetable dyes and wooden blocks carved in the shape of tiger’s face, paws and traditional Rajasthani patterns our young guests can create their own unique design to take home.",
            duration: "Duration: 1 hour",
            price: "Price: INR 3,500 plus applicable taxes.",
            imageLocation: "/a10.png",
            note: "",
        },
        {
            name: "Puppet Show",
            about: "Young guests will be captivated by a traditional puppet show set in our picturesque gardens. This ancient form of storytelling, a cherished part of Rajasthani folk culture, comes to life through the skilful performances of local marionette artists. With enchanting tales brought to life through song and dialogue in the local language, these talented puppeteers never fail to enthral and delight young audiences, offering a magical glimpse into Rajasthan’s vibrant cultural heritage.",
            duration: "Duration: 1 hour",
            price: "Price: INR 950 all inclusive of taxes per cycle for 6 hours",
            imageLocation: "/a10.png",
            note: "",
        },
        {
            name: "Treasure Hunt",
            about: "A fun-filled and adventurous experience designed for children, where our young guests, accompanied by a member of The Oberoi Udaivilas staff, can explore the sprawling woods, gardens, and orchards of the property. As they search high and low for cleverly hidden clues, they are guided along an exciting trail that ultimately leads to a hidden treasure, making for an unforgettable and engaging outdoor adventure.",
            duration: "Duration: Approximately 1 hour",
            price: "Price: INR 3000 plus applicable taxes per child",
            imageLocation: "/a10.png",
            note: "",
        },
    ];
</script>

<div class="backgrounder flex flex-col items-center">
    <h1 class="text-center text-4xl titlefont-bold p-5">Guest experiences</h1>
    {#each data as date}
        <div class="w-[90vw]">
            <Imp {...date} />
        </div>
    {/each}
    <div class="h-[5vh]"></div>
</div>

<style>
    .backgrounder {
        background-image: url("/img/toc.png");
        background-repeat: repeat;
        background-size: cover;
        height: auto;
    }
</style>
