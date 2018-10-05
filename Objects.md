
## 오브젝트

게임 내에 존재하는 모든 오브젝트들의 기본 클래스 입니다. 오브젝트 클래스는 공통적인 프로퍼티들을 가지고 있습니다.

오브젝트는 [게임 모듈](Game_Module)의 [오브젝트 컨트롤러](Object_Controller)가 생성/삭제를 전담하기 때문에 사용자가 코드 상에서 직접 인스턴스를 생성하는 것은 추천되지 않습니다.

기본적을 오브젝트는 형태(사이즈, 모델링 등)를 지니지 않습니다. 형체를 지닌 오브젝트는 [게임 오브젝트](Game_Object)를 사용하여 만들 수 있습니다.

### Object 프로퍼티 목록

| Property명 | Property타입 | 설명 |
| ---- | ---- | ----|
| obj_name | String | 오브젝트명 |
| obj_unique_id | String | 오브젝트 고유ID |
| obj_position | Position | 오브젝트 좌표 |
| obj_stat | [Stat]([Stat]) | 오브젝트 스탯 |
| obj_children | [Object] | 하위 오브젝트 리스트 |

### Object 메소드 목록

| Method명 | Parameters | Returns | 설명 |
| ---- | ---- | ---- | ---- |
| | | | |