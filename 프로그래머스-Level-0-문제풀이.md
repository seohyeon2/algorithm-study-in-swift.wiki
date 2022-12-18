# 🧑‍🏫 Intro

> 2022년 12월 19일 최종 수정

[프로그래머스 Lv.0](https://school.programmers.co.kr/learn/challenges?order=recent&page=5&languages=swift&levels=0) **100문제**를 풀고 기록한 wiki 입니다.     
검색 기능을 통해 원하는 문제를 찾으시면,     
해당 문제에 대한 저의 문제 풀이와 참고할 만한 다른 풀이 등을 확인하실 수 있습니다 🙂       
(쉬운 문제의 경우 문제 풀이 및 다른 사람의 풀이가 없을 수 있습니다.)

<br>

# 🔍 Solution

## [중복된 숫자 개수](https://school.programmers.co.kr/learn/courses/30/lessons/120583)
### 나의 문제 풀이
- [[PGS] 중복된 숫자 개수 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/2ebcbd2af25db8b05af8c01a7f8a58b4768965b8)
### 문제 풀이에 필요한 개념
- `filter` 

<br>

## [머쓱이보다 키 큰 사람](https://school.programmers.co.kr/learn/courses/30/lessons/120585)
### 나의 문제 풀이
- [[PGS] 머쓱이보다 키 큰 사람 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/9c071bb3a2ea29638b0aa55e02aa4193338171c3)
### 문제 풀이에 필요한 개념
- `sort()`
- 배열의 `lastIndex(of:)`
- `count`
### 다른 사람 풀이
```swift
// filter 사용
func solution(_ array: [Int], _ height: Int) -> Int { 
    array.filter { $0 > height }.count 
}
```

<br>

## [두 수의 합](https://school.programmers.co.kr/learn/courses/30/lessons/120802)
### 나의 문제 풀이
- [[PGS] 두 수의 합 / Level 0 / 1분](https://github.com/minsson/algorithm-study-in-swift/commit/68293bc729b7a17d17eb16b5bf50450c385e8f34)
### 문제 풀이에 필요한 개념
- 덧셈 연산자 `+`

<br>

## [두 수의 차](https://school.programmers.co.kr/learn/courses/30/lessons/12080)
### 나의 문제 풀이
- [[PGS] 두 수의 차 / Level 0 / 1분](https://github.com/minsson/algorithm-study-in-swift/commit/f2e7d019e5025c9118d0149cacd400e06faf1ed5) 
### 문제 풀이에 필요한 개념
- 뺄셈 연산자 `-`

<br>

## [두 수의 곱](https://school.programmers.co.kr/learn/courses/30/lessons/120804)
### 나의 문제 풀이
- [[PGS] 두 수의 곱 / Level 0 / 1분](https://github.com/minsson/algorithm-study-in-swift/commit/48783650e9835613204f571de1a3d7d16acc73c0) 
### 문제 풀이에 필요한 개념
- 곱셈 연산자 `*`

<br>

## [몫 구하기](https://school.programmers.co.kr/learn/courses/30/lessons/120805)
### 나의 문제 풀이
- [[PGS] 몫 구하기 / Level 0 / 1분](https://github.com/minsson/algorithm-study-in-swift/commit/9c884eaa5ee62bdc17ea004d04a2f4a124687167) 
### 문제 풀이에 필요한 개념
- 나눗셈 연산자 `/`

<br>

## [두 수의 나눗셈](https://school.programmers.co.kr/learn/courses/30/lessons/120806)
### 나의 문제 풀이
- [[PGS] 두 수의 나눗셈 / Level 0 / 1분](https://github.com/minsson/algorithm-study-in-swift/commit/f42eb391c10f02a4ac17ed26865be39dbfceb288) 
### 문제 풀이에 필요한 개념
- 나눗셈 연산자 `/`
- 형변환

<br>

## [숫자 비교하기](https://school.programmers.co.kr/learn/courses/30/lessons/120807)
### 나의 문제 풀이
- [[PGS] 숫자 비교하기 / Level 0 / 1분](https://github.com/minsson/algorithm-study-in-swift/commit/b0c267e8415259a92a17adc032f1a61c9f5cac49)
### 문제 풀이에 필요한 개념
- 삼항 연산자

<br>

## [분수의 덧셈](https://school.programmers.co.kr/learn/courses/30/lessons/120808)
### 나의 문제 풀이
- [[PGS] 분수의 덧셈 / 레벨0 / 10분](https://github.com/minsson/algorithm-study-in-swift/commit/921bddcb38109fc059083936e5e01b46ee3b5c73)
```swift
func solution(
    _ denum1:Int,
    _ num1:Int,
    _ denum2:Int,
    _ num2:Int
) -> [Int] {
    // 분모를 공통으로 만들기 위해 각 분자에 다른 분모 값을 곱해줌
    let up = (denum1 * num2) + (denum2 * num1) // 분자끼리 더해준 값
    let down = num1 * num2 // 공통 분모 값
    var result = [up, down]
    
    // 기약분수로 만드는 단계 
    for i in (1...down) {
        if (up % i == 0) && (down % i == 0) {
            result[0] = up / i
            result[1] = down / i
        }
    }
    return result
}
```
### 문제 풀이에 필요한 개념
- 논리 연산자
- 사칙 연산자
### 다른 사람 풀이
```swift
// 최대공약수를 filter 사용해서 구함
func solution(_ denum1:Int, _ num1:Int, _ denum2:Int, _ num2:Int) -> [Int] {
    let boonja = denum1 * num2 + denum2 * num1
    let boonmo = num1 * num2
    let gcd = (1...min(boonja, boonmo)).filter { boonja % $0 == 0 && boonmo % $0 == 0 }.max()!
    return [boonja/gcd, boonmo/gcd]
}
```
```swift
// 최대공약수를 유클리드 호제법을 사용해서 구함
func solution(_ denum1: Int, _ num1: Int, _ denum2: Int, _ num2: Int) -> [Int] {
    func getGcd(_ biggerInt: Int, _ smallerInt: Int) -> Int {
        let mod: Int = biggerInt % smallerInt
        return 0 == mod ? min(biggerInt, smallerInt) : getGcd(smallerInt, mod)
    }
    var (denum, num) = (denum1 * num2 + denum2 * num1, num1 * num2)
    if denum == num {
        return [1, 1]
    } else if denum < num {
        let gcd = getGcd(num, denum)
        return [denum / gcd, num / gcd]
    } else {
        let gcd = getGcd(denum, num)
        return [denum / gcd, num / gcd]
    }
}
```

<br>

## [배열 두배 만들기](https://school.programmers.co.kr/learn/courses/30/lessons/120809)
### 나의 문제 풀이
- [[PGS] 배열 두배 만들기 / Level 0 / 1분](https://github.com/minsson/algorithm-study-in-swift/commit/4529f266fcddd5bb73351ed27088b9418e473a0a) 
### 문제 풀이에 필요한 개념
- `map`

<br>

## [나머지 구하기](https://school.programmers.co.kr/learn/courses/30/lessons/120810)
### 나의 문제 풀이
- [[PGS] 나머지 구하기 / Level 0 / 1분](https://github.com/minsson/algorithm-study-in-swift/commit/0e814f95d3b11e78676ffd88e2d3e87720782a16) 
### 문제 풀이에 필요한 개념
- 나머지 연산자`%`

<br>

## [중앙값 구하기](https://school.programmers.co.kr/learn/courses/30/lessons/120811)
### 나의 문제 풀이
- [[PGS] 중앙값 구하기 / Level 0 / 1분](https://github.com/minsson/algorithm-study-in-swift/commit/1b3450a3d96bdf07be72eb99cb3c325bccbe5226) 
### 문제 풀이에 필요한 개념
- `sorted()`
- `count`

<br>

## [최빈값 구하기](https://school.programmers.co.kr/learn/courses/30/lessons/120812)
### 나의 문제 풀이
- [[PGS] 최빈값 구하기 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/d05eaa272fe7d440fb8238f9cedb3a38c02f606e)
```swift
func solution(_ array:[Int]) -> Int {
    var dic = [Int: Int]() // [숫자: 나온 횟수] 
    var count = 0 // 최빈값이 몇개 인지 확인하는 변수
    var result = 0
    
    // array안에 든 숫자가 몇번 나왔는지 확인하는 단계
    for i in array {
        if var value = dic[i] {
            value += 1
            dic[i] = value
        } else {
            dic[i] = 1
        }
    }
    
    // dic안에 든 숫자(key) 중 어떤 값(value)이 가장 큰지 확인하는 단계  
    for i in dic {
        if i.value == dic.values.max()! {
            count += 1
            result = i.key
        }
    }   
    
    // count가 1개보다 많으면 최빈값이 여러개이므로 -1 출력, 아니면 result 출력
    return count > 1 ? -1 : result
}
```
### 문제 풀이에 필요한 개념
- 사전형 타입의 `key`, `value(s)`
- `max()`
- 삼항연산자
### 다른 사람 풀이
```swift
// Dictionary의 grouping을 이용해 문제를 품
func solution(_ array: [Int]) -> Int {
    let sorted = Dictionary(grouping: array) { $0 }.sorted { $0.value.count > $1.value.count }
    return sorted.count > 1 && sorted[0].value.count == sorted[1].value.count ? -1 : sorted[0].key
}
```

<br>

## [짝수는 싫어요](https://school.programmers.co.kr/learn/courses/30/lessons/120813)
### 나의 문제 풀이
- [[PGS] 짝수는 싫어요 / Level 0 / 1분](https://github.com/minsson/algorithm-study-in-swift/commit/a2b12f140a673a1f7c5582fef2f41394f973bca9)
### 문제 풀이에 필요한 개념
- `filter`
 
<br>

## [피자 나눠 먹기1](https://school.programmers.co.kr/learn/courses/30/lessons/120814)
### 나의 문제 풀이
- [[PGS] 피자 나눠 먹기1 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/9597be165d8154717b793485ac66c036f647119b) 
### 문제 풀이에 필요한 개념
- 삼항연산자
- 나머지 연산자 `%`

<br>

## [피자 나눠 먹기2](https://school.programmers.co.kr/learn/courses/30/lessons/120815)
### 나의 문제 풀이
- [[PGS] 피자 나눠 먹기 2 / Level 0 / 15분](https://github.com/minsson/algorithm-study-in-swift/commit/8b40d0bb9cdf9777fe8ec54d909f47e201db643c) 
```swift
func solution(_ n:Int) -> Int {
    
    // 나눠먹는 사람의 수가 1인 경우
    if n == 1 {
        return 1
    }
    
    // 나눠먹는 사람의 수가 6의 배수인 경우
    if n % 6 == 0 {
        return n / 6
    }
    
    // 그 외 경우
    var sixDivisor = [1, 2, 3, 6] // 6의 약수
    var nDivisor = [n]
    
    // n의 약수 구하는 단계
    for i in 1...(n/2) {
       if n % i == 0 {
         nDivisor.append(i)
       }
    }
              
    // 6과 n의 최대 공약수 구하는 단계
    let gcd = nDivisor.filter {
        sixDivisor.contains($0)
    }.max() ?? 1
                
    return n / gcd
}
```
### 문제 풀이에 필요한 개념
- 비교 연산자 `==`
- 나머지 연산자 `%`
- 나눗셈 연산자 `/`
- 병합 연산자 `??`
- `filter`
- `contains()`
- `max()`

### 다른 사람 풀이 
```swift
func solution(_ n:Int) -> Int {
    var answer = 1
    while (answer * 6) % n != 0 {
        answer += 1
    }

    return answer
}
```

<br>

## [피자 나눠 먹기3](https://school.programmers.co.kr/learn/courses/30/lessons/120816)
### 나의 문제 풀이
- [[PGS] 피자 나눠 먹기 3 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/758e8870c1df675be17584712a2f98911af90087) 
### 문제 풀이에 필요한 개념
- 연산자

<br>

## [배열의 평균값](https://school.programmers.co.kr/learn/courses/30/lessons/120816)
### 나의 문제 풀이
- [[PGS] 배열의 평균값 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/114c1f26addd5f58676648d2c4d5eb862b0ff956) 
### 문제 풀이에 필요한 개념
- `reduce`
- 형변환

<br>

## [옷가게 할인 받기](https://school.programmers.co.kr/learn/courses/30/lessons/120818)
### 나의 문제 풀이
- [[PGS] 옷가게 할인 받기 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/5cf1f57fc727510af950d2164dfe9966b151eabd) 
### 문제 풀이에 필요한 개념
- 범위 연산자
- 할인률

<br>

## [아이스 아메리카노](https://school.programmers.co.kr/learn/courses/30/lessons/120819)
### 나의 문제 풀이
- [[PGS] 아이스 아메리카노 / Level 0 / 1분](https://github.com/minsson/algorithm-study-in-swift/commit/5474c41cc1076da5594302af49a443923d517a6a) 
### 문제 풀이에 필요한 개념
- 연산자
- 할인률