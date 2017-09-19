[![Korean](https://img.shields.io/badge/language-Korean-blue.svg)](#korean)
[![Englsh](https://img.shields.io/badge/language-English-orange.svg)](#english)
[![Japan](https://img.shields.io/badge/language-Japan-red.svg)](#japan)
<a name="korean"></a><br>
<b>1. mago3D 소스 추가</b> <br> <br>
 Cesium에서 Scene.js파일을 수정합니다. function executeCommands 부분에 mago3D 실행하는 소스를 추가해줍니다. <br>
 mago3D 실행 소스: 
```javascript
if(scene.magoManager != undefined) {
			  scene.magoManager.start(scene, pass, i, numFrustums);
			} 
```
<img src="https://github.com/Gaia3D/mago3djs/blob/feature/readme/images/ko/homepage/readme.png" style="width:800px;">
<br><br>
<b>2. Cesium Gulp Build </b><br><br>
 Scene에 mago3D 실행 소스를 추가한 다음에 gulp.task(minifyRelease)를 실행합니다. 
 buil된 Cesium폴더를 mago3DJs -> src -> engine 폴더 안에 전에 있던 cesium폴더를 삭제한 다음 추가합니다.

<br><br><br><br><a name="english"></a>
<b>1. Add mago 3D source</b> <br> <br>
Modify the Scene.js file in Cesium. Add the source that executes mago3D to the function executeCommands part. <br>
 mago3D Run Source:
```javascript
if(scene.magoManager != undefined) {
			  scene.magoManager.start(scene, pass, i, numFrustums);
			} 
```
<img src="https://github.com/Gaia3D/mago3djs/blob/feature/readme/images/ko/homepage/readme.png" style="width:800px;">
<br><br>
<b>2. Cesium Gulp Build </b><br><br>
Run gulp.task (minifyRelease) after adding the mago3D executable source to the Scene.
 Delete the cesium folder and delete the previous cesium folder in the mago3DJs -> src -> engine folder.


<br><br><br><br><a name="japan"></a>
<b>1. mago3Dソースの追加</b> <br> <br>
 CesiumでScene.jsファイルを変更します。 function executeCommands部分にmago3D実行するソースを追加します。 <br>
 mago3D実行ソース：
```javascript
if(scene.magoManager != undefined) {
			  scene.magoManager.start(scene, pass, i, numFrustums);
			} 
```
<img src="https://github.com/Gaia3D/mago3djs/blob/feature/readme/images/ko/homepage/readme.png" style="width:800px;">
<br><br>
<b>2. Cesium Gulp Build </b><br><br>
Sceneにmago3D実行ソースを追加した後でgulp.task（minifyRelease）を実行します。
 builされたCesiumフォルダをmago3DJs  - > src  - > engineフォルダ内にあったcesiumフォルダを削除して追加します。