## Installation
This module contains image analysis and manipulation related classes.  
To be able to use this module, first import the [[Common]] module.  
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

    <b>implementation project(':ocr')</b>
}
</code></pre>

## Usage

``` java
// Add instance field
OcrManager ocrManager;

// Inside onCreate()
ocrManager = new OcrManager();
while (ocrManager.initialize(this) != 0) { // 'this' is the context
       try {
           //On first run vision library will be downloaded
           Toast.makeText(this, "Downloading library...", Toast.LENGTH_LONG).show();
           Thread.sleep(2000);
       } catch (InterruptedException e) {
           e.printStackTrace();
       }
}


// When you get a bitmap
ImageProcessor imgProc = new ImageProcessor(bitmap);

// OCR synchronous version:
Ticket result = ocrManager.getTicket(imgProc, OcrOptions.getDefault()); // todo: handle result.errors

// OCR asynchronous version:
ocrManager.getTicket(imgProc, OcrOptions.getDefault(), result -> {
    //here you can access result.amount or other fields of the result object
});

// Inside onDestroy()
ocrManager.release();
```
If you see an error (in debug) stating that you need to ```startOcrEngine first ``` you did not initialize the manager properly.  
All the usage cases of ImageProcessor are listed in the documentation below.

## Classes
* [ImageProcessor](https://ingsoftware2017.github.io/AppScontrini/ocr/com/ing/software/ocr/ImageProcessor.html)
* [OcrManager](https://ingsoftware2017.github.io/AppScontrini/ocr/com/ing/software/ocr/OcrManager.html)
* [OcrOptions](https://ingsoftware2017.github.io/AppScontrini/ocr/com/ing/software/ocr/OcrOptions.html)
* [OcrTicket](https://ingsoftware2017.github.io/AppScontrini/ocr/com/ing/software/ocr/OcrTicket.html)

## Enums
* [IPError](https://ingsoftware2017.github.io/AppScontrini/ocr/com/ing/software/ocr/IPError.html)
* [OcrError](https://ingsoftware2017.github.io/AppScontrini/ocr/com/ing/software/ocr/OcrError.html)
