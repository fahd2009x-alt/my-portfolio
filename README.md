# About Fahd

this is my personal portfolio website (my first ever website). I built with just html and tailwind css. it took me around 10 hours to make (counting all the tweaking and fixes) and its basically a page about me, stuff I like, and the STEM school projects I've built from grade 10 to grade 12.

live site: https://fahd2009x-alt.github.io/my-portfolio/

## What's on the site

there are two pages: `index.html` and `projects.html`.

**`index.html` (about me)**
- quick intro and a pic of my STEM school
- My PC, its specs, and the dream setup I want for when gta 6 is releases on PC
- my favorite game (Sekiro ⚔️)
- my current JBL tune 110 headphones vs the soundcore space one I want to get (because my current ones are terrible)
- My Duolingo English test score with a link to the certificate
- pictures of cats and kittens, obviously
- jump links to go straight to the det section or down to the projects page

**`projects.html` (my projects)**
five STEM school prototypes I worked on:
1. Bridging Egypt's future grade 10, semester 1. Movable truss bridge that opens using a hydraulic press with two water syringes. built out of palm ribs and AB glue
2. Micro hydropower Station grade 10, semester 2. Used a motor as a generator with water and a stand for the bottle so gravity pulls it down harder
3. Magnetic stirrer Grade 11 semester 1. Built with a $0.50 12v pc fan, a $2 power supply (surprisingly good despite being cheap), and some terrible magnets. we glued two magnets on the fan and put one inside the jar. sounds easy, it was a NIGHTMARE.
4. IoT greenhouse. Probably my most involved hardware/iot build. used an ESP32 ($5), DHT22, an LDR voltage divider, a water level sensor, two 12v fans, a water pump with a wicking bid, an led strip for low light, and the same power supply from the magnetic stirrer. exhausting but fun.
5. AI-driven metabolism optimizer grade 12, semester 1. Uses a raspberry pi pico 2w with mq135, mq3, and dht22 sensors to measure acetone percentage in breath, then runs a decision tree model to classify whether temperature and humidity affect it.

## built with

- HTML5 (just two pages)
- Tailwind css (via CDN)
- some custom css for the rainbow hue-rotate headings and custom cursors (cat cursor + a feet cursor when hovering on links)

## How to run it

1. clone the repo: https://github.com/fahd2009x-alt/my-portfolio.git
2. open the folder and double click index.html in your browser
3. make sure you have internet so tailwind loads from the cdn

or just open the live link at the top.

## challenges / what took me forever

I didn't use javascript or any big framework, just html and tailwind, so most of the time went into figuring out how to align images and text with flexbox and `relative` positioning without breaking the layout. also had to deal with lowercase image filenames for github pages and wait on github's deploy queue randomly failing.

## AI usage

I built the website myself from scratch, but I used AI's help in learning the basics then started searching for another additions like the rainbow pallete and how to create a navigation bar.