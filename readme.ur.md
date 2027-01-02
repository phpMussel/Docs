## <div dir="rtl">phpMussel v3 لیے دستاویزی (اردو).۔</div>

### <div dir="rtl">فہرست:</div>
<div dir="rtl"><ul>
 <li>۱. <a href="#user-content-SECTION1">تمہید</a></li>
 <li>۲. <a href="#user-content-SECTION2">انسٹال کرنے کا طریقہ</a></li>
 <li>۳. <a href="#user-content-SECTION3">استعمال کا طریقہ</a></li>
 <li>۴. <a href="#user-content-SECTION4">PHPMUSSEL میں توسیع</a></li>
 <li>۵. <a href="#user-content-SECTION5">کنفیگریشن کے اختیارات</a></li>
 <li>۶. <a href="#user-content-SECTION6">دستخط فارمیٹ</a></li>
 <li>۷. <a href="#user-content-SECTION7">معلوم مطابقت کے مسائل</a></li>
 <li>۸. <a href="#user-content-SECTION8">اکثر پوچھے گئے سوالات (FAQ)</a></li>
 <li>۹. <a href="#user-content-SECTION9">قانونی معلومات</a></li>
</ul></div>

*Regarding translations: My native language is English. Because this is a free and open-source hobby project which generates zero income, and translatable content is likely to change as the features and functionality supported by the project change, it doesn't make sense for me to spend money on translations. Because I'm the sole author/developer/maintainer for the project and I'm not a polyglot, any translations I produce are very likely to contain errors. Unfortunately, that isn't likely to change. If you find any such errors, your help in correcting them would be very much appreciated. Pull requests are invited and encouraged. Otherwise, if you find these errors too difficult to work with, please refer to the original English source. If a translation is incomprehensible beyond repair, let me know which, and I can delete it. If you're not sure how to create a pull request, please ask; I can help.*

---


### <div dir="rtl">۱. <a name="SECTION1"></a>تمہید</div>

<div dir="rtl">phpMussel استعمال کرنے کا شکریہ۔ یہ ایک PHP اسکرپٹ ہے جو ٹروجن، وائرس، میلویئر اور دیگر خطرات کی نشاندہی کرنے کے لیے بنایا گیا ہے؛ یہ آپ کے سسٹم پر اپ لوڈ ہونے والی فائلوں کے اندر موجود خطرات کو تلاش کرتا ہے، جہاں بھی یہ اسکرپٹ شامل کیا جاتا ہے، اور یہ ClamAV اور دیگر ذرائع کے دستخطوں پر مبنی ہے۔<br /><br /></div>

<div dir="rtl"><a dir="ltr" href="https://phpmussel.github.io/">PHPMUSSEL</a> کاپی رائٹ 2013 اور اس کے بعد، GNU/GPLv2، از <a dir="ltr" href="https://github.com/Maikuolan">Caleb M (Maikuolan)</a>۔<br /><br /></div>

<div dir="rtl">یہ اسکرپٹ مفت سافٹ ویئر ہے؛ آپ اسے GNU جنرل پبلک لائسنس کی شرائط کے تحت دوبارہ تقسیم اور/یا اس میں ترمیم کر سکتے ہیں، جو Free Software Foundation نے شائع کیا ہے؛ لائسنس کے ورژن 2 کے تحت، یا (آپ کی مرضی سے) کسی بھی بعد کے ورژن کے تحت۔ یہ اسکرپٹ اس امید میں تقسیم کیا گیا ہے کہ یہ مفید ہوگا، لیکن اس کے ساتھ کوئی وارنٹی نہیں ہے؛ یہاں تک کہ قابل فروختگی یا کسی خاص مقصد کے لیے موزونیت کی واضح ضمانتیں بھی نہیں۔ مزید تفصیلات کے لیے GNU جنرل پبلک لائسنس دیکھیں، جو <code dir="ltr">LICENSE.txt</code> فائل میں موجود ہے اور یہاں سے بھی دستیاب ہے:</div>

- <https://www.gnu.org/licenses/>.
- <https://opensource.org/licenses/>.

<div dir="rtl"><a dir="ltr" href="https://www.clamav.net/">ClamAV</a> کا خاص شکریہ، منصوبے کے لیے تحریک فراہم کرنے پر اور ان دستخطوں پر جو یہ اسکرپٹ استعمال کرتا ہے؛ جن کے بغیر یہ اسکرپٹ شاید وجود میں نہ آتا، یا کم از کم اس کی اہمیت بہت محدود ہوتی۔<br /><br /></div>

<div dir="rtl">GitHub اور Bitbucket کا خاص شکریہ منصوبے کی فائلوں کو میزبانی فراہم کرنے پر، اور ان اضافی ذرائع کا شکریہ جن سے phpMussel کے کچھ دستخط لیے گئے ہیں: <a dir="ltr" href="https://www.phishtank.com/">PhishTank</a>، <a dir="ltr" href="https://nlnetlabs.nl/">NLNetLabs</a>، <a dir="ltr" href="https://malware.expert/">Malware.Expert</a> اور دیگر؛ نیز تمام ان لوگوں کا خاص شکریہ جو اس منصوبے کی حمایت کرتے ہیں، ہر اس شخص کا جس کا ذکر میں بھول گیا ہوں، اور آپ کا، اس اسکرپٹ کو استعمال کرنے پر۔<br /><br /></div>

---


### <div dir="rtl">۲. <a name="SECTION2"></a>انسٹال کرنے کا طریقہ</div>

#### <div dir="rtl">۲.۰ COMPOSER کے ساتھ نصب</div>

<div dir="rtl">phpMussel v3 انسٹال کرنے کا تجویز کردہ طریقہ Composer کے ذریعے ہے۔<br /><br /></div>

<div dir="rtl">سہولت کے لیے، phpMussel کے تمام درکار انحصار phpMussel کے مرکزی ذخیرے کے ذریعے انسٹال کیے جا سکتے ہیں:<br /><br /></div>

`composer require phpmussel/phpmussel`

<div dir="rtl">متبادل کے طور پر، آپ انفرادی طور پر اپنی مطلوبہ انحصار منتخب کر سکتے ہیں۔ یہ بات بھی ممکن ہے کہ آپ کو صرف چند مخصوص انحصار کی ضرورت ہو اور ہر چیز کی نہیں۔<br /><br /></div>

<div dir="rtl">phpMussel کے ساتھ کچھ بھی کرنے کے لیے، آپ کو phpMussel کا بنیادی (core) کوڈ درکار ہوگا:<br /><br /></div>

`composer require phpmussel/core`

<div dir="rtl">phpMussel کے لیے ایک انتظامی انٹرفیس فراہم کرتا ہے:<br /><br /></div>

`composer require phpmussel/frontend`

<div dir="rtl">آپ کی ویب سائٹ کے لیے خودکار فائل اپ لوڈ اسکیننگ فراہم کرتا ہے:<br /><br /></div>

`composer require phpmussel/web`

<div dir="rtl">phpMussel کو ایک انٹرایکٹو CLI موڈ ایپلیکیشن کے طور پر استعمال کرنے کی صلاحیت فراہم کرتا ہے:<br /><br /></div>

`composer require phpmussel/cli`

<div dir="rtl">phpMussel اور PHPMailer کے درمیان ایک پُل فراہم کرتا ہے، جو phpMussel کو دو عنصر کی تصدیق، اور مسدود فائل اپ لوڈز کے بارے میں ای میل اطلاع کے لیے PHPMailer استعمال کرنے کے قابل بناتا ہے، وغیرہ:<br /><br /></div>

`composer require phpmussel/phpmailer`

<div dir="rtl">phpMussel کو کسی بھی چیز کی نشاندہی کرنے کے قابل بنانے کے لیے، آپ کو دستخط انسٹال کرنے ہوں گے۔ اس کے لیے کوئی خاص پیکیج موجود نہیں۔ دستخط انسٹال کرنے کے لیے، اس دستاویز کا اگلا حصہ دیکھیں۔<br /><br /></div>

<div dir="rtl">متبادل کے طور پر، اگر آپ Composer استعمال نہیں کرنا چاہتے، تو آپ تیار شدہ ZIP فائلیں یہاں سے ڈاؤن لوڈ کر سکتے ہیں:<br /><br /></div>

https://github.com/phpMussel/Examples

<div dir="rtl">تیار شدہ ZIP فائلوں میں مذکورہ بالا تمام انحصار شامل ہیں، نیز تمام معیاری phpMussel دستخط فائلیں، اور ساتھ ہی phpMussel استعمال کرنے کی کچھ مثالیں بھی۔<br /><br /></div>

#### <div dir="rtl"><a name="INSTALLING_SIGNATURES"></a>۲.۱ دستخط انسٹال کرنا</div>

<div dir="rtl">phpMussel کو مخصوص خطرات کی نشاندہی کرنے کے لیے دستخط درکار ہیں۔ دستخط انسٹال کرنے کے 2 بنیادی طریقے ہیں:<br /><br /></div>

<div dir="rtl"><ul>
 <li>۱. "SigTool" کا استعمال کرتے ہوئے دستخط پیدا کریں اور دستی طور پر انسٹال کریں.</li>
 <li>۲. <code dir="ltr">"phpMussel/Signatures"</code> یا <code dir="ltr">"phpMussel/Examples"</code> سے دستخط ڈاؤن لوڈ کریں اور دستی طور پر انسٹال کریں.</li>
</ul></div>

##### <div dir="rtl">۲.۱.۰ "SigTool" کا استعمال کرتے ہوئے دستخط پیدا کریں اور دستی طور پر انسٹال کریں</div>

<div dir="rtl">دیکھیں: <a href="https://github.com/phpMussel/SigTool#documentation">SigTool دستاویزات</a>.<br /><br /></div>

<div dir="rtl">یہ بھی نوٹ کریں: SigTool صرف ClamAV کے دستخطوں پر کارروائی کرتا ہے۔ دوسرے ذرائع سے دستخط حاصل کرنے کے لیے (مثلاً وہ جو خاص طور پر phpMussel کے لیے لکھے گئے ہیں، یا وہ جو phpMussel کی جانچ کی فائلوں کی نشاندہی کے لیے درکار ہیں)، اس طریقے کو یہاں بیان کردہ دیگر طریقوں میں سے کسی ایک کے ذریعے مکمل کرنا ہوگا۔<br /><br /></div>

##### <div dir="rtl">۲.۱.۱ <code dir="ltr">"phpMussel/Signatures"</code> یا <code dir="ltr">"phpMussel/Examples"</code> سے دستخط ڈاؤن لوڈ کریں اور دستی طور پر انسٹال کریں</div>

<div dir="rtl">سب سے پہلے، <a dir="ltr" href="https://github.com/phpMussel/Signatures">phpMussel/Signatures</a> پر جائیں۔ یہ ذخیرہ مختلف GZ کمپریسڈ دستخط فائلوں پر مشتمل ہے۔ مطلوبہ فائلیں ڈاؤن لوڈ کریں، انہیں کھولیں، اور انہیں اپنی تنصیب کی دستخط ڈائریکٹری میں کاپی کریں۔<br /><br /></div>

<div dir="rtl">متبادل کے طور پر، <a dir="ltr" href="https://github.com/phpMussel/Examples">phpMussel/Examples</a> سے تازہ ترین ZIP ڈاؤن لوڈ کریں۔ پھر آپ اس آرکائیو سے دستخط اپنی تنصیب میں کاپی کر سکتے ہیں۔<br /><br /></div>

---


### <div dir="rtl">۳. <a name="SECTION3"></a>استعمال کا طریقہ</div>

#### <div dir="rtl">۳.۰ PHPMUSSEL کی کنفیگریشن</div>

<div dir="rtl">phpMussel انسٹال کرنے کے بعد، آپ کو اسے کنفیگر کرنے کے لیے ایک کنفیگریشن فائل درکار ہوگی۔ phpMussel کی کنفیگریشن فائلیں INI یا YML فارمیٹ میں ہو سکتی ہیں۔ اگر آپ مثالی ZIP فائلوں میں سے کسی ایک سے کام کر رہے ہیں تو آپ کے پاس پہلے سے دو نمونہ کنفیگریشن فائلیں موجود ہوں گی، <code dir="ltr">phpmussel.ini</code> اور <code dir="ltr">phpmussel.yml</code>؛ اگر چاہیں تو ان میں سے کسی ایک کو استعمال کر سکتے ہیں۔ اگر آپ مثالی ZIP میں سے کام نہیں کر رہے تو آپ کو ایک نئی فائل بنانا ہوگی۔<br /><br /></div>

<div dir="rtl">اگر آپ phpMussel کی ڈیفالٹ کنفیگریشن سے مطمئن ہیں اور کچھ تبدیل نہیں کرنا چاہتے، تو آپ ایک خالی فائل کو اپنی کنفیگریشن فائل کے طور پر استعمال کر سکتے ہیں۔ جو کچھ آپ کی کنفیگریشن فائل میں کنفیگر نہیں کیا جاتا، وہ اپنی ڈیفالٹ قدر استعمال کرے گا؛ لہٰذا آپ کو کوئی چیز صرف اسی صورت میں واضح طور پر کنفیگر کرنی ہے جب آپ اسے ڈیفالٹ سے مختلف چاہتے ہیں (یعنی خالی کنفیگریشن فائل کی وجہ سے phpMussel اپنی تمام ڈیفالٹ کنفیگریشن استعمال کرے گا)۔<br /><br /></div>

<div dir="rtl">اگر آپ phpMussel کا فرنٹ اینڈ استعمال کرنا چاہتے ہیں تو آپ فرنٹ اینڈ کے کنفیگریشن صفحے سے سب کچھ کنفیگر کر سکتے ہیں۔ تاہم، v3 سے، فرنٹ اینڈ کے لاگ ان کی تفصیلات آپ کی کنفیگریشن فائل میں محفوظ ہوتی ہیں، اس لیے فرنٹ اینڈ میں لاگ ان کرنے کے لیے کم از کم آپ کو لاگ ان کرنے کے لیے ایک اکاؤنٹ کنفیگر کرنا ہوگا، اور پھر وہاں سے آپ لاگ ان کر کے باقی سب کچھ کنفیگر کرنے کے لیے فرنٹ اینڈ کا کنفیگریشن صفحہ استعمال کر سکیں گے۔<br /><br /></div>

<div dir="rtl">نیچے دیے گئے اقتباسات فرنٹ اینڈ میں ایک نیا اکاؤنٹ شامل کریں گے، جس کا صارف نام "admin" اور پاس ورڈ "password" ہوگا۔<br /><br /></div>

<div dir="rtl">INI فائلوں کے لیے:<br /><br /></div>

```INI
[user.admin]
password='$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK'
permissions='1'
```

<div dir="rtl">YML فائلوں کے لیے:<br /><br /></div>

```YAML
user.admin:
 password: "$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK"
 permissions: 1
```

<div dir="rtl">آپ اپنی کنفیگریشن فائل کا نام جو چاہیں رکھ سکتے ہیں (بشرطیکہ آپ اس کا ایکسٹینشن برقرار رکھیں، تاکہ phpMussel جان سکے کہ کون سا فارمیٹ استعمال ہو رہا ہے)، اور آپ اسے جہاں چاہیں محفوظ کر سکتے ہیں۔ آپ لوڈر بناتے وقت اس کا راستہ فراہم کر کے phpMussel کو بتا سکتے ہیں کہ آپ کی کنفیگریشن فائل کہاں ہے۔ اگر کوئی راستہ فراہم نہ کیا جائے تو phpMussel اسے vendor ڈائریکٹری کے والدین (parent) فولڈر میں تلاش کرنے کی کوشش کرے گا۔<br /><br /></div>

<div dir="rtl">کچھ ماحولیات میں، مثلاً Apache، آپ اپنی کنفیگریشن فائل کو چھپانے اور عوامی رسائی سے روکنے کے لیے اس کے نام کے شروع میں ایک نقطہ (.) بھی لگا سکتے ہیں۔<br /><br /></div>

<div dir="rtl">phpMussel کے لیے دستیاب مختلف کنفیگریشن ہدایات کے بارے میں مزید معلومات کے لیے اس دستاویز کا کنفیگریشن والا حصہ دیکھیں۔<br /><br /></div>

#### <div dir="rtl">۳.۱ PHPMUSSEL CORE</div>

<div dir="rtl">اس سے قطع نظر کہ آپ phpMussel کو کیسے استعمال کرنا چاہتے ہیں، تقریباً ہر عمل درآمد میں کم از کم کچھ ایسا ضرور ہوگا:<br /><br /></div>

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);
```

<div dir="rtl">جیسا کہ ان کلاسوں کے نام سے ظاہر ہے، لوڈر phpMussel استعمال کرنے کی بنیادی ضروریات تیار کرنے کا ذمہ دار ہے، اور اسکینر تمام بنیادی اسکیننگ فعالیت کا ذمہ دار ہے۔<br /><br /></div>

<div dir="rtl">لوڈر کا کنسٹرکٹر پانچ پیرامیٹرز قبول کرتا ہے، جو تمام اختیاری ہیں۔<br /><br /></div>

```PHP
public function __construct(
    string $ConfigurationPath = '',
    string $CachePath = '',
    string $QuarantinePath = '',
    string $SignaturesPath = '',
    string $VendorPath = ''
)
```

<div dir="rtl">پہلا پیرامیٹر آپ کی کنفیگریشن فائل کا مکمل راستہ ہے۔ جب اسے خالی چھوڑ دیا جائے تو phpMussel <code dir="ltr">phpmussel.ini</code> یا <code dir="ltr">phpmussel.yml</code> نامی کنفیگریشن فائل کو vendor ڈائریکٹری کے والدین فولڈر میں تلاش کرے گا۔<br /><br /></div>

<div dir="rtl">دوسرا پیرامیٹر ایک ڈائریکٹری کا راستہ ہے جسے آپ phpMussel کو عارضی اسٹوریج کے لیے استعمال کرنے کی اجازت دیتے ہیں۔ جب اسے خالی چھوڑ دیا جائے تو phpMussel vendor ڈائریکٹری کے والدین فولڈر میں <code dir="ltr">phpmussel-cache</code> نامی ایک نئی ڈائریکٹری بنانے کی کوشش کرے گا۔ اگر آپ یہ راستہ خود بتانا چاہتے ہیں تو بہتر ہے کہ ایک خالی ڈائریکٹری منتخب کریں، تاکہ اس ڈائریکٹری میں موجود دیگر ڈیٹا ضائع نہ ہو۔<br /><br /></div>

<div dir="rtl">تیسرا پیرامیٹر ایک ڈائریکٹری کا راستہ ہے جسے آپ phpMussel کو قرنطینہ کے لیے استعمال کرنے کی اجازت دیتے ہیں۔ جب اسے خالی چھوڑ دیا جائے تو phpMussel vendor ڈائریکٹری کے والدین فولڈر میں <code dir="ltr">phpmussel-quarantine</code> نامی ایک نئی ڈائریکٹری بنانے کی کوشش کرے گا۔ اگر آپ یہ راستہ خود بتانا چاہتے ہیں تو بہتر ہے کہ ایک خالی ڈائریکٹری منتخب کریں، تاکہ اس ڈائریکٹری میں موجود دیگر ڈیٹا ضائع نہ ہو۔ میں سختی سے سفارش کرتا ہوں کہ قرنطینہ کے لیے استعمال ہونے والی ڈائریکٹری تک عوامی رسائی کو روکیں۔<br /><br /></div>

<div dir="rtl">چوتھا پیرامیٹر اس ڈائریکٹری کا راستہ ہے جس میں phpMussel کے دستخط فائلیں موجود ہیں۔ جب اسے خالی چھوڑ دیا جائے تو phpMussel دستخط فائلوں کو vendor ڈائریکٹری کے والدین فولڈر میں <code dir="ltr">phpmussel-signatures</code> نامی ڈائریکٹری میں تلاش کرنے کی کوشش کرے گا۔<br /><br /></div>

<div dir="rtl">پانچواں پیرامیٹر آپ کی vendor ڈائریکٹری کا راستہ ہے۔ اسے کبھی بھی کسی اور چیز کی طرف اشارہ نہیں کرنا چاہیے۔ جب اسے خالی چھوڑ دیا جائے تو phpMussel خود بخود یہ ڈائریکٹری تلاش کرنے کی کوشش کرے گا۔ یہ پیرامیٹر ان عمل درآمدات کے ساتھ آسانی سے انضمام کے لیے فراہم کیا گیا ہے جن کی ساخت عام Composer پروجیکٹ جیسی نہیں ہوتی۔<br /><br /></div>

<div dir="rtl">اسکینر کا کنسٹرکٹر صرف ایک پیرامیٹر قبول کرتا ہے، جو لازمی ہے: لوڈر آبجیکٹ۔ چونکہ اسے حوالہ (reference) کے ذریعے پاس کیا جاتا ہے، لوڈر کو ایک متغیر میں بنانا ضروری ہے (لوڈر کو براہ راست اسکینر کے پیرامیٹر میں بنانا phpMussel استعمال کرنے کا درست طریقہ نہیں ہے)۔<br /><br /></div>

```PHP
public function __construct(\phpMussel\Core\Loader &$Loader)
```

#### <div dir="rtl">۳.۲ خودکار فائل اپ لوڈ اسکیننگ</div>

<div dir="rtl">اپ لوڈ ہینڈلر بنانے کے لیے:<br /><br /></div>

```PHP
$Web = new \phpMussel\Web\Web($Loader, $Scanner);
```

<div dir="rtl">فائل اپ لوڈز کو اسکین کرنے کے لیے:<br /><br /></div>

```PHP
$Web->scan();
```

<div dir="rtl">اگر آپ چاہیں تو phpMussel اختیاری طور پر اپ لوڈز کے نام درست کرنے کی بھی کوشش کر سکتا ہے:<br /><br /></div>

```PHP
$Web->demojibakefier();
```

<div dir="rtl">ایک مکمل مثال کے طور پر:<br /><br /></div>

```PHP
<?php
// Path to vendor directory.
$Vendor = __DIR__ . DIRECTORY_SEPARATOR . 'vendor';

// Composer's autoloader.
require $Vendor . DIRECTORY_SEPARATOR . 'autoload.php';

$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);
$Web = new \phpMussel\Web\Web($Loader, $Scanner);
$Loader->Events->addHandler('sendMail', new \phpMussel\PHPMailer\Linker($Loader));

// Scans file uploads (execution terminates here if the scan finds anything).
$Web->scan();

// Fixes possible corrupted file upload names (Warning: modifies the content of $_FILES).
$Web->demojibakefier();

// Cleanup.
unset($Web, $Scanner, $Loader);

?><html>
    <form enctype="multipart/form-data" name="upload" action="" method="post">
      <div class="spanner">
        <input type="file" name="upload_test[]" value="" />
        <input type="submit" value="OK" />
      </div>
    </form>
</html>
```

<div dir="rtl"><code dir="ltr">ascii_standard_testfile.txt</code> فائل اپ لوڈ کرنے کی کوشش کی جا رہی ہے (یہ ایک سومی نمونہ ہے جو phpMussel کی جانچ کے واحد مقصد کے لیے فراہم کیا گیا ہے):<br /><br /></div>

![اسکرین شاٹ](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/web-v3.0.0-alpha2.png)

#### <div dir="rtl">۳.۳ CLI موڈ</div>

<div dir="rtl">CLI ہینڈلر بنانے کے لیے:<br /><br /></div>

```PHP
$CLI = new \phpMussel\CLI\CLI($Loader, $Scanner);
```

<div dir="rtl">ایک مکمل مثال کے طور پر:<br /><br /></div>

```PHP
<?php
// Path to vendor directory.
$Vendor = __DIR__ . DIRECTORY_SEPARATOR . 'vendor';

// Composer's autoloader.
require $Vendor . DIRECTORY_SEPARATOR . 'autoload.php';

$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);
$CLI = new \phpMussel\CLI\CLI($Loader, $Scanner);

unset($CLI, $Scanner, $Loader);
```

<div dir="rtl">اسکرین شاٹ:<br /><br /></div>

![اسکرین شاٹ](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/cli-v3.5.0.png)

#### <div dir="rtl">۳.۴ فرنٹ اینڈ</div>

<div dir="rtl">فرنٹ اینڈ بنانے کے لیے:<br /><br /></div>

```PHP
$FrontEnd = new \phpMussel\FrontEnd\FrontEnd($Loader, $Scanner);
```

<div dir="rtl">ایک مکمل مثال کے طور پر:<br /><br /></div>

```PHP
<?php
// Path to vendor directory.
$Vendor = __DIR__ . DIRECTORY_SEPARATOR . 'vendor';

// Composer's autoloader.
require $Vendor . DIRECTORY_SEPARATOR . 'autoload.php';

$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);
$FrontEnd = new \phpMussel\FrontEnd\FrontEnd($Loader, $Scanner);
$Web = new \phpMussel\Web\Web($Loader, $Scanner);
$Loader->Events->addHandler('sendMail', new \phpMussel\PHPMailer\Linker($Loader));

// Scans file uploads (execution terminates here if the scan finds anything).
$Web->scan();

// Fixes possible corrupted file upload names (Warning: modifies the content of $_FILES).
$Web->demojibakefier();

// Load the front-end.
$FrontEnd->view();

// Cleanup.
unset($Web, $FrontEnd, $Scanner, $Loader);
```

<div dir="rtl">اسکرین شاٹ:<br /><br /></div>

![اسکرین شاٹ](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/frontend-v3.4.0.png)

#### <div dir="rtl">۳.۵ اسکینر API</div>

<div dir="rtl">اگر آپ چاہیں تو phpMussel کے اسکینر API کو دیگر پروگراموں اور اسکرپٹس میں بھی استعمال کر سکتے ہیں۔<br /><br /></div>

<div dir="rtl">ایک مکمل مثال کے طور پر:<br /><br /></div>

```PHP
// Path to vendor directory.
$Vendor = __DIR__ . DIRECTORY_SEPARATOR . 'vendor';

// Composer's autoloader.
require $Vendor . DIRECTORY_SEPARATOR . 'autoload.php';

// Location of the test files.
$Samples = sprintf($Vendor . '%1$sphpmussel%1$score%1$stests%1$s_support%1$ssamples', DIRECTORY_SEPARATOR);

$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);
$Loader->Events->addHandler('sendMail', new \phpMussel\PHPMailer\Linker($Loader));

// Execute the scan.
$Results = $Scanner->scan($Samples);

// Cleanup.
unset($Scanner, $Loader);

