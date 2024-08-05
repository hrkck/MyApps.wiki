# Welcome to the MyApps wiki!

Here you can find an overview of the existing code. If you like to contribute to the project, you can start here!

MyApps is in its infancy and it needs your help! In the software project lifecycle of "Proof of Concept, "Prototype" and "Minimal Viable Product", it has recently reached the "Proof of Concept". So tread lightly please.

MyApps is designed to be a PWA, with many individual apps in it. It is in a way an "app of apps".

MyApps is a "situational software", but it is designed to be everything for everyone. However it is exactly what it needs to be for any given person, not more. As of September 2024, it is a note taking app and a reference image management app. 

It features an 2D infinite pannable space (like Figma or Miro). Inside this 2D space, you can right click to open the context menu. Then, you can add "Apps".

Each added App is a unique instance and has its own data. You can spawn many instances of the same app (i.e. many text apps). You can drag and resize the apps in any way you want.

You can zoom in and out of the workspace. If an apps width or height is a quarter or less of the screen dimensions at any given point, then only a preview of the app is shown, in order to be efficient. You can use zoom to switch from areas to areas quickly.

MyApps uses GunDB in the backend. [GunDB](https://gun.eco/) is a decentralized graph network that provides P2P syncing. Thanks to this, it provides "offline" features out of the box. When "online" it provides powerful syncing features. MyApps takes advantage of this to be completely privacy friendly, truly serverless or backendless, and also provides powerful collaborative features.

Upon entering MyApps, you are automatically assigned a username and password. See "Settings" to see the details. Alternatively, you can simply write a new username and password and "register" a new user. You can also login from other devices to enjoy the sync features. Users are also managed by GunDB, thanks to its encryption module called [SEA](https://gun.eco/docs/SEA). 

MyApps is being developed with speed and offline user experience in mind. In any computer or network, it should load extremely fast. I try to keep the size of the entire project as low as possible, and as dependency free as possible. It is essentially a "Static" website.

I am coding it in Svelte 4. I really enjoyed using Svelte's features in this project. The fact that Svelte is a  _compiler_ and not a front-end framework makes it a perfect fit for my project. Afterall I am designing a "static" PWA and Svelte builds me a static HTML CSS and JS bundle. And of course, thanks to its 'reactivity' features, it allows me to create a very interactive PWA.

Currently MyApps only exists under the URL "hakkisapps.labb.top". That's my name in it, "Hakki's Apps", which is a temporary name for the project. I will soon buy a new domain name for it. I built MyApps, so I called it MyApps. Since it is licensed under AGPL, it is also yours, so you can call it MyApps as well.

The idea of MyApps struck my mind as follows: I had several different, unrelated App ideas to build. I had questions in my mind about compatibility between different phones, computers and so on. I had questions about the design and code of each App idea. Then I thought to myself: Can't I build it all together? What kind of a User Interface must I come up with to accommodate such an endearing goal? The goal of creating many apps all in once place?

Ideas gave birth to other ideas, and I have finally settled with the idea of creating instances of Apps in a 2D infinite area, with full Offline capability and syncing capability. I am huge fan of self-hosting backendless apps. So I quickly discovered GunDB, and I must say, it is MORE than I could ever ask for. It is a truly fantastic piece of technology and it is what allowed me to lay the foundations of MyApps.

So far, I have written 3 Apps in MyApps. The image reference tool, the most important App to me at the moment, allows you to organize bunch of images in one place, so you can look at them. If you have done 2D or 3D art, I don't need to explain you why such a simple app is useful. It allows you to quickly get inspiration from your image board and organize your references. The initial goal in my mind was to record Blender Tutorials with [PureRef](https://www.pureref.com/). Now PureRef is a very good piece of software but I realized it was closed sourced and it is a desktop app too. I sometimes have difficulties obtaining it on my Archlinux distro. So making an open source image reference app was one of my ideas. But I have managed to go further: I have built foundations of MyApps and also wrote an image reference app in it. Soon I am planning to begin my Blender Tutorials where I use this Image Reference Tool.

Everything in this project is very new! Expect very wild changes. If you would like to save me from my own mess, and help me out, Please Don't Hesitate To Do So.

You can find more information about me from my personal blog: [https://ideasofhakki.com](https://ideasofhakki.com)

Until then, take care!

- Hakki



