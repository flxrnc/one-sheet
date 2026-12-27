# The prompts

Made for Opus 5.6. You can try them in GPT 6.3 too.

1. Send the **start prompt** first.
2. Then send one of the ten prompts.
3. Look at the picture and send the follow-ups that fit.

## Start prompt

```text
Write a Python script with numpy and numba that makes a seamless texture. No photos and no downloaded images, every pixel comes from code.
Rules for the script:
- The size is one argument. Use 1024 for tests and 4096 for the final file.
- The left edge must continue the right edge, and the top must continue the bottom. All noise, blur and distance has to wrap around. Print the difference between the two edges to prove it.
- Save five maps: color, height (32 bit), normal, roughness, metalness.
- Build the surface the way it forms in real life: first the big shapes, then the middle ones, then the fine grain. Height comes first, and color follows from height.
- After each run open the picture yourself, look at it at full size and at the size of a phone, tell me the weakest part and fix it.
```

## 1. Black opal

<img src="preview/black-opal.webp" width="260" alt="Black opal">

```text
Make black opal. Under dark glass lie many thin plates of color. Use four sizes, from large plates to tiny sparks that fill the gaps. The color rolls over inside each plate, for example from blue to green to gold, and one side of the plate fades to dark. Most plates are blue and green, a few are gold, red and pink. Add very fine parallel lines, in a new direction on every plate. Leave dark gaps, the color needs black around it.
```

## 2. Oil film

<img src="preview/oil-film.webp" width="260" alt="Oil film">

```text
Make a film of oil on a black mirror. The color comes from the thickness of the film: calculate the interference of red, green and blue light for each point, do not paint a rainbow. The thickness goes from 100 to 350 nanometers. Stir the film a few times in the code, big circles first, then small ones, so it folds into thin lines and never looks like clouds.
```

## 3. Gold leaf

<img src="preview/gold-leaf.webp" width="260" alt="Gold leaf">

```text
Make sheets of gold leaf on black lacquer. The foil is torn: the edges are ragged, small flakes lie next to them, and black shows through the cracks. The foil has fine creases, so every piece reflects in another direction. Gold is metal with a real gold color, the lacquer is not metal.
```

## 4. Liquid gold

<img src="preview/liquid-gold.webp" width="260" alt="Liquid gold">

```text
Make melted gold. Slow ripples run across it, wide ones first, then smaller ones that bend around them. No noise and no grain, the surface is perfectly smooth. All the beauty comes from the reflections, so give it a dark room with a few large soft lights.
```

## 5. Green marble

<img src="preview/green-marble.webp" width="260" alt="Green marble">

```text
Make deep green marble, almost black in the dark areas. Clouds of green come from noise that is bent by other noise three times. Add thin white veins that branch and fade, and a few gold ones that run beside them. The veins must differ in width, and most of the stone stays calm and dark. The surface is polished, the veins are slightly duller.
```

## 6. Honey onyx

<img src="preview/honey-onyx.webp" width="260" alt="Honey onyx">

```text
Make honey onyx that glows from inside. The stone is built from many thin layers that follow one slow wave, from cream to honey to dark red brown. Every layer has its own thickness. The light layers let light through, the dark ones block it. Render it with light behind the stone and real scattering inside, with a thin polish on top.
```

## 7. Window frost

<img src="preview/window-frost.webp" width="260" alt="Window frost">

```text
Grow frost on a dark blue window. Start with a few seeds. Each one grows a curved stem, the stem grows side branches at about 60 degrees, and those grow their own. A branch stops when it comes close to another one. Hundreds of thousands of thin needles, with dark glass left between the feathers. Real height, so light catches the needles from the side.
```

## 8. Lake ice

<img src="preview/lake-ice.webp" width="260" alt="Lake ice">

```text
Make clear lake ice as you see it from above. Inside are white cracks that go down like thin curtains, and columns of frozen gas bubbles, one flat bubble under another. The deeper something lies, the bluer and softer it gets. Trace the view ray through the ice in layers, so the depth is real when the camera moves.
```

## 9. Damascus steel

<img src="preview/damascus-steel.webp" width="260" alt="Damascus steel">

```text
Make damascus steel after acid. Stack a few hundred layers of two steels, then twist, press and fold the stack in the code, and cut it flat. The lines you see are the cut. Dark lines lie a little deeper and are dull, bright lines are higher and polished.
```

## 10. Heated titanium

<img src="preview/heated-titanium.webp" width="260" alt="Heated titanium">

```text
Make brushed titanium that was heated with a torch. The brush lines all run one way and are very fine. The color comes from an oxide film: its thickness grows with the heat, and the color goes from straw to purple to deep blue to pale blue. Calculate it from the thickness.
```

## Follow-ups

```text
It looks like computer noise. Find what repeats at the same size and break it: change the scale from place to place.
```

```text
Make 60 percent of the picture calm and dark. The bright details should be rare.
```

```text
Repeat the texture 3 by 3 and show me the picture. If I can see a grid, fix what gives it away.
```

```text
Look at it at 130 pixels wide, as on a phone. If the material is not clear in one second, make the main shape larger.
```

```text
Now put it on a sheet of cloth with a few deep folds and light it with one large soft light from the top left. I want to see that the relief is real.
```

<div align="center">

**Contributed by [Florence](https://github.com/flxrnc)**

</div>