var_dump($Results);
```

<div dir="rtl">اس مثال میں قابلِ توجہ اہم چیز <code dir="ltr">scan()</code> طریقہ ہے۔ <code dir="ltr">scan()</code> طریقہ دو پیرامیٹرز قبول کرتا ہے:<br /><br /></div>

```PHP
public function scan(mixed $Files, int $Format = 0): mixed
```

<div dir="rtl">پہلا پیرامیٹر ایک سٹرنگ یا ایک صف (array) ہو سکتا ہے، اور یہ اسکینر کو بتاتا ہے کہ اسے کیا اسکین کرنا ہے۔ یہ ایک سٹرنگ ہو سکتی ہے جو کسی مخصوص فائل یا ڈائریکٹری کی طرف اشارہ کرتی ہے، یا سٹرنگز کی ایک صف جو متعدد فائلوں اور ڈائریکٹریوں کی وضاحت کرتی ہے۔<br /><br /></div>

<div dir="rtl">جب یہ سٹرنگ ہو تو یہ اس جگہ کی طرف اشارہ کرتی ہے جہاں ڈیٹا موجود ہے۔ جب یہ صف ہو تو صف کی چابیاں اسکین کیے جانے والے آئٹمز کے اصل ناموں کی نشاندہی کرتی ہیں، اور قدریں اس جگہ کی طرف اشارہ کرتی ہیں جہاں ڈیٹا موجود ہے۔<br /><br /></div>

<div dir="rtl">دوسرا پیرامیٹر ایک عدد ہے، اور یہ اسکینر کو بتاتا ہے کہ اسے اسکین کے نتائج کیسے واپس کرنے ہیں۔<br /><br /></div>

<div dir="rtl">1 کی وضاحت کریں تاکہ اسکین کے نتائج ہر اسکین کیے گئے آئٹم کے لیے ایک صف کے طور پر واپس ہوں، اور ہر نتیجہ ایک عدد کی صورت میں ہو۔<br /><br /></div>

<div dir="rtl">ان اعداد کے معنی درج ذیل ہیں:<br /><br /></div>

نتائج | تفصیل
--:|--:
-5 | <div dir="rtl">اشارہ کرتا ہے کہ اسکین دیگر وجوہات کی بنا پر مکمل نہیں ہو سکا.۔</div>
-4 | <div dir="rtl">اس بات کی نشان دہی کرتا ہے کہ خفیہ کاری کی وجہ سے ڈیٹا کو اسکین نہیں کیا جاسکا.۔</div>
-3 | <div dir="rtl">اشارہ کرتا ہے کہ دستخط فائلوں کے ساتھ مسائل پیش آئے۔</div>
-2 | <div dir="rtl">اشارہ کرتا ہے کہ اسکین کے دوران خراب ڈیٹا کا پتہ چلا تھا اور اس طرح اسکین مکمل ہونے میں ناکام رہا تھا.۔</div>
-1 | <div dir="rtl">اس بات کی نشان دہی کرتا ہے کہ PHP کی طرف سے اسکین پر عمل درآمد کے لیے درکار توسیعات غائب تھیں اور اس طرح یہ اسکین مکمل ہونے میں ناکام رہا.۔</div>
0 | <div dir="rtl">اشارہ کرتا ہے کہ اسکین کا ہدف موجود نہیں ہے اور اس طرح اسکین کرنے کے لیے کچھ نہیں تھا.۔</div>
1 | <div dir="rtl">اشارہ کرتا ہے کہ ہدف کو کامیابی کے ساتھ اسکین کیا گیا تھا اور کسی قسم کی پریشانی کا پتہ نہیں چل سکا تھا.۔</div>
2 | <div dir="rtl">اشارہ کرتا ہے کہ ہدف کو کامیابی کے ساتھ اسکین کیا گیا تھا اور مسائل کا پتہ چلا تھا.۔</div>

<div dir="rtl">2 کی وضاحت کریں تاکہ اسکین کے نتائج بولین کے طور پر واپس ہوں۔<br /><br /></div>

نتائج | تفصیل
:-:|:--
`true` | <div dir="rtl">دشواریوں کا پتہ چلا (اسکین کا ہدف خراب/خطرناک ہے).۔</div>
`false` | <div dir="rtl">دشواریوں کا پتہ نہیں چل سکا (اسکین کا ہدف شاید محفوظ ہے).۔</div>

<div dir="rtl">3 کی وضاحت کریں تاکہ اسکین کے نتائج ہر اسکین کیے گئے آئٹم کے لیے ایک صف کے طور پر واپس ہوں، اور ہر نتیجہ انسانی پڑھنے کے قابل متن کی صورت میں ہو۔<br /><br /></div>

<div dir="rtl">مثال پیداوار:<br /><br /></div>

```
array(3) {
  ["dcacac499064454218823fbabff7e09b5b011c0c877ee6f215f35bffb195b6e9:654:ascii_standard_testfile.txt"]=>
  string(73) "Detected phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)!"
  ["c845b950f38399ae7fe4b3107cab5b46ac7c3e184dddfec97d4d164c00cb584a:491:coex_testfile.rtf"]=>
  string(53) "Detected phpMussel-Testfile.CoEx (coex_testfile.rtf)!"
  ["d45d5d9df433aefeacaece6162b835e6474d6fcb707d24971322ec429707c58f:185:encrypted.zip"]=>
  string(105) "Detected encrypted archive or container; Encrypted archives and containers not permitted (encrypted.zip)!"
}
```

<div dir="rtl">4 کی وضاحت کریں تاکہ اسکین کے نتائج انسانی پڑھنے کے قابل متن کی ایک سٹرنگ کے طور پر واپس ہوں (3 جیسے، لیکن یکجا)۔<br /><br /></div>

<div dir="rtl">مثال پیداوار:<br /><br /></div>

```
Detected phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)! Detected phpMussel-Testfile.CoEx (coex_testfile.rtf)! Detected encrypted archive or container; Encrypted archives and containers not permitted (encrypted.zip)!
```

<div dir="rtl">کوئی بھی دوسری قدر بتائیں تاکہ فارمیٹ شدہ متن واپس ہو (جیسا کہ CLI استعمال کرتے وقت اسکین کے نتائج نظر آتے ہیں)۔<br /><br /></div>

<div dir="rtl">مثال پیداوار:<br /><br /></div>

```
string(1826) "Fri, 17 Jul 2020 18:50:47 +0800 Started.
─→ Checking "ascii_standard_testfile.txt".
──→ Detected phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)!
─→ Checking "coex_testfile.rtf".
──→ Detected phpMussel-Testfile.CoEx (coex_testfile.rtf)!
─→ Checking "encrypted.zip".
──→ Detected encrypted archive or container; Encrypted archives and containers not permitted (encrypted.zip)!
─→ Checking "exe_standard_testfile.exe".
──→ Filetype blacklisted (exe_standard_testfile.exe)!
─→ Checking "general_standard_testfile.txt".
──→ Detected phpMussel-Testfile.General.Standard (general_standard_testfile.txt)!
─→ Checking "graphics_standard_testfile.gif".
──→ Detected phpMussel-Testfile.Graphics.Standard (graphics_standard_testfile.gif)!
─→ Checking "hash_testfile_md5.txt".
──→ Detected phpMussel-Testfile.HASH.MD5 (hash_testfile_md5.txt)!
─→ Checking "hash_testfile_sha1.txt".
──→ Detected phpMussel-Testfile.HASH.SHA1 (hash_testfile_sha1.txt)!
─→ Checking "hash_testfile_sha256.txt".
──→ Detected phpMussel-Testfile.HASH.SHA256 (hash_testfile_sha256.txt)!
─→ Checking "hello.txt".
──→ No problems found.
─→ Checking "html_standard_testfile.html".
──→ Detected phpMussel-Testfile.HTML.Standard (html_standard_testfile.html)!
─→ Checking "ole_testfile.ole".
────→ Detected phpMussel-Testfile.OLE.Standard (ole_testfile.bin)!
─→ Checking "pdf_standard_testfile.pdf".
──→ Detected phpMussel-Testfile.PDF.Standard (pdf_standard_testfile.pdf)!
─→ Checking "pe_sectional_testfile.exe".
──→ Filetype blacklisted (pe_sectional_testfile.exe)!
─→ Checking "swf_standard_testfile.swf".
──→ Detected phpMussel-Testfile.SWF.Standard (swf_standard_testfile.swf)!
Fri, 17 Jul 2020 18:50:50 +0800 Finished.
"
```

##### <div dir="rtl">جزوی اسکین</div>

<div dir="rtl">بعض اوقات، phpMussel وہ سب کچھ اسکین نہیں کر سکتا جو ایک ہدف میں شامل ہے۔ یہ اس وقت ہو سکتا ہے جب ہدف <code dir="ltr">scannable_threshold</code> سے بڑا ہو، جب کسی کمپریسڈ فائل یا آرکائیو کا مواد ان حدود میں سے کسی ایک پر کاٹ دیا جائے جو اسے کھولتے وقت لاگو ہوتی ہیں (جیسے <code dir="ltr">max_decompressed_entry_size</code> اور <code dir="ltr">max_decompressed_total_size</code>)، یا جب کوئی آرکائیو یا دستاویز خفیہ کردہ ہو اور <code dir="ltr">block_encrypted_archives</code> غیر فعال ہو۔ ایسے معاملات میں، ہدف مسدود نہیں کیا جاتا، اور جو کچھ اسکین ہو سکا اسے بلا مسئلہ بتایا جاتا ہے۔ "کوئی مسئلہ نہیں ملا" اور "کوئی مسئلہ نہیں ملا، لیکن ہر چیز کی جانچ نہیں ہو سکی" کے درمیان فرق بتانے کے لیے، اسکینر ایسے اہداف کا ریکارڈ رکھتا ہے:<br /><br /></div>

<div dir="rtl"><ul>
 <li><code dir="ltr">$Scanner->wasPartial()</code> اس وقت <code dir="ltr">true</code> واپس کرتا ہے جب حالیہ اسکین میں کوئی بھی ہدف صرف جزوی طور پر اسکین ہو سکا ہو۔</li>
 <li><code dir="ltr">$Loader->ScanResultsPartial</code> ان اہداف کی ایک صف ہے جو صرف جزوی طور پر اسکین کیے گئے۔ اس کی کنجیاں اہداف کے نام ہیں (جیسا کہ اسکین نتائج میں استعمال ہوتے ہیں)، اور اس کی اقدار وجوہات کی صفیں ہیں: <code dir="ltr">scannable_threshold</code> (اسکین کے قابل ڈیٹا کی حدِ حجم)، <code dir="ltr">decompression_limit</code> (ڈی کمپریشن کاٹ دی گئی)، <code dir="ltr">archive_limit</code> (آرکائیو کا مواد کاٹ دیا گیا) یا <code dir="ltr">encrypted</code> (مواد خفیہ کردہ تھا)۔</li>
 <li>بلا مسئلہ اہداف کے لیے واپس کیا گیا فارمیٹ شدہ متن (مثلاً CLI موڈ استعمال کرتے وقت آؤٹ پٹ) "No problems found." کے بجائے "No problems found, but the scan was only partial." کہتا ہے۔</li>
</ul></div>

<div dir="rtl">دیگر واپسی فارمیٹس (عددیں، بولین اقدار، اور بغیر فارمیٹنگ کا متن) متاثر نہیں ہوتے۔<br /><br /></div>

<div dir="rtl">بھی دیکھو: <a href="#user-content-SCAN_DEBUGGING">اسکین کیے جانے والے فائلوں کے بارے میں تفصیلات تک کیسے رسائی حاصل کریں؟</a><br /><br /></div>

#### <div dir="rtl">۳.۶ 2FA (دو عنصر کی تصدیق)<br /><br /></div>

<div dir="rtl">دو عنصر کی تصدیق ("2FA") کو فعال کرنا فرنٹ اینڈ کو مزید محفوظ بنا سکتا ہے۔ جب کسی ایسے اکاؤنٹ میں لاگ ان کیا جاتا ہے جس میں 2FA فعال ہو تو اس اکاؤنٹ سے منسلک ای میل پتے پر ایک ای میل بھیجی جاتی ہے۔ اس ای میل میں "2FA کوڈ" ہوتا ہے، جسے صارف کو اس اکاؤنٹ سے لاگ ان کرنے کے لیے اپنے صارف نام اور پاس ورڈ کے علاوہ درج کرنا ہوگا۔ اس کا مطلب یہ ہے کہ اکاؤنٹ کا پاس ورڈ حاصل کر لینا کسی ہیکر یا ممکنہ حملہ آور کے لیے اس اکاؤنٹ میں لاگ ان کرنے کے لیے کافی نہیں ہوگا، کیونکہ انہیں سیشن سے منسلک 2FA کوڈ وصول کرنے اور استعمال کرنے کے لیے اس اکاؤنٹ سے منسلک ای میل پتے تک بھی رسائی درکار ہوگی۔ اس طرح فرنٹ اینڈ مزید محفوظ ہو جاتا ہے۔<br /><br /></div>

<div dir="rtl">PHPMailer انسٹال کرنے کے بعد، آپ کو phpMussel کے کنفیگریشن صفحے یا کنفیگریشن فائل کے ذریعے PHPMailer کی کنفیگریشن ہدایات بھرنی ہوں گی۔ ان کنفیگریشن ہدایات کے بارے میں مزید معلومات اس دستاویز کے کنفیگریشن والے حصے میں شامل ہیں۔ PHPMailer کی کنفیگریشن ہدایات بھرنے کے بعد، <code dir="ltr">enable_two_factor</code> کو <code dir="ltr">true</code> پر سیٹ کریں۔ اب دو عنصر کی تصدیق فعال ہو جائے گی۔<br /><br /></div>

<div dir="rtl">اگلا، آپ کو اکاؤنٹ کے ساتھ ایک ای میل پتہ منسلک کرنا ہوگا، تاکہ phpMussel جان سکے کہ اس اکاؤنٹ سے لاگ ان کرتے وقت 2FA کوڈ کہاں بھیجنا ہے۔ ایسا کرنے کے لیے، اکاؤنٹ کے صارف نام کے طور پر ای میل پتہ استعمال کریں (مثلاً <code dir="ltr">foo@bar.tld</code>)، یا صارف نام کے حصے کے طور پر ای میل پتہ شامل کریں جیسا کہ عام طور پر ای میل بھیجتے وقت ہوتا ہے (مثلاً <code dir="ltr">Foo Bar &lt;foo@bar.tld&gt;</code>)۔<br /><br /></div>

---


### <div dir="rtl">۴. <a name="SECTION4"></a>PHPMUSSEL میں توسیع</div>

<div dir="rtl">phpMussel کو وسعت پذیری کے پیش نظر ڈیزائن کیا گیا ہے۔ phpMussel تنظیم کے کسی بھی ذخیرے کے لیے پل ریکویسٹ، اور عمومی طور پر <a href="https://github.com/phpMussel/.github/blob/master/CONTRIBUTING.md">تعاون</a>، ہمیشہ خوش آمدید ہیں۔ تاہم، اگر آپ کو phpMussel میں ایسی تبدیلیاں یا توسیعات درکار ہوں جو ان مخصوص ذخیروں میں واپس شامل کرنے کے لیے موزوں نہ ہوں، تو یہ ممکن ہے (مثلاً، وہ تبدیلیاں یا توسیعات جو آپ کے مخصوص عمل درآمد کے لیے مخصوص ہوں، اور آپ کی تنظیم میں رازداری یا خفیہ کاری کی ضروریات کی وجہ سے شائع نہ کی جا سکیں، یا جنہیں ان کے اپنے ذخیرے میں شائع کرنا بہتر ہو، جیسے پلگ انز اور نئے Composer پیکیجز کے لیے جنہیں phpMussel درکار ہوتا ہے)۔<br /><br /></div>

<div dir="rtl">v3 سے، phpMussel کی تمام فعالیت کلاسوں کی صورت میں موجود ہے، جس کا مطلب یہ ہے کہ کچھ معاملات میں، PHP کی فراہم کردہ <a href="https://www.php.net/manual/en/language.oop5.inheritance.php" hreflang="en-US">آبجیکٹ وراثت</a> کے میکانزم phpMussel کو بڑھانے کا ایک آسان اور موزوں طریقہ ہو سکتے ہیں۔<br /><br /></div>

<div dir="rtl">phpMussel توسیع کے لیے اپنے میکانزم بھی فراہم کرتا ہے۔ v3 سے پہلے، ترجیحی میکانزم phpMussel کا مربوط پلگ ان سسٹم تھا۔ v3 سے، ترجیحی میکانزم ایونٹ آرکسٹریٹر ہے۔<br /><br /></div>

<div dir="rtl">phpMussel کو بڑھانے اور نئے پلگ انز لکھنے کے لیے بوائلر پلیٹ کوڈ عوامی طور پر <a href="https://github.com/phpMussel/plugin-boilerplates" hreflang="en-AU">بوائلر پلیٹ ذخیرے</a> میں دستیاب ہے۔ <a href="https://github.com/phpMussel/plugin-boilerplates/tree/master/boilerplate-v3#currently-supported-events" hreflang="en-AU">فی الحال معاون تمام ایونٹس</a> کی فہرست اور بوائلر پلیٹ کوڈ استعمال کرنے کے بارے میں مزید تفصیلی ہدایات بھی شامل ہیں۔<br /><br /></div>

<div dir="rtl">آپ دیکھیں گے کہ v3 بوائلر پلیٹ کوڈ کی ساخت phpMussel تنظیم کے مختلف phpMussel v3 ذخیروں کی ساخت سے بالکل ملتی جلتی ہے۔ یہ کوئی اتفاق نہیں ہے۔ جب بھی ممکن ہو، میں توسیع کے لیے v3 بوائلر پلیٹ کوڈ استعمال کرنے اور خود phpMussel v3 جیسے ڈیزائن اصولوں کو اپنانے کی سفارش کروں گا۔ اگر آپ اپنی نئی توسیع یا پلگ ان شائع کرنے کا انتخاب کریں تو آپ اس کے لیے Composer کی معاونت شامل کر سکتے ہیں، اور پھر نظریاتی طور پر دوسروں کے لیے یہ ممکن ہوگا کہ وہ آپ کی توسیع یا پلگ ان کو بالکل اسی طرح استعمال کریں جس طرح خود phpMussel v3 کو استعمال کرتے ہیں، یعنی اسے اپنی دیگر Composer انحصار کے ساتھ شامل کر کے اور اپنے عمل درآمد میں ضروری ایونٹ ہینڈلرز لاگو کر کے۔ (یقیناً، اپنی اشاعت کے ساتھ ہدایات شامل کرنا نہ بھولیں، تاکہ دوسروں کو ممکنہ ضروری ایونٹ ہینڈلرز اور درست تنصیب و استعمال کے لیے درکار دیگر معلومات کا علم ہو سکے۔)<br /><br /></div>

---


### <div dir="rtl">۵. <a name="SECTION5"></a>کنفیگریشن کے اختیارات</div>

<div dir="rtl">ذیل میں phpMussel کے ذریعہ قبول کردہ تشکیلاتی ہدایت کی ایک فہرست ہے، نیز ان کے مقصد اور کام کی تفصیل.<br /><br /></div>

```
کنفگریشن (v3)
│
├───core
│       scan_log [string]
│       scan_log_serialized [string]
│       error_log [string]
│       outbound_request_log [string]
│       truncate [string]
│       log_rotation_limit [int]
│       log_rotation_action [string]
│       timezone [string]
│       time_offset [int]
│       time_format [string]
│       ipaddr [string]
│       delete_on_sight [bool]
│       lang [string]
│       lang_override [bool]
│       scan_cache_expiry [int]
│       maintenance_mode [bool]
│       statistics [bool]
│       hide_version [bool]
│       disabled_channels [string]
│       request_proxy [string]
│       request_proxyauth [string]
│       default_timeout [int]
├───signatures
│       active [string]
│       fail_silently [bool]
│       fail_extensions_silently [bool]
│       detect_adware [bool]
│       detect_joke_hoax [bool]
│       detect_pua_pup [bool]
│       detect_packer_packed [bool]
│       detect_shell [bool]
│       detect_deface [bool]
│       detect_encryption [bool]
│       heuristic_threshold [int]
├───files
│       filesize_limit [string]
│       filesize_response [bool]
│       filetype_whitelist [string]
│       filetype_blacklist [string]
│       filetype_greylist [string]
│       check_archives [bool]
│       filesize_archives [bool]
│       filetype_archives [bool]
│       max_recursion [int]
│       block_encrypted_archives [bool]
│       max_files_in_archives [int]
│       max_decompressed_entry_size [string]
│       max_decompressed_total_size [string]
│       chameleon_from_php [bool]
│       can_contain_php_file_extensions [string]
│       chameleon_from_exe [bool]
│       chameleon_to_archive [bool]
│       chameleon_to_doc [bool]
│       chameleon_to_img [bool]
│       chameleon_to_pdf [bool]
│       archive_file_extensions [string]
│       block_control_characters [bool]
│       corrupted_exe [bool]
│       decode_threshold [string]
│       scannable_threshold [string]
│       allow_leading_trailing_dots [bool]
│       block_macros [bool]
│       only_allow_images [bool]
│       entropy_limit [float]
│       entropy_filesize_limit [string]
├───quarantine
│       quarantine_key [string]
│       quarantine_max_filesize [string]
│       quarantine_max_usage [string]
│       quarantine_max_files [int]
├───virustotal
│       vt_public_api_key [string]
│       vt_suspicion_level [int]
│       vt_weighting [int]
│       vt_quota_rate [int]
│       vt_quota_time [int]
├───urlscanner
│       google_api_key [string]
│       maximum_api_lookups [int]
│       maximum_api_lookups_response [bool]
│       cache_time [int]
├───legal
│       pseudonymise_ip_addresses [bool]
│       privacy_policy [string]
├───supplementary_cache_options
│       prefix [string]
│       enable_apcu [bool]
│       enable_memcached [bool]
│       enable_redis [bool]
│       enable_pdo [bool]
│       memcached_host [string]
│       memcached_port [int]
│       redis_host [string]
│       redis_port [int]
│       redis_timeout [float]
│       redis_database_number [int]
│       pdo_dsn [string]
│       pdo_username [string]
│       pdo_password [string]
├───frontend
│       frontend_log [string]
│       max_login_attempts [int]
│       numbers [string]
│       default_algo [string]
│       theme [string]
│       theme_mode [string]
│       magnification [float]
│       custom_header [string]
│       custom_footer [string]
├───web
│       uploads_log [string]
│       forbid_on_block [bool]
│       unsupported_media_type_header [bool]
│       max_uploads [int]
│       ignore_upload_errors [bool]
│       theme [string]
│       theme_mode [string]
│       magnification [float]
│       custom_header [string]
│       custom_footer [string]
└───phpmailer
        event_log [string]
        enable_two_factor [bool]
        enable_notifications [string]
        skip_auth_process [bool]
        host [string]
        port [int]
        smtp_secure [string]
        smtp_auth [bool]
        username [string]
        password [string]
        set_from_address [string]
        set_from_name [string]
        add_reply_to_address [string]
        add_reply_to_name [string]
