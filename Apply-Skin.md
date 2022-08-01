# 스킨 적용하기

**경고** Puyo VS 2는 아직 개발 중입니다. 게임이 안정적이지 않을 수 있습니다.

Puyo VS에는 캐릭터 스킨, 배경, 뿌요에 별도의 스킨을 적용할 수 있습니다.

## 캐릭터 스킨 적용

아래의 방법 1, 방법 2 중 하나를 이용해 스킨을 적용할 수 있습니다.   
마지막으로 Puyo VS의 설정에서 캐릭터 표시를 설정할 수 있습니다.   
캐릭터가 적용되어 있어야 설정에서 선택이 가능하며, 선택한 이후에 인게임에 표시됨을 유의해 주세요.

### 방법 1: 스킨을 다운로드해 적용

스킨은 [Puyo VS 공식 홈페이지](https://puyovs.net/download.html)와 [Puyo Nexus 위키](https://puyonexus.com/wiki/Puyo_Puyo_VS_2_Mods)에서 다운받을 수 있습니다.

다운받은 스킨을 `User/Characters` 폴더에 **압축을 해제하여** 넣어주세요.

예시: [PP20] Arle (아르르::뿌요뿌요!! 20주년 기념판)
```raw
PuyoVS.exe | PuyoVS.app | etc.
User
├─Backgrounds
├─Characters
│ └─[PP20] Arle
│   ├─Voice
│   ├─field.png
│   ├─icon.png
│   ├─name.png
│   └─select.png
├─Music
├─Puyo
└─Sounds
```

### 방법 2: 만들기 (Windows 전용)

이 방법은 수정에도 이용됩니다. 참고하세요.

1. 상단의 Puyo Nexus 링크에서 Folder Editor를 다운받습니다.
2. 압축을 해제합니다. 내부에 DLL 파일이 있어 압축 해제 후 정상 동작합니다.
3. 실행하면 Puyo VS 프로그램이 있는 경로를 선택해 줍니다.
4. New Character를 선택합니다. 기존 캐릭터를 수정하려면 드롭다운 메뉴를 이용하세요.
    > Tip: 드롭다운 메뉴에 캐릭터가 표시되지 않는다면, `방법 1`에 따라 캐릭터를 다시 적용해주세요.
5. 우측의 Voices에 각각의 항목마다 WAV 파일을 적용합니다. 파일 이름은 자동으로 조정됩니다.
6. Field Background에 필드 배경을, Select portrait에 캐릭터의 대표 이미지를,   
Name에 이름을, Icon에 선택 창에 표시할 캐릭터의 아이콘을 선택해 적용합니다.   
넷 다 PNG 파일만 가능합니다.
7. Apply를 눌러 저장합니다.

#### 엑스트라: 애니메이션 추가/수정하기

경고: 이 방법은 고급 이용자에게만 적합합니다. 자신만의 캐릭터를 적용할 때 유용하지만 또한 매우 어렵습니다.

필자도 이걸 완전히 이해하지 못했기에... 프로그램에 동봉된 도움말을 참조하세요.

## 배경 추가

TL;DR

## 뿌요 추가

TL;DR