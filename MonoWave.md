```markdown
# 코드 설명: MonoWave, MonoWaveUp, MonoWaveDown 클래스

이 코드는 금융 시장 데이터, 특히 파동 패턴 분석에 사용될 가능성이 높은 `MonoWave`라는 기본 클래스와 이를 상속하는 `MonoWaveUp` 및 `MonoWaveDown` 클래스를 정의합니다.

## 목차

1.  [개요](#개요)
2.  [임포트](#임포트)
3.  [MonoWave 클래스](#monowave-클래스)
    * [초기화 (`__init__`)](#초기화-__init__)
    * [속성 (Attributes)](#속성-attributes)
    * [프로퍼티 (Properties)](#프로퍼티-properties)
    * [클래스 메서드 (`from_wavepattern`)](#클래스-메서드-from_wavepattern)
4.  [MonoWaveUp 클래스](#monowaveup-클래스)
    * [상속 및 목적](#상속-및-목적)
    * [초기화 (`__init__`)](#초기화-__init__-1)
    * [메서드 (`find_end`)](#메서드-find_end)
    * [프로퍼티 (Properties)](#프로퍼티-properties-1)
5.  [MonoWaveDown 클래스](#monowavedown-클래스)
    * [상속 및 목적](#상속-및-목적-1)
    * [초기화 (`__init__`)](#초기화-__init__-2)
    * [메서드 (`find_end`)](#메서드-find_end-1)
    * [프로퍼티 (Properties)](#프로퍼ティ-properties-2)

## 개요

이 코드는 단일 파동(monowave)을 나타내는 객체를 생성하고 관리하기 위한 것입니다. 상승 파동(`MonoWaveUp`)과 하강 파동(`MonoWaveDown`)을 구체적으로 모델링하며, 파동의 시작점, 끝점, 길이, 지속 시간 등의 주요 특징을 계산합니다. 엘리엇 파동 이론과 같은 기술적 분석 기법에 활용될 수 있습니다.

## 임포트

```python
from __future__ import annotations
import numpy as np
from models.functions import hi, lo, next_hi, next_lo
```

* `from __future__ import annotations`: 타입 힌트에서 현재 정의되지 않은 이름을 사용할 수 있도록 합니다. 예를 들어, 클래스 메서드 내에서 해당 클래스 자신을 타입 힌트로 사용할 때 유용합니다.
* `import numpy as np`: 수치 연산을 위한 라이브러리인 NumPy를 `np`라는 별칭으로 가져옵니다. 주로 배열(array) 데이터를 다루는 데 사용됩니다.
* `from models.functions import hi, lo, next_hi, next_lo`: `models.functions` 모듈에서 특정 함수들을 가져옵니다. 이 함수들은 각각 고점 찾기(`hi`), 저점 찾기(`lo`), 다음 고점 찾기(`next_hi`), 다음 저점 찾기(`next_lo`)와 관련된 기능을 수행할 것으로 예상됩니다.

## MonoWave 클래스

`MonoWave` 클래스는 단일 파동의 기본 구조와 공통 속성을 정의하는 부모 클래스입니다.

### 초기화 (`__init__`)

```python
def __init__(self,
             lows: np.array,
             highs: np.array,
             dates: np.array,
             idx_start: int,
             skip: int = 0):

    self.lows_arr = lows
    self.highs_arr = highs
    self.dates_arr = dates
    self.skip_n = skip
    self.idx_start = idx_start
    self.idx_end = int  # 타입 힌트, 실제 값은 나중에 할당

    self.count = int  # 파동 카운트 (예: 1, 2, A, B 등)
    self.degree = 1  # 파동 등급 (1이 가장 낮은 시간 프레임)

    self.date_start = str
    self.date_end = str

    self.low = float
    self.low_idx = int
    self.high = float
    self.high_idx = int
```

* **매개변수**:
    * `lows: np.array`: 저가 데이터 배열.
    * `highs: np.array`: 고가 데이터 배열.
    * `dates: np.array`: 날짜 데이터 배열.
    * `idx_start: int`: 파동 시작점의 인덱스.
    * `skip: int = 0`: (MonoWaveUp/MonoWaveDown에서 사용) 파동 내에서 허용되는 작은 반대 추세의 개수. 기본값은 0입니다.
* **인스턴스 변수 초기화**:
    * `lows_arr`, `highs_arr`, `dates_arr`: 입력받은 배열들을 저장합니다.
    * `skip_n`: `skip` 매개변수 값을 저장합니다.
    * `idx_start`: 파동의 시작 인덱스를 저장합니다.
    * `idx_end`, `count`, `date_start`, `date_end`, `low`, `low_idx`, `high`, `high_idx`: 이들은 타입 힌트만 제공되며, 실제 값은 서브클래스나 다른 메서드에서 설정됩니다.
    * `degree`: 파동의 등급을 나타냅니다. 기본값은 1이며, 더 큰 파동 패턴(예: 12345 파동)이 발견되면 증가할 수 있습니다.

### 속성 (Attributes)

위 `__init__` 메서드에서 설명된 인스턴스 변수들이 이 클래스의 주요 속성입니다.

### 프로퍼티 (Properties)

프로퍼티는 메서드처럼 정의되지만, 속성처럼 접근할 수 있는 특별한 종류의 속성입니다.

```python
@property
def labels(self) -> str:
    return str(self.count)
