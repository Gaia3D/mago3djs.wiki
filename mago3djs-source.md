| src   |  설명    |
| -------------| ------------- |
| Accesor.js | 공간 데이터 x, y, z, R, G, B 칼라 같은 것을 저장하는 데이터 모델|
| Atmosphere.js | 현재 x, 구름표시|
| FBO.js | Frame Buffer(모니터) WebGL이 버퍼안에 들어 있는 3D 데이터를 화면의 2D 텍스처에 표시하는 텍스처|
| Geometry.js | 3D 데이터를 관리하기 위한 container|
| GeometryModifier.js | |
| GeometryUtil.js ||
| Line.js | 3차원에서 라인을 표시|
| ManagerFactory.js | 화면의 특정 위치 내에 표시 하고 싶은 3D 데이터를 서버로부터 가져와서 표시해줍니다.(없는경우 비 표시)|
| MultiThread.js| x|
| NeoTexture.js | 3D_Object에 붙이는 이미지들을 가지고 있는 클래스|
| Plane.js|  3D 에서의 면을 표시|
| Point3D.js| 3D 에서의 포인트를 표시|
| PostFxShader.js| 3D 데이터를 frame buffer 에 표시할 때 어떤 role rule 가지고 픽셀의 색깔을 뽑아냅니다.|
| ReaderWriter.js| 3D 데이터를 읽음. 서버에서 데이터를 요청하면 array 덩어리로 오면 그걸 파싱합니다.|
| Renderer.js| 3D 데이터를 화면에 rendering|
| Selection.js | 현재 x|
| Shader.js| PostFxShader랑 기능은 같지만 rendering 하기전에 다른 temp 장소에서 rendering 한 후에 그걸 실제 위치에 rendering 하면서 temp rendering 참조 하는게 PostFXShader 이고 안하는게 Shader 입니다.|
| VBOManager.js| 3D 에서의 포인트를 표시|
| WebWorker.js | 사용안함|
| Constant.js | 상수 설정|
| Config.js| mago3d 환경 설정 |