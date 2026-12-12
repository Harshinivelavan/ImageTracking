# Marker based WebAR

## AIM:

To create a marker-based WebAR experience using MindAR and Three.js, which detects an image marker and overlays an animated drummer raccoon model that plays background music when the marker is visible.

## ALGORITHM:

1.Initialize Environment: Import Three.js and MindAR libraries and create a MindARThree instance with the marker file (marker.mind).

2.Setup Scene: Get the renderer, scene, and camera; add a HemisphereLight for illumination.

3.Load Marker and Model: Create an anchor for the image marker and load the drummer raccoon 3D model (.glb) using GLTFLoader.

4.Add Animation: If the model contains animations, play them using THREE.AnimationMixer.

5.Add Audio: Load and attach background music that plays when the marker is detected and pauses when it’s lost.

6.Start AR and Render Loop: Start MindAR tracking and continuously render the scene, updating animations in real time.

## PROGRAM:

index.html

~~~
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <script src="./libs/mindar/mindar-image-three.prod.js"></script>
    <script src="./main.js" type="module"></script>
    <style>
      html, body {
        position: relative;
        margin: 0;
        width: 100%;
        height: 100%;
        overflow: hidden;
      }
    </style>
    <link rel="icon" href="data:,">
  </head>
  <body>
  </body>
</html>
~~~

main.js

~~~
import {loadGLTF, loadAudio} from "./libs/loader.js";

const THREE = window.MINDAR.IMAGE.THREE;

document.addEventListener('DOMContentLoaded', () => {
  const start = async() => {
    const mindarThree = new window.MINDAR.IMAGE.MindARThree({
      container: document.body,
      imageTargetSrc: './asserts/musicband.mind',
    });
    const {renderer, scene, camera} = mindarThree;

    const light = new THREE.HemisphereLight(0xffffff, 0xbbbbff, 1);
    scene.add(light);

    const gltf = await loadGLTF('./asserts/models/musicband-raccoon/scene.gltf');
    gltf.scene.scale.set(0.1, 0.1, 0.1);
    gltf.scene.position.set(0, -0.4, 0);

    const anchor = mindarThree.addAnchor(0);
    anchor.group.add(gltf.scene);

    const audioClip = await loadAudio("./asserts/sounds/musicband-background.mp3");
    const listener = new THREE.AudioListener();
    const audio = new THREE.PositionalAudio(listener);

    camera.add(listener);
    anchor.group.add(audio);

    audio.setRefDistance(100);
    audio.setBuffer(audioClip);
    audio.setLoop(true);

    anchor.onTargetFound = () => {
      audio.play();
    };
    anchor.onTargetLost = () => {
      audio.pause();
    };

    const mixer = new THREE.AnimationMixer(gltf.scene);
    const action = mixer.clipAction(gltf.animations[0]);
    action.play();

    const clock = new THREE.Clock();

    await mindarThree.start();
    renderer.setAnimationLoop(() => {
      const delta = clock.getDelta();
      gltf.scene.rotation.set(0, gltf.scene.rotation.y + delta, 0);
      mixer.update(delta);
      renderer.render(scene, camera);
    });
  };
  start();
});

~~~

## OUTPUT:


<img width="818" height="635" alt="image" src="https://github.com/user-attachments/assets/c0bbc4ae-fcc2-4343-ac74-5125a24f37dd" />


## RESULT:

The experiment successfully demonstrates marker-based AR using MindAR and Three.js.


