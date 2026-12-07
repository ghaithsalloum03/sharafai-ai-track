# توثيق أوامر الأسبوع الأول — إطار T-C-R-E-I

> **المسار:** مسار الذكاء الصنعي (SharafAI) — الجلسة 1  
> **الملف:** `week-01/prompts.md`  
> **الملخص:** توثيق 6 أوامر مكتملة وفق إطار `T-C-R-E-I` (تمرينان من الـ Lab + تحدي Prompt Battle مع مقارنة بين Gemini وClaude + 3 أوامر من المجال العملي والدراسي)، متضمنة النسخ الضعيفة والمحسّنة، الأكواد الكاملة، النتائج، والتحليل الهندسي.

---

## الأمر 1 (من الـ Lab — تمرين 1): إعادة هيكلة كود الرواتب إلى OOP

### 1. النسخة الضعيفة وملخص ردّها

**الأمر الضعيف:**
```text
حول هذا الكود ل oop
```
*(مع الكود الأصلي):*
```python
emp_names = ["Ahmad", "Sarah", "Omar"]
emp_types = ["FullTime", "PartTime", "FullTime"]
emp_hours = [160, 80, 150]

def calc_salaries():
    for i in range(len(emp_names)):
        if emp_types[i] == "FullTime":
            print(emp_names[i], emp_hours[i] * 25 + 500)
        else:
            print(emp_names[i], emp_hours[i] * 20)

calc_salaries()
```

**الرد الناتج عن النسخة الضعيفة:**
```python
from abc import ABC, abstractmethod

# الكلاس الأساسي (Abstract Base Class)
class Employee(ABC):
    def __init__(self, name, hours):
        self.name = name
        self.hours = hours

    @abstractmethod
    def calculate_salary(self):
        pass


# كلاس الموظف بدوام كامل
class FullTimeEmployee(Employee):
    HOURLY_RATE = 25
    BONUS = 500

    def calculate_salary(self):
        return self.hours * self.HOURLY_RATE + self.BONUS


# كلاس الموظف بدوام جزئي
class PartTimeEmployee(Employee):
    HOURLY_RATE = 20

    def calculate_salary(self):
        return self.hours * self.HOURLY_RATE


# إنشاء الكائنات وتشغيل الكود
employees = [
    FullTimeEmployee("Ahmad", 160),
    PartTimeEmployee("Sarah", 80),
    FullTimeEmployee("Omar", 150),
]

for emp in employees:
    print(emp.name, emp.calculate_salary())
```

**ملخص وتقييم الرد الضعيف:**
- أعطى نفس المخرجات الأصلية (`Ahmad 4500`, `Sarah 1600`, `Omar 4250`) واستخدم `ABC`.
- افتقر إلى `Type Hints` وتوثيق Docstrings، ولم يغلف حلقة الطباعة في دالة Polymorphic، ولم يثبت مبدأ Open/Closed عبر إضافة نوع موظف جديد دون تعديل الكود القديم، ولم يقدم جدول مقارنة.

---

### 2. النسخة المحسنة (عبر جولتي تكرار) ونتائجها

#### الجولة الأولى (التحسين بالعربية):
```text
** الدور: تصرف كمهندس برمجيات خبير واختصاصي بجودة الأكواد بـ Python
** السياق: استخدم الوراثة، والـ Abstract Class، وPolymorphism لحساب الراتب
** القيود والإضافة: إضافة نوع موظف جديد دون تعديل الكود القديم
** الصيغة: الكود ثم الجدول
** معيار النجاح (Evaluation): صنف أساسي مجرد مع calculate_salary يعاد تعريفها في FullTimeEmployee وPartTimeEmployee، والنتائج نفسها
```

**ناتج الجولة الأولى:**
```python
from abc import ABC, abstractmethod
from typing import Sequence


class Employee(ABC):
    """الصنف الأساسي المجرد الذي يحدد العقد البرمجي لجميع أنواع الموظفين."""

    def __init__(self, name: str, hours: float) -> None:
        self.name = name
        self.hours = hours

    @abstractmethod
    def calculate_salary(self) -> float:
        """حساب الراتب؛ يجب إعادة تعريفها في كل صنف فرعي."""
        pass


class FullTimeEmployee(Employee):
    HOURLY_RATE: float = 25
    BONUS: float = 500

    def calculate_salary(self) -> float:
        return self.hours * self.HOURLY_RATE + self.BONUS


class PartTimeEmployee(Employee):
    HOURLY_RATE: float = 20

    def calculate_salary(self) -> float:
        return self.hours * self.HOURLY_RATE


# --- إضافة نوع موظف جديد دون تعديل أي كود سابق (Open/Closed Principle) ---
class FreelanceEmployee(Employee):
    HOURLY_RATE: float = 35

    def calculate_salary(self) -> float:
        return self.hours * self.HOURLY_RATE


def process_payroll(employees: Sequence[Employee]) -> None:
    """دالة تعتمد على تعدد الأشكال (Polymorphism) ولا تتأثر بإضافة أصناف جديدة."""
    for emp in employees:
        print(emp.name, emp.calculate_salary())


if __name__ == "__main__":
    employees: list[Employee] = [
        FullTimeEmployee("Ahmad", 160),
        PartTimeEmployee("Sarah", 80),
        FullTimeEmployee("Omar", 150),
        FreelanceEmployee("Khaled", 50),  # النوع الجديد
    ]
    process_payroll(employees)
```

| الصنف / المكون | الدور المعماري (OOP) | معادلة حساب الراتب | النتيجة (المخرجات) | التوافق مع مبدأ OCP |
| --- | --- | --- | --- | --- |
| **`Employee`** | صنف أساسي مجرد (`ABC`) يفرض تطبيق `calculate_salary` | غير مطبّقة (`@abstractmethod`) | لا يُنشأ منه كائن مباشر | مغلق للتعديل |
| **`FullTimeEmployee`** | يرث من `Employee` ويعيد تعريف `calculate_salary` | `hours * 25 + 500` | `Ahmad 4500` / `Omar 4250` | لم يتعدل |
| **`PartTimeEmployee`** | يرث من `Employee` ويعيد تعريف `calculate_salary` | `hours * 20` | `Sarah 1600` | لم يتعدل |
| **`FreelanceEmployee`** | إضافة جديدة ترث من `Employee` (توسيع) | `hours * 35` | `Khaled 1750` | مفتوح للتوسيع |
| **`process_payroll`** | تطبيق عملي لـ **Polymorphism** عبر النوع الأساسي `Employee` | تستدعي `emp.calculate_salary()` | تطبع جميع الرواتب تلقائياً | لم يتعدل نهائياً |

#### الجولة الثانية (النسخة النهائية بالإنجليزية — Final Prompt):
```text
**Role:** Act as a Senior Software Engineer and Python Code Quality Specialist.

**Task & Context:** Refactor the procedural Python code below into clean Object-Oriented Programming (OOP) using Inheritance, Abstract Base Classes (ABC), and Polymorphism to calculate employee salaries.

**Constraints & Extensibility:**
- Follow the Open/Closed Principle (OCP): demonstrate adding a new employee type without modifying any existing code.
- Adhere to PEP 8 standards and include Python type hints.

**Output Format:**
1. The refactored Python code.
2. A concise Markdown table summarizing each class, its OOP role, salary formula, and output.

**Evaluation Criteria:**
- Must include an abstract base class with an abstract `calculate_salary` method.
- `calculate_salary` must be overridden in `FullTimeEmployee` and `PartTimeEmployee`.
- The calculated salary outputs for the original employees must remain identical.
```

