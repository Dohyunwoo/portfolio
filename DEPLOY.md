# Git 배포 가이드

> 이 디렉토리(`portfolio-public/`)를 GitHub 공개 레포로 배포하는 절차.

---

## 권장 레포 구조

```
github.com/Dohyunwoo/portfolio   ← 공개 레포 추천 이름
```

(또는 `dohyunwoo-portfolio`, `dev-portfolio`, `tech-lead-portfolio` 등 자유)

---

## 첫 배포 절차

### 1. Git 초기화
```bash
cd "C:\Users\VIP\Downloads\jd\portfolio-public"
git init
git add .
git commit -m "Initial portfolio docs"
```

### 2. GitHub 레포 생성
- GitHub 웹: New repository → 이름 `portfolio` → **Public**
- README/LICENSE/.gitignore는 이미 있으니 GitHub 측에서는 빈 레포로 생성

### 3. 원격 연결 + 푸시
```bash
git branch -M main
git remote add origin https://github.com/Dohyunwoo/portfolio.git
git push -u origin main
```

→ `https://github.com/Dohyunwoo/portfolio` 가 즉시 공개됨.

---

## 이후 업데이트
```bash
# 콘텐츠 수정 후
git add -A
git commit -m "프로젝트 케이스 스터디 보강"
git push
```

---

## GitHub Profile README 업데이트 (선택)

별도로 `github.com/Dohyunwoo/Dohyunwoo` 레포(같은 이름)를 만들면 프로필 상단에 README가 노출됩니다.

```bash
# 새 레포: github.com/Dohyunwoo/Dohyunwoo
mkdir -p ../Dohyunwoo
cd ../Dohyunwoo
git init
```

`README.md`에 다음 내용 추천:

```markdown
# 안녕하세요, 도현우입니다 👋

9년차 풀스택 테크 리드 · React · Next.js · 클라우드 · AI · Vibe Coding 주도

🌐 **[Portfolio Site](https://jmaes-portfolio.vercel.app/)**
📂 **[Portfolio Docs](https://github.com/Dohyunwoo/portfolio)**
📄 **[Resume PDF](https://jmaes-portfolio.vercel.app/resume)**

---

### 핵심 임팩트
- 🚀 Firebase → GCP Spanner 12개 도메인 마이그레이션 (3개월 → 1개월)
- 👥 8인 크로스펑셔널 팀 + 17인 베트남 글로벌 개발센터 리드
- 🤖 AI Harness Boilerplate (HDD) 방법론 직접 설계 · 사내 표준화

### 기술 스택
![React](https://img.shields.io/badge/-React-61DAFB?logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/-Next.js-000000?logo=next.js)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white)
![GCP](https://img.shields.io/badge/-GCP-4285F4?logo=googlecloud&logoColor=white)
![Firebase](https://img.shields.io/badge/-Firebase-FFCA28?logo=firebase&logoColor=black)
![AWS](https://img.shields.io/badge/-AWS-232F3E?logo=amazon-aws)
```

푸시:
```bash
git add . && git commit -m "Profile README"
git remote add origin https://github.com/Dohyunwoo/Dohyunwoo.git
git push -u origin main
```

---

## 배포 후 확인 체크리스트

- [ ] `README.md` 첫 화면에서 임팩트 수치/링크가 잘 보이는지
- [ ] Mermaid 다이어그램이 정상 렌더되는지 (GitHub 자동 지원)
- [ ] 모든 내부 링크가 작동하는지 (예: `./projects/01-benchlink-pms.md`)
- [ ] Live Site 링크 (`https://jmaes-portfolio.vercel.app/`)가 작동하는지
- [ ] 이력서 PDF/DOCX 외부 링크가 정상 다운로드되는지
- [ ] `LICENSE` MIT 표기가 GitHub에 자동 인식되는지

---

## 옵션: GitHub Pages로도 배포

이 마크다운 모음을 GitHub Pages로 정적 사이트로 만들고 싶다면:

```bash
# Settings → Pages → Source: main branch / root
# 자동으로 https://dohyunwoo.github.io/portfolio/ 에 배포됨
```

또는 Jekyll 테마 (`_config.yml` 추가) 적용 가능. 다만 [메인 포트폴리오 사이트](https://jmaes-portfolio.vercel.app/)가 이미 있으니 굳이 필요 없을 수 있음.
