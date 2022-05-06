
작업순서 : 쉐이딩 된 배경 불러오기 → 쉐이딩 된 캐릭터 불러오기 → alembic 애니메이션 캐릭터 불러오기 → 스크립트로 애니메이션 캐릭터에 쉐이더 붙이기 → 쉐이딩 된 캐릭터 지우기 → hair 붙이기, fur 생성 →  alembic 카메라 불러오기 → 라이팅~ 

### 쉐이더 붙이는 스크립트 

* 쉐이딩 된 캐릭터 불러오기 → alembic 애니메이션 캐릭터 불러오기 하면 동일한 이름의 오브젝트에 ".001"과 같이 넘버가 붙는다. 이 특징을 이용한 스크립트 

```
import bpy

srcTgts = {}
for obj in bpy.data.objects:
    if obj.type != "MESH":
        continue
    if "." in obj.name:
        srcName = ".".join(obj.name.split(".")[:-1])
        if srcName not in bpy.data.objects:
            continue
        src = bpy.data.objects[srcName]
        if src not in srcTgts:
            srcTgts[src] = []
        srcTgts[src].append(obj)

for src, tgts in srcTgts.items():
    for tgt in tgts:
        tgt.active_material = src.active_material
```
예시 파일 
https://github.com/kzmdstu/vfx/blob/main/wiki_images/shader_copy_byName.zip

