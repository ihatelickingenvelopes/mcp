# I Hate Licking Envelopes — خادم MCP للبريد الورقي عبر USPS (التوثيق بالعربية)

**Languages:** [English](../README.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [العربية](README.ar.md)

**أنت تكتب الرسالة، ونحن نتولى إرسالها. لا حاجة إلى حساب، ولا داعي للعق الأظرف.**

[I Hate Licking Envelopes](https://ihatelickingenvelopes.com) خادم MCP بعيد يطبع **رسائل ورقية حقيقية** ويرسلها عبر **البريد الأمريكي (USPS)** نيابةً عن المستخدمين ومساعدي الذكاء الاصطناعي. لا يتطلب إنشاء حساب، ولا مفتاح API، ولا طابعة، ولا طوابع.

## معلومات الاتصال (Streamable HTTP، دون مصادقة)

- **نقطة الاتصال الرئيسية (جميع خدمات USPS):** `https://ihatelickingenvelopes.com/mcp`
- **المعرّف في سجل MCP الرسمي:** `com.ihatelickingenvelopes/mail`
- **OpenAPI 3.1:** https://ihatelickingenvelopes.com/openapi.json
- **التوثيق الموجّه للنماذج اللغوية (llms.txt):** https://ihatelickingenvelopes.com/llms.txt
- **الجهة المشغِّلة:** Vistar Ventures LLC (الولايات المتحدة)

### مثال على إعداد عميل MCP

```json
{
  "mcpServers": {
    "ihatelickingenvelopes": {
      "type": "streamable-http",
      "url": "https://ihatelickingenvelopes.com/mcp"
    }
  }
}
```

## الأسعار (بالدولار الأمريكي، أسعار ثابتة، دون حساب)

<div dir="rtl">

| الخدمة | السعر | التفاصيل |
|---|---|---|
| **USPS First-Class Mail (البريد العادي من الدرجة الأولى)** | **$5** (من 1 إلى 5 صفحات) / **$10** (من 6 إلى 40 صفحة) | يشمل الطباعة ووضع الرسالة في الظرف وأجرة البريد (دون تتبّع) |
| **USPS Certified Mail (البريد المعتمد مع إشعار بالاستلام)** | **$15** (إشعار استلام إلكتروني) / **$20** (بطاقة خضراء ورقية) | من 1 إلى 10 صفحات، مع رقم تتبّع رسمي وإثبات تسليم |
| **USPS Priority Mail (البريد ذو الأولوية)** | **$20** (من 1 إلى 10 صفحات) / **$40** (من 11 إلى 100 صفحة) | التسليم خلال 1–3 أيام عمل، مع رقم تتبّع |
| **USPS Priority Mail Express (البريد السريع)** | **$45** (من 1 إلى 10 صفحات) / **$60** (من 11 إلى 50 صفحة) | التسليم في اليوم التالي أو خلال يوم إلى يومين |
| **USPS Registered Mail (البريد المسجَّل)** | **$35** (من 1 إلى 10 صفحات) / **$50** (من 11 إلى 60 صفحة) | أعلى مستوى من التتبّع المتسلسل والأمان |

</div>

> **آلية دفع آمنة:** يعيد مساعد الذكاء الاصطناعي معاينة للرسالة تحمل علامة مائية، إضافةً إلى رابط دفع لمرة واحدة عبر Stripe. لا يُخصم أي مبلغ ولا تُرسل الرسالة قبل أن يدفع المستخدم. يجب أن يكون عنوان المستلم وعنوان المرسِل داخل الولايات المتحدة (ويمكن تقديم الطلب من أي بلد).

## أدوات MCP

<div dir="rtl">

| الأداة | الوظيفة |
|---|---|
| `get_mail_quote` | تعرض السعر الثابت وحد الصفحات ومدة الإرسال لرسالة First-Class أو Certified Mail. مرِّر `letter_text` لحساب عدد الصفحات. لا تنشئ طلبًا ولا تخصم شيئًا. |
| `create_letter_order` | تجهّز رسالة USPS First-Class ‏($5 من 1 إلى 5 صفحات، و$10 من 6 إلى 40 صفحة). تأخذ النص النهائي `letter_text` وعنوان المستلم `to` وعنوان المرسِل `from`. تعيد `order_ref` ورابط معاينة بعلامة مائية `preview_url` ورابط دفع `pay_url`. لا تخصم شيئًا. |
| `create_certified_order` | تجهّز رسالة USPS Certified Mail مع إشعار بالاستلام ($15 للإشعار الإلكتروني، و$20 للبطاقة الخضراء الورقية، من 1 إلى 10 صفحات). المدخلات نفسها، إضافةً إلى `return_receipt` و`first_class_copy` الاختياريين. تعيد `order_ref` و`preview_url` و`pay_url`. لا تخصم شيئًا. |
| `get_order_status` | تتحقق من حالة الطلب عبر `order_ref`: بانتظار الدفع، أو قيد المراجعة، أو أُرسل للطباعة، أو مسترد، أو منتهي الصلاحية، إضافةً إلى رقم تتبّع USPS لرسائل Certified Mail. للقراءة فقط. |

</div>

**كيف يتم الدفع:** أدوات MCP لا تخصم أي مبلغ أبدًا. عند إنشاء طلب يُعاد رابط `pay_url` على موقع ihatelickingenvelopes.com، فيفتحه المستخدم ويراجع المعاينة ويدفع بالبطاقة. لا تُرسل الرسالة إلا بعد الدفع. عنوان المستلم وعنوان المرسِل كلاهما مطلوب، ويجب أن يكونا عنوانين داخل الولايات المتحدة.

**ملاحظة حول لغة الرسالة:** تُطبع الرسائل بالأبجدية اللاتينية فقط (بما في ذلك الحروف ذات العلامات)، ولا يمكن طباعة النص العربي أو العبري أو السيريلي أو اليوناني أو النصوص الآسيوية أو الرموز التعبيرية، إذ تُرفض بدلًا من طباعتها كعلامات استفهام.

## حالات استخدام شائعة

- إرسال رسالة ورقية إلى عنوان في الولايات المتحدة من دولة عربية أو من أي مكان خارجها (المغتربون، والطلاب، والأعمال العابرة للحدود)
- خطابات المطالبة (Demand Letter)، وطلبات استرداد المبالغ، والاعتراض على أخطاء الفوترة
- إشعارات الإلغاء المكتوبة للنوادي الرياضية أو شركات التأمين أو الاشتراكات
- الإشعارات الرسمية إلى المالك أو شركة إدارة العقار أو جمعية الملاك (HOA)، وطلبات استرداد مبلغ التأمين

## جميع خوادم MCP النشطة التابعة لـ Vistar Ventures LLC

جميع الخوادم أدناه منشورة في سجل MCP الرسمي (`registry.modelcontextprotocol.io`):

<div dir="rtl">

| الخدمة | الغرض | نقطة اتصال MCP | معرّف السجل الرسمي |
|---|---|---|---|
| **I Hate Licking Envelopes** | مركز شامل لخدمات البريد عبر USPS | `https://ihatelickingenvelopes.com/mcp` | `com.ihatelickingenvelopes/mail` |
| **OneTimeFirstClassMail** | خدمة USPS First-Class فقط ($5/$10) | `https://onetimefirstclassmail.com/mcp` | `com.ihatelickingenvelopes/first-class-mail` |
| **OneTimePriorityMail** | خدمة USPS Priority Mail فقط ($20/$40) | `https://onetimeprioritymail.com/mcp` | `com.ihatelickingenvelopes/priority-mail` |
| **OneTimeExpressMail** | خدمة USPS Express Mail فقط ($45/$60) | `https://onetimeexpressmail.com/mcp` | `com.ihatelickingenvelopes/express-mail` |
| **OneTimeRegistered** | خدمة USPS Registered Mail فقط ($35/$50) | `https://onetimeregistered.com/mcp` | `com.ihatelickingenvelopes/registered-mail` |
| **WriteForYourRights** | رسائل ورقية إلى أعضاء الكونغرس الأمريكي (ابتداءً من $4) | `https://writeforyourrights.com/mcp` | `com.ihatelickingenvelopes/write-for-your-rights` |

</div>

الدعم الفني: https://ihatelickingenvelopes.com/support
