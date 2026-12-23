# 설치와 업데이트

Apple Silicon Mac(M1 이상)과 macOS 12 이상이 필요합니다. Intel Mac과 Windows는 지원하지 않습니다.
macOS 12에서는 아직 직접 시험하지 못했습니다. 열리지 않으면 알려 주세요.

## 설치

1. [다운로드 페이지](https://github.com/chowonje/milestone-app/releases)의 맨 위 버전에서 **Assets**를 열고
   이름이 `.zip`으로 끝나는 파일을 내려받으세요. `Source code`는 앱이 아닙니다.
2. ZIP을 두 번 클릭해 풀고 **Milestone.app**을 **응용 프로그램** 폴더로 옮기세요.
3. 응용 프로그램 폴더에서 Milestone을 여세요. 인터넷에서 내려받은 앱이라는 확인 창이 나오면
   **열기**를 누르세요.

앱이 손상되었거나 컴퓨터를 해친다는 경고가 나오면 열지 말고 파일을 지운 뒤
[알려 주세요](https://github.com/chowonje/milestone-app/issues/new/choose). 보안 설정을 끌 필요는 없습니다.

<details>
<summary>내려받은 파일이 맞는지 확인하기 (선택)</summary>

ZIP과 이름이 같은 `.sha256` 파일도 함께 내려받아 같은 폴더에 두고 터미널에서 실행하세요.

```sh
cd ~/Downloads
shasum -a 256 -c Milestone-*.zip.sha256
```

파일 이름 뒤에 `OK`가 나오면 배포한 파일과 같습니다.

</details>

## 새 버전으로 바꾸기

`0.2.0-alpha.3`부터는 하루에 한 번 새 버전이 있는지 확인하고 알려 줍니다. 앱이 스스로 설치하지는 않습니다.

1. 새 ZIP을 내려받아 압축을 푸세요.
2. **⌘Q**로 Milestone을 종료하세요. 창만 닫으면 앱이 계속 켜져 있습니다.
3. 새 **Milestone.app**을 **응용 프로그램** 폴더로 옮기고 **대치**를 선택하세요. 같은 자리에 두어야
   코딩 앱 연결이 유지됩니다.
4. Milestone을 열고 프로젝트가 그대로 있는지 확인하세요.

프로젝트와 설정은 앱과 따로 저장되므로 앱을 바꿔도 남습니다. 이전 버전으로 되돌리는 것은 시험하지 않았습니다.

## 백업

1. **설정 → 진단·백업 → 작업 공간 백업 → SQLite 데이터베이스 백업**을 차례로 여세요.
2. **전체 프로젝트 백업**을 누르세요.

백업은 `~/Library/Application Support/Milestone/data/backups`에 저장됩니다. Mac을 잃어버릴 때를 대비하려면
이 폴더를 다른 저장 장치에도 복사하세요. 백업에는 프로젝트 내용이 그대로 들어 있으니 다른 사람에게 보내지 마세요.

## 삭제

Milestone을 종료하고 **Milestone.app**을 휴지통으로 옮기세요. 프로젝트는 남습니다. 프로젝트까지 지우려면
`~/Library/Application Support/Milestone` 폴더도 지우세요. 백업도 함께 지워지며 되돌릴 수 없습니다.
코딩 앱과 주고받은 작업 기록은 [개인정보](PRIVACY.md)에 적힌 숨은 폴더에 남습니다. 코딩 앱에 추가한
Milestone 연결은 그 앱의 설정에서 따로 지우세요.
