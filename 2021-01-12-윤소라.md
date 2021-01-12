## 챕터3. 그리디
### 실전 문제
* [거스름돈] (https://github.com/sorayrosa121/DOY_codingtest/blob/main/greedy3-1.py)
* [큰 수의 법칙] (https://github.com/sorayrosa121/DOY_codingtest/blob/main/greedy3-2.py)
* [숫자 카드 게임] (https://github.com/sorayrosa121/DOY_codingtest/blob/main/greedy3-3.py)
* [1이 될 때까지] (https://github.com/sorayrosa121/DOY_codingtest/blob/main/greedy3-4.py)

## 챕터4. 구현
### 실전 문제
* [상하좌우] (https://github.com/sorayrosa121/DOY_codingtest/blob/main/implementation4-1.py)
* [시각] (https://github.com/sorayrosa121/DOY_codingtest/blob/main/implementation4-2.py)
* [왕실의 나이트] (https://github.com/sorayrosa121/DOY_codingtest/blob/main/implementation4-3.py)
* [게임 개발] (https://github.com/sorayrosa121/DOY_codingtest/blob/main/implementation4-4.py)

### Q&A
Q. list(map(int, input().split())) 없이 간략하게 조건문 형태의 리스트를 생성하는 방법?
A. List Comprehension
<pre><code>numbers = [int(x) for x in input().split()]</code></pre>

Q. 시간복잡도 개선을 위해 현 코드의 시간을 측정하는 방법?
A.
<pre><code>import time
start_time = time.time()
## (main code)
print("---%s seconds ---" % (time.time() - start_time))
</code></pre>

Q. index와 value를 함께 반환하는 반복문을 만드는 방법?
A. <pre><code>for index, each_row in enumerate(array):
    temp_compare.append((min(each_row), index))</code></pre>