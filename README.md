# mazarna-voice

توليد أصوات دروس عربية بمحرك VoiceStudio (OmniVoice GGUF) على GitHub Actions.

## الصوت الرسمي
- المرجع: `ref/aref-6s.wav` (صوت عارف، ٦ ث).
- الإعدادات: أوزان `Q8_0`، `--steps 32`، `--lang ar`.

## التشغيل
Actions → voice → Run workflow، وبعدين اختار:

| الحقل | المعنى |
|---|---|
| mode | `clone` (صوت عارف) أو `design` (صوت مُصمَّم) أو `batch` (دفعة) |
| text | الجملة، لو mode = clone أو design |
| steps | عدد خطوات فك التشفير (٣٢ = أعلى جودة) |
| ref | مسار المرجع (الافتراضي `ref/aref-6s.wav`) |
| max_lines | أقصى عدد دروس في الدفعة (الافتراضي ١٠٠) |

الدفعة (`batch`) بتقرأ `lessons.txt` — كل سطر درس، وتطلع `out/1.wav` … `out/N.wav` في artifact واحد.

## حدود
- كل تشغيل ~١٠ دقائق تجهيز + ~دقيقة لكل درس.
- أقصى ١٠٠ ملف في التشغيل الواحد (حدود Actions: ٦ ساعات للتشغيل، و٥٠٠ ميجا للـartifact).
- أوزان الموديل ترخيصها **CC-BY-NC — غير تجاري**. التطبيق مجاني؛ لو حصل بيع أو إعلانات مدفوعة لازم موديل Apache-2.0.

## الترخيص والمصدر
- المحرك: https://github.com/debpalash/VoiceStudio (AGPL-3.0)
- الأوزان: https://huggingface.co/Serveurperso/OmniVoice-GGUF (Q8_0)