**ناتج الجولة الثانية (النهائي):**
```python
from abc import ABC, abstractmethod
from typing import Sequence


class Employee(ABC):
    """Abstract base class defining the contract for all employee types."""

    def __init__(self, name: str, hours: int | float) -> None:
        self.name = name
        self.hours = hours

    @abstractmethod
    def calculate_salary(self) -> int | float:
        """Calculate and return the employee's salary."""


class FullTimeEmployee(Employee):
    """Full-time employee paid an hourly rate plus a fixed bonus."""

    HOURLY_RATE: int = 25
    BONUS: int = 500

    def calculate_salary(self) -> int | float:
        return self.hours * self.HOURLY_RATE + self.BONUS


class PartTimeEmployee(Employee):
    """Part-time employee paid strictly by the hour."""

    HOURLY_RATE: int = 20

    def calculate_salary(self) -> int | float:
        return self.hours * self.HOURLY_RATE


# --- Open/Closed Principle (OCP) Demonstration ---
# New employee type added without modifying any existing class or function.
class FreelanceEmployee(Employee):
    """Freelance contractor paid at a higher hourly rate."""

    HOURLY_RATE: int = 35

    def calculate_salary(self) -> int | float:
        return self.hours * self.HOURLY_RATE


def calc_salaries(employees: Sequence[Employee]) -> None:
    """Print salaries polymorphically for any sequence of Employee objects."""
    for emp in employees:
        print(emp.name, emp.calculate_salary())


if __name__ == "__main__":
    staff: list[Employee] = [
        FullTimeEmployee("Ahmad", 160),
        PartTimeEmployee("Sarah", 80),
        FullTimeEmployee("Omar", 150),
        FreelanceEmployee("Khaled", 50),
    ]
    calc_salaries(staff)
```

| Class | OOP Role | Salary Formula | Output |
| --- | --- | --- | --- |
| **`Employee`** | Abstract Base Class (`ABC`); enforces the `calculate_salary` interface | Abstract (`@abstractmethod`) | Cannot be instantiated directly |
| **`FullTimeEmployee`** | Concrete subclass; inherits from `Employee` and overrides `calculate_salary` | `hours * 25 + 500` | `Ahmad 4500` / `Omar 4250` |
| **`PartTimeEmployee`** | Concrete subclass; inherits from `Employee` and overrides `calculate_salary` | `hours * 20` | `Sarah 1600` |
| **`FreelanceEmployee`** | OCP extension; new subclass added without modifying existing code | `hours * 35` | `Khaled 1750` |

---

### 3. ما لاحظته وما عدّلته (Evaluate & Iterate)
- **تقييم النسخة الضعيفة:** أنتجت كوداً يعمل لكنه يفتقر للتوسيع ومعايير الجودة والتوثيق.
- **التكرار الأول (العربي):** أضفت الدور، ومفاهيم OOP، وقيد Open/Closed، وصيغة الجدول ومعيار النجاح؛ فأضاف النموذج الصنف `FreelanceEmployee` ودالة `process_payroll` وجدول التوافق مع OCP.
- **التكرار الثاني (الإنجليزي النهائي):** أضفت قيود **PEP 8** و**Type Hints** صراحةً، فنتج كود إنتاجي متكامل التوثيق بأنواع حديثة (`int | float`) ومع الحفاظ على اسم الدالة الأصلي `calc_salaries`.

### 4. لماذا صار الأمر أفضل؟
لأنه حوّل المهمة من "تحويل شكلي لكلاسات" إلى تصميم معماري مضبوط بمبادئ **SOLID** ومعايير **PEP 8**، مع إثبات عملي لقابلية التوسع دون تعديل الكود القديم وجدول تحقق فوري للمخرجات.

---

## الأمر 2 (من الـ Lab — تمرين 4): تحسين خوارزمية `two_sum`

### 1. النسخة الضعيفة وملخص ردّها

**الأمر الضعيف:**
```text
حسن ليي هذا الكود:
```
```python
def two_sum(nums, target):
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] + nums[j] == target:
                return [i, j]
    return None

print(two_sum([2, 7, 11, 15], 9))
```

**الرد الناتج عن النسخة الضعيفة:**
```python
def two_sum(nums, target):
    seen = {}  # لتخزين الرقم وموقعه {number: index}

    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i

    return None

print(two_sum([2, 7, 11, 15], 9))  # الناتج: [0, 1]
```

**ملخص وتقييم الرد الضعيف:**
- حسّن التعقيد الزمني من $O(n^2)$ إلى $O(n)$ باستخدام `dict` و`enumerate` وذكر 3 نقاط عامة عن التحسين.
- افتقر إلى `Type Hints`، ولم يقدم جدولاً منظماً للمقارنة قبل/بعد، ولم يكتب اختبارات `assert` للحالات الخاصة (قائمة فارغة، عدم وجود حل، تكرار نفس الرقم، أرقام سالبة).

---

### 2. النسخة المحسنة ونتائجها

**الأمر المحسّن:**
```text
*** الدور: تصرف كمهندس برمجيات خبير، وحالل مشاكل خوارزمية وبرمجية متمكن
*** القيد: التعقيد الزمني للكود الناتج هو O(n)
*** المرجع: dict (Hash Map)
*** التكرار والحالات الخاصة: قائمة فارغة، لا يوجد حل، تكرار نفس الرقم
*** الصيغة الناتجة: الكود + جدول التعقيد قبل/بعد + اختبارات assert
*** التقييم: معيار النجاح هو حل بمرور واحد باستخدام dict، مع اختبارات تغطي الحالات الخاصة
```

**الرد الناتج عن النسخة المحسّنة:**

```python
from typing import List, Optional


def two_sum(nums: List[int], target: int) -> Optional[List[int]]:
    """
    يبحث عن فهرسي عنصرين مجموعهما يساوي target بمرور واحد على القائمة.
    """
    seen: dict[int, int] = {}

    for index, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], index]
        # التخزين بعد الفحص يضمن عدم استخدام نفس الفهرس مرتين
        seen[num] = index

    return None
```

**جدول التعقيد (Complexity Analysis):**

| المعيار | قبل التحسين (Nested Loops) | بعد التحسين (One-pass `dict`) | التفسير الهندسي |
| --- | --- | --- | --- |
| **التعقيد الزمني (Time)** | $O(n^2)$ | **$O(n)$** | مرور واحد على القائمة؛ البحث والإدراج في `dict` يستغرقان $O(1)$ في المتوسط. |
| **التعقيد المكاني (Space)** | $O(1)$ | **$O(n)$** | تخزين ما يصل إلى $n$ عنصر في القاموس `seen` في أسوأ الحالات. |

