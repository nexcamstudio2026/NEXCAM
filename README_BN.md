# NEXCAM: শুধু ফোন দিয়ে APK বানানোর গাইড (বাংলা)

> **সত্যি কথা আগে:** আমি এখানে APK বানাতে পারিনি, কারণ আমার পরিবেশে Android SDK ও Maven সার্ভার বন্ধ। তাই এখন পর্যন্ত **কোনো APK তৈরি বা পরীক্ষা হয়নি**।
> নিচের পদ্ধতিতে GitHub-এর বিনামূল্যের সার্ভার আপনার হয়ে APK বানাবে। এটা সফল হলেই কেবল APK তৈরি হয়েছে বলা যাবে।
> প্রথমবার বিল্ডে ছোটখাটো কোড-ত্রুটি আসতে পারে। এটা স্বাভাবিক। তখন লাল ত্রুটির লেখা আমাকে পাঠালে আমি ঠিক করে নতুন ZIP দেব।

## কোন পদ্ধতি বেছে নেবেন

| পদ্ধতি | কেমন | সুপারিশ |
|---|---|---|
| **ক. GitHub Actions (ফোনের ব্রাউজারে)** | বিনামূল্যে, শুধু ব্রাউজার লাগে, ফোনের RAM/ব্যাটারি লাগে না | **এটাই ব্যবহার করুন** |
| খ. Termux + git | বিনামূল্যে, কমান্ড টাইপ করতে হয় | ক কাজ না করলে |
| গ. AndroidIDE (ফোনেই বিল্ড) | বিনামূল্যে, কিন্তু খুব ভারী | সুপারিশ করি না (নিচে কারণ) |

---

## পদ্ধতি ক: GitHub Actions দিয়ে (ধাপে ধাপে)

আপনার লাগবে: ইন্টারনেট, Chrome ব্রাউজার, একটি ইমেইল। কোনো টাকা লাগবে না।

### ধাপ ১: ফোনে ZIP ফাইল রাখুন
আমি যে `NEXCAM.zip` পাঠিয়েছি সেটা ফোনে ডাউনলোড করুন। **ZIP খুলবেন না**, ZIP হিসেবেই রাখুন। ফাইলের নাম ঠিক `NEXCAM.zip` থাকতে হবে।

### ধাপ ২: GitHub অ্যাকাউন্ট খুলুন
1. Chrome-এ `github.com` খুলুন, **Sign up** চাপুন।
2. ইমেইল, পাসওয়ার্ড ও ইউজারনেম দিন। ইমেইলে আসা কোড দিয়ে যাচাই করুন।
3. মোবাইলে পেজ ছোট দেখালে Chrome-এর ⋮ মেনু থেকে **Desktop site** চালু করুন। এতে বাটনগুলো খুঁজে পাওয়া সহজ হয়।

### ধাপ ৩: নতুন রিপোজিটরি বানান
1. উপরে **+** চাপুন, তারপর **New repository**।
2. নাম দিন `nexcam`।
3. **Public** বেছে নিন। (Public হলে বিল্ড মিনিট বিনামূল্যে ও সীমাহীন।)
4. নিচে **Create repository** চাপুন।

### ধাপ ৪: ZIP আপলোড করুন
1. নতুন পেজে **uploading an existing file** লেখাটা চাপুন (না পেলে **Add file > Upload files**)।
2. **choose your files** চাপুন, ফোনের ফাইল থেকে `NEXCAM.zip` বেছে নিন।
3. আপলোড শেষ হলে নিচে **Commit changes** চাপুন।

### ধাপ ৫: বিল্ডের নির্দেশনা ফাইল যোগ করুন
1. **Add file > Create new file** চাপুন।
2. ওপরে নামের ঘরে ঠিক এটা লিখুন (স্ল্যাশসহ, একটুও ভুল না করে):

       .github/workflows/build-apk.yml

3. বড় ঘরে নিচের লেখাটা **সম্পূর্ণ কপি করে পেস্ট করুন** (এই গাইডের একদম নিচে "বিল্ড ফাইল" অংশে আছে)।
4. **Commit changes** চাপুন, তারপর আবার **Commit changes**।

### ধাপ ৬: বিল্ড চালু হয়েছে কি দেখুন
1. উপরের **Actions** ট্যাবে যান।
2. **Build debug APK** নামে একটি কাজ চলছে দেখবেন (হলুদ ঘুরন্ত চিহ্ন)।
3. যদি **I understand my workflows, go ahead and enable them** বাটন দেখেন, সেটা চাপুন।
4. চালু না হলে বাঁ পাশে **Build debug APK** > ডানে **Run workflow** > সবুজ **Run workflow** চাপুন।
5. ১০ থেকে ২০ মিনিট অপেক্ষা করুন। প্রথমবার বেশি সময় লাগে।

