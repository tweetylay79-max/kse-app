KSE Android Project V21

ဒီ project က KSE V21 HTML app ကို Android WebView APK အဖြစ် ထုပ်ပိုးထားတာပါ။

APK တည်ဆောက်ရန် GitHub မှာ တင်နည်း (ဖုန်း Browser ဖြင့်)
1. GitHub မှာ kse-app repository ကို ဖွင့်ပါ။
2. Add file > Upload files ကို ရွေးပါ။
3. ဒီ ZIP ကို အရင် Extract လုပ်ပါ။ Extract လုပ်ထားတဲ့ KSE_Android_Project ဖိုလ်ဒါအတွင်းက ဖိုင်/ဖိုလ်ဒါအားလုံးကို repository ရဲ့ root ထဲ တင်ပါ။
   အရေးကြီး: ZIP ဖိုင်တစ်ဖိုင်တည်းကိုသာ တင်ရင် workflow အလုပ်မလုပ်ပါ။ .github ဖိုလ်ဒါကိုလည်း မပျောက်စေဘဲ တင်ပါ။
4. Commit changes ကိုနှိပ်ပါ။
5. Repository ရဲ့ Actions tab ကိုဖွင့်ပါ။ Build KSE Android APK workflow ကိုရွေးပြီး Run workflow ကိုနှိပ်ပါ (push လုပ်ပြီး auto-run ဖြစ်နိုင်ပါတယ်)။
6. Workflow အောင်မြင်ပြီးရင် run ကိုဖွင့်၊ Artifacts အောက်က KSE-debug-APK ကို ဒေါင်းလုဒ်လုပ်ပါ။ ZIP ကို extract လုပ်ပြီး app-debug.apk ကို Android ဖုန်းမှာ install လုပ်ပါ။

Build requirements:
- JDK 17
- Gradle 8.7
- Android SDK platform 35, build-tools 35.0.0

မှတ်ချက်:
- ဒီ project သည် V21 ကို အခြေခံထားပြီး Firebase Cloud Sync ပါဝင်သည်ဟု မဆိုလိုပါ။ လက်ရှိ app data သည် device-local storage ကို အသုံးပြုနိုင်သည်။
- APK သည် debug build ဖြစ်သည်။ Play Store တင်ရန် signed release build သီးခြားလိုအပ်သည်။