```

* `labels`: 파동의 `count` (예: 1, 2, A, B 등)를 문자열로 반환합니다.

```python
@property
def length(self) -> float:
    return abs(self.high - self.low)
```

* `length`: 파동의 고점(`self.high`)과 저점(`self.low`) 간의 차이(절대값)를 반환하여 파동의 가격 변동폭을 나타냅니다.

```python
@property
def duration(self) -> int:
    return self.idx_end - self.idx_start
```

* `duration`: 파동의 끝 인덱스(`self.idx_end`)와 시작 인덱스(`self.idx_start`)의 차이를 반환하여 파동의 지속 기간(데이터 포인트 수 기준)을 나타냅니다.

### 클래스 메서드 (`from_wavepattern`)

```python
@classmethod
def from_wavepattern(cls, wave_pattern):
    lows = highs = dates = np.zeros(10)  # 클래스 초기화를 위한 더미 배열

    if len(wave_pattern.waves.keys()) == 5: # 5개 파동으로 구성된 패턴 (상승 추세)
        low = wave_pattern.waves.get('wave1').low
        low_idx = wave_pattern.waves.get('wave1').low_idx
        high = wave_pattern.waves.get('wave5').high
        high_idx = wave_pattern.waves.get('wave5').high_idx
        date_start = wave_pattern.waves.get('wave1').date_start
        date_end = wave_pattern.waves.get('wave5').date_end

        monowave_up = cls(lows, highs, dates, 0) # 현재 클래스(MonoWave 또는 상속받은 클래스)의 인스턴스 생성

        # 주요 속성 설정
        monowave_up.low, monowave_up.low_idx, monowave_up.high, monowave_up.high_idx = low, low_idx, high, high_idx
        monowave_up.date_start, monowave_up.date_end = date_start, date_end
        monowave_up.degree = wave_pattern.waves.get('wave1').degree + 1 # 등급을 1 증가
        return monowave_up

    elif len(wave_pattern.waves.keys()) == 3: # 3개 파동으로 구성된 패턴 (하락 추세 또는 조정)
        low = wave_pattern.waves.get('wave3').low
        low_idx = wave_pattern.waves.get('wave3').low_idx
        high = wave_pattern.waves.get('wave1').high
        high_idx = wave_pattern.waves.get('wave1').high_idx
        date_start = wave_pattern.waves.get('wave1').date_start
        date_end = wave_pattern.waves.get('wave3').date_end

        monowave_down = cls(lows, highs, dates, 0)

        monowave_down.low, monowave_down.low_idx, monowave_down.high, monowave_down.high_idx = low, low_idx, high, high_idx
        monowave_down.date_start, monowave_down.date_end = date_start, date_end
        monowave_down.degree = wave_pattern.waves.get('wave1').degree + 1
        return monowave_down

    else:
        raise ValueError('WavePattern other than 3 or 5 waves implemented, yet.')
