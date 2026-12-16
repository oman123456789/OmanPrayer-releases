# أصوات القراءة

| الملف | الوصف | SHA-256 |
| --- | --- | --- |
| `kareem-dict-2.tsv.gz` | قاموس نطق صوت «كريم» المحدّث (يشمل كلمات التشكيل الدقيق) | `2eaa95aa481fd627196f7f2cbdd7ece1860ea4bab62597914216a240ac87852a` |
| `kashshaf-tashkeel.tsv.gz` | كل مقطع يقرؤه التطبيق من الكشاف مشكّلًا مسبقًا: بصمة FNV-1a للنص ← النص المشكّل. التشكيل بنموذج [Tashkeel-v3](https://huggingface.co/gyoom-sa/Tashkeel-v3) (برخصة Apache-2.0) | `7edc862d6d27af86358d6f04dd327f269ef7195bc89ba4f352b8fc92b1247152` |
| `kareem-dict.tsv.gz` | قاموس نطق صوت «كريم»: كل كلمة مشكولة في نص الكشاف (كما يشكّلها التطبيق) ← رموزها الصوتية | `61f08e9f39a6bcdbede651f77535bce3a56356cb327846831a8817b119b3e370` |

- الصوت نفسه: [Piper](https://github.com/rhasspy/piper) ‏`ar_JO-kareem-medium` من [rhasspy/piper-voices](https://huggingface.co/rhasspy/piper-voices) (برخصة MIT)، يُنزَّل من مصدره ويُتحقق من بصمته `4b8adef5…8bca`.
- القاموس ناتج تشغيل مُرمِّز Piper الصوتي (espeak-ng، صوت `ar`) على كلمات نص الكشاف مرة واحدة. لا يحوي برامج.
- تشكيل الكلمات من نموذج [libtashkeel](https://github.com/mush42/libtashkeel) (برخصة MIT).
