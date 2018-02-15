This module contains general purpose utilities.  
To be able to use this module add to build.gradle of your project:
<pre><code>allprojects {
    repositories {
        ...

        <b>maven {
            url 'https://dl.bintray.com/zarik5/ing-software/'
        }</b>
    }
}
</code></pre>
Then add this to build.gradle of your module:
<pre><code>android {
    ...
    defaultConfig {
        ...
        <b>minSdkVersion 19</b>
        ...
    }
    ...

    <b>compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }</b>
}
dependencies {
    ...

    <b>implementation project(':common')</b>
}
</code></pre>
**Note: This module adds [this library](https://github.com/aNNiMON/Lightweight-Stream-API) as a polyfill for Java 8 streams.**

## Classes
* [CommonUtils](https://ingsoftware2017.github.io/AppScontrini/common/com/ing/software/common/CommonUtils.html)
* [CompPair](https://ingsoftware2017.github.io/AppScontrini/common/com/ing/software/common/CompPair.html)
* [ExceptionHandler](https://ingsoftware2017.github.io/AppScontrini/common/com/ing/software/common/ExceptionHandler.html)
* [Lazy](https://ingsoftware2017.github.io/AppScontrini/common/com/ing/software/common/Lazy.html)
* [Podium](https://ingsoftware2017.github.io/AppScontrini/common/com/ing/software/common/Podium.html)
* [Ref](https://ingsoftware2017.github.io/AppScontrini/common/com/ing/software/common/Ref.html)
* [Reflect](https://ingsoftware2017.github.io/AppScontrini/common/com/ing/software/common/Reflect.html)
* [Scored](https://ingsoftware2017.github.io/AppScontrini/common/com/ing/software/common/Scored.html)
* [Swap](https://ingsoftware2017.github.io/AppScontrini/common/com/ing/software/common/Swap.html)
* [Triple](https://ingsoftware2017.github.io/AppScontrini/common/com/ing/software/common/Triple.html)