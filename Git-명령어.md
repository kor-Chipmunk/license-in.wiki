### 깃 튜토리얼 : [홈페이지](https://backlogtool.com/git-guide/kr/stepup/stepup1_1.html)
-
## 브랜치 명과 현재 브랜치 보기
```
git branch
```
\* 표시가 있는 브랜치 : 현재 브랜치
## 브랜치 옮기기
```
git checkout 브랜치명
```
## 현재 브랜치의 최신 상태로 업데이트
```
git pull
( 충돌 시, 수동으로 작업 )
```
## 다른 브랜치의 최신 상태로 현재 브랜치 업데이트
```
git pull origin 다른브랜치명
( 충돌 시, 수동으로 작업 )
```
## 브랜치 푸쉬
```
git add .
git commit -m "메시지"
git pull
( 충돌 시, 수동으로 작업 )
git push origin 브랜치명
```