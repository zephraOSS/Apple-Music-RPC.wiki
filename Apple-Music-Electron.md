# Why should I use AMRPC for AME and not the integrated Discord RPC?
For a better overview, we've created a table with the differences/commonalities.

|                                         | AMRPC         | Apple Music Electron RPC |
| --------------------------------------- | ------------- | ------------------------ |
| Album/song artwork                      | ✅            | ❌                      |
| Custom RPC text                         | ✅            | ❌                      |
| Hide on pause (your choice)             | ✅            | ✅                      |
| Receives updates                        | ✅            | ❌*¹                    |
| Usable for multiple apps (iTunes, AME)  | ✅            | ❌                      |
| Listening to music together with others | ✅            | ❌                      |

_*¹ Can currently receive updates, but will be discontinued soon_

# How to use AMRPC for AME
_From version 3.2.1 and higher the plugin is installed automatically._
1. Download the file [amrpc.js](https://github.com/ZephraCloud/Apple-Music-RPC/releases/download/v3.0.0/amrpc.js)

## Windows
2. Press **WIN** + **R** and type **%appdata%**
3. Open the folder **AppleMusic**
4. Open the folder **plugins** _or create it_
5. Add the file **amrpc.js** to the folder
6. Open the AMRPC settings and select "Apple Music Electron" in the service selector
7. Restart AMRPC and Apple Music Electron