```

* `@classmethod`: 이 데코레이터는 이 메서드가 클래스 자체에 바인딩됨을 나타냅니다. 첫 번째 인자로 클래스(`cls`)를 받습니다.
* **목적**: 주어진 `wave_pattern` 객체로부터 새로운 `MonoWave` (또는 이를 호출한 서브클래스) 인스턴스를 생성합니다.
* **로직**:
    1.  `lows`, `highs`, `dates`에 대한 더미 NumPy 배열을 생성합니다. 이는 `cls` (즉, `MonoWave` 또는 그 서브클래스)를 초기화하는 데 필요하지만, 실제 값은 `wave_pattern`에서 가져옵니다.
    2.  `wave_pattern` 객체 내의 `waves` 딕셔너리 키의 개수를 확인하여 파동 패턴의 유형을 결정합니다.
        * **5개 파동 패턴**: 일반적으로 상승 임펄스 파동(1-2-3-4-5)을 나타냅니다. 이 경우:
            * 1번 파동의 저점(`low`, `low_idx`, `date_start`)을 전체 모노웨이브의 시작점으로 설정합니다.
            * 5번 파동의 고점(`high`, `high_idx`, `date_end`)을 전체 모노웨이브의 끝점으로 설정합니다.
            * 새로운 모노웨이브 객체를 생성하고 계산된 값들을 할당합니다.
            * 새로운 모노웨이브의 `degree`는 구성 요소 파동(여기서는 1번 파동)의 `degree`보다 1 높게 설정됩니다. 이는 더 큰 규모의 파동임을 의미합니다.
        * **3개 파동 패턴**: 일반적으로 하락 조정 파동(A-B-C) 또는 다른 유형의 3파동 구조를 나타냅니다. 이 경우:
            * 1번 파동의 고점(`high`, `high_idx`, `date_start`)을 전체 모노웨이브의 시작점으로 설정합니다.
            * 3번 파동의 저점(`low`, `low_idx`, `date_end`)을 전체 모노웨이브의 끝점으로 설정합니다. (주: 코드에서는 `wave3`의 저점을 `low`로, `wave1`의 고점을 `high`로 설정하여 하락하는 모노웨이브를 가정하는 것으로 보입니다.)
            * 새로운 모노웨이브 객체를 생성하고 계산된 값들을 할당합니다.
            * `degree`도 유사하게 1 증가시킵니다.
    3.  만약 파동의 수가 3이나 5가 아니면 `ValueError`를 발생시켜 아직 구현되지 않은 패턴임을 알립니다.

## MonoWaveUp 클래스

`MonoWaveUp` 클래스는 `MonoWave`를 상속받아 상승하는 단일 파동을 구체적으로 나타냅니다.

### 상속 및 목적

```python
class MonoWaveUp(MonoWave):
    """
    Describes a upwards movement, which can have [skip_n] smaller downtrends
    """
```

* `MonoWave` 클래스로부터 모든 속성과 메서드를 상속받습니다.
* 상승 움직임을 설명하며, `skip_n` 개수만큼의 작은 하락 추세를 중간에 포함할 수 있습니다.

### 초기화 (`__init__`)

```python
def __init__(self, *args, **kwargs):
    super().__init__(*args, **kwargs)

    self.high, self.high_idx = self.find_end()
    self.low = self.lows_arr[self.idx_start]
    self.low_idx = self.idx_start
    self.idx_end = self.high_idx
    self.date_start = self.dates_arr[self.idx_start]
    self.date_end = self.dates_arr[self.high_idx]
```

* `super().__init__(*args, **kwargs)`: 부모 클래스인 `MonoWave`의 `__init__` 메서드를 호출하여 기본 속성들을 초기화합니다.
* **파동 특징 설정**:
    * `self.high`, `self.high_idx`: `find_end()` 메서드를 호출하여 상승 파동의 실제 고점과 해당 인덱스를 찾습니다.
    * `self.low`: 시작 인덱스(`self.idx_start`)에서의 저가(`self.lows_arr[self.idx_start]`)를 파동의 저점으로 설정합니다.
    * `self.low_idx`: 파동의 저점 인덱스를 `self.idx_start`로 설정합니다.
    * `self.idx_end`: 파동의 끝 인덱스를 `find_end()`에서 찾은 고점 인덱스(`self.high_idx`)로 설정합니다.
    * `self.date_start`, `self.date_end`: 시작 인덱스와 끝 인덱스에 해당하는 날짜를 설정합니다.

### 메서드 (`find_end`)

```python
def find_end(self):
    """
    Finds the end of this MonoWave

    :param idx_start: (주석에는 있지만 실제로는 self.idx_start 사용)
    :return: high, high_idx
    """
    high, high_idx = hi(self.lows_arr, self.highs_arr, self.idx_start)
    low_at_start = self.lows_arr[self.idx_start]

    if high is None:
        return None, None

    for _ in range(self.skip_n):
        act_high, act_high_idx = next_hi(self.lows_arr, self.highs_arr, high_idx, high)
        if act_high is None:
            return None, None # 더 이상 높은 고점을 찾을 수 없으면 종료

        if act_high > high: # 새로운 고점이 기존 고점보다 높으면
            high = act_high
            high_idx = act_high_idx
            # 시작점부터 현재 고점까지의 구간에서 시작 저점보다 낮은 저점이 있는지 확인
            if np.min(self.lows_arr[self.idx_start:act_high_idx]) < low_at_start:
                # 만약 시작 저점보다 낮은 저점이 발견되면, 이는 유효한 상승 파동이 아님 (새로운 저점이 형성된 것)
                return None, None
        # else: # 새로운 고점이 기존 고점보다 낮거나 같으면, 현재 high, high_idx 유지 (이전 고점이 유효)
            # 이 부분에 대한 처리가 명시적으로 없음. 루프는 skip_n 만큼 계속됨.

    return high, high_idx
