Unreal doesn't like Playstation controllers automatically. For development purposes, we've found a way to have it listen to individual devices. Hopefully a better long-term solution can be found that gives universal Dualshock support, but in the meantime here's what to do:

**FIND YOUR DEVICE'S VENDOR & PRODUCT ID**
- Go to the Devices tab on your PC's 'Bluetooth & Devices' settings.

![](https://cdn.discordapp.com/attachments/809894012135014412/1294321748040351744/image.png?ex=670a9690&is=67094510&hm=15084d5045d3372a967a6cf5b8bd2138c4f45a36735ce4b3f20bb6082fc6ddbb&)

- Go to 'More Devices and Printer Settings'.

![](https://cdn.discordapp.com/attachments/809894012135014412/1294322708846219284/image.png?ex=670a9775&is=670945f5&hm=f9cee075d8e861ff2652abf806e559308f98f3191306b2a7247d3a1ed605db47&)

- Click on the icon for your controller.

![](https://cdn.discordapp.com/attachments/809894012135014412/1294322799384723547/image.png?ex=670a978a&is=6709460a&hm=a71a381b37a3b7d39cc155ccee8f6718bab5e4a2b80341a9a7239b6858fa1871&)

- On the top 'Hardware' tab, you should see a list of devices. Select your controller and click 'properties'.

![](https://media.discordapp.net/attachments/809894012135014412/1294322835543560194/image.png?ex=670a9793&is=67094613&hm=87f0707a92f99894e4a4f1d89eee85939ee57cad735c10f5ab1123ef46a38f6d&=&format=webp&quality=lossless&width=448&height=521)

- On the 'Details' tab, select the property 'Hardware IDs'. Your Vendor ID is the 4 characters after 'VID_', and your product ID is the 4 characters after 'PID_'. Write these down!!

![](https://media.discordapp.net/attachments/809894012135014412/1294322875565740054/image.png?ex=670a979c&is=6709461c&hm=0d337efad0a20b694b8e99c5df744644cdd71769fe08bf4aec9fddd052195bf7&=&format=webp&quality=lossless&width=497&height=528)

**UNREAL SETUP**

- In Unreal, in the top bar go to Edit/Project Settings. Scroll down to Plugins/Raw Input. You should see a list of Device Configurations. Click 'Add Element'.

![](https://media.discordapp.net/attachments/809894012135014412/1294322914732150855/image.png?ex=670a97a6&is=67094626&hm=d9a6bd2c577f072a948d0edc9307e138148b876f66a08f5dc96dbf8258c31354&=&format=webp&quality=lossless&width=723&height=482)

- Fill in your vendor and product IDs. You need to format them with an '0x' before the characters.

![](https://media.discordapp.net/attachments/809894012135014412/1294322965990735923/image.png?ex=670a97b2&is=67094632&hm=301de2f052193d3d2b5f56d0627aeba317d9b1ea7c23f7de26188b2f6fabead1&=&format=webp&quality=lossless&width=883&height=372)

- Expand the 'Axis Properties' list. If using PS4, tick the 'Gamepad Stick' property on indexes 0 to 3. If PS5, it's indexes 2 to 5. For the rest, untick the 'enabled' property.

![](https://media.discordapp.net/attachments/809894012135014412/1294323016473251890/image.png?ex=670a97be&is=6709463e&hm=ee62ca2c92b1cd6bcf72135e4a2500d9e5bd91594078fcb119b4e4f76b0ad075&=&format=webp&quality=lossless&width=447&height=440)

**PS4 BUTTON GUIDE**

![](https://media.discordapp.net/attachments/809894012135014412/1296175350048620664/UE5_ps4_button_guide.png?ex=671154dd&is=6710035d&hm=56f4a6d663d5e2cbcf91a7480724e364cdd44220514a3edf2d9fb4208049c20d&=&format=webp&quality=lossless)