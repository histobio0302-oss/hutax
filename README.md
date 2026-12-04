# 휴텍스 스위치 추천 대시보드 (CSO 딜러용)

한국휴텍스제약 제품을 같은 성분의 타 제약사(경동·경보·비보존·서울) 제품으로 스위치할 때
추천 제품 1개씩을 보여주는 정적 대시보드입니다. 2026년 12월 수수료율 기준.

## 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 대시보드 본체 (HTML·CSS·JS가 한 파일에 들어 있음, 빌드 불필요) |
| `logo.png` | 헤더 우측 상단 히스토바이오 로고 (`index.html` 과 같은 위치에 있어야 함) |
| `vercel.json` | Vercel 설정 (검색엔진 수집 차단 헤더) |
| `robots.txt` | 검색엔진 수집 차단 |

## GitHub에 올리기

1. GitHub에서 새 저장소를 만듭니다. 수수료율이 들어 있으므로 **Private** 을 권장합니다.
2. 저장소 화면의 "uploading an existing file"을 눌러 이 폴더의 파일을 모두 끌어다 놓고 Commit 합니다.
   (`.gitignore`, `vercel.json` 같은 점 파일·설정 파일도 함께 올립니다.)

터미널을 쓰는 경우:

```bash
git init
git add .
git commit -m "휴텍스 스위치 추천 대시보드"
git branch -M main
git remote add origin https://github.com/<계정>/<저장소>.git
git push -u origin main
```

## Vercel에 배포하기

1. vercel.com → Add New → Project → 위 GitHub 저장소를 Import 합니다.
2. Framework Preset 은 **Other**, Build Command 와 Output Directory 는 비워 둡니다.
3. Deploy 를 누르면 `https://<프로젝트명>.vercel.app` 주소가 생깁니다.

이후 `index.html` 을 교체해 GitHub에 올리면 Vercel이 자동으로 다시 배포합니다.

## 주의

- 배포 주소는 **링크를 아는 사람은 누구나** 볼 수 있습니다. 검색엔진 수집만 막아 둔 상태입니다.
- 접속 자체를 제한하려면 Vercel 프로젝트의 Settings → Deployment Protection 에서 비밀번호 보호를 켭니다(유료 플랜 기능).
- 수수료율이 바뀌면 요율표 엑셀로 `index.html` 을 다시 만들어 교체합니다.
