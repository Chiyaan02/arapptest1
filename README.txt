AR project made with AR Studio

Folder contents
  index.html    the AR viewer page (open this on a phone)
  targets.mind  MindAR tracking data for your picture
  target.*      the original picture to print
  assets/       your 3D models, videos, images and audio

Put it online (GitHub Pages)
  1. Create a new public repository on GitHub.
  2. Upload everything inside this folder (keep the assets folder).
  3. Settings > Pages > Deploy from branch > main > / (root) > Save.
  4. Open the https link it gives you on your phone and tap Start AR.

Notes
  Camera only works over HTTPS (or localhost). Double-clicking index.html will not work.
  To test on a computer: run  npx serve  or  python -m http.server  in this folder, then open http://localhost.
  Use .glb models; .gltf files that need separate .bin or texture files will not load.
