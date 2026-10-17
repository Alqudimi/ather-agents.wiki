# التثبيت والإزالة

## المتطلبات

ثبّت OpenCode v2 بنفسك أولاً، وتأكد أنه متاح عبر `opencode --version` أو `~/.opencode/bin/opencode`. تحتاج أيضاً Bash وcurl وtar وPython 3.9+ واتصالاً بالإنترنت. لا يلزم مفتاح نموذج للتثبيت.

## التثبيت

شغّل من جذر المشروع:

```bash
curl -fsSL https://raw.githubusercontent.com/Alqudimi/ather-agents/main/install.sh | bash -s -- install
```

لاختيار مشروع آخر:

```bash
curl -fsSL https://raw.githubusercontent.com/Alqudimi/ather-agents/main/install.sh | bash -s -- install --project /absolute/path/to/project
```

افتراضياً يضبط المثبت `experimental.subagent_depth: 2` لتفعيل سلسلة المنسق ثم قائد الفريق ثم الاختصاصي. استخدم `--no-depth-2` لتثبيت الملفات من دون تعديل إعدادات العمق. ملفات JSONC لا يعاد تنسيقها؛ ادمج هذا المفتاح يدوياً عند الحاجة.

## التحقق

```bash
curl -fsSL https://raw.githubusercontent.com/Alqudimi/ather-agents/main/install.sh | bash -s -- verify
```

يقارن التحقق الملفات ببيان SHA-256 ويستدعي `opencode debug agents` للتأكد من اكتشاف الوكلاء في المشروع المحدد.

## الإزالة

```bash
curl -fsSL https://raw.githubusercontent.com/Alqudimi/ather-agents/main/install.sh | bash -s -- uninstall
```

لا يتطلب الإلغاء وجود OpenCode CLI. يزيل فقط الملفات التي أضافها المثبت ولم تتغير، ويعيد إعداد المشروع السابق إذا أمكن التحقق من النسخة الاحتياطية. يحتفظ بالملفات المعدلة وبسجل الحالة للمراجعة ولا يحذف OpenCode أو إعداد المستخدم العام.

لمزيد من التفاصيل راجع [التوثيق في المستودع](https://github.com/Alqudimi/ather-agents/blob/main/docs/INSTALLATION.md).
