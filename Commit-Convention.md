![header](https://capsule-render.vercel.app/api?type=soft&color=E67800&height=200&section=header&text=🦁Lionly🦁&fontSize=80&fontColor=fff&animation=scaleIn)
# 🦁 Lionly's Commit Convention 🦁

<aside>
 
**`Commit`은 자주, 많이 합니다.**<br>
 `Commit Message`를 통해 *언제 어느 작업을 했는지 확인하기 편하고,*<br>
불가피하게 과거로 돌아가야 할 경우에도 *손실되는 코드가 적습니다.*

</aside>

## 🍇 Commit 방법

본문 또는 바닥글이 포함된 `Commit`을 하는 경우에는 `git commit` 명령어를 통해 `commit`합니다.

> *커밋 메세지 입력 파일이 열리면 제목과 본문, 바닥글을 입력한 후 커밋합니다.*
> 

<img alt="스크린샷 2023-07-27 224305" src="https://github.com/201810902/d1tto/assets/127176650/0e545f33-a7a3-4553-b154-060780eaa49b" width="100%" height="100%">

<aside>
💡

`git commit -m` 또는 `GUI`를 이용해서도 가능하지만, **`git commit`으로 하는 것이 방법을 익히기에 수월할 것으로 보입니다.**

</aside>

## 🍇 Commit Message

`Commit Message`에 제목과 본문, 바닥글을 작성합니다.

<img width="100%" height="100%" alt="스크린샷 2023-07-27 224419" src="https://github.com/201810902/d1tto/assets/127176650/cf1a031b-3bd7-4b10-aacf-0b2d7cb70e9d">

> *첫 번째 줄에 커밋 메세지의 제목을 작성하고, 한 줄씩 띄우고 본문을 작성합니다.<br>바닥글까지 작성할 경우에도 역시, 본문에 한 줄을 띄우고 작성합니다.*
- 직전의 `Commit Message`를 수정하고 싶은 경우
    
    `git commit --amend` 명령어를 입력하면 다시 `commit` 창이 열리게 됩니다.

### 🍈 제목

<img width="100%" alt="스크린샷 2023-07-27 230630" src="https://github.com/201810902/d1tto/assets/127176650/8ac91faf-7ae0-4356-a2a4-8e679adbb6ec">

- **주제별 키워드**를 시작으로 제목을 입력합니다.
  - 대괄호`[]`로 키워드를 감쌉니다.
  - 키워드의 첫 글자는 대문자로 합니다.
  - 키워드 뒤에는 한 칸을 띄웁니다.
  - 주제별 키워드는 여러가지로 등록할 수 있고, 등록할 때에는 ABC 순으로 정렬합니다.
- 현재형 명사 어미로 작성하며, 마침표는 찍지 않습니다.
- `주제별 키워드`와 `제목`뒤에 `Commit` `날짜`를 (2023/09/01)과 같이 기재합니다.
- `issue`를 해결한 경우에는, `Github`의 `issue`의 `#` 넘버를 날짜 뒤에 기재합니다.

<aside>
💡 

**주제별 키워드**

- [Add] ⇒ 코드 추가
- [Modify] ⇒ 코드 변경
- [Refactor] ⇒ 코드 리팩토링
- [Feat] ⇒ 기능 추가
- [Fix] ⇒ 에러, 버그, 기능 수정
- [Chore] ⇒ 코드의 변경 없이, 패키지 파일 구성 및 설정을 변경하는 경우
- [Docs] ⇒ 리드미 등 문서 변경 사항
- [Merge] ⇒ `merge`할 경우
- [File] => 파일 및 폴더를 추가 또는 삭제할 경우
- [Rename] => 파일 및 폴더의 이름을 수정할 경우
</aside>

### 🍈 본문

- 본문은 선택사항입니다.
- `commit`의 내용 및 이유를 설명하고자 할 때 작성합니다.
- 제목과 동일하게 현재형 명사로 끝나도록 작성합니다.
- 변경사항에 대한 이유와 전과 달라진 점에 대해 작성합니다.

### 🍈 바닥글

- 바닥글은 선택사항입니다.
- 변경된 사항 중 미비한 점에 대해 작성합니다.