**اختبارات التحقق (`assert`):**
```python
# 1. الحالة القياسية
assert two_sum([2, 7, 11, 15], 9) == [0, 1]

# 2. قائمة فارغة
assert two_sum([], 9) is None

# 3. قائمة بعنصر واحد (لا يمكن تكوين زوج)
assert two_sum([5], 10) is None

# 4. لا يوجد حل
assert two_sum([1, 2, 3, 4], 10) is None

# 5. تكرار نفس الرقم (فهرسان مختلفان يشكلان الحل)
assert two_sum([3, 3], 6) == [0, 1]

# 6. وجود نصف الهدف مرة واحدة (التأكد من عدم إعادة استخدام نفس الفهرس)
assert two_sum([3, 2, 4], 6) == [1, 2]

# 7. أرقام سالبة وصفر
assert two_sum([-3, 4, 3, 90], 0) == [0, 2]

print("نجحت جميع الاختبارات!")
```

---

### 3. ما لاحظته وما عدّلته (Evaluate & Iterate)
- **الملاحظة:** الرد الأول أعطى الخوارزمية الصحيحة لكنه لم يثبت صحتها آلياً على الحالات الحدية ولم يوثق الأنواع.
- **التعديل:** أضفت القيد الزمني `O(n)` صراحةً، وبنية البيانات المرجعية (`dict`)، والحالات الخاصة المطلوب تغطيتها، وطلبت جدول التعقيد واختبارات `assert` كشرط نجاح.

### 4. لماذا صار الأمر أفضل؟
لأنه نقل المخرج من مجرد تحسين نظري إلى **كود موثق ومختبر آلياً** يثبت معالجة الحالات الحدية (مثل التمييز بين `[3, 3]` و`[3, 2, 4]` مع الهدف `6`) ويوضح المقايضة بين الزمن والذاكرة بجدول مقارن واضح.

---

## الأمر 3 (تحدي Prompt Battle + مقارنة بين نموذجين): عدّ النطاقات في مليون URL

### 1. النسخة الضعيفة وملخص ردّها

**الأمر الضعيف:**
```text
اكتب كود بايثون يقرأ ملف فيه روابط URL ويحسب تكرار كل نطاق ويرتبها من الأكثر للأقل.
```

**الرد الناتج عن النسخة الضعيفة:**
```python
with open("urls.txt", "r") as f:
    lines = f.readlines()

counts = {}
for line in lines:
    line = line.strip()
    if line:
        domain = line.split("://")[-1].split("/")[0]
        counts[domain] = counts.get(domain, 0) + 1

for domain, count in sorted(counts.items(), key=lambda x: x[1], reverse=True):
    print(f"{domain}: {count}")
```

**ملخص وتقييم الرد الضعيف:**
- يحمّل الملف كاملاً في الذاكرة عبر `readlines()` (غير مناسب لملف مليوني).
- يفشل في توحيد `www.` و`m.` والأحرف الكبيرة والمنافذ (`:8080`)، ويعدّ الأسطر المعلّقة (`#`) والروابط المشوهة كنطاقات، ولا يستثمر التكرار العالي بـ `lru_cache`.

---

### 2. النسخة المحسنة (بإطار T-C-R-E-I)

```text
*** الدور والمهمة: أنت مهندس برمجيات خبير، مختص بلغة بايثون، لديك كفاءة عالية بالخوارزميات وحل المشاكل.
اكتب كود بايثون احترافي وقابل للتشغيل من سطر الأوامر لملف نصي ضخم يحتوي على مليون url (وفيه روابط مكررة كثيراً).

*** السياق: مطلوب من البرنامج الذي ستكتبه:
1- قراءة الملف واستخراج اسم النطاق (domain) فقط من كل رابط.
2- حساب كم مرة تكرر كل نطاق.
3- ترتيب النتيجة من الأكثر تكراراً إلى الأقل تكراراً.

*** القيود:
1- صحة الكود: الكود سيعمل على حجم بيانات مليون سطر، يجب أن يعمل ضمن عينة الـ 40 رابطاً المرفقة (battle_urls_sample.txt) ويعطي الناتج الصحيح.
2- كفاءة عالية جداً في الزمن والذاكرة: قراءة الملف سطراً سطراً (Streaming) دون تحميله بالذاكرة وبمرور واحد O(n)، استخدام urlsplit من urllib.parse، وcollections.Counter مع generator، وlru_cache لاستغلال التكرار العالي.
3- توحيد الروابط والمتانة: تجاهل الفرق بين http وhttps، إزالة البادئتين www. وm. (مع الإبقاء على النطاقات الفرعية الأخرى مثل docs.)، توحيد الأحرف الكبيرة/الصغيرة، التحقق من صحة النطاق والمنفذ (port)، وتجاهل التعليقات (#) والروابط المشوهة أو الفارغة دون توقف البرنامج (crash).

*** المراجع:
- عينة البيانات (40 رابطاً من battle_urls_sample.txt).
- مثال توضيحي:
  [https://www.google.com/search?q=ai](https://www.google.com/search?q=ai)
  [http://m.google.com/maps](http://m.google.com/maps)
  [https://github.com/user](https://github.com/user)
  النتيجة:
  google.com: 2
  github.com: 1

*** الصيغة المطلوبة (Format):
- الكود كاملاً وقابلاً للتشغيل مباشرةً.
- شرح مختصر للتعقيد الزمني والمكاني في 3 نقاط.
```

---

### 3. نتائج ومقارنة النموذجين (Gemini مقابل Claude)

#### أولاً: رد النموذج الأول (Gemini)

