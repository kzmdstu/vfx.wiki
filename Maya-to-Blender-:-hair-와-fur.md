## Hair생성 - HairNet Addon 사용 

* Maya XGEN hair curve를 받아서 blender hair를 심었다. 
* HairNet Addon 사용법 참고  --> https://youtu.be/j6r2W6x_lAw
* Hair가 될 curve와 Hair를 심을 mesh 모두 Apply를 해야 에러가 안난다. 
* Hair가 될 curve가 여러개일 경우 같은 개수의 vertex를 가지고 있어야 한다. 그래서 아래와 같은 방법으로 Resample 해서 mesh로 바꾸고 HairNet에선 Fibermesh 옵션으로 헤어를 생성했다. 
<img src="https://github.com/kzmdstu/vfx/blob/main/wiki_images/GeometryNodes_resampleCurves.png" width="800"> 

> curve들을 collection을 안에 몰아넣고, plane을 하나 생성해서 Geometry Node에서 Resample 처리 

 
## Hair를 애니메이션 shot의 캐릭터에 붙이기 

* alembic으로 매 씬의 애니메이션을 불러오기 때문에 해당 샷별로 hair를 따로 넣어주어야 한다. 
* alembic으로 불러온 object에는 transform 정보가 없기 때문에 hair 위치를 맞춰주기 위해서 maya에서 T-pose로 0frame에 키를 하나 줘서 불러와서 hair를 붙이고 (vertex parent) 1frame으로 이동시켜서 애니메이션 초기 위치로 맞추고, 페어런츠 떼고, 애니메이션 데이터에 위치 맞춘 헤어를 다시 페어런츠 해주었다.

## Fur를 애니메이션 shot에서 새로 생성하기 

* Fur는 두피와 다르게 변형되는 오브젝트라서 parent할 수 없다. 
* Maya에서 기존의 애니메이션을 모두 101frame 에서 시작하게 미루고 1frame 에서 T-pose로 만들어서 서서히 애니메이션 시작 위치로 변하게 만들어 주었다. 

### Maya MEL스크립트 - 모든 애니메이션을 101frame에서 시작하게 미루기 
```
select -all;
keyframe -edit -includeUpperBound true -relative -option over -timeChange 100;
select -cl

```
### Maya Python스크립트 - 선택한 캐릭터를 1frame에서 T-pose취하게 만들기
```
import maya.cmds as cmds

def t_pose():
    sel = cmds.listRelatives(allDescendents=True, fullPath=True, typ="nurbsCurve")
    sel = cmds.listRelatives(sel, parent=True, fullPath=True)
    cmds.select(sel)
    first_key = None
    for s in sel:
        keys = cmds.keyframe(s, q=True)
        if not keys:
            continue
        k = keys[0]
        if first_key is None:
            first_key = k
        elif k < first_key:
            first_key = k
    if first_key is not None:
        cmds.currentTime(first_key)
        cmds.setKeyframe()
    cmds.currentTime(0)
    cmds.move(0, 0, 0, localSpace=True)
    cmds.rotate(0, 0, 0)
    cmds.scale(1, 1, 1)
    cmds.setKeyframe()

t_pose()

```

* 변경된 animation을 alembic으로 블랜더로 불러서 T-pose상태(1 frame)에서 XGEN curve(geometryNode에서 Resample 한)를 불러서 hairNet으로 hair를 생성
* 생성된 hair는 한번 Disconnect Hair했다가 다시 Connect Hair 해야함 - 이유는 알수 없음, 안 할 경우 에러 생김 
* curve가 충분한 hair와 다르게 fur는 curve갯수가 부족해서 Children을 interpolated로 해주고, Vertex Groups에 density로 Weight paint를 해줘야 한다. 
<img src="https://github.com/kzmdstu/vfx/blob/main/wiki_images/Fur_weightPaint.png" width="800">

 