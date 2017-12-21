## Installation
This module contains image analysis and manipulation related classes.  
To be able to use this module, first import the [[Common]] module.  
Then add this to build.gradle of your module:
<pre><code>android {
    ...
    defaultConfig {
        <b>minSdkVersion 19</b>
        targetSdkVersion 26
    }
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