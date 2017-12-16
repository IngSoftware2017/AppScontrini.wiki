This module contains image analysis and manipulation related classes.  
To be able to use this module, first import the [[Common]] module.  
Then add to build.gradle of your project:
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

    <b>compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }</b>
}
dependencies {
    ...

    <b>implementation project(':ocr')</b>
}
</code></pre>

## Classes
* [ImagePreprocessor](https://ingsoftware2017.github.io/AppScontrini/ocr/com/ing/software/ocr/ImagePreprocessor.html)
* [OcrManager](https://ingsoftware2017.github.io/AppScontrini/ocr/com/ing/software/ocr/OcrManager.html)