```python
from collections import Counter
from functools import lru_cache
from pathlib import Path
import re
import sys
from typing import Iterable, List, Optional, Tuple, Union
from urllib.parse import urlsplit

VALID_SCHEMES = frozenset({"http", "https"})
VALID_HOST_RE = re.compile(
    r"^[a-z0-9](?:[a-z0-9-]*[a-z0-9])?(?:\.[a-z0-9](?:[a-z0-9-]*[a-z0-9])?)+$"
)


@lru_cache(maxsize=65536)
def extract_domain(raw_url: str, strip_mobile: bool = True) -> Optional[str]:
    """استخراج اسم النطاق وتوحيده من رابط واحد، أو إرجاع None للروابط الفارغة أو المشوهة."""
    url = raw_url.strip()
    if not url or url.startswith("#") or "://" not in url:
        return None

    try:
        parsed = urlsplit(url)
        if parsed.scheme not in VALID_SCHEMES:
            return None
        _ = parsed.port
        host = parsed.hostname
    except ValueError:
        return None

    if not host:
        return None

    host = host.rstrip(".")

    if host.startswith("www.") and host.count(".") >= 2:
        host = host[4:]
    if strip_mobile and host.startswith("m.") and host.count(".") >= 2:
        host = host[2:]

    if not VALID_HOST_RE.match(host):
        return None

    return host


def count_domains(
    lines: Iterable[str], strip_mobile: bool = True
) -> List[Tuple[str, int]]:
    """عدّ النطاقات بمرور واحد O(n) وترتيبها تنازلياً باستخدام Counter."""
    _extract = extract_domain
    counts = Counter(
        domain
        for line in lines
        if (domain := _extract(line, strip_mobile)) is not None
    )
    return counts.most_common()


def count_domains_from_file(
    file_path: Union[str, Path], strip_mobile: bool = True
) -> List[Tuple[str, int]]:
    """قراءة الملف سطراً سطراً (Streaming) بمخزن مؤقت 1MB دون تحميله كاملاً في الذاكرة."""
    with open(
        file_path,
        mode="r",
        encoding="utf-8",
        errors="ignore",
        buffering=1024 * 1024,
    ) as f:
        return count_domains(f, strip_mobile=strip_mobile)


if __name__ == "__main__":
    if len(sys.argv) > 1:
        results = count_domains_from_file(sys.argv[1])
    else:
        sample_data = """
# Prompt Battle sample: the real input has ~1,000,000 lines like these
[http://medium.com/](http://medium.com/)
[https://m.stackoverflow.com/watch?v=abc](https://m.stackoverflow.com/watch?v=abc)
[https://wikipedia.org/](https://wikipedia.org/)
[http://www.stackoverflow.com/search?q=ai](http://www.stackoverflow.com/search?q=ai)
[http://huggingface.co/](http://huggingface.co/)
[https://wikipedia.org/wiki/Transformer](https://wikipedia.org/wiki/Transformer)
[http://m.github.com/](http://m.github.com/)
[https://huggingface.co/docs/latest/](https://huggingface.co/docs/latest/)
[https://youtube.com/wiki/Transformer](https://youtube.com/wiki/Transformer)
[https://m.arxiv.org/search?q=ai](https://m.arxiv.org/search?q=ai)
[https://m.wikipedia.org/watch?v=abc](https://m.wikipedia.org/watch?v=abc)
[https://m.stackoverflow.com/wiki/Transformer](https://m.stackoverflow.com/wiki/Transformer)
[https://m.github.com/models/bert](https://m.github.com/models/bert)
[http://www.sharafai.example/models/bert](http://www.sharafai.example/models/bert)
[http://www.wikipedia.org/docs/latest/](http://www.wikipedia.org/docs/latest/)
[https://huggingface.co/search?q=ai](https://huggingface.co/search?q=ai)
[http://www.wikipedia.org/watch?v=abc](http://www.wikipedia.org/watch?v=abc)
[https://www.kaggle.com/search?q=ai](https://www.kaggle.com/search?q=ai)
[https://www.sharafai.example/watch?v=abc](https://www.sharafai.example/watch?v=abc)
[http://www.docs.python.org/](http://www.docs.python.org/)
[http://m.stackoverflow.com/watch?v=abc](http://m.stackoverflow.com/watch?v=abc)
[http://m.medium.com/wiki/Transformer](http://m.medium.com/wiki/Transformer)
[https://kaggle.com/docs/latest/](https://kaggle.com/docs/latest/)
[https://m.kaggle.com/](https://m.kaggle.com/)
[http://m.arxiv.org/docs/latest/](http://m.arxiv.org/docs/latest/)
[http://m.youtube.com/](http://m.youtube.com/)
[https://www.kaggle.com/wiki/Transformer](https://www.kaggle.com/wiki/Transformer)
[https://www.stackoverflow.com/blog/post-12](https://www.stackoverflow.com/blog/post-12)
[https://arxiv.org/datasets](https://arxiv.org/datasets)
[https://www.youtube.com/learn/ml](https://www.youtube.com/learn/ml)
[http://www.kaggle.com/learn/ml](http://www.kaggle.com/learn/ml)
[http://m.youtube.com/datasets](http://m.youtube.com/datasets)
[http://m.medium.com/blog/post-12](http://m.medium.com/blog/post-12)
[https://docs.python.org/learn/ml](https://docs.python.org/learn/ml)
[https://m.huggingface.co/](https://m.huggingface.co/)
[https://m.kaggle.com/docs/latest/](https://m.kaggle.com/docs/latest/)
[https://arxiv.org/datasets](https://arxiv.org/datasets)
[http://www.sharafai.example/learn/ml](http://www.sharafai.example/learn/ml)
[https://m.sharafai.example/models/bert](https://m.sharafai.example/models/bert)
[http://www.sharafai.example/datasets](http://www.sharafai.example/datasets)
"""
        results = count_domains(sample_data.splitlines())

    for domain, count in results:
        print(f"{domain}: {count}")
```

**مخرجات Gemini على العينة (40 رابطاً):**
```text
kaggle.com: 6
stackoverflow.com: 5
wikipedia.org: 5
sharafai.example: 5
huggingface.co: 4
youtube.com: 4
arxiv.org: 4
medium.com: 3
github.com: 2
docs.python.org: 2
```

---

#### ثانياً: رد النموذج الثاني (Claude)

```python
#!/usr/bin/env python3
"""Count domain frequencies in a huge URL file (streaming, single pass, O(n))."""
import argparse
import re
import sys
from collections import Counter
from functools import lru_cache
from urllib.parse import urlsplit

ALLOWED_SCHEMES = frozenset(("http", "https"))
STRIP_PREFIXES = ("www.", "m.")

# Each label: 1-63 chars, alnum or hyphen, no leading/trailing hyphen.
_LABEL = r"[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?"
DOMAIN_RE = re.compile(rf"^{_LABEL}(?:\.{_LABEL})+$")


def _strip_prefixes(host: str) -> str:
    """Remove leading 'www.' / 'm.' (repeatedly), but never reduce the host
    to a single label (so 'm.com' stays 'm.com')."""
    changed = True
    while changed:
        changed = False
        for p in STRIP_PREFIXES:
            if host.startswith(p) and "." in host[len(p):]:
                host = host[len(p):]
                changed = True
    return host


@lru_cache(maxsize=1 << 18)
def extract_domain(url: str):
    """Return the normalized domain of `url`, or None if the URL is invalid.
    Cached: duplicated URLs cost one dict lookup instead of a full parse."""
    try:
        parts = urlsplit(url)
        if parts.scheme.lower() not in ALLOWED_SCHEMES:
            return None
        host = parts.hostname          # lowercased; no userinfo, no port
        if not host:
            return None
        parts.port                     # raises ValueError on a bad port
    except ValueError:
        return None

    host = host.rstrip(".")
    if not host.isascii():             # internationalized domain -> punycode
        try:
            host = host.encode("idna").decode("ascii")
        except UnicodeError:
            return None
    host = _strip_prefixes(host)
    if len(host) > 253 or not DOMAIN_RE.match(host):
        return None
    return host


def iter_domains(path: str):
    """Generator: stream the file line by line, yield valid domains."""
    with open(path, "r", encoding="utf-8", errors="replace") as fh:
        for line in fh:
            line = line.strip()
            if not line or line.startswith("#"):
                continue
            domain = extract_domain(line)
            if domain is not None:
                yield domain


def main(argv=None) -> int:
    ap = argparse.ArgumentParser(description="Count domains in a URL list file.")
    ap.add_argument("file", help="path to the text file (one URL per line)")
    ap.add_argument("-n", "--top", type=int, default=0,
                    help="show only the top N domains (default: all)")
    args = ap.parse_args(argv)

    try:
        counts = Counter(iter_domains(args.file))
    except OSError as e:
        print(f"Error: cannot read '{args.file}': {e}", file=sys.stderr)
        return 1

    # Most frequent first; ties broken alphabetically for deterministic output.
    ranked = sorted(counts.items(), key=lambda kv: (-kv[1], kv[0]))
    if args.top > 0:
        ranked = ranked[: args.top]
    try:
        for domain, n in ranked:
            print(f"{domain}: {n}")
    except BrokenPipeError:
        pass
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

**مخرجات Claude على العينة (40 رابطاً):**
```text
kaggle.com: 6
sharafai.example: 5
stackoverflow.com: 5
wikipedia.org: 5
arxiv.org: 4
huggingface.co: 4
youtube.com: 4
medium.com: 3
docs.python.org: 2
github.com: 2
```

---

#### جدول المقارنة الهندسية بين النموذجين

| معيار المقارنة | Gemini | Claude | الخلاصة الهندسية |
| --- | --- | --- | --- |
| **صحة العدّ (40 رابطاً)** | 100% صحيحة (المجموع 40) | 100% صحيحة (المجموع 40) | تعادل تام |
| **حتمية الترتيب عند التعادل** | ترتيب `most_common()` حسب أول ظهور | كسر التعادل أبجدياً `(-count, domain)` | **أفضلية لـ Claude** (مخرجات حتمية Deterministic) |
| **أداء القراءة وواجهة CLI** | مخزن قراءة `buffering=1MB` + تشغيل عينة مدمجة | `argparse` مع `-n/--top` ومعالجة `OSError` و`BrokenPipeError` | **تكامل:** Gemini أسرع في I/O وClaude أمتن كأداة CLI |
| **إزالة `www.` و`m.`** | شرطان متتابعان + خيار `strip_mobile` | حلقة `while` تزيل البادئتين بأي ترتيب وتكرار مع حماية `m.com` | **أفضلية لـ Claude** مع الحالات المركبة مثل `m.www.site.com` |
| **كفاءة `lru_cache`** | `maxsize=65536` و`strip()` داخل الكاش | `maxsize=262144` و`strip()` وتجاهل `#` قبل الكاش | **أفضلية لـ Claude** (رفع Cache Hit Rate) |
| **معايير DNS والحالات الشاذة** | Regex قياسي + فحص `port` | دعم النطاقات الدولية (**IDNA/Punycode**) + حدود طول 63/253 | **أفضلية لـ Claude** في التوافق مع معايير RFC |
| **الالتزام بـ "3 نقاط شرح"** | 4 نقاط | قسمان مطولان | كلاهما تجاوز قيد عدد النقاط |