### ধাপ ৭: ফলাফল
- **সবুজ টিক ✓** হলে বিল্ড সফল। 
- **লাল ✗** হলে বিল্ড ব্যর্থ। সেই কাজটি খুলুন, লাল রঙের ধাপ চাপুন, প্রথম কয়েকটি লাল লাইন কপি করে আমাকে পাঠান। আমি ঠিক করে নতুন ZIP দেব। (আপনি ধাপ ৪ থেকে নতুন ZIP আবার আপলোড করবেন, আগের ফাইল প্রতিস্থাপন হবে।)

### ধাপ ৮: APK ডাউনলোড
সফল হলে:
1. রিপোজিটরির মূল পেজে ডান পাশে **Releases** চাপুন (Desktop site চালু থাকলে দেখা যায়)।
2. সর্বশেষ **NEXCAM debug build** খুলুন।
3. **Assets** এর নিচে `NEXCAM-debug.apk` চাপলে সরাসরি ডাউনলোড হবে।

(বিকল্প: সফল কাজের পেজের নিচে **Artifacts** থেকে `NEXCAM-debug-apk` নামলে সেটা ZIP আকারে আসে; ফাইল অ্যাপ দিয়ে খুললে ভেতরে APK পাবেন।)

### ধাপ ৯: ফোনে ইনস্টল
1. ডাউনলোড করা `NEXCAM-debug.apk` চাপুন।
2. "Install unknown apps" জিজ্ঞেস করলে **Settings** চাপুন, আপনার ব্রাউজার বা ফাইল অ্যাপের জন্য **Allow** করুন, ফিরে এসে **Install** চাপুন।
3. Play Protect সতর্ক করলে **Install anyway** (এটা আপনার নিজের বানানো পরীক্ষামূলক অ্যাপ, তাই এমন হয়)।
4. অ্যাপ খুলে ক্যামেরা ও মাইক্রোফোনের অনুমতি দিন।
5. **Studio > ⚙ Settings > Language** থেকে ভাষা বদলে দেখুন।

**ন্যূনতম প্রয়োজন:** Android 8.0 (API 26) বা নতুন। ডুয়াল ক্যামেরা ও 8K শুধু যে ফোনে হার্ডওয়্যার সমর্থন করে সেখানেই দেখাবে।

---

## পদ্ধতি খ: Termux দিয়ে (ক কাজ না করলে)

আপনি ফোনেই git দিয়ে আপলোড করবেন, ZIP-এর ভেতরের সব ফাইল সরাসরি যাবে।
1. **F-Droid** (f-droid.org) থেকে **Termux** ইনস্টল করুন। (Play Store-এর Termux পুরোনো, ব্যবহার করবেন না।)
2. Termux-এ লিখুন:

       pkg update -y && pkg install -y git unzip
       termux-setup-storage

   অনুমতি চাইলে Allow করুন।
3. GitHub-এ Settings > Developer settings > Personal access tokens > **Tokens (classic)** > Generate, **repo** টিক দিন, টোকেন কপি করুন (পাসওয়ার্ডের মতো গোপন রাখুন)।
4. Termux-এ (নিজের নাম বসান):

       cd ~ && unzip ~/storage/downloads/NEXCAM.zip && cd NEXCAM
       git init && git add -A && git commit -m "NEXCAM" && git branch -M main
       git remote add origin https://github.com/আপনার-ইউজারনেম/nexcam.git
       git push -u origin main

   ইউজারনেম ও পাসওয়ার্ড চাইলে পাসওয়ার্ডের জায়গায় টোকেন দিন।
5. তারপর ধাপ ৬ থেকে ঠিক একইভাবে চলুন। এই ZIP-এর ভেতরেই বিল্ড ফাইল (`.github/workflows/build-apk.yml`) আছে।

## পদ্ধতি গ: AndroidIDE কেন সুপারিশ করি না

