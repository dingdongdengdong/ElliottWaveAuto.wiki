# 코드 설명: WaveRule 추상 기본 클래스 및 구체적인 파동 규칙 구현

이 문서는 제공된 Python 코드를 자세히 설명합니다. 이 코드는 엘리엇 파동 이론과 같은 기술적 분석에서 사용되는 파동 패턴 규칙을 정의하기 위한 프레임워크를 설정합니다. `WaveRule`이라는 추상 기본 클래스와 이를 상속받아 임펄스 파동, 조정 파동 등의 특정 규칙을 구현하는 여러 구체적인 클래스들로 구성됩니다.

## 목차

1.  [개요](#개요)
2.  [임포트](#임포트)
3.  [WaveRule 클래스 (추상 기본 클래스)](#waverule-클래스-추상-기본-클래스)
    * [클래스 설명 (Docstring)](#클래스-설명-docstring)
    * [초기화 (`__init__`)](#초기화-__init__)
    * [추상 메서드 (`set_conditions`)](#추상-메서드-set_conditions)
    * [특수 메서드 (`__repr__`)](#특수-메서드-__repr__)
4.  [Impulse 클래스](#impulse-클래스)
    * [클래스 설명 (Docstring)](#클래스-설명-docstring-1)
    * [메서드 (`set_conditions`)](#메서드-set_conditions-1)
5.  [Correction 클래스](#correction-클래스)
    * [클래스 설명 (Docstring)](#클래스-설명-docstring-2)
    * [메서드 (`set_conditions`)](#메서드-set_conditions-2)
6.  [TDWave 클래스](#tdwave-클래스)
    * [클래스 설명 (Docstring)](#클래스-설명-docstring-3)
    * [메서드 (`set_conditions`)](#메서드-set_conditions-3)
7.  [LeadingDiagonal 클래스](#leadingdiagonal-클래스)
    * [클래스 설명 (Docstring)](#클래스-설명-docstring-4)
    * [메서드 (`set_conditions`)](#메서드-set_conditions-4)
    * [메서드 (`slope`)](#메서드-slope)

## 개요

이 코드는 다양한 파동 패턴(예: 임펄스, 조정, 다이아고날)에 대한 규칙을 정의하고 관리하기 위한 구조를 제공합니다. `WaveRule` 추상 클래스는 모든 파동 규칙 클래스가 따라야 하는 기본 인터페이스를 정의하며, 각 하위 클래스는 특정 파동 패턴에 대한 고유한 조건 세트를 구현합니다. 이러한 조건들은 일반적으로 파동 간의 가격 및 시간 관계를 나타냅니다. `WavePattern` 클래스 (이전 코드에서 설명됨)는 이러한 `WaveRule` 객체를 사용하여 특정 `MonoWave` 시퀀스가 유효한 패턴을 형성하는지 검증할 수 있습니다.

## 임포트

```python
from __future__ import annotations
from abc import ABC, abstractmethod
```

* `from __future__ import annotations`: 타입 힌트에서 현재 정의되지 않은 이름을 사용할 수 있도록 합니다. 예를 들어, 클래스 메서드 내에서 해당 클래스 자신을 타입 힌트로 사용할 때 유용합니다.
* `from abc import ABC, abstractmethod`: `abc` (Abstract Base Classes) 모듈에서 `ABC`와 `abstractmethod`를 가져옵니다.
    * `ABC`: 추상 기본 클래스를 만들기 위한 헬퍼 클래스입니다.
    * `abstractmethod`: 추상 메서드를 선언하기 위한 데코레이터입니다. 추상 메서드는 하위 클래스에서 반드시 구현해야 합니다.

## WaveRule 클래스 (추상 기본 클래스)

```python
class WaveRule(ABC):
    """
    base class for implementing wave rules
    """
    def __init__(self, name: str):
        self.name = name
        self.conditions = self.set_conditions()

    @abstractmethod
    def set_conditions(self):
        pass

    def __repr__(self):
        return str(self.conditions)
```

### 클래스 설명 (Docstring)

* 이 클래스는 파동 규칙을 구현하기 위한 기본 클래스(추상 기본 클래스)입니다. 직접 인스턴스화할 수 없으며, 특정 파동 규칙을 정의하려면 이 클래스를 상속받아야 합니다.

### 초기화 (`__init__`)

```python
def __init__(self, name: str):
    self.name = name
    self.conditions = self.set_conditions()
```

* **매개변수**:
    * `name: str`: 규칙의 이름 (예: "Impulse", "Correction").
* **인스턴스 변수**:
    * `self.name`: 입력받은 규칙 이름을 저장합니다.
    * `self.conditions`: `self.set_conditions()` 메서드를 호출하여 반환된 값을 저장합니다. 이 값은 특정 파동 규칙에 대한 조건들을 담고 있는 딕셔너리 형태가 될 것입니다.

### 추상 메서드 (`set_conditions`)

```python
@abstractmethod
def set_conditions(self):
    pass
```

* `@abstractmethod` 데코레이터는 이 메서드가 추상 메서드임을 나타냅니다.
* `WaveRule`을 상속하는 모든 하위 클래스는 이 `set_conditions` 메서드를 반드시 구현해야 합니다.
* 이 메서드의 역할은 해당 파동 규칙에 대한 구체적인 조건들을 정의하고 반환하는 것입니다. 조건들은 보통 딕셔너리 형태로 구성되며, 각 조건은 검사에 필요한 파동, 검증 함수, 위반 시 메시지 등을 포함합니다.

### 특수 메서드 (`__repr__`)

```python
def __repr__(self):
    return str(self.conditions)
```

* `WaveRule` 객체의 "공식적인" 문자열 표현을 반환합니다.
* 객체를 `print()` 하거나 인터랙티브 환경에서 평가할 때 호출됩니다.
* 여기서는 `self.conditions` 딕셔너리를 문자열로 변환하여 반환하므로, 규칙 객체를 출력하면 해당 규칙의 조건들이 표시됩니다.

## Impulse 클래스

```python
class Impulse(WaveRule):
    """
    Rules for an impulsive wave according to
    [https://www.goldseiten-forum.com/attachment/113839-elliottwellentutorial-pdf/](https://www.goldseiten-forum.com/attachment/113839-elliottwellentutorial-pdf/)
    """
    def set_conditions(self):
        # condition returns TRUE -> no exit
        conditions = {  # WAVE 2
            "w2_1": {
                "waves": ["wave1", "wave2"],
                "function": lambda wave1, wave2: wave2.low > wave1.low,
                "message": "End of Wave2 is lower than Start of Wave1.",
            },
            # ... (다른 규칙들 생략) ...
            "w5_2": {
                "waves": ["wave1", "wave5"],
                "function": lambda wave1, wave5: wave5.length < 2.0 * wave1.length,
                "message": "Wave5 is longer (value wise) than Wave1", # 메시지와 조건 불일치 가능성 있음
            },
        }
        return conditions
```

### 클래스 설명 (Docstring)

* 이 클래스는 `WaveRule`을 상속받아 임펄스 파동(Elliott Wave 이론의 기본 추진 파동)에 대한 규칙을 정의합니다.
* 참고 자료로 독일어 포럼의 PDF 링크가 제공됩니다.

### 메서드 (`set_conditions`)

* 이 메서드는 임펄스 파동이 만족해야 하는 조건들을 딕셔너리 형태로 정의하고 반환합니다.
* **조건 구조**:
    * 딕셔너리의 각 키 (예: `"w2_1"`, `"w3_1"`)는 개별 규칙을 식별합니다.
    * 각 값은 다음 키를 포함하는 또 다른 딕셔너리입니다:
        * `"waves"`: 이 규칙을 검증하는 데 필요한 파동들의 식별자 리스트 (예: `["wave1", "wave2"]`). 이 식별자들은 `WavePattern` 객체의 `waves` 딕셔너리 키와 일치해야 합니다.
        * `"function"`: `MonoWave` 객체들을 인자로 받는 람다 함수입니다. 이 함수는 해당 규칙 조건이 충족되면 `True`를, 그렇지 않으면 `False`를 반환합니다. (주석에 "condition returns TRUE -> no exit"라고 되어 있는데, 이는 함수가 `True`를 반환하면 규칙을 위반하지 않았다는 의미로 해석됩니다.)
        * `"message"`: 규칙이 위반되었을 때 (즉, 함수가 `False`를 반환했을 때) 표시될 메시지입니다.
* **정의된 규칙 (예시)**:
    * **WAVE 2 규칙**:
        * `w2_1`: 2번 파동의 저점은 1번 파동의 시작점(저점)보다 높아야 합니다 (`wave2.low > wave1.low`).
        * `w2_2`: 2번 파동의 길이는 1번 파동 길이의 20% 이상이어야 합니다 (`wave2.length >= 0.2 * wave1.length`).
        * `w2_3`: 1번 파동의 기간보다 2번 파동 기간의 9배가 더 커야 합니다 (`9 * wave2.duration > wave1.duration`). 이는 2번 파동이 1번 파동에 비해 시간적으로 지나치게 길지 않아야 한다는 의미일 수 있습니다 (예: 2번 파동 기간 < 1번 파동 기간 * 9).
    * **WAVE 3 규칙**:
        * `w3_1`: 3번 파동은 1, 3, 5번 파동 중에서 가장 짧아서는 안 됩니다.
        * `w3_2`: 3번 파동의 고점은 1번 파동의 고점보다 높아야 합니다.
        * `w3_3`: 3번 파동의 길이는 1번 파동 길이의 1/3 이상이어야 합니다.
        * `w3_4`: 3번 파동의 길이는 2번 파동의 길이보다 커야 합니다.
        * `w3_5`: 1번 파동 기간보다 3번 파동 기간의 7배가 커야 합니다. (2번 파동 규칙과 유사한 해석)
    * **WAVE 4 규칙**:
        * `w4_1`: 4번 파동의 저점은 1번 파동의 고점보다 높아야 합니다 (1번 파동과 4번 파동의 중첩 금지 규칙).
        * `w4_2`: 4번 파동의 길이는 2번 파동 길이의 1/3 이상이어야 합니다. (메시지에는 "End of Wave1"라고 되어있으나, 코드는 `wave2`를 사용합니다.)
    * **WAVE 5 규칙**:
        * `w5_1`: 5번 파동의 고점은 3번 파동의 고점보다 높아야 합니다 (절단(truncation)되지 않은 경우).
        * `w5_2`: 5번 파동의 길이는 1번 파동 길이의 2배 미만이어야 합니다. (메시지는 "Wave5 is longer...than Wave1"로 되어 있어 조건과 반대 의미일 수 있습니다. 코드는 `wave5.length < 2.0 * wave1.length`이므로 "Wave5는 Wave1 길이의 2배보다 짧아야 한다"가 맞습니다.)

## Correction 클래스

```python
class Correction(WaveRule):
    """
    Rules for a corrective wave according to
    [https://www.goldseiten-forum.com/attachment/113839-elliottwellentutorial-pdf/](https://www.goldseiten-forum.com/attachment/113839-elliottwellentutorial-pdf/)
    """
    def set_conditions(self):
        conditions = {  # WAVE B (주석은 WAVE B를 나타내지만, 키는 w2_x, w3_x 형태)
            "w2_1": { # 파동 B에 대한 규칙으로 보임 (waveA, waveB 사용)
                "waves": ["wave1", "wave2"], # 'waveA', 'waveB'로 매핑될 것으로 예상
                "function": lambda waveA, waveB: waveA.high > waveB.high,
                "message": "End of WaveB is higher than Start of WaveA.",
            },
            "w2_2": { # 파동 C에 대한 규칙으로 보임 (waveA, waveC 사용)
                "waves": ["wave1", "wave3"], # 'waveA', 'waveC'로 매핑될 것으로 예상
                "function": lambda waveA, waveC: waveA.low > waveC.low, # 하락 조정이라면 waveC.low < waveA.low 또는 waveC.low < waveB.low 가 일반적
                "message": "End of WaveB is higher than Start of WaveA.", # 메시지가 w2_1과 동일
            },
            # ... (다른 규칙들 생략) ...
             "w3_2": { # 파동 B에 대한 규칙으로 보임
                "waves": ["wave1", "wave2"],
                "function": lambda waveA, waveB: waveB.length > 0.35 * waveA.length,
                "message": "WaveB shorter (value wise) than 0.35 x WaveA.", # 메시지와 조건 불일치
            },
        }
        return conditions
```

### 클래스 설명 (Docstring)

* 이 클래스는 `WaveRule`을 상속받아 조정 파동(Elliott Wave 이론에서 추세와 반대 방향으로 움직이는 파동, 보통 A-B-C 3개 파동으로 구성)에 대한 규칙을 정의합니다.
* 임펄스 클래스와 동일한 참고 자료 링크가 제공됩니다.

### 메서드 (`set_conditions`)

* 조정 파동(일반적으로 A, B, C 파동으로 레이블링됨)이 만족해야 하는 조건들을 딕셔너리 형태로 정의합니다.
* **키 명명 규칙 및 파동 매핑**: `conditions` 딕셔너리의 키는 "w2\_x", "w3\_x" 형태를 사용하지만, 람다 함수 내의 파라미터 이름은 `waveA`, `waveB`, `waveC`를 사용하고 있습니다. `WavePattern` 클래스에서 파동 개수가 3개일 때 'wave1'->'waveA', 'wave2'->'waveB', 'wave3'->'waveC'로 매핑하는 로직이 구현되어야 이 규칙들이 올바르게 작동할 것입니다 (이전 `WavePattern` 코드의 `TODO` 주석과 관련됨).
* **정의된 규칙 (예시 및 주의사항)**:
    * `w2_1`: 파동 A의 고점이 파동 B의 고점보다 높아야 합니다. (`waveA.high > waveB.high`). 이는 일반적인 플랫 조정이나 지그재그 조정의 B파동의 특성과 다를 수 있습니다 (예: 플랫에서 B파는 A파 고점 근처 또는 초과, 지그재그에서 B파는 A파를 덜 되돌림). 메시지 "End of WaveB is higher than Start of WaveA"는 코드와 다른 내용을 설명합니다.
    * `w2_2`: 파동 A의 저점이 파동 C의 저점보다 높아야 합니다 (`waveA.low > waveC.low`). 만약 하락 조정이라면, C파동은 A파동의 저점보다 낮게 끝나는 것이 일반적입니다. 메시지는 `w2_1`과 동일합니다.
    * `w2_3`: 파동 A의 길이가 파동 B의 길이보다 커야 합니다 (`waveA.length > waveB.length`).
    * `w2_4`: 파동 B의 기간은 파동 A 기간의 10배 미만이어야 합니다.
    * `w2_5`: 파동 C의 길이는 파동 A 길이의 60% 이상이어야 합니다.
    * `w2_6`: 파동 C의 길이는 파동 A 길이의 2.61배 미만이어야 합니다. (메시지는 WaveB를 언급)
    * `w2_7`: 파동 B의 길이는 파동 A 길이의 0.618배 미만이어야 합니다. (메시지는 "WaveB longer"로 조건과 반대)
    * `w3_1`: 파동 C의 기간은 파동 A 기간의 10배 미만이어야 합니다. (메시지는 WaveB를 언급)
    * `w3_2`: 파동 B의 길이는 파동 A 길이의 0.35배 이상이어야 합니다. (메시지는 "WaveB shorter"로 조건과 반대)
    * **주의**: `Correction` 클래스의 규칙들과 메시지 간에 불일치가 여러 군데 보입니다. 또한, 람다 함수의 파라미터 이름(waveA, waveB, waveC)과 `waves` 리스트의 값(["wave1", "wave2", "wave3"]) 간의 매핑이 중요합니다.

## TDWave 클래스

```python
class TDWave(WaveRule):
    """
    Setup for a Tiedje Dream Wave: Wave 2 corrects ~ fib level 61.8
    [https://www.amazon.de/Elliott-Wellen-leicht-verst%C3%A4ndlich-Andre-Tiedje/dp/3898795039/](https://www.amazon.de/Elliott-Wellen-leicht-verst%C3%A4ndlich-Andre-Tiedje/dp/3898795039/)
    """
    def set_conditions(self):
        # condition returns TRUE -> no exit
        conditions = {  # WAVE 2
            "w2_1": {
                "waves": ["wave1", "wave2"],
                "function": lambda wave1, wave2: wave2.length > wave1.length * 0.59,
                "message": "End of Wave2 corrected less  50% of Wave1.", # 메시지는 50%이나 코드는 59%
            },
            "w2_2": {
                "waves": ["wave1", "wave2"],
                "function": lambda wave1, wave2: wave2.length < wave1.length * 0.64,
                "message": "End of Wave2 corrected more than 65% of Wave1.", # 메시지는 65%이나 코드는 64%
            },
            "w2_3": {
                "waves": ["wave1", "wave2"],
                "function": lambda wave1, wave2: 9 * wave2.duration > wave1.duration,
                "message": "Wave2 is longer than 9x Wave1",
            },
        }
        return conditions
```

### 클래스 설명 (Docstring)

* 이 클래스는 "Tiedje Dream Wave"라는 특정 파동 설정에 대한 규칙을 정의합니다.
* 핵심 특징은 2번 파동이 1번 파동의 약 61.8% 피보나치 되돌림 수준까지 조정되는 것입니다.
* Andre Tiedje의 저서 "Elliott-Wellen leicht verständlich"를 참고 자료로 제시합니다.

### 메서드 (`set_conditions`)

* Tiedje Dream Wave의 2번 파동에 대한 특정 조건들을 정의합니다.
* **정의된 규칙**:
    * `w2_1`: 2번 파동의 길이는 1번 파동 길이의 59%를 초과해야 합니다 (`wave2.length > wave1.length * 0.59`).
    * `w2_2`: 2번 파동의 길이는 1번 파동 길이의 64% 미만이어야 합니다 (`wave2.length < wave1.length * 0.64`).
        * 이 두 조건을 종합하면, 2번 파동의 되돌림 크기는 1번 파동 길이의 59% ~ 64% 사이여야 합니다 (대략 61.8% 근처).
    * `w2_3`: `Impulse` 클래스의 `w2_3` 규칙과 동일하게, 2번 파동의 기간 제한을 둡니다.
    * **주의**: 메시지와 코드의 퍼센티지 값이 약간 다릅니다 (예: "50%" vs 0.59, "65%" vs 0.64).

## LeadingDiagonal 클래스

```python
class LeadingDiagonal(WaveRule):
    """
    Sames as Impulse but with exceptions:
    - End of Wave 4 lower than End Wave 1
    - trend lines of wave 2-4 and 1-3 converge
    """
    def set_conditions(self):
        # condition returns TRUE -> no exit
        conditions = {  # WAVE 2
            "w2_0": {
                "waves": ["wave1", "wave2", "wave3", "wave4"],
                "function": lambda wave1, wave2, wave3, wave4: self.slope(
                    wave2.idx_end, wave4.idx_end, wave2.low, wave4.low
                )
                > self.slope(wave1.idx_end, wave3.idx_end, wave1.high, wave3.high)
                and self.slope(wave1.idx_end, wave3.idx_end, wave1.high, wave3.high)
                > 0,
                "message": "Trend lines of Wave1-3 and Wave2-4 not forming Leading Diagonal.",
            },
            "w2_1": {
                "waves": ["wave1", "wave2"],
                "function": lambda wave1, wave2: wave2.low > wave1.low,
                "message": "End of Wave2 is lower than Start of Wave1.",
            },
            # ... (Impulse와 유사한 다른 규칙들) ...
            "w4_1": { # Impulse와 다른 주요 규칙
                "waves": ["wave1", "wave4"],
                "function": lambda wave1, wave4: wave4.low < wave1.high, # 4번 파동이 1번 파동과 중첩 허용
                "message": "End of Wave4 is not lower than End of Wave1", # 메시지는 약간 혼란스러움
            },
            # ... (Impulse와 유사한 다른 규칙들) ...
             "w5_4": {
                "waves": ["wave3", "wave5"],
                "function": lambda wave3, wave5: wave5.length < wave3.length,
                "message": "Wave5 is not shorter (value wise) than Wave3", # 메시지와 조건 불일치
            },
        }
        return conditions

    def slope(self, x1: int, x2: int, y1: float, y2: float):
        """
        returns the slope between two data points
        # ... (docstring의 ASCII art 생략) ...
        :param x1:
        :param x2:
        :param y1:
        :param y2:
        :return:
        """
        delta_x = x2 - x1
        delta_y = y2 - y1
        return delta_y / delta_x
```

### 클래스 설명 (Docstring)

* 이 클래스는 리딩 다이아고날(Leading Diagonal) 파동 패턴에 대한 규칙을 정의합니다.
* 리딩 다이아고날은 임펄스 파동과 유사하지만 다음과 같은 주요 예외 사항이 있습니다:
    * 4번 파동의 끝이 1번 파동의 끝보다 낮을 수 있습니다 (즉, 1번 파동과 4번 파동이 중첩될 수 있습니다).
    * 2번-4번 파동을 잇는 추세선과 1번-3번 파동을 잇는 추세선이 수렴하는 형태(쐐기형)를 이룹니다.

### 메서드 (`set_conditions`)

* 리딩 다이아고날 패턴의 조건들을 정의합니다. 많은 규칙이 `Impulse` 클래스와 유사하지만, 핵심적인 차이점을 반영하는 규칙들이 포함됩니다.
* **정의된 규칙 (주요 차이점 및 예시)**:
    * `w2_0` (새로운 규칙):
        * `waves`: `["wave1", "wave2", "wave3", "wave4"]` (4개의 파동 필요)
        * `function`: `self.slope` 메서드를 사용하여 두 추세선의 기울기를 계산하고 비교합니다.
            * 2번 파동의 끝과 4번 파동의 끝을 잇는 하단 추세선의 기울기 (`slope(wave2.idx_end, wave4.idx_end, wave2.low, wave4.low)`)
            * 1번 파동의 끝과 3번 파동의 끝을 잇는 상단 추세선의 기울기 (`slope(wave1.idx_end, wave3.idx_end, wave1.high, wave3.high)`)
            * 조건: (하단 추세선 기울기 > 상단 추세선 기울기) AND (상단 추세선 기울기 > 0). 이는 상승하는 쐐기형(수렴형) 패턴을 의미합니다. 하단 추세선이 상단 추세선보다 더 가파르게 상승해야 수렴합니다.
        * `message`: 추세선이 리딩 다이아고날 형태를 이루지 않음을 알립니다.
    * `w2_1` ~ `w3_5`: `Impulse` 클래스의 해당 규칙들과 대부분 동일하거나 유사합니다.
    * `w4_1` (핵심 차이점):
        * `function`: `wave4.low < wave1.high`. 이는 4번 파동의 저점이 1번 파동의 고점보다 낮을 수 있음을 허용하여, 1번과 4번 파동의 중첩을 가능하게 합니다. 이는 표준 임펄스 규칙(`wave4.low > wave1.high`)과 반대입니다.
        * `message`: "End of Wave4 is not lower than End of Wave1" 메시지는 코드와 정확히 일치하지 않거나, "Wave 4의 저점이 Wave 1의 고점보다 낮지 않다 (즉, 중첩되지 않는다)면 규칙 위반"으로 해석될 수 있어 혼란을 줄 수 있습니다. 코드는 `wave4.low < wave1.high` (중첩 허용)이 `True`여야 규칙 통과입니다.
    * `w5_1` ~ `w5_4`: `Impulse` 클래스의 5번 파동 규칙들과 유사하지만, `w5_4`의 메시지와 조건이 불일치합니다. 코드는 `wave5.length < wave3.length` (5번 파동이 3번 파동보다 짧아야 함) 입니다.

### 메서드 (`slope`)

```python
def slope(self, x1: int, x2: int, y1: float, y2: float):
    # ... (docstring 생략) ...
    delta_x = x2 - x1
    delta_y = y2 - y1
    return delta_y / delta_x
```

* **목적**: 두 데이터 포인트 (x1, y1)과 (x2, y2) 사이의 기울기를 계산합니다.
* **매개변수**:
    * `x1`, `x2`: x축 좌표 (여기서는 파동의 인덱스 `idx_end`가 사용됨).
    * `y1`, `y2`: y축 좌표 (여기서는 파동의 가격 `low` 또는 `high`가 사용됨).
* **로직**:
    * `delta_x = x2 - x1` (x의 변화량)
    * `delta_y = y2 - y1` (y의 변화량)
    * 기울기 = `delta_y / delta_x`
* `ZeroDivisionError` (즉, `x1 == x2`인 경우)에 대한 처리는 포함되어 있지 않습니다. 파동의 끝 인덱스가 동일한 경우는 일반적이지 않으므로 문제가 되지 않을 수 있습니다.