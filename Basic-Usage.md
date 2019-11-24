## Basic Usage ## 

Create your root fragments with a provider as ```List<() -> Fragment>```
```kotlin
private val rootFragmentProvider: List<() -> Fragment> = 
    listOf(
        { homeFragment },
        { searchFragment },
        { settingsFragment }
    )
```

Initialize navigator in your activity
```kotlin
val navigator: MultipleStackNavigator = 
    MultipleStackNavigator(
        fragmentManager, 
        R.id.fragmentContainer,
        rootFragmentProvider,
        navigatorListener
    )
```

Call ```initialize``` in onCreate
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_main)

    navigator.initialize(savedInstanceState)
        
    // ...
}
```

Call ```onSaveInstanceState``` in onSaveInstanceState
```kotlin
override fun onSaveInstanceState(outState: Bundle) {
    navigator.onSaveInstanceState(outState)
    super.onSaveInstanceState(outState)
}
```

Listen for changes to update UI
```kotlin
private val navigatorListener = object : NavigatorListener {
    override fun onTabChanged(tabIndex: Int) {
        //Update your UI. Medusa will notify you when tab is changed.
    }
}
```

Override onBackPressed()
```kotlin
override fun onBackPressed() {
    if (navigator.canGoBack()) {
        navigator.goBack()
    } else {
        super.onBackPressed()
    }
}
```

Start fragment
```kotlin
navigator.start(newFragment) 
```


You can find samples for [Kotlin][1] and [Java][2].

[1]: https://github.com/Trendyol/medusa/blob/master/app/src/main/java/com/trendyol/medusa/MainActivity.kt
[2]: https://github.com/Trendyol/medusa/blob/master/app/src/main/java/com/trendyol/medusa/MainActivity2.java

