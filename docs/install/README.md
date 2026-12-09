# طريقة تركيب تعريب Silksong بالصور

**التوافق المؤكد:** إصدار **Steam على Windows**، نسخة اللعبة **1.0.30000**، بعد تثبيت **ArabPatch v1.5.0**. الصور أدناه لقطات حقيقية من Steam ومدير الملفات، والإطارات الصفراء تبيّن موضع الضغط أو الملف المقصود. لا تظهر فيها مجلدات المستخدم الجانبية.

## 1. جهّز اللعبة والتعريب الأساسي

ثبّت اللعبة من Steam. ثم افتح [صفحة ArabPatch](https://arabpatch.com/games/hollow-knight-silksong/)، وانزل إلى **التحديثات السابقة للتعريب** وحمّل **v1.5.0** بالذات وثبّته. بعدها **أغلق اللعبة تمامًا** قبل متابعة الخطوات. الإصدار الأحدث من ArabPatch لم يُختبر مع هذه الحزمة.

## 2. حمّل الحزمة وفك ضغطها

من [إصدار v1.1.0](https://github.com/EEEjX/silksong-gulf-arabic/releases/tag/v1.1.0) حمّل الملف **`Silksong-Dialects-Arabic-1.1.zip`** من قسم **Assets**. في مدير الملفات، انقر الملف بزر الفأرة الأيمن واختر **Extract All / استخراج الكل**، ثم افتح المجلد الناتج. يجب أن ترى `Install-Arabic.bat` بجانب مجلدَي `payload` و`source`. لا تشغّل المثبّت من داخل معاينة ZIP، ولا تنقل ملف `.bat` وحده.

## 3. اعرف اسم مجلد اللعبة من Steam

في مكتبة Steam انقر **Hollow Knight: Silksong** بزر الفأرة الأيمن، ثم اختر **Properties**.

![الضغط بزر الفأرة الأيمن على اللعبة ثم Properties](01-steam-properties.png)

من **Installed Files** اضغط **Browse**؛ سيفتح مدير الملفات على مجلد اللعبة الصحيح حتى لو ثبّتَّها في قرص مختلف.

![Installed Files ثم Browse](02-steam-browse.png)

اسم مجلد لعبة Steam هو **`Hollow Knight Silksong`**. مساره المعتاد إذا استُخدمت مكتبة Steam الافتراضية: `C:\Program Files (x86)\Steam\steamapps\common\Hollow Knight Silksong`. تأكد أن بداخله **`Hollow Knight Silksong.exe`** ومجلد **`Hollow Knight Silksong_Data`**، كما في الصورة. إذا طلب المثبّت مسارًا، أعطه **مجلد `Hollow Knight Silksong` نفسه**، وليس مجلد `_Data` أو ملف `.exe`.

![اسم مجلد Steam وملف تشغيل اللعبة](03-steam-game-folder.png)

## 4. شغّل ملف التثبيت

ارجع إلى المجلد الذي فككت فيه ZIP، وانقر مرتين على **`Install-Arabic.bat`**. قد يُظهر Windows ملفين بالاسم **Install-Arabic** إذا كان يخفي الامتدادات: اختر السطر الذي نوعه **Windows Batch File**، والمحدد بالأصفر في الصورة.

![ملف Install-Arabic من نوع Windows Batch File](04-installer-file.png)

سيبحث المثبّت عن اللعبة تلقائيًا. إذا طلب المسار، الصق مسار مجلد اللعبة الذي فتحه Steam في الخطوة السابقة. انتظر رسالة نجاح التثبيت، ثم افتح اللعبة واختر **English** من إعدادات اللغة؛ تظهر الحوارات باللهجات العربية وتبقى القوائم والإعدادات بالفصحى.

## أسماء المجلدات والملفات حسب المتجر

| النسخة | اسم المجلد أو الملف الذي يمكن الاعتماد عليه | حالة هذه الحزمة |
| --- | --- | --- |
| **Steam على Windows** | مجلد `Hollow Knight Silksong`؛ ملف التشغيل `Hollow Knight Silksong.exe`؛ وبجانبه `Hollow Knight Silksong_Data` | **مدعومة ومختبرة** بالشروط أعلى الصفحة. |
| **Epic Games Store** | لا يوجد اسم ملف موثّق للعبة على Epic؛ [صفحة المطوّر الرسمية](https://www.teamcherry.com.au/games) لا تدرج Epic ضمن متاجر Silksong. | **غير مدعومة**؛ لا تستخدم اسم مجلد Steam على أنه مسار Epic. |
| **Xbox app / PC Game Pass على Windows** | مكان التثبيت واسم مجلد اللعبة يعتمدان على إعدادات Xbox app، وقد يكون داخل `XboxGames\…\Content`. افتح مكان التثبيت من تطبيق Xbox نفسه؛ مجلد `TeamCherry.HollowKnightSilksong_…\SystemAppData\wgs` مخصص للحفظ وليس ملفات اللعبة. | **غير مختبرة**؛ بصمات ملفات حزمة Steam قد لا تطابقها. |
| **جهاز Xbox** | لا يوجد مجلد Windows أو ملف `.exe` يمكن وضع هذه الحزمة فيه. | **غير مدعومة**. |

تتيح [وثائق Microsoft](https://learn.microsoft.com/en-us/xbox/gdk/docs/features/common/packaging/packaging-flatfileinstall) اختيار موقع تثبيت ألعاب Xbox app على الكمبيوتر، لذا لا يصح اعتماد مسار ثابت لكل الأجهزة. أسماء ومسارات Xbox المذكورة هنا للتعرّف على الملفات فقط، وليست تعليمات لتركيب الحزمة عليها.

## الإزالة أو ظهور خطأ

لإزالة تعريب اللهجات، أغلق اللعبة وشغّل **`Uninstall-Arabic.bat`** من مجلد الحزمة نفسه؛ يسترجع الملفات السابقة من `_GulfArabicBackup` داخل مجلد اللعبة. **لا تحذف هذا المجلد** قبل الإزالة. إذا ظهر خطأ بأن إصدار اللعبة أو الملف غير مدعوم، تأكد من نسخة Steam المطلوبة وArabPatch v1.5.0 ولا تحاول فرض التعديل على نسخة أخرى.
