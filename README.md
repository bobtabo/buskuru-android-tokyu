<p align="center">
<a href="https://developer.android.com/" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/android/android-original-wordmark.svg" height="72" alt="Android"></a>
&nbsp;&nbsp;
<a href="https://www.java.com/" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/java/java-original-wordmark.svg" height="72" alt="Java"></a>
&nbsp;&nbsp;
<a href="https://gradle.org/" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/gradle/gradle-original-wordmark.svg" height="72" alt="Gradle"></a>
</p>

<p align="center">
<a href="https://developer.android.com/tools/releases/platforms"><img src="https://img.shields.io/badge/Android_SDK-14_~_28-3DDC84?logo=android&logoColor=white" alt="Android SDK 14 ~ 28"></a>
<a href="https://developer.android.com/build/releases/past-releases"><img src="https://img.shields.io/badge/Android_Gradle_Plugin-3.6.3-3DDC84?logo=android&logoColor=white" alt="Android Gradle Plugin 3.6.3"></a>
<a href="https://gradle.org/releases/"><img src="https://img.shields.io/badge/Gradle-5.6.4-02303A?logo=gradle&logoColor=white" alt="Gradle 5.6.4"></a>
<a href="https://www.java.com/"><img src="https://img.shields.io/badge/Java-007396?logo=openjdk&logoColor=white" alt="Java"></a>
</p>

---

# <img src="app/src/main/res/drawable/icon.png" height="30" style="margin-top:-4px;vertical-align:middle;" alt="バスくる for 東急" /> バスくる for 東急

※本リポジトリは、過去にGoogle Playにて公開・運用していた個人開発Androidアプリです。<br/>
当時の開発状況は [開発ブログ](https://bobtabo.hatenadiary.org/)、EclipseからAndroid Studioへの移行ナレッジは [Qiita記事](https://qiita.com/_bobtabo_/items/61967108e159743a3963) にて公開しています

---

## 📱 アプリ表示イメージ

<p align="left">
  <img src="https://image.winudf.com/v2/image1/b3JnLmJ1c2t1cnUudG9reXVfc2NyZWVuXzBfMTU2NzAwOTg3MV8wNzI/screen-0.webp?fakeurl=1&type=.webp" width="220" alt="バスくる スクリーンショット" />
  <img src="https://image.winudf.com/v2/image1/b3JnLmJ1c2t1cnUudG9reXVfc2NyZWVuXzFfMTU2NzAwOTg3Ml8wNjI/screen-1.webp?fakeurl=1&type=.webp" width="220" alt="バスくる スクリーンショット" />
  <img src="https://image.winudf.com/v2/image1/b3JnLmJ1c2t1cnUudG9reXVfc2NyZWVuXzJfMTU2NzAwOTg3Ml8wNDE/screen-2.webp?fakeurl=1&type=.webp" width="220" alt="バスくる スクリーンショット" />
  <img src="https://image.winudf.com/v2/image1/b3JnLmJ1c2t1cnUudG9reXVfc2NyZWVuXzNfMTU2NzAwOTg3M18wMTI/screen-3.webp?fakeurl=1&type=.webp" width="220" alt="バスくる スクリーンショット" />
  <img src="https://image.winudf.com/v2/image1/b3JnLmJ1c2t1cnUudG9reXVfc2NyZWVuXzRfMTU2NzAwOTg3M18wMzI/screen-4.webp?fakeurl=1&type=.webp" width="220" alt="バスくる スクリーンショット" />
  <img src="https://image.winudf.com/v2/image1/b3JnLmJ1c2t1cnUudG9reXVfc2NyZWVuXzVfMTU2NzAwOTg3NF8wMDE/screen-5.webp?fakeurl=1&type=.webp" width="220" alt="バスくる スクリーンショット" />
  <img src="https://image.winudf.com/v2/image1/b3JnLmJ1c2t1cnUudG9reXVfc2NyZWVuXzZfMTU2NzAwOTg3NF8wNjc/screen-6.webp?fakeurl=1&type=.webp" width="220" alt="バスくる スクリーンショット" />
  <img src="https://image.winudf.com/v2/image1/b3JnLmJ1c2t1cnUudG9reXVfc2NyZWVuXzdfMTU2NzAwOTg3NV8wOTQ/screen-7.webp?fakeurl=1&type=.webp" width="220" alt="バスくる スクリーンショット" />
</p>

## 💡 コアコンセプト：能動的な閲覧から、端末ローカルでの定期自動通知へ
当時のバス接近情報は「ユーザーが自らWebサイトを開いて確認しに行く」スタイルが主流でした。<br/>
本アプリでは**「自分でサイトを見に行くのではなく、接近を教えてくれる」**をコンセプトに開発しました。<br/>
「バスが来るよ！」と教えてくれるから「バスくる」です。

外部通知サーバーに依存せず、`AlarmManager` と `PendingIntent` を活用してアプリ単体でバックグラウンドの定期監視ループを構築し、「あと○分で到着します」といった接近情報をToast等で自動通知する仕組みを初期の段階で実現しました。

### 展開していたプロダクトライン
* [バスくる for 東急](https://github.com/bobtabo/buskuru-android-tokyu)
* [バスくる for 国際興業](https://github.com/bobtabo/buskuru-android-kokusai)
* [バスくる for 京急](https://github.com/bobtabo/buskuru-android-keikyu)
* [バスくる for 小田急](https://github.com/bobtabo/buskuru-android-odakyu)
* [バスくる for 相鉄](https://github.com/bobtabo/buskuru-android-sotetsu)

---

## 📝 技術スタック & クローズ理由
* **技術スタック:** Java / Android SDK / SQLite / OrmLite / HTML Cleaner / Jackson
* **クローズ理由:** 当時のスマホ普及に伴うAndroid OSの目まぐるしいアップデートや、Google Play / AdMobの度重なる規約変更に加え、対象バス会社サイトの仕様変更・解析難易度上昇に伴うメンテナンス負担を考慮し、開発・公開を終了しました。
