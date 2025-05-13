# 코드 설명: WavePattern 클래스

이 클래스는 연속적인 `MonoWave` 객체들로부터 파동 패턴(예: 임펄스 파동의 경우 5개, 조정 파동의 경우 3개)을 구성하고, 이러한 패턴에 특정 규칙을 적용하여 유효성을 검사하는 데 사용됩니다.

## 목차

1.  [개요](#개요)
2.  [임포트](#임포트)
3.  [WavePattern 클래스](#wavepattern-클래스)
    * [클래스 설명 (Docstring)](#클래스-설명-docstring)
    * [초기화 (`__init__`)](#초기화-__init__)
    * [메서드 (`check_rule`)](#메서드-check_rule)
    * [프로퍼티 (Properties)](#프로퍼티-properties)
        * [`low`](#low)
        * [`high`](#high)
        * [`idx_start`](#idx_start)
        * [`idx_end`](#idx_end)
        * [`dates`](#dates)
        * [`values`](#values)
        * [`labels`](#labels)
    * [특수 메서드 (Special Methods)](#특수-메서드-special-methods)
        * [`__eq__`](#__eq__)
        * [`__hash__`](#__hash__)

## 개요

`WavePattern` 클래스는 금융 시장 분석, 특히 엘리엇 파동 이론과 같은 파동 이론에서 사용되는 파동 패턴을 모델링합니다. 이 클래스는 여러 개의 `MonoWave` (단일 파동) 객체를 받아 하나의 복합적인 파동 패턴으로 결합하고, 정의된 규칙(`WaveRule`)을 통해 해당 패턴이 유효한지 검증하는 기능을 제공합니다. 또한, 패턴의 전반적인 특성(최저가, 최고가, 시작/종료 인덱스, 날짜, 값, 레이블 등)을 쉽게 접근할 수 있도록 프로퍼티를 제공합니다.

## 임포트

```python
from models.WaveRules import WaveRule
from models.MonoWave import MonoWaveUp, MonoWaveDown
```

* `from models.WaveRules import WaveRule`: `models.WaveRules` 모듈에서 `WaveRule` 클래스를 가져옵니다. 이 클래스는 파동 패턴이 만족해야 하는 특정 규칙들을 정의하는 데 사용될 것으로 보입니다.
* `from models.MonoWave import MonoWaveUp, MonoWaveDown`: 이전에 설명된 `models.MonoWave` 모듈에서 상승 단일 파동(`MonoWaveUp`)과 하강 단일 파동(`MonoWaveDown`) 클래스를 가져옵니다. 이들은 `WavePattern`을 구성하는 기본 단위가 됩니다.

## WavePattern 클래스

### 클래스 설명 (Docstring)

```python
class WavePattern:
    """
    Class to build a wave pattern from consecutive MonoWaves, e.g. 5 for an impulse and 3 for a correction
    """
```

* 이 클래스는 연속적인 `MonoWave` 객체들로부터 파동 패턴을 만듭니다. 예를 들어, 임펄스 파동은 5개의 `MonoWave`로, 조정 파동은 3개의 `MonoWave`로 구성될 수 있습니다.

### 초기화 (`__init__`)

```python
def __init__(self, waves: list, wave_options: list = None, verbose: bool = False):
    self.__waves = waves  # 입력된 MonoWave 객체 리스트 (private)
    self.__verobse = verbose  # 규칙 위반 시 상세 메시지 출력 여부 (private, 오타: verbose가 되어야 함)
    self.degree = waves[0].degree  # 패턴의 등급은 첫 번째 MonoWave의 등급을 따름
    self.type = str  # 파동 패턴의 타입 (예: 'impulse', 'correction', 'zigzag'), 초기에는 타입 힌트만
    self.wave_options = wave_options # 파동 옵션 (사용처는 이 코드 내에서 명확하지 않음)

    __waves_dict = dict()
    for i, wave in enumerate(self.__waves):
        # TODO if len waves = 3 -> map 1 - a etc
        key = f'wave{i+1}'  # MonoWave에 'wave1', 'wave2' 등의 키를 부여
        __waves_dict.setdefault(key, wave)

    self.waves = __waves_dict # MonoWave들을 딕셔너리 형태로 저장
```

* **매개변수**:
    * `waves: list`: `MonoWave` (또는 `MonoWaveUp`, `MonoWaveDown`) 객체들의 리스트. 이들이 모여 하나의 `WavePattern`을 형성합니다.
    * `wave_options: list = None`: 파동 패턴에 대한 추가적인 옵션 리스트. 이 코드 스니펫만으로는 구체적인 용도가 명확하지 않지만, 패턴 생성이나 분석에 있어 다양한 선택지를 제공하기 위함일 수 있습니다.
    * `verbose: bool = False`: `check_rule` 메서드에서 규칙 위반 시 상세 정보를 출력할지 여부를 결정합니다. 기본값은 `False` (출력 안 함)입니다. (변수명에 오타 `__verobse`가 있습니다.)
* **인스턴스 변수 초기화**:
    * `self.__waves`: 입력받은 `MonoWave` 객체 리스트를 내부적으로 저장합니다. (변수명 앞에 `__`가 붙어 private 변수처럼 사용하려는 의도로 보입니다.)
    * `self.__verobse`: `verbose` 매개변수 값을 저장합니다. (오타 주의)
    * `self.degree`: 파동 패턴의 등급(degree)을 첫 번째 구성 `MonoWave` 객체(`waves[0]`)의 등급으로 설정합니다. 이는 패턴 전체의 규모나 시간 프레임을 나타냅니다.
    * `self.type`: 파동 패턴의 유형(예: "impulse", "correction", "zigzag")을 저장하기 위한 변수입니다. 초기화 시점에는 타입 힌트(`str`)만 주어지고, 실제 값은 다른 로직을 통해 할당될 것으로 예상됩니다.
    * `self.wave_options`: 입력받은 `wave_options`를 저장합니다.
    * `self.waves`: 입력된 `MonoWave` 리스트를 딕셔너리 형태로 변환하여 저장합니다.
        * 각 `MonoWave` 객체는 `enumerate`를 사용하여 순서대로 "wave1", "wave2", ... 와 같은 키와 함께 `__waves_dict`에 저장됩니다.
        * `setdefault` 메서드는 이미 키가 존재하면 값을 변경하지 않고, 존재하지 않으면 새 키와 값을 추가합니다. 여기서는 순차적으로 키를 생성하므로 일반적인 할당과 유사하게 동작합니다.
        * **`TODO` 주석**: `if len waves = 3 -> map 1 - a etc`라는 주석은 파동의 개수가 3개일 경우 (예: 조정 파동 ABC) 키를 "waveA", "waveB", "waveC" 등으로 매핑하는 기능을 추가할 계획이 있음을 시사합니다. 현재 로직에서는 숫자 기반("wave1", "wave2", "wave3")으로만 저장됩니다.

### 메서드 (`check_rule`)

```python
def check_rule(self, waverule: WaveRule) -> bool:
    """
    Checks if WaveRule is valid for the WavePattern

    :param waverule: WaveRule 객체
    :return: 모든 WaveRule 조건이 충족되면 True, 그렇지 않으면 False
    """
    for rule, conditions in waverule.conditions.items():
        no_of_waves = len(conditions.get('waves')) # 규칙 조건에 사용될 파동의 수
        function = conditions.get('function') # 적용할 규칙 검사 함수
        message = conditions.get('message') # 규칙 위반 시 출력될 메시지

        # 규칙 조건에 명시된 파동들을 self.waves 딕셔너리에서 가져옴
        if no_of_waves == 2:
            wave1 = self.waves.get(conditions.get('waves')[0])
            wave2 = self.waves.get(conditions.get('waves')[1])
            if not function(wave1, wave2): # 규칙 함수를 실행하여 False가 반환되면
                if self.__verobse: # verbose 모드가 True이면
                    print(f'Rule Violation of {waverule.name} for condition {rule}: {message}')
                return False # 규칙 위반으로 False 반환

        elif no_of_waves == 3:
            wave1 = self.waves.get(conditions.get('waves')[0])
            wave2 = self.waves.get(conditions.get('waves')[1])
            wave3 = self.waves.get(conditions.get('waves')[2])
            if not function(wave1, wave2, wave3):
                if self.__verobse:
                    print(f'Rule Violation of {waverule.name} for condition {rule}: {message}')
                return False

        elif no_of_waves == 4:
            wave1 = self.waves.get(conditions.get('waves')[0])
            wave2 = self.waves.get(conditions.get('waves')[1])
            wave3 = self.waves.get(conditions.get('waves')[2])
            wave4 = self.waves.get(conditions.get('waves')[3])
            if not function(wave1, wave2, wave3, wave4):
                if self.__verobse:
                    print(f'Rule Violation of {waverule.name} for condition {rule}: {message}')
                return False
        else:
            # 현재 2, 3, 4개의 파동을 사용하는 규칙만 구현됨
            raise NotImplementedError('other than 2 or 3 waves as argument not implemented')

    return True # 모든 규칙 조건을 통과하면 True 반환
```

* **목적**: 주어진 `WaveRule` 객체에 정의된 모든 조건들이 현재 `WavePattern`에 대해 유효한지 검사합니다.
* **매개변수**:
    * `waverule: WaveRule`: 검사할 규칙을 담고 있는 `WaveRule` 객체. 이 객체는 내부에 `conditions`라는 딕셔너리를 가지고 있으며, 각 조건은 특정 파동들 간의 관계를 정의하는 함수와 메시지 등을 포함할 것으로 예상됩니다.
* **로직**:
    1.  `waverule.conditions.items()`를 순회하며 각 개별 규칙(`rule`)과 그 조건(`conditions`)을 가져옵니다.
    2.  `conditions` 딕셔너리에서 다음 정보들을 추출합니다:
        * `no_of_waves`: 해당 규칙을 검사하는 데 필요한 파동의 개수 (예: 2개의 파동 간의 관계, 3개의 파동 간의 관계 등). `conditions.get('waves')`는 파동 키 문자열(예: 'wave1', 'wave2')의 리스트일 것입니다.
        * `function`: 실제 규칙을 검증하는 함수. 이 함수는 파동 객체들을 인자로 받습니다.
        * `message`: 규칙이 위반되었을 때 출력할 메시지.
    3.  `no_of_waves` 값에 따라 분기합니다:
        * **2개 파동 규칙**: `self.waves` 딕셔너리에서 해당 규칙에 필요한 두 개의 `MonoWave` 객체를 가져옵니다. (예: `conditions.get('waves')[0]`은 'wave1'과 같은 문자열 키일 것입니다.) 그런 다음 `function(wave1, wave2)`를 호출하여 규칙을 검사합니다. 함수가 `False`를 반환하면 규칙 위반으로 간주합니다.
        * **3개 파동 규칙**: 유사하게 세 개의 `MonoWave` 객체를 가져와 `function(wave1, wave2, wave3)`를 호출합니다.
        * **4개 파동 규칙**: 유사하게 네 개의 `MonoWave` 객체를 가져와 `function(wave1, wave2, wave3, wave4)`를 호출합니다.
        * 규칙 검사 함수가 `False`를 반환하고 `self.__verobse` (오타: verbose)가 `True`이면, 위반된 규칙의 이름, 조건, 메시지를 출력합니다. 그 후 즉시 `False`를 반환하여 전체 `check_rule` 메서드를 종료합니다.
    4.  `no_of_waves`가 2, 3, 4가 아닌 다른 값이면 `NotImplementedError`를 발생시킵니다. (에러 메시지에는 2 또는 3이라고 되어 있지만, 코드는 4까지 처리합니다.)
    5.  `waverule` 내의 모든 규칙 조건을 성공적으로 통과하면 루프가 끝나고 `True`를 반환합니다.

### 프로퍼티 (Properties)

프로퍼티는 메서드처럼 정의되지만, 속성처럼 접근할 수 있는 특별한 종류의 속성입니다.

#### `low`

```python
@property
def low(self) -> float:
    return self.__waves[0].low
```

* 파동 패턴의 전체 최저가를 반환합니다. 이는 패턴을 구성하는 첫 번째 `MonoWave` 객체(`self.__waves[0]`)의 `low` 속성 값입니다. 이는 일반적으로 파동 패턴의 시작점의 가격을 나타냅니다.

#### `high`

```python
@property
def high(self) -> float:
    return self.__waves[-1].high
```

* 파동 패턴의 전체 최고가를 반환합니다. 이는 패턴을 구성하는 마지막 `MonoWave` 객체(`self.__waves[-1]`)의 `high` 속성 값입니다. 이는 일반적으로 파동 패턴의 종결점의 가격을 나타냅니다. (주: 만약 마지막 파동이 하락 파동이라면, 이 값은 그 하락 파동의 시작 고점일 수 있습니다. 패턴 전체의 실제 최고점은 아닐 수 있으므로, 사용 시 맥락을 고려해야 합니다. 엘리엇 파동에서 5파동 임펄스의 경우 5파 고점이 전체 고점이지만, 3파 또는 C파의 고점이 패턴의 시작 고점보다 낮을 수 있습니다.)

#### `idx_start`

```python
@property
def idx_start(self) -> int:
    return self.waves.get('wave1').idx_start
```

* 파동 패턴의 시작 인덱스를 반환합니다. 이는 `self.waves` 딕셔너리에서 'wave1' 키에 해당하는 `MonoWave` 객체의 `idx_start` 속성 값입니다.

#### `idx_end`

```python
@property
def idx_end(self) -> int:
    if 'wave5' in self.waves.keys():
        return self.waves.get('wave5').idx_end
    else:
        return self.waves.get('wave3').idx_end
```

* 파동 패턴의 종료 인덱스를 반환합니다.
    * 만약 'wave5'가 `self.waves` 딕셔너리의 키에 존재하면 (즉, 5파동 패턴인 경우), 'wave5'의 `idx_end`를 반환합니다.
    * 그렇지 않으면 (일반적으로 3파동 패턴을 가정), 'wave3'의 `idx_end`를 반환합니다.

#### `dates`

```python
@property
def dates(self):
    dates = list()
    for wave_no, wave in self.waves.items():
        dates.extend(wave.dates) # 각 MonoWave의 dates 리스트를 확장
    return dates
```

* 파동 패턴을 구성하는 모든 `MonoWave` 객체들의 날짜 정보를 통합한 리스트를 반환합니다.
* 각 `MonoWave` 객체는 `dates` 프로퍼티 (이전 코드에서 `[self.date_start, self.date_end]`를 반환)를 가지고 있으며, 이 메서드는 이들을 순서대로 합쳐 하나의 리스트로 만듭니다.
    * 예를 들어, wave1이 `[date1_start, date1_end]`이고 wave2가 `[date2_start, date2_end]`이면, 결과는 `[date1_start, date1_end, date2_start, date2_end]`가 됩니다.

#### `values`

```python
@property
def values(self):
    values = list()
    for wave_no, wave in self.waves.items():
        if isinstance(wave, MonoWaveUp): # MonoWaveUp 인스턴스인 경우
            values.extend([wave.low, wave.high]) # [저점, 고점] 순서로 추가
        elif isinstance(wave, MonoWaveDown): # MonoWaveDown 인스턴스인 경우
            values.extend([wave.high, wave.low]) # [고점, 저점] 순서로 추가
        else:
            raise NotImplementedError() # MonoWaveUp 또는 MonoWaveDown이 아닌 경우 에러 발생
    return values
```

* 파동 패턴을 구성하는 모든 `MonoWave` 객체들의 가격 지점(저점 및 고점)을 순서대로 포함하는 리스트를 반환합니다. 이는 주로 차트 플로팅에 사용될 수 있습니다.
* 각 `MonoWave`에 대해:
    * `MonoWaveUp` 타입이면 `[파동의 저점, 파동의 고점]` 순서로 리스트에 추가됩니다.
    * `MonoWaveDown` 타입이면 `[파동의 고점, 파동의 저점]` 순서로 리스트에 추가됩니다.
    * 만약 `MonoWave`가 `MonoWaveUp`도 `MonoWaveDown`도 아니면 `NotImplementedError`가 발생합니다.
* 결과적으로 이 리스트는 파동 패턴의 경로를 나타내는 연속적인 가격 지점들로 구성됩니다.

#### `labels`

```python
@property
def labels(self) -> list:
    """
    Labels 12345 for impulse and ABC for correction to be placed at the end of the waves in the plots.
    :return: list of labels
    """
    labels = list()
    # 첫 번째 파동의 길이를 참조 길이로 사용
    reference_length = next(iter(self.waves.items()))[1].length

    for wave_no, wave in self.waves.items():
        # 특정 레이블(B, 2, 3)의 파동에 대해서는 참조 길이에 대한 상대적 길이 비율을 함께 표시
        if wave.labels in ['B', '2', '3']: # MonoWave의 labels 프로퍼티 (wave.count를 문자열로 반환) 사용
            labels.extend([" ", f'{wave.labels} ({round(wave.length/reference_length, 3)})'])
        else:
            labels.extend([" ", f'{wave.labels}']) # 그 외 파동은 레이블만 표시
    return labels
```

* **목적**: 차트에 파동의 끝 지점에 표시할 레이블(예: 임펄스 파동의 경우 "1", "2", "3", "4", "5", 조정 파동의 경우 "A", "B", "C") 리스트를 생성합니다.
* **로직**:
    1.  `labels` 리스트를 초기화합니다.
    2.  `reference_length`: 패턴 내 첫 번째 `MonoWave` (`next(iter(self.waves.items()))[1]`)의 `length` (가격 변동폭)를 참조 길이로 설정합니다. `iter(self.waves.items())`는 딕셔너리의 (키, 값) 쌍에 대한 반복자를 반환하고, `next()`는 첫 번째 쌍을 가져옵니다. `[1]`은 값, 즉 첫 번째 `MonoWave` 객체를 의미합니다.
    3.  `self.waves` 딕셔너리를 순회하며 각 `MonoWave`(`wave`)에 대해 레이블을 생성합니다.
        * 각 파동에 대해 빈 문자열 `" "`을 먼저 추가하고, 그 다음 실제 레이블 문자열을 추가합니다. (이는 플로팅 시 레이블 위치 조정을 위함일 수 있습니다.)
        * `wave.labels` (실제로는 `MonoWave` 클래스의 `labels` 프로퍼티이며, `str(self.count)`를 반환)가 'B', '2', 또는 '3'인 경우:
            * 레이블과 함께 해당 파동의 길이(`wave.length`)를 `reference_length`로 나눈 비율을 소수점 셋째 자리까지 반올림하여 괄호 안에 표시합니다. (예: "B (0.618)")
        * 그 외의 경우:
            * 단순히 파동의 레이블만 추가합니다. (예: "1")
    4.  생성된 `labels` 리스트를 반환합니다.

### 특수 메서드 (Special Methods)

#### `__eq__`

```python
def __eq__(self, other):
    # 두 WavePattern 객체가 동일한지 비교
    # 모든 해당 MonoWave의 저점과 고점이 동일한지 확인
    if all([self.waves[key].low == other.waves[key].low and self.waves[key].high == other.waves[key].high for key, value in self.waves.items()]):
        return True
    else:
        return False
```

* 두 `WavePattern` 객체의 동등성을 비교합니다 (`pattern1 == pattern2`).
* `other`가 비교 대상 `WavePattern` 객체입니다.
* `self.waves.items()`를 순회하며, 각 키(`key`)에 해당하는 `MonoWave`에 대해 `self`의 파동과 `other`의 파동의 `low`와 `high` 값이 모두 같은지 확인합니다.
* `all()` 함수는 모든 비교가 참일 경우에만 `True`를 반환합니다. 즉, 두 `WavePattern`을 구성하는 모든 대응되는 `MonoWave`들의 저점과 고점이 정확히 일치해야 두 패턴이 동일하다고 판단합니다.

#### `__hash__`

```python
def __hash__(self):
    # WavePattern 객체의 해시 값 생성
    hash_str = f'{self.low}{self.high}' # 패턴 전체의 저점과 고점을 문자열로 결합
    return hash(hash_str) # 결합된 문자열의 해시 값 반환
```

* `WavePattern` 객체의 해시 값을 반환합니다. 해시 값은 객체를 딕셔너리의 키나 집합(set)의 원소로 사용할 때 필요합니다.
* 해시 값은 `self.low` (패턴의 첫 번째 파동의 저점)와 `self.high` (패턴의 마지막 파동의 고점)을 문자열로 합친 후, 이 문자열에 대한 표준 `hash()` 함수를 호출하여 생성됩니다.
* **주의**: `__eq__` 메서드는 모든 구성 파동의 low/high를 비교하는 반면, `__hash__`는 전체 패턴의 시작 저점과 (마지막 파동의) 끝 고점만을 사용합니다. 이는 해시 충돌의 가능성을 높일 수 있으며, "두 객체가 같으면(`__eq__` 결과가 True) 해시 값도 같아야 한다"는 원칙은 지켜지지만, 해시 값이 같다고 해서 두 객체가 반드시 같은 것은 아닐 수 있습니다 (해시 충돌). 그러나 실제로는 `self.low`와 `self.high`가 `WavePattern`을 어느 정도 고유하게 식별할 수 있다면 문제가 되지 않을 수 있습니다.