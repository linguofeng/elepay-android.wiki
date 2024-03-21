# 使用前提

根据 GitHub Packages 的使用手册

1. 创建 https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#personal-access-tokens-classic
2. 使用方法 https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-gradle-registry#using-a-published-package
> 创建 `personal-access-token` 时勾选 `read:packages` 即可

# 配置

Kotlin DSL:

```groovy
implementation("io.elepay:elepay-android:x.y.z") // 目前最新版本号 0.0.1
```

```groovy
maven {
    url = uri("https://maven.pkg.github.com/linguofeng/elepay-android")
    credentials {
        username = "your-github-username"
        password = "personal-access-token"
    }
}
```

# 使用

在 `AndroidManifest.xml` 中增加
```xml
        <activity
            android:name="io.elepay.android.ElepayCallbackActivity"
            android:exported="true"
            android:launchMode="singleTask">
            <intent-filter>
                <!-- 填上对应的 URL Scheme -->
                <data android:scheme="__URL_SCHEMA__" />

                <action android:name="android.intent.action.VIEW" />

                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />
            </intent-filter>
        </activity>
```

```kotlin
class ElepayExampleApp : Application() {
    override fun onCreate() {
        super.onCreate()

        // 初始化
        Elepay.setup(
            ElepayConfirguration.Builder()
                .setPublicKey("pk_live_xxx")
                .build()
        )
    }
}
```

```kotlin
// 支付
Elepay.confirmPayment(context, payload) { result ->
    when (result) {
        is ElepayResult.Completed -> {
            Timber.d("Payment completed: $result")
            Toast.makeText(context, "Payment completed", Toast.LENGTH_SHORT)
                .show()
        }

        is ElepayResult.Failed -> {
            Timber.e("Payment failed: $result")
            Toast.makeText(context, "Payment failed", Toast.LENGTH_SHORT).show()
        }

        is ElepayResult.Cancelled -> {
            Timber.d("Payment canceled: $result")
            Toast.makeText(context, "Payment cancelled", Toast.LENGTH_SHORT)
                .show()
        }
    }
}
```