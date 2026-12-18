# newgame 웹 프로토타입

[게임 버전](package.json) · [구현표](docs/IMPLEMENTED.md) · [검사표](docs/TESTING.md) · [변경 기록](CHANGELOG.md)

저장소 루트에서 아래 명령을 사용한다. Vite가 지원하는 Node 버전은 lockfile의 `node_modules/vite.engines`를 확인한다. 개발 서버에 표시된 주소로 접속한다.

```sh
cd claude/source-code
npm ci
npm run dev
```

같은 폴더에서 `npm run build` 후 `npm run preview`로 빌드를 확인할 수 있다. `index.html`을 직접 열면 Vite의 텍스트 로딩과 버전 주입을 거치지 않는다.

기본 진입은 메뉴다. 방향키 이동, Space 점프, X 공격, C 특수, Shift 대시, Tab 정보, K 시험용 트리, R 플레이 중 재시작을 사용한다. 터치는 가로 화면이며 데스크톱에서 `?touch=1`로 표시할 수 있다.

기존 newgame 배포 주소와 워크플로는 원본 저장소 기준이다. 이 하위 폴더의 `.github/workflows/deploy.yml`이 현재 프로젝트 루트에서 실행된다고 가정하지 않는다.