```

* **목적**: `MonoWaveUp` 인스턴스의 실제 끝점(최고점)을 찾습니다.
* **로직**:
    1.  `hi(self.lows_arr, self.highs_arr, self.idx_start)`: `self.idx_start` 이후의 첫 번째 고점(`high`)과 그 인덱스(`high_idx`)를 찾습니다. (`hi` 함수는 이 기능을 수행한다고 가정).
    2.  `low_at_start`: 파동 시작점의 저가를 기록합니다.
    3.  만약 초기 고점을 찾지 못하면 (`high is None`), `None, None`을 반환합니다.
    4.  `self.skip_n` (허용된 작은 하락 추세 수) 만큼 반복합니다:
        * `next_hi(self.lows_arr, self.highs_arr, high_idx, high)`: 현재 `high_idx` 이후, 그리고 현재 `high` 값보다 높은 다음 고점(`act_high`, `act_high_idx`)을 찾습니다. (`next_hi` 함수는 이 기능을 수행한다고 가정).
        * 새로운 고점을 찾지 못하면(`act_high is None`), `None, None`을 반환합니다.
        * 만약 `act_high`가 현재 `high`보다 높으면:
            * `high`와 `high_idx`를 `act_high`와 `act_high_idx`로 업데이트합니다.
            * **중요한 조건**: `self.idx_start`부터 새로운 고점 인덱스 `act_high_idx`까지의 구간에서, `self.lows_arr`의 최소값이 `low_at_start` (시작점에서의 저가) 보다 낮은지 확인합니다.
                * 만약 더 낮은 저점이 발견되면, 이는 상승 추세가 깨지고 새로운 저점이 형성된 것으로 간주하여 `None, None`을 반환합니다. 이것은 상승 파동이 유효하게 지속되지 않았음을 의미합니다. (예: 상승하다가 시작점보다 더 아래로 내려간 경우)
    5.  루프가 완료된 후 최종적으로 찾은 `high`와 `high_idx`를 반환합니다.

### 프로퍼티 (Properties)

```python
@property
def dates(self) -> list:
    return [self.date_start, self.date_end]
```

* `dates`: 파동의 시작 날짜(`self.date_start`)와 종료 날짜(`self.date_end`)를 리스트로 반환합니다.

```python
@property
def points(self):
    return self.low, self.high
```

* `points`: 상승 파동의 저점(`self.low`)과 고점(`self.high`)을 튜플로 반환합니다.

## MonoWaveDown 클래스

`MonoWaveDown` 클래스는 `MonoWave`를 상속받아 하강하는 단일 파동을 구체적으로 나타냅니다.

### 상속 및 목적

```python
class MonoWaveDown(MonoWave):
    # (docstring이 없지만, MonoWaveUp과 대칭적으로 하강 움직임을 설명)
```

* `MonoWave` 클래스로부터 모든 속성과 메서드를 상속받습니다.
* 하강 움직임을 설명하며, `skip_n` 개수만큼의 작은 상승 추세를 중간에 포함할 수 있습니다.

### 초기화 (`__init__`)

```python
def __init__(self, *args, **kwargs):
    super().__init__(*args, **kwargs)

    self.low, self.low_idx = self.find_end()
    self.high = self.highs_arr[self.idx_start]
    self.high_idx = self.idx_start

    self.date_start = self.dates_arr[self.idx_start]
    if self.low is not None: # find_end에서 유효한 저점을 찾았을 경우
        self.date_end = self.dates_arr[self.low_idx]
        self.idx_end = self.low_idx
    else: # 유효한 저점을 찾지 못했을 경우
        self.date_end = None
        self.idx_end = None
