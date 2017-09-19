## Cesium Update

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