```

#### <div dir="rtl">"core" (قسم)<br /></div>
<div dir="rtl">عام کنفگریشنات (کنفیگریشن جس کا تعلق دوسری قسموں سے نہیں ہے).<br /><br /></div>

##### <div dir="rtl">"scan_log" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>فائل کا نام مسل تمام سکیننگ نتائج کے لاگ ان کرنے کے لیے. ایک فائل کا نام کی وضاحت کریں، یا غیر فعال کرنے کو خالی چھوڑ.</li></ul></div>

مفید مشورہ: آپ ٹائم فارمیٹ پلیس ہولڈرز کا استعمال کرکے لاگ فائلوں کے ناموں کے ساتھ تاریخ/وقت کی معلومات منسلک کرسکتے ہیں. دستیاب وقت کی شکل کے پلیس ہولڈرز <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format"><code dir="ltr">time_format⬅core</code></a> پر دکھائے جاتے ہیں.

##### <div dir="rtl">"scan_log_serialized" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>فائل کا نام مسل تمام سکیننگ کے نتائج کو (سیریلائزڈ فارمیٹ استعمال کرتے ہوئے) لاگ ان کریں. ایک فائل کا نام کی وضاحت کریں، یا غیر فعال کرنے کو خالی چھوڑ.</li></ul></div>

مفید مشورہ: آپ ٹائم فارمیٹ پلیس ہولڈرز کا استعمال کرکے لاگ فائلوں کے ناموں کے ساتھ تاریخ/وقت کی معلومات منسلک کرسکتے ہیں. دستیاب وقت کی شکل کے پلیس ہولڈرز <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format"><code dir="ltr">time_format⬅core</code></a> پر دکھائے جاتے ہیں.

##### <div dir="rtl">"error_log" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>کسی بھی غیر مہلک غلطی کو لاگ کرنے کے لیے ایک فائل. ایک فائل کا نام کی وضاحت کریں، یا غیر فعال کرنے کو خالی چھوڑ.</li></ul></div>

مفید مشورہ: آپ ٹائم فارمیٹ پلیس ہولڈرز کا استعمال کرکے لاگ فائلوں کے ناموں کے ساتھ تاریخ/وقت کی معلومات منسلک کرسکتے ہیں. دستیاب وقت کی شکل کے پلیس ہولڈرز <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format"><code dir="ltr">time_format⬅core</code></a> پر دکھائے جاتے ہیں.

##### <div dir="rtl">"outbound_request_log" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>کسی بھی آؤٹ باؤنڈ درخواستوں کے نتائج کو لاگ کرنے کے لیے ایک فائل. ایک فائل کا نام کی وضاحت کریں، یا غیر فعال کرنے کو خالی چھوڑ.</li></ul></div>

مفید مشورہ: آپ ٹائم فارمیٹ پلیس ہولڈرز کا استعمال کرکے لاگ فائلوں کے ناموں کے ساتھ تاریخ/وقت کی معلومات منسلک کرسکتے ہیں. دستیاب وقت کی شکل کے پلیس ہولڈرز <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format"><code dir="ltr">time_format⬅core</code></a> پر دکھائے جاتے ہیں.

##### <div dir="rtl">"truncate" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>لاگ فائلوں کو کس مقام پر چھوٹا کیا جائے؟ قدر B/KB/MB/GB/TB میں زیادہ سے زیادہ سائز ہے. جب 0KB ہو، تو یہ غیر معینہ مدت تک بڑھ سکتی ہیں (پہلے سے طے شدہ). نوٹ: انفرادی فائلوں پر لاگو ہوتا ہے! فائلوں کے سائز کو اجتماعی طور پر نہیں دیکھا جاتا.</li></ul></div>

##### <div dir="rtl">"log_rotation_limit" <code dir="ltr">[int]</code><br /></div>
<div dir="rtl"><ul><li>لاگ گردش ایک وقت میں موجود لاگ فائلوں کی تعداد کو محدود کرتی ہے. جب نئی لاگ فائلیں بنائی جاتی ہیں، تو اگر لاگ فائلوں کی کل تعداد مخصوص حد سے زیادہ ہو جائے تو مخصوص کارروائی انجام دی جائے گی. آپ یہاں مطلوبہ حد کی وضاحت کر سکتے ہیں. 0 کی قیمت لاگ گرد گردش کو غیر فعال کرے گی.</li></ul></div>

##### <div dir="rtl">"log_rotation_action" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>لاگ گردش ایک وقت میں موجود لاگ فائلوں کی تعداد کو محدود کرتی ہے. جب نئی لاگ فائلیں بنائی جاتی ہیں، تو اگر لاگ فائلوں کی کل تعداد مخصوص حد سے زیادہ ہو جائے تو مخصوص کارروائی انجام دی جائے گی. آپ یہاں مطلوبہ کارروائی کی وضاحت کر سکتے ہیں.</li></ul></div>

```
log_rotation_action
├─Delete ("قدیم ترین لاگ ان کو حذف کریں، جب تک کہ حد تک زیادہ نہیں ہوسکتی ہے.")
└─Archive ("سب سے پہلے آرکائیو، اور پھر سب سے پرانی لاگ ان کو حذف کریں، جب تک کہ حد زیادہ نہیں ہوسکتی.")
```

##### <div dir="rtl">"timezone" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>استعمال کرنے کے لیے ٹائم زون کی وضاحت کرتا ہے (جیسے، Africa/Cairo، America/New_York، Asia/Tokyo، Australia/Perth، Europe/Berlin، Pacific/Guam، وغیرہ). SYSTEM کی وضاحت کریں تاکہ PHP کو آپ کے لیے خود بخود یہ سنبھل سکے.</li></ul></div>

```
timezone
├─SYSTEM ("نظام کو پہلے سے طے شدہ ٹائم زون کا استعمال کریں.")
├─UTC ("UTC")
└─…دیگر
```

##### <div dir="rtl">"time_offset" <code dir="ltr">[int]</code><br /></div>
<div dir="rtl"><ul><li>ٹائم زون منٹ میں آفسیٹ.</li></ul></div>

##### <div dir="rtl">"time_format" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>phpMussel کی طرف سے استعمال کی تاریخوں کا فارم. اضافی اختیارات درخواست پر شامل کیا جا سکتا ہے.</li></ul></div>

```
time_format
├─{Day}, {dd} {Mon} {yyyy} {hh}:{ii}:{ss} {tz} ("{Day}, {dd} {Mon} {yyyy} {hh}:{ii}:{ss} {tz}")
├─{Day}, {dd} {Mon} {yyyy} {hh}:{ii}:{ss} ("{Day}, {dd} {Mon} {yyyy} {hh}:{ii}:{ss}")
├─{Day}, {dd} {Mon} {yyyy} ("{Day}, {dd} {Mon} {yyyy}")
├─{yyyy}.{mm}.{dd} {hh}:{ii}:{ss} {tz} ("{yyyy}.{mm}.{dd} {hh}:{ii}:{ss} {tz}")
├─{yyyy}.{mm}.{dd} {hh}:{ii}:{ss} ("{yyyy}.{mm}.{dd} {hh}:{ii}:{ss}")
├─{yyyy}.{mm}.{dd} ("{yyyy}.{mm}.{dd}")
├─{yyyy}-{mm}-{dd} {hh}:{ii}:{ss} {tz} ("{yyyy}-{mm}-{dd} {hh}:{ii}:{ss} {tz}")
├─{yyyy}-{mm}-{dd} {hh}:{ii}:{ss} ("{yyyy}-{mm}-{dd} {hh}:{ii}:{ss}")
├─{yyyy}-{mm}-{dd} ("{yyyy}-{mm}-{dd}")
├─{yyyy}/{mm}/{dd} {hh}:{ii}:{ss} {tz} ("{yyyy}/{mm}/{dd} {hh}:{ii}:{ss} {tz}")
├─{yyyy}/{mm}/{dd} {hh}:{ii}:{ss} ("{yyyy}/{mm}/{dd} {hh}:{ii}:{ss}")
├─{yyyy}/{mm}/{dd} ("{yyyy}/{mm}/{dd}")
├─{dd}.{mm}.{yyyy} {hh}:{ii}:{ss} {tz} ("{dd}.{mm}.{yyyy} {hh}:{ii}:{ss} {tz}")
├─{dd}.{mm}.{yyyy} {hh}:{ii}:{ss} ("{dd}.{mm}.{yyyy} {hh}:{ii}:{ss}")
├─{dd}.{mm}.{yyyy} ("{dd}.{mm}.{yyyy}")
├─{dd}-{mm}-{yyyy} {hh}:{ii}:{ss} {tz} ("{dd}-{mm}-{yyyy} {hh}:{ii}:{ss} {tz}")
├─{dd}-{mm}-{yyyy} {hh}:{ii}:{ss} ("{dd}-{mm}-{yyyy} {hh}:{ii}:{ss}")
├─{dd}-{mm}-{yyyy} ("{dd}-{mm}-{yyyy}")
├─{dd}/{mm}/{yyyy} {hh}:{ii}:{ss} {tz} ("{dd}/{mm}/{yyyy} {hh}:{ii}:{ss} {tz}")
├─{dd}/{mm}/{yyyy} {hh}:{ii}:{ss} ("{dd}/{mm}/{yyyy} {hh}:{ii}:{ss}")
├─{dd}/{mm}/{yyyy} ("{dd}/{mm}/{yyyy}")
├─{mm}.{dd}.{yyyy} {hh}:{ii}:{ss} {tz} ("{mm}.{dd}.{yyyy} {hh}:{ii}:{ss} {tz}")
├─{mm}.{dd}.{yyyy} {hh}:{ii}:{ss} ("{mm}.{dd}.{yyyy} {hh}:{ii}:{ss}")
├─{mm}.{dd}.{yyyy} ("{mm}.{dd}.{yyyy}")
├─{mm}-{dd}-{yyyy} {hh}:{ii}:{ss} {tz} ("{mm}-{dd}-{yyyy} {hh}:{ii}:{ss} {tz}")
├─{mm}-{dd}-{yyyy} {hh}:{ii}:{ss} ("{mm}-{dd}-{yyyy} {hh}:{ii}:{ss}")
├─{mm}-{dd}-{yyyy} ("{mm}-{dd}-{yyyy}")
├─{mm}/{dd}/{yyyy} {hh}:{ii}:{ss} {tz} ("{mm}/{dd}/{yyyy} {hh}:{ii}:{ss} {tz}")
├─{mm}/{dd}/{yyyy} {hh}:{ii}:{ss} ("{mm}/{dd}/{yyyy} {hh}:{ii}:{ss}")
├─{mm}/{dd}/{yyyy} ("{mm}/{dd}/{yyyy}")
├─{yy}.{mm}.{dd} {hh}:{ii}:{ss} {tz} ("{yy}.{mm}.{dd} {hh}:{ii}:{ss} {tz}")
├─{yy}.{mm}.{dd} {hh}:{ii}:{ss} ("{yy}.{mm}.{dd} {hh}:{ii}:{ss}")
├─{yy}.{mm}.{dd} ("{yy}.{mm}.{dd}")
├─{yy}-{mm}-{dd} {hh}:{ii}:{ss} {tz} ("{yy}-{mm}-{dd} {hh}:{ii}:{ss} {tz}")
├─{yy}-{mm}-{dd} {hh}:{ii}:{ss} ("{yy}-{mm}-{dd} {hh}:{ii}:{ss}")
├─{yy}-{mm}-{dd} ("{yy}-{mm}-{dd}")
├─{yy}/{mm}/{dd} {hh}:{ii}:{ss} {tz} ("{yy}/{mm}/{dd} {hh}:{ii}:{ss} {tz}")
├─{yy}/{mm}/{dd} {hh}:{ii}:{ss} ("{yy}/{mm}/{dd} {hh}:{ii}:{ss}")
├─{yy}/{mm}/{dd} ("{yy}/{mm}/{dd}")
├─{dd}.{mm}.{yy} {hh}:{ii}:{ss} {tz} ("{dd}.{mm}.{yy} {hh}:{ii}:{ss} {tz}")
├─{dd}.{mm}.{yy} {hh}:{ii}:{ss} ("{dd}.{mm}.{yy} {hh}:{ii}:{ss}")
├─{dd}.{mm}.{yy} ("{dd}.{mm}.{yy}")
├─{dd}-{mm}-{yy} {hh}:{ii}:{ss} {tz} ("{dd}-{mm}-{yy} {hh}:{ii}:{ss} {tz}")
├─{dd}-{mm}-{yy} {hh}:{ii}:{ss} ("{dd}-{mm}-{yy} {hh}:{ii}:{ss}")
├─{dd}-{mm}-{yy} ("{dd}-{mm}-{yy}")
├─{dd}/{mm}/{yy} {hh}:{ii}:{ss} {tz} ("{dd}/{mm}/{yy} {hh}:{ii}:{ss} {tz}")
├─{dd}/{mm}/{yy} {hh}:{ii}:{ss} ("{dd}/{mm}/{yy} {hh}:{ii}:{ss}")
├─{dd}/{mm}/{yy} ("{dd}/{mm}/{yy}")
├─{mm}.{dd}.{yy} {hh}:{ii}:{ss} {tz} ("{mm}.{dd}.{yy} {hh}:{ii}:{ss} {tz}")
├─{mm}.{dd}.{yy} {hh}:{ii}:{ss} ("{mm}.{dd}.{yy} {hh}:{ii}:{ss}")
├─{mm}.{dd}.{yy} ("{mm}.{dd}.{yy}")
├─{mm}-{dd}-{yy} {hh}:{ii}:{ss} {tz} ("{mm}-{dd}-{yy} {hh}:{ii}:{ss} {tz}")
├─{mm}-{dd}-{yy} {hh}:{ii}:{ss} ("{mm}-{dd}-{yy} {hh}:{ii}:{ss}")
├─{mm}-{dd}-{yy} ("{mm}-{dd}-{yy}")
├─{mm}/{dd}/{yy} {hh}:{ii}:{ss} {tz} ("{mm}/{dd}/{yy} {hh}:{ii}:{ss} {tz}")
├─{mm}/{dd}/{yy} {hh}:{ii}:{ss} ("{mm}/{dd}/{yy} {hh}:{ii}:{ss}")
├─{mm}/{dd}/{yy} ("{mm}/{dd}/{yy}")
├─{yyyy}年{m}月{d}日 {hh}時{ii}分{ss}秒 ("{yyyy}年{m}月{d}日 {hh}時{ii}分{ss}秒")
├─{yyyy}年{m}月{d}日 {hh}:{ii}:{ss} {tz} ("{yyyy}年{m}月{d}日 {hh}:{ii}:{ss} {tz}")
├─{yyyy}年{m}月{d}日 ("{yyyy}年{m}月{d}日")
├─{yy}年{m}月{d}日 {hh}時{ii}分{ss}秒 ("{yy}年{m}月{d}日 {hh}時{ii}分{ss}秒")
├─{yy}年{m}月{d}日 {hh}:{ii}:{ss} {tz} ("{yy}年{m}月{d}日 {hh}:{ii}:{ss} {tz}")
├─{yy}年{m}月{d}日 ("{yy}年{m}月{d}日")
├─{yyyy}년 {m}월 {d}일 {hh}시 {ii}분 {ss}초 ("{yyyy}년 {m}월 {d}일 {hh}시 {ii}분 {ss}초")
├─{yyyy}년 {m}월 {d}일 {hh}:{ii}:{ss} {tz} ("{yyyy}년 {m}월 {d}일 {hh}:{ii}:{ss} {tz}")
├─{yyyy}년 {m}월 {d}일 ("{yyyy}년 {m}월 {d}일")
├─{yy}년 {m}월 {d}일 {hh}시 {ii}분 {ss}초 ("{yy}년 {m}월 {d}일 {hh}시 {ii}분 {ss}초")
├─{yy}년 {m}월 {d}일 {hh}:{ii}:{ss} {tz} ("{yy}년 {m}월 {d}일 {hh}:{ii}:{ss} {tz}")
├─{yy}년 {m}월 {d}일 ("{yy}년 {m}월 {d}일")
├─{yyyy}-{mm}-{dd}T{hh}:{ii}:{ss}{t:z} ("{yyyy}-{mm}-{dd}T{hh}:{ii}:{ss}{t:z}")
├─{d}. {m}. {yyyy} ("{d}. {m}. {yyyy}")
└─…دیگر
```

<strong><em>پلیس ہولڈر – وضاحت – <span dir="ltr">2024-04-30T18:27:49+08:00</span> پر مبنی مثال.</em></strong><br />
<strong><code dir="ltr">{yyyy}</code></strong> – سال – جیسے، 2024.<br />
<strong><code dir="ltr">{yy}</code></strong> – مختصر سال – جیسے، 24.<br />
<strong><code dir="ltr">{Mon}</code></strong> – مہینے کا مختصر نام (انگریزی میں) – جیسے، Apr.<br />
<strong><code dir="ltr">{mm}</code></strong> – پہلے صفر کے ساتھ مہینے – جیسے، 04.<br />
<strong><code dir="ltr">{m}</code></strong> – مہینے – جیسے، 4.<br />
<strong><code dir="ltr">{Day}</code></strong> – دن کا مختصر نام (انگریزی میں) – جیسے، Tue.<br />
<strong><code dir="ltr">{dd}</code></strong> – پہلے صفر کے ساتھ دن – جیسے، 30.<br />
<strong><code dir="ltr">{d}</code></strong> – دن – جیسے، 30.<br />
<strong><code dir="ltr">{hh}</code></strong> – پہلے صفر کے ساتھ گھنٹہ (24 گھنٹے کا وقت استعمال کرتا ہے) – جیسے، 18.<br />
<strong><code dir="ltr">{h}</code></strong> – گھنٹہ (24 گھنٹے کا وقت استعمال کرتا ہے) – جیسے، 18.<br />
<strong><code dir="ltr">{ii}</code></strong> – پہلے صفر کے ساتھ منٹ – جیسے، 27.<br />
<strong><code dir="ltr">{i}</code></strong> – منٹ – جیسے، 27.<br />
<strong><code dir="ltr">{ss}</code></strong> – پہلے صفر کے ساتھ سیکنڈ – جیسے، 49.<br />
<strong><code dir="ltr">{s}</code></strong> – سیکنڈ – جیسے، 49.<br />
<strong><code dir="ltr">{tz}</code></strong> – ٹائم زون (بغیر رابطہ کے) – جیسے، <span dir="ltr">+0800</span>.<br />
<strong><code dir="ltr">{t:z}</code></strong> – ٹائم زون (رابطہ کے ساتھ) – جیسے، <span dir="ltr">+08:00</span>.

##### <div dir="rtl">"ipaddr" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>درخواستوں سے منسلک کرنے کے لیے IP پتہ کہاں تلاش کریں؟ Cloudflare جیسی خدمات کے لیے مفید ہے. پہلے سے طے شدہ = REMOTE_ADDR. انتباہ: جب تک کہ آپ نتائج کو نہ سمجھیں اسے تبدیل نہ کریں.</li></ul></div>

```
ipaddr
├─HTTP_INCAP_CLIENT_IP ("HTTP_INCAP_CLIENT_IP (Incapsula)")
├─HTTP_CF_CONNECTING_IP ("HTTP_CF_CONNECTING_IP (Cloudflare)")
├─CF-Connecting-IP ("CF-Connecting-IP (Cloudflare)")
├─HTTP_X_FORWARDED_FOR ("HTTP_X_FORWARDED_FOR (Cloudbric)")
├─X-Forwarded-For ("X-Forwarded-For (Squid)")
├─Forwarded ("Forwarded")
├─REMOTE_ADDR ("REMOTE_ADDR (پہلے سے طے شدہ)")
└─…دیگر
```

<div dir="rtl">بھی دیکھو:<ul dir="rtl">
<li><a dir="ltr" href="https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/">NGINX Reverse Proxy</a></li>
<li><a dir="ltr" href="https://www.squid-cache.org/Doc/config/forwarded_for/">Squid forwarded_for configuration directive</a></li>
<li><a dir="ltr" href="https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded">Forwarded - HTTP \| MDN</a></li>
</ul></div>

##### <div dir="rtl">"delete_on_sight" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>فوری طور پر دستخط کے ذریعے یا دوسری صورت میں چاہے، الفاظ کے ملاپ کے کسی بھی پتہ لگانے کے معیار پر کسی بھی سکین کی کوشش کی فائل اپ لوڈ حذف کرنے کی کوشش کرنے کے لیے اس ہدایت سکرپٹ ہدایت کرے گا. "صاف" ہونے کا تعین کیا فائلیں چھوا نہیں کیا جائے گا. ابلیھاگاروں کی صورت میں، پورے آرکائیو حذف کر دیا جائے گا قطع نظر یا نہیں آمیز فائل کا صرف ایک ہی محفوظ شدہ دستاویزات کے اندر موجود کئی فائلوں میں سے ہے. فائل اپ لوڈ کی سکیننگ کے معاملے کے طور پر، عام طور پر، یہ ضروری نہیں ہے، یہ ہدایت چالو کرنے کے لیے عام طور پر PHP کی خود کار طریقے سے اس کی کیشے کے مندرجات مٹا دے گا کیونکہ عملدرآمد ختم ہو گیا ہے جب یہ عام طور پر سرور ہے جب تک کہ اس کے ذریعے اپ لوڈ کردہ کسی بھی فائلوں کو خارج کر دیں گے جس کا مطلب ہے، وہ منتقل کر دیا کاپی یا پہلے سے ہی خارج کر دیا گیا ہے. یہ ہدایت جن PHP کی کاپیاں ہمیشہ انداز کی توقع میں برتاؤ نہیں کر سکتے ہیں ان کے لیے سیکورٹی کی ایک اضافی اقدام کے طور پر یہاں شامل کی جاتی ہے. False (جھوٹی) = سکیننگ کے بعد، اکیلے فائل [پہلے سے طے شدہ] چھوڑ دیں؛ True (سچے) = سکیننگ کے بعد، صاف نہیں ہے تو، فوری طور پر حذف.</li></ul></div>

##### <div dir="rtl">"lang" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>phpMussel کے لیے پہلے سے طے شدہ زبان کی وضاحت.</li></ul></div>

```
lang
├─af ("Afrikaans")
├─ar ("العربية")
├─bg ("Български")
├─bn ("বাংলা")
├─bs ("Bosanski")
├─ca ("Català")
├─cs ("Čeština")
├─de ("Deutsch")
├─en ("English (AU/GB/NZ)")
├─en-CA ("English (CA)")
├─en-US ("English (US)")
├─es ("Español")
├─fa ("فارسی")
├─fr ("Français (FR)")
├─fr-CA ("Français (CA)")
├─gl ("Galego")
├─gu ("ગુજરાતી")
├─he ("עברית")
├─hi ("हिंदी")
├─hr ("Hrvatski")
├─id ("Bahasa Indonesia")
├─it ("Italiano")
├─ja ("日本語")
├─ko ("한국어")
├─lv ("Latviešu")
├─ml ("മലയാളം")
├─mr ("मराठी")
├─ms ("Bahasa Melayu")
├─nl ("Nederlands")
├─no ("Norsk")
├─pa ("ਪੰਜਾਬੀ")
├─pl ("Polski")
├─pt-BR ("Português (Brasil)")
├─pt-PT ("Português (Europeu)")
├─ro ("Română")
├─ru ("Русский")
├─sv ("Svenska")
├─sr ("Српски")
├─ta ("தமிழ்")
├─th ("ภาษาไทย")
├─tr ("Türkçe")
├─uk ("Українська")
├─ur ("اردو")
├─vi ("Tiếng Việt")
├─zh-Hans ("中文（简体）")
└─zh-Hant ("中文（傳統）")
```

##### <div dir="rtl">"lang_override" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>جب بھی ممکن ہو HTTP_ACCEPT_LANGUAGE کے مطابق لوکلائز کریں؟ True (سچ) = جی ہاں [پہلے سے طے شدہ]؛ False (جھوٹ) = نہیں.</li></ul></div>

##### <div dir="rtl">"scan_cache_expiry" <code dir="ltr">[int]</code><br /></div>
<div dir="rtl"><ul><li>کب تک phpMussel سکیننگ کے نتائج کیشے چاہیے؟ قیمت کے لیے سکیننگ کے نتائج کیشے سیکنڈ کی تعداد ہے. پہلے سے طے شدہ 21600 سیکنڈ (6 گھنٹے) ہے؛ 0 کی قدر سکیننگ کے نتائج کیشنگ کو غیر فعال کریں گے.</li></ul></div>

##### <div dir="rtl">"maintenance_mode" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>بحالی کا موڈ فعال کریں؟ True (سچے) = جی ہاں؛ False (جھوٹی) = کوئی [پہلے سے طے شدہ]. سامنے کے اختتام کے مقابلے میں سب کچھ غیر فعال کرتا ہے. کبھی کبھی آپ کے CMS، فریم ورک، وغیرہ کو اپ ڈیٹ کرنے کے لیے مفید ہے.</li></ul></div>

##### <div dir="rtl">"statistics" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>phpMussel استعمال کے اعداد و شمار کو ٹریک کریں؟ True (سچے) = جی ہاں؛ False (جھوٹ) = نہیں [پہلے سے طے شدہ].</li></ul></div>

##### <div dir="rtl">"hide_version" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>لاگ ان اور صفحے کی پیداوار سے ورژن کی معلومات چھپائیں؟ True (سچے) = جی ہاں؛ False (جھوٹ) = نہیں [پہلے سے طے شدہ].</li></ul></div>

##### <div dir="rtl">"disabled_channels" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>درخواستوں کو بھیجنے کے لیے خاص طور پر چینلز کا استعمال کے لیے phpMussel کو روکنے کے لیے یہ استعمال کیا جا سکتا ہے.</li></ul></div>

```
disabled_channels
├─GitHub ("GitHub")
├─BitBucket ("BitBucket")
├─VirusTotal_HTTPS ("VirusTotal (HTTPS)")
└─VirusTotal_HTTP ("VirusTotal (HTTP)")
```

##### <div dir="rtl">"request_proxy" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>اگر آپ چاہتے ہیں کہ باہر جانے والی درخواستیں کسی پراکسی کے ذریعے بھیجی جائیں، تو اس پراکسی کو یہاں بیان کریں. اگر نہیں، تو اسے خالی چھوڑ دیں.</li></ul></div>

##### <div dir="rtl">"request_proxyauth" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>اگر پراکسی کے ذریعے آؤٹ باؤنڈ درخواستیں بھیج رہے ہیں اور اگر اس پراکسی کو صارف نام اور پاس ورڈ کی ضرورت ہے، تو وہ صارف نام اور پاس ورڈ یہاں بتائیں (مثال کے طور پر، <code dir="ltr">user:pass</code>). اگر نہیں، تو اسے خالی چھوڑ دیں.</li></ul></div>

##### <div dir="rtl">"default_timeout" <code dir="ltr">[int]</code><br /></div>
<div dir="rtl"><ul><li>بیرونی درخواستوں کے لیے استعمال کرنے کے لیے پہلے سے طے شدہ ٹائم آؤٹ؟ پہلے سے طے شدہ = 12 سیکنڈ.</li></ul></div>

#### <div dir="rtl">"signatures" (قسم)<br /></div>
<div dir="rtl">دستخطوں، دستخط فائلوں، وغیرہ کے لیے تشکیل.<br /><br /></div>

##### <div dir="rtl">"active" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>فعال دستخط کی فائلوں، کوما سے ختم ہونے والی کی ایک فہرست. نوٹ: دستخط فائلوں کو پہلے ہی انسٹال کرنا ضروری ہے، اس سے پہلے کہ آپ ان کو چالو کرسکیں. ٹیسٹ کی فائلوں کو صحیح طریقے سے کام کرنے کے لیے، دستخط فائلوں کو انسٹال کرنا اور چالو کرنا ضروری ہے.</li></ul></div>

##### <div dir="rtl">"fail_silently" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>جب دستخط فائلوں غائب یا خراب phpMussel رپورٹ چاہیے؟ تو <code dir="ltr">fail_silently</code> کے، معذور لاپتہ اور خراب فائلوں سکیننگ پر اطلاع دی جائے گی، اور اگر <code dir="ltr">fail_silently</code> کے لاپتہ، فعال ہے اور خراب فائلوں ان فائلوں کے لیے رپورٹنگ سکیننگ کے ساتھ، نظر انداز کر دیا جائے گا کہ کوئی مسئلہ نہیں ہیں. آپ گر کر تباہ یا اسی طرح کے مسائل کا سامنا کر رہے ہیں جب تک کہ یہ عام تنہا چھوڑ دیا جانا چاہیے. False (جھوٹی) = معذور؛ True (سچے) = چالو کیا [پہلے سے طے شدہ].</li></ul></div>

##### <div dir="rtl">"fail_extensions_silently" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>رپورٹ phpMussel چاہیے جب توسیعات لاپتہ ہیں؟ تو <code dir="ltr">fail_extensions_silently</code> کے معذور، لاپتہ توسیعات سکیننگ پر اطلاع دی جائے گی، اور اگر <code dir="ltr">fail_extensions_silently</code> کے چالو حالت میں ہے، ملانے لاپتہ وہاں نہیں کسی بھی ہیں کہ سکیننگ ان فائلوں کے لیے رپورٹنگ کے ساتھ، نظر انداز کر دیا جائے گا مسائل. اس حکم کو غیر فعال ممکنہ طور پر آپ کی سیکورٹی میں اضافہ ہو سکتا ہے، بلکہ جھوٹے مثبت کا اضافہ کا باعث بن سکتا. False (جھوٹی) = معذور؛ True (سچے) = چالو کیا [پہلے سے طے شدہ].</li></ul></div>

##### <div dir="rtl">"detect_adware" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>phpMussel ایڈویئر کا پتہ لگانے کے لیے دستخط تجزیہ کرنا چاہیے؟ False (جھوٹی) = کوئی؛ True (سچے) = جی ہاں [پہلے سے طے شدہ].</li></ul></div>

##### <div dir="rtl">"detect_joke_hoax" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>phpMussel مذاق / چکما میلویئر / وائرس کا پتہ لگانے کے لیے دستخط تجزیہ کرنا چاہیے؟ False (جھوٹی) = کوئی؛ True (سچے) = جی ہاں [پہلے سے طے شدہ].</li></ul></div>

##### <div dir="rtl">"detect_pua_pup" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>phpMussel PUA/PUP کا پتہ لگانے کے لیے دستخط تجزیہ کرنا چاہیے؟ False (جھوٹی) = کوئی؛ True (سچے) = جی ہاں [پہلے سے طے شدہ].</li></ul></div>

##### <div dir="rtl">"detect_packer_packed" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>phpMussel پیکرز اور پیک کے اعداد و شمار کا پتہ لگانے کے لیے دستخط تجزیہ کرنا چاہیے؟ False (جھوٹی) = کوئی؛ True (سچے) = جی ہاں [پہلے سے طے شدہ].</li></ul></div>

##### <div dir="rtl">"detect_shell" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>phpMussel شیل اسکرپٹ کا پتہ لگانے کے لیے دستخط تجزیہ کرنا چاہیے؟ False (جھوٹی) = کوئی؛ True (سچے) = جی ہاں [پہلے سے طے شدہ].</li></ul></div>

##### <div dir="rtl">"detect_deface" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>phpMussel defacements اور defacers کا پتہ لگانے کے لیے دستخط تجزیہ کرنا چاہیے؟ False (جھوٹی) = کوئی؛ True (سچے) = جی ہاں [پہلے سے طے شدہ].</li></ul></div>

##### <div dir="rtl">"detect_encryption" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>phpMussel کو خفیہ کاری فائلوں کا پتہ لگانے اور بلاک کرنا چاہیے؟ False (جھوٹی) = کوئی؛ True (سچے) = جی ہاں [پہلے سے طے شدہ].</li></ul></div>

##### <div dir="rtl">"heuristic_threshold" <code dir="ltr">[int]</code><br /></div>
<div dir="rtl"><ul><li>فائلوں کی مشکوک اور ممکنہ طور پر بدنیتی پر مبنی خصوصیات کی شناخت کے لیے ارادہ کر رہے ہیں کہ phpMussel کے بعض دستخط خود میں بغیر اپ لوڈ کیا جا رہا ہے ان فائلوں بدنیتی پر مبنی ہونے کے طور پر خاص طور پر اپ لوڈ کیا جا رہا ہے کی شناخت ہیں. یہ "دہلیز" قدر phpMussel بتاتا ہے ان فائلوں درنساوناپورن کا جھنڈا لگا ہو رہے ہیں اس سے پہلے کیا فائلوں کی مشکوک اور ممکنہ طور پر بدنیتی پر مبنی خصوصیات کے زیادہ سے زیادہ کل وزن اپ لوڈ کیا جا رہا ہے کی اجازت ہے. اس تناظر میں وزن کی تعریف کی شناخت مشکوک اور ممکنہ طور پر بدنیتی پر مبنی خصوصیات کی کل تعداد ہے. بنیادی طور پر، اس کی قیمت 3. ایک کم قیمت عام طور پر جھوٹے مثبت کے ایک اعلی موجودگی کے نتیجے میں جائے کرنے کے لیے مقرر کیا جائے گا لیکن بدنیتی پر مبنی فائلوں کی ایک بڑی تعداد جھنڈا لگایا جا رہا ہے، ایک زیادہ قیمت عام طور پر جھوٹے مثبت کی ایک کم موجودگی لیکن ایک کے نتیجے میں جائے جبکہ بدنیتی پر مبنی فائلوں کی کم تعداد جھنڈا لگایا جا رہا ہے. یہ آپ کو اس سے متعلق دشواریاں پیش آ رہے ہیں / جب تک کہ اس کا بنیادی میں اس قدر چھوڑنے کے لیے عام طور پر سب سے بہتر ہے.</li></ul></div>

#### <div dir="rtl">"files" (قسم)<br /></div>
<div dir="rtl">اسکین کرتے وقت فائلوں کو ہینڈل کرنے کا طریقہ کی تفصیلات.<br /><br /></div>

##### <div dir="rtl">"filesize_limit" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>میں KB فائل کی حد. 65536 = 64MB [پہلے سے طے شدہ]؛ 0 = کوئی حد نہیں (ہمیشہ سرمئی درج)، کسی بھی (مثبت) عددی قیمت قبول کر لیا. آپ PHP کی کنفگریشن میموری ایک عمل کو پکڑ کر سکتے کے یا اگر رقم کو محدود کر دیتی ہے جب یہ مفید ہو سکتا اپ لوڈز آپ PHP کی کنفگریشن حدود فائل.</li></ul></div>

##### <div dir="rtl">"filesize_response" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>فائل کی حد سے تجاوز ہے کہ (اگر موجود ہو) فائلوں کے ساتھ کیا کیا جائے. False (جھوٹی) = وائٹ فہرست; True (سچے) = بلیک لسٹ [پہلے سے طے شدہ].</li></ul></div>

##### <div dir="rtl">"filetype_whitelist" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>وائٹ لسٹ:</li></ul></div>

__یہ کیسے کام کرتا ہے.__ آپ کے سسٹم صرف فائلوں کی مخصوص اقسام اپ لوڈ کیا جا کرنے کی اجازت دیتا ہے، یا آپ کے سسٹم کو واضح طور پر، فائلوں کی بعض اقسام کی تردید کرتے ہیں وائٹ لسٹیں، بلیک لسٹ اور سرمئی فہرستوں میں ان قسم کی فائلوں کی وضاحت جس میں رفتار سکیننگ جائیں کرنے سکرپٹ اجازت دے کر کیا جاتا ہے بڑھا سکتے ہیں اگر تو بعض قسم کی فائلوں کے دوران. ڈاک CSV (علامت سے علاحدہ اقدار) ہے.

##### <div dir="rtl">"filetype_blacklist" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>بلیک لسٹ:</li></ul></div>

__یہ کیسے کام کرتا ہے.__ آپ کے سسٹم صرف فائلوں کی مخصوص اقسام اپ لوڈ کیا جا کرنے کی اجازت دیتا ہے، یا آپ کے سسٹم کو واضح طور پر، فائلوں کی بعض اقسام کی تردید کرتے ہیں وائٹ لسٹیں، بلیک لسٹ اور سرمئی فہرستوں میں ان قسم کی فائلوں کی وضاحت جس میں رفتار سکیننگ جائیں کرنے سکرپٹ اجازت دے کر کیا جاتا ہے بڑھا سکتے ہیں اگر تو بعض قسم کی فائلوں کے دوران. ڈاک CSV (علامت سے علاحدہ اقدار) ہے.

##### <div dir="rtl">"filetype_greylist" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>گرے فہرست:</li></ul></div>

__یہ کیسے کام کرتا ہے.__ آپ کے سسٹم صرف فائلوں کی مخصوص اقسام اپ لوڈ کیا جا کرنے کی اجازت دیتا ہے، یا آپ کے سسٹم کو واضح طور پر، فائلوں کی بعض اقسام کی تردید کرتے ہیں وائٹ لسٹیں، بلیک لسٹ اور سرمئی فہرستوں میں ان قسم کی فائلوں کی وضاحت جس میں رفتار سکیننگ جائیں کرنے سکرپٹ اجازت دے کر کیا جاتا ہے بڑھا سکتے ہیں اگر تو بعض قسم کی فائلوں کے دوران. ڈاک CSV (علامت سے علاحدہ اقدار) ہے.

##### <div dir="rtl">"check_archives" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>ابلیھاگاروں کے مندرجات کو چیک کرنے کی کوشش؟ False (جھوٹی) = چیک نہ کریں؛ True (سچے) = چیک کریں [پہلے سے طے شدہ]. تائید: 7Z/7ZIP، AAR، APK، AR/DEB، BZ/BZIP2، CAB، EAR، GZ/GZIP، ISO، JAR، LHA/LZH، LZF، LZMA، PHAR، RAR، TAR، TBZ، TGZ، TXZ، TZST، WAR، XZ، Z، ZIP، ZSTD.</li></ul></div>

##### <div dir="rtl">"filesize_archives" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>ابلیھاگاروں کے مندرجات کو فائل بلیک لسٹ / وہسلنگ لے؟ False (جھوٹی) = نہیں (صرف بھوری رنگ کی فہرست میں سب کچھ); True (سچے) = ہاں [پہلے سے طے شدہ].</li></ul></div>

##### <div dir="rtl">"filetype_archives" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>قسم کی فائل بلیک لسٹ/دستاویز کے مندرجات کو وہسلنگ لے؟ False (جھوٹی) = کوئی (صرف greylist سب کچھ) [پہلے سے طے شدہ]؛ True (سچے) = جی ہاں.</li></ul></div>

##### <div dir="rtl">"max_recursion" <code dir="ltr">[int]</code><br /></div>
<div dir="rtl"><ul><li>ابلیھاگاروں کے لیے زیادہ سے زیادہ تکرار کی گہرائی کی حد. پہلے سے طے شدہ = 3.</li></ul></div>

##### <div dir="rtl">"block_encrypted_archives" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>کیا انکرپٹڈ آرکائیوز اور دیگر انکرپٹڈ کنٹینرز (جیسے پاس ورڈ سے محفوظ PDF دستاویزات اور مائیکروسافٹ آفس کی دستاویزات) کی نشاندہی کی جائے اور انہیں بلاک کیا جائے؟ چونکہ phpMussel انکرپٹڈ آرکائیوز اور کنٹینرز کے مواد کو اسکین کرنے کی صلاحیت نہیں رکھتا، اس لیے ممکن ہے کہ کوئی حملہ آور phpMussel کو چکمہ دینے کی کوشش میں انکرپشن کا استعمال کرے، اینٹی وائرس سکینر اور ایسی دیگر تحفظات کو نظرانداز کرنے کی کوشش کرنے کا ایک ذریعہ کے طور پر ایک حملہ آور کی طرف سے ملازم ہو جائے. ان کو روکنے سے ایسے خطرات کو کم کرنے میں مدد مل سکتی ہے. جب وہ مسدود نہیں ہوتے، تو اسکین کو صرف جزوی قرار دیا جاتا ہے. False (جھوٹی) = نہیں; True (سچے) = ہاں [پہلے سے طے شدہ].</li></ul></div>

##### <div dir="rtl">"max_files_in_archives" <code dir="ltr">[int]</code><br /></div>
<div dir="rtl"><ul><li>اسکین کو ختم کرنے سے قبل آرکائیوز کے اندر سے اسکین کرنے کی فائلوں کی زیادہ سے زیادہ تعداد. پہلے سے طے شدہ = 0 (زیادہ سے زیادہ نہیں ہے).</li></ul></div>

##### <div dir="rtl">"max_decompressed_entry_size" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>وہ زیادہ سے زیادہ سائز جس تک کسی بھی مواد کے ایک حصے کو ڈی کمپریس یا ڈیکوڈ کیا جا سکتا ہے، جب phpMussel کمپریس شدہ فائلوں (جیسے کہ GZ، BZ، XZ، Zstandard، LZMA، Z اور LZF)، آرکائیوز (جیسے کہ ZIP، RAR، 7Z، CAB، ISO، LHA، PHAR اور AR) کے اندر موجود فائلیں کو، نیز PDF دستاویزات اور OLE کمپاؤنڈ فائلوں (جیسے کہ مائیکروسافٹ آفس کی پرانی دستاویزات) کے مواد کو اسکین کرتا ہے. TAR آرکائیوز متاثر نہیں ہوتے، کیونکہ ان کے اندر موجود مواد کمپریسڈ نہیں ہوتا. جو مواد اس سائز سے تجاوز کر جائے گا، اسے اسی سائز پر کاٹ دیا جائے گا. پہلے سے طے شدہ = 32MB. صفر یا اس سے کم کی قدر ڈیفالٹ کو بحال کرتی ہے (جان بوجھ کر "کوئی حد نہیں" کے لیے کوئی ترتیب نہیں ہے، کیونکہ اس سے phpMussel کو ڈیکمپریشن بموں کا سامنا کرنا پڑے گا). اسکیننگ کے عمل میں، اسکین کیے جانے والے ڈیٹا کے مقابلے میں کئی گنا زیادہ میموری کی ضرورت ہوتی ہے۔ لہٰذا، scannable_threshold ڈائریکٹو کی طرح، اس ویلیو کو بھی PHP کے لیے مختص کردہ میموری کے تقریباً پانچویں حصے سے زیادہ نہیں ہونا چاہیے (جب PHP کے پاس دستیاب میموری کم ہو، تو phpMussel خود بخود اس حد کو کم کر دیتا ہے). یہ قدر کل سائز کی حد سے زیادہ نہیں ہونی چاہیے.</li></ul></div>

##### <div dir="rtl">"max_decompressed_total_size" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>جب phpMussel کسی ایک آرکائیو (جیسے کہ ZIP، RAR، 7Z، CAB، ISO، LHA، PHAR یا AR)، PDF دستاویز یا OLE کمپاؤنڈ فائل (جیسے کہ مائیکروسافٹ آفس کی پرانی دستاویز) کے مواد کو اسکین کرتا ہے، تو اس فائل سے اخذ کردہ تمام مواد کو ڈی کمپریس یا ڈیکوڈ کرنے کے بعد اس کا زیادہ سے زیادہ مجموعی حجم کتنا ہو سکتا ہے. جب یہ سائز حاصل ہو جاتا ہے، تو مزید کوئی مواد اخذ نہیں کیا جاتا. پہلے سے طے شدہ = 128MB. صفر یا اس سے کم کی قدر ڈیفالٹ کو بحال کر دیتی ہے. یہ ہدایت اس لیے موجود ہے تاکہ کسی چھوٹی فائل کو ڈیکوڈ کیے جانے پر اسے ضرورت سے زیادہ میموری استعمال کرنے سے روکا جا سکے. اندراج کے حجم کی حد کی طرح، جب PHP کے پاس دستیاب میموری کم ہوتی ہے تو یہ خود بخود کم ہو جاتی ہے.</li></ul></div>

##### <div dir="rtl">"chameleon_from_php" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>نہ تو PHP فائلوں کو نہ پہچان لیا آرکائیوز ہیں کہ فائلوں میں PHP ہیڈر لیے تلاش. False (جھوٹی) = بند; True (سچے) = پر.</li></ul></div>

##### <div dir="rtl">"can_contain_php_file_extensions" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>فائل کی توسیع کی ایک فہرست PHP کوڈ پر مشتمل ہونے کی اجازت دیتا ہے، جو کمم کے ذریعہ الگ ہوتی ہے. اگر PHP کی چیلنج حملے کا پتہ چلتا ہے تو، PHP کوڈ پر مشتمل فائلوں، جو اس فہرست پر مشتمل نہیں ہیں، اس PHP کی چیلنج حملوں کے طور پر پتہ چلا جائے گا.</li></ul></div>

##### <div dir="rtl">"chameleon_from_exe" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>نہ تو چلنے نہ ہی تسلیم کیا آرکائیوز ہیں کہ فائلوں میں اور چلنے جن ہیڈرز غلط ہیں کے لیے کارکردگی قابل ہیڈرز کے لیے تلاش کریں. False (جھوٹی) = بند; True (سچے) = پر.</li></ul></div>

##### <div dir="rtl">"chameleon_to_archive" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>آرکائیو اور کمپریسڈ فائلوں میں غلط ہیڈر کا پتہ لگائیں. تائید: 7Z/7ZIP، AAR، APK، AR/DEB، BZ/BZIP2، CAB، EAR، GZ/GZIP، JAR، LHA/LZH، LZ4، LZIP، RAR، TBZ، TGZ، TXZ، TZST، WAR، XZ، ZIP، ZSTD. False (جھوٹی) = بند; True (سچے) = پر.</li></ul></div>

##### <div dir="rtl">"chameleon_to_doc" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>جن ہیڈرز غلط ہیں دفتر کی دستاویزات کے لیے تلاش کریں (تائید: DOC، DOCM، DOCX، DOT، DOTM، DOTX، ODF، ODG، ODP، ODS، ODT، OTG، OTP، OTS، OTT، POT، POTM، POTX، PPA، PPAM، PPS، PPSM، PPSX، PPT، PPTM، PPTX، SLDM، SLDX، WIZ، XLA، XLAM، XLM، XLS، XLSB، XLSM، XLSX، XLT، XLTM، XLTX، XLW). False (جھوٹی) = بند; True (سچے) = پر.</li></ul></div>

##### <div dir="rtl">"chameleon_to_img" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>جن ہیڈرز ہیں تصاویر کے لیے تلاش غلط (تائید: BMP، DIB، PNG، GIF، JPEG، JPG، XCF، PSD، PDD، WEBP). False (جھوٹی) = بند; True (سچے) = پر.</li></ul></div>

##### <div dir="rtl">"chameleon_to_pdf" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>PDF فائلوں جن ہیڈرز غلط ہیں کے لیے تلاش کریں. False (جھوٹی) = بند; True (سچے) = پر.</li></ul></div>

##### <div dir="rtl">"archive_file_extensions" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>تسلیم شدہ آرکائیو فائل ایکسٹنشن (شکل CSV ہے، صرف شامل کرنے یا ہٹانے چاہیے مسائل پائے جاتے ہیں جب، غیر ضروری طور پر ہٹانے کے جھوٹے مثبت غیر ضروری طور پر انہوں نے مزید کہا جبکہ آپ کو حملے کی مخصوص پتہ لگانے سے شامل کر رہے ہیں کیا بنیادی طور پر وائٹ لسٹ گے، ذخیرہ فائلوں کے لیے ظاہر کرنے کے لیے کی وجہ سے ہو سکتا ہے، احتیاط کے ساتھ نظر ثانیw یہ بھی نوٹ کریں کہ اس تاریخی دستاویز اور مواد کی سطح پر تجزیہ نہیں کیا جا سکتا کر سکتے ہیں پر کوئی اثر) ہے. فہرست، ڈیفالٹ میں ہے کے طور پر، نظام اور CMS کی اکثریت کے اس پار سب سے زیادہ عام طور پر استعمال والوں فارمیٹس کی فہرست، لیکن جان بوجھ ضروری جامع نہیں ہے.</li></ul></div>

##### <div dir="rtl">"block_control_characters" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>(نیولائنز علاوہ) کسی بھی کنٹرول حروف پر مشتمل کسی بھی فائلوں کو مسدود کریں؟ اگر تم ہو صرف سادہ ٹیکسٹ اپ لوڈ کرنے، اس کے بعد آپ کے سسٹم کے لیے کچھ اضافی تحفظ فراہم کرنے پر آپ اس اختیار کو تبدیل کر سکتے ہیں. تاہم، اگر آپ کو سادہ متن کے علاوہ اور کچھ پر اس رخ جھوٹے مثبت نتیجے میں اپ لوڈ کریں. False (جھوٹی) = مسدود نہ کریں [پہلے سے طے شدہ]؛ True (سچے) = بلاک.</li></ul></div>

##### <div dir="rtl">"corrupted_exe" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>خراب فائلوں اور غلطیوں کا تجزیہ. False (جھوٹی) = نظرانداز کریں. True (سچے) = بلاک [پہلے سے طے شدہ]. پتہ لگانے اور ممکنہ طور پر خراب PE (پورٹ ایبل نفاذ پزیر) فائلوں کو بلاک؟ اکثر ایسا ہوتا ہے (لیکن ہمیشہ نہیں)، ایک PE فائل کے کچھ پہلوؤں کو خراب کر رہے ہیں یا/ سکتے ٹی صحیح تجزیہ کیا جائے تو یہ ایک وائرل انفیکشن کا اشارہ ہو سکتا ہے. سب سے زیادہ اینٹی وائرس پروگراموں کی طرف سے استعمال کیا جاتا ہے عمل UN رہنے کے لیے ان کے وائرس اجازت کرنے کے لیے، کچھ طریقوں سے، ایک وائرس کے پروگرامر کے بارے میں معلوم ہو تو خاص طور پر روکنے کی کوشش کریں گے، جس میں ان فائلوں کی تصریف ضرورت ہوتی PE فائلوں میں وائرس کا پتہ لگانے کے پتہ لگایا.</li></ul></div>

##### <div dir="rtl">"decode_threshold" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>خام ڈیٹا جس کے اندر ڈیکوڈ کمانڈز کے پتہ جانی چاہیے کی لمبائی کے حد سے (کے معاملے میں کسی بھی نمایاں کارکردگی کے مسائل جبکہ سکیننگ سے ہیں). پہلے سے طے شدہ = 512KB. زیرو یا شہوت انگیز null قیمت (فائل کی بنیاد پر اس طرح کے کسی بھی حد کو ہٹانے کے) حد سے نااہل کیا.</li></ul></div>

##### <div dir="rtl">"scannable_threshold" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>کہ phpMussel پڑھیں اور سکین کرنے کی اجازت ہے خام ڈیٹا کی لمبائی کی حد (کے معاملے میں کوئی نمایاں کارکردگی کے مسائل جبکہ سکیننگ ہیں). پہلے سے طے شدہ = 32MB. زیرو یا خالی قدر حد سے غیر فعال. عام طور پر، اس کی قیمت آپ چاہتے ہیں اور filesize_limit ہدایت کے مقابلے میں زیادہ نہیں ہونا چاہیے، آپ کے سرور یا ویب سائٹ کو حاصل کرنے کی توقع ہے کہ فائل اپ لوڈ کی اوسط فائل سے کم نہیں ہونا چاہیے، اور میں سے ایک تقریبا سے زیادہ پانچویں نہیں ہونا چاہیے کل قابل اجازت میموری مختص "php.ini" کنفگریشن دینے کی فائل کے ذریعے PHP کے لیے عطا کی. یہ ہدایت بہت زیادہ میموری کا استعمال کرتے ہوئے کی طرف سے phpMussel کو روکنے کے لیے کوشش کرنے کے لیے موجود ہے (کہ کامیابی کی ایک مخصوص فائل کے اوپر فائلوں کو اسکین کرنے کے قابل ہونے سے روکنے کروں گا).</li></ul></div>

##### <div dir="rtl">"allow_leading_trailing_dots" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>فائلوں کے آغاز اور اختتام پر نقطہ نظر کی اجازت دیں؟ یہ کبھی کبھی استعمال کرنے کے لیے فائلوں کو چھپانے کے لیے، یا کچھ نظام کو ڈائل کرنے کے لیے استعمال کیا جا سکتا ہے ڈائریکٹری کے تبادلوں کی اجازت دیتا ہے. False (جھوٹی) = اجازت نہ دیں [پہلے سے طے شدہ]؛ True (سچے) = اجازت دیں.</li></ul></div>

##### <div dir="rtl">"block_macros" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>میکروس پر مشتمل کسی بھی فائل کو روکنے کی کوشش کریں؟ کچھ قسم کے دستاویزات اور سپریڈ شیٹوں میں قابل عمل میکروس شامل ہوسکتا ہے، اس طرح ایک خطرناک ممکنہ میلویئر ویکٹر فراہم کرتا ہے. False (جھوٹی) = مسدود نہ کریں [پہلے سے طے شدہ]؛ True (سچے) = بلاک.</li></ul></div>

##### <div dir="rtl">"only_allow_images" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>جب true پر سیٹ کریں، اسکینر کے ذریعہ پائے جانے والی غیر تصویر والی فائلوں کو فوری طور پر نشان زد کیا جائے گا، اسکین کیے بغیر. اس سے کچھ معاملات میں اسکین مکمل کرنے کے لیے درکار وقت کو کم کرنے میں مدد مل سکتی ہے. بطور ڈیفالٹ false پر سیٹ کریں.</li></ul></div>

##### <div dir="rtl">"entropy_limit" <code dir="ltr">[float]</code><br /></div>
<div dir="rtl"><ul><li>دستخطوں کے لیے اینٹروپی کی حد جو عام ڈیٹا استعمال کرتے ہیں (ڈیفالٹ 7.7 ہے). اس تناظر میں، اینٹروپی اسکین ہونے والی فائل کے مواد کی شینن اینٹروپی ہے. جب اینٹروپی کی حد اور اینٹروپی فائل کے سائز کی حد دونوں سے تجاوز کر جائے تو، غلط مثبت کے خطرے کو کم کرنے کے لیے، کچھ دستخطوں کو نظر انداز کر دیا جائے گا جو عام ڈیٹا کا استعمال کرتے ہیں.</li></ul></div>

##### <div dir="rtl">"entropy_filesize_limit" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>عام ڈیٹا استعمال کرنے والے دستخطوں کے لیے اینٹروپی فائل سائز کی حد (ڈیفالٹ 256KB ہے). جب اینٹروپی کی حد اور اینٹروپی فائل کے سائز کی حد دونوں سے تجاوز کر جائے تو، غلط مثبت کے خطرے کو کم کرنے کے لیے، کچھ دستخطوں کو نظر انداز کر دیا جائے گا جو عام ڈیٹا کا استعمال کرتے ہیں.</li></ul></div>

#### <div dir="rtl">"quarantine" (قسم)<br /></div>
<div dir="rtl">سنگرودھ کے لیے کنفگریشنات.<br /><br /></div>

##### <div dir="rtl">"quarantine_key" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>phpMussel مسدود فائل اپلوڈز کو الگ تھلگ کرنے کے قابل ہے، اگر یہ وہ چیز ہے جو آپ چاہتے ہیں. صرف دل کی گہرائیوں سے کسی بھی پرچم لگایا کوشش کی فائل اپ لوڈ اس فعالیت کو غیر فعال کر چھوڑ دینا چاہیے تجزیہ کرنے میں کوئی دلچسپی کے بغیر ان کی ویب سائٹ یا ہوسٹنگ ماحول کی حفاظت کے لیے چاہتے ہیں کہ phpMussel کے آرام دہ اور پرسکون صارفین، لیکن میلویئر کی تحقیق کے لیے یا اسی طرح کے پرچم لگائے کوشش کی فائل اپ لوڈ کی مزید تجزیہ کرنے میں دلچسپی رکھتے کسی بھی صارفین ایسی چیزوں کو اس فعالیت کو چالو کرنا چاہیے. فلیگ شدہ فائل اپ لوڈز کو قرنطین کرنا بعض اوقات غلط مثبتات کو ڈیبگ کرنے میں بھی معاون ثابت ہوتا ہے. سنگرودھ فعالیت کو غیر فعال کرنے کے لیے، بس <code dir="ltr">quarantine_key</code> کے ہدایت خالی چھوڑ دیں، یا یہ کہ ہدایت کے مندرجات کو مٹانے یہ پہلے سے خالی نہیں ہے. سنگرودھ فعالیت کو چالو کرنے کے لیے، ہدایت میں کچھ قیمت درج کریں. <code dir="ltr">quarantine_key</code> کے ممکنہ حملہ آوروں کی طرف سے اور سنگرودھ کے اندر اندر ذخیرہ کردہ ڈیٹا کی کسی بھی ممکنہ پھانسی کی روک تھام کا ایک ذریعہ کے طور پر استحصال کیا جا رہا ہے سے قرنطینہ فعالیت کی روک تھام کا ایک ذریعہ کے طور پر ضرورت سنگرودھ فعالیت کا ایک اہم حفاظتی خصوصیت ہے. <code dir="ltr">quarantine_key</code> کے آپ کے پاس ورڈ کے طور پر اسی انداز میں علاج کیا جانا چاہیے: اب بہتر ہے، اور مضبوطی سے اس کی حفاظت. بہترین اثر کے لیے، کے ساتھ مل کر میں استعمال کرتے ہیں <code dir="ltr">delete_on_sight</code>.</li></ul></div>

##### <div dir="rtl">"quarantine_max_filesize" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>فائلوں کی زیادہ سے زیادہ قابل اجازت فائل قرنطینہ جائے. متعین قدر سے بڑی فائلوں قرنطینہ نہیں رکھا جائے گا. یہ ہدایت کسی بھی ممکنہ حملہ آوروں کے ممکنہ طور پر اپنے ہوسٹنگ سروس پر رن دور ڈیٹا کے استعمال کے باعث ناپسندیدہ اعداد و شمار کے ساتھ آپ کے سنگرودھ سیلاب کے لیے یہ زیادہ مشکل بنانے کا ایک ذریعہ کے طور پر اہم ہے. پہلے سے طے شدہ = 2MB.</li></ul></div>

##### <div dir="rtl">"quarantine_max_usage" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>زیادہ سے زیادہ میموری کا استعمال سنگرودھ کے لیے کی اجازت دی. سنگرودھ طرف سے استعمال کیا کل میموری اس قیمت تک پہنچ جاتا ہے تو، استعمال کیا کل میموری اب کوئی اس قیمت تک پہنچ جاتا ہے جب تک قدیم ترین قرنطینہ فائلوں کو خارج کر دیا جائے گا. یہ ہدایت کسی بھی ممکنہ حملہ آوروں کے ممکنہ طور پر اپنے ہوسٹنگ سروس پر رن دور ڈیٹا کے استعمال کے باعث ناپسندیدہ اعداد و شمار کے ساتھ آپ کے سنگرودھ سیلاب کے لیے یہ زیادہ مشکل بنانے کا ایک ذریعہ کے طور پر اہم ہے. پہلے سے طے شدہ = 64MB.</li></ul></div>

##### <div dir="rtl">"quarantine_max_files" <code dir="ltr">[int]</code><br /></div>
<div dir="rtl"><ul><li>قرنطین میں موجود فائلوں کی زیادہ سے زیادہ تعداد. جب قرنطین میں نئی فائلوں کو شامل کیا جاتا ہے تو، اگر یہ نمبر تجاوز کردی جاتی ہے تو، پرانی فائلوں کو حذف کر دیا جائے گا جب باقی باقی اب اس نمبر سے زیادہ نہیں ہیں. پہلے سے طے شدہ = 100.</li></ul></div>

#### <div dir="rtl">"virustotal" (قسم)<br /></div>
<div dir="rtl">Virus Total انضمام کی کنفگریشنات.<br /><br /></div>

##### <div dir="rtl">"vt_public_api_key" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>اختیاری، phpMussel وائرس، trojans، میلویئر اور دیگر خطرات کے خلاف تحفظ کی ایک بہت بڑھا سطح فراہم کرنے کے لیے ایک طریقہ کے طور پر وائرس کل API کا استعمال کرتے ہوئے فائلوں کو اسکین کرنے کے قابل ہے. بطور ڈیفالٹ، سکیننگ فائلوں وائرس کل API کا استعمال غیر فعال ہے. یہ فعال کرنے کے لیے، وائرس کل سے ایک API کلید درکار ہے. اہم فائدہ کی وجہ سے اس سے آپ کے لیے میں انتہائی چالو کرنے کی سفارش کرتے ہیں کہ یہ ے کچھ فراہم کر سکتا ہے. براہ کرم آگاہ رہیں، تاہم، کہ وائرس کل API استعمال کرنے کے لیے، آپ <strong><em> پر ضروری ہے </em></strong> کو ان کے سروس کی شرائط سے اتفاق کرتا ہوں اور آپ <strong><em>پر ضروری ہے</em></strong> مطابق وائرس کل دستاویزات کی طرف سے بیان کو تمام ہدایات پر عمل! آپ پڑھیں اور وائرس کل اور اس API کے سروس کی شرائط سے اتفاق کرتا ہوں: آپ جب تک یہ انضمام خصوصیت کو استعمال کرنے کی اجازت نہیں ہے. تم نے پڑھا ہے اور آپ کو ایک کم از کم، سمجھنے، وائرس کل پبلک API دستاویزات کے (بعد "VirusTotal کی عوامی API V2.0" سب کچھ لیکن "فہرست" سے پہلے) تمہید.</li></ul></div>

<div dir="rtl">بھی دیکھو:<ul dir="rtl">
<li><a dir="ltr" href="https://www.virustotal.com/en/about/terms-of-service/">Terms of Service</a></li>
<li><a dir="ltr" href="https://developers.virustotal.com/reference">Getting started</a></li>
</ul></div>

##### <div dir="rtl">"vt_suspicion_level" <code dir="ltr">[int]</code><br /></div>
<div dir="rtl"><ul><li>بطور ڈیفالٹ، phpMussel جس فائلوں کی یہ "مشکوک" سمجھتی ہے کہ ان فائلوں کو وائرس کل API کا استعمال کرتے ہوئے کو سکین کرتا ہے کو محدود کریں گے. آپ اختیاری <code dir="ltr">vt_suspicion_level</code> کے ہدایت کی قدر میں تبدیلی کرتے ہوئے اس پابندی کو ایڈجسٹ کر سکتے ہیں.</li></ul></div>

```
vt_suspicion_level
├─0 ("صرف heuristic وزن کے ساتھ فائلیں کو اسکین کریں."): فائلوں کو صرف اس صورت میں اسکین کیا جائے
│ heuristic وزن واقع ہوا ہے. ایسا ان دستخطوں کی
│ وجہ سے ہو سکتا ہے جو انگلیوں کے نشانات
│ پکڑتے ہیں جو انفیکشن کی تجویز کرتے ہیں
│ لیکن جو انفیکشن کی ضمانت نہیں دیتے. جب
│ نتائج شک کا جواز پیش کرتے ہیں لیکن کوئی
│ یقین فراہم نہیں کرتے ہیں، تو تلاش دوسری
│ رائے فراہم کرنے کے لیے کام کر سکتی ہے.
├─1 ("heuristic وزن کے ساتھ فائلیں، قابل عمل فائلیں، اور فائلیں ممکنہ طور پر قابل عمل ڈیٹا پر مشتمل ہیں کو اسکین کریں."): ایسی فائلوں میں Windows PE فائلیں، Linux ELF
│ فائلیں، Mach-O فائلیں، DOCX فائلیں، ZIP فائلیں
│ وغیرہ شامل ہیں.
└─2 (تمام فائلوں کو اسکین کریں.)
```

##### <div dir="rtl">"vt_weighting" <code dir="ltr">[int]</code><br /></div>
<div dir="rtl"><ul><li>phpMussel detections کر کے طور پر یا پتہ لگانے weighting کے طور وائرس کل API کا استعمال کرتے ہوئے سکیننگ کے نتائج کو درخواست دینی چاہیے؟ (اور بدنیتی پر مبنی فائلوں کی ایک بڑی تعداد پکڑے جانے لہذا میں) ایک سے زیادہ کے انجن کو استعمال کرتے ہوئے (جیسا وائرس کل کرتا ہے) ایک فائل کو سکین ایک اضافہ کا پتہ لگانے کی شرح کے نتیجے چاہیے، اگرچہ، یہ بھی جھوٹے کی زیادہ تعداد کے نتیجے کر سکتے ہیں، کیونکہ یہ ہدایت موجود ہے، مثبت ہے، اور اس وجہ سے، کچھ حالات میں، سکیننگ کے نتائج بہتر ایک حتمی نتیجے پر اس اعتماد کا سکور کے طور پر کی بجائے استعمال کیا جا سکتا ہے. 0 کی قدر استعمال کیا جاتا ہے تو، وائرس کل API کا استعمال کرتے ہوئے سکیننگ کے نتائج کسی بھی انجن وائرس کل پرچم فائل کو بدنیتی پر مبنی ہونے کے طور پر سکین کیا جا رہا ہے کی طرف سے استعمال کیا جاتا ہے تو، detections کر کے طور پر لاگو کیا جائے گا، اور اس وجہ سے، phpMussel بدنیتی پر مبنی ہونے کے لیے فائل پر غور کریں گے. کسی دوسرے کی قدر استعمال کیا جاتا ہے تو، وائرس کل API کا استعمال کرتے ہوئے سکیننگ کے نتائج کا پتہ لگانے weighting کے طور پر لاگو کیا جائے گا، اور اس وجہ سے، فائل پرچم کہ وائرس کل کی طرف سے استعمال کے انجن کی تعداد سکین کیا جا رہا ہے درنساوناپورن ہونے (ایک اعتماد سکور کے طور پر کام کرے گا کے طور پر یا پتہ لگانے weighting کے) کے لیے ہے یا نہیں کی فائل کو سکین کیا جا رہا phpMussel طرف بدنیتی پر مبنی سمجھا جانا چاہیے (استعمال کیا کم از کم اعتماد کی نمائندگی کریں گے ویلیو سکور یا کنفگریشن میں کی ضرورت وزن بدنیتی پر مبنی سمجھا جائے). 0 کی قدر سے طے شدہ کی طرف سے استعمال کیا جاتا ہے.</li></ul></div>

##### <div dir="rtl">"vt_quota_rate" <code dir="ltr">[int]</code><br /></div>
<div dir="rtl"><ul><li>وائرس کل API دستاویزات کے مطابق، "یہ کسی بھی 1 منٹ ٹائم فریم میں کسی بھی نوعیت کی زیادہ سے زیادہ 4 درخواستوں تک محدود ہے. آپ کو ایک honeyclient، honeypot یا نہ صرف VirusTotal کی کرنے کے لیے وسائل فراہم کرنے کے لیے کی جا رہی ہے کہ کسی دوسرے آٹومیشن چلاتے ہیں تو رپورٹیں آپ کو ایک اعلی کی درخواست کی شرح کوٹہ "کے حقدار ہیں بازیافت. بطور ڈیفالٹ، phpMussel سختی سے ان حدود پر عمل کرے گا، لیکن ان کی شرح کوٹہ کے امکان میں اضافہ کیا جا رہا ہے کی وجہ سے، ان دو ہدایات آپ اس پر کیا عمل کرنا چاہیے محدود کرنے کے طور phpMussel ہدایت کرنے کے لیے ایک وسیلہ کے طور پر فراہم کی جاتی ہیں. آپ / جب تک، ایسا کرنے کی ہدایت کی گئی ہے، یہ ہے، آپ کو ان اقدار میں اضافہ کرنے کے لیے سفارش کی نہیں ہے، لیکن آپ کو / تو آپ کی شرح کوٹہ پہنچنے سے متعلق سامنا کرنا پڑا مسائل کردینے گھٹ ان اقدار <strong><em>ہو سکتا ہے</em></strong> کو کبھی کبھی ان مسائل سے نمٹنے میں آپ کی مدد. آپ کی شرح کی حد <code dir="ltr">vt_quota_rate</code> کے کسی بھی میں کسی بھی نوعیت کی درخواستوں <code dir="ltr">vt_quota_time</code> کے لمحے وقت کی حد کے طور پر مقرر کیا جاتا ہے.</li></ul></div>

##### <div dir="rtl">"vt_quota_time" <code dir="ltr">[int]</code><br /></div>
<div dir="rtl"><ul><li>(مندرجہ بالا وضاحت ملاحظہ کریں).</li></ul></div>

#### <div dir="rtl">"urlscanner" (قسم)<br /></div>
<div dir="rtl">URL سکینر کی کنفگریشنات.<br /><br /></div>

##### <div dir="rtl">"google_api_key" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>ضروری API کلید وضاحت کی گئی ہے جب گوگل محفوظ براؤزنگ API کو API لک اپ کو فعال کرتا ہے.</li></ul></div>

<div dir="rtl">بھی دیکھو:<ul dir="rtl">
<li><a dir="ltr" href="https://console.developers.google.com/">Google API Console</a></li>
</ul></div>

##### <div dir="rtl">"maximum_api_lookups" <code dir="ltr">[int]</code><br /></div>
<div dir="rtl"><ul><li>انفرادی اسکین iteration کے مطابق انجام دینے کے لیے API لک اپ کی زیادہ سے زیادہ قابل اجازت تعداد. ہر اضافی API لک اپ ہر ایک اسکین تکرار مکمل کرنے کی ضرورت کل وقت کا اضافہ کریں گے، لہذا آپ کو مجموعی طور پر اسکین کے عمل کو تیز کرنے کے لیے ایک حد مقرر کر سکتے ہیں. 0 مقرر کرتے وقت، کوئی ایسی زیادہ سے زیادہ قابل اجازت تعداد میں لاگو کیا جائے گا. پہلے سے طے شدہ کی طرف سے 10 سیٹ کریں.</li></ul></div>

##### <div dir="rtl">"maximum_api_lookups_response" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>API لک اپ کی زیادہ سے زیادہ قابل اجازت تعداد سے تجاوز کر جاتا ہے تو کیا کیا جائے؟ False (جھوٹی) = کچھ بھی نہیں (پروسیسنگ جاری رہے) [پہلے سے طے شدہ] ہو؛ True (سچے) = فلیگ / فائل بلاک.</li></ul></div>

##### <div dir="rtl">"cache_time" <code dir="ltr">[int]</code><br /></div>
<div dir="rtl"><ul><li>کب تک (سیکنڈوں میں) API لک اپ کے نتائج کے لیے محفوظ ہو جائے چاہیے؟ پہلے سے طے شدہ 3600 سیکنڈ ہے (1 گھنٹہ).</li></ul></div>

#### <div dir="rtl">"legal" (قسم)<br /></div>
<div dir="rtl">قانونی تقاضوں کے لیے کنفگریشنات.<br /><br /></div>

##### <div dir="rtl">"pseudonymise_ip_addresses" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>لاگ ان کرتے وقت IP پتوں کو pseudonymise کریں؟ True (سچ) = جی ہاں [پہلے سے طے شدہ]؛ False (جھوٹ) = نہیں.</li></ul></div>

##### <div dir="rtl">"privacy_policy" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>کسی بھی پیدا کردہ صفحات کے فوٹر میں ظاہر ہونے والی متعلقہ رازداری کی پالیسی کا پتہ. ایک URL کی وضاحت کریں، یا غیر فعال کرنے کے لیے خالی چھوڑ دیں.</li></ul></div>

#### <div dir="rtl">"supplementary_cache_options" (قسم)<br /></div>
<div dir="rtl">ضمنی کیشے کے اختیارات. نوٹ: ان اقدار کو تبدیل کرنے سے آپ ممکنہ طور پر لاگ آؤٹ ہو سکتے ہیں.<br /><br /></div>

##### <div dir="rtl">"prefix" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>یہاں بیان کردہ قدر کو تمام کیش انٹری کیز کے ساتھ پہلے سے جوڑا جائے گا. پہلے سے طے شدہ = "phpMussel_". جب ایک ہی سرور پر متعدد تنصیبات موجود ہوں، تو یہ ان کے کیچز کو ایک دوسرے سے الگ رکھنے کے لیے مفید ہو سکتا ہے.</li></ul></div>

##### <div dir="rtl">"enable_apcu" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>اس کی وضاحت کرتا ہے کہ کیش کے لیے APCu استعمال کرنا چاہے. پہلے سے طے شدہ = True (سچ).</li></ul></div>

##### <div dir="rtl">"enable_memcached" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>اس کی وضاحت کرتا ہے کہ کیش کے لیے Memcached استعمال کرنا چاہے. پہلے سے طے شدہ = False (جھوٹ).</li></ul></div>

##### <div dir="rtl">"enable_redis" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>اس کی وضاحت کرتا ہے کہ کیش کے لیے Redis استعمال کرنا چاہے. پہلے سے طے شدہ = False (جھوٹ).</li></ul></div>

##### <div dir="rtl">"enable_pdo" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>اس کی وضاحت کرتا ہے کہ کیش کے لیے PDO استعمال کرنا چاہے. پہلے سے طے شدہ = False (جھوٹ).</li></ul></div>

##### <div dir="rtl">"memcached_host" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>Memcached کے میزبان نام. پہلے سے طے شدہ = localhost.</li></ul></div>

##### <div dir="rtl">"memcached_port" <code dir="ltr">[int]</code><br /></div>
<div dir="rtl"><ul><li>Memcached کے لیے بندرگاہ. پہلے سے طے شدہ = "11211".</li></ul></div>

##### <div dir="rtl">"redis_host" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>Redis کے میزبان نام. پہلے سے طے شدہ = localhost.</li></ul></div>

##### <div dir="rtl">"redis_port" <code dir="ltr">[int]</code><br /></div>
<div dir="rtl"><ul><li>Redis کے لیے بندرگاہ. پہلے سے طے شدہ = "6379".</li></ul></div>

##### <div dir="rtl">"redis_timeout" <code dir="ltr">[float]</code><br /></div>
<div dir="rtl"><ul><li>Redis کے لیے ٹائم آؤٹ. پہلے سے طے شدہ = "2.5".</li></ul></div>

##### <div dir="rtl">"redis_database_number" <code dir="ltr">[int]</code><br /></div>
<div dir="rtl"><ul><li>Redis ڈیٹا بیس نمبر. پہلے سے طے شدہ = 0. نوٹ: Redis Cluster کے ساتھ 0 کے علاوہ دیگر اقدار استعمال نہیں کر سکتے.</li></ul></div>

##### <div dir="rtl">"pdo_dsn" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>PDO کے لیے DSN. پہلے سے طے شدہ = "mysql:dbname=phpmussel;host=localhost;port=3306".</li></ul></div>

__FAQ.__ <em><a href="https://github.com/phpMussel/Docs/blob/master/readme.ur.md#user-content-HOW_TO_USE_PDO" hreflang="ur-PK">"PDO DSN" کیا ہے؟ میں phpMussel کے ساتھ PDO کیسے استعمال کرسکتا ہوں؟</a></em>

##### <div dir="rtl">"pdo_username" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>PDO کے لیے صارف نام.</li></ul></div>

##### <div dir="rtl">"pdo_password" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>PDO کے لیے پاس ورڈ.</li></ul></div>

#### <div dir="rtl">"frontend" (قسم)<br /></div>
<div dir="rtl">سامنے کے آخر کے لیے کنفگریشنات.<br /><br /></div>

##### <div dir="rtl">"frontend_log" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>فرنٹ اینڈ لاگ ان کوششوں کی لاگنگ کے لیے فائل. ایک فائل کا نام کی وضاحت کریں، یا غیر فعال کرنے کو خالی چھوڑ.</li></ul></div>

مفید مشورہ: آپ ٹائم فارمیٹ پلیس ہولڈرز کا استعمال کرکے لاگ فائلوں کے ناموں کے ساتھ تاریخ/وقت کی معلومات منسلک کرسکتے ہیں. دستیاب وقت کی شکل کے پلیس ہولڈرز <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format"><code dir="ltr">time_format⬅core</code></a> پر دکھائے جاتے ہیں.

##### <div dir="rtl">"max_login_attempts" <code dir="ltr">[int]</code><br /></div>
<div dir="rtl"><ul><li>لاگ ان کوششوں کی زیادہ سے زیادہ تعداد (سامنے کے آخر میں). پہلے سے طے شدہ = 5.</li></ul></div>

##### <div dir="rtl">"numbers" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>آپ کس طرح تعداد میں ظاہر کرنے کے لیے پسند کرتے ہیں؟ مثال کے طور پر منتخب کریں جو آپ کے لیے سب سے زیادہ درست نظر آتے ہیں.</li></ul></div>

```
numbers
├─Arabic-1 ("١٢٣٤٥٦٧٫٨٩")
├─Arabic-2 ("١٬٢٣٤٬٥٦٧٫٨٩")
├─Arabic-3 ("۱٬۲۳۴٬۵۶۷٫۸۹")
├─Arabic-4 ("۱۲٬۳۴٬۵۶۷٫۸۹")
├─Armenian ("Ճ̅Ի̅Գ̅ՏՇԿԷ")
├─Base-12 ("4b6547.a8")
├─Base-16 ("12d687.e3")
├─Bengali-1 ("১২,৩৪,৫৬৭.৮৯")
├─Burmese-1 ("၁၂၃၄၅၆၇.၈၉")
├─China-1 ("123,4567.89")
├─Chinese-Simplified ("一百二十三万四千五百六十七点八九")
├─Chinese-Simplified-Financial ("壹佰贰拾叁萬肆仟伍佰陆拾柒点捌玖")
├─Chinese-Traditional ("一百二十三萬四千五百六十七點八九")
├─Chinese-Traditional-Financial ("壹佰貳拾叄萬肆仟伍佰陸拾柒點捌玖")
├─Fullwidth ("１２３４５６７.８９")
├─Geez ("፻፳፫፼፵፭፻፷፯")
├─Hebrew ("א׳׳ב׳קג׳יד׳ךסז")
├─India-1 ("12,34,567.89")
├─India-2 ("१२,३४,५६७.८९")
├─India-3 ("૧૨,૩૪,૫૬૭.૮૯")
├─India-4 ("੧੨,੩੪,੫੬੭.੮੯")
├─India-5 ("೧೨,೩೪,೫೬೭.೮೯")
├─India-6 ("౧౨,౩౪,౫౬౭.౮౯")
├─Japanese ("百万二十万三万四千五百六十七・八九分")
├─Javanese ("꧑꧒꧓꧔꧕꧖꧗.꧘꧙")
├─Khmer-1 ("១.២៣៤.៥៦៧,៨៩")
├─Lao-1 ("໑໒໓໔໕໖໗.໘໙")
├─Latin-1 ("1,234,567.89")
├─Latin-2 ("1 234 567.89")
├─Latin-3 ("1.234.567,89")
├─Latin-4 ("1 234 567,89")
├─Latin-5 ("1,234,567·89")
├─Mayan ("𝋧𝋮𝋦𝋨𝋧.𝋱𝋰")
├─Mongolian ("᠑᠒᠓᠔᠕᠖᠗.᠘᠙")
├─NoSep-1 ("1234567.89")
├─NoSep-2 ("1234567,89")
├─Odia ("୧୨୩୪୫୬୭.୮୯")
├─Roman ("M̅C̅C̅X̅X̅X̅I̅V̅DLXVII")
├─SDN-Dwiggins ("4E6,547;X8")
├─SDN-Pitman ("4↋6,547;↊8")
├─Tamil ("௲௲௨௱௲௩௰௲௪௲௫௱௬௰௭")
├─Thai-1 ("๑,๒๓๔,๕๖๗.๘๙")
├─Thai-2 ("๑๒๓๔๕๖๗.๘๙")
└─Tibetan ("༡༢༣༤༥༦༧.༨༩")
```

##### <div dir="rtl">"default_algo" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>یہ بتاتا ہے کہ تمام مستقبل کے پاس ورڈز اور سیشنز کے لیے کون سا الگورتھم استعمال کرنا ہے.</li></ul></div>

```
default_algo
├─PASSWORD_DEFAULT ("PASSWORD_DEFAULT")
├─PASSWORD_BCRYPT ("PASSWORD_BCRYPT")
├─PASSWORD_ARGON2I ("PASSWORD_ARGON2I")
└─PASSWORD_ARGON2ID ("PASSWORD_ARGON2ID (PHP >= 7.3.0)")
```

##### <div dir="rtl">"theme" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>فرنٹ اینڈ کے لیے استعمال کرنے والی تھیم.</li></ul></div>

```
theme
├─default ("Default")
├─bluemetal ("Blue Metal")
├─fullmoon ("Full Moon")
├─moss ("Moss")
├─primer ("Primer")
├─primerdark ("Primer Dark")
├─rbi ("Red-Blue Inverted")
├─slate ("Slate")
└─…دیگر
```

##### <div dir="rtl">"theme_mode" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>فرنٹ اینڈ کے لیے استعمال کرنے والی تھیم کے لیے موڈ.</li></ul></div>

```
theme_mode
├─normal ("نارمل")
└─inverted ("الٹا")
```

##### <div dir="rtl">"magnification" <code dir="ltr">[float]</code><br /></div>
<div dir="rtl"><ul><li>فونٹ اضافہ. پہلے سے طے شدہ = 1.</li></ul></div>

##### <div dir="rtl">"custom_header" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>تمام فرنٹ اینڈ پیجز کے شروع میں HTML کے بطور داخل کیا گیا. اگر آپ ویب سائٹ کا لوگو، پرسنلائزڈ ہیڈر، اسکرپٹس، وغیرہ شامل کرنا چاہتے ہیں، تو یہ مفید ہو سکتا ہے.</li></ul></div>

##### <div dir="rtl">"custom_footer" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>تمام فرنٹ اینڈ پیجز کے آخر میں HTML کے بطور داخل کیا گیا. اگر آپ قانونی نوٹس، رابطہ لنک، کاروباری معلومات، وغیرہ شامل کرنا چاہتے ہیں، تو یہ مفید ہو سکتا ہے.</li></ul></div>

#### <div dir="rtl">"web" (قسم)<br /></div>
<div dir="rtl">اپ لوڈ ہینڈلر کے لیے کنفگریشنات.<br /><br /></div>

##### <div dir="rtl">"uploads_log" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>جہاں تمام مسدود شدہ اپ لوڈز لاگ ان ہوجائیں. ایک فائل کا نام کی وضاحت کریں، یا غیر فعال کرنے کو خالی چھوڑ.</li></ul></div>

مفید مشورہ: آپ ٹائم فارمیٹ پلیس ہولڈرز کا استعمال کرکے لاگ فائلوں کے ناموں کے ساتھ تاریخ/وقت کی معلومات منسلک کرسکتے ہیں. دستیاب وقت کی شکل کے پلیس ہولڈرز <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format"><code dir="ltr">time_format⬅core</code></a> پر دکھائے جاتے ہیں.

##### <div dir="rtl">"forbid_on_block" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>phpMussel فائل اپ بلاک کر کے پیغام کے ساتھ 403 ہیڈرز بھیجیں، یا کے ساتھ معمول کے 200 OK رہنا چاہیے؟ False (جھوٹی) = نہیں (200)؛ True (سچے) = جی ہاں (403) [پہلے سے طے شدہ].</li></ul></div>

##### <div dir="rtl">"unsupported_media_type_header" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>کیا بلیک لسٹ فائل ٹائپ کی وجہ سے اپ لوڈز بلاک ہونے پر phpMussel کو 415 ہیڈر بھیجنا چاہیے؟ جب سچ ہے تو، یہ کنفگریشن <code dir="ltr">forbid_on_block</code> کو خارج کردیتا ہے. False (جھوٹی) = نہیں [پہلے سے طے شدہ]؛ True (سچے) = جی ہاں.</li></ul></div>

##### <div dir="rtl">"max_uploads" <code dir="ltr">[int]</code><br /></div>
<div dir="rtl"><ul><li>فائلوں کی زیادہ سے زیادہ قابل اجازت تعداد میں فائلوں کو اپ لوڈ اسکین اسکین اسقاط اور صارف کو وہ ایک ہی بار میں بہت زیادہ اپ لوڈ کر رہے ہیں مطلع کرنے سے پہلے دوران اسکین کرنے کے! ایک نظریاتی حملے ہیں جس کے تحت ایک حملہ آور ایک پیسنے رک PHP عمل کو سست کرنے phpMussel اوور لوڈنگ کی طرف سے آپ کے سسٹم یا CMS DDOS کرنے کی کوشش کے خلاف تحفظ فراہم کرتا ہے. تجویز کردہ: 10. آپ کو بڑھانے یا اس نمبر سے آپ ہارڈ ویئر کی رفتار پر منحصر ہے کو کم کر سکتے ہیں. کہ اس نمبر کے لیے اکاؤنٹ یا ابلیھاگاروں کے مندرجات شامل نہیں ہے یاد رکھیں کہ..</li></ul></div>

##### <div dir="rtl">"ignore_upload_errors" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>جب تک یہ آپ کی مخصوص نظام پر phpMussel کا صحیح فعالیت کے لیے ضروری ہے یہ ہدایت عام طور پر غیر فعال کر دیا جائے چاہیے. عام طور پر، جب معذور، phpMussel میں عناصر کی موجودگی کا پتہ لگاتا ہے جب <code dir="ltr">$_FILES</code> <code dir="ltr">array()</code>، یہ phpMussel ایک غلطی پیغام واپس آ جائیں گے، ان عناصر کو خالی یا خالی ہو تو، فائلوں ان عناصر کی نمائندگی کرتے ہیں کی ایک اسکین شروع کرنے کی کوشش کرتے ہیں، اور کرے گا. یہ phpMussel لیے مناسب رویہ ہے. تاہم، کچھ CMS کے لیے، میں خالی عناصر <code dir="ltr">$_FILES</code> وہاں نہ کوئی بھی ہوتے ہیں تو اس صورت میں، phpMussel لیے عام رویہ ان لوگوں CMS کے عام رویے کے ساتھ مداخلت کی جائے گی رپورٹ کیا جا سکتا ہے ان لوگوں کے CMS، یا غلطیوں کے قدرتی رویے کے نتیجے میں ہو سکتا ہے. ایک ایسی صورت حال نے اس وقت ہوتی ہے، تو اس اختیار کو چالو کرنے کے، phpMussel طرح خالی عناصر کے لیے علاحدہ اسکین کی ضرورت شروع کرنے کی کوشش نہ کرنے کی ہدایت دیں گے، اس طرح کے صفحے کی درخواست کے تسلسل کی اجازت دی چلا جب ان کو نظر انداز اور کسی بھی متعلقہ خرابی کے پیغامات واپس نہیں کرنا. False (جھوٹی) = بند کر؛ True (سچے) = چالو کر دیا.</li></ul></div>

##### <div dir="rtl">"theme" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>بلاک ایونٹس کے لیے استعمال کرنے والی تھیم.</li></ul></div>

```
theme
├─default ("Default")
├─bluemetal ("Blue Metal")
├─fullmoon ("Full Moon")
├─moss ("Moss")
├─primer ("Primer")
├─primerdark ("Primer Dark")
├─rbi ("Red-Blue Inverted")
├─slate ("Slate")
└─…دیگر
```

##### <div dir="rtl">"theme_mode" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>بلاک ایونٹس کے لیے تھیم کا استعمال کرنے کا موڈ.</li></ul></div>

```
theme_mode
├─normal ("نارمل")
└─inverted ("الٹا")
```

##### <div dir="rtl">"magnification" <code dir="ltr">[float]</code><br /></div>
<div dir="rtl"><ul><li>فونٹ اضافہ. پہلے سے طے شدہ = 1.</li></ul></div>

##### <div dir="rtl">"custom_header" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>تمام "اپ لوڈ کریں تردید" صفحات کے شروع میں بطور HTML داخل کیا گیا. اگر آپ ویب سائٹ کا لوگو، پرسنلائزڈ ہیڈر، اسکرپٹس، وغیرہ شامل کرنا چاہتے ہیں، تو یہ مفید ہو سکتا ہے.</li></ul></div>

##### <div dir="rtl">"custom_footer" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>تمام "اپ لوڈ کریں تردید" صفحات کے آخر میں بطور HTML داخل کیا گیا. اگر آپ قانونی نوٹس، رابطہ لنک، کاروباری معلومات، وغیرہ شامل کرنا چاہتے ہیں، تو یہ مفید ہو سکتا ہے.</li></ul></div>

#### <div dir="rtl">"phpmailer" (قسم)<br /></div>
<div dir="rtl">PHPMailer کی کنفگریشنات (دو عنصر کی توثیق اور ای میل اطلاعات کے لیے استعمال کیا جاتا ہے).<br /><br /></div>

##### <div dir="rtl">"event_log" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>PHPMailer کے سلسلے میں تمام واقعات کو لاگ ان کرنے کے لیے ایک فائل. ایک فائل کا نام کی وضاحت کریں، یا غیر فعال کرنے کو خالی چھوڑ.</li></ul></div>

مفید مشورہ: آپ ٹائم فارمیٹ پلیس ہولڈرز کا استعمال کرکے لاگ فائلوں کے ناموں کے ساتھ تاریخ/وقت کی معلومات منسلک کرسکتے ہیں. دستیاب وقت کی شکل کے پلیس ہولڈرز <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format"><code dir="ltr">time_format⬅core</code></a> پر دکھائے جاتے ہیں.

##### <div dir="rtl">"enable_two_factor" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>یہ تعین کرتا ہے کہ 2FA استعمال کیا جانا چاہیے.</li></ul></div>

##### <div dir="rtl">"enable_notifications" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>اگر اپ لوڈ بند ہونے پر آپ ای میل کے ذریعہ مطلع کرنا چاہتے ہیں تو، وصول کنندہ کا ای میل پتہ یہاں بتائیں.</li></ul></div>

##### <div dir="rtl">"skip_auth_process" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>جب <code dir="ltr">true</code>، SMTP کی تصدیق کے عمل کو چھوڑ دیا گیا ہے. اس سے بچنا چاہیے. اگر عمل ختم ہو جاتا ہے تو، آؤٹ باؤنڈ ای میل MITM حملوں سے بے نقاب ہوسکتا ہے. مخصوص معاملات میں ضروری ہوسکتا ہے (مثال کے طور پر، جب SMTP سرور مناسب طریقے سے منسلک نہیں کرے گا).</li></ul></div>

##### <div dir="rtl">"host" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>آؤٹ پاؤنڈ ای میل کے لیے استعمال کرنے کے لیے SMTP میزبان.</li></ul></div>

##### <div dir="rtl">"port" <code dir="ltr">[int]</code><br /></div>
<div dir="rtl"><ul><li>آؤٹ پاؤنڈ ای میل کے لیے استعمال کرنے کے لیے پورٹ نمبر. پہلے سے طے شدہ = 587.</li></ul></div>

##### <div dir="rtl">"smtp_secure" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>ای میل بھیجنے پر پروٹوکول استعمال کرنے کے لیے (TLS یا SSL).</li></ul></div>

```
smtp_secure
├─default ("-")
├─tls ("TLS")
└─ssl ("SSL")
```

##### <div dir="rtl">"smtp_auth" <code dir="ltr">[bool]</code><br /></div>
<div dir="rtl"><ul><li>کیا SMTP سیشن کو مستند کیا جاسکتا ہے؟ (عام طور پر اس کو نظر انداز کرنا چاہیے).</li></ul></div>

##### <div dir="rtl">"username" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>ای میل بھیجنے کے لیے صارف کا نام.</li></ul></div>

##### <div dir="rtl">"password" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>ای میل بھیجنے کے لیے پاس ورڈ.</li></ul></div>

##### <div dir="rtl">"set_from_address" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>ای میل بھیجنے کے لیے بھیجنے والے کا پتہ.</li></ul></div>

##### <div dir="rtl">"set_from_name" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>ای میل بھیجنے کے لیے بھیجنے کا نام.</li></ul></div>

##### <div dir="rtl">"add_reply_to_address" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>ای میل بھیجنے پر جواب کا پتہ.</li></ul></div>

##### <div dir="rtl">"add_reply_to_name" <code dir="ltr">[string]</code><br /></div>
<div dir="rtl"><ul><li>ای میل بھیجنے پر جواب کا نام.</li></ul></div>

---


### <div dir="rtl">۶. <a name="SECTION6"></a>دستخط فارمیٹ</div>

<div dir="rtl">دستخط فائل کے پہلے 9 بائٹس <code dir="ltr">[x0-x8]</code> <code dir="ltr">phpMussel</code> ہوتے ہیں، اور یہ "جادو نمبر" (magic number) کا کام کرتے ہیں تاکہ انہیں دستخط فائل کے طور پر پہچانا جا سکے (اس سے phpMussel کو غلطی سے ایسی فائلیں استعمال کرنے سے روکنے میں مدد ملتی ہے جو دستخط فائل نہیں ہیں)۔ اگلا بائٹ <code dir="ltr">[x9]</code> دستخط فائل کی قسم کی نشاندہی کرتا ہے، جو phpMussel کو دستخط فائل کو درست طور پر سمجھنے کے لیے معلوم ہونا ضروری ہے۔ درج ذیل اقسام کی دستخط فائلوں کو پہچانا جاتا ہے:<br /><br /></div>

&nbsp; <div dir="rtl" style="display:inline">قسم</div> | <div dir="rtl">بائٹ</div> | <div dir="rtl">تفصیل</div>
---|---|---
`General_Command_Detections` | `0?` | <div dir="rtl">CSV دستخط فائلوں کے لیے (اقدار کوما سے الگ کی گئی ہوں)۔ اقدار (دستخط) ہیکساڈیسیمل میں انکوڈ شدہ سٹرنگز ہیں جنہیں فائلوں میں تلاش کیا جاتا ہے۔ یہاں دستخطوں کے کوئی نام یا دیگر تفصیلات نہیں ہوتیں (صرف نشاندہی کے لیے سٹرنگز)۔</div>
`Filename` | `1?` | <div dir="rtl">فائل نام کے دستخطوں کے لیے۔</div>
`Hash` | `2?` | <div dir="rtl">ہیش دستخطوں کے لیے۔</div>
`Standard` | `3?` | <div dir="rtl">ان دستخط فائلوں کے لیے جو فائل کے مواد کے ساتھ براہ راست کام کرتی ہیں۔</div>
`Standard_RegEx` | `4?` | <div dir="rtl">ان دستخط فائلوں کے لیے جو فائل کے مواد کے ساتھ براہ راست کام کرتی ہیں۔ دستخطوں میں ریگولر ایکسپریشنز شامل ہو سکتی ہیں۔</div>
`Normalised` | `5?` | <div dir="rtl">ان دستخط فائلوں کے لیے جو ANSI نارمل شدہ فائل کے مواد کے ساتھ کام کرتی ہیں۔</div>
`Normalised_RegEx` | `6?` | <div dir="rtl">ان دستخط فائلوں کے لیے جو ANSI نارمل شدہ فائل کے مواد کے ساتھ کام کرتی ہیں۔ دستخطوں میں ریگولر ایکسپریشنز شامل ہو سکتی ہیں۔</div>
`HTML` | `7?` | <div dir="rtl">ان دستخط فائلوں کے لیے جو HTML نارمل شدہ فائل کے مواد کے ساتھ کام کرتی ہیں۔</div>
`HTML_RegEx` | `8?` | <div dir="rtl">ان دستخط فائلوں کے لیے جو HTML نارمل شدہ فائل کے مواد کے ساتھ کام کرتی ہیں۔ دستخطوں میں ریگولر ایکسپریشنز شامل ہو سکتی ہیں۔</div>
`PE_Extended` | `9?` | <div dir="rtl">ان دستخط فائلوں کے لیے جو PE میٹا ڈیٹا کے ساتھ کام کرتی ہیں (لیکن PE سیکشن میٹا ڈیٹا کے ساتھ نہیں)۔</div>
`PE_Sectional` | `A?` | <div dir="rtl">ان دستخط فائلوں کے لیے جو PE سیکشن میٹا ڈیٹا کے ساتھ کام کرتی ہیں۔</div>
`Complex_Extended` | `B?` | <div dir="rtl">ان دستخط فائلوں کے لیے جو phpMussel کی تیار کردہ توسیعی میٹا ڈیٹا پر مبنی مختلف قواعد کے ساتھ کام کرتی ہیں۔</div>
`URL_Scanner` | `C?` | <div dir="rtl">ان دستخط فائلوں کے لیے جو URL کے ساتھ کام کرتی ہیں۔</div>

<div dir="rtl">اگلا بائٹ <code dir="ltr">[x10]</code> ایک نئی لائن <code dir="ltr">[0A]</code> ہے، اور یہ phpMussel دستخط فائل کے ہیڈر کا اختتام ہے۔<br /><br /></div>

<div dir="rtl">اس کے بعد ہر غیر خالی لائن ایک دستخط یا ایک قاعدہ ہے۔ ہر دستخط یا قاعدہ ایک لائن پر ہوتا ہے۔ معاون دستخط فارمیٹس ذیل میں بیان کیے گئے ہیں۔<br /><br /></div>

<em>فائل نام کے دستخط</em>
<div dir="rtl">تمام فائل نام کے دستخط اس فارمیٹ پر عمل کرتے ہیں:<br /><br /></div>

`NAME:FNRX`

<div dir="rtl">یہاں NAME دستخط کا نام ہے اور FNRX فائل نام کی جانچ کے لیے ریگولر ایکسپریشن کا نمونہ ہے (انکوڈنگ کے بغیر)۔<br /><br /></div>

#### <div dir="rtl"><em>ہش دستخط</em></div>
<div dir="rtl">تمام ہیش دستخط اس فارمیٹ پر عمل کرتے ہیں:<br /><br /></div>

`HASH:FILESIZE:NAME`

<div dir="rtl">یہاں HASH پوری فائل کا ہیش ہے (عام طور پر MD5، SHA1 یا SHA256)، FILESIZE فائل کا کل حجم ہے اور NAME دستخط کا نام ہے۔<br /><br /></div>

<em>PE سیکشنل دستخط</em>
<div dir="rtl">تمام PE سیکشنل دستخط اس فارمیٹ پر عمل کرتے ہیں:<br /><br /></div>

`SIZE:HASH:NAME`

<div dir="rtl">یہاں HASH PE فائل کے ایک سیکشن کا MD5 ہیش ہے، SIZE اس سیکشن کا کل حجم ہے اور NAME دستخط کا نام ہے۔<br /><br /></div>

<em>PE توسیعی دستخط</em>
<div dir="rtl">تمام PE توسیعی دستخط اس فارمیٹ پر عمل کرتے ہیں:<br /><br /></div>

`$VAR:HASH:SIZE:NAME`

<div dir="rtl">یہاں $VAR جانچ کے لیے PE متغیر کا نام ہے، HASH اس متغیر کا MD5 ہیش ہے، SIZE متغیر کا کل حجم ہے اور NAME دستخط کا نام ہے۔<br /><br /></div>

<em>کمپلیکس توسیعی دستخط</em>
<div dir="rtl">کمپلیکس توسیعی دستخط phpMussel کی دیگر دستخط اقسام سے کافی مختلف ہیں، کیونکہ یہ کس چیز سے میل کھاتے ہیں اس کی وضاحت خود دستخط کرتے ہیں، اور یہ متعدد معیارات سے میل کھا سکتے ہیں۔ معیارات ";" سے الگ کیے جاتے ہیں، اور ہر معیار کی قسم اور ڈیٹا ":" سے الگ کیے جاتے ہیں، اس لیے ان دستخطوں کا فارمیٹ کچھ یوں ہوتا ہے:<br /><br /></div>

`$variable1:SOMEDATA;$variable2:SOMEDATA;SignatureName`

<div dir="rtl">دستیاب "میچ اقسام" ان متغیرات پر مبنی ہوتی ہیں جو ان دستخطوں کی کارروائی کے وقت اسکینر کو دستیاب ہوتے ہیں۔<br /><br /></div>

#### <div dir="rtl"><em>باقی سب کچھ</em></div>
<div dir="rtl">تمام دیگر دستخط اس فارمیٹ پر عمل کرتے ہیں:<br /><br /></div>

`NAME:HEX:FROM:TO`

<div dir="rtl">یہاں <code dir="ltr">NAME</code> دستخط کا نام ہے اور <code dir="ltr">HEX</code> فائل کے اس حصے کی ہیکساڈیسیمل انکوڈنگ ہے جس میں دستخط کا ہونا ضروری ہے۔ <code dir="ltr">FROM</code> اور <code dir="ltr">TO</code> اختیاری پیرامیٹرز ہیں جو بتاتے ہیں کہ ماخذ ڈیٹا میں کہاں سے جانچ شروع اور کہاں ختم کرنی ہے۔ جب انہیں حذف کر دیا جائے (یا جب یہ <code dir="ltr">*</code> ہوں)، تو کوئی پابندی لاگو نہیں ہوتی اور دستخط کو تمام ماخذ ڈیٹا کے خلاف جانچا جاتا ہے۔ جن دستخطوں میں ریگولر ایکسپریشنز شامل نہیں ہوتے، ان کے لیے <code dir="ltr">HEX</code> کو اختیاری طور پر <code dir="ltr">&gt;</code> بطور جدا کنندہ استعمال کرتے ہوئے متعدد حصوں میں تقسیم کیا جا سکتا ہے۔ ایسی صورت میں ہر حصہ اسی ترتیب سے ایک کے بعد ایک ملنا ضروری ہے۔<br /><br /></div>

<div dir="rtl">آفسیٹس ان ڈیٹا کے بائٹس میں گنے جاتے ہیں جن کے ساتھ دستخط فائل کام کرتی ہے (اوپر درج اقسام کے مطابق، خواہ وہ فائل کا مواد ہو، ANSI نارمل شدہ فائل کا مواد ہو، یا HTML نارمل شدہ فائل کا مواد ہو)۔ FROM اور TO کے لیے درج ذیل اقدار قبول کی جاتی ہیں:<br /><br /></div>

&nbsp; <div dir="rtl" style="display:inline">قدر</div> | <div dir="rtl">درست برائے</div> | <div dir="rtl">تفصیل</div>
---|---|---
`*` | FROM, TO | <div dir="rtl">کوئی پابندی نہیں۔</div>
`N` (پورا عدد) | FROM | <div dir="rtl">پہلے N بائٹس چھوڑ دیں۔</div>
`N` (پورا عدد) | TO | <div dir="rtl">صرف N بائٹس کی جانچ کریں، وہاں سے شروع کرتے ہوئے جہاں FROM آغاز رکھتا ہے (لہٰذا TO وہ بائٹس کی تعداد ہے جو FROM کے بعد جانچی جائے، نہ کہ ڈیٹا کے آغاز سے گنی گئی پوزیشن)۔</div>
`A` | FROM | <div dir="rtl">دستخط کو ڈیٹا کے بالکل آغاز پر میل کھانا چاہیے۔</div>
`Z` | TO | <div dir="rtl">دستخط کو ڈیٹا کے بالکل آخر پر میل کھانا چاہیے (<code dir="ltr">A</code> اور <code dir="ltr">Z</code> کو ملایا جا سکتا ہے)۔</div>
`SEn` | FROM | <div dir="rtl">فائل کے صرف سیکشن نمبر n (0 سے گنتے ہوئے) کی جانچ کریں، TO کو نظرانداز کرتے ہوئے۔</div>
`Sn` | FROM | <div dir="rtl">سیکشن نمبر n (0 سے گنتے ہوئے) کے آغاز سے شروع کریں۔</div>
`Sn+N` | FROM | <div dir="rtl">سیکشن نمبر n کے آغاز سے N بائٹس بعد شروع کریں۔</div>
`SL` | FROM | <div dir="rtl">آخری سیکشن کے آغاز سے شروع کریں۔</div>
`SL+N` | FROM | <div dir="rtl">آخری سیکشن کے آغاز سے N بائٹس بعد شروع کریں۔</div>

<div dir="rtl">نوٹس:<br /><br /></div>

<div dir="rtl"><ul>
 <li>سیکشنز صرف Portable Executable (PE) فائلوں کے لیے ہوتے ہیں۔ جب فائل میں وہ سیکشن نہ ہو جس کا دستخط حوالہ دیتا ہے، تو دستخط کو تمام ڈیٹا کے خلاف جانچا جاتا ہے۔</li>
 <li>جب <code dir="ltr">+N</code> قدر کے بعد کوئی چیز ہو جو عدد نہ ہو (مثلاً <code dir="ltr">SL+0,4000</code>، جہاں دیگر اسکینرز دوسرے عدد کو "زیادہ سے زیادہ شفٹ" کے طور پر استعمال کریں گے)، تو صرف پہلا عدد استعمال ہوتا ہے، اور باقی نظرانداز کر دیا جاتا ہے (دستخط کو اسی آغاز کی پوزیشن سے آگے جانچا جاتا ہے، بغیر زیادہ سے زیادہ شفٹ)۔</li>
 <li>سیکشن کی اقدار فائل کو اسی شکل میں ظاہر کرتی ہیں جس میں وہ ڈسک پر ہے، لہٰذا یہ بنیادی طور پر ان دستخط فائلوں میں معنی رکھتی ہیں جو براہ راست فائل کے مواد کے ساتھ کام کرتی ہیں۔</li>
 <li>کوئی بھی اور چیز جو عدد کے طور پر نہ پڑھی جا سکے، اسے صفر سمجھا جاتا ہے۔</li>
 <li>ان دستخطوں کے لیے جن میں ریگولر ایکسپریشنز ہیں، <code dir="ltr">A</code> اور <code dir="ltr">Z</code> کو ڈیٹا کے آغاز (<code dir="ltr">\A</code>) اور ڈیٹا کے اختتام (<code dir="ltr">$</code>) کے اینکرز کے طور پر لاگو کیا جاتا ہے۔</li>
</ul></div>

<em>ریگولر ایکسپریشنز</em>
<div dir="rtl">ریگولر ایکسپریشنز کو PHP جس طرح بھی صحیح طور پر سمجھتا اور کارروائی کرتا ہے، اسی طرح phpMussel اور اس کے دستخطوں کو بھی انہیں سمجھنا اور ان پر کارروائی کرنی چاہیے۔ تاہم، میں نئے ریگولر ایکسپریشن دستخط لکھتے وقت انتہائی احتیاط برتنے کا مشورہ دوں گا، کیونکہ اگر آپ کو مکمل یقین نہ ہو کہ آپ کیا کر رہے ہیں تو نتائج بہت غیر معمولی یا غیر متوقع ہو سکتے ہیں۔ اگر آپ کو یقین نہ ہو کہ یہ کیسے پارس ہوتے ہیں تو ذریعہ کوڈ دیکھیں۔ اس کے علاوہ، یاد رکھیں کہ ہر چیز (فائل نام، نحو، آرکائیو میٹا ڈیٹا اور MD5 نمونوں کے سوا) ہیکساڈیسیمل میں انکوڈ کی جانی ضروری ہے!<br /><br /></div>

<div dir="rtl">چونکہ پیٹرنز شش اعشاری طور پر انکوڈ کردہ ہیں، "کسی بھی بائٹ" کے طویل سلسلے کسی بھی حروف کے جوڑوں کے طور پر لکھے جاتے ہیں، مثلاً "کم از کم 11060 بائٹس" کے لیے <code dir="ltr">(?:..){11060,}</code>۔ PCRE (PHP کا استعمال کردہ ریگولر ایکسپریشن انجن) ایک گروپ کی ہر تکرار کو الگ الگ کمپائل کرتا ہے اور پیٹرن کے کمپائل شدہ حجم کو محدود کرتا ہے، لہٰذا ایک پیٹرن جو ایک گروپ کو ہزاروں بار دہراتا ہو، کمپائل ہونے میں ناکام ہو سکتا ہے ("regular expression is too large")۔ ایک دستخط جو کمپائل نہ ہو سکے وہ کبھی کسی چیز سے میل نہیں کھا سکتا، اور PHP آپ کو یہ نہیں بتائے گا۔<br /><br /></div>

<div dir="rtl">اس سے بچنے کے لیے، phpMussel فائل کے مواد، نارمل شدہ ڈیٹا اور HTML نارمل شدہ ڈیٹا کے لیے ریگولر ایکسپریشن دستخط لوڈ کرتے وقت ایسی تکراروں کو خودکار طور پر دوبارہ لکھ دیتا ہے۔ بالکل <code dir="ltr">(?:..){N}</code>، <code dir="ltr">(?:..){N,}</code> یا <code dir="ltr">(?:..){N,M}</code> کے طور پر لکھی گئی تکراروں کو مساوی شکلوں میں دوبارہ لکھا جاتا ہے جو بہت چھوٹے حجم میں کمپائل ہوتی ہیں (مثلاً <code dir="ltr">(?:..){11060,}</code> بن جاتا ہے <code dir="ltr">.{22120}(?:..)*</code>، اور <code dir="ltr">(?:..){400,500}</code> بن جاتا ہے <code dir="ltr">.{800}(?:..){0,100}</code>)، جب بھی N 256 یا اس سے زیادہ ہو۔ کچھ حدود لاگو ہوتی ہیں:<br /><br /></div>

<div dir="rtl"><ul>
 <li>صرف بالکل <code dir="ltr">(?:..)</code> کی تکراروں کو دوبارہ لکھا جاتا ہے، اور صرف اس وقت جب 2N 65535 سے زیادہ نہ ہو (بصورت دیگر، پیٹرن جیسا ہے ویسا چھوڑ دیا جاتا ہے، اور ممکن ہے پھر بھی کمپائل نہ ہو)۔</li>
 <li>تکرار کا صرف لازمی حصہ (N) چھوٹا کیا جاتا ہے۔ رینج کا اختیاری حصہ (M منہا N) نہیں، لہٰذا ایک رینج جو کئی ہزار اختیاری بائٹس کی اجازت دے، ممکن ہے پھر بھی کمپائل نہ ہو۔</li>
 <li>فائل نام کے دستخط، اور کوئی دیگر ریگولر ایکسپریشن، دوبارہ نہیں لکھے جاتے۔</li>
 <li>نئے دستخط لکھتے وقت، N بائٹس کے سلسلے سے میل کھانے کے لیے <code dir="ltr">.{2N}</code> (نہ کہ <code dir="ltr">(?:..){N}</code>) استعمال کریں، اور کسی بھی لمبائی کے سلسلے کے لیے <code dir="ltr">(?:..)*</code>۔</li>
 <li>اس رویے کی جانچ صرف PHP 7.3 اور اس سے اوپر کی گئی ہے (PHP 7.2 PCRE کا پرانا ورژن استعمال کرتا ہے)۔</li>
</ul></div>

---


### <div dir="rtl">۷. <a name="SECTION7"></a>معلوم مطابقت کے مسائل</div>

اینٹی وائرس سافٹ ویئر کے ساتھ مطابقت

<div dir="rtl">phpMussel اور کچھ اینٹی وائرس فراہم کنندگان کے درمیان مطابقت کے مسائل ماضی میں کبھی کبھی دیکھے گئے ہیں۔ جب ممکن ہو، میں VirusTotal پر phpMussel کے کوڈ بیس کا تازہ ترین دستیاب ورژن جانچوں گا، اور اگر کوئی مسئلہ سامنے آئے تو اسے یہاں درج کر دوں گا۔<br /><br /></div>

<div dir="rtl">جب میں نے حال ہی میں جانچ کی (۲۰۲۶.۱۲.۲۶)، تو کوئی مسئلہ رپورٹ نہیں ہوا۔<br /><br /></div>

<div dir="rtl">میں دستخط فائلوں، دستاویزات یا دیگر پردیی مواد کی جانچ نہیں کرتا۔ جب دیگر اینٹی وائرس حل انہیں پہچانتے ہیں تو دستخط فائلیں ہمیشہ کچھ غلط مثبت (false positives) کا سبب بنتی ہیں۔ لہٰذا، اگر آپ کسی ایسی مشین پر phpMussel انسٹال کرنے کا ارادہ رکھتے ہیں جس پر پہلے سے کوئی اور اینٹی وائرس حل موجود ہے، تو میں سختی سے سفارش کروں گا کہ آپ phpMussel کی دستخط فائلوں کو اپنی وائٹ لسٹ میں شامل کریں۔<br /><br /></div>

<div dir="rtl"><em>بھی دیکھو: <a href="https://maikuolan.github.io/Compatibility-Charts/">مطابقت چارٹ</a>.</em><br /><br /></div>

---


### <div dir="rtl">۸. <a name="SECTION8"></a>اکثر پوچھے گئے سوالات (FAQ)</div>

<div dir="rtl"><ul>
 <li><a href="#user-content-SIGNATURE_UPDATE_FREQUENCY">دستخط کتنی بار اپ ڈیٹ ہوتے ہیں؟</a></li>
 <li><a href="#user-content-ENCOUNTERED_PROBLEM_WHAT_TO_DO">میں نے phpMussel استعمال کرتے ہوئے ایک مسئلہ دیکھا ہے اور مجھے نہیں معلوم کہ کیا کروں! مدد کریں!</a></li>
 <li><a href="#user-content-MINIMUM_PHP_VERSION_V3">میں phpMussel v3 کو 7.2.0 سے پرانے PHP ورژن کے ساتھ استعمال کرنا چاہتا ہوں؛ کیا آپ مدد کر سکتے ہیں؟</a></li>
 <li><a href="#user-content-PROTECT_MULTIPLE_DOMAINS">کیا میں phpMussel کی ایک تنصیب سے متعدد ڈومینز کی حفاظت کر سکتا ہوں؟</a></li>
 <li><a href="#user-content-PAY_YOU_TO_DO_IT">میں اسے انسٹال کرنے اور یقینی بنانے میں وقت نہیں لگانا چاہتا کہ یہ میرے لیے کام کرے؛ کیا میں آپ کو اس کے لیے ادائیگی کر سکتا ہوں؟</a></li>
 <li><a href="#user-content-HIRE_FOR_PRIVATE_WORK">کیا میں آپ کو یا اس منصوبے کے کسی بھی ڈویلپر کو نجی کام کے لیے رکھ سکتا ہوں؟</a></li>
 <li><a href="#user-content-SPECIALIST_MODIFICATIONS">مجھے خصوصی تبدیلیاں، حسب ضرورت کام وغیرہ درکار ہیں؛ کیا آپ مدد کر سکتے ہیں؟</a></li>
 <li><a href="#user-content-ACCEPT_OR_OFFER_WORK">میں ڈویلپر، ویب سائٹ ڈیزائنر یا پروگرامر ہوں۔ کیا میں اس منصوبے سے متعلق کام قبول یا پیش کر سکتا ہوں؟</a></li>
 <li><a href="#user-content-WANT_TO_CONTRIBUTE">میں اس منصوبے میں تعاون کرنا چاہتا ہوں؛ کیا میں ایسا کر سکتا ہوں؟</a></li>
 <li><a href="#user-content-SCAN_DEBUGGING">اسکین کیے جانے والے فائلوں کے بارے میں تفصیلات تک کیسے رسائی حاصل کریں؟</a></li>
 <li><a href="#user-content-BLACK_WHITE_GREY">بلیک لسٹ – وائٹ لسٹ – گرے لسٹ – یہ کیا ہیں، اور میں انہیں کیسے استعمال کروں؟</a></li>
 <li><a href="#user-content-HOW_TO_USE_PDO">"PDO DSN" کیا ہے؟ میں phpMussel کے ساتھ PDO کیسے استعمال کر سکتا ہوں؟</a></li>
 <li><a href="#user-content-AJAX_AJAJ_JSON">میری اپ لوڈ سہولت غیر ہم وقت ساز ہے (مثلاً ajax، ajaj، json وغیرہ استعمال کرتی ہے)۔ اپ لوڈ مسدود ہونے پر مجھے کوئی خاص پیغام یا انتباہ نظر نہیں آتا۔ کیا ہو رہا ہے؟</a></li>
 <li><a href="#user-content-DETECT_EICAR">کیا phpMussel EICAR کی نشاندہی کر سکتا ہے؟</a></li>
 <li><a href="#user-content-ARCHIVE_SAFEGUARDS">phpMussel آرکائیوز اور کمپریسڈ فائلوں کو اسکین کرتے وقت اپنے آپ کو کیسے محفوظ رکھتا ہے؟</a></li>
 <li><a href="#user-content-PDF_OLE_SCANNING">phpMussel PDF دستاویزات اور Microsoft Office دستاویزات کے اندر کیا اسکین کرتا ہے؟</a></li>
</ul></div>

#### <div dir="rtl"><a name="SIGNATURE_UPDATE_FREQUENCY"></a>دستخط کتنی بار اپ ڈیٹ ہوتے ہیں؟<br /><br /></div>

<div dir="rtl">دستخطوں کی اپ ڈیٹ کی فریکوئنسی اس بات پر منحصر ہے کہ کون سی دستخط فائلیں زیر بحث ہیں۔ عام طور پر، تمام دستخط فائلوں کے تمام نگہداشت کنندگان اپنی دستخطوں کو زیادہ سے زیادہ اپ ڈیٹ رکھنے کی کوشش کرتے ہیں، لیکن چونکہ ہم سب کی دوسری ذمہ داریاں اور منصوبے سے باہر کی زندگیاں ہیں، اور چونکہ ہم میں سے کسی کو ہماری منصوبے کی کوششوں کا مالی معاوضہ نہیں ملتا، اس لیے اپ ڈیٹ کا کوئی حتمی شیڈول یقینی نہیں بنایا جا سکتا۔ عام طور پر، دستخط اس وقت اپ ڈیٹ ہوتے ہیں جب انہیں اپ ڈیٹ کرنے کے لیے کافی وقت ہو۔ اگر آپ مدد فراہم کرنے کو تیار ہوں تو اسے ہمیشہ قدر کی نگاہ سے دیکھا جاتا ہے۔<br /><br /></div>

#### <div dir="rtl"><a name="ENCOUNTERED_PROBLEM_WHAT_TO_DO"></a>میں نے phpMussel استعمال کرتے ہوئے ایک مسئلہ دیکھا ہے اور مجھے نہیں معلوم کہ کیا کروں! مدد کریں!</div>
<div dir="rtl"><ul>
 <li>کیا آپ سافٹ ویئر کا تازہ ترین ورژن استعمال کر رہے ہیں؟ کیا آپ اپنی دستخط فائلوں کا تازہ ترین ورژن استعمال کر رہے ہیں؟ اگر ان دونوں میں سے کسی ایک سوال کا جواب نہیں ہے، تو پہلے سب کچھ اپ ڈیٹ کرنے کی کوشش کریں، اور دیکھیں کہ مسئلہ برقرار ہے یا نہیں۔ اگر یہ برقرار رہے تو پڑھتے رہیں۔</li>
 <li>کیا آپ نے تمام دستاویزات پڑھ لی ہیں؟ اگر نہیں، تو براہ کرم ایسا کریں۔ اگر مسئلہ دستاویزات کی مدد سے حل نہ ہو سکے تو پڑھتے رہیں۔</li>
 <li>کیا آپ نے <strong><a href="https://github.com/phpMussel/phpMussel/issues">issues صفحہ</a></strong> دیکھا ہے تاکہ معلوم ہو سکے کہ مسئلہ پہلے ذکر ہو چکا ہے یا نہیں؟ اگر پہلے ذکر ہو چکا ہے تو دیکھیں کہ کوئی تجاویز، خیالات یا حل فراہم کیے گئے ہیں یا نہیں، اور مسئلہ حل کرنے کی کوشش میں ضرورت کے مطابق ان پر عمل کریں۔</li>
 <li>اگر مسئلہ اب بھی برقرار رہے تو براہ کرم issues کے صفحے پر نیا issue بنا کر مدد طلب کریں۔</li>
</ul></div>

#### <div dir="rtl"><a name="MINIMUM_PHP_VERSION_V3"></a>میں phpMussel v3 کو 7.2.0 سے پرانے PHP ورژن کے ساتھ استعمال کرنا چاہتا ہوں؛ کیا آپ مدد کر سکتے ہیں؟<br /><br /></div>

<div dir="rtl">نہیں۔ phpMussel v3 کے لیے کم از کم PHP≥7.2 درکار ہے۔<br /><br /></div>

<div dir="rtl"><em>بھی دیکھو: <a href="https://maikuolan.github.io/Compatibility-Charts/">مطابقت چارٹ</a>.</em><br /><br /></div>

#### <div dir="rtl"><a name="PROTECT_MULTIPLE_DOMAINS"></a>کیا میں phpMussel کی ایک تنصیب سے متعدد ڈومینز کی حفاظت کر سکتا ہوں؟<br /><br /></div>

<div dir="rtl">جی ہاں۔<br /><br /></div>

#### <div dir="rtl"><a name="PAY_YOU_TO_DO_IT"></a>میں اسے انسٹال کرنے اور یقینی بنانے میں وقت نہیں لگانا چاہتا کہ یہ میرے لیے کام کرے؛ کیا میں آپ کو اس کے لیے ادائیگی کر سکتا ہوں؟<br /><br /></div>

<div dir="rtl">شاید۔ اس پر ہر معاملے کے حساب سے غور کیا جاتا ہے۔ ہمیں بتائیں کہ آپ کو کیا درکار ہے اور آپ کیا پیش کرتے ہیں، اور ہم آپ کو بتائیں گے کہ کیا ہم مدد کر سکتے ہیں۔<br /><br /></div>

#### <div dir="rtl"><a name="HIRE_FOR_PRIVATE_WORK"></a>کیا میں آپ کو یا اس منصوبے کے کسی بھی ڈویلپر کو نجی کام کے لیے رکھ سکتا ہوں؟<br /><br /></div>

<div dir="rtl"><em>اوپر دیکھیں۔</em><br /><br /></div>

#### <div dir="rtl"><a name="SPECIALIST_MODIFICATIONS"></a>مجھے خصوصی تبدیلیاں، حسب ضرورت کام وغیرہ درکار ہیں؛ کیا آپ مدد کر سکتے ہیں؟<br /><br /></div>

<div dir="rtl"><em>اوپر دیکھیں۔</em><br /><br /></div>

#### <div dir="rtl"><a name="ACCEPT_OR_OFFER_WORK"></a>میں ڈویلپر، ویب سائٹ ڈیزائنر یا پروگرامر ہوں۔ کیا میں اس منصوبے سے متعلق کام قبول یا پیش کر سکتا ہوں؟<br /><br /></div>

<div dir="rtl">جی ہاں۔ ہمارا لائسنس اس کی ممانعت نہیں کرتا۔<br /><br /></div>

#### <div dir="rtl"><a name="WANT_TO_CONTRIBUTE"></a>میں اس منصوبے میں تعاون کرنا چاہتا ہوں؛ کیا میں ایسا کر سکتا ہوں؟<br /><br /></div>

<div dir="rtl">جی ہاں۔ اس منصوبے میں تعاون کا خیر مقدم کیا جاتا ہے۔ مزید معلومات کے لیے "CONTRIBUTING.md" دیکھیں۔<br /><br /></div>

#### <div dir="rtl"><a name="SCAN_DEBUGGING"></a>اسکین کیے جانے والے فائلوں کے بارے میں تفصیلات تک کیسے رسائی حاصل کریں؟<br /><br /></div>

<div dir="rtl">آپ اسکین کیے جانے والی فائلوں کے بارے میں تفصیلات تک اس طرح رسائی حاصل کر سکتے ہیں: phpMussel کو انہیں اسکین کرنے کی ہدایت دینے سے پہلے اس مقصد کے لیے ایک صف (array) تفویض کریں۔<br /><br /></div>

<div dir="rtl">نیچے دی گئی مثال میں، <code dir="ltr">$Foo</code> اس مقصد کے لیے تفویض کیا گیا ہے۔ <code dir="ltr">/file/path/...</code> کو اسکین کرنے کے بعد، <code dir="ltr">/file/path/...</code> میں موجود فائلوں کے بارے میں تفصیلی معلومات <code dir="ltr">$Foo</code> میں ہوں گی۔<br /><br /></div>

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);

$Scanner->setScanDebugArray($Foo);

$Results = $Scanner->scan('/file/path/...');

var_dump($Foo);
```

