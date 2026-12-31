---
title: "Custom 3d printer hotend"
github: "https://github.com/Dwilem/Custom-Ender3v2-hotend"
description: "A custom ender 3v2 hotend featuring direct drive BMG extruder, V6 volcano heater, dual 5015 fans and cr-touch probe."
created_at: "2026-12-24"
total_time: "25h"
---

# December 25, 2026: Brainstorming
<!-- fabricate:entry 7709 -->

Main idea behind this project is to increase print quality and speed of my old ender 3v2. I have been fascinated by other ender 3 modifications and decided to do one myself. I had some left components from previous printer: BMG and volcano extruder. After trying to find out anything that would satisfy my criteria, I was left disappointed and decided to design hotend myself. 

![](https://fabricate.hackclub-assets.com/d0190aeae6777dac855d9b6e78adee45b549724d250e465b0e22338ae4b0c24a/image-png/image.png)

**Total time spent: 1h**

# December 25, 2026 (entry 2): Sketching
<!-- fabricate:entry 7754 -->

I started of by finding sourcing components I will be needing online. I found cheap cr-touch and dual 5015 that would allow to substantially increase performance. To begin with, I uploaded all the models in Fusion360 to see how everything will look. Unfortunately, some of the files were in .stl format, thus I had to learn how to transform them into editable objects. After tinkering around for some time, I came up with this layout. It should be compact enough to minimize ringing, while still packing performance components. 

![](https://fabricate.hackclub-assets.com/2a2c206a2b6ab01405ed720c41bf673bef4d542830922cdbc4e3d95adb5a2dcb/image-png/2026-12-25%2015_29_50-Assembly_%281%29%20%28Dwils%20Studio%29%20-%20Autodesk%20Fusion%20%28Education%20License%29.png)

![](https://fabricate.hackclub-assets.com/1099b2aa7d686392c841e627b7140c702d7d61d34108c967a752bb628c03d10a/image-png/2026-12-25%2015_29_56-Assembly_%281%29%20%28Dwils%20Studio%29%20-%20Autodesk%20Fusion%20%28Education%20License%29.png)

Probably the most inovative idea I tried adding here is putting stepper motor above rail, so the entire hotend wouln't be tilted.

**Total time spent: 1h 30m**

# December 26, 2026: Designing in CAD
<!-- fabricate:entry 7819 -->

I did some research how to approach such project, since I have never created anything as serious. I started off my making basic gantry model. After some iterations, I got something I thought would be good enough. 
![](https://fabricate.hackclub-assets.com/c4a5ec0846aec6a643c38d685b7fa9b7dce1ef2064850bd6728505bb0bf6e052/image-png/image.png)
Then, I started creating adapter for V6 heating block. For inspiration I looked at Hero Me Gen 7 parts, so I would have some what of baseline and understanding. Furthermore, I updated gantry from flat plane to have a nice bump to grab heating block neck. In the end, there will be two “clamps”, 
which would hold everything in place.
![](https://fabricate.hackclub-assets.com/a1c5f8ccca265de93b3e666a322526a607c4816df09147207c025a0ff6af60e3/image-png/image.png)

Having heating block secure, I started adding adapter for BMG extruder. Main issues I came across, were making sure it would be secure. To achieve this I added 4 screw holes to secure base to the adapter.Initially, I wanted to incorporate the volcano nozzle hotend into the entire BMG mechanism, but the gantry would have to touch build plate in this way, so I had to separate them with a small gap. For more inspiration for the extruder adapter, I looked to Hero Me Gen 7 and hotend mount, and it had a sidewall which I incorporated as well, so it would be steadier and wouldn't snap or break under pressure. After that, I made sure the NEMA 17 motor would fit and BMG would align with heating element. I also tried to make sure that the handle for filament control would be able to move without any problems. 
![](https://fabricate.hackclub-assets.com/da2c91ef45f316587c4d6d1600e7178f1438a629116f26685b187a707ffbd386/image-png/2026-12-26%2002_33_43-Assembly_%20-%20Autodesk%20Fusion%20%28Education%20License%29.png)
![](https://fabricate.hackclub-assets.com/7b31db2243e511b4fedf4373bc0502c5b0e56141c4802a3ece35a8b9fb0e2277/image-png/2026-12-26%2002_33_58-Assembly_%20-%20Autodesk%20Fusion%20%28Education%20License%29.png)
![](https://fabricate.hackclub-assets.com/03e1589646550a39348fe9970b4fd1fa83db9fbb50abe81c799c14811aad4fc4/image-png/2026-12-26%2002_34_10-Assembly_%20-%20Autodesk%20Fusion%20%28Education%20License%29.png)


After that, I decided to create a mount for 4010 fan, which would remove excess heat from the heating block. At first, I have done that by just extruding four simple columns and mounting it that way, but quickly I found out that it is unattractive and I would create turbulent air stream. 
![](https://fabricate.hackclub-assets.com/d8cc2207079bc80dbefc2f667ba1016b035c8ffac87db870cca4f4e41609ced6/image-png/image.png)

Because of that, I decided to find some inspiration online and I saw how other models guide the air towards the heating block and let it spread away. So, I tried to change the design and created loft, so it would go smoothly fan to heating bloc. This was design looked better and stiffer, moreover it would easily print in a single peace with gantry adapter. 
![](https://fabricate.hackclub-assets.com/ef47c466559519cb3b02663888b8d141d4db54bcd1e564948d4e909e521fd6bc/image-png/image.png)

After finishing the fan mount, I decided to create mounting brackets for two 5015 fans. When first sketching design, I wanted them to be on different heights, but I found out that it would require twice as much designing. I tried to create a separate adapter for the 5015 mounts, and it worked, but I noticed that could be combined with extruder adapter. This would allow them to be easily printed without having more useless mounting hardware. Because of that, I was able to make the entire design more compact. 
![](https://fabricate.hackclub-assets.com/c4a6ef977ec42fb4137d7b4435cb6b7d85283cf584ee3df26ed8cec5d09e0f9a/image-png/image.png)

![](https://fabricate.hackclub-assets.com/8d35210a8234e656a842124899af4764996ea666abb921f32083afa4f3758e30/image-png/image.png)

Lastly, I decided to start creating air ducts for the for the part cooling. And it was a huge rabbit hole. There isn't lots of information on the internet how to design air ducts, and most of the designs require CFD testing, which is also time-consuming. So, I sort of eyeballed design and would have to later confirm it, wether it works. With some tips fromm the AI, I created this sketch which should guide air just below the nozzle. 
![](https://fabricate.hackclub-assets.com/eedb66905cb9f74082052d214d4050742a1c91e36b9e87549ade4411e1cacb74/image-png/image.png)

After that, I lofted it to the to the 5015-fan adapter, and it created these nice air ducts. Have in mind, that although they look alike, they're different because fans have different spacing from the nozzle. 
![](https://fabricate.hackclub-assets.com/a144d859e7c493d2a728423e86b2177ddcd275513ede5f69d31cbe33cfe27fab/image-png/image.png)

I still need to finish the design by adding mounting points for the ducts since they aren't connected to the fan adapters. Moreover, the CR-Touch probe isn't still connected to the gantry and I would have to model that as well. Here is what I got so far:

![](https://fabricate.hackclub-assets.com/447ab726d83c0c55f1c9926c86111a0bf1ddd1621f7faa8b7eada68473f6cbab/image-png/2026-12-26%2002_42_55-Assembly_%20-%20Autodesk%20Fusion%20%28Education%20License%29.png)
![](https://fabricate.hackclub-assets.com/30b71152d4c459913911b05f5c8f3a71ec132f7ddc24e604d6814051166ef46f/image-png/2026-12-26%2002_43_02-Assembly_%20-%20Autodesk%20Fusion%20%28Education%20License%29.png)
![](https://fabricate.hackclub-assets.com/f7ba2520fc3f1ddf93fef31418de9e43c30545cccda65a2c8a8b4445db58ddf6/image-png/2026-12-26%2002_43_07-Assembly_%20-%20Autodesk%20Fusion%20%28Education%20License%29.png)
![](https://fabricate.hackclub-assets.com/e442002d1d1828366154ef734167628759ef1f6087d12e1cfead7c1c620d67ae/image-png/2026-12-26%2002_43_13-Assembly_%20-%20Autodesk%20Fusion%20%28Education%20License%29.png)

**Total time spent: 8h 30m**

# December 26, 2026 (entry 2): Finishing design
<!-- fabricate:entry 7910 -->

I continued, where I left off. I added mounting points for ducks. They are at different planes, since ducks were around different geometries. 

![](https://fabricate.hackclub-assets.com/3c4ee8c5bdbdb8edbee7a2b56095fe375735c25d49dd570d7d21d02a56f5d777/image-png/2026-12-26%2013_11_22-Assembly_%20%28Dwils%20Studio%29%20-%20Autodesk%20Fusion%20%28Education%20License%29.png)
![](https://fabricate.hackclub-assets.com/2803bc3a93c0810563d9883ccc4fcb84fcf837f71bbab1a2ab5d4b4647a3de50/image-png/2026-12-26%2013_11_27-Assembly_%20%28Dwils%20Studio%29%20-%20Autodesk%20Fusion%20%28Education%20License%29.png)

After that I made sure, there would be place for M3 brass insert on the gantry so duck could be secured.
![](https://fabricate.hackclub-assets.com/cece1d7365f7b22c38b4cec612bc6979022fd76017b69f9c13965d88d26973fd/image-png/image.png)
After finishing this, I moved on to creating adapter for CR-touch. It was relatively simple process. It will be part of gantry lowering the number of parts needed to be printed.

![](https://fabricate.hackclub-assets.com/460ca2491ad23b57d4b1f8204a7d4ce29dad9d3d90e1016e62fbbb0ce170a612/image-png/2026-12-26%2013_11_24-Assembly_%20%28Dwils%20Studio%29%20-%20Autodesk%20Fusion%20%28Education%20License%29.png)

Then some finishing touches were done: making sure all holes are accesible and wide enough, making parts easier to print by adding plat printing plane, adding passage for wires.

Here is final design:
![](https://fabricate.hackclub-assets.com/e9607ff70575684c315a368b894df9d62bebf12916482915c9f7aeb2c9ab0e4c/image-png/2026-12-26%2013_13_33-Assembly_%20%28Dwils%20Studio%29%20-%20Autodesk%20Fusion%20%28Education%20License%29.png)
![](https://fabricate.hackclub-assets.com/85eb45c52d7f238b79e8fdca7f6ef522cc46ffddf98f962bd7d144a7e103fd06/image-png/2026-12-26%2013_11_08-Assembly_%20%28Dwils%20Studio%29%20-%20Autodesk%20Fusion%20%28Education%20License%29.png)
![](https://fabricate.hackclub-assets.com/4ccf0348f63a034df58df7b56803e8e53914b6ef513a3d7e65a67105107d188d/image-png/2026-12-26%2013_11_14-Assembly_%20%28Dwils%20Studio%29%20-%20Autodesk%20Fusion%20%28Education%20License%29.png)
![](https://fabricate.hackclub-assets.com/b95b243b979b7f0a86a7a1bc3b64aed44ed663ea6f3a2363bb594ad0fdfeae88/image-png/2026-12-26%2013_11_17-Assembly_%20%28Dwils%20Studio%29%20-%20Autodesk%20Fusion%20%28Education%20License%29.png)

I will also try to do some CFD to make sure ducks are efficient.

**Total time spent: 2h**

# December 27, 2026: CFD testing
<!-- fabricate:entry 8130 -->

Before doing any printing I wanted to see whether air duct performed well, since they play pivotal role in overhang and overall speed printing. To do that I downloaded Autodesk CFD and learned how to use it. Unfortunately, there was barely any tutorials and help on youtube or internet so I was not sure how should use this software. Since I was getting errors when trying to simulate airflow, I wanted to switch software to Simflow, but after watching some tutorials on how everything works there, I sort of understood that entire process is alike. So I sticked to AutodeskCFD and after 1 hours of simulations I finally had results. Single duck:

![](https://fabricate.hackclub-assets.com/0b5e9addd3f1bdda10764afa545f212cbc3ddb524a69a310f49571546c190cc4/image-png/2026-12-27%2020_33_56-Autodesk%20CFD%202027%20%20%20Flow_2__Design%201__Scenario%201.png)

Both ducks: 

![](https://fabricate.hackclub-assets.com/1765b8a90cc414981992970dad16068c9f9f64413bd186234c47f9871a520dfb/image-png/ResultsMore.png)
![](https://fabricate.hackclub-assets.com/88fa802f6e3437b7074bcbbec137f816fa3f7363b8fcf41941ed40368a489e98/image-png/2026-12-27%2022_59_20-Autodesk%20CFD%202027%20%20%20Flow_2__Design%201__Scenario%201.png)
![](https://fabricate.hackclub-assets.com/8fcdba60afc3dc2e6d24b3cd5886eb2ada723c6dff01c1d8ab4742ba3cd5c6a5/image-png/Results.png)

After some analysis, left duck was pushing air a bit stronger and because of that there was sort of dead sport right of the nozzle. I am not sure if this particulary bad, since it allows hot air to be directed away from directly under the nozzle. Moreover, left fan is a bit blocked by extruder adapter and this could potentially recude its speed output by 15-25%.

![](https://fabricate.hackclub-assets.com/3f7b6f47c711cf13d73b0775c1decc65ffa8f025233dc1ac7669444ea3f46d39/image-png/2026-12-27%2023_12_25-Assembly_%20-%20Autodesk%20Fusion%20%28Education%20License%29.png)

To see how this would go I reran the simulation:
![](https://fabricate.hackclub-assets.com/b2e0ae2f32427d55b3aa44c82eaac813e287d78522178ad668828043a34ca8ef/image-png/image.png)
![](https://fabricate.hackclub-assets.com/83a8803fc20f88d077a243ac783c8ed4138eb1aeac352f0ee833657dd8bdabe5/image-png/image.png)

I got way cleaner and somewhat even results, although I ran this simulation for only 50 iterations as compared to the previous 200. 

Overall, I can confirm that this design will guide air just under

**Total time spent: 6h**

# December 28, 2026: More CFD and threaded inserts
<!-- fabricate:entry 8198 -->

I reran 200 itterations on new model overnight and results were a bit different. Collision point shifted left. In reality its hard to estimate where will those stream will colide, because fans will receive different amount of air. Nevertheless, air is guided under the nozzle, so thats what matters.

![](https://fabricate.hackclub-assets.com/32716b7b8933a90d824a88641c567235a49dcedebf14d52c7f69d8e318508f64/image-png/image.png)

After that I want to see what threaded insert size is the strongest, so I created simple testing model:

![](https://fabricate.hackclub-assets.com/95d487bedf22b6b19660d11de46d65202902be89be13155409821be0006638a3/image-png/image.png)

After testing out I was dissapointed to realize that threaded inserts that I have are too weak and not suitable for this job. I had the cheaper ones on the left and they would slip out from hold with more torque. 
![](https://fabricate.hackclub-assets.com/6fe9007d649aba448111b748e8f99eea078d6f44f643e9c38d74d5bebb7ae0ba/image-png/image.png)

![](https://fabricate.hackclub-assets.com/cabcbb5e81dd861393ed5067e5d946626640851673ad3ece1aa5991978a62549/image-png/image.png)

So I ordered better ones online.

After that I started updating CAD assembly. I widened all the holes and made them have a bigger countour so, threaded insert would be firm. After that I imported insert model and added them everywhere, where they will be needed in final build.
![](https://fabricate.hackclub-assets.com/88fbbc260657e481db3fdae79e212d172b9564279daa64395912f3b1ffc8ad59/image-png/image.png)
![](https://fabricate.hackclub-assets.com/d050b69d77b27c244407b8ab9c7a4dd4b3b6368f73c73aafc945fccd324b8965/image-png/image.png)
![](https://fabricate.hackclub-assets.com/6e353037ff168d15073e6ef9d04eea03bf8942417da84b3919692b013adf1146/image-png/image.png)

**Total time spent: 3h**

# December 31, 2026: Fully finished CAD and github repo
<!-- fabricate:entry 8685 -->

Today I started of by adding all the screws into threaded inserts. I made sure each of them would grab threaded insert and would go in without any resistance or collisions.
![](https://fabricate.hackclub-assets.com/1725169a35da1b803536f582ec7b46d25d4169141f7526181d8dcf217c213d17/image-png/2026-12-31%2019_26_16-Assembly_%20%28Dwils%20Studio%29%20-%20Autodesk%20Fusion%20%28Education%20License%29.png)
![](https://fabricate.hackclub-assets.com/ada45de1a61bdb5f8ce79f03a2a5491d9c7823b88c127bebded771b70b0e1d2e/image-png/2026-12-31%2019_26_20-Assembly_%20%28Dwils%20Studio%29%20-%20Autodesk%20Fusion%20%28Education%20License%29.png)
After that I started writing BOM:
![](https://fabricate.hackclub-assets.com/692f3f320ccae4558ac6a3790112686473be661e4c7391244bd1369ab79b87f5/image-png/image.png)
I seperated BOM into parts: one for the mounting parts and another for hotend parts like heating block, extruder, motor etc.

Lastly, I uploaded all the required CAD files and wrote clean README.md

**Total time spent: 3h**