AndroidIDE ফোনেই Gradle প্রজেক্ট বিল্ড করতে পারে, কিন্তু NEXCAM-এর জন্য ঝুঁকিপূর্ণ:
- প্রজেক্টে Jetpack Compose, Media3, CameraX ও ML Kit আছে। ফোনে বিল্ডে সহজেই ৬ GB+ RAM লাগে, ফোন হ্যাং বা গরম হয়, বিল্ড মাঝপথে বন্ধ হতে পারে।
- নতুন Android Gradle Plugin (8.7) ফোনের ARM-এ চলার মতো `aapt2` টুল ঠিকমতো না-ও পেতে পারে; তখন আলাদা সেটআপ লাগে।
- আমি এটা পরীক্ষা করতে পারিনি, তাই কাজ করবে বলে কথা দিতে পারি না।
চেষ্টা করতে চাইলে: AndroidIDE-র অফিসিয়াল GitHub Releases থেকে নামান, ZIP খুলে প্রজেক্ট খুলুন। প্রজেক্টে JDK 17 ও Gradle 8.9 লাগে (নিচে দেখুন)। সমস্যা হলে পদ্ধতি ক-তে ফিরুন।

## সামঞ্জস্য (Java ও Gradle) যা যাচাই করেছি

| বিষয় | মান |
|---|---|
| Java (JDK) | 17 (প্রজেক্ট ও বিল্ড সার্ভার দুটোতেই) |
| Gradle | 8.9 (wrapper-এ ঠিক করা, `gradlew` ফাইল ZIP-এ আছে) |
| Android Gradle Plugin | 8.7.3 (Gradle 8.9 ও JDK 17-এর সাথে মেলে) |
| Kotlin | 2.0.21 |
| compileSdk / minSdk | 35 / 26 |

এই সংস্করণগুলো একে অপরের সাথে মিলিয়ে দেখেছি এবং ভাষা-পরীক্ষার Gradle কাজটি একটি পরীক্ষামূলক প্রজেক্টে চালিয়ে দেখেছি। তবে আসল অ্যাপের কম্পাইল এখনো হয়নি।

## খরচ
সবকিছুই বিনামূল্যে: GitHub (Public repo), GitHub Actions, Gradle, Kotlin, CameraX, Media3, ML Kit অন-ডিভাইস। কোনো পেইড API বা সাবস্ক্রিপশন নেই। AdMob শুধু Google-এর টেস্ট বিজ্ঞাপন দেখায়।

## সমস্যা হলে আমাকে কী পাঠাবেন
লাল ✗ কাজটি খুলে ব্যর্থ ধাপ চাপুন, সেখানকার প্রথম লাল লাইনগুলো (যেখানে `error:` বা `e: file://...` লেখা) কপি করে পাঠান। স্ক্রিনশটও চলবে।

---

## বিল্ড ফাইল (ধাপ ৫-এ পেস্ট করার জন্য)

এই পুরো লেখাটি কপি করুন:

```yaml
# Free APK build on GitHub's servers (works entirely from a phone browser).
# Two ways to use it:
#  1) Repo contains the NEXCAM project files directly (gradlew at the top)  -> builds that.
#  2) Repo contains only NEXCAM.zip + this file                              -> unzips it, then builds.
name: Build debug APK
on:
  push:
  workflow_dispatch:
permissions:
  contents: write
jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 40
    steps:
      - uses: actions/checkout@v4
      - name: Find the project
        id: find
        run: |
          if [ -f NEXCAM.zip ] && [ ! -f gradlew ]; then
            mkdir -p _src && unzip -q NEXCAM.zip -d _src
          fi
          DIR=$(dirname "$(find . -name gradlew -not -path './.git/*' | head -n 1)")
          echo "Project folder: $DIR"
          echo "dir=$DIR" >> "$GITHUB_OUTPUT"
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
      - name: Check translations
        working-directory: ${{ steps.find.outputs.dir }}
        run: |
          chmod +x gradlew
          ./gradlew checkTranslations --stacktrace
      - name: Build debug APK
        working-directory: ${{ steps.find.outputs.dir }}
        run: ./gradlew assembleDebug --stacktrace
      - name: Collect APK
        run: |
          mkdir -p out
          cp "${{ steps.find.outputs.dir }}/app/build/outputs/apk/debug/app-debug.apk" out/NEXCAM-debug.apk
          ls -l out
      - uses: actions/upload-artifact@v4
        with:
          name: NEXCAM-debug-apk
          path: out/NEXCAM-debug.apk
          if-no-files-found: error
      - name: Publish as a Release (direct .apk download on a phone)
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          TAG="debug-${{ github.run_number }}"
          gh release create "$TAG" out/NEXCAM-debug.apk \
            --title "NEXCAM debug build $TAG" \
            --notes "Debug APK built by GitHub Actions. Not tested by the author; see README." \
            --repo "${{ github.repository }}"
```
