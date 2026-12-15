# Horas AI — التحميل / Downloads

**العربية**

حورس AI تطبيق سطح مكتب لنظام ويندوز 64 بت. هذا المستودع مخصص للتحميل فقط: ملفات التثبيت وبصماتها وملاحظات كل إصدار. لا يحتوي على كود المشروع.

- التحميل والتفاصيل: https://horas.pro
- الإصدارات: https://github.com/kzahhar611/horas-ai-releases/releases
- التواصل: info@horas.pro

التحقق من الملف قبل التشغيل (PowerShell):

```powershell
Get-FileHash .\Horas-AI-<الإصدار>-Windows-x64.exe -Algorithm SHA256
```

قارن الناتج بالقيمة الموجودة في ملف `.sha256` المرفق بنفس الإصدار. الملفات غير موقّعة رقميًا حاليًا، فقد يعرض ويندوز تحذير SmartScreen. الإصدارات التي تحمل `rc` هي إصدارات تجريبية.

**English**

Horas AI is a Windows 64-bit desktop app. This repository only hosts installers, their checksums and release notes. It contains no source code.

- Download and details: https://horas.pro
- Releases: https://github.com/kzahhar611/horas-ai-releases/releases
- Contact: info@horas.pro

Verify the file before running it (PowerShell):

```powershell
Get-FileHash .\Horas-AI-<version>-Windows-x64.exe -Algorithm SHA256
```

Compare the result with the value in the `.sha256` file attached to the same release. The installers are not code-signed yet, so Windows may show a SmartScreen warning. Versions marked `rc` are release candidates.