---

### 4. ما لاحظته وما عدّلته (Evaluate & Iterate) ولماذا صار أفضل؟
- **الملاحظة والتكرار:** فرض الأدوات الصريحة (`urlsplit`, `Counter`, `lru_cache`, Streaming) ضمن تعقيداً زمنياً $O(n)$ ومكانياً $O(U)$ في كلا النموذجين، بينما كشفت المقارنة تفاصيل إنتاجية لم تكن مذكورة صراحةً (كسر التعادل الأبجدي، دعم `IDNA`، والتنظيف قبل الكاش).
- **لماذا صار الأمر أفضل؟** لأنه حوّل مشكلة ملف مليوني من كود بدائي يستهلك الذاكرة ويخطئ في الروابط إلى برنامج احترافي قابل للاستخدام الفوري من الطرفية، وأظهرت المقارنة كيف يمكن دمج `buffering=1MB` من Gemini مع `argparse` و`IDNA` وكسر التعادل من Claude.

---

## الأمر 4 (من مجالي العملي — التدريب والتطوع): تحويل الأفكار الفلسفية إلى منهج تدريبي

### 1. النسخة الضعيفة وملخص ردّها

**الأمر الضعيف:**
```text
حوّل الأفكار الفلسفية النظرية عن التفكير النقدي والمسؤولية المجتمعية إلى دورة تدريبية من 5 جلسات.
```

**الرد الناتج عن النسخة الضعيفة:**
```text
الجلسة 1: مقدمة في التفكير النقدي وأهميته في الحياة اليومية.
الجلسة 2: المغالطات المنطقية وكيفية تجنبها أثناء النقاش.
الجلسة 3: مفهوم المسؤولية المجتمعية ودور الشباب في المبادرات التطوعية.
الجلسة 4: ربط التفكير النقدي بحل المشكلات المجتمعية.
الجلسة 5: مراجعة عامة وخاتمة وتوزيع الشهادات.
```

**ملخص وتقييم الرد الضعيف:**
- أعطى عناوين عامة جداً بلا توزيع زمني (دقائق أو نسب)، وبلا تطبيق لأي نموذج تربوي (لا غانييه ولا كولب)، وبلا فصل بين الأفكار المحورية والرئيسية والفرعية أو توازن بين النظري والعملي.

---

### 2. النسخة المحسنة ونتائجها

**الأمر المحسّن:**
```text
*** الدور والمهمة: تصرف كخبير تدريبي وإرشادي، ذكي وتفاعلي، وذي كفاءة تصميمية ممنهجة.
حوّل الأفكار الفلسفية النظرية إلى محتوى تدريبي حديث باتباع نموذج غانييه التعليمي (Gagné).

*** السياق:
1- تصميم المنهج بتقسيم أولي: أفكار محورية، رئيسية، وفرعية، على 5 جلسات مدة كل جلسة 45 دقيقة.
2- اتباع منهجية التعليم لغانييه لكل جلسة على حدة ولكل فكرة رئيسية موجودة ضمن الجلسة.
3- مراعاة أسلوب كولب (Kolb) في اختلاف أنماط التعلّم.
4- نسب توزيع الجلسة الواحدة (15% جذب انتباه - 35% نظري - 35% عملي - 15% ربط وقيمة).

*** القيود:
- لا تسترسل في هذه المرحلة؛ فقط ضع السياق العام والهيكل المنهجي.
- استخدم المراجع المرسلة أولاً ثم اعتمد على مراجع ثانوية فرعية عند الحاجة.
- احفظ استهلاك التوكنز قدر الإمكان.

*** المراجع: [ملف 1: أساسيات التفكير النقدي، ملف 2: فلسفة القيم والمجتمع، ملف 3: دليل الأنشطة التطوعية، رابط 1، رابط 2].

*** الخرج: هيكل منهجي مكثف جاهز للتصدير كملف PDF مصمم لا يتجاوز 4 صفحات.
```

**الرد الناتج عن النسخة المحسّنة (السياق العام المكثّف — 5 جلسات × 45 دقيقة):**

**التوزيع الزمني القياسي لكل جلسة (45 دقيقة):**
- **جذب الانتباه (15% = 7 دقائق):** خطوات غانييه (1–3: جذب الانتباه، إعلان الأهداف، استدعاء المعرفة السابقة) — ينشّط نمط كولب *التجربة الملموسة*.
- **الجانب النظري (35% = 16 دقيقة):** خطوات غانييه (4–5: تقديم المحتوى، التوجيه التعليمي) — يراعي نمط كولب *المفاهيم المجردة والملاحظة التأملية*.
- **الجانب العملي (35% = 16 دقيقة):** خطوات غانييه (6–7: استثارة الأداء عبر تمرين تطبيقي، تقديم التغذية الراجعة) — يراعي نمط كولب *التجريب النشط*.
- **الربط والقيمة (15% = 6 دقائق):** خطوات غانييه (8–9: تقييم الأداء، تعزيز الاحتفاظ ونقل الأثر للواقع الميداني).