<div dir="rtl">یہ صف کثیر جہتی (multidimensional) ہے۔ عناصر ان اسکین کیے جانے والے فائلوں کی نمائندگی کرتے ہیں، اور ذیلی عناصر ان فائلوں کے بارے میں تفصیلات کی نمائندگی کرتے ہیں۔ ذیلی عناصر درج ذیل ہیں:<br /><br /></div>

- Filename (`string`)
- FromCache (`bool`)
- Depth (`int`)
- Size (`int`)
- MD5 (`string`)
- SHA1 (`string`)
- SHA256 (`string`)
- CRC32B (`string`)
- 2CC (`string`)
- 4CC (`string`)
- ScanPhase (`string`)
- Container (`string`)
- † FileSwitch (`string`)
- † Is_ELF (`bool`)
- † Is_Graphics (`bool`)
- † Is_HTML (`bool`)
- † Is_Email (`bool`)
- † Is_MachO (`bool`)
- † Is_PDF (`bool`)
- † Is_SWF (`bool`)
- † Is_PE (`bool`)
- † Is_Not_HTML (`bool`)
- † Is_Not_PHP (`bool`)
- ‡ NumOfSections (`int`)
- ‡ PEFileDescription (`string`)
- ‡ PEFileVersion (`string`)
- ‡ PEProductName (`string`)
- ‡ PEProductVersion (`string`)
- ‡ PECopyright (`string`)
- ‡ PEOriginalFilename (`string`)
- ‡ PECompanyName (`string`)
- Results (`int`)
- Output (`string`)

