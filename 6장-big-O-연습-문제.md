## 1. a와 b의 곱
반복문을 b번 실행하므로 O(b)
```
int product(int a, int b) {
    int sum = 0;
    for (int i = 0; i < b; i++) {
        sum += a;
    }
    return sum;
}
```

## 2. a^b
<s>O(ab)</s> 재귀함수 power가 b번 호출되므로 O(b), a는 호출 횟수에 영향을 주지 않음.
```
int power(int a, int b) {
    if (b < 0) {
        return 0;
    } else if (b == 0) {
        return 1;
    } else {
        return a * power(a, b - 1);
    }
}
```

## 3. a%b
O(1) 입력값과는 상관없이 항상 일정한 시간이 걸림.
```
int mod(int a, int b) {
    if (b <= 0) {
        return -1;
    }
    int div = a / b;
    return  a - div * b;
}
```

## 4. 자연수 나눗셈
반복문이 a/b만큼 실행되므로 O(a/b). a/b는 count와 동일함.
```
int div(int a, int b) {
    int count = 0;
    int sum = b;
    while (sum <= a) {
        sum += b;
        count++;
    }
    return count;
}
```

## 5. 자연수 제곱근 구하기
n을 1/2^n씩 줄여가므로 O(logN) 

<img src="http://postfiles12.naver.net/MjAxODAzMTdfMiAg/MDAxNTIxMjIyNDYwNzY0.nDQSq-AWQBpg5lCTwSnSKtkXtQsGrdarw9i6T1OI-jcg.r88NkqjibCA9gNXc9edrwbdzOoPAETFn1taLbmvsBkcg.PNG.kioku714/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2018-03-17_%EC%98%A4%EC%A0%84_2.46.15.png?type=w2" width="400px">

```
else if (guess * guess < n) {                
        return sqrt_helper(n, guess + 1, max);     
    }
```

n의 제곱근을 x라고 한다면 n = r^2

guess^2 < x^2 → guess < x

guess는 구하려는 제곱근 x보다 작으므로 guess + 1 이상 max 이하에서 재탐색

```
int sqrt(int n) {
    return sqrt_helper(n, 1, n);
}
int sqrt_helper(int n, int min, int max) {         
    if (max < min) return -1; // 제곱근이 없다           
    int guess = (min + max) / 2;                   
    if (guess * guess == n) { // 찾았다               
        return guess;                              
    } else if (guess * guess < n) {                
        return sqrt_helper(n, guess + 1, max);     
    } else {                                       
        return sqrt_helper(n, min, guess -1);      
    }          
}
```

## 6. 자연수 제곱근 구하기
guess * guess <= n는 guess <= √n이므로 O(√n)
```
int sqrt(int n) {
    for (int guess = 1; guess * guess <= n; guess++) {
        if (guess * guess == n) {
            return guess;
        }
    }
    return -1;
}
```

## 7. 균형 잡히지 않은 이진 탐색 트리에서 원소 검색 (최악의 경우)
n개의 노드가 있을 때 최악의 경우 한 쪽 방향으로만 연결될 수 있으므로 O(n)

### 이진 탐색 트리
* 노드의 왼쪽 서브트리에는 그 노드의 값보다 작은 값들을 지닌 노드들로 이루어져 있다.
* 노드의 오른쪽 서브트리에는 그 노드의 값보다 큰 값들을 지닌 노드들로 이루어져 있다.

> 균형이 잡혀있다는 의미 - 왼쪽과 오른쪽의 서브트리의 높이 차이가 1 이하.

## 8. 이진 탐색 트리가 아닌 이진 트리의 원소 검색
모든 노드를 탐색해야하므로 O(n)

> 이진 트리 - 모든 노드가 최대 두 개의 자식 노드를 가지는 트리 자료 구조

## 9. 배열 크기 확장
<s>O(n)</s> copyArray 실행하면서 appendToNew를 실행하므로 O(n^2)
```
int[] copyArray(int[] array) {
    int[] copy = new int[0];
    for (int value : array) {
        copy = appendToNew(copy, value);
    }
    return copy;
}
int[] appendToNew(int[] array, int value) {
    int[] bigger = new int[array.length + 1];
    for (int i = 0 ; i < array.length; i++) {
        bigger[i] = array[i];
    }
    bigger[bigger.length - 1] = value
    return bigger;
}
```

## 10. 숫자의 각 자릿수의 합
<s>O(n)</s> O(logn)
```
int sumDigits(int n) {
    int sum = 0;
    while (n > 0) {
        sum += n % 10;
        n /= 10;
    }
    return sum;
}
```

## 11. [길이가 k인 모든 문자열을 생성한 후, 사전순으로 정렬된 문자열만 출력](https://github.com/kioku714/algorithm/blob/master/src/CodingInterview/ExExtra6_11.java)
<s>O(k2^n+nlogn)</s> O(kc^k)


## 12. 두 배열의 교집합 개수 카운트
O(blogb + alogb)
