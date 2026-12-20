# envparity

[English](README.md) · العربية

**يكتشف envparity الاختلاف بين ملفي `.env` و`.env.example` قبل أن يؤثر في عملية النشر.**

[![CI](https://github.com/mohamedkorsane/envparity/actions/workflows/ci.yml/badge.svg)](https://github.com/mohamedkorsane/envparity/actions/workflows/ci.yml)
[![PyPI-ready](https://img.shields.io/badge/python-3.9%2B-blue.svg)](pyproject.toml)
[![Zero dependencies](https://img.shields.io/badge/dependencies-0-146c43.svg)](#)
[![License: MIT](https://img.shields.io/badge/license-MIT-146c43.svg)](LICENSE)

يقارن `envparity` ملف `.env` المحلي بملف `.env.example` المحفوظ في المستودع. ويعرض أرقام الأسطر ورموز خروج مناسبة للتكامل المستمر في الحالات التالية:

- متغير مطلوب في القالب لكنه **مفقود** من `.env`.
- متغير موجود في `.env` لكنه **غير موثّق** في القالب.
- مفتاح **مكرّر**.
- قيمة **فارغة** في موضع يتوقع فيه القالب قيمة.
- **أخطاء في الصياغة** مثل الأسماء غير الصالحة، أو علامات الاقتباس غير المغلقة، أو `KEY VALUE` من دون `=`، أو نهايات الأسطر من نوع CRLF.
- **قيمة في ملف المثال تبدو كأنها سر حقيقي**.
- حالات أخرى.

يعمل من دون تبعيات أو اتصالات بالشبكة أو ملف إعدادات.

## التثبيت

```bash
pipx install git+https://github.com/mohamedkorsane/envparity
# or
pip install git+https://github.com/mohamedkorsane/envparity
```

من نسخة محلية للمستودع، نفّذ `pip install .` أو شغّل `PYTHONPATH=src python -m envparity ...`.

## الاستخدام

```bash
# compare .env against .env.example (auto-detected)
envparity check

# CI mode: warnings fail the build, extra keys are errors
envparity check --strict --no-extra

# check several environments against the same template
envparity check --env .env --env .env.staging

# machine-readable / GitHub Actions annotations
envparity check --json
envparity check --github

# create a safe template from a real .env (values blanked)
envparity init --dry-run
envparity init            # writes .env.example, refuses to overwrite without --force
```

### مثال

```
$ envparity check
.env vs .env.example
  ✖ DATABASE_URL: present in .env.example (line 4) but missing from .env
  ✖ API_TOKEN: looks like a real secret is stored in the example file — replace it with a placeholder
  ⚠ DEBUG: in .env (line 9) but not documented in .env.example
  ⚠ REDIS_URL: empty in .env (line 12)
  · 2 errors, 2 warnings
```

رموز الخروج: **0** لا توجد مشكلات، **1** يوجد اختلاف، **2** خطأ في الاستخدام أو في القراءة والكتابة.

## pre-commit

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/mohamedkorsane/envparity
    rev: v1.0.0
    hooks:
      - id: envparity
```

## GitHub Actions

```yaml
- uses: actions/checkout@v4
- uses: actions/setup-python@v5
  with: { python-version: "3.13" }
- run: pip install git+https://github.com/mohamedkorsane/envparity
- run: envparity check --github
```

يطبع الخيار `--github` تعليقات من نوع `::error file=.env,line=7::…`، فتظهر المشكلة مباشرةً في عرض التغييرات.

## ما الذي يتحقق منه؟

| الفحص | الخطورة | ملاحظات |
| --- | --- | --- |
| مفتاح موجود في القالب ومفقود من ملف البيئة | خطأ | يعرض رقم السطر في القالب |
| مفتاح موجود في ملف البيئة وغير موجود في القالب | تحذير، أو خطأ مع `--no-extra` | تبدأ الاختلافات من إعدادات غير موثّقة |
| مفتاح مكرّر | خطأ | يعرض رقمي السطرين |
| قيمة فارغة مع وجود قيمة في القالب | تحذير | يفشل الفحص مع `--strict` |
| اسم متغير غير صالح أو سطر من دون `=` | خطأ | |
| علامات اقتباس غير مغلقة | خطأ | |
| قيمة تبدو كأنها سر حقيقي في `.env.example` | خطأ | يُسمح بالقيم البديلة مثل `changeme` و`your-…` و`<…>` |
| قيمة تحتوي على مسافات من دون علامات اقتباس | تحذير | |
| نهايات أسطر CRLF أو علامة BOM | تحذير | |

## واجهة Python البرمجية

```python
from envparity import check_files, check_texts, parse_env

report = check_files(".env.example", ".env", strict=True)
print(report.ok, report.exit_code, report.missing, report.extra)
for issue in report.errors:
    print(issue.line, issue.message)
```

## لماذا أداة أخرى لملفات dotenv؟

تحلّل معظم أدوات فحص dotenv القيم وتفرض قواعد للتنسيق. يركّز `envparity` على المشكلة التي تعطّل النشر أو تسرّب بيانات الاعتماد، وهي **اختلاف ملف البيئة الفعلي عن القالب**. ويتعمّد المشروع أن يكون صغيرًا، إذ يستخدم محلّلًا واحدًا ومقارنة واحدة من دون تبعيات وقت التشغيل، ويمكن تشغيله مع كل إيداع.

## التطوير

```bash
git clone https://github.com/mohamedkorsane/envparity
cd envparity
PYTHONPATH=src python -m unittest discover -s tests -v   # 20 tests, stdlib only
```

يشغّل التكامل المستمر الاختبارات على Python ‏3.9 و3.11 و3.13.

## خارطة الطريق

- ملف `.envparity.toml` لقواعد كل مشروع، مثل قوائم التجاهل وأنماط القيم المطلوبة.
- خيار `--fix` لإضافة المفاتيح المفقودة بقيم فارغة، من دون كتابة أسرار.
- إخراج بصيغة SARIF لفحص الشيفرة في GitHub.
- الإكمال التلقائي في الصدفة.

نرحّب بالأفكار وطلبات الدمج. اطّلع على [دليل المساهمة](CONTRIBUTING.md) ووسم [`good first issue`](https://github.com/mohamedkorsane/envparity/labels/good%20first%20issue).

## الترخيص

[MIT](LICENSE) © mohamedkorsane
