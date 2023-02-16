# 🧑‍🏫 Intro

> 2022년 12월 22일 최종 수정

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
- 사전(Dictionary) 타입의 `key`, `value(s)`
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

<br>

## [나이 출력](https://school.programmers.co.kr/learn/courses/30/lessons/120820)
### 나의 문제 풀이
- [[PGS] 나이 출력 / Level 0 / 1분](https://github.com/minsson/algorithm-study-in-swift/commit/2bb18778d1a817dfb4009ee4806544bcf032710e) 
### 문제 풀이에 필요한 개념
- 나이 계산

<br>

## [배열 뒤집기](https://school.programmers.co.kr/learn/courses/30/lessons/120821)
### 나의 문제 풀이
- [[PGS] 배열 뒤집기 / Level 0 / 1분](https://github.com/minsson/algorithm-study-in-swift/commit/a5506440f93a2f52887c15e8cd568569bf21d219) 

```swift
import Foundation

// reverse() 사용 시, 배열을 변경시킴 (reverse()는 mutating임)
func solution(_ num_list:[Int]) -> [Int] {
    var result = num_list
    result.reverse()
    return result
}
```

### 문제 풀이에 필요한 개념
- `reverse()`

### 다른 사람 풀이
```swift
// reversed()를 사용하면 매개변수로 받아오는 배열을 바꾸지 않고 새 배열을 반환함
func solution(_ numList: [Int]) -> [Int] { numList.reversed() }
```

<br>

## [문자열 뒤집기](https://school.programmers.co.kr/learn/courses/30/lessons/120822)
### 나의 문제 풀이
- [[PGS] 문자열 뒤집기 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/baf74ea28971d5442ab496615be11f3da621ea55) 
```swift
import Foundation

func solution(_ my_string:String) -> String {
    // 문자열을 배열로 만들어 뒤집은 뒤, joined 메서드를 이용해 배열을 합쳐줌
    let result = my_string.map { String($0) }.reversed().joined(separator: "")

    return result
}
```

### 문제 풀이에 필요한 개념
- `map`
- `reversed()`
- `joined(separator:)`

### 다른 사람 풀이
```swift
// string에서도 reversed() 사용 가능함
func solution(_ myString: String) -> String { String(myString.reversed()) }
```

<br>

## [직삼각형 출력하기](https://school.programmers.co.kr/learn/courses/30/lessons/120823)
### 나의 문제 풀이
- [[PGS] 직각삼각형 출력하기 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/7131b2e82cf6d6691fc87e5f678b8dae6931226e) 
### 문제 풀이에 필요한 개념
- `components(separatedBy:)`

<br>

## [짝수 홀수 개수](https://school.programmers.co.kr/learn/courses/30/lessons/120824)
### 나의 문제 풀이
- [[PGS] 짝수 홀수 개수 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/bee888ad333129f08464b3a4c8a550c350ce7274) 
### 문제 풀이에 필요한 개념
- `components(separatedBy:)`

<br>

## [문자 반복 출력하기](https://school.programmers.co.kr/learn/courses/30/lessons/120825)
### 나의 문제 풀이
- [[PGS] 문자 반복 출력하기 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/d6dc3f1649bfdac84d8e9e896255c94ec52ab017) 
### 문제 풀이에 필요한 개념
- `String(repeating: , count:)`

<br>

## [특정 문자 제거하기](https://school.programmers.co.kr/learn/courses/30/lessons/120826)
### 나의 문제 풀이
- [[PGS] 특정 문자 제거하기 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/493081b86722d6792b3fcb475dd4c814f6e76043) 
### 다른 사람 풀이
```swift
import Foundation

func solution(_ my_string:String, _ letter:String) -> String {
    // 문자열을 배열로 바꾼 후 filter를 이용해 letter가 아닌 것만 추출함 
    var result = Array(my_string).filter{ String($0) != letter }
    
    // result는 ['String.Element' (aka 'Character')] 타입이라 joined()를 사용하기 위해 string 배열로 바꿔 줌
    return result.map {String($0)}.joined()
}
```
### 문제 풀이에 필요한 개념
- `filter`
- `map`
- `joined()`
### 다른 사람 풀이
```swift
// string에서도 filter 사용 가능함
import Foundation

func solution(_ my_string:String, _ letter:String) -> String {
    return my_string.filter{String($0) != letter}
}
```

```swift
// 정규식 사용
import Foundation

func solution(_ myString: String, _ letter: String) -> String {
    return try! NSRegularExpression(pattern: letter).stringByReplacingMatches(in: myString, range: NSMakeRange(0, myString.count), withTemplate: "")
}
```

```swift
// replacingOccurrences 메서드 사용
import Foundation

func solution(_ my_string:String, _ letter:String) -> String {
    return my_string.replacingOccurrences(of: letter, with: "")
}
```

<br>

## [각도기](https://school.programmers.co.kr/learn/courses/30/lessons/120829)
### 나의 문제 풀이
- [[PGS] 각도기 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/f5a289780cf62c02fe923caf8a68461879845df1)
### 문제 풀이에 필요한 개념
- `if-else` 

<br>

## [양꼬치](https://school.programmers.co.kr/learn/courses/30/lessons/120830)
### 나의 문제 풀이
- [[PGS] 양꼬치 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/8bad1c3ac987ef70acfeed997c58e1d6885ce57b) 
### 문제 풀이에 필요한 개념
- 사칙 연산

<br>

## [짝수의 합](https://school.programmers.co.kr/learn/courses/30/lessons/120831)
### 나의 문제 풀이
- [[PGS] 짝수의 합 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/afab8a95fa64581bb0aed4135e9a4df5fb7c9c82)
```swift
import Foundation

func solution(_ n:Int) -> Int {
    var sum = 0
    // 0부터 n까지 반복문을 돌려서 2로 나눈 나머지가 0이 아닌 것만 sum에 더해줌
    (0...n).forEach { num in
      if num % 2 == 0 {
         sum += num
      }
    }
    return sum
}
```
### 문제 풀이에 필요한 개념
- `forEach`
- 사칙 연산
### 다른 사람 풀이
```swift
// 고차함수 사용
func solution(_ n: Int) -> Int { (0...n).filter { $0 % 2 == 0 }.reduce(0, +) }
```

```swift
// where절 사용
import Foundation

func solution(_ n:Int) -> Int {
    var result = 0
    for i in 1...n where i % 2 == 0 {
        result += i
    }
    return result
}
```

<br>

## [배열 자르기](https://school.programmers.co.kr/learn/courses/30/lessons/120833)
### 나의 문제 풀이
- [[PGS] 배열 자르기 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/4851dc64d6463a43c50c2711179b8fe642e22618) 
```swift
import Foundation

func solution(_ numbers:[Int], _ num1:Int, _ num2:Int) -> [Int] {
    var result = [Int]()
    // 범위만큼 for문 돌려서 result에 해당 요소 추가
    for index in (num1...num2) {
       result.append(numbers[index])
    }
    return result
}
```
### 문제 풀이에 필요한 개념
- 배열의 `append()`
### 다른 사람 풀이
```swift
// map 이용
import Foundation

func solution(_ numbers:[Int], _ num1:Int, _ num2:Int) -> [Int] {
    return (num1...num2).map{numbers[$0]}
}
```

```swift
// Array SubSequence 이용
import Foundation

func solution(_ numbers:[Int], _ num1:Int, _ num2:Int) -> [Int] {
    return Array(numbers[num1...num2])
}
```

<br>

## [외계행성의 나이](https://school.programmers.co.kr/learn/courses/30/lessons/120834)
### 나의 문제 풀이
- [[PGS] 외계행성의 나이 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/05f75e540292eb6b7adbc56f17618d22d11ff24b)
```swift
import Foundation

func solution(_ age:Int) -> String {
    let alienAge = [
        "0": "a", 
        "1": "b", 
        "2": "c", 
        "3": "d", 
        "4": "e", 
        "5": "f", 
        "6": "g", 
        "7": "h", 
        "8": "i", 
        "9": "j"
    ]
    var result = ""
    
    // age 문자열에 요소를 하나씩 가져와 alienAge의 key 값으로 넣어줌
    for i in String(age) {
        result += alienAge[String(i)]! 
    }
    
    return result
}
```
### 문제 풀이에 필요한 개념
- 사전(Dictionary) 타입
### 다른 사람 풀이
```swift
// asciiValue를 이용해 a의 아스키 번호 찾는 형태
import Foundation

func solution(_ age:Int) -> String {
    var result = ""
    let startAscii = Character("a").asciiValue!
    String(age).forEach { 
        result.append(String(UnicodeScalar(startAscii + UInt8(String($0))!)))
    }
    return result
}
```

```swift
// UnicodeScalar 이용
import Foundation

func solution(_ age:Int) -> String {
    return String(age).reduce("") { $0 + String(UnicodeScalar(97 + Int(String($1))!)!)
    }
}
```

<br>

## [순서쌍의 개수](https://school.programmers.co.kr/learn/courses/30/lessons/120836)
### 나의 문제 풀이
- [[PGS] 순서쌍의 개수 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/f1b2de4bbe3e12a69dde70fddd7ce9e1d9e971e0)
### 문제 풀이에 필요한 개념
- `map`
- 사칙연산

<br>

## [개미군단](https://school.programmers.co.kr/learn/courses/30/lessons/120837)
### 나의 문제 풀이
- [[PGS] 개미군단 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/7c7c11b0634878d80e6696e266abda4053e55046) 
### 문제 풀이에 필요한 개념
- 사칙연산

<br>

## [모스부호 1](https://school.programmers.co.kr/learn/courses/30/lessons/120838)
### 나의 문제 풀이
- [[PGS] 모스부호 1 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/bb542bfcb8b588f75577ebe36ff8c1b75c27ec41) 
### 문제 풀이에 필요한 개념
- `split(separator:)`
- `map` 
- `joined(separator:)`

<br>

## [가위 바위 보](https://school.programmers.co.kr/learn/courses/30/lessons/120829)
### 나의 문제 풀이
- [[PGS] 가위 바위 보 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/ef13ed052bd3f76e00889270bb8970581550c4de) 
### 문제 풀이에 필요한 개념
- `map`
- `swift-case`

<br>

## [구슬을 나누는 경우의 수](https://school.programmers.co.kr/learn/courses/30/lessons/120829)
### 나의 문제 풀이
- [[PGS] 구슬을 나누는 경우의 수 / Level 0 / 15분](https://github.com/minsson/algorithm-study-in-swift/commit/ce451f54cf1a8910aa6c07dc76fed51775f80ff2)
```swift
import Foundation

// n! 을 구해주는 메서드
func factorial(_ number: Int) -> Double {
    var result = 1.0
    for i in 1...number {
        result *= Double(i)
    }
    
    return result
}

func solution(_ balls:Int, _ share:Int) -> Int {
    // balls과 share의 개수가 같다면 경우의 수는 1가지 
    if balls == share {
        return 1
    }

    // 조합 공식 사용해서 경우의 수 구함
    return Int(round(factorial(balls) / (factorial(balls-share) * factorial(share))))
}
```
### 문제 풀이에 필요한 개념
- `round()`
- 조합
### 다른 사람 풀이
```swift
// 재귀함수 이용
import Foundation

func dfs(_ n : Int, _ r: Int) -> Int {
  if n == r { return 1 }

  if r == 1 { return n }

  return dfs(n-1, r-1) + dfs(n-1, r)
}

func solution(_ balls:Int, _ share:Int) -> Int {
    return dfs(balls, share)
}
```

<br>

## [점의 위치 구하기](https://school.programmers.co.kr/learn/courses/30/lessons/120841)
### 나의 문제 풀이
- [[PGS] 점의 위치 구하기 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/e277a1dbdc42f088d3edf4e02ef16f99ee110f91) 
```swift
import Foundation

func solution(_ dot:[Int]) -> Int {
    if dot[0] > 0 && dot[1] > 0 { // 1사분면에 있는지 구함
        return 1
    } else if dot[0] < 0 && dot[1] > 0 { // 2사분면에 있는지 구함
        return 2
    } else if dot[0] < 0 && dot[1] < 0 { // 3사분면에 있는지 구함
        return 3
    }
    return 4
}
```
### 문제 풀이에 필요한 개념
- `if-else`
- 논리, 비교 연산자
### 다른 사람 풀이
```swift
// swift-case 이용
import Foundation

func solution(_ dot:[Int]) -> Int {
    switch (dot[0], dot[1]) {
    case (0..., 0...): return 1
    case (...0, 0...): return 2
    case (...0, ...0): return 3
    case (0..., ...0): return 4
    default: return 0
    }
}
```

<br>

## [2차원으로 만들기](https://school.programmers.co.kr/learn/courses/30/lessons/120842)
### 나의 문제 풀이
- [[PGS] 2차원으로 만들기 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/4e656dc8a9c3bd46afae7db81a221654c7ffce65) 
### 문제 풀이에 필요한 개념
- `stride(from:, through:, by:)`
- 배열의 `SubSequence`

<br>

## [공 던지기](https://school.programmers.co.kr/learn/courses/30/lessons/120843)
### 나의 문제 풀이
- [[PGS] 공 던지기 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/1999e4e4aaa29d9f6a3d35f50279ba893cb6028c) 
```swift
import Foundation

func solution(_ numbers:[Int], _ k:Int) -> Int {
    var result = -1 // 아래 반복문에서 첫번째로 던지는 번호가 1이 되기 위해 시작을 -1로 함 
    
    for i in 0..<k {
        result += 2 // 공은 옆옆 사람에게 던지기 때문에, 현재 던지는 번호에서 +2를 해주면 다음에 공을 던지는 번호를 구할 수 있음 
        
        if result > numbers.count { // 공을 던져야하는 번호가 최대 번호(numbers.count)보다 클 경우 처리하는 부분
            result %= numbers.count
        } 
    }
    return result
}
```
### 문제 풀이에 필요한 개념
- 반복문
- 사칙연산
### 다른 사람 풀이
```swift
import Foundation

func solution(_ numbers:[Int], _ k:Int) -> Int {
    return numbers[((k-1)*2) % numbers.count]
}
```

<br>

## [배열 회전시키기](https://school.programmers.co.kr/learn/courses/30/lessons/120844)
### 나의 문제 풀이
- [[PGS] 배열 회전시키기 / Level 0 / 10분](https://github.com/minsson/algorithm-study-in-swift/commit/754254aa2c69aed282b02912eb225c34d00d7a8b) 
```swift
import Foundation

func solution(_ numbers:[Int], _ direction:String) -> [Int] {
     var nums = numbers
    
    // 오른쪽 방향으로 한 칸씩 움직이는 경우
    // - 맨 오른쪽에(배열의 마지막)에 있던 것이 맨 왼쪽으로(배열의 첫번째) 이동함
    // - `removeLast()`를 호출하면 배열의 마지막 요소를 지우고 지운 값을 반환해 줌
    // - 배열 연산을 통해 마지막 요소와 마지막 요소를 제한 배열을 더해줌
    if direction == "right" {
        return [nums.removeLast()] + nums
    }
    
    // 왼쪽 방향으로 한 칸씩 움직이는 경우
    // - 맨 왼쪽(배열의 첫번째)에 있던 것이 맨 오른쪽으로(배열의 마지막) 이동함
    // - `removeFirst()`를 호출하면 배열의 첫번째 요소를 지우고 지운 값을 반환해 줌
    // - 배열 연산을 통해 첫번째 요소를 제한 배열과 첫번째 요소를 더해줌
    let first = [nums.removeFirst()]
    return nums + first
}
```
### 문제 풀이에 필요한 개념
- `removeLast()`
- `removeFirst()`
### 다른 사람 풀이
```swift
import Foundation

func solution(_ numbers:[Int], _ direction:String) -> [Int] {
    var nums = numbers
    direction == "right" ? nums.insert(nums.removeLast(), at: 0) : nums.append(nums.removeFirst())
    return nums
}
```

<br>

## [주사위의 개수](https://school.programmers.co.kr/learn/courses/30/lessons/120845)
### 나의 문제 풀이
- [[PGS] 주사위의 개수 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/e9a44d6cb49c881f082d286dc1f7270cb92aeba6) 
```swift
// (가로/n) * (세로/n) * (높이/n) 하면 box에 들어갈 수 있는 최대 주사위 개수를 구할 수 있음
import Foundation

func solution(_ box:[Int], _ n:Int) -> Int {
    let result = box.reduce(1) { x, y in // x: 이전에 계산한 값, y: 현재 box의 요소  
        y/n * x
    }
    return result
}
```
### 문제 풀이에 필요한 개념
- `reduce`
### 다른 사람 풀이
```swift
import Foundation

func solution(_ box:[Int], _ n:Int) -> Int {
    return box.map { $0 / n }.reduce(1, *)
}
```
<br>

## [최댓값 만들기 1](https://school.programmers.co.kr/learn/courses/30/lessons/120847)
### 나의 문제 풀이
- [[PGS] 최댓값 만들기 1 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/f04880f620ed362f41ac165813d4e4c2ecba7b9c) 
### 문제 풀이에 필요한 개념
- `sort(by:)`

<br>

## [팩토리얼](https://school.programmers.co.kr/learn/courses/30/lessons/120848)
### 나의 문제 풀이
- [[PGS] 팩토리얼 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/e2c31fb25c80395bd6ca6e25f5afdec9acc1afa8) 
### 문제 풀이에 필요한 개념
- 팩토리얼

<br>

## [모음 제거](https://school.programmers.co.kr/learn/courses/30/lessons/120849)
### 나의 문제 풀이
- [[PGS] 모음 제거 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/daa278cdb972e36c149f0d897839d22347859e86) 
### 문제 풀이에 필요한 개념
- `filter`
- `contains()`

<br>

## [문자열 정렬하기 1](https://school.programmers.co.kr/learn/courses/30/lessons/120850)
### 나의 문제 풀이
- [[PGS] 문자열 정렬하기 1 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/83a2c6cf2aa87185febe8158f31e5aed15dd3900)
```swift
import Foundation

func solution(_ my_string:String) -> [Int] {
    // Int형으로 변환할 수 없는 String은 nil값이 되는데 compactMap은 nil값을 제외한 걸 반환해줌 (숫자만 추출 가능)
    let result = my_string.compactMap { Int(String($0)) }.sorted() 
    return result
}
``` 
### 문제 풀이에 필요한 개념
- `compactMap`
- `sorted()`
### 다른 사람 풀이
```swift 
import Foundation

func solution(_ myString: String) -> [Int] {
    return try! NSRegularExpression(pattern: "[A-Z|a-z]").stringByReplacingMatches(in: myString, range: NSMakeRange(0, myString.count), withTemplate: "").map { Int(String($0)) ?? 0 }.sorted()
}
```

<br>

## [숨어있는 숫자의 덧셈 1](https://school.programmers.co.kr/learn/courses/30/lessons/120851)
### 나의 문제 풀이
- [[PGS] 숨어있는 숫자의 덧셈 1 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/f9c8e528c43030f9fc695558c170f69e176182c1)
```swift
import Foundation

func solution(_ my_string:String) -> Int {
    var result = 0
    
    // my_string에서 숫자인것만 추출하는 과정
    let numbers = my_string.filter { 
        $0.isNumber //isNumber: 숫자면 true, 아니면 false 반환함
    }
    
    // 숫자를 더하는 과정
    numbers.forEach {
        result += Int(String($0))!
    }
    return result
}
``` 
### 문제 풀이에 필요한 개념
- `filter`
- `isNumber`
- `forEach`
### 다른 사람 풀이
```swift
import Foundation

func solution(_ my_string:String) -> Int {
     return my_string.compactMap{Int(String($0))}.reduce(0,+)
}
```

<br>

## [소인수분해](https://school.programmers.co.kr/learn/courses/30/lessons/120852)
### 나의 문제 풀이
- [[PGS] 소인수분해 / Level 0 / 10분](https://github.com/minsson/algorithm-study-in-swift/commit/c1eab67063f62a37abd6da57f7c6053b5d4adae4) 
### 문제 풀이에 필요한 개념
- 소인수 구하는 법

<br>

## [컨트롤 제트](https://school.programmers.co.kr/learn/courses/30/lessons/120853)
### 나의 문제 풀이
- [[PGS] 컨트롤 제트 / Level 0 / 10분](https://github.com/minsson/algorithm-study-in-swift/commit/2e8240601f7c89b199e1f01dae60e37c70fc974e) 
### 문제 풀이에 필요한 개념
- `components(separatedBy:)`

<br>

## [배열 원소의 길이 ](https://school.programmers.co.kr/learn/courses/30/lessons/120854)
### 나의 문제 풀이
- [[PGS] 배열 원소의 길이 / Level 0 / 1분](https://github.com/minsson/algorithm-study-in-swift/commit/69aeb2fa3a16e4e6a398486bf7c2dc5574691780) 
### 문제 풀이에 필요한 개념
- `map`
- `count`

<br>

## [직사각형 넓이 구하기](https://school.programmers.co.kr/learn/courses/30/lessons/120860)
### 나의 문제 풀이
- [[PGS] 직사각형 넓이 구하기 / 레벨0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/73446e416f20a8714dcc2290cc704e9758a2974a)
```swift
import Foundation

func solution(_ dots:[[Int]]) -> Int {
    let dot = dots[0] // 기준점
    var width = 0 // 가로
    var height = 0 // 세로
    for i in (0..<dots.count) {
        if i != 0 {
            // 기준점과 x좌표가 같은 점을 찾아서 높이를 구함
            if dot[0] == dots[i][0] {
                height = abs(dot[1] - dots[i][1])
            }
            
            // 기준점과 y좌표가 같은 점을 찾아서 가로를 주함
            if dot[1] == dots[i][1] {
                width = abs(dot[0] - dots[i][0])
            }
        }
    }
    return width * height
}
```
### 문제 풀이에 필요한 개념
- 좌표평면 읽는 법
### 다른 사람 풀이
```swift
import Foundation

func solution(_ dots:[[Int]]) -> Int {
    let dots = dots.sorted(by: { ($0[0], $0[1]) < ($1[0], $1[1]) })
    return (dots.last![0] - dots.first![0]) * (dots.last![1] - dots.first![1])
}
```

<br>

## [캐릭터의 좌표](https://school.programmers.co.kr/learn/courses/30/lessons/120861)
### 나의 문제 풀이
- [[PGS] 캐릭터의 좌표 / Level 0 / 10분](https://github.com/minsson/algorithm-study-in-swift/commit/ac175973b5a73510d951f3d95dcb1716a84c1eb4) 
### 문제 풀이에 필요한 개념
- `if-esle`
- 논리연산자

<br>

## [최댓값 만들기 2](https://school.programmers.co.kr/learn/courses/30/lessons/120862)
### 나의 문제 풀이
- [[PGS] 최댓값 만들기 2 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/52a9d34006ec8435f19e48eb52b38b5404603952)
```swift
import Foundation

func solution(_ numbers:[Int]) -> Int {
    // 음수가 있을 경우를 대비해, 음수 중 가장 작은 값(절댓값이 가장 큰) 2개를 곱함
    var nums = numbers.sorted()
    let n1 = nums[0] * nums[1]
    
    // 양수 중 가장 큰 값 2개를 곱함
    nums.reverse()
    let n2 = nums[0] * nums[1]
    
    // 음수의 곱셈과 양수의 곱셈 중 큰 값을 반환
    return max(n1, n2)
}
```
### 문제 풀이에 필요한 개념
- `sorted()`
- `reverse()`
### 다른 사람 풀이
```swift
// sorted 한번만 사용
import Foundation

func solution(_ numbers:[Int]) -> Int {
    var numbers = numbers.sorted()
    return max(numbers[0] * numbers[1], numbers[numbers.count-1] * numbers[numbers.count - 2])
}
```

<br>

## [다항식 더하기](https://school.programmers.co.kr/learn/courses/30/lessons/120863)
### 나의 문제 풀이
- [[PGS] 다항식 더하기 / Level 0 / 20분](https://github.com/minsson/algorithm-study-in-swift/commit/0f460fea0bda1e52a878a804b0dd0d2b06005900)
```swift
import Foundation

func solution(_ polynomial:String) -> String {
    var num = 0
    var xNum = 0
    let str = polynomial.components(separatedBy: " + ")

    // x의 계수를 더해주는 과정
    str.filter {
        $0.contains("x")
    }.forEach {
        if $0.count > 1 {
            // `(숫자)x` 는 count가 1보다 크므로 x를 제외한 숫자만 추출하여 더함
            xNum += Int(Array($0.map {String($0)}[0..<$0.count-1]).joined())!
        } else {
            // `x` 는 count 가 1이고, 1이 생략된 형태이므로 그냥 1을 더함 
            xNum += 1
        }
    }

    // 상수항을 더해주는 과점
    str.filter {
        !$0.contains("x")
    }.forEach {
        num += Int($0)!
    }
    
    // 경우의 수에 따른 수식을 반환함
    if xNum == 0 {
        // 일차항이 없고 상수항만 있는 경우
        return "\(num)"
    } else if num == 0 {
        // 상수항이 없고 일차항의 계수가 1인 경우
        if xNum == 1 {
            return "x"
        }
        // 상수항이 없고 일차항의 계수가 1보다 큰 경우
        return "\(xNum)x"
    } else {
        // 상수항이 있고 일차항의 계수가 1인 경우
        if xNum == 1 {
            return "x + \(num)"
        }
        // 상수항이 있고 일차항의 계수가 1보다 큰 경우
        return "\(xNum)x + \(num)"
    }
}
```
### 문제 풀이에 필요한 개념
-`filter`
-`contains()`
### 다른 사람 풀이
```swift
func solution(_ polynomial: String) -> String {
    var xCount = 0
    var num = 0

    for s in polynomial.split(separator: " ") {
        if s.contains("x") {
            xCount += (s == "x" ? 1 : (Int(s.replacingOccurrences(of: "x", with: "")) ?? 0))
        } else if s != "+" {
            num += Int(s) ?? 0
        }
    }
    return (xCount != 0 ? xCount > 1 ? "\(xCount)x" : "x" : "") + (num != 0 ? "\((xCount != 0 ? " + " : ""))\(num)" : xCount == 0 ? "0" : "")
}
```

<br>

## [숨어있는 숫자의 덧셈 2](https://school.programmers.co.kr/learn/courses/30/lessons/120864)
### 나의 문제 풀이
- [[PGS] 숨어있는 숫자의 덧셈 2 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/d1ff9776c1c23d6a440407fa892df03e96ee488e) 
```swift
import Foundation

func solution(_ my_string:String) -> Int {
    var result = 0
    
    // 연속된 숫자를 판별하기 위해 문자는 공백(" ")으로 처리한 후 없앰
    // ex) "aAb1B2cC34oOp"
    //   -> 문자 공백 처리 : [" ", " ", " ", "1", " ", "2", " ", " ", "3", "4", " ", " ", " "]
    //   -> 배열에서 문자열로 만들기 :"   1 2  34   " (joined 과정안하면 splited 할때 문자열이 아닌 ArraySlice 타입이 됨)
    //   -> 공백으로 잘라 줌 : ["1", "2", "34"]
    let numbers = my_string.map { s -> String in
        if s.isNumber {
            return String(s)
        }
        return " "
    }.joined(separator: "").split(separator: " ")

    numbers.forEach({
        result += Int($0)!
    })
    
    return result
}
```
### 문제 풀이에 필요한 개념
- `isNumber`
- `joined(separator:)`
- `split(separator:)`

### 다른 사람 풀이
```swift
import Foundation

func solution(_ my_string:String) -> Int {
    let pattern = #"\d+"#
    let regex = try! NSRegularExpression(pattern: pattern)
    let range = NSRange(my_string.startIndex..<my_string.endIndex, in: my_string)
    let matches = regex.matches(in: my_string, range: range)

    return matches.reduce(0) { $0 +
        Int(NSString(string: my_string).substring(with: $1.range))!
    }
}
```

```swift
import Foundation

func solution(_ my_string:String) -> Int {
    return my_string.replacingOccurrences(of: "[a-zA-Z]", with: " ", options: .regularExpression).split(separator: " ", omittingEmptySubsequences: true).map { Int($0) ?? 0 }.reduce(0, +)
}
```
<br>

## [안전지대](https://school.programmers.co.kr/learn/courses/30/lessons/120866)
### 나의 문제 풀이
- [[PGS] 안전지대 / Level 0 / 20분](https://github.com/minsson/algorithm-study-in-swift/commit/d90a17daaf685418c7971f43d757c816826ead21)
### 문제 풀이에 필요한 개념
- 논리연산자

<br>

## [삼각형의 완성조건 2](https://school.programmers.co.kr/learn/courses/30/lessons/120868)
### 나의 문제 풀이
- [[PGS] 삼각형의 완성조건 2 / Level 0 / 15분](https://github.com/minsson/algorithm-study-in-swift/commit/bc907241cff4db305fe671af71dca113079fa35b) 
```swift
import Foundation

func solution(_ sides:[Int]) -> Int {
    var result = 0 
    
    // 가장 긴 변이 sides안에 있는 경우 
    for _ in (sides.max()! - sides.min()! + 1)..<(sides.max()!) {
        result += 1
    }

    // 가장 긴 변이 sides안에 없는 경우
    for _ in (sides.max()!)..<(sides.max()! + sides.min()!) {
        result += 1
    }
    
    return result
}
```
### 문제 풀이에 필요한 개념
- `max()`
- `min()`
### 다른 사람 풀이
```swift
import Foundation

func solution(_ sides:[Int]) -> Int {
    return sides[0]+sides[1]-abs(sides[0]-sides[1])-1
}
```

<br>

## [외계어 사전](https://school.programmers.co.kr/learn/courses/30/lessons/120869)
### 나의 문제 풀이
- [[PGS] 외계어 사전 / Level 0 / 15분](https://github.com/minsson/algorithm-study-in-swift/commit/2720533290be099d4664feafbdd1867d08d97dfe) 
### 문제 풀이에 필요한 개념
- `filter`
- `contains()`
- `sorted()`
- `joined(separator:)`

<br>

## [저주의 숫자 3](https://school.programmers.co.kr/learn/courses/30/lessons/120871)
### 나의 문제 풀이
- [[PGS] 저주의 숫자 3 / Level 0 / 10분](https://github.com/minsson/algorithm-study-in-swift/commit/555210788b3f36dc07459e3412fd1a30d9aff741) 
### 문제 풀이에 필요한 개념
- 반복문
- 논리 연산자
- `contains()`

<br>

## [겹치는 선분의 길이](https://school.programmers.co.kr/learn/courses/30/lessons/120876)
### 나의 문제 풀이
- [[PGS] 겹치는 선분의 길이 / Level 0 / 20분](https://github.com/minsson/algorithm-study-in-swift/commit/9d78da3791cb3c151a82da140ce15ebc8f55606d)
### 문제 풀이에 필요한 개념
- 반복문
- 논리 연산자
- 삼항 연산자

<br>

## [유한소수 판별하기](https://school.programmers.co.kr/learn/courses/30/lessons/120878)
### 나의 문제 풀이
- [[PGS] 유한소수 판별하기 / Level 0 / 30분](https://github.com/minsson/algorithm-study-in-swift/commit/9b251e9cd4f63f4ebed615587f04e94b89a946fb) 
### 문제 풀이에 필요한 개념
- 형변환
- 삼항 연산자
- 유한소수 특징

<br>

## [특이한 정렬](https://school.programmers.co.kr/learn/courses/30/lessons/120880)
### 나의 문제 풀이
- [[PGS] 특이한 정렬 / Level 0 / 15분](https://github.com/minsson/algorithm-study-in-swift/commit/79b3fa08ca36bcaa3a688506407de6d43d5e4607) 
### 문제 풀이에 필요한 개념
- 반복문
- 논리 연산자
### 다른 사람 풀이
```swift
import Foundation

func solution(_ numlist:[Int], _ n:Int) -> [Int] {
    return numlist.sorted(by: { (abs($0 - n), -$0) < (abs($1 - n), -$1) })
}
```
 
<br>

## [등수 매기기](https://school.programmers.co.kr/learn/courses/30/lessons//120882)
### 나의 문제 풀이
- [[PGS] 등수 매기기 / Level 0 / 20분](https://github.com/minsson/algorithm-study-in-swift/commit/eae592f48ed6dc54ae5d49724c84430e564d4b36) 
### 문제 풀이에 필요한 개념 
- `compactMap`
- `contains()`
### 다른 사람 풀이
```swift
import Foundation

func solution(_ score:[[Int]]) -> [Int] {
    var answer: [Int] = []
    let total = score.map { $0.reduce(0, +) }
    for tmp in total {
        answer.append(total.filter { $0 > tmp }.count + 1)
    }

    return answer
}
```

<br>

## [로그인 성공](https://school.programmers.co.kr/learn/courses/30/lessons/120883)
### 나의 문제 풀이
- [[PGS] 로그인 성공 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/7a1df93752cb454edfae4e5ae558e3884b5f4211) 
### 문제 풀이에 필요한 개념 
- 반복문
- 논리 연산자
### 다른 사람 풀이
```swift

import Foundation

func solution(_ id_pw:[String], _ db:[[String]]) -> String {
    return db.contains(id_pw) ? "login"
    : db.map{$0[0]}.contains(id_pw[0]) ? "wrong pw"
    : "fail"
}
```

<br>

## [치킨 쿠폰](https://school.programmers.co.kr/learn/courses/30/lessons//120884)
### 나의 문제 풀이
- [[PGS] 치킨 쿠폰 / Level 0 / 20분](https://github.com/minsson/algorithm-study-in-swift/commit/11f5b62e9fcb87d16f81673f636dcc0a1d0a376b) 
### 문제 풀이에 필요한 개념 
- 반복문
- 조건문
```swift
import Foundation

func solution(_ chicken:Int) -> Int {
    var chicken = chicken
    var service = 0
    var coupon = 0

    while chicken != 0 {
        coupon += chicken
        service += coupon / 10
        chicken = coupon / 10
        coupon %= 10
    }

    return service
}
```

<br>

## [이진수 더하기](https://school.programmers.co.kr/learn/courses/30/lessons/120885)
### 나의 문제 풀이
- [[PGS] 이진수 더하기 / Level 0 / 10분](https://github.com/minsson/algorithm-study-in-swift/commit/19b593f1facf536ca5491ac09cf444796c49b4d0) 
### 문제 풀이에 필요한 개념 
- `init(_:radix:)`

<br>

## [A로 B 만들기](https://school.programmers.co.kr/learn/courses/30/lessons/120886)
### 나의 문제 풀이
- [[PGS] A로 B 만들기 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/fad1de9c10f3f8fb62460957f75f534962a05dfa)
### 문제 풀이에 필요한 개념 
- `map`
- `sorted()`

<br>

## [k의 개수](https://school.programmers.co.kr/learn/courses/30/lessons/120887)
### 나의 문제 풀이
- [[PGS] k의 개수 / Level 0 / 10분](https://github.com/minsson/algorithm-study-in-swift/commit/cb5c0a29b855553583d8797c7264fb9aa0fa98b5) 
### 문제 풀이에 필요한 개념 
- `filter`

<br>

## [중복된 문자 제거](https://school.programmers.co.kr/learn/courses/30/lessons/120888)
### 나의 문제 풀이
- [[PGS] 중복된 문자 제거 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/4d725fd0ff202df0d305ab500aedc01d6616b1b2)
### 문제 풀이에 필요한 개념 
- `forEach`
- `cotains()`

<br>

## [삼각형의 완성조건 1](https://school.programmers.co.kr/learn/courses/30/lessons/120889)
### 나의 문제 풀이
- [[PGS] 삼각형의 완성조건 1 / Level 0 / 5분](https://github.com/minsson/algorithm-study-in-swift/commit/cbc9c7a7b5ec0bcdb8f3a469437889518107d8b7) 
### 문제 풀이에 필요한 개념 
-`sorted`

<br>

## [가까운 수](https://school.programmers.co.kr/learn/courses/30/lessons/120890)
### 나의 문제 풀이
- [[PGS] 가까운 수 / Level 0 / 10분](https://github.com/minsson/algorithm-study-in-swift/commit/ef6e5da02c55d99b648036a9cce723f820b86679) 
### 문제 풀이에 필요한 개념 
- `sorted()`
- `abs()`
### 다른 사람 풀이
```swift
import Foundation

func solution(_ array:[Int], _ n:Int) -> Int {
    return array.min(by: { (abs($0 - n), $0) < (abs($1 - n), $1) })!
}
```

<br>

## [369게임](https://school.programmers.co.kr/learn/courses/30/lessons/120891)
### 나의 문제 풀이
- [[PGS] 369게임 / Level 0 / 5분](https://github.com/seohyeon2/algorithm-study-in-swift/commit/ae38e9858ee375290fb9219563e69509877afc27)
### 문제 풀이에 필요한 개념 
- `filter`
- `contains()`

<br>

## [암호 해독](https://school.programmers.co.kr/learn/courses/30/lessons/120892)
### 나의 문제 풀이
- [[PGS] 대문자와 소문자 / Level 0 / 5분](https://github.com/seohyeon2/algorithm-study-in-swift/blob/seohyeon2/Seohyeon2/Seohyeon2/PGS/LEVEL_0/PGS_120892.swift)
### 문제 풀이에 필요한 개념  
- `map`

<br>

## [대문자와 소문자](https://school.programmers.co.kr/learn/courses/30/lessons/120893)
### 나의 문제 풀이
- [[PGS] 대문자와 소문자 / Level 0 / 5분](https://github.com/seohyeon2/algorithm-study-in-swift/blob/seohyeon2/Seohyeon2/Seohyeon2/PGS/LEVEL_0/PGS_120893.swift)
### 문제 풀이에 필요한 개념  
- `map`
- `lowercased()`
- `uppercased()`

<br>

## [영어가 싫어요](https://school.programmers.co.kr/learn/courses/30/lessons/120894)
### 나의 문제 풀이
- [[PGS] 영어가 싫어요 / Level 0 / 15분](https://github.com/seohyeon2/algorithm-study-in-swift/blob/seohyeon2/Seohyeon2/Seohyeon2/PGS/LEVEL_0/PGS_120894.swift) 
### 문제 풀이에 필요한 개념  
- `map`
- `joined(separator:)`
- `switch-case`
### 다른 사람 풀이
```swift
import Foundation

func solution(_ numbers:String) -> Int64 {
    let result = numbers
        .replacingOccurrences(of: "zero", with: "0")
        .replacingOccurrences(of: "one", with: "1")
        .replacingOccurrences(of: "two", with: "2")
        .replacingOccurrences(of: "three", with: "3")
        .replacingOccurrences(of: "four", with: "4")
        .replacingOccurrences(of: "five", with: "5")
        .replacingOccurrences(of: "six", with: "6")
        .replacingOccurrences(of: "seven", with: "7")
        .replacingOccurrences(of: "eight", with: "8")
        .replacingOccurrences(of: "nine", with: "9")

    return Int64(result)!
}
```
```swift
import Foundation

func solution(_ numbers:String) -> Int64 {
    let alphabet = ["zero":0, "one":1, "two":2, "three":3, "four":4, "five":5, "six":6, "seven":7, "eight":8, "nine":9]
    var result = ""
    var number = ""
    for n in numbers {
        number += String(n)
        if alphabet.keys.contains(number) {
            result += String(alphabet[number]!)
            number = ""
        }
    }
    return Int64(result)!
}
```

<br>

## [인덱스 바꾸기](https://school.programmers.co.kr/learn/courses/30/lessons/120895)
### 나의 문제 풀이
- [[PGS] 인덱스 바꾸기 / Level 0 / 5분](https://github.com/seohyeon2/algorithm-study-in-swift/blob/seohyeon2/Seohyeon2/Seohyeon2/PGS/LEVEL_0/PGS_120895.swift) 
### 문제 풀이에 필요한 개념 
- `map`
### 다른 사람 풀이
```swift
func solution(_ myString: String, _ num1: Int, _ num2: Int) -> String {
    var array = ArraySlice(myString)

    array.swapAt(num1, num2)
    return array.map { String($0) }.joined()
}
```

<br>

## [한 번만 등장한 문자](https://school.programmers.co.kr/learn/courses/30/lessons/120896)
### 나의 문제 풀이
- [[PGS] 한 번만 등장한 문자 / Level 0 / 20분](https://github.com/seohyeon2/algorithm-study-in-swift/blob/seohyeon2/Seohyeon2/Seohyeon2/PGS/LEVEL_0/PGS_120896.swift) 
### 문제 풀이에 필요한 개념 
- `map`
- `filter`
- `joined(separator:)`
- `sorted()`
### 다른 사람 풀이
```swift
func solution(_ s: String) -> String {
    return Dictionary(grouping: Array(s).map(String.init), by: { $0 }).filter { $0.value.count <= 1 }
        .map { $0.key }
        .sorted(by: <)
        .joined()
}
```