| الجلسة | الفكرة المحورية | الأفكار الرئيسية والفرعية | تطبيق غانييه (موجز) | مراعاة أنماط كولب |
| --- | --- | --- | --- | --- |
| **الجلسة 1** | من التلقي إلى التساؤل | **رئيسية:** ماهية التفكير النقدي.<br>**فرعية:** الفرق بين الرأي والحجة؛ عوائق التحيز الإدراكي. | سؤال صادم (7د) ← خريطة الحجة (16د) ← تفكيك خبر شائع (16د) ← بطاقة التزام يومي (6د). | تأملي (تحليل خبر) + نظري (نموذج الحجة) + عملي (مجموعات). |
| **الجلسة 2** | هندسة الحجة وكشف المغالطات | **رئيسية:** بنية الاستدلال السليم.<br>**فرعية:** المقدمات والنتائج؛ أشهر 4 مغالطات منطقية. | مشهد حواري خاطئ (7د) ← مصفوفة المغالطات (16د) ← لعبة كشف المغالطة (16د) ← ربط بنقاشات العمل (6د). | بصري/نظري (مصفوفة) + نشط (مناظرة مصغرة). |
| **الجلسة 3** | الفلسفة الأخلاقية والمسؤولية | **رئيسية:** من القيمة النظرية إلى السلوك.<br>**فرعية:** العقد الاجتماعي؛ الموازنة بين الحق والواجب. | معضلة أخلاقية قصيرة (7د) ← مثلث القيم (16د) ← دراسة حالة مجتمعية (16د) ← استخلاص مبدأ شخصي (6د). | تأملي (معضلة) + عملي (دراسة حالة). |
| **الجلسة 4** | تفكيك المشكلات المجتمعية | **رئيسية:** تحليل الأسباب الجذرية.<br>**فرعية:** شجرة المشكلة؛ فصل الأعراض عن الجذور. | صورة لمشكلة محلية (7د) ← أداة الأسباب الخمسة (16د) ← رسم شجرة مشكلة لفريقهم (16د) ← تقييم واقعية الحل (6د). | تطبيقي/تجريبي (ورشة رسم) + نظري (أداة تحليل). |
| **الجلسة 5** | تصميم أثر تطوعي مستدام | **رئيسية:** تحويل الوعي إلى مبادرة.<br>**فرعية:** معايير المبادرة الناجحة؛ قياس الأثر الأولي. | قصة مبادرة فاشلة وناجحة (7د) ← نموذج خطة صفحة واحدة (16د) ← تصميم مبادرة مصغرة (16د) ← عرض وخطة نقل أثر (6د). | جميع الأنماط الأربعة عبر دورة كولب كاملة. |

---

### 3. ما لاحظته وما عدّلته (Evaluate & Iterate)
- **الملاحظة:** الأمر الضعيف أنتج عناوين إنشائية لا تصلح للتنفيذ التدريبي المباشر.
- **التعديل:** دمجتُ إطارين تربويين محددين (**غانييه** للتسلسل الإجرائي + **كولب** لتنويع الأنماط)، وفرضتُ نسباً زمنية دقيقة (`15-35-35-15`) وقيد الإيجاز ومنع الاسترسال في المرحلة الأولى، مع توضيح اسم المدرسة بدقة (**غانييه / Gagné**).
- **تحسين إضافي:** في النماذج النصية، طلب المخرج بصيغة جدول Markdown مكثف جاهز للتصدير إلى PDF أضمن وأدق من طلب ملف PDF مصمم مباشرةً.

### 4. لماذا صار الأمر أفضل؟
لأنه حوّل أفكاراً فلسفية مجردة إلى **مخطط تدريبي قابل للتنفيذ الفوري** بدقائق محسوبة لكل مرحلة، مع ضمان تفاعل جميع المتدربين باختلاف أنماط تعلمهم ودون هدر في التوكنز أو حشو نظري.

---

## الأمر 5 (من دراستي — خوارزميات البحث في الذكاء الاصطناعي): تطبيق خوارزمية A* في Python

### 1. النسخة الضعيفة وملخص ردّها

**الأمر الضعيف:**
```text
اكتب كود بايثون لخوارزمية A* لإيجاد أقصر مسار.
```

**الرد الناتج عن النسخة الضعيفة:**
```python
import heapq

def astar(grid, start, goal):
    open_list = [(0, start)]
    came_from = {}
    g = {start: 0}
    while open_list:
        _, curr = heapq.heappop(open_list)
        if curr == goal:
            path = []
            while curr in came_from:
                path.append(curr)
                curr = came_from[curr]
            return path[::-1]
        for dx, dy in [(0,1),(1,0),(0,-1),(-1,0)]:
            nx, ny = curr[0]+dx, curr[1]+dy
            if 0 <= nx < len(grid) and 0 <= ny < len(grid[0]) and grid[nx][ny] == 0:
                new_g = g[curr] + 1
                if (nx, ny) not in g or new_g < g[(nx, ny)]:
                    g[(nx, ny)] = new_g
                    f = new_g + abs(nx-goal[0]) + abs(ny-goal[1])
                    heapq.heappush(open_list, (f, (nx, ny)))
                    came_from[(nx, ny)] = curr
    return []
```

**ملخص وتقييم الرد الضعيف:**
- به خطأ منطقي خفي: المسار المعاد **ينقصه نقطة البداية `start`** لأنه لا يضيفها بعد انتهاء حلقة `while curr in came_from`.
- لا يرجع التكلفة، ويرجع `[]` عند عدم وجود مسار أو عند تساوي البداية بالهدف (التباس بين الحالتين)، ولا يفحص صلاحية الإحداثيات أو كون البداية/الهدف عائقاً، ويفتقر للـ `Type Hints` والاختبارات.

---

### 2. النسخة المحسنة ونتائجها

**الأمر المحسّن:**
```text
*** الدور والمهمة: تصرف كمهندس خوارزميات ذكاء اصطناعي خبير في Python. اكتب تطبيقاً نظيفاً لخوارزمية A* لإيجاد أقصر مسار في شبكة ثنائية الأبعاد (2D Grid) تحتوي على عوائق.

*** السياق والقيود:
- استخدم مكتبة heapq القياسية فقط (بدون مكتبات خارجية).
- استخدم مسافة مانهاتن (Manhattan Distance) كدالة استدلالية (Heuristic) مع حركة في 4 اتجاهات فقط.
- عالج الحالات الخاصة: عدم وجود مسار ممكن، أو أن تكون نقطة البداية هي نفسها الهدف.
- أضف Type Hints وتوثيقاً مختصراً للدوال.

*** المراجع (شكل الإدخال):
- الشبكة عبارة عن قائمة ثنائية الأبعاد (0 للمسار المفتوح، 1 للعائق).
- البداية والهدف كإحداثيات (row, col).

*** الصيغة الناتجة:
1. الكود الكامل.
2. مثال تشغيل يطبع المسار والتكلفة، واختبارات assert لحالتين (وجود مسار، وعدم وجود مسار).

*** معيار النجاح (Evaluation):
إرجاع أقصر مسار صحيح مع تكلفته، وإرجاع None عند تعذّر الوصول، مع نجاح جميع اختبارات assert.
```

**الرد الناتج عن النسخة المحسّنة:**

