# 영업 성과 트래킹 대시보드 🚀

완성된 React 프로젝트입니다. 3분 안에 웹에 배포할 수 있습니다!

## 📦 패키지 내용물
- ✅ React 프로젝트 완성본
- ✅ 모든 설정 완료
- ✅ 바로 배포 가능

---

## 🚀 배포 방법 (3분 소요)

### 방법 1: Vercel CLI (가장 빠름) ⚡

#### 1단계: Node.js 설치 확인
터미널(명령 프롬프트)을 열고:
```bash
node -v
```
- 버전이 나오면 OK!
- 안 나오면 https://nodejs.org 에서 LTS 버전 설치

#### 2단계: 프로젝트 폴더로 이동
```bash
cd sales-dashboard-deploy
```

#### 3단계: 라이브러리 설치
```bash
npm install
```
(약 1분 소요)

#### 4단계: 로컬에서 테스트 (선택사항)
```bash
npm start
```
- 브라우저가 자동으로 열립니다
- 대시보드가 잘 작동하는지 확인
- 확인 후 `Ctrl + C` 로 종료

#### 5단계: Vercel에 배포
```bash
# Vercel CLI 설치 (처음 한 번만)
npm install -g vercel

# 배포 시작!
vercel
```

**질문이 나오면 이렇게 답하세요:**
```
? Set up and deploy "~/sales-dashboard-deploy"? [Y/n] 
→ Y 입력 (또는 엔터)

? Which scope do you want to deploy to? 
→ 본인 계정 선택 (엔터)

? Link to existing project? [y/N] 
→ N 입력 (엔터)

? What's your project's name? 
→ sales-dashboard (엔터)

? In which directory is your code located? 
→ ./ (엔터)

? Want to override the settings? [y/N] 
→ N 입력 (엔터)
```

**🎉 완료!** 
URL이 나타납니다: `https://sales-dashboard-xxxx.vercel.app`

---

### 방법 2: Vercel 웹사이트에서 배포 🌐

#### 1단계: GitHub에 올리기
```bash
cd sales-dashboard-deploy

# Git 초기화
git init
git add .
git commit -m "Initial commit"
git branch -M main
```

#### 2단계: GitHub 저장소 만들기
1. https://github.com 접속
2. **New repository** 클릭
3. Repository name: `sales-dashboard`
4. **Create repository** 클릭

#### 3단계: GitHub에 푸시
```bash
# GitHub에서 제공한 명령어 사용
git remote add origin https://github.com/YOUR-USERNAME/sales-dashboard.git
git push -u origin main
```

#### 4단계: Vercel에서 배포
1. https://vercel.com 접속
2. **Sign Up** → GitHub 계정으로 로그인
3. **New Project** 클릭
4. `sales-dashboard` 저장소 선택
5. **Deploy** 클릭
6. 완료! 🎉

---

## 🔄 업데이트 방법

코드를 수정한 후:

### CLI 사용 시
```bash
vercel --prod
```

### GitHub 연동 시
```bash
git add .
git commit -m "업데이트 내용"
git push
```
→ Vercel이 자동으로 재배포합니다!

---

## 🆘 문제 해결

### "command not found: node"
→ Node.js를 설치하세요: https://nodejs.org

### "command not found: vercel"
```bash
npm install -g vercel
```

### "npm install" 실패
```bash
# 캐시 삭제 후 재시도
npm cache clean --force
npm install
```

### 포트 충돌 (로컬 테스트 시)
다른 프로그램이 3000번 포트를 사용 중입니다.
→ 다른 포트로 실행: 질문이 나오면 Y 입력

---

## 📞 도움이 필요하신가요?

문제가 발생하면:
1. 에러 메시지를 캡처해주세요
2. 어떤 단계에서 막혔는지 알려주세요
3. Node.js 버전을 확인해주세요: `node -v`

---

## 🎨 커스터마이징

### 활동 유형 변경
대시보드에서 "활동 유형 관리하기" 버튼 클릭

### 목표 금액 변경
대시보드 상단에서 직접 입력

### 색상 변경
`src/App.js` 파일에서 색상 코드 수정

---

## 📱 공유하기

배포 완료 후 받은 URL을 공유하세요:
- 예: `https://sales-dashboard-abc123.vercel.app`
- 모바일, PC 모두 접속 가능
- 인터넷만 있으면 어디서든 사용 가능!

---

**만든 사람**: Claude AI
**버전**: 1.0.0
**마지막 업데이트**: 2026년 2월

즐거운 영업 활동 되세요! 💼✨
