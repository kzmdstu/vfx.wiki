## alembic 사용
<img src="https://github.com/kzmdstu/vfx/blob/main/wiki_images/abc_export_maya.png" width="400">

* 리깅이 깨지지 않고 애니메이션이 잘 넘어온다. - fbx 는 리깅과 축, 스케일 문제가 생긴다. 
* maya의 옵션에서 UVwrite를 켜줘야 UV가 넘어온다. 
* blender에서는 cache의 형태로 불러와지기 때문에 transform에 정보가 남지 않는다- hair를 parent해줄때 vertex parent를 한 이유 
* material정보는 넘어오지 않는다. 

## Maya_vray shader 컨버팅 
<img src="https://github.com/kzmdstu/vfx/blob/main/wiki_images/Principled_BSDF_cycles.png" width="400">

* Base Color : Diffuse Color + Reflection Color(or Specular Color) - 오브젝트의 베이스 톤
* Subsurface Color : 피부 재질인 경우 붉은 피부속 맵 연결 Subsurface값으로 강도 조절 
* Emission : 발광색 연결 Emission Strength로 강도조절 

위 3개의 속성만 color값이 연결된다. 나머지 속성엔 color로 연결해도 단일 value로 사용됨 

* Metalic : 금속재질일 경우 사용하는 속성 - 디퓨즈 베이스의 메터리얼에선 0 
* Roughness : Glossiness(반짝임)와는 반대되는 거친 정도 - Glossiness를 color ramp로 뒤집어서 사용, 최저와 최고값만 조정 
* Normal : 맵 연결할때 color space 를 꼭 Non-Color로 

* Mix shader : 금속과 비금속이 섞여있는 재질은 제공받은 IOR맵을 조절해서 factor로 이용해서 두개의 shader로 작업하는게 편했다. 