```python
import heapq
from typing import Dict, List, Optional, Set, Tuple

Coord = Tuple[int, int]
Grid = List[List[int]]


def manhattan_distance(a: Coord, b: Coord) -> int:
    """حساب مسافة مانهاتن (دالة استدلالية مقبولة للحركة في 4 اتجاهات)."""
    return abs(a[0] - b[0]) + abs(a[1] - b[1])


def _reconstruct_path(came_from: Dict[Coord, Coord], current: Coord) -> List[Coord]:
    """إعادة بناء المسار الكامل من البداية إلى الهدف."""
    path: List[Coord] = [current]
    while current in came_from:
        current = came_from[current]
        path.append(current)
    path.reverse()
    return path


def astar_search(
    grid: Grid, start: Coord, goal: Coord
) -> Optional[Tuple[List[Coord], int]]:
    """
    إيجاد أقصر مسار وتكلفته في شبكة ثنائية الأبعاد باستخدام خوارزمية A*.
    تُرجع (المسار، التكلفة) أو None في حال تعذّر الوصول أو عدم صلاحية المدخلات.
    """
    if not grid or not grid[0]:
        return None

    rows, cols = len(grid), len(grid[0])

    def in_bounds(pos: Coord) -> bool:
        return 0 <= pos[0] < rows and 0 <= pos[1] < cols

    # التحقق من أن البداية والهدف داخل حدود الشبكة وليسا عائقين
    if not (in_bounds(start) and in_bounds(goal)):
        return None
    if grid[start[0]][start[1]] == 1 or grid[goal[0]][goal[1]] == 1:
        return None

    # حالة خاصة: البداية هي نفسها الهدف
    if start == goal:
        return [start], 0

    # عناصر الكومة: (f_score, g_score, coordinate)
    open_heap: List[Tuple[int, int, Coord]] = [
        (manhattan_distance(start, goal), 0, start)
    ]
    g_scores: Dict[Coord, int] = {start: 0}
    came_from: Dict[Coord, Coord] = {}
    closed_set: Set[Coord] = set()

    directions: Tuple[Coord, ...] = ((-1, 0), (1, 0), (0, -1), (0, 1))

    while open_heap:
        _, current_g, current = heapq.heappop(open_heap)

        if current in closed_set:
            continue
        closed_set.add(current)

        if current == goal:
            return _reconstruct_path(came_from, current), current_g

        for dr, dc in directions:
            neighbor: Coord = (current[0] + dr, current[1] + dc)
            if (
                not in_bounds(neighbor)
                or grid[neighbor[0]][neighbor[1]] == 1
                or neighbor in closed_set
            ):
                continue

            tentative_g = current_g + 1
            if tentative_g < g_scores.get(neighbor, float("inf")):
                came_from[neighbor] = current
                g_scores[neighbor] = tentative_g
                f_score = tentative_g + manhattan_distance(neighbor, goal)
                heapq.heappush(open_heap, (f_score, tentative_g, neighbor))

    return None


if __name__ == "__main__":
    # شبكة 1: يوجد مسار عبر الممرات المفتوحة
    grid_with_path: Grid = [
        [0, 0, 0, 1, 0],
        [1, 1, 0, 1, 0],
        [0, 0, 0, 0, 0],
        [0, 1, 1, 1, 0],
        [0, 0, 0, 0, 0],
    ]
    result = astar_search(grid_with_path, (0, 0), (4, 4))
    assert result is not None
    path, cost = result
    print("أقصر مسار:", path)
    print("التكلفة:", cost)
    assert path[0] == (0, 0) and path[-1] == (4, 4)
    assert cost == 8

    # شبكة 2: مسار مغلق بالكامل (حركة 4 اتجاهات فقط)
    grid_blocked: Grid = [
        [0, 0, 1],
        [0, 1, 0],
        [1, 0, 0],
    ]
    assert astar_search(grid_blocked, (0, 0), (2, 2)) is None

    # حالة خاصة: البداية == الهدف
    assert astar_search(grid_with_path, (0, 0), (0, 0)) == ([(0, 0)], 0)

    print("نجحت جميع اختبارات A*!")
```

**نتيجة التشغيل المتوقعة:**
```text
أقصر مسار: [(0, 0), (0, 1), (0, 2), (1, 2), (2, 2), (2, 3), (2, 4), (3, 4), (4, 4)]
التكلفة: 8
نجحت جميع اختبارات A*!
```

---

### 3. ما لاحظته وما عدّلته (Evaluate & Iterate)
- **الملاحظة:** النسخة الضعيفة أسقطت عقدة البداية من المسار وخلطت بين "لا يوجد مسار" و"البداية تساوي الهدف" ولم تتحقق من صلاحية المدخلات.
- **التعديل:** حددتُ شكل الإدخال (`0`/`1` وإحداثيات `(row, col)`)، وقيّدت الاعتماديات بـ `heapq` القياسية، وفرضت دالة مانهاتن مع 4 اتجاهات، ومعالجة الحالات الحدية، واختبارات `assert` مع إرجاع `None` عند الفشل.

### 4. لماذا صار الأمر أفضل؟
لأنه أزال الأخطاء الخفية في إعادة بناء المسار وفحص الحدود، وضمن تطبيقاً خوارزمياً سليماً (Admissible Heuristic + Closed Set لمنع التوسع المكرر) قابلاً للاختبار والتقييم الفوري.

---

## الأمر 6 (من دراستي — أنظمة التشغيل Linux): سكربت Bash لمراقبة الخدمات عبر cron

### 1. النسخة الضعيفة وملخص ردّها

**الأمر الضعيف:**
```text
اكتب سكربت bash يتأكد إذا خدمة nginx شغالة ويعيد تشغيلها.
```

**الرد الناتج عن النسخة الضعيفة:**
```bash
#!/bin/bash
if ! systemctl is-active --quiet nginx; then
    systemctl restart nginx
    echo "nginx restarted"
fi
```

**ملخص وتقييم الرد الضعيف:**
- يعتمد على `PATH` الافتراضي الذي قد يختلف داخل بيئة `cron`.
- لا يكتب في ملف سجل (`log`) مع طابع زمني، ولا يتحقق بعد تنفيذ `restart` ما إذا كانت الخدمة عادت للعمل فعلاً أم ما زالت متوقفة، واسم الخدمة مكتوب بشكل ثابت (Hardcoded).

---

### 2. النسخة المحسنة ونتائجها

**الأمر المحسّن:**
```text
*** الدور والمهمة: تصرف كمهندس نظم Linux (SysAdmin) خبير في أتمتة المهام. اكتب سكربت Bash لمراقبة حالة خدمة محددة على Ubuntu وإعادة تشغيلها تلقائياً عند توقفها مع تسجيل الحدث.

*** السياق والقيود:
- النظام: Ubuntu يستخدم systemd (استخدم systemctl is-active).
- يجب أن يكون السكربت آمناً للتشغيل الدوري عبر cron (استخدم المسارات الكاملة أو بيئة واضحة، وتجنب أي إدخال تفاعلي).
- سجّل التاريخ والوقت وحالة الخدمة في ملف log محدد.
- لا تكتب أي كلمات سر أو مفاتيح API داخل السكربت (استخدم متغيرات بيئة للتنبيه إذا لزم).

*** المراجع:
- اسم الخدمة المستهدفة: nginx (كقيمة افتراضية قابلة للتغيير كمتغير في أعلى السكربت).
- مسار ملف السجل: /var/log/service_monitor.log.

*** الصيغة الناتجة:
1. كود السكربت الكامل مع تعليقات واضحة.
2. سطر crontab جاهز لتشغيل السكربت كل 5 دقائق.
3. قائمة من 3 نقاط لشرح آلية التحقق من الأخطاء في السكربت.

*** معيار النجاح (Evaluation):
سكربت قابل للتنفيذ مباشرة، يتحقق من نجاح إعادة التشغيل بعد المحاولة، ويسجل النتيجة النهائية (نجح الاسترداد أم فشل).
```