```

* `super().__init__(*args, **kwargs)`: 부모 클래스인 `MonoWave`의 `__init__` 메서드를 호출합니다.
* **파동 특징 설정**:
    * `self.low`, `self.low_idx`: `find_end()` 메서드를 호출하여 하강 파동의 실제 저점과 해당 인덱스를 찾습니다.
    * `self.high`: 시작 인덱스(`self.idx_start`)에서의 고가(`self.highs_arr[self.idx_start]`)를 파동의 고점으로 설정합니다.
    * `self.high_idx`: 파동의 고점 인덱스를 `self.idx_start`로 설정합니다.
    * `self.date_start`: 시작 인덱스에 해당하는 날짜를 설정합니다.
    * `self.low`가 `None`이 아니면 (즉, `find_end()`가 유효한 저점을 찾았으면), 끝 날짜(`self.date_end`)와 끝 인덱스(`self.idx_end`)를 설정합니다. 그렇지 않으면 `None`으로 설정합니다.

### 메서드 (`find_end`)

```python
def find_end(self):
    """
    Finds the end of this MonoWave (downwards)

    :return: low, low_idx
    """

    low, low_idx = lo(self.lows_arr, self.highs_arr, self.idx_start)
    high_at_start = self.highs_arr[self.idx_start]
    if low is None:
        return None, None

    for _ in range(self.skip_n):
        act_low, act_low_idx = next_lo(self.lows_arr, self.highs_arr, low_idx, low)
        if act_low is None:
            return None, None # 더 이상 낮은 저점을 찾을 수 없으면 종료

        if act_low < low: # 새로운 저점이 기존 저점보다 낮으면
            low = act_low
            low_idx = act_low_idx
            # 시작점부터 현재 저점까지의 구간에서 시작 고점보다 높은 고점이 있는지 확인
            if np.max(self.highs_arr[self.idx_start:act_low_idx]) > high_at_start:
                # 만약 시작 고점보다 높은 고점이 발견되면, 이는 유효한 하강 파동이 아님 (새로운 고점이 형성된 것)
                return None, None
        # else: # 새로운 저점이 기존 저점보다 높거나 같으면, 현재 low, low_idx 유지

    # TODO what to do if no more minima can be found? (주석 처리된 코드)
    # 이 부분은 현재 로직에서 next_lo가 None을 반환하는 경우에 의해 처리됨.
    return low, low_idx
```

* **목적**: `MonoWaveDown` 인스턴스의 실제 끝점(최저점)을 찾습니다.
* **로직**:
    1.  `lo(self.lows_arr, self.highs_arr, self.idx_start)`: `self.idx_start` 이후의 첫 번째 저점(`low`)과 그 인덱스(`low_idx`)를 찾습니다. (`lo` 함수는 이 기능을 수행한다고 가정).
    2.  `high_at_start`: 파동 시작점의 고가를 기록합니다.
    3.  만약 초기 저점을 찾지 못하면 (`low is None`), `None, None`을 반환합니다.
    4.  `self.skip_n` 만큼 반복합니다:
        * `next_lo(self.lows_arr, self.highs_arr, low_idx, low)`: 현재 `low_idx` 이후, 그리고 현재 `low` 값보다 낮은 다음 저점(`act_low`, `act_low_idx`)을 찾습니다. (`next_lo` 함수는 이 기능을 수행한다고 가정).
        * 새로운 저점을 찾지 못하면(`act_low is None`), `None, None`을 반환합니다.
        * 만약 `act_low`가 현재 `low`보다 낮으면:
            * `low`와 `low_idx`를 `act_low`와 `act_low_idx`로 업데이트합니다.
            * **중요한 조건**: `self.idx_start`부터 새로운 저점 인덱스 `act_low_idx`까지의 구간에서, `self.highs_arr`의 최대값이 `high_at_start` (시작점에서의 고가) 보다 높은지 확인합니다.
                * 만약 더 높은 고점이 발견되면, 이는 하강 추세가 깨지고 새로운 고점이 형성된 것으로 간주하여 `None, None`을 반환합니다. 이것은 하강 파동이 유효하게 지속되지 않았음을 의미합니다. (예: 하락하다가 시작점보다 더 위로 올라간 경우)
    5.  루프가 완료된 후 최종적으로 찾은 `low`와 `low_idx`를 반환합니다.
    6.  `TODO` 주석은 더 이상 최소값을 찾을 수 없는 경우에 대한 추가적인 처리를 고려했음을 시사하지만, 현재 로직에서는 `next_lo`가 `None`을 반환하는 것으로 처리됩니다. 주석 처리된 코드는 특정 조건에서 파동을 무효화하는 추가 검사를 고려했을 수 있습니다.

### 프로퍼티 (Properties)

```python
@property
def dates(self) -> list:
    return [self.date_start, self.date_end]
```

* `dates`: 파동의 시작 날짜(`self.date_start`)와 종료 날짜(`self.date_end`)를 리스트로 반환합니다. `self.date_end`는 유효한 저점을 찾지 못한 경우 `None`일 수 있습니다.

```python
@property
def points(self):
    return self.high, self.low
```

* `points`: 하강 파동의 고점(`self.high`)과 저점(`self.low`)을 튜플로 반환합니다. `self.low`는 유효한 저점을 찾지 못한 경우 `None`일 수 있습니다.

```