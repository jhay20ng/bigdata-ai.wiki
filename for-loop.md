# 기본 구조
```
for i in seq:
   body
```

# 예제
```
# for반복문을 활용하여 리스트 내 이름을 출력하기
list = ['홍길동','유관순','뽀로로']  # 리스트
for i in list:                       # 리스트 내 원소를 하나씩 읽기
  print('안녕, {}'.format(i))        # 반복 출력하기
```
[Open In Colab](https://github.com/jhay20ng/bigdata-ai/blob/f3220d26d1034c3b3a3d778e53f459c48aec6ccd/for_greeting.ipynb)