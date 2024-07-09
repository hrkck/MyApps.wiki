# Welcome to the MyApps wiki!

Here you can find an overview of the existing code. If you like to contribute to the project, you can start here!

MyApps is in its infancy and it needs your help! In the software project lifecycle of "Proof of Concept, "Prototype" and "Minimal Viable Product", it has recently reached the "Proof of Concept". So tread lightly please.

MyApps is designed to be a PWA, with many individual apps in it. It is in a way an "app of apps".

It features an 2D infinite pannable space (like Figma or Miro). Inside this 2D space, you can right click to open the context menu. Then, you can add "Apps".

Each added App is a unique instance and has its own data. You can spawn many instances of the same app (i.e. many text apps). You can drag and resize the apps in any way you want.

You can zoom in and out of the workspace. If an apps width or height is a quarter or less of the screen dimensions at any given point, then only a preview of the app is shown, in order to be efficient. You can use zoom to switch from areas to areas quickly.

MyApps uses GunDB in the backend. [GunDB](https://gun.eco/) is a decentralized graph network that provides P2P syncing. Thanks to this, it provides "offline" features out of the box. When "online" it provides powerful syncing features. MyApps takes advantage of this to be completely privacy friendly, truly serverless or backendless, and also provides powerful collaborative features.

Upon entering MyApps, you are automatically assigned a username and password. See "Settings" to see the details. Alternatively, you can simply write a new username and password and "register" a new user. You can also login from other devices to enjoy the sync features. Users are also managed by GunDB, thanks to its encryption module called [SEA](https://gun.eco/docs/SEA). 


