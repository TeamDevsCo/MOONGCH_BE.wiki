## 1. 커밋 메세지 템플릿 등록하기 (.gitmessage.txt)

> 커밋 메시지 템플릿을 미리 등록 해놓으면 커밋 메세지 작성시 이모지를 일일이 찾지않아도 되고, 어떤 이모지가 어떤 기능을 의미하는지 한 눈에 쉽게 파악할 수 있습니다.

- ``.gitmessage.txt`` 을 프로젝트 루트에 등록해놓는다.
<details>
  <summary>➡️ .gitmessage.txt 내용 확인하기</summary>

``` java
✨
#
# 제목은 필수
# 본문은 선택
##################
# ✨ - Feat, 기능 추가
# 🐛 - Fix, 수정
# ⬆️ - Improve, 개선
# 📝 - Docs, 문서 수정
# ♻️ - Refactor, 코드 리팩토링
# 🧪 - Test, test 코드 추가 또는 수정
# 🩹 - Chore, 기타 변경사항 (빌드 스크립트 수정, 패키지 매니징 설정 등)
# 💄 - Style(front), css 수정
# 🚧 - WIP, 작업중
##################
```
</details>

- Git bash 터미널에 다음과 같은 명령어를 입력한다.

```shell
git config --global commit.template .gitmessage.txt
``` 
<img src="https://github.com/user-attachments/assets/27890023-5160-40bc-b7fd-3fece6e10f25" style="margin:0;width:400px"/>

## 2. 커밋 컨벤션 등록하기 (commit-msg)

> 커밋 메시지도 코드 컨벤션처럼 팀의 규칙을 따르도록 Git Hook을 활용하여 커밋 컨벤션을 강제화하고 있습니다. 이를 통해 팀원들이 일관된 형식으로 커밋 메시지를 작성하도록 지원하며, 협업의 효율성과 코드 변경 내역의 가독성을 높이고자 합니다.

- 커밋 메시지 제목 앞에 ``✨|🐛|⬆️|📝|♻️|🧪|🩹|💄|🚧`` 외에 다른 이모지, 텍스트, 공백이 올경우 커밋이 강제로 취소됩니다.

<details>
  <summary>➡️ commit-msg 내용 확인하기</summary>

```shell
#!/bin/bash

message=$(head -n1 "$1")

prefix="^(✨|🐛|⬆️|📝|♻️|🧪|🩹|💄|🚧) ?.+"
if ! [[ $message =~ $prefix ]]; then
  echo "    ☔ 커밋 메세지를 제대로 입력해 주세요. (예: ✨ 버튼수정)"
  exit 1
fi

exit 0
```
</details>

![image](https://github.com/user-attachments/assets/fdf31ca6-64ca-44ee-aaa2-d47b5e77edf1)

1. ``프로젝트 루트 경로 > .git > hooks`` 경로에 진입하세요
2. 위에 미리 작성된 스크립트 코드들을 각 해당 파일에 덮어씌워주세요.
3. 처음에는 ``.sample`` 이라는 확장자가 붙어 있을건데, script 코드를 작성한뒤 해당 확장자는 제거해주세요.