<div dir="rtl"><em>† - کیش شدہ نتائج کے ساتھ فراہم نہیں کیے جاتے (صرف نئے اسکین کے نتائج کے لیے فراہم)۔</em><br /><br /></div>

<div dir="rtl"><em>‡ - صرف PE فائلوں کو اسکین کرتے وقت فراہم کیے جاتے ہیں۔</em><br /><br /></div>

<div dir="rtl">اگر آپ چاہیں تو یہ صف درج ذیل کے ذریعے تباہ کی جا سکتی ہے:<br /><br /></div>

```PHP
$Scanner->destroyScanDebugArray($Foo);
```

#### <div dir="rtl"><a name="BLACK_WHITE_GREY"></a>بلیک لسٹ – وائٹ لسٹ – گرے لسٹ – یہ کیا ہیں، اور میں انہیں کیسے استعمال کروں؟<br /><br /></div>

<div dir="rtl">یہ اصطلاحات مختلف سیاق و سباق میں مختلف معانی رکھتی ہیں۔ phpMussel میں، تین ایسے سیاق و سباق ہیں جہاں یہ اصطلاحات استعمال ہوتی ہیں: فائل کے حجم کا ردعمل، فائل کی قسم کا ردعمل، اور دستخطوں کے لیے گرے لسٹ۔<br /><br /></div>

<div dir="rtl">کم سے کم پروسیسنگ لاگت پر مطلوبہ نتیجہ حاصل کرنے کے لیے، کچھ سادہ چیزیں ہیں جو phpMussel فائلوں کو اصل میں اسکین کرنے سے پہلے جانچ سکتا ہے، جیسے فائل کا حجم، نام اور ایکسٹینشن۔ مثلاً، اگر کوئی فائل بہت بڑی ہو، یا اگر اس کا ایکسٹینشن ایسی فائل کی قسم بتائے جسے ہم اپنی ویب سائٹس پر اجازت نہیں دینا چاہتے، تو ہم فائل کو فوراً نشان زد کر سکتے ہیں اور اسے اسکین کرنے کی ضرورت نہیں۔<br /><br /></div>

<div dir="rtl">فائل کے حجم کا ردعمل یہ بتاتا ہے کہ جب فائل مقررہ حد سے تجاوز کرے تو phpMussel کیسے ردعمل دے۔ اگرچہ کوئی حقیقی فہرست موجود نہیں، پھر بھی فائل کے حجم کی بنیاد پر اسے مؤثر طور پر بلیک لسٹ، وائٹ لسٹ یا گرے لسٹ میں سمجھا جا سکتا ہے۔ ایک حد اور متعلقہ مطلوبہ ردعمل بتانے کے لیے دو الگ کنفیگریشن ہدایات موجود ہیں۔<br /><br /></div>

<div dir="rtl">فائل کی قسم کا ردعمل یہ بتاتا ہے کہ phpMussel فائل کے ایکسٹینشن پر کیسے ردعمل دے۔ تین الگ کنفیگریشن ہدایات موجود ہیں جو بتاتی ہیں کہ کون سے ایکسٹینشنز بلیک لسٹ، وائٹ لسٹ یا گرے لسٹ میں ہوں۔ اگر کسی فائل کا ایکسٹینشن متعلقہ طور پر بتائے گئے کسی بھی ایکسٹینشن سے میل کھائے تو اسے مؤثر طور پر بلیک لسٹ، وائٹ لسٹ یا گرے لسٹ میں سمجھا جا سکتا ہے۔<br /><br /></div>

<div dir="rtl">ان دونوں سیاق و سباق میں، وائٹ لسٹ میں ہونے کا مطلب ہے کہ اسے اسکین یا نشان زد نہیں کیا جائے گا؛ بلیک لسٹ میں ہونے کا مطلب ہے کہ اسے نشان زد کیا جانا چاہیے (اور اس لیے اسے اسکین کرنے کی ضرورت نہیں)؛ اور گرے لسٹ میں ہونے کا مطلب ہے کہ یہ فیصلہ کرنے کے لیے مزید تجزیہ درکار ہے کہ ہمیں اسے نشان زد کرنا چاہیے یا نہیں (یعنی اسے اسکین کیا جانا چاہیے)۔<br /><br /></div>

<div dir="rtl">دستخطوں کی گرے لسٹ ان دستخطوں کی فہرست ہے جنہیں بنیادی طور پر نظر انداز کیا جائے گا (اس دستاویز میں پہلے ذکر کیا جا چکا ہے)۔ جب گرے لسٹ میں موجود کوئی دستخط متحرک ہو تو phpMussel اپنے دستخطوں پر کارروائی جاری رکھتا ہے اور گرے لسٹ والے دستخط کے حوالے سے کوئی خاص کارروائی نہیں کرتا۔ دستخطوں کی کوئی بلیک لسٹ نہیں، کیونکہ متحرک دستخط کے لیے یہی عام رویہ ہے، اور دستخطوں کی کوئی وائٹ لسٹ نہیں، کیونکہ اس کا مقصود رویہ اس بات پر غور کرتے ہوئے کہ phpMussel عام طور پر کیسے کام کرتا ہے اور پہلے سے کیا کر سکتا ہے، حقیقی معنی نہیں رکھتا۔<br /><br /></div>

<div dir="rtl">دستخطوں کی گرے لسٹ اس وقت مفید ہے جب آپ کو کسی مخصوص دستخط کی وجہ سے پیدا ہونے والے مسائل حل کرنے ہوں اور پوری دستخط فائل کو غیر فعال یا ان انسٹال نہ کرنا چاہیں۔<br /><br /></div>

#### <div dir="rtl"><a name="HOW_TO_USE_PDO"></a>"PDO DSN" کیا ہے؟ میں phpMussel کے ساتھ PDO کیسے استعمال کرسکتا ہوں؟<br /><br /></div>

<div dir="rtl">"PDO" دراصل "<a dir="ltr" href="https://www.php.net/manual/en/intro.pdo.php">PHP Data Objects</a>" (PHP ڈیٹا آبجیکٹس) کا مخفف ہے۔ یہ PHP کو ایک انٹرفیس فراہم کرتا ہے تاکہ وہ مختلف ڈیٹا بیس سسٹمز سے جڑ سکے جو عموماً PHP ایپلیکیشنز استعمال کرتی ہیں۔<br /><br /></div>

<div dir="rtl">"DSN" دراصل "<a dir="ltr" href="https://en.wikipedia.org/wiki/Data_source_name">data source name</a>" (ڈیٹا سورس کا نام) کا مخفف ہے۔ "PDO DSN" PDO کو بتاتا ہے کہ وہ ڈیٹا بیس سے کیسے جڑے گا۔<br /><br /></div>

<div dir="rtl">phpMussel میں PDO کو کیشنگ کے لیے استعمال کرنے کا اختیار موجود ہے۔ اس کے درست کام کرنے کے لیے آپ کو phpMussel کو مناسب طور پر کنفیگر کرنا ہوگا، یعنی PDO کو فعال کرنا، phpMussel کے استعمال کے لیے ایک نیا ڈیٹا بیس بنانا (اگر آپ کے پاس پہلے سے phpMussel کے لیے ڈیٹا بیس نہیں)، اور نیچے بیان کردہ ڈھانچے کے مطابق اپنے ڈیٹا بیس میں ایک نیا ٹیبل بنانا۔<br /><br /></div>

<div dir="rtl">جب ڈیٹا بیس کا کنکشن کامیاب ہو جائے لیکن ضروری ٹیبل موجود نہ ہو تو یہ اسے خود بخود بنانے کی کوشش کرے گا۔ تاہم، اس رویے کی وسیع پیمانے پر جانچ نہیں کی گئی اور کامیابی کی ضمانت نہیں دی جا سکتی۔<br /><br /></div>

<div dir="rtl">یقیناً، یہ صرف اسی صورت میں لاگو ہوتا ہے جب آپ واقعی چاہتے ہیں کہ phpMussel PDO استعمال کرے۔ اگر آپ اس بات پر مطمئن ہیں کہ phpMussel فلیٹ فائل کیش (اس کی ڈیفالٹ کنفیگریشن کے مطابق) یا کوئی اور دستیاب کیشنگ آپشن استعمال کرے، تو آپ کو ڈیٹا بیس، ٹیبل وغیرہ ترتیب دینے کی فکر نہیں کرنی ہوگی۔<br /><br /></div>

<div dir="rtl">نیچے بیان کیا گیا ڈھانچہ "phpmussel" کو اپنے ڈیٹا بیس کے نام کے طور پر استعمال کرتا ہے، لیکن آپ اپنے ڈیٹا بیس کے لیے کوئی بھی نام استعمال کر سکتے ہیں، بشرطیکہ وہی نام آپ کی DSN کنفیگریشن میں نقل کیا گیا ہو۔<br /><br /></div>

```
╔══════════════════════════════════════════════╗
║ DATABASE "phpmussel"                         ║
║ │╔═══════════════════════════════════════════╩═════╗
║ └╫─TABLE "Cache" (UTF-8)                           ║
║  ╠═╪═FIELD══CHARSET═DATATYPE═════KEY══NULL═DEFAULT═╣
║  ║ ├─"Key"──UTF-8───VARCHAR(128)─PRI──×────×       ║
║  ║ ├─"Data"─UTF-8───TEXT─────────×────×────×       ║
╚══╣ └─"Time"─×───────INT(>=10)────×────×────×       ║
   ╚═════════════════════════════════════════════════╝
```

<div dir="rtl"><code dir="ltr">pdo_dsn</code> جیسا کہ نیچے بیان کیا گیا ہے۔<br /><br /></div>

```
ڈیٹا بیس ڈرائیور کس پر استعمال ہوتا ہے اس پر منحصر ہے...
├─4d (انتباہ: تجرباتی، غیر جانچ شدہ، تجویز کردہ نہیں)
│ │
│ │         ╔═══════╗
│ └─4D:host=localhost;charset=UTF-8
│           ╚╤══════╝
│            └رابطہ کرنے کے لیے میزبان
├─cubrid
│ │
│ │             ╔═══════╗      ╔═══╗        ╔═════╗
│ └─cubrid:host=localhost;port=33000;dbname=example
│               ╚╤══════╝      ╚╤══╝        ╚╤════╝
│                │              │            └استعمال کرنے کے لیے ڈیٹا بیس کا نام
│                │              │
│                │              └استعمال کرنے کے لیے پورٹ نمبر
│                │
│                └رابطہ کرنے کے لیے میزبان
├─dblib
│ │
│ │ ╔═══╗      ╔═══════╗        ╔═════╗
│ └─dblib:host=localhost;dbname=example
│   ╚╤══╝      ╚╤══════╝        ╚╤════╝
│    │          │                └استعمال کرنے کے لیے ڈیٹا بیس کا نام
│    │          │
│    │          └رابطہ کرنے کے لیے میزبان
│    │
│    └ممکنہ اقدار: "mssql"، "sybase"، "dblib"۔
├─firebird
│ │
│ │                 ╔═══════════════════╗
│ └─firebird:dbname=/path/to/database.fdb
│                   ╚╤══════════════════╝
│                    ├مقامی ڈیٹا بیس فائل کا راستہ ثابت ہوسکتا ہے
│                    │
│                    ├ایک میزبان اور پورٹ نمبر سے رابطہ کرسکتے ہیں
│                    │
│                    └اگر آپ اسے استعمال کرنا چاہتے ہیں تو آپ کو Firebird دستاویزات کا حوالہ دینا چاہیے
├─ibm
│ │
│ │         ╔═════╗
│ └─ibm:DSN=example
│           ╚╤════╝
│            └رابطہ کرنے کے لیے کیٹلوجڈ ڈیٹا بیس
├─informix
│ │
│ │              ╔═════╗
│ └─informix:DSN=example
│                ╚╤════╝
│                 └رابطہ کرنے کے لیے کیٹلوجڈ ڈیٹا بیس
├─mysql (سب سے زیادہ تجویز کردہ)
│ │
│ │              ╔═════╗      ╔═══════╗      ╔══╗
│ └─mysql:dbname=example;host=localhost;port=3306
│                ╚╤════╝      ╚╤══════╝      ╚╤═╝
│                 │            │              └استعمال کرنے کے لیے پورٹ نمبر
│                 │            │
│                 │            └رابطہ کرنے کے لیے میزبان
│                 │
│                 └استعمال کرنے کے لیے ڈیٹا بیس کا نام
├─oci
│ │
│ │            ╔═════╗
│ └─oci:dbname=example
│              ╚╤════╝
│               ├مخصوص کیٹلوجڈ ڈیٹا بیس کا حوالہ دے سکتا ہے
│               │
│               ├ایک میزبان اور پورٹ نمبر سے رابطہ کرسکتے ہیں
│               │
│               └اگر آپ اسے استعمال کرنا چاہتے ہیں تو آپ کو Oracle دستاویزات کا حوالہ دینا چاہیے
├─odbc
│ │
│ │      ╔═════╗
│ └─odbc:example
│        ╚╤════╝
│         ├مخصوص کیٹلوجڈ ڈیٹا بیس کا حوالہ دے سکتا ہے
│         │
│         ├ایک میزبان اور پورٹ نمبر سے رابطہ کرسکتے ہیں
│         │
│         └اگر آپ اسے استعمال کرنا چاہتے ہیں تو آپ کو ODBC/DB2 دستاویزات کا حوالہ دینا چاہیے
├─pgsql
│ │
│ │            ╔═══════╗      ╔══╗        ╔═════╗
│ └─pgsql:host=localhost;port=5432;dbname=example
│              ╚╤══════╝      ╚╤═╝        ╚╤════╝
│               │              │           └استعمال کرنے کے لیے ڈیٹا بیس کا نام
│               │              │
│               │              └استعمال کرنے کے لیے پورٹ نمبر
│               │
│               └رابطہ کرنے کے لیے میزبان
├─sqlite
│ │
│ │        ╔════════╗
│ └─sqlite:example.db
│          ╚╤═══════╝
│           └استعمال کرنے کے لیے مقامی ڈیٹا بیس فائل کا راستہ
└─sqlsrv
  │
  │               ╔═══════╗ ╔══╗          ╔═════╗
  └─sqlsrv:Server=localhost,1521;Database=example
                  ╚╤══════╝ ╚╤═╝          ╚╤════╝
                   │         │             └استعمال کرنے کے لیے ڈیٹا بیس کا نام
                   │         │
                   │         └استعمال کرنے کے لیے پورٹ نمبر
                   │
                   └رابطہ کرنے کے لیے میزبان
```

<div dir="rtl">اگر آپ کو یقین نہ ہو کہ اپنے DSN کے کسی مخصوص حصے کے لیے کیا استعمال کریں، تو پہلے اسے کسی تبدیلی کے بغیر ویسا ہی استعمال کر کے دیکھیں کہ یہ کام کرتا ہے یا نہیں۔<br /><br /></div>

<div dir="rtl">نوٹ کریں کہ <code dir="ltr">pdo_username</code> اور <code dir="ltr">pdo_password</code> انہی صارف نام اور پاس ورڈ کے برابر ہونے چاہییں جو آپ نے اپنے ڈیٹا بیس کے لیے منتخب کیے ہیں۔<br /><br /></div>

#### <div dir="rtl"><a name="AJAX_AJAJ_JSON"></a>میری اپ لوڈ سہولت غیر ہم وقت ساز ہے (مثلاً ajax، ajaj، json وغیرہ استعمال کرتی ہے)۔ اپ لوڈ مسدود ہونے پر مجھے کوئی خاص پیغام یا انتباہ نظر نہیں آتا۔ کیا ہو رہا ہے؟<br /><br /></div>

<div dir="rtl">یہ نارمل ہے۔ phpMussel کا معیاری "اپ لوڈ مسترد" صفحہ HTML کے طور پر پیش کیا جاتا ہے، جو عام ہم وقت ساز (synchronous) درخواستوں کے لیے کافی ہونا چاہیے، لیکن اگر آپ کی اپ لوڈ سہولت کچھ اور متوقع کر رہی ہو تو یہ شاید کافی نہ ہو۔ اگر آپ کی اپ لوڈ سہولت غیر ہم وقت ساز ہے، یا توقع کرتی ہے کہ اپ لوڈ کی حالت غیر ہم وقت ساز طور پر پیش کی جائے، تو کچھ چیزیں ہیں جو آپ کر سکتے ہیں تاکہ phpMussel آپ کی اپ لوڈ سہولت کی ضروریات پوری کرے۔<br /><br /></div>

<div dir="rtl"><ul>
 <li>۱. HTML کے علاوہ کچھ اور پیش کرنے کے لیے اپنی مرضی کا آؤٹ پٹ ٹیمپلیٹ بنانا۔</li>
 <li>۲. اپنی مرضی کا پلگ ان بنا کر معیاری "اپ لوڈ مسترد" صفحہ کو مکمل طور پر نظر انداز کرنا اور اپ لوڈ مسدود ہونے پر اپ لوڈ ہینڈلر سے کچھ اور کروانا (اپ لوڈ ہینڈلر کچھ پلگ ان ہکس فراہم کرتا ہے جو اس میں مددگار ہو سکتے ہیں)۔</li>
 <li>۳. اپ لوڈ ہینڈلر کو مکمل طور پر غیر فعال کرنا اور اس کے بجائے صرف اپنی اپ لوڈ سہولت کے اندر سے phpMussel API کال کرنا۔</li>
</ul></div>

#### <div dir="rtl"><a name="DETECT_EICAR"></a>کیا phpMussel EICAR کی نشاندہی کر سکتا ہے؟<br /><br /></div>

<div dir="rtl">جی ہاں۔ EICAR کی نشاندہی کے لیے دستخط "phpMussel معیاری ریگولر ایکسپریشن دستخط فائل" (<code dir="ltr">phpmussel_regex.db</code>) میں شامل ہیں۔ جب تک وہ دستخط فائل انسٹال اور فعال ہو، phpMussel EICAR کی نشاندہی کر سکے گا۔ چونکہ ClamAV کے ڈیٹا بیس میں بھی EICAR کی نشاندہی کے لیے کئی مخصوص دستخط شامل ہیں، اس لیے ClamAV آسانی سے EICAR کی نشاندہی کر سکتا ہے، لیکن چونکہ phpMussel ClamAV کے فراہم کردہ تمام دستخطوں کا صرف ایک چھوٹا سا حصہ استعمال کرتا ہے، اس لیے صرف یہ بذات خود EICAR کی نشاندہی کے لیے کافی نہ ہوں۔ اس کی نشاندہی کی صلاحیت آپ کی درست کنفیگریشن پر بھی منحصر ہو سکتی ہے۔<br /><br /></div>

#### <div dir="rtl"><a name="ARCHIVE_SAFEGUARDS"></a>آرکائیوز اور کمپریسڈ فائلوں کو اسکین کرتے وقت phpMussel اپنے آپ کو کیسے محفوظ رکھتا ہے؟<br /><br /></div>

<div dir="rtl">آرکائیوز اور کمپریسڈ فائلیں نقصان دہ مواد چھپانے کے لیے استعمال کی جا سکتی ہیں، اور اسکینر پر ہی حملہ کرنے کے لیے بھی استعمال کی جا سکتی ہیں (مثلاً ایک بہت چھوٹی فائل کے ذریعے جو ڈیٹا کی بہت بڑی مقدار میں پھیل جائے، آرکائیوز کے اندر آرکائیوز کے بے جا گہرائی تک جڑے ہونے کے ذریعے، یا ایسے آرکائیو کے ذریعے جو اپنی ہی ایک نقل رکھتا ہو)۔ phpMussel اس کے خلاف کئی حفاظتی تدابیر لاگو کرتا ہے:<br /><br /></div>

<div dir="rtl"><ul>
 <li><strong>ریکرشن گہرائی:</strong> آرکائیوز کے اندر موجود آرکائیوز صرف <code dir="ltr">max_recursion</code> میں بتائی گئی گہرائی تک اسکین ہوتے ہیں (طے شدہ 3 ہے)۔ اس سے زیادہ گہرائی میں جڑی ہر چیز "Recursion depth limit exceeded" کے طور پر پہچانی جاتی ہے۔</li>
 <li><strong>Quines:</strong> آرکائیوز کے سیاق و سباق میں، "quine" ایک آرکائیو یا کمپریسڈ فائل ہے جو اپنی ہی (یا اسے رکھنے والے کسی بھی آرکائیو کی) عین نقل رکھتی ہے، جس کی وجہ سے آرکائیوز کو ریکریشن سے کھولنے والا اسکینر وسائل ختم ہونے تک چلتا رہے گا۔ ایسی فائلیں "Quine" کے طور پر پہچانی جاتی ہیں، اور انہیں مزید نہیں کھولا جاتا۔</li>
 <li><strong>سائز کی حدود:</strong> ہدایات <code dir="ltr">max_decompressed_entry_size</code> اور <code dir="ltr">max_decompressed_total_size</code> حدود بتاتی ہیں کہ کھلا ہوا مواد کتنا بڑا ہو سکتا ہے۔ حدود سے آگے کا مواد کاٹ دیا جاتا ہے (حدود کے اندر کا مواد پھر بھی اسکین ہوتا ہے)، اور اسکین کو جزوی کے طور پر نشان زد کیا جاتا ہے (دیکھیں <a href="#user-content-SECTION3">اسکینر API</a>)۔ حدود خودکار طور پر کم کر دی جاتی ہیں جب PHP کے پاس بہت کم میموری دستیاب ہو۔</li>
 <li><strong>فائلوں کی تعداد:</strong> ہدایت <code dir="ltr">max_files_in_archives</code> ایک آرکائیو کے اندر سے اسکین کی جانے والی فائلوں کی تعداد کو محدود کرتی ہے (طے شدہ طور پر کوئی حد نہیں)۔</li>
 <li><strong>تہیں اور وقت:</strong> کمپریسڈ ڈیٹا کے اندر کمپریسڈ ڈیٹا (مثلاً ایک GZ فائل جس میں BZ فائل ہے جس میں...) زیادہ سے زیادہ 16 تہوں تک کھولا جاتا ہے، اور کمپریسڈ فائلوں کو کھولنا وقت کے بجٹ کے تابع ہے (PHP کے <code dir="ltr">max_execution_time</code> کا ایک تہائی جب PHP عملدرآمد کے وقت کو محدود کرتا ہے، بصورت دیگر 30 سیکنڈ)۔</li>
 <li><strong>خفیہ کاری:</strong> چونکہ خفیہ کردہ آرکائیوز کا مواد (اور دیگر خفیہ کردہ کنٹینرز کا مواد، جیسے پاس ورڈ سے محفوظ PDF دستاویزات اور Microsoft Office دستاویزات) اسکین نہیں کیا جا سکتا، اس لیے ہدایت <code dir="ltr">block_encrypted_archives</code> انہیں مسدود کرنے کے لیے استعمال کی جا سکتی ہے۔</li>
</ul></div>

<div dir="rtl">زیادہ تر فارمیٹس phpMussel کے اپنے کوڈ کے ذریعے کھولے جاتے ہیں، لیکن کچھ PHP ایکسٹینشنز پر منحصر ہیں (ZIP کے لیے <code dir="ltr">zip</code>، RAR کے لیے <code dir="ltr">rar</code>، LZF کے لیے <code dir="ltr">lzf</code> اور BZ کے لیے <code dir="ltr">bz2</code>؛ کچھ فارمیٹس deflate سے کمپریسڈ مواد کے لیے <code dir="ltr">zlib</code> استعمال کرتے ہیں)۔ جب کوئی ایکسٹینشن موجود نہ ہو، تو اس پر منحصر ہر چیز نہیں کھولے جا سکتے۔<br /><br /></div>

#### <div dir="rtl"><a name="PDF_OLE_SCANNING"></a>phpMussel PDF دستاویزات اور Microsoft Office دستاویزات کے اندر کیا اسکین کرتا ہے؟<br /><br /></div>

<div dir="rtl">ہر فائل کو پہلے مکمل طور پر اسکین کیا جاتا ہے۔ یہ ان مواد کے لیے کافی ہے جو جیسا ہے ویسا محفوظ ہو، لیکن ان مواد کے لیے نہیں جو تبدیل شدہ شکل میں محفوظ ہو (مثلاً کمپریسڈ)، جسے دستخط پہلے ڈی کوڈ کیے بغیر نہیں دیکھ سکتے۔ اس لیے PDF دستاویزات اور OLE مرکب فائلوں (وہ بائنری فارمت جو پرانی Microsoft Office دستاویزات جیسے DOC، XLS اور PPT استعمال کرتی ہیں، اور جدید Office دستاویزات کے اندر <code dir="ltr">vbaProject.bin</code> میکرو حصے استعمال کرتے ہیں) کے لیے، phpMussel ایسے مواد کو ڈی کوڈ کرتا ہے اور اسے بھی اسکین کرتا ہے، اور اسے تقریباً اسی طرح برتاؤ کرتا ہے جیسے وہ آرکائیو کے مواد کے ساتھ کرتا ہے:<br /><br /></div>

<div dir="rtl"><ul>
 <li><strong>PDF دستاویزات:</strong>
  <ul>
   <li>سرایت شدہ فائلیں (ان کے اصل ناموں سے اسکین کی جاتی ہیں، اور اگر وہ خود آرکائیوز یا دستاویزات ہوں تو مزید اسکین کی جاتی ہیں)۔</li>
   <li>JavaScript۔</li>
   <li>آبجیکٹ اسٹریمز کا ڈی کوڈ شدہ مواد، کیونکہ کمپریشن بصورت دیگر لانچ اور اوپن ایکشنز جیسی چیزوں کو دستخطوں سے چھپا دیتی ہے۔</li>
   <li>دستاویز کے کراس ریفرنس ڈیٹا پر بھروسہ نہیں کیا جاتا (نقصان دہ فائلوں میں یہ اکثر خراب یا جعلی ہوتا ہے)۔ اس کے بجائے فائل میں ملنے والے ہر آبجیکٹ کو دیکھا جاتا ہے، بشمول انکریمنٹل اپ ڈیٹس سے رہ جانے والی تبدیلی شدہ اصلاحات۔</li>
  </ul>
 </li>
 <li><strong>OLE مرکب فائلیں:</strong>
  <ul>
   <li>VBA میکرو کا سورس کوڈ (جو کمپریسڈ صورت میں محفوظ ہوتا ہے، اور اسکین کے لیے ڈی کمپریس کیا جاتا ہے)۔</li>
   <li>دستاویز میں سرایت شدہ آبجیکٹس (مثلاً Word یا Excel دستاویزات میں سرایت شدہ فائلیں، اور PowerPoint پریزنٹیشنز کے سرایت شدہ آبجیکٹس)، جو بدلے میں اسکین کیے جاتے ہیں، بشمول ان کے اندر کوئی بھی میکرو۔</li>
   <li>جدید Office دستاویزات (DOCX، XLSX، PPTX وغیرہ) اور OpenDocument فائلیں ZIP آرکائیوز ہیں، اور انہیں اسی طرح اسکین کیا جاتا ہے، بشمول ان کے اندر کوئی بھی میکرو حصے۔</li>
  </ul>
 </li>
</ul></div>

<div dir="rtl">وہی حدود لاگو ہوتی ہیں جو آرکائیوز کے لیے ہیں: ہدایات <code dir="ltr">max_decompressed_entry_size</code> اور <code dir="ltr">max_decompressed_total_size</code> حدود بتاتی ہیں کہ کتنا مواد ڈی کوڈ کیا جائے گا (حدود سے آگے کا مواد کاٹ دیا جاتا ہے، اور اسکین کو جزوی کے طور پر نشان زد کیا جاتا ہے)، ایک PDF دستاویز سے سامنے آنے والے اندراجات کی تعداد محدود ہے، اور خفیہ کردہ PDF دستاویزات اور Office دستاویزات مسدود کی جاتی ہیں جب <code dir="ltr">block_encrypted_archives</code> فعال ہو (بصورت دیگر، اسکین کو جزوی کے طور پر نشان زد کیا جاتا ہے، کیونکہ خفیہ کردہ مواد اسکین نہیں کیا جا سکتا)۔ جزوی اسکین کی رپورٹنگ کے لیے دیکھیں <a href="#user-content-SECTION3">اسکینر API</a>۔<br /><br /></div>

---


### <div dir="rtl">۹. <a name="SECTION9"></a>قانونی معلومات</div>

#### <div dir="rtl">۹.۰ سیکشن پریامبل<br /><br /></div>

<div dir="rtl">دستاویزات کا یہ حصہ پیکیج کے استعمال اور طریقۂ کار کے بارے میں ممکنہ قانونی پہلوؤں کی وضاحت کرتا ہے، اور کچھ بنیادی متعلقہ معلومات فراہم کرتا ہے۔ یہ کچھ صارفین کے لیے اہم ہو سکتا ہے تاکہ وہ ان ممالک میں موجود کسی بھی قانونی تقاضے کی تعمیل یقینی بنا سکیں جہاں وہ کام کرتے ہیں، اور کچھ صارفین کو اس معلومات کے مطابق اپنی ویب سائٹ کی پالیسیاں تبدیل کرنے کی ضرورت ہو سکتی ہے۔<br /><br /></div>

<div dir="rtl">براہ کرم نوٹ کریں کہ میں (پیکیج کا مصنف) وکیل نہیں ہوں، اور نہ ہی کسی قسم کا اہل قانونی پیشہ ور ہوں۔ اس لیے میں قانونی مشورہ دینے کا قانونی طور پر اہل نہیں۔ نیز، بعض صورتوں میں، درست قانونی تقاضے مختلف ممالک اور دائرہ اختیار کے درمیان مختلف ہو سکتے ہیں، اور یہ مختلف قانونی تقاضے کبھی کبھی متصادم بھی ہو سکتے ہیں (مثلاً، ان ممالک کی مثال جہاں "<a dir="ltr" href="https://en.wikipedia.org/wiki/Right_to_privacy">رازداری کے حقوق</a>" اور "<a dir="ltr" href="https://en.wikipedia.org/wiki/Right_to_be_forgotten">بھول جانے کا حق</a>" کی حمایت کی جاتی ہے، ان ممالک کے مقابلے جن میں طویل "<a dir="ltr" href="https://en.wikipedia.org/wiki/Data_retention">ڈیٹا برقرار رکھنے</a>" کی حمایت کی جاتی ہے)۔ یہ بھی غور کریں کہ پیکیج تک رسائی مخصوص ممالک یا دائرہ اختیار تک محدود نہیں، اس لیے پیکیج کے صارفین کا جغرافیائی طور پر متنوع ہونا ممکن ہے۔ ان نکات کو مدنظر رکھتے ہوئے، میں اس پوزیشن میں نہیں کہ یہ بتا سکوں کہ تمام صارفین کے لیے، ہر پہلو سے "قانونی طور پر تعمیل" کا کیا مطلب ہے۔ تاہم، مجھے امید ہے کہ یہاں دی گئی معلومات آپ کو خود فیصلہ کرنے میں مدد دیں گی کہ پیکیج کے تناظر میں قانونی طور پر تعمیل برقرار رکھنے کے لیے آپ کو کیا کرنا ہوگا۔ اگر یہاں دی گئی معلومات کے بارے میں آپ کو کوئی شک یا تشویش ہو، یا اگر آپ کو قانونی نقطۂ نظر سے مزید مدد اور مشورے کی ضرورت ہو، تو میں آپ کو کسی اہل قانونی پیشہ ور سے مشورہ کرنے کا مشورہ دوں گا۔<br /><br /></div>

#### <div dir="rtl">۹.۱ ذمہ داری<br /><br /></div>

<div dir="rtl">جیسا کہ پیکیج کے لائسنس میں پہلے ہی بیان کیا گیا ہے، پیکیج کسی بھی وارنٹی کے بغیر فراہم کی جاتی ہے۔ اس میں ذمہ داری کا تمام دائرہ شامل ہے (لیکن اس تک محدود نہیں)۔ پیکیج آپ کو آپ کی سہولت کے لیے فراہم کی جاتی ہے، اس امید میں کہ یہ مفید ہوگی اور آپ کے لیے کچھ فائدہ مند ہوگی۔ تاہم، پیکیج کا استعمال یا عمل درآمد آپ کا اپنا انتخاب ہے۔ آپ پیکیج استعمال کرنے یا اسے لاگو کرنے کے پابند نہیں، لیکن جب آپ ایسا کرتے ہیں تو آپ اس فیصلے کے ذمہ دار ہیں۔ نہ میں، اور نہ ہی پیکیج میں تعاون کرنے والے دیگر افراد، آپ کے فیصلوں کے نتائج کے لیے قانونی طور پر ذمہ دار ہیں، خواہ وہ براہ راست، بالواسطہ، مضمر ہوں یا کسی اور طرح۔<br /><br /></div>

#### <div dir="rtl">۹.۲ فریق ثالث<br /><br /></div>

<div dir="rtl">اس کی درست کنفیگریشن اور عمل درآمد پر منحصر ہے کہ پیکیج بعض صورتوں میں فریق ثالث کے ساتھ بات چیت اور معلومات کا اشتراک کر سکتا ہے۔ بعض دائرہ اختیار میں، بعض سیاق و سباق میں، اس معلومات کو "<a dir="ltr" href="https://en.wikipedia.org/wiki/Personal_data">ذاتی طور پر قابلِ شناخت معلومات</a>" (PII) کہا جا سکتا ہے۔<br /><br /></div>

<div dir="rtl">یہ معلومات یہ فریق ثالث کیسے استعمال کر سکتے ہیں، یہ ان کی اپنی پالیسیوں کے تابع ہے اور اس دستاویز کے دائرے سے باہر ہے۔ تاہم، ایسی تمام صورتوں میں، ان فریق ثالث کے ساتھ معلومات کا اشتراک غیر فعال کیا جا سکتا ہے۔ ایسی تمام صورتوں میں، اگر آپ اسے فعال کرنے کا انتخاب کرتے ہیں تو ان فریق ثالث کی جانب سے PII کی رازداری، سلامتی اور استعمال سے متعلق آپ کی کسی بھی تشویش کی تحقیق کرنا آپ کی ذمہ داری ہے۔ اگر کوئی شک ہو، یا اگر آپ PII کے حوالے سے ان فریق ثالث کے رویے سے مطمئن نہ ہوں، تو بہتر ہے کہ ان فریق ثالث کے ساتھ معلومات کا تمام اشتراک غیر فعال کر دیں۔<br /><br /></div>

<div dir="rtl">شفافیت کے لیے، کس قسم کی معلومات کس کے ساتھ شیئر کی جاتی ہیں، اس کی وضاحت نیچے دی گئی ہے۔<br /><br /></div>

##### <div dir="rtl">۹.۲.۱ URL سکینر<br /><br /></div>

<div dir="rtl">فائل اپ لوڈز میں ملنے والے URL، پیکیج کی کنفیگریشن پر منحصر ہے، <code dir="ltr">Google Safe Browsing API</code> کے ساتھ شیئر کیے جا سکتے ہیں۔ Google Safe Browsing API کو درست کام کرنے کے لیے API کیز درکار ہیں، اس لیے یہ ڈیفالٹ طور پر غیر فعال ہے۔<br /><br /></div>

<div dir="rtl">متعلقہ کنفیگریشن ہدایات:<br /></div>
<div dir="rtl"><ul>
 <li><code dir="ltr">google_api_key</code> &lt;- <code dir="ltr">urlscanner</code></li>
</ul></div>

##### <div dir="rtl">۹.۲.۲ VIRUS TOTAL<br /><br /></div>

<div dir="rtl">جب phpMussel کوئی فائل اپ لوڈ اسکین کرتا ہے تو ان فائلوں کے ہیش، پیکیج کی کنفیگریشن پر منحصر ہے، Virus Total API کے ساتھ شیئر کیے جا سکتے ہیں۔ مستقبل میں کسی وقت پوری فائلیں شیئر کرنے کا بھی منصوبہ ہے، لیکن یہ خصوصیت اس وقت پیکیج میں معاون نہیں۔ Virus Total API کو درست کام کرنے کے لیے API کی درکار ہے، اس لیے یہ ڈیفالٹ طور پر غیر فعال ہے۔<br /><br /></div>

<div dir="rtl">Virus Total کے ساتھ شیئر کی گئی معلومات (بشمول فائلیں اور متعلقہ فائل میٹا ڈیٹا) تحقیق کے مقاصد کے لیے ان کے شرکاء، ملحقہ اداروں اور دیگر کئی لوگوں کے ساتھ بھی شیئر کی جا سکتی ہیں۔ اس کی مزید تفصیل ان کی رازداری کی پالیسی میں دی گئی ہے۔<br /><br /></div>

<div dir="rtl">دیکھیں: <a dir="ltr" href="https://support.virustotal.com/hc/en-us/articles/115002168385-Privacy-Policy">Privacy Policy &ndash; VirusTotal</a>۔<br /><br /></div>

<div dir="rtl">متعلقہ کنفیگریشن ہدایات:<br /></div>
<div dir="rtl"><ul>
 <li><code dir="ltr">vt_public_api_key</code> &lt;- <code dir="ltr">virustotal</code></li>
</ul></div>

#### <div dir="rtl">۹.۳ لاگنگ<br /><br /></div>

<div dir="rtl">لاگنگ کئی وجوہات سے phpMussel کا ایک اہم حصہ ہے۔ لاگنگ کے بغیر غلط مثبت (false positives) کی تشخیص، یہ معلوم کرنا کہ phpMussel کسی خاص سیاق و سباق میں کتنا مؤثر ہے، اور یہ جاننا مشکل ہو سکتا ہے کہ اس کی کمی کہاں ہے اور اسے حسب منشا کام جاری رکھنے کے لیے اس کی کنفیگریشن یا دستخطوں میں کیا تبدیلیاں درکار ہوں گی۔ تاہم، ہر صارف کے لیے لاگنگ مطلوب نہ ہو، اور یہ مکمل طور پر اختیاری ہے۔ phpMussel میں لاگنگ ڈیفالٹ طور پر غیر فعال ہے۔ اسے فعال کرنے کے لیے phpMussel کو اسی کے مطابق کنفیگر کرنا ہوگا۔<br /><br /></div>

<div dir="rtl">نیز، یہ کہ لاگنگ قانونی طور پر جائز ہے یا نہیں، اور کس حد تک جائز ہے (مثلاً کس قسم کی معلومات لاگ کی جا سکتی ہیں، کتنے عرصے تک، اور کن حالات میں)، یہ دائرہ اختیار اور اس سیاق و سباق پر منحصر ہے جس میں phpMussel لاگو کیا گیا ہے (مثلاً آپ بطور فرد کام کر رہے ہیں یا بطور کارپوریٹ ادارہ، اور تجارتی یا غیر تجارتی بنیاد پر)۔ اس لیے اس حصے کو غور سے پڑھنا آپ کے لیے مفید ہو سکتا ہے۔<br /><br /></div>

<div dir="rtl">phpMussel کئی اقسام کی لاگنگ کر سکتا ہے۔ مختلف قسم کی لاگنگ میں مختلف وجوہات کے لیے مختلف معلومات شامل ہوتی ہیں۔<br /><br /></div>

##### <div dir="rtl">۹.۳.۰ اسکین لاگز<br /><br /></div>

<div dir="rtl">پیکیج کنفیگریشن میں فعال ہونے پر، phpMussel اپنی اسکین کردہ فائلوں کے لاگ رکھتا ہے۔ اس قسم کی لاگنگ دو مختلف فارمیٹس میں دستیاب ہے:<br /></div>
<div dir="rtl"><ul>
 <li>انسانی پڑھنے کے قابل لاگ فائلیں۔</li>
 <li>سیریلائزڈ لاگ فائلیں۔</li>
</ul></div>

<div dir="rtl">انسانی پڑھنے کے قابل لاگ فائل میں اندراجات عموماً کچھ یوں نظر آتے ہیں (مثال کے طور پر):<br /><br /></div>

```
Sun, 19 Jul 2020 13:33:31 +0800 شروع۔
→ "ascii_standard_testfile.txt" چیک کیا جا رہا ہے۔
─→ نشاندہی: phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)!
Sun, 19 Jul 2020 13:33:31 +0800 ختم۔
```

<div dir="rtl">اسکین لاگ کے اندراج میں عموماً درج ذیل معلومات شامل ہوتی ہیں:<br /></div>
<div dir="rtl"><ul>
 <li>فائل کی اسکین کی جانے والی تاریخ اور وقت۔</li>
 <li>اسکین کی گئی فائل کا نام۔</li>
 <li>فائل میں کیا پایا گیا (اگر کچھ پایا گیا ہو)۔</li>
</ul></div>

<div dir="rtl">متعلقہ کنفیگریشن ہدایات:<br /></div>
<div dir="rtl"><ul>
 <li><code dir="ltr">scan_log</code> &lt;- <code dir="ltr">general</code></li>
 <li><code dir="ltr">scan_log_serialized</code> &lt;- <code dir="ltr">general</code></li>
</ul></div>

<div dir="rtl">جب یہ ہدایات خالی چھوڑ دی جائیں تو اس قسم کی لاگنگ غیر فعال رہے گی۔<br /><br /></div>

##### <div dir="rtl">۹.۳.۱ بلاک شدہ اپ لوڈز<br /><br /></div>

<div dir="rtl">پیکیج کنفیگریشن میں فعال ہونے پر، phpMussel بلاک شدہ اپ لوڈز کے لاگ رکھتا ہے۔<br /><br /></div>

<div dir="rtl">مثال کے طور پر ایک لاگ اندراج:<br /><br /></div>

<pre dir="rtl">
تاریخ: <code dir="ltr">Sun, 19 Jul 2020 13:33:31 +0800</code>
IP پتہ: <code dir="ltr">127.0.0.x</code>
== اسکین کے نتائج (کیوں نشان زد کیا گیا) ==
نشاندہی: <code dir="ltr">phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)</code>!
== ہیش دستخط کی تعمیر نو ==
<code dir="ltr">dcacac499064454218823fbabff7e09b5b011c0c877ee6f215f35bffb195b6e9:654:ascii_standard_testfile.txt</code>
قرنطینہ میں بطور "<code dir="ltr">1595142388-2e017ea9ac1478e45dc15794a1fc18c0.qfu</code>" رکھا گیا۔
</pre>

<div dir="rtl">ان لاگ اندراجات میں عموماً درج ذیل معلومات شامل ہوتی ہیں:<br /></div>
<div dir="rtl"><ul>
 <li>اپ لوڈ کی تاریخ اور وقت۔</li>
 <li>جس IP پتے سے اپ لوڈ آیا۔</li>
 <li>فائل کو کیوں بلاک کیا گیا (کیا نشاندہی ہوئی)۔</li>
 <li>بلاک شدہ فائل کا نام۔</li>
 <li>بلاک شدہ فائل کا چیک سم اور حجم۔</li>
 <li>آیا فائل قرنطینہ میں رکھی گئی اور کس اندرونی نام سے۔</li>
</ul></div>

<div dir="rtl">متعلقہ کنفیگریشن ہدایات:<br /></div>
<div dir="rtl"><ul>
 <li><code dir="ltr">uploads_log</code> &lt;- <code dir="ltr">web</code></li>
</ul></div>

##### <div dir="rtl">۹.۳.۲ فرنٹ اینڈ لاگنگ<br /><br /></div>

<div dir="rtl">اس قسم کی لاگنگ فرنٹ اینڈ میں لاگ ان کی کوششوں سے متعلق ہے، اور یہ صرف اس وقت ہوتی ہے جب کوئی صارف فرنٹ اینڈ میں لاگ ان کرنے کی کوشش کرے (بشرطیکہ فرنٹ اینڈ تک رسائی فعال ہو)۔<br /><br /></div>

<div dir="rtl">فرنٹ اینڈ لاگ کا اندراج لاگ ان کرنے کی کوشش کرنے والے صارف کا IP پتہ، کوشش کی تاریخ اور وقت، اور کوشش کا نتیجہ (کامیابی سے لاگ ان ہوا، یا لاگ ان ناکام رہا) پر مشتمل ہوتا ہے۔ فرنٹ اینڈ لاگ کا اندراج عموماً کچھ یوں نظر آتا ہے (مثال کے طور پر):<br /><br /></div>

```
x.x.x.x - Day, dd Mon 20xx hh:ii:ss +0000 - "admin" - لاگ ان ہوا۔
```

<div dir="rtl">متعلقہ کنفیگریشن ہدایات:<br /></div>
<div dir="rtl"><ul>
 <li><code dir="ltr">frontend_log</code> &lt;- <code dir="ltr">general</code></li>
</ul></div>

##### <div dir="rtl">۹.۳.۳ لاگ روٹیشن<br /><br /></div>

<div dir="rtl">آپ کچھ عرصے بعد لاگز کو ختم کرنا چاہیں، یا قانوناً ایسا کرنے کی ضرورت ہو سکتی ہے (یعنی قانوناً آپ لاگز کتنے عرصے تک رکھ سکتے ہیں، یہ قانون کی طرف سے محدود ہو سکتا ہے)۔ آپ یہ اپنی پیکیج کنفیگریشن کے مطابق لاگ فائلوں کے ناموں میں تاریخ/وقت کے مارکر شامل کر کے (مثلاً <code dir="ltr">{yyyy}-{mm}-{dd}.log</code>)، اور پھر لاگ روٹیشن فعال کر کے حاصل کر سکتے ہیں (لاگ روٹیشن آپ کو یہ اجازت دیتی ہے کہ جب مخصوص حدود سے تجاوز ہو تو لاگ فائلوں پر کوئی کارروائی کی جائے)۔<br /><br /></div>

<div dir="rtl">مثال کے طور پر: اگر مجھے قانوناً 30 دن بعد لاگز حذف کرنا ضروری ہو تو میں اپنی لاگ فائلوں کے ناموں میں <code dir="ltr">{dd}.log</code> رکھ سکتا ہوں (<code dir="ltr">{dd}</code> دن کی نمائندگی کرتا ہے)، <code dir="ltr">log_rotation_limit</code> کی قدر 30 مقرر کر سکتا ہوں، اور <code dir="ltr">log_rotation_action</code> کی قدر <code dir="ltr">Delete</code> مقرر کر سکتا ہوں۔<br /><br /></div>

<div dir="rtl">اس کے برعکس، اگر آپ کو لاگز طویل عرصے تک رکھنے کی ضرورت ہو تو آپ یا تو لاگ روٹیشن استعمال نہ کریں، یا <code dir="ltr">log_rotation_action</code> کی قدر <code dir="ltr">Archive</code> مقرر کریں تاکہ لاگ فائلیں کمپریس ہو جائیں اور اس طرح وہ جو کل ڈسک جگہ لیتی ہیں وہ کم ہو جائے۔<br /><br /></div>

<div dir="rtl">متعلقہ کنفیگریشن ہدایات:<br /></div>
<div dir="rtl"><ul>
 <li><code dir="ltr">log_rotation_limit</code> &lt;- <code dir="ltr">general</code></li>
 <li><code dir="ltr">log_rotation_action</code> &lt;- <code dir="ltr">general</code></li>
</ul></div>

##### <div dir="rtl">۹.۳.۴ لاگ ٹرنکیشن<br /><br /></div>

<div dir="rtl">انفرادی لاگ فائلوں کو بھی اس وقت کاٹا (truncate) جا سکتا ہے جب وہ ایک مخصوص حجم سے تجاوز کر جائیں، اگر آپ کو ایسا کرنے کی ضرورت یا خواہش ہو۔<br /><br /></div>

<div dir="rtl">متعلقہ کنفیگریشن ہدایات:<br /></div>
<div dir="rtl"><ul>
 <li><code dir="ltr">truncate</code> &lt;- <code dir="ltr">general</code></li>
</ul></div>

##### <div dir="rtl">۹.۳.۵ IP پتہ PSEUDONYMISATION<br /><br /></div>

<div dir="rtl">سب سے پہلے، اگر آپ اس اصطلاح سے واقف نہیں ہیں: "pseudonymisation" سے مراد ذاتی ڈیٹا کی ایسی کارروائی ہے جس کے بعد وہ بغیر اضافی معلومات کے کسی مخصوص ڈیٹا سبجیکٹ سے منسوب نہیں کیا جا سکتا، بشرطیکہ ایسی اضافی معلومات الگ رکھی جائیں اور تکنیکی و تنظیمی تدابیر کے تابع ہوں تاکہ یہ یقینی ہو کہ ذاتی ڈیٹا کسی قدرتی شخص سے منسوب نہ کیا جا سکے۔<br /><br /></div>

<div dir="rtl">مندرجہ ذیل وسائل اس سے مزید تفصیل میں وضاحت کرنے میں مدد کرسکتے ہیں:</div>
<div dir="rtl"><ul>
 <li><a dir="ltr" href="https://www.trust-hub.com/news/what-is-pseudonymisation/">[trust-hub.com] What is pseudonymisation?</a></li>
 <li><a dir="ltr" href="https://en.wikipedia.org/wiki/Pseudonymization">[Wikipedia] Pseudonymization</a></li>
</ul></div>

<div dir="rtl">بعض حالات میں، آپ کو قانوناً جمع، کارروائی یا محفوظ کیے گئے کسی بھی PII کو گمنام (anonymise) یا pseudonymise کرنا پڑ سکتا ہے۔ اگرچہ یہ تصور کافی عرصے سے موجود ہے، GDPR/DSGVO خاص طور پر "pseudonymisation" کا ذکر کرتا ہے اور اس کی حوصلہ افزائی کرتا ہے۔<br /><br /></div>

<div dir="rtl">اگر آپ کو ایسا کرنے کی ضرورت یا خواہش ہو تو phpMussel لاگ کرتے وقت IP پتوں کو pseudonymise کر سکتا ہے۔ جب phpMussel IP پتوں کو pseudonymise کرتا ہے تو لاگ کرتے وقت IPv4 پتوں کا آخری آکٹیٹ، اور IPv6 پتوں کے دوسرے حصے کے بعد ہر چیز "x" سے ظاہر کی جاتی ہے (عملاً IPv4 پتہ اس 24ویں سب نیٹ کے پہلے پتے تک، جس میں وہ آتا ہے، اور IPv6 پتہ اس 32ویں سب نیٹ کے پہلے پتے تک، جس میں وہ آتا ہے، گول کر دیا جاتا ہے)۔<br /><br /></div>

<div dir="rtl">متعلقہ کنفیگریشن ہدایات:<br /></div>
<div dir="rtl"><ul>
 <li><code dir="ltr">pseudonymise_ip_addresses</code> &lt;- <code dir="ltr">legal</code></li>
</ul></div>

##### <div dir="rtl">۹.۳.۶ اعداد و شمار<br /><br /></div>

<div dir="rtl">phpMussel اختیاری طور پر اعداد و شمار، جیسے کسی خاص وقت سے اب تک اسکین اور بلاک کی گئی فائلوں کی کل تعداد، کا سراغ رکھ سکتا ہے۔ یہ خصوصیت ڈیفالٹ طور پر غیر فعال ہے، لیکن پیکیج کنفیگریشن کے ذریعے فعال کی جا سکتی ہے۔ سراغ لگائی گئی معلومات کی قسم کو PII نہیں سمجھا جانا چاہیے۔<br /><br /></div>

<div dir="rtl">متعلقہ کنفیگریشن ہدایات:<br /></div>
<div dir="rtl"><ul>
 <li><code dir="ltr">statistics</code> &lt;- <code dir="ltr">general</code></li>
</ul></div>

##### <div dir="rtl">۹.۳.۷ خفیہ کاری<br /><br /></div>

<div dir="rtl">phpMussel اپنے کیش یا کسی بھی لاگ معلومات کو خفیہ نہیں کرتا۔ کیش اور لاگ کی <a dir="ltr" href="https://en.wikipedia.org/wiki/Encryption">خفیہ کاری</a> مستقبل میں متعارف کرائی جا سکتی ہے، لیکن اس وقت اس کی کوئی مخصوص تجویز نہیں۔ اگر آپ کو اس بات کی فکر ہے کہ غیر مجاز فریق ثالث phpMussel کے ان حصوں تک رسائی حاصل کر سکتے ہیں جن میں PII یا حساس معلومات، جیسے کیش یا لاگ، ہو سکتی ہیں، تو میری سفارش ہے کہ phpMussel کو عوامی طور پر قابلِ رسائی جگہ پر انسٹال نہ کریں (مثلاً phpMussel کو معیاری <code dir="ltr">public_html</code> ڈائریکٹری یا زیادہ تر معیاری ویب سرورز پر دستیاب مساوی ڈائریکٹری سے باہر انسٹال کریں) اور اس ڈائریکٹری کے لیے مناسب حد تک سخت اجازتیں لاگو کریں جہاں یہ موجود ہے۔ اگر یہ آپ کی تشویشات کو حل کرنے کے لیے کافی نہ ہو تو phpMussel کو اس طرح کنفیگر کریں کہ جو قسم کی معلومات آپ کی تشویش کا باعث ہیں وہ شروع ہی سے جمع یا لاگ نہ کی جائیں (مثلاً لاگنگ غیر فعال کر کے)۔<br /><br /></div>

#### <div dir="rtl">۹.۴ کوکیز<br /><br /></div>

<div dir="rtl">جب کوئی صارف فرنٹ اینڈ میں کامیابی سے لاگ ان ہوتا ہے تو phpMussel ایک <a dir="ltr" href="https://en.wikipedia.org/wiki/HTTP_cookie">کوکی</a> سیٹ کرتا ہے تاکہ آگے کی درخواستوں میں صارف کو یاد رکھ سکے (یعنی کوکیز صارف کی لاگ ان سیشن کے لیے تصدیق کے لیے استعمال ہوتی ہیں)۔ لاگ ان صفحے پر کوکی کے بارے میں انتباہ نمایاں طور پر دکھایا جاتا ہے، جو صارف کو خبردار کرتا ہے کہ اگر وہ متعلقہ کارروائی کریں گے تو کوکی سیٹ کی جائے گی۔ کوڈ بیس میں کسی اور مقام پر کوکیز سیٹ نہیں کی جاتیں۔<br /><br /></div>

#### <div dir="rtl">۹.۵ مارکیٹنگ اور اشتہارات<br /><br /></div>

<div dir="rtl">phpMussel مارکیٹنگ یا اشتہارات کے مقاصد کے لیے کوئی معلومات جمع یا کارروائی نہیں کرتا، اور نہ ہی کسی جمع یا لاگ کی گئی معلومات کو فروخت کرتا ہے یا ان سے منافع کماتا ہے۔ phpMussel کوئی تجارتی ادارہ نہیں، اور نہ ہی کسی تجارتی مفادات سے متعلق ہے، اس لیے ایسا کرنا بے معنی ہوگا۔ یہ منصوبے کے آغاز سے ایسا ہی رہا ہے، اور آج بھی ایسا ہی ہے۔ مزید برآں، ایسا کرنا پورے منصوبے کی روح اور مقصود کے خلاف ہوگا، اور جب تک میں اس منصوبے کی نگہداشت جاری رکھوں گا، یہ کبھی نہیں ہوگا۔<br /><br /></div>

#### <div dir="rtl">۹.۶ رازداری کی پالیسی<br /><br /></div>

<div dir="rtl">بعض حالات میں، آپ کو قانوناً اپنی ویب سائٹ کے تمام صفحات اور حصوں پر اپنی رازداری کی پالیسی کا لنک واضح طور پر دکھانا پڑ سکتا ہے۔ یہ اس لحاظ سے اہم ہو سکتا ہے کہ صارفین کو آپ کی رازداری کے درست طریقوں، آپ کی جمع کردہ PII کی اقسام، اور آپ اسے کیسے استعمال کرنا چاہتے ہیں، کے بارے میں مکمل آگاہی ہو۔ phpMussel کے "اپ لوڈ مسترد" صفحے پر ایسا لنک شامل کرنے کے لیے ایک کنفیگریشن ہدایت فراہم کی گئی ہے جو آپ کی رازداری کی پالیسی کا URL بتانے کے لیے استعمال ہوتی ہے۔<br /><br /></div>

<div dir="rtl">متعلقہ کنفیگریشن ہدایات:<br /></div>
<div dir="rtl"><ul>
 <li><code dir="ltr">privacy_policy</code> &lt;- <code dir="ltr">legal</code></li>
</ul></div>

#### <div dir="rtl">۹.۷ GDPR/DSGVO<br /><br /></div>

<div dir="rtl">جنرل ڈیٹا پروٹیکشن ریگولیشن (GDPR) یورپی یونین کا ایک ضابطہ ہے جو 25 مئی 2018 کو نافذ ہوا۔ اس ضابطے کا بنیادی مقصد یورپی یونین کے شہریوں اور باشندوں کو ان کے اپنے ذاتی ڈیٹا پر کنٹرول دینا، اور یورپی یونین کے اندر رازداری اور ذاتی ڈیٹا سے متعلق ضوابط کو یکساں بنانا ہے۔<br /><br /></div>

<div dir="rtl">اس ضابطے میں "ذاتی طور پر قابلِ شناخت معلومات" (PII) کی کارروائی سے متعلق مخصوص شقیں شامل ہیں، جو یورپی یونین سے یا اس کے اندر کسی بھی "ڈیٹا سبجیکٹ" (کسی بھی شناخت شدہ یا قابلِ شناخت قدرتی شخص) کی ہو سکتی ہیں۔ ضابطے کی تعمیل کے لیے "اداروں" (جیسا کہ ضابطے میں بیان کیا گیا ہے)، اور کسی بھی متعلقہ نظام اور عمل کو، ڈیفالٹ طور پر "<a dir="ltr" href="https://en.wikipedia.org/wiki/Privacy_by_design">ڈیزائن کے ذریعے رازداری</a>" لاگو کرنی ہوگی، زیادہ سے زیادہ ممکنہ رازداری کی ترتیبات استعمال کرنی ہوں گی، کسی بھی محفوظ یا کارروائی شدہ معلومات کے لیے ضروری حفاظتی تدابیر لاگو کرنے ہوں گے (بشمول، لیکن ان تک محدود نہیں، ڈیٹا کی pseudonymisation یا مکمل anonymisation)، واضح اور غیر مبہم طور پر ان ڈیٹا کی اقسام کا اعلان کرنا ہوگا جو وہ جمع کرتے ہیں، وہ اس پر کیسے کارروائی کرتے ہیں، کس وجہ سے، کتنے عرصے تک اسے رکھتے ہیں، اور آیا وہ یہ ڈیٹا کسی فریق ثالث کے ساتھ شیئر کرتے ہیں، فریق ثالث کے ساتھ شیئر کیے گئے ڈیٹا کی اقسام، کیسے، کیوں، وغیرہ۔<br /><br /></div>

<div dir="rtl">ڈیٹا پر کارروائی نہیں کی جا سکتی جب تک کہ ضابطے کے مطابق اس کی قانونی بنیاد نہ ہو۔ عام طور پر، اس کا مطلب یہ ہے کہ کسی ڈیٹا سبجیکٹ کے ڈیٹا پر قانونی بنیاد پر کارروائی کے لیے یہ قانونی ذمہ داریوں کے مطابق ہونا چاہیے، یا صرف ڈیٹا سبجیکٹ سے واضح، مکمل آگاہی والی اور غیر مبہم رضامندی حاصل کرنے کے بعد کیا جانا چاہیے۔<br /><br /></div>

<div dir="rtl">چونکہ ضابطے کے پہلو وقت کے ساتھ بدل سکتے ہیں، اس لیے پرانی معلومات پھیلانے سے بچنے کے لیے بہتر ہوگا کہ ضابطے کے بارے میں کسی مستند ذریعے سے جانیں، بجائے اس کے کہ صرف یہاں پیکیج دستاویزات میں متعلقہ معلومات شامل کر دی جائیں (جو ضابطے کے ارتقا کے ساتھ بالآخر پرانی ہو سکتی ہیں)۔<br /><br /></div>

<div dir="rtl"><a dir="ltr" href="https://eur-lex.europa.eu/">EUR-Lex</a> (یورپی یونین کی سرکاری ویب سائٹ کا ایک حصہ جو یورپی یونین کے قانون کے بارے میں معلومات فراہم کرتا ہے) GDPR/DSGVO کے بارے میں وسیع معلومات فراہم کرتا ہے، جو (تحریر کے وقت) 24 مختلف زبانوں میں دستیاب ہے، اور PDF فارمیٹ میں ڈاؤن لوڈ کے لیے بھی دستیاب ہے۔ میں تجویز کرتا ہوں کہ آپ GDPR/DSGVO کے بارے میں مزید جاننے کے لیے ان کی فراہم کردہ معلومات پڑھیں:<br /></div>
<div dir="rtl"><ul>
 <li><a href="https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex:32016R0679">REGULATION (EU) 2016/679 OF THE EUROPEAN PARLIAMENT AND OF THE COUNCIL</a></li>
</ul></div>

<div dir="rtl"><a dir="ltr" href="https://www.intersoft-consulting.de/">Intersoft Consulting</a> بھی GDPR/DSGVO کے بارے میں وسیع معلومات فراہم کرتا ہے، جو جرمن اور انگریزی میں دستیاب ہے، اور GDPR/DSGVO کے بارے میں مزید جاننے کے لیے مفید ہو سکتی ہے:<br /></div>
<div dir="rtl"><ul>
 <li><a href="https://gdpr-info.eu/">General Data Protection Regulation (GDPR) &ndash; Final text neatly arranged</a></li>
</ul></div>

<div dir="rtl">متبادل کے طور پر، Wikipedia پر GDPR/DSGVO کا ایک مختصر (غیر مستند) جائزہ دستیاب ہے:<br /></div>
<div dir="rtl"><ul>
 <li><a href="https://ur.wikipedia.org/wiki/%D8%AC%D9%86%D8%B1%D9%84_%DA%88%DB%8C%D9%B9%D8%A7_%D9%BE%D8%B1%D9%88%D9%B9%DB%8C%DA%A9%D8%B4%D9%86_%D8%B1%DB%8C%DA%AF%D9%88%D9%84%DB%8C%D8%B4%D9%86">جنرل ڈیٹا پروٹیکشن ریگولیشن</a></li>
</ul></div>

---


<div dir="rtl">آخری تازہ کاری: ۲ جنوری ۲۰۲۷ (۲۰۲۷.۰۱.۰۲)۔</div>
