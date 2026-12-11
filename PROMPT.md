Build Gotham City, Batman's home city from the comics, films and games, as a stylized voxel scene that builds itself, as ONE self-contained file named game.html, using three.js (load it from https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js, no other libraries, no external images, models or fonts). Do not ask questions.

It will be recorded as a 30 second video in a wide strip of 1080x360 pixels, placed next to the same scene built by other AI models. Make yours the one people pick.

THE SCENE
- Non-realistic, chunky, colourful voxel style, like a toy diorama made of blocks. Not photoreal.
- It must be instantly recognizable as Gotham City, not a generic modern city or a generic castle. Gotham is a dense, dark, gothic art-deco metropolis on islands at the mouth of a river: towering stepped skyscrapers with pointed spires, gargoyles on the ledges, flying buttresses, elevated train tracks, steaming manholes, neon signs, water towers on the rooftops and bridges crossing the dark river.
- Wayne Tower is the landmark: the tallest building in the city, standing at the heart of downtown, a tall dark art-deco skyscraper with a stepped crown, a glowing spire on top and lit windows.
- The GCPD headquarters is a heavy stone police building with a flat rooftop where the Bat-Signal stands: a big round searchlight that shines a beam up into the clouds, with the black bat symbol inside a bright circle on the clouds.
- Crime Alley is a narrow, rainy street of old brick buildings, fire escapes, a flickering movie theatre marquee, puddles and steam.
- Ace Chemicals is a factory by the river with tanks, pipes, chimneys and its big sign. Arkham Asylum is a grim gothic building with towers and a wall, alone on its own small island across the water.
- The scene has distinct, readable areas the camera will fly through: the downtown skyline and Wayne Tower, the rainy streets and Crime Alley, the GCPD rooftop with the Bat-Signal, Ace Chemicals on the river, and Arkham Asylum on its island.
- At 0 s it is almost bare islands in the dark river with the first foundations, the first bridge piers and construction already happening. Over the 30 seconds it grows into the full city: foundations first, then streets and towers, then bridges and the elevated train, then Ace Chemicals and Arkham, then Wayne Tower and the Bat-Signal. Construction must be clearly visible (scaffolding, cranes, blocks floating or dropping into place, sparks, welding light), not objects just popping in. Wayne Tower rises floor by floor through the video.
- At least 5 building types, plus gargoyles, water towers, street lamps, cars, trains and street detail. People walk in the streets, cars drive with headlights, a train crosses the elevated tracks, police lights flash, rain falls, a bat-shaped vehicle or a caped figure crosses the sky.
- Evening turns into a deep stormy night: during the final hero shot the city lights glow, the windows light up, the neon glows, lightning flashes in the clouds and the Bat-Signal blazes on the clouds above Wayne Tower.
- The glowing spire on top of Wayne Tower is completed near the end.
- A small HUD in the top left corner: YEAR, PEOPLE, BUILDINGS, CRIME. The numbers follow what happens on screen.

TIMING AND CAMERA
- 0 to 6 s: the whole city, the islands, the river and the bridges are in frame, the camera orbits slowly over the gothic skyline. Building is already going on at 0 s.
- 6 to 10 s: the camera swoops down through the skyline towards Wayne Tower.
- 10 to 15 s: fly low through the rainy streets and into Crime Alley.
- 15 to 20 s: rise up and pass over the GCPD rooftop with the Bat-Signal.
- 20 to 25 s: fly out over the river past Ace Chemicals to Arkham Asylum on its island.
- 25 to 30 s: finish on the final hero reveal of the whole finished city at night, the bridges and the river lit up, ending on Wayne Tower with the Bat-Signal shining in the clouds.

TECHNICAL RULES
- The page fills the window. Draw only the scene and the HUD: no titles, buttons or captions.
- Keep the top right corner (530x80 px, inset 70 px from the right edge) and the bottom left corner (490x120 px, inset 70 px from the left edge) free of the HUD, labels will be placed there.
- Expose window.setTime(t), t in seconds from 0 to 30. It sets the whole scene (construction, cars, trains, people, camera, particles, rain, light, HUD) for that moment. The same t must always give the same picture: simulate with a fixed time step and a seeded random generator, with no dependence on real time. It must work when called with increasing t in steps of 1/30.
- When setTime is not being called, play automatically and loop.

CHECK YOUR WORK
Run `python shot.py 0 6 10 15 20 25 29.9` in this folder. It renders game.html at those moments into shots/ and prints console errors. Look at the pictures, fix what is broken, ugly, hard to see, unrecognizable or empty, and check again. Stop when you are satisfied.

Everything not written above is your decision: art style details, colours, sky, lighting, effects, animation, extra life in the scene. Make it as detailed, colourful and polished as you can.

Your scene will look different from mine. Each run gives a new result.
