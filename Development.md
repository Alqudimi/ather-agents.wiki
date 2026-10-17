# التطوير والمساهمة

المصدر النشط للوكلاء هو `.opencode/agents/`، و`AGENT-MANIFEST.csv` هو بيان المعرفات والأحجام والبصمات. يتطلب كل ملف frontmatter صحيحاً وفق OpenCode v2، ووصفاً موجزاً، ووضعاً من `primary` أو `subagent` أو `all` بحسب دوره.

احرص على أقل صلاحيات لازمة. لا تعدّل ملفات مملوكة للمستخدم أو إعدادات V1 العامة بصمت. لا تضف أسراراً أو تعليمات مدمرة. اجعل تغييرات المثبت قابلة للتراجع، واختبر عدم حذف الملفات التي عدلها المستخدم بعد التثبيت.

من جذر المستودع شغّل:

```bash
bash -n install.sh
python3 -m py_compile scripts/install-opencode-v2.py tests/test_installer.py
python3 -m unittest discover -s tests -v
```

تعمل GitHub Actions على pull requests و`main`، وتفحص Bash وPython والmanifest واختبارات السلامة. يُنشر الموقع الثابت بعد نجاح CI على `main`. راجع [CONTRIBUTING.md](https://github.com/Alqudimi/ather-agents/blob/main/CONTRIBUTING.md) قبل فتح PR.
