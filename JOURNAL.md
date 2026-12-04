---
title: "Mariboard"
github: "https://github.com/Nikolaossamaras/marinboard"
description: "I am building a custom keyboard"
created_at: "2026-08-28"
total_time: "12h 59m"
---

# August 29, 2026
<!-- fabricate:entry 2834 -->

Devlog 1| Hello Guys !!! Welcome to my new project where i will be making a custom keyboard inspired by the character Marin Kitagawa from My-Dress-up-darling (my favourite anime btw). Anyway what i did today was quite the most of the work ... I MADE THE PCB ... almost , what i mean is that i made the pcb , but there is an error and i don't know how to fix it. Let me explain it to you , so basicly i have putted diffrent labels to each of my matrix's column and row i named them col1 col2 ,... and row1 , row2 ... , BUT in the pcb editor the switches ALL OF THEM say col1 and in the schematic when i connected them with Label i get this errors:

![](https://fabricate.hackclub-assets.com/2fd49de32662310537669ae2dd13e34a3066e5566769bc687dc2b3ae902e02fb/image-png/Screenshot%202026-08-29%20181419.png)

![](https://fabricate.hackclub-assets.com/bf7e132b406c0487082002a3a50ad42ed498aa7ad08f2bb32dfa7e415b27b7e5/image-png/Screenshot%202026-08-29%20181401.png)

![](https://fabricate.hackclub-assets.com/aa205839c05272440cca6c84185404f663d5e5e5d147617d728f23cddd390c30/image-png/Screenshot%202026-08-29%20180857.png)

![](https://fabricate.hackclub-assets.com/b835364002fb4ba804953dd9d8971519c83387cd0ef877f308d4865ff484d479/image-png/image.png)

**Total time spent: 4h 5m**

# August 30, 2026
<!-- fabricate:entry 2833 -->

Devlog 2| Today i didn't work much as it's my grandma's birthday , but thanks to @Matze i was able to fix my schematic error special thanks to him!!! The GOAT. Anyway the problem was that i was connecting each column to row 6 and it was causing an error. Later today i will start with my pcb and probably finish it by tomorrow or the day after

![](https://fabricate.hackclub-assets.com/73c2720d1358bc5740e255d2cc110c13118ec782a4ad0abf51f1f8a47c9dab07/image-png/%CE%B5%CE%B9%CE%BA%CF%8C%CE%BD%CE%B1_2026-08-30_181652057.png)

**Total time spent: 27m**

# August 31, 2026
<!-- fabricate:entry 2832 -->

Devlog 3| I finished with the pcb and i decided to make the case out of edge cuts , as i wanted to import footprint images on my case so it would feel more out of the anime . Anyway tommorow i will start on the firmware i will probably use qmk , but if i wont i will just write the firmware in python

![](https://fabricate.hackclub-assets.com/fbee359ce6efba8adc01177ee3b90664ddc09e6769e0d536c9a2a18b001a003e/image-png/image.png)

**Total time spent: 1h 34m**

# September 1, 2026
<!-- fabricate:entry 2831 -->

Devlog 4| TOday i got sick so i couldn't get much work in , but i managed to get all the warnings (except one ) and errors clean . I also added copper layer to the top and bottom of the pcb connected to gnd , so the pcb works smoother and feel more profesianal, i was thinking of modeling a "case" for the keyboard , but only for the corners of the keyboard as i intead of keeping the silkscreen visible and the keyboard durable. I will probably write the code in python as i am more confindent in it then in qmk which i haven't understood yet and i think that i need the physical keyboard to set it up.

![](https://fabricate.hackclub-assets.com/b209b8064b3b9d8c271e55b719b34ca75987c6354639479d3b733cb017233c50/image-png/Screenshot%202026-09-01%20192503.png)

![](https://fabricate.hackclub-assets.com/4da21393bef22f1218214da1b2082af43543e310b662babfa67b615985b20e75/image-png/Screenshot%202026-09-01%20192454.png)

**Total time spent: 29m**

# September 2, 2026
<!-- fabricate:entry 2830 -->

Devlog 5 | I am still sick but i managed to do more work than yesterday , so i am happy about it . Today i made the .step files for the case of the keyboard , basicly the case is just there to protect the corners of the board as the main case is designed in Kicad and made with silicoon. My next goal is making the firmware and after that to start with my BOM and github repo. I hope i will get well soon and be able to put more work in

![](https://fabricate.hackclub-assets.com/2afa201684e5c7ea68bb7faa9f8f9e73007d82651429ccb403777a5f17dfd239/image-png/image.png)

**Total time spent: 1h 11m**

# September 3, 2026
<!-- fabricate:entry 2829 -->

Devlog 6| Today i wrote the firmware for the matrix of the keyboard , i made each press to output the column and row of the button that is pressed that later on is matched in a dictionary of inputs for the OS to handle . I also added a FN button that later on will be used to change the display of my oled screen which i haven't programmed yet. I also change the microcontroller from the normal pico to the pico W so i can connect diffrent apis for the oled screen to display. I am still sick so i didn't manage to work a lot but i am still satisfied as i did my research to find out how to code my oled display later on

![](https://fabricate.hackclub-assets.com/256c7b1c0743c69de63e21e4bf3ffa1ca2939df519aafec253dc577f744a89cd/image-png/image.png)

**Total time spent: 34m**

# September 3, 2026 (entry 2)
<!-- fabricate:entry 2828 -->

Devlog 7 | Finished with the Firmware . I added the code for the Oled display , i made it so you can change pages with the FN key by running cycles across them , what i mean is 
no click = page 1
1st click = page 2
2nd click = page 3
3rd click = page 1
4th click = page 2

The 1st page diplays a nice gif of marin kitagawa

The 2nd page diplays the Time and date

The 3rd page diplays the weather in your City

I also added some comments for the user from github to be able to edit the code easier

![](https://fabricate.hackclub-assets.com/fc88f4683e16baaaf39ed0aae7531a2ace0d22205d99cee113369e18f072100a/image-png/image.png)

**Total time spent: 1h 6m**

# September 5, 2026
<!-- fabricate:entry 2827 -->

Devlog 8| Today i wrote my README file and made the BOM for the keyboard which turned out to be quite expensive. I haven't added any photos to the README yet so i won't be sumbiting my project right now , but maybe tommorow i will do my first ship. I am better now , but i didn't have motivation to work a lot today so i worked only on my github repo

![](https://fabricate.hackclub-assets.com/67bf1c08d26ddf5950fce142c27ff5d9f26383ec4efb8f2fa3bab5a2f6411d83/image-png/image.png)

**Total time spent: 50m**

# September 7, 2026
<!-- fabricate:entry 2826 -->

Devlog 9 | Today i finished with my Readme and with the BOM . Tommorow i will do a check up to be ready for the ship

![](https://fabricate.hackclub-assets.com/eaa085280bc83ebc719c87cbfec96a708261aca072406b26cc931982e801bab6/image-png/image.png)

**Total time spent: 31m**

# September 26, 2026
<!-- fabricate:entry 2825 -->

Devlog 10 | Today i got feedback on my first ship so in today's 2 hours i pathed them up , i also found i mistake i made in my case so i redesign it. In the feedback i was asked to add key switches to my Cad , i searched up that a plugin for it exists for kicad but i couldn't use it and i though it would be easier for me to just add them manually to my Cad in Fusion360 as i had found the 3d model of the keyswitches already. I also updated my github page so the visitor can easily understand how to connect the pcb and case together (with knurled nuts M3). When i did all this changes the budget went up as i had to add new items and i had forgot to include the shipping costs in my previous ship.

![](https://fabricate.hackclub-assets.com/1961c268d9b4f813a66579997f3039d38fdec720f628a957ff58201e595e13ff/image-png/Screenshot%202026-09-26%20160520.png)

![](https://fabricate.hackclub-assets.com/c79aec3908b459235bf1e42c623c523b294bd45c3c9e58c6220a0a6694c03e2d/image-png/Screenshot%202026-09-26%20160839.png)

**Total time spent: 2h 12m**
