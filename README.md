# KBO_ABS

## KBO 공식야구규칙의 진화 (2012–2025)

크리켓 규칙의 진화를 분석한 논문(arXiv 2607.05586, [공개 코드](https://github.com/ZaniuSchiaaa/cricket-rule-evolution))의 방법을 KBO 공식야구규칙 14개 판본에 적용한다.

| 노트북 | 내용 |
|---|---|
| `01_텍스트_추출` | PDF에서 본문 추출, 2012–2016년판 띄어쓰기 복원 |
| `02_규칙_트리` | 장·절·항·주석의 계층 구조 |
| `03_텍스트_분석` | 어절 수, Zipf–Mandelbrot α, 재량·제약 표현 (논문 Fig. 2) |
| `04_구조_분석` | Node, Leaf, 가지 수, 깊이 (논문 Fig. 5) |
| `04b_트리_시각화` | 방사형 트리 그림 |

## 실행

1. `pip install -r requirements.txt`
2. [KBO 자료실](https://www.koreabaseball.com/kbo/board/ebook/ebookpublication.aspx)에서 받은 규칙집을 `KBO_야구규칙/2012_야구규칙.pdf` … `2025_야구규칙.pdf`로 저장한다. PDF는 저장소에 없다.
3. 01 → 02 → 03 → 04 → 04b 순서로 실행한다. 결과는 `output/`에 저장된다.

## 주의

원본 노트북이 사라져 연구노트의 설명과 수치를 기준으로 다시 작성한 코드다. 텍스트 지표는 연구노트와 거의 같지만, 평균 가지 수와 6단계 이상 항목 수는 차이가 있다. 자세한 비교는 `04_구조_분석`에 있다.
