# The Smash Prompt

![The burger bursting apart on the web page](smash.jpg)

Build the burger from the Reel: click it, it bursts, it slams back together.
Two steps: make the pictures, then paste the big prompt into your AI coding tool.

![The same page before you smash it](before.jpg)

(Napkins is a demo restaurant.)

## Step 1: make the pictures

Use any AI image tool. Make the whole burger first, then attach it when you ask for the layers so they match.

**Whole burger** (save as `burger.webp`)

> Realistic studio photo of a tall cheeseburger, straight-on side view at eye level. Glossy sesame bun, melted cheese dripping down one thick seared patty, caramelised onions, rocket, two tomato slices, frilly lettuce, burger sauce, toasted bottom bun. Soft light from the upper left, sharp focus, appetising, no plate, no text. The whole burger is in frame with space around it. Transparent background.

**The six layers** (one picture each, attach the whole burger every time)

> Using the attached burger, show ONLY the [LAYER], floating alone, same angle, same light, same size and colours as in the attached photo. Show it complete, with no part cut off. Nothing else in the picture. Transparent background.

Replace [LAYER] with each of these, and save them with these names:

1. top bun: `layer-1.webp`
2. rocket and caramelised onions: `layer-2.webp`
3. patty with melted cheese: `layer-3.webp`
4. two tomato slices: `layer-4.webp`
5. lettuce: `layer-5.webp`
6. bottom bun with sauce: `layer-6.webp`

**Crumbs** (save as `crumb-1.webp`, `crumb-2.webp`, `crumb-3.webp`)

> One small toasted bread crumb, realistic close-up photo, soft light from the upper left. Nothing else in the picture. Transparent background.

If your tool can't make a transparent background, ask for a plain white one and remove it with any background remover.

## Step 2: paste this into your AI coding tool

Put all the pictures in a folder called `food`, then paste everything below.

```text
Build a full-screen hero for a restaurant website where the visitor can smash the burger. Use one HTML file with plain JavaScript and no libraries. The pictures are in /food: burger.webp (the whole burger), layer-1.webp (top bun) to layer-6.webp (bottom bun), and crumb-1.webp to crumb-3.webp. The pictures have empty space around the food, and a different amount in each one. When they load, crop every picture to its visible pixels before measuring or placing it. Load Rubik Black from Google Fonts and wait for it before drawing. Run the page on a small local server, because reading pixels fails when the file is opened directly.

LOOK
- Warm cream background (#f3e6cb) with a soft light in the middle and a faint tone-on-tone pattern of food drawings.
- One huge word, BURGER, in a very heavy rounded font such as Rubik Black, in deep green (#526b20), almost as wide as the screen.
- The burger sits on top of the word, in the centre, with a soft shadow under it.
- Bottom left: the burger's name and one short line about it. Bottom right: the price and a tomato red (#ab2218) "Order now" button.
- Realistic and appetising. No gradients on text, no glass cards, no emojis.

HOW IT IS BUILT
- Place the six layers so that, stacked, they line up exactly with burger.webp. To find the positions, put the layers over burger.webp at half transparency, compare, and adjust until they match. Keep each layer's position in one list so I can adjust it.
- When the burger is at rest, show only burger.webp. Show only the six layers while it is apart. Never show both at once, or the burger looks doubled.
- The letters must really bend. Draw the word once on a hidden canvas, then redraw it every frame in thin vertical strips about 2 pixels wide, moving the top of each strip down under the burger's weight while the bottom stays put. Do not just scale the text.
- Draw the crumbs on a canvas too.
- Move everything with springs (stiffness and damping), not fixed-length easing, so that it feels heavy.

WHAT HAPPENS
1. On load, the layers drop in one by one from the bottom bun up, about 0.12 seconds apart. The word dips a little more with each landing.
2. Press and hold: the burger squashes down and gets slightly wider, and the word sinks under its weight.
3. Let go: it bursts. Every layer flies to its own place around the screen, each with a different tilt and size, with the patty the largest. Every layer stays fully on screen. About 90 crumbs spray outwards, a few of them big, blurred and close to the camera. A ripple runs out through the letters from the centre.
4. The layers hang in the air for about 1 second and drift slowly, almost in slow motion.
5. They slam back together from the bottom bun up, about 0.1 seconds apart, with a small bounce each time and the biggest bounce on the top bun. Then swap back to burger.webp.
6. It can be smashed again as soon as it has landed.

MUST WORK
- Mouse, touch and keyboard. On phones, move the layers' burst positions closer to the centre so nothing important leaves the screen.
- The burst never covers or blocks the "Order now" button for clicks.
- Clicking fast, or resizing the window halfway through, must never leave a layer stuck or missing.
- Smooth at 60 frames per second. Only animate transforms, opacity and canvas drawing.
- If the visitor has asked for reduced motion, just squash gently and skip the burst.

When it is done, open it, smash the burger several times on a desktop size and a phone size, look at the result, and fix anything that is uneven, doubled or cut off before showing me.
```

## Make it yours

Change BURGER, the colours and the six layers. Anything that stacks will work: a sandwich, a cake, a taco, even a sneaker.

If a layer sits slightly off, tell your AI: "Move layer 3 down a little until it lines up with burger.webp."

---

**Want the full site for your restaurant**, with the pizza pull, the pasta twirl, the menu, ordering and table booking? DM [@letthedevcook](https://www.instagram.com/letthedevcook/) on Instagram.
