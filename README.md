# gemini-canvas-mission

Gemini Canvas 미션 결과물을 관리하는 저장소입니다.

## 목적

- Gemini Canvas로 제작한 웹앱 결과물을 기록하고 공유합니다.
- 앱별 요구사항, 배포 링크, 회고를 일관된 형식으로 남깁니다.

---

## 목차
- [유틸리티 앱: 시스테밀](#앱-이름-시스테밀systemeal)
- [학습 앱: 이쟈부터 네 이름은 JVM이여](#앱-이름-이쟈부터-네-이름은-jvm이여you-jvm-ok)
- [게임: 나를 찾아줘](#앱-이름-나를-찾아줘find-me)
- [페어 프롬프트 릴레이: 우테코 밥친구](#앱-이름-우테코-밥친구)

---

## demo videos

<table width="100%">
  <tr>
    <td align="center" width="50%">
      <strong>🍱 Systemeal</strong><br>
      <video src="https://github.com/user-attachments/assets/8826fc79-92d1-4baa-892c-501f757b1c42" width="100%" muted autoplay loop playsinline></video>
    </td>
    <td align="center" width="50%">
      <strong>🔍 FindMe</strong><br>
      <video src="https://github.com/user-attachments/assets/1bd3fa77-3c7b-4b13-b793-ce7ed3c72220" width="100%" muted autoplay loop playsinline></video>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>☕️ you, jvm. ok?</strong><br>
      <video src="https://github.com/user-attachments/assets/1ad221f9-fe12-42f9-b24c-79c0f2feb274" width="100%" muted autoplay loop playsinline></video>
    </td>
    <td align="center" width="50%">
      <strong>🍚 bobfriend</strong><br>
      <video src="https://github.com/user-attachments/assets/6913ee80-805d-4354-a7f5-7a9e65b23ce1" width="100%" muted autoplay loop playsinline></video>
    </td>
  </tr>
</table>

## 시스테밀(Systemeal)

### 배포 링크

https://gemini.google.com/share/5a4e9d266fcc

### 미리보기

![systemeal-preview](assets/systemeal-preview.png)

---

## 앱 이름: 나를 찾아줘(find me)

오고가며 익숙해진 우테코 크루, 인사를 건네고 싶은데 닉네임을 몰라서 뭐라 부를지 모르겠다!

오늘 퇴근할 땐 꼭 `나를 찾아줘` 게임하면서 외워야지!

### 배포 링크

https://gemini.google.com/share/af61d1ec5166

### 미리보기

![findme-preview](assets/findme-preview.png)

### 사용 예시

<video src="assets/findme-demo.mp4" controls width="100%" muted playsinline></video>

---

## 앱 이름: 이쟈부터 네 이름은 JVM이여(you, jvm. ok?)

> 오늘은 우테코 첫 출석날이다. 그런데 아침에 눈을 뜨고 보니 갑자기 공사 현장에 있게된 것이 아닌가!
> 
> 저 험악하게 생긴 아저씨가 자꾸 내 쪽을 보며 "어이 j씨~"라며 누군가를 부른다.
> 
> 잠깐, 설마 나를 부르는 거야?! 저는 j씨가 아니라 루드비코라고요!! 공부하러 왔지. 공사일 하러 온 게 아니란 말이에요~~. TㅅT

### 배포 링크

https://gemini.google.com/share/e93752d09e5c

### 미리보기

![youjvmok-preview](assets/youjvmok-preview.png)

---

## 앱 이름: 우테코 밥친구

### 배포 링크

https://gemini.google.com/share/43eba2cdca1d

### 미리 보기

![bobfriend-preview](assets/bobfriend-preview.png)

![bobfriend-root](assets/bobfriend-root.png)

### 페어 프롬프트 릴레이 회고

#### 페어

[@아론](https://github.com/sun007021)

#### 회고

혼자서 AI 프롬프트를 작성할 때도 나름 빠뜨리는 부분없이 섬세하게 작성한다고 생각을 했었다.

하지만 (당연하게도) 나와는 관점과 시각이 다른 페어가 옆에서 네비게이터 역할을 하니 내가 놓쳤던 부분들이 있음을 인지할 수 있었다.

내 경우에는 관리자 계정에서 사용자들의 설정값만 변경할 수 있도록 하면 된다고 판단했지만,
페어가 관리자 화면에서 즉시 밥친구 매칭을 할 수 있는 기능이 있어야 테스트가 편할 것이라고 제시해준 것이 그 예이다.

AI 활용으로 1인 생산성이 증가한다고 이전에 하던 인간 동료와의 협업이 불필요한 것이 되지는 않는다.

이번 릴레이 경험처럼 한 사람의 관점만으로 AI에게 프롬프팅을 한다면 AI역시 항상 비슷한 연산만을 수행할 뿐이다.

결국 좋은 프로덕트를 만들기 위해서는 다양한 경우와 목표 사용자들을 고려해야 하며, 출시 전 우리 주변에서 가장 빠르고 신뢰도 높은 사용자는 동료일 확률이 높다.

---

## 사용자 피드백 기반 개선

02월 28일(금) 데모 데이, 연극조 내에서 자랑하고 싶은 앱 1개를 시연하고 그에 대한 한 줄 피드백을 받는다. 그리고 이를 기반으로 개선한다.

### 기준 피드백

https://github.com/woowacourse/gemini-canvas-mission/pull/114#discussion_r2862027735

#### 프롬프트

```text
반갑다! 크루들에게 피드백을 요청한 결과를 기반으로 너에게 개선을 요청할게.

틀린 답을 입력했을 때 단순히 틀렸다고만 하지 말고, 약간 츤데레 스타일로 자바 공식문서나 baeldung, geeksforgeeks 등 신뢰도 높은 관련 레퍼런스를 찾아서 링크로 제공해주면 좋겠어.
```

#### Before & After

<table width="100%">
  <thead>
    <tr>
      <th align="center">Before</th>
      <th align="center">After</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="50%" align="center">
        <img src="assets/youjvmok-improve-before.png" width="100%" alt="Before">
      </td>
      <td width="50%" align="center">
        <img src="assets/youjvmok-improve-after.png" width="100%" alt="After">
      </td>
    </tr>
  </tbody>
</table>

---

## AI 사용 일지

대상 앱: 시스테밀(Systemeal)

### 1. 초기 프롬프트

```markdown
# 서론

반갑다. 내가 자취를 시작한 이후로 알리오올리오와 닭가슴살 구이 등 아침과 저녁을 조리해서 먹고 있어.

이 과정에서 식재료를 얼마에 샀고, 얼마나(몇 회 또는 며칠, 몇 달) 사용할 수 있는지 체계적으로 관리하고 싶은 욕구가 생겼어.

그래서 기존에는 첨부한 사진처럼 표로 관리했는데, 이렇게 하니까 횟수 카운팅도 내가 하나하나 지웠다가 적어야 되고, 가끔 카운팅을 한 건지 아닌지도 헷갈리더라고.

내 욕구를 충족시키면서도 기존의 표 관리의 불편함을 해소할 수 있는 유틸리티 앱을 만들고 싶어.

아래에서는 내 요구사항을 더 체계화해서 전달해줄게.

# 기술 스택

- JavaScript나 React를 위주로 제미나이 앱으로 바로 배포할 예정이고, 모바일 사용자도 사용하는데 문제가 없게끔 하는게 목표야.

# 필수 기능

- 휴지통을 **비우거나**, 휴지통에 있는 식재료를 **복원**한다.
- 등록된 식재료를 **관리**한다.
    - 기존 속성을 수정한다.
    - 사용 횟수 속성을 버튼을 눌러 1만큼 증가시킨다.
        
        *1보다 큰 횟수만큼 증가시키거나, 감소시키기를 원한다면 수정 기능을 이용한다.
        
- 관리할 식재료를 **등록/삭제**한다.
    - **등록**시에는 이름, 구매 가격, 구매 링크를 설정할 수 있다.
    - **삭제**한 식재료는 휴지통으로 이동한다.
- 식재료는 **이름(필수)**, **구매 가격(선택)**, **구매 링크(선택)**, **사용 횟수(초기값 0)**를 속성으로 가진다.
    - 사용 횟수 속성은 마지막 수정 기록(날짜, 시각, 수정 정보(직전 값으로부터의 증가/감소량))을 포함한다.
    - **속성값 제한**
        - 이름은 20자를 초과할 수 없다.
        - 구매 가격
            - 음수일 수 없다.
            - int 범위 내여야 한다.
        - 구매 링크는 500자를 초과할 수 없다.
        - 사용 횟수
            - 음수일 수 없다.
            - int 범위 내여야 한다.

# UI, UX

- 메인 화면에서는 등록한 식재료를 **최근 추가순**으로 하여 **리스트 형태**로 나타낸다.
    - 각 리스트 항목의 우측에는 **순서를 사용자 지정으로 변경**할 수 있는 가로줄 세 개 아이콘이 상-하로 위치한다.
        - 해당 아이콘 부분을 클릭하여 움직이면 해당 리스트 항목의 순서를 변경할 수 있다.
- 닭가슴살, 기름(올리브유), 파스타, 새우 등 기본적인 식재료에 대한 **작은 아이콘을 앱에서 기본으로 제공**한다. 사용자는 이를 이용하여 식재료를 직관적으로 확인할 수 있다.

# 제한 사항

- 아직 없음
```

### 2. 프롬프트 개선 과정

- 문제 상황: 버리기 기능을 식재료 상세 설정 화면으로 진입해야만 사용할 수 있어서 불편함
  - 해결: 메인 화면에서 식재료 리스트 항목을 좌에서 우로 밀었을 때도 휴지통 아이콘이 나타나도록 요청

- 문제 상황: 부제목에 구매한 제품명 전체를 작성하려고 하는데, 20자로 부족한 경우가 많았음
  - 해결: 글자 수 제한을 50자로 상향 조정

- 문제 상황: 해당 식재료와 관련된 설명을 적을 곳이 없음
  - 해결: 상세 설명 속성을 추가

- 문제 상황: 닭가슴살로 사용하려던 아이콘이 치킨같이 보임
  - 해결: 닭가슴살 아이콘에 대한 레퍼런스를 전달하며 수정 요청

### 3. 효과적이었던 프롬프팅 전략

- 효과가 있었던 방식: AI가 공유 DB를 제대로 설정하지 못한다는 답변을 줬을 때,
  gemini canvas 고객센터의 'firebase의 공유 기능을 통해 여러 사용자가 데이터를 공유 가능...' 문구를 근거로 제시하며 재요청하니 목표를 달성할 수 있었음
- 효과가 없었던 방식(위 경우와 연계): 단순히 '여러 사용자가 사용할 수 있도록 해달라'고 요청하니 목표를 제대로 달성하지 못함

### 4. 배운 점

변경할 부분, 유지할 부분 등을 명확히 정해주자. 달성하고 싶은 목표를 도울 수 있는 도구에 대한 공식문서를 근거로 첨부하면 AI가 해당 정보를 활용하여 더 좋은 결과물을 낸다.

### 5. 리뷰어에게 피드백 받고 싶은 포인트

안녕하세요, 리뷰어님!

AI에게 프롬프트로 전달할 공식 문서나 이미지 레퍼런스 등을 찾는 행위에 사용하는 시간을 더 줄일 방법이 없을지 알고 싶습니다.

현재 생각으로는 'ㅁㅁ 공식 문서 참고해서 구현해'와 같이 '공식 문서를 찾는 것까지 AI에게 일임하면 생산성이 늘어나지 않을까'하는 생각과,
'그래도 공식 문서 정도는 내가 직접 확인하고 전달해야 오류를 일으킬 가능성이 적고, 하는 김에 공식 문서 읽는 법에 대한 훈련도 할 수 있다'는 생각이 공존하고 있습니다.