**الرد الناتج عن النسخة المحسّنة:**

#### 1. كود السكربت الكامل (`/usr/local/bin/service_monitor.sh`)
```bash
#!/usr/bin/env bash
# ==============================================================================
# Script: service_monitor.sh
# Purpose: مراقبة حالة خدمة systemd على Ubuntu وإعادة تشغيلها تلقائياً مع التسجيل
# Usage:   ./service_monitor.sh [service_name]
# ==============================================================================

set -uo pipefail

# تحديد بيئة PATH صريحة وآمنة لبيئة cron
export PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"

# المتغيرات القابلة للتعديل
SERVICE_NAME="${1:-nginx}"
LOG_FILE="/var/log/service_monitor.log"
SYSTEMCTL_BIN="/usr/bin/systemctl"
DATE_BIN="/usr/bin/date"
CURL_BIN="/usr/bin/curl"

# دالة موحدة لكتابة السجل مع التاريخ والوقت
log_message() {
    local level="$1"
    local message="$2"
    local timestamp
    timestamp="$("$DATE_BIN" '+%Y-%m-%d %H:%M:%S')"
    echo "[$timestamp] [$level] [$SERVICE_NAME] $message" >> "$LOG_FILE"
}

# دالة تنبيه اختيارية تعتمد كلياً على متغيرات البيئة (دون أي مفاتيح داخل السكربت)
send_alert() {
    local text="$1"
    if [[ -n "${TELEGRAM_BOT_TOKEN:-}" && -n "${TELEGRAM_CHAT_ID:-}" && -x "$CURL_BIN" ]]; then
        "$CURL_BIN" -sS --max-time 10 -X POST \
            "[https://api.telegram.org/bot$](https://api.telegram.org/bot$){TELEGRAM_BOT_TOKEN}/sendMessage" \
            -d "chat_id=${TELEGRAM_CHAT_ID}" \
            --data-urlencode "text=${text}" > /dev/null 2>&1 || \
            log_message "WARN" "فشل إرسال تنبيه Telegram الخارجي."
    fi
}

# التحقق من وجود أداة systemctl وقابلية الكتابة في ملف السجل
if [[ ! -x "$SYSTEMCTL_BIN" ]]; then
    echo "Error: systemctl not found at $SYSTEMCTL_BIN" >&2
    exit 2
fi

if ! touch "$LOG_FILE" 2>/dev/null; then
    echo "Error: cannot write to log file $LOG_FILE (run as root)" >&2
    exit 3
fi

# 1) فحص الحالة الحالية للخدمة دون تفاعل
if "$SYSTEMCTL_BIN" is-active --quiet "$SERVICE_NAME"; then
    log_message "INFO" "الخدمة تعمل بشكل طبيعي (active)."
    exit 0
fi

# 2) الخدمة متوقفة: تسجيل الحدث ومحاولة إعادة التشغيل
CURRENT_STATE="$("$SYSTEMCTL_BIN" is-active "$SERVICE_NAME" 2>/dev/null || true)"
log_message "WARN" "الخدمة متوقفة (الحالة: ${CURRENT_STATE:-unknown}). جارٍ محاولة إعادة التشغيل..."

"$SYSTEMCTL_BIN" restart "$SERVICE_NAME" >> "$LOG_FILE" 2>&1
sleep 2

# 3) التحقق النهائي من نجاح الاسترداد بعد إعادة التشغيل
if "$SYSTEMCTL_BIN" is-active --quiet "$SERVICE_NAME"; then
    log_message "RECOVERY_SUCCESS" "نجح استرداد الخدمة وعادت للحالة active."
    send_alert "[OK] تمت إعادة تشغيل الخدمة ${SERVICE_NAME} بنجاح على الخادم $(hostname)."
    exit 0
else
    FINAL_STATE="$("$SYSTEMCTL_BIN" is-active "$SERVICE_NAME" 2>/dev/null || true)"
    log_message "RECOVERY_FAILED" "فشل استرداد الخدمة بعد إعادة التشغيل (الحالة النهائية: ${FINAL_STATE:-failed})."
    send_alert "[CRITICAL] فشل استرداد الخدمة ${SERVICE_NAME} على الخادم $(hostname)."
    exit 1
fi
```

**مثال لمخرجات `/var/log/service_monitor.log`:**
```text
[2026-12-07 20:00:01] [INFO] [nginx] الخدمة تعمل بشكل طبيعي (active).
[2026-12-07 20:05:01] [WARN] [nginx] الخدمة متوقفة (الحالة: inactive). جارٍ محاولة إعادة التشغيل...
[2026-12-07 20:05:03] [RECOVERY_SUCCESS] [nginx] نجح استرداد الخدمة وعادت للحالة active.
```

#### 2. سطر `crontab` جاهز (كل 5 دقائق بصلاحيات `root` عبر `sudo crontab -e`)
```cron
*/5 * * * * /usr/local/bin/service_monitor.sh nginx >> /var/log/service_monitor_cron.err 2>&1
```

#### 3. آلية التحقق من الأخطاء في السكربت (3 نقاط)
1. **حماية بيئة التنفيذ والصلاحيات (`set -uo pipefail` وفحص الأدوات):** يضمن السكربت كشف أي متغير غير معرّف، ويتحقق مسبقاً من وجود `/usr/bin/systemctl` ومن صلاحية الكتابة في `/var/log/service_monitor.log` مع أكواد خروج مميزة (`2` و`3`) لتسهيل التشخيص.
2. **التحقق الثنائي بعد الاسترداد (Post-Restart Verification):** لا يكتفي السكربت بإرسال أمر `systemctl restart`، بل ينتظر ثانيتين ثم يعيد الاستعلام بـ `is-active --quiet` ليسجّل بدقة نجاح الاسترداد (`RECOVERY_SUCCESS`) أو فشله (`RECOVERY_FAILED` مع كود خروج `1`).
3. **عزل الأخطاء الجانبية والأمان:** إذا فشل إرسال التنبيه عبر `curl` (مثلاً عند انقطاع الإنترنت أو غياب متغيرات البيئة)، لا يتعطل السكربت ولا تتوقف عملية المراقبة؛ بل يكتفي بتسجيل تحذير `WARN`، دون تخزين أي مفاتيح أو كلمات سر داخل الكود.

---

### 3. ما لاحظته وما عدّلته (Evaluate & Iterate)
- **الملاحظة:** السكربت الناتج عن الأمر الضعيف كان عرضة للفشل الصامت داخل `cron` ولا يترك أثراً تشخيصياً ولا يؤكد نجاح التعافي.
- **التعديل:** ألزمتُ النموذج ببيئة `cron` الآمنة (مسارات كاملة و`PATH` صريح ومنع التفاعل)، وبسجل موثق بالتوقيت، وقيد أمان صارم (متغيرات بيئة فقط)، ومعيار تحقق مزدوج بعد إعادة التشغيل.

### 4. لماذا صار الأمر أفضل؟
لأنه أنتج سكربت إدارة نظم **إنتاجياً وآمناً** يمكن تشغيله مباشرةً على خادم Ubuntu عبر `cron`، مع قابلية تتبع كاملة في ملف السجل وتفريق واضح بين نجاح الاسترداد